# Google ML Kit Text Recognition - arm64 iOS 模拟器 / Mac Catalyst / 原生 macOS 适配方案

## 背景

Google ML Kit 的 iOS SDK（MLKitTextRecognition 等）通过 CocoaPods 分发时，明确排除了 arm64 模拟器架构：

```ruby
pod_target_xcconfig: {
  "EXCLUDED_ARCHS[sdk=iphonesimulator*]": "arm64"
}
```

在 Apple Silicon Mac（M1/M2/M3/M4）上使用 Xcode 运行 iOS 模拟器时，无法链接这些库。原始二进制仅支持 arm64 真机和 x86_64 模拟器（Intel Mac），缺少 arm64 模拟器支持。

同样，Google ML Kit 也没有提供 Mac Catalyst（platform=6）切片，Catalyst target 直接链接会被 Xcode 拒绝。本方案一并生成 `ios-arm64_x86_64-maccatalyst` 切片（arm64 原生 + x86_64 Rosetta）。

原生 macOS（AppKit/SwiftUI，platform=1）同样没有官方切片；本方案额外生成 `macos-arm64_x86_64` 切片，并在 `MLKitAbseilStubs` 中内置极简 UIKit 兼容层（`Shims/UIKit`）来满足 MLKit 预编译产物对 `UIImage`/`UIApplication`/`UIDevice` 等少量 UIKit 符号的引用。

## 方案概述

通过修改 Mach-O 二进制文件的 LC_BUILD_VERSION 加载命令，将平台标识改写为目标平台（iOS Simulator=7 / Mac Catalyst=6 / 原生 macOS=1），使 Xcode 链接器将这些库识别为对应平台兼容版本。

最终产物为 `.xcframework`，同时包含四个切片：
- **ios-arm64**（真机，原始 arm64 切片，platform=2）
- **ios-arm64_x86_64-simulator**（Apple Silicon 模拟器 arm64 已 patch 为 7 + Intel 模拟器 x86_64 原始 platform=7）
- **ios-arm64_x86_64-maccatalyst**（Mac Catalyst：arm64 由真机切片 patch 为 6，x86_64 由模拟器切片 7→6）
- **macos-arm64_x86_64**（原生 macOS：arm64 由真机切片 2→1，x86_64 由模拟器切片 7→1；minos/sdk 改写为 13.0）

### 平台与架构支持对比

| 平台 / 架构 | 官方原版 MLKit (集成本项目前) | 本项目 Patch (集成本项目后) | 补丁修改与影响说明 |
|:---|:---:|:---:|:---|
| **iOS 真机** (`arm64`) | ✅ 正常工作 | ✅ 正常工作 | **无任何影响**（完全使用 Google 官方原始未经改动的二进制切片） |
| **Intel Mac 模拟器** (`x86_64`) | ✅ 正常工作 | ✅ 正常工作 | **无任何影响**（完全使用 Google 官方原始未经改动的二进制切片） |
| **Apple Silicon 模拟器** (`arm64`) | ❌ 报错 (Linker Error) | ✅ 正常工作 | **解锁支持**（通过 LC_BUILD_VERSION 平台标志修改与符号桩适配） |
| **Mac Catalyst** (`arm64`) | ❌ 报错 (Linker Error) | ✅ 正常工作 | **解锁支持**（真机切片 platform 2→6 + Catalyst 符号/资源路径适配） |
| **Mac Catalyst** (`x86_64`) | ❌ 报错 (Linker Error) | ✅ 正常工作（Rosetta） | **解锁支持**（模拟器切片 platform 7→6，识别结果可能与 arm64 略有差异） |
| **原生 macOS** (`arm64`) | ❌ 报错 (Linker Error) | ✅ 正常工作 | **解锁支持**（真机切片 platform 2→1 + 极简 UIKit 兼容层/资源路径适配） |
| **原生 macOS** (`x86_64`) | ❌ 报错 (Linker Error) | ✅ 正常工作（Rosetta） | **解锁支持**（模拟器切片 platform 7→1，识别结果可能与 arm64 略有差异） |

## 技术细节

### 1. Mach-O 平台标识

每个 Mach-O 二进制文件都包含一个 LC_BUILD_VERSION 加载命令，其中 platform 字段决定了该二进制可以在哪种环境运行：

| 平台值 | 常量名 | 含义 |
|--------|--------|------|
| 1 | PLATFORM_MACOS | macOS |
| 2 | PLATFORM_IOS | iOS 真机 |
| 6 | PLATFORM_MACCATALYST | Mac Catalyst |
| 7 | PLATFORM_IOSSIMULATOR | iOS 模拟器 |

Xcode 链接器在构建时会检查所有输入二进制的 platform 字段。如果真机库（platform=2）被用于模拟器构建（需要 platform=7），链接器会拒绝该库。

### 2. 二进制格式差异

MLKit 的 framework 二进制存在两种格式：

| 格式 | 说明 | 处理方式 |
|------|------|----------|
| Fat binary (universal) | 包含多个架构切片（如 x86_64 + arm64） | 用 lipo -thin 提取各架构，分别处理 |
| ar archive | 静态库归档，包含多个 .o object files | 需要解包、逐个 patch .o 文件、重新打包 |
| 纯 Mach-O | 单架构的动态库或 object file | 直接用 vtool 修改 |

### 3. ar archive 的特殊处理

MLKit 的大部分 framework（MLKitCommon、MLKitVision、MLKitTextRecognition）使用 ar archive 格式（静态库）。这些归档文件内部包含数百个 .o object files。

处理流程：
1. 用 lipo -thin arm64 从 fat binary 中提取 arm64 切片
2. 用 ar p 逐个提取归档中的 object files，每个文件用唯一序号命名（如 obj_00000.o）以避免同名覆盖
3. 用 vtool 修改每个 .o 文件的 platform tag
4. 用 libtool -static 重新打包为静态库

**注意事项：**
- ar archive 中存在同名 object files（如 globals.o），ar x 会覆盖导致符号丢失，需用唯一序号命名提取
- 部分归档包含 __.SYMDEF 符号表文件，重新打包时应移除，否则会导致归档格式损坏
- 使用 libtool -static 而非 ar rcs 重新打包，兼容性更好

### 4. 缺少 LC_BUILD_VERSION 的情况

MLKitTextRecognitionCommon 的二进制文件不包含 LC_BUILD_VERSION 或 LC_VERSION_MIN_IPHONEOS 加载命令。此时需要先用 vtool 添加平台信息，否则 xcodebuild -create-xcframework 无法识别目标平台。

### 5. 缺少符号处理

预构建的 MLKitCommon xcframework 内部引用了一些在其他库中定义的符号：
- `GULOSLogBasic` / `GULOSLogError`：来自 GoogleUtilities 的日志函数
- `MLKITx_absl::*`：abseil-cpp 的 C++ 符号（带 MLKITx 前缀的命名空间）

为了优雅解决此问题（无需开发者在宿主工程中手动添加符号桩），构建工具自动生成了一个独立的纯源码 Pod 库 `MLKitAbseilStubs`。该 Pod 包含了 `AbseilStubs.mm` 源码，在 `(TARGET_OS_SIMULATOR && defined(__arm64__)) || TARGET_OS_MACCATALYST || (TARGET_OS_OSX && !TARGET_OS_MACCATALYST)` 条件下编译（原生 macOS 的 UIKit shim 源码在同一个 Pod 的 `Shims/UIKit/` 下）。`MLKitCommon` 对其声明了强依赖，使得 CocoaPods 会在 Xcode 构建时全自动将其引入并链接。

### 6. Mac Catalyst 适配要点

- **平台标识**：arm64 复用真机切片（2→6）；x86_64 复用模拟器切片（7→6）；`xcodebuild -create-xcframework` 按 platform=6 自动归类为 `ios-arm64_x86_64-maccatalyst`。
- **OpenGL ES 链接期桩**：Catalyst SDK 没有 OpenGLES 的链接存根，但 `MLKitTextRecognitionCommon` 的预编译产物仍引用 `CVOpenGLESTextureCache*` 与 `EAGLContext`。`MLKitAbseilStubs` 在 Catalyst 段提供返回“不支持”的桩函数，并用 `EAGLContextStub` + 符号别名 `_OBJC_CLASS_$_EAGLContext` 避免与运行时已加载的 OpenGLES.framework 类重名。OCR 不使用 GL 路径。
- **GULOSLog\***：Catalyst 的 GoogleUtilities 自带 `GULOSLogBasic/GULOSLogError` 实现，桩在 Catalyst 下跳过这两个函数，避免静态链接重复符号。
- **模型资源路径**：MLKit 用 `[[NSBundle bundleForClass:MLKTextRecognizer] bundleURL]` + `LatinOCRResources.bundle` 拼接模型目录。iOS 扁平 bundle 里资源就在 `.app` 根下；Catalyst 的资源在 `Contents/Resources` 下，拼出的路径不存在会抛 `Invalid model path.`。桩在 Catalyst 下 hook `+[NSBundle bundleForClass:]`，仅对 `MLK*` 类返回以 `resourceURL` 为根目录的 bundle，其余调用保持原样。
- **资源包布局**：MLKit 引擎按 iOS 扁平布局直接读取 `OCRResources.bundle/` 根目录下的模型文件。podspec 因此用 `s.resources = ["Resources/LatinOCRResources.bundle"]`（而非 `resource_bundles`，后者在 Catalyst 下会生成 `Contents/Resources/...` 嵌套布局）拷贝扁平 `.bundle` 目录，iOS / 模拟器 / Catalyst 三端布局一致；`MLKitDigitalInkRecognition_resource` 同理。

### 7. 原生 macOS 适配要点

- **平台标识**：arm64 由真机切片 2→1，x86_64 由模拟器切片 7→1，合并后 `xcodebuild -create-xcframework` 自动归类为 `macos-arm64_x86_64`；对 `.o` 的 python patch 同时把 minos/sdk 改写为 13.0（vtool 在 object 文件上常因 load commands 空间不足失败），避免链接器 "built for newer macOS version" 警告。
- **缺失符号面很小**：对 MLKit 各 pod 的 arm64 切片做未定义符号审计，UIKit 相关引用只有 4 个类（`UIImage`、`UIApplication`、`UIDevice`）、7 个 C 符号（4 个 `UIApplication*Notification` 通知名、`UIBackgroundTaskInvalid`、`UIImagePNGRepresentation`、`UIImageJPEGRepresentation`），外加 Catalyst 已处理的 OpenGLES 桩；没有 CoreTelephony/AddressBook 等其它 iOS 专属框架引用。其余依赖（Accelerate、AVFoundation、CoreGraphics、CoreImage、CoreMedia、CoreVideo、CoreLocation、LocalAuthentication、Network、Foundation）macOS SDK 都有。
- **极简 UIKit 兼容层**（`MLKitAbseilStubs/Shims/UIKit/UIKit.h` + `UIKitShim.mm`，仅 `TARGET_OS_OSX && !TARGET_OS_MACCATALYST` 编译）：
  - `UIImage`：包装 `CGImage` + `imageOrientation` + `scale` + `size`，`UIImagePNG/JPEGRepresentation` 用 ImageIO 实现；MLKitVision 走 `CGImage`/`imageOrientation` 的 CoreGraphics 路径
  - `UIApplication`：`sharedApplication`、`applicationState`、通知名常量；`beginBackgroundTask*` 返回递增的有效任务 ID（不能返回 `UIBackgroundTaskInvalid`——MLKitMDD 的前台下载服务拿不到有效 ID 时模型下载会卡在 0/10 不报错）、`endBackgroundTask:` no-op、`backgroundTimeRemaining`
  - `UIDevice`：`model=Mac`、`systemName=macOS`、`systemVersion` 等安全默认值，以及 `batteryState`/`batteryLevel`/`batteryMonitoringEnabled`（MLKitCommon 的 Clearcut 统计 `isUnplugged` 会访问，缺失会抛 unrecognized selector）
  - `NSValue` 几何分类：iOS 的 UIKit 给 `NSValue` 提供了 `valueWithCGPoint:`/`CGPointValue` 等（macOS Foundation 没有），运行时 `MLKVisionKitTextRecognizer buildCornerPoints:` 会调用，shim 补上了 CGPoint/CGSize/CGRect/CGAffineTransform 版本
  - OpenGLES 桩与 `+[NSBundle bundleForClass:]` 的 `resourceURL` hook 与 Catalyst 共用同一段代码（原生 macOS 资源同样在 `Contents/Resources`）
- **GULOSLog 桩只在 arm64 模拟器编译**（`#if TARGET_OS_SIMULATOR`）；Catalyst 与原生 macOS 的 GoogleUtilities 自带真实实现，避免静态链接重复符号。
- **header-only，不注册 UIKit 模块**：`MLKitAbseilStubs` podspec 用 `s.osx.public_header_files = ["Shims/UIKit/UIKit.h"]` + `header_mappings_dir = "Shims"` 暴露 `<UIKit/UIKit.h>`，让 `MLImage`/`MLKitVision` 的公开头文件和 Swift module 能通过 `#import <UIKit/UIKit.h>` 编译；故意不命名为 `UIKit` 模块，避免宿主 App 的 `#if canImport(UIKit)` 误判以及资产目录生成代码引用 `UIColor` 等不存在的类型。宿主 Swift 代码在 macOS 上**不要 `import UIKit`**，直接使用 shim 暴露的 `UIImage(cgImage:)`（类型经 MLKit 模块可见）包装 `CGImage`/`NSImage` 的 CGImage 传入 `VisionImage(image:)` / `MLImage(image:)`。
- **podspec 平台化**：所有二进制 pod 改为 `s.platforms = { :ios => "15.5", :osx => "13.0" }`，框架列表拆分为 `s.ios.frameworks`（含 UIKit）与 `s.osx.frameworks`（去掉 UIKit）；`s.resources` 扁平资源包在 macOS app 中同样落到 `Contents/Resources/<Xxx>Resources.bundle/`。
- **宿主 Podfile**：`platform :osx, '13.0'`，pod 列表与 iOS 相同（无需额外 pod）；`post_install` 需要把 pod target 的 `MACOSX_DEPLOYMENT_TARGET` 统一为 `13.0`（GoogleUtilities/GTM 等第三方 pod 声明的最小 macOS 版本低于 Xcode 27 支持的 12.0+，不改会直接报错）并删除 `EXCLUDED_ARCHS[sdk=macosx*]`。

## 处理流程

```
原始 fat binary (x86_64 + arm64)
        |
        |-- lipo -thin arm64 --> arm64 slice --+--> device（platform=2 保持不变；无平台命令时插入 2）
        |                                      +--> sim arm64（platform -> 7）
        |                                      +--> catalyst arm64（platform -> 6）
        |                                      +--> macos arm64（platform -> 1，minos/sdk 13.0）
        |                     ar archive 时逐个 .o patch 后用 libtool 重新打包
        |
        |-- lipo -thin x86_64 --> x86_64 slice --+--> sim x86_64（原始 platform=7）
                                                +--> catalyst x86_64（platform 7 -> 6）
                                                +--> macos x86_64（platform 7 -> 1，minos/sdk 13.0）
        v
合并 sim / catalyst / macos 各自 arm64 + x86_64
        v
xcodebuild -create-xcframework（device + simulator + maccatalyst + macos 切片）
        v
最终 .xcframework（arm64 真机 + arm64/x86_64 模拟器 + arm64/x86_64 Mac Catalyst + arm64/x86_64 原生 macOS）
```

## 依赖关系

```
MLKitTextRecognition (7.0.0)
+-- MLKitTextRecognitionCommon (6.0.0)
|   +-- MLKitCommon (14.0.0)
|   +-- MLKitVision (10.0.0)
+-- MLKitCommon (14.0.0)
+-- MLKitVision (10.0.0)
    +-- MLKitCommon (14.0.0)
    +-- MLImage (1.0.0-beta8)
```

## 使用方式

### 方式一：私有 Spec Repo 集成（GitHub 托管，最推荐）

这种方式最优雅。您可以把编译好的二进制 `.zip` 压缩包上传到 GitHub Releases，然后使用一个极轻量的私有 Specs 仓库托管 podspecs。它能让宿主项目的 `Podfile` 保持绝对干净，并且**完全不需要**为了模拟器调试而改动您任何自定义 React Native 模块的 `podspec`。

#### 集成步骤：
1. **生成发布文件**：运行 `./build_local_pods.sh`。这会在本地自动生成两个目录：
   - `Releases/`：包含了所有打包好的 `.xcframework.zip` 二进制压缩包。
   - `Specs/`：包含了符合 CocoaPods 规格的自定义 Specs 目录结构，其内部自动指向了您配置的 GitHub Releases 链接。
2. **发布二进制**：在您的 GitHub 二进制托管仓库中创建一个 Release（如 `v1.0.3`，需与脚本中的 `GITHUB_TAG` 一致），把 `Releases/` 下所有的 `.xcframework.zip` 文件直接拖进去上传。
3. **推送 Spec 仓库**：在 GitHub 上建一个轻量的 Specs 仓库（如 `google-mlkit-ios-arm64-simulator-specs`），将本地 `Specs/` 目录下的内容初始化为 Git 仓库并推送到远程。
4. **宿主 App `Podfile` 引入**：
   在宿主项目的 `Podfile` 顶部引入您的私有源，然后像普通 Pod 依赖一样声明即可：
   ```ruby
   source 'https://github.com/iwater/google-mlkit-ios-arm64-simulator-specs.git' # 您的私有 specs 仓库
   source 'https://cdn.cocoapods.org/' # 官方源作为兜底

   target 'YourApp' do
     # 引入您的 React Native 模块，或者直接引入 MLKit。
     # CocoaPods 将由于优先级，自动从您的私有 Specs 源拉取 Patch 后的无排挤限制的包。
     pod 'react-native-nitro-text-recognition', :path => '../modules/react-native-nitro-text-recognition'
   end
   ```

### 在 Mac Catalyst 中使用

1. 宿主 App target 打开 `SUPPORTS_MACCATALYST = YES`；如 Xcode 提示 Mac Catalyst 需要独立的 bundle identifier，可设置 `PRODUCT_BUNDLE_IDENTIFIER` 或用条件化写法。
2. `Podfile` 与 iOS 完全相同（同一私有 spec 源）；`pod install` 后 CocoaPods 会为 Catalyst target 自动选用 `ios-arm64_x86_64-maccatalyst` 切片。
3. 用 `-destination 'platform=macOS,variant=Mac Catalyst'` 构建，arm64 原生运行、x86_64 经 Rosetta 运行均已验证。
4. 模型资源由 podspec 的 `s.resources` 自动拷到 `Contents/Resources/<Script>OCRResources.bundle/`（扁平布局），无需宿主添加额外脚本。

### 在原生 macOS 中使用

原生 macOS（AppKit/SwiftUI 目标，非 Catalyst）同样使用私有 spec 源或本地 LocalPods，pod 列表与 iOS 相同：

```ruby
# Podfile
source 'https://github.com/iwater/google-mlkit-ios-arm64-simulator-specs.git'
source 'https://cdn.cocoapods.org/'
platform :osx, '13.0'

target 'YourMacApp' do
  use_frameworks! :linkage => :static
  pod 'MLKitCommon', '~> 14.0.0'
  pod 'MLKitVision', '~> 10.0.0'
  pod 'MLKitTextRecognitionCommon', '~> 6.0.0'
  pod 'MLKitTextRecognition', '~> 7.0.0'
end

post_install do |installer|
  installer.pods_project.targets.each do |target|
    target.build_configurations.each do |config|
      config.build_settings['MACOSX_DEPLOYMENT_TARGET'] = '13.0'
      config.build_settings.delete 'EXCLUDED_ARCHS[sdk=macosx*]'
    end
  end
end
```

```swift
import AppKit
import MLKitTextRecognition
import MLKitVision
// 注意：macOS 上不要 import UIKit；UIImage 由 MLKitAbseilStubs 的 shim 提供
let uiImage = UIImage(cgImage: cgImage)!   // 用 NSImage/CGContext 得到 CGImage
let visionImage = VisionImage(image: uiImage)
visionImage.orientation = uiImage.imageOrientation
let recognizer = TextRecognizer.textRecognizer()
recognizer.process(visionImage) { text, error in
    print(text?.text ?? "")
}
```

1. 宿主 target 使用原生 macOS 目标（`SDKROOT = macosx`、`MACOSX_DEPLOYMENT_TARGET = 13.0`），不要打开 Catalyst。
2. `pod install` 后 CocoaPods 会为 macOS target 自动选用 `macos-arm64_x86_64` 切片；`MLKitAbseilStubs` 的 `<UIKit/UIKit.h>` 文本头自动加入头搜索路径，无需额外配置。
3. 已实测 `platform=macOS` 构建：arm64 原生运行与 x86_64 经 Rosetta 运行均能完成 Latin / Chinese OCR；模型资源由 `s.resources` 拷到 `Contents/Resources/<Script>OCRResources.bundle/`。
4. 可同时存在 iOS target 与 macOS target（各自 platform），同一套 pod。

### 方式二：本地 LocalPods 集成

1. 将 `LocalPods/` 目录复制到项目根目录
2. 将 Podfile 复制到项目根目录，修改 target 'YourApp' 为你的实际 target 名称
3. 运行 `pod install`

```ruby
platform :ios, '15.5'

target 'YourApp' do
  use_frameworks! :linkage => :static

  pod 'MLKitAbseilStubs',           :path => './LocalPods/MLKitAbseilStubs'
  pod 'MLKitCommon',                :path => './LocalPods/MLKitCommon'
  pod 'MLImage',                    :path => './LocalPods/MLImage'
  pod 'MLKitVision',                :path => './LocalPods/MLKitVision'
  pod 'MLKitTextRecognitionCommon', :path => './LocalPods/MLKitTextRecognitionCommon'
  pod 'MLKitTextRecognition',       :path => './LocalPods/MLKitTextRecognition'
  # 如果需要多语言 OCR，一并引入本地包
  pod 'MLKitTextRecognitionChinese',    :path => './LocalPods/MLKitTextRecognitionChinese'
  pod 'MLKitTextRecognitionDevanagari', :path => './LocalPods/MLKitTextRecognitionDevanagari'
  pod 'MLKitTextRecognitionJapanese',   :path => './LocalPods/MLKitTextRecognitionJapanese'
  pod 'MLKitTextRecognitionKorean',     :path => './LocalPods/MLKitTextRecognitionKorean'
end

post_install do |installer|
  installer.pods_project.targets.each do |target|
    target.build_configurations.each do |config|
      config.build_settings['IPHONEOS_DEPLOYMENT_TARGET'] = '15.5'
      config.build_settings.delete 'EXCLUDED_ARCHS[sdk=iphonesimulator*]'
      # 原生 macOS target 需要
      config.build_settings['MACOSX_DEPLOYMENT_TARGET'] = '13.0'
      config.build_settings.delete 'EXCLUDED_ARCHS[sdk=macosx*]'
    end
  end
end
```

### 方式三：手动集成

将以下 11 个 `.xcframework` 直接拖入 Xcode 项目：

```
LocalPods/MLKitCommon.xcframework
LocalPods/MLImage.xcframework
LocalPods/MLKitVision.xcframework
LocalPods/MLKitTextRecognitionCommon.xcframework
LocalPods/MLKitTextRecognition.xcframework
LocalPods/MLKitTextRecognitionChinese.xcframework
LocalPods/MLKitTextRecognitionDevanagari.xcframework
LocalPods/MLKitTextRecognitionJapanese.xcframework
LocalPods/MLKitTextRecognitionKorean.xcframework
LocalPods/MLKitMDD.xcframework
LocalPods/MLKitDigitalInkRecognition.xcframework
```

确保 Build Settings 中未设置 `EXCLUDED_ARCHS[sdk=iphonesimulator*] = arm64`。

**手动集成需要额外处理：**
- 需要通过 SPM 或手动添加所有源码依赖（GoogleUtilities、GTMSessionFetcher 等）
- 需要将 `LocalPods/MLKitAbseilStubs` 目录下的 `AbseilStubs.mm` 拖入 Xcode 工程（以解决缺失的 `MLKITx_absl` 等桩函数符号冲突）
- 需要将多语言下的 `Resources/*OCRResources/` 目录打包为对应的 `.bundle` 并添加到 app bundle

## 重新构建

如需重新构建（例如更新版本），运行：

```bash
./build_local_pods.sh
```

脚本会自动下载指定版本的 framework、准备扁平资源包、生成 UIKit shim 源码、patch 平台标识（模拟器 7 / Catalyst 6 / 原生 macOS 1）、生成含四种切片的 xcframework、podspec、Specs 与 Releases 压缩包。

> 发布新版本时记得同步更新 `GITHUB_TAG`（默认 `v1.0.3`），把 `Releases/` 下的 zip 上传到对应 Release，并把 `Specs/` 推送到 spec 仓库（原生 macOS 的 shim 源码 `Shims/UIKit/*` 随 `MLKitCommon.xcframework.zip` 一起分发）。

修改版本号：编辑 build_local_pods.sh 中的下载 URL 和版本号。

## 已知限制

1. **arm64 模拟器性能**：patch 后的二进制在模拟器上运行时，部分功能可能因缺少真机硬件加速（如 Neural Engine）而降级，但核心 OCR 功能正常工作
2. **__.SYMDEF 符号表**：原始 Google MLKit 的 ar archive 中 __.SYMDEF 可能包含不属于该 archive 的符号（来自合并构建），重新打包后这些符号会丢失，需要通过 stub 补充
3. **Mac Catalyst / 原生 macOS 为社区方案**：Google 官方未声明支持。原生 macOS（arm64 原生 + x86_64 Rosetta）已实测 TextRecognition 的 Latin、Chinese、Japanese、Korean、Devanagari 五种模型，以及 DigitalInkRecognition + MLKitMDD（经 `ModelManager` 从 dl.google.com 下载 en 模型 10/10 完成并识别手写笔画返回候选）；Catalyst（arm64 原生 + x86_64 Rosetta）已实测 TextRecognition 五种模型与 DigitalInkRecognition + MLKitMDD；iOS 模拟器已实测 TextRecognition Latin + Chinese（其他语言包与 DigitalInk 未在 iOS 模拟器单独回归）。GL/GPU 相关路径被桩为不支持，OCR 走 CPU/XNNPACK 正常。x86_64 的 Catalyst / macOS 切片由模拟器切片改写，识别结果可能与 arm64 有细微差异。
4. **原生 macOS UIKit 兼容层很薄**：只覆盖 MLKit OCR 路径实际用到的符号；若其它 MLKit 产品或未来版本引用了新的 UIKit API，需要在 `Shims/UIKit/UIKitShim.mm` 继续补方法。兼容层不注册名为 `UIKit` 的模块，宿主 macOS 代码不能用 `import UIKit`，应使用 shim 的 `UIImage(cgImage:)` 包装 CGImage。
5. **其他 MLKit 产品**：仓库内的 MLKitMDD 与 MLKitDigitalInkRecognition 已生成 `macos-arm64_x86_64` 切片并完成运行时验证（模型下载 + 识别）；FaceDetection、BarcodeScanning 等未包含在本仓库的 pod 未做验证，若将来加入需按同样方式补切片和可能缺失的 UIKit 选择器。

## 权利声明与许可证

本项目包含来自 **Google ML Kit** 的预构建二进制文件和模型文件，受以下版权和许可条款约束：

- **Google ML Kit Text Recognition** — Copyright 2025 Google LLC
- **Google ML Kit Common** — Copyright 2025 Google LLC
- **Google ML Kit Vision** — Copyright 2025 Google LLC
- **Google ML Kit Text Recognition Common** — Copyright 2025 Google LLC
- **Google ML Kit Digital Ink Recognition** — Copyright 2025 Google LLC
- **MLKitMDD** — Copyright 2025 Google LLC
- **MLImage** — Copyright 2025 Google LLC

预构建的 xcframework 二进制文件、OCR 模型文件（`LatinOCRResources/`）及相关资源均在 [Apache License, Version 2.0](https://www.apache.org/licenses/LICENSE-2.0) 下分发。

本项目对二进制文件应用了平台补丁（修改 LC_BUILD_VERSION）以支持 arm64 模拟器。这些补丁不改变原始库的功能，根据 Apache 许可证不构成演绎作品。


## 文件说明

```
+-- build_local_pods.sh          # 构建脚本
+-- LocalPods/                   # 构建产物
|   +-- Podfile                  # CocoaPods 配置模板
|   +-- MLKitCommon/
|   |   +-- MLKitCommon.podspec  # 二进制 podspec，链入 MLKitCommon framework 并依赖 MLKitAbseilStubs
|   |   +-- MLKitCommon.xcframework/ # 含真机/模拟器/Catalyst/原生 macOS 四类切片的二进制
|   +-- MLKitAbseilStubs/
|   |   +-- MLKitAbseilStubs.podspec # 桩文件 + macOS UIKit shim 的源码 podspec
|   |   +-- AbseilStubs.mm           # Abseil/GULOSLog/OpenGLES 桩 + NSBundle hook
|   |   +-- Shims/UIKit/UIKit.h      # 原生 macOS 极简 UIKit 头（UIImage/UIApplication/UIDevice/NSValue 分类）
|   |   +-- Shims/UIKit/UIKitShim.mm # 原生 macOS UIKit 兼容层实现
|   +-- MLImage/
|   |   +-- MLImage.podspec
|   |   +-- MLImage.xcframework/
|   +-- MLKitVision/
|   |   +-- MLKitVision.podspec
|   |   +-- MLKitVision.xcframework/
|   +-- MLKitTextRecognitionCommon/
|   |   +-- MLKitTextRecognitionCommon.podspec
|   |   +-- MLKitTextRecognitionCommon.xcframework/
|   +-- MLKitTextRecognition/
|   |   +-- MLKitTextRecognition.podspec  # 含 s.resources 配置
|   |   +-- Resources/LatinOCRResources.bundle/  # OCR 模型文件（扁平 .bundle 目录）
|   |   +-- MLKitTextRecognition.xcframework/
|   +-- MLKitMDD/
|   |   +-- MLKitMDD.podspec
|   |   +-- MLKitMDD.xcframework/
|   +-- MLKitDigitalInkRecognition/
|   |   +-- MLKitDigitalInkRecognition.podspec
|   |   +-- Resources/MLKitDigitalInkRecognition_resource.bundle/ # 资源文件（扁平 .bundle 目录）
|   |   +-- MLKitDigitalInkRecognition.xcframework/
+-- example/                     # 测试项目
|   +-- ocrexample/              # iOS 示例 app
|   |   +-- ocrexample/
|   |   |   +-- ContentView.swift       # OCR 测试界面
|   |   |   +-- ocrexampleApp.swift
|   |   +-- ocrexample.xcodeproj/
+-- NOTICES
```
