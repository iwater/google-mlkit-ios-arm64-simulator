# Google ML Kit Text Recognition - arm64 iOS Simulator / Mac Catalyst / Native macOS Patch

## Background

Google ML Kit's iOS SDK (MLKitTextRecognition, etc.) distributed via CocoaPods explicitly excludes the arm64 simulator architecture:

```ruby
pod_target_xcconfig: {
  "EXCLUDED_ARCHS[sdk=iphonesimulator*]": "arm64"
}
```

When running iOS Simulator from Xcode on Apple Silicon Macs (M1/M2/M3/M4), these libraries cannot be linked. The original binaries only support arm64 device and x86_64 simulator (Intel Mac), lacking arm64 simulator support.

Likewise, Google ML Kit ships no Mac Catalyst (platform=6) slice, so Catalyst targets are rejected by Xcode's linker. This project also emits an `ios-arm64_x86_64-maccatalyst` slice (native arm64 + x86_64 via Rosetta).

Native macOS (AppKit/SwiftUI, platform=1) has no official slice either. This project additionally emits a `macos-arm64_x86_64` slice and bundles a minimal UIKit compatibility shim (`Shims/UIKit` inside `MLKitAbseilStubs`) covering the small set of UIKit symbols referenced by the prebuilt MLKit objects (`UIImage`/`UIApplication`/`UIDevice`, etc.).

## Overview

This solution patches Mach-O binary files by modifying the `LC_BUILD_VERSION` load command, rewriting the platform identifier to the target platform (iOS Simulator=7 / Mac Catalyst=6 / native macOS=1). This makes the Xcode linker accept these libraries for the corresponding platform.

The final output is an `.xcframework` containing four slices:
- **ios-arm64** — device, original arm64 slice (platform=2)
- **ios-arm64_x86_64-simulator** — patched arm64 (platform=7) + original x86_64 simulator (platform=7)
- **ios-arm64_x86_64-maccatalyst** — arm64 from the device slice retagged to 6 + x86_64 from the simulator slice retagged 7→6
- **macos-arm64_x86_64** — native macOS: arm64 from the device slice 2→1 + x86_64 from the simulator slice 7→1, with minos/sdk rewritten to 13.0

### Platform Support Comparison

| Platform / Architecture | Official MLKit (Before) | This Patch (After) | Modification & Impact |
|:---|:---:|:---:|:---|
| **iOS Physical Device** (`arm64`) | ✅ Works | ✅ Works | **None** (Uses Google's original unmodified binary slice) |
| **Intel Mac Simulator** (`x86_64`) | ✅ Works | ✅ Works | **None** (Uses Google's original unmodified binary slice) |
| **Apple Silicon Simulator** (`arm64`) | ❌ Linker Error | ✅ Works | **Enabled** (Patched platform identifier & resolved symbol stubs) |
| **Mac Catalyst** (`arm64`) | ❌ Linker Error | ✅ Works | **Enabled** (Device slice platform 2→6 + Catalyst symbol/resource shims) |
| **Mac Catalyst** (`x86_64`) | ❌ Linker Error | ✅ Works (Rosetta) | **Enabled** (Simulator slice platform 7→6; output may differ slightly from arm64) |
| **Native macOS** (`arm64`) | ❌ Linker Error | ✅ Works | **Enabled** (Device slice platform 2→1 + minimal UIKit shim/resource shims) |
| **Native macOS** (`x86_64`) | ❌ Linker Error | ✅ Works (Rosetta) | **Enabled** (Simulator slice platform 7→1; output may differ slightly from arm64) |

## Technical Details

### 1. Mach-O Platform Identifier

Every Mach-O binary contains an `LC_BUILD_VERSION` load command with a `platform` field that determines the execution environment:

| Value | Constant | Meaning |
|-------|----------|---------|
| 1 | PLATFORM_MACOS | macOS |
| 2 | PLATFORM_IOS | iOS device |
| 6 | PLATFORM_MACCATALYST | Mac Catalyst |
| 7 | PLATFORM_IOSSIMULATOR | iOS Simulator |

The Xcode linker checks the `platform` field of all input binaries during build. If a device library (platform=2) is used in a simulator build (requiring platform=7), the linker rejects it.

### 2. Binary Format Variants

MLKit framework binaries come in several formats:

| Format | Description | Handling |
|--------|-------------|----------|
| Fat binary (universal) | Contains multiple architecture slices (e.g. x86_64 + arm64) | Extract each arch with `lipo -thin`, process separately |
| ar archive | Static library archive containing multiple .o object files | Unpack, patch each .o individually, repack |
| Pure Mach-O | Single-architecture dynamic library or object file | Patch directly with vtool |

### 3. ar archive Special Handling

Most MLKit frameworks (MLKitCommon, MLKitVision, MLKitTextRecognition) use the ar archive format (static libraries). These archives contain hundreds of .o object files internally.

Processing workflow:
1. Extract arm64 slice from fat binary using `lipo -thin arm64`
2. Extract object files one by one using `ar p`, assigning unique sequential names (e.g. `obj_00000.o`) to avoid overwrites
3. Patch each .o file's platform tag using vtool
4. Repack into a static library using `libtool -static`

**Important notes:**
- ar archives contain duplicate-named object files (e.g. `globals.o`). Using `ar x` would overwrite them, causing symbol loss. Extract with unique sequential names instead.
- Some archives include a `__.SYMDEF` symbol table file. Remove it during repacking to avoid archive format corruption.
- Use `libtool -static` instead of `ar rcs` for repacking for better compatibility.

### 4. Missing LC_BUILD_VERSION

MLKitTextRecognitionCommon binaries lack `LC_BUILD_VERSION` or `LC_VERSION_MIN_IPHONEOS` load commands. Platform information must be added with vtool first, otherwise `xcodebuild -create-xcframework` cannot identify the target platform.

### 5. Missing Symbol Handling

The prebuilt MLKitCommon xcframework references symbols defined in other libraries:
- `GULOSLogBasic` / `GULOSLogError` — logging functions from GoogleUtilities
- `MLKITx_absl::*` — abseil-cpp C++ symbols in a custom `MLKITx` namespace

To resolve this without forcing developers to add stubs manually in their host app, the builder automatically bundles a secondary source-code Pod called `MLKitAbseilStubs` which includes `AbseilStubs.mm` compiled under `(TARGET_OS_SIMULATOR && defined(__arm64__)) || TARGET_OS_MACCATALYST || (TARGET_OS_OSX && !TARGET_OS_MACCATALYST)` (the native macOS UIKit shim sources live in the same pod under `Shims/UIKit/`). `MLKitCommon` declares a dependency on `MLKitAbseilStubs`, allowing CocoaPods to link these missing stubs automatically during compilation.

### 6. Mac Catalyst Notes

- **Platform tag**: arm64 reuses the device slice (2→6); x86_64 reuses the simulator slice (7→6). `xcodebuild -create-xcframework` classifies platform=6 as `ios-arm64_x86_64-maccatalyst` automatically.
- **OpenGL ES link-time stubs**: the Mac Catalyst SDK ships no OpenGLES link stubs, yet the prebuilt `MLKitTextRecognitionCommon` still references `CVOpenGLESTextureCache*` and `EAGLContext`. The Catalyst block of `MLKitAbseilStubs` provides stubs returning "unsupported" and uses an `EAGLContextStub` class with an `_OBJC_CLASS_$_EAGLContext` symbol alias, avoiding a duplicate class against the OpenGLES.framework loaded at runtime. OCR does not use the GL path.
- **GULOSLog\***: GoogleUtilities on Catalyst already defines `GULOSLogBasic/GULOSLogError`, so the stubs skip them under Catalyst to avoid duplicate symbols in static linkage.
- **Model resource path**: MLKit resolves the model directory via `[[NSBundle bundleForClass:MLKTextRecognizer] bundleURL]` + `LatinOCRResources.bundle`. On iOS flat bundles resources live at the `.app` root; on Catalyst they live under `Contents/Resources`, so the computed path does not exist and MLKit throws `Invalid model path.`. The stub hooks `+[NSBundle bundleForClass:]` under Catalyst and, only for `MLK*` classes, returns a bundle rooted at `resourceURL`; all other callers are untouched.
- **Resource bundle layout**: the MLKit engine reads model files directly from the flat `OCRResources.bundle/` root. The podspecs therefore use `s.resources = ["Resources/LatinOCRResources.bundle"]` instead of `resource_bundles` (which produces a nested `Contents/Resources/...` layout under Catalyst), giving the same flat layout on iOS, simulator, Catalyst, and native macOS; `MLKitDigitalInkRecognition_resource` is handled the same way.

### 7. Native macOS Notes

- **Platform tag**: arm64 comes from the device slice (2→1) and x86_64 from the simulator slice (7→1); `xcodebuild -create-xcframework` classifies them as `macos-arm64_x86_64`. The python `.o` patcher also rewrites minos/sdk to 13.0 (`vtool` often fails on object files with "not enough space to hold load commands"), avoiding linker "built for newer macOS version" warnings.
- **Small missing surface**: an undefined-symbol audit of the MLKit arm64 slices shows the UIKit references are only 4 classes (`UIImage`, `UIApplication`, `UIDevice`) and 7 C symbols (4 `UIApplication*Notification` names, `UIBackgroundTaskInvalid`, `UIImagePNGRepresentation`, `UIImageJPEGRepresentation`), plus the OpenGLES stubs already handled for Catalyst. No CoreTelephony/AddressBook or other iOS-only framework references. All other dependencies (Accelerate, AVFoundation, CoreGraphics, CoreImage, CoreMedia, CoreVideo, CoreLocation, LocalAuthentication, Network, Foundation) exist in the macOS SDK.
- **Minimal UIKit compatibility shim** (`MLKitAbseilStubs/Shims/UIKit/UIKit.h` + `UIKitShim.mm`, compiled only under `TARGET_OS_OSX && !TARGET_OS_MACCATALYST`):
  - `UIImage`: wraps `CGImage` + `imageOrientation` + `scale` + `size`; `UIImagePNG/JPEGRepresentation` implemented with ImageIO; MLKitVision takes the CoreGraphics path using `CGImage`/`imageOrientation`.
  - `UIApplication`: `sharedApplication`, `applicationState`, notification-name constants; `beginBackgroundTask*` returns incrementing valid task IDs (it must NOT return `UIBackgroundTaskInvalid` — without a valid ID, MLKitMDD's foreground download service stalls model downloads at 0/10 with no error), no-op `endBackgroundTask:`, `backgroundTimeRemaining`.
  - `UIDevice`: safe defaults (`model=Mac`, `systemName=macOS`, `systemVersion`, etc.) plus `batteryState`/`batteryLevel`/`batteryMonitoringEnabled` (MLKitCommon's Clearcut analytics `isUnplugged` reads them; missing selectors throw).
  - `NSValue` geometry category: iOS UIKit adds `valueWithCGPoint:`/`CGPointValue` etc. to `NSValue` (macOS Foundation does not); `MLKVisionKitTextRecognizer buildCornerPoints:` calls them at runtime, so the shim adds CGPoint/CGSize/CGRect/CGAffineTransform variants.
  - The OpenGLES stubs and the `+[NSBundle bundleForClass:]` → `resourceURL` hook are shared with Catalyst (native macOS resources also live under `Contents/Resources`).
- **GULOSLog stubs only compile for arm64 simulator** (`#if TARGET_OS_SIMULATOR`); GoogleUtilities on Catalyst and native macOS provides the real implementations, avoiding duplicate symbols in static linkage.
- **Header-only, no UIKit module**: the `MLKitAbseilStubs` podspec exposes `<UIKit/UIKit.h>` via `s.osx.public_header_files = ["Shims/UIKit/UIKit.h"]` and `header_mappings_dir = "Shims"`, so `MLImage`/`MLKitVision` public headers and Swift modules compile. It is deliberately not registered as a module named `UIKit`, so the host app's `#if canImport(UIKit)` stays false on macOS (otherwise asset-catalog generated code would reference `UIColor` and other missing types). Host Swift code on macOS must **not** `import UIKit`; use the shim `UIImage(cgImage:)` (visible through the MLKit modules) to wrap a `CGImage` from `NSImage`/`CGContext` and pass it to `VisionImage(image:)` / `MLImage(image:)`.
- **Platform-aware podspecs**: all binary pods use `s.platforms = { :ios => "15.5", :osx => "13.0" }`; frameworks are split into `s.ios.frameworks` (with UIKit) and `s.osx.frameworks` (without UIKit). Flat resource bundles from `s.resources` also land in `Contents/Resources/<Xxx>Resources.bundle/` on macOS.
- **Host Podfile**: use `platform :osx, '13.0'` and the same pod list as iOS (no extra pod). `post_install` must set `MACOSX_DEPLOYMENT_TARGET = 13.0` on pod targets (third-party pods such as GoogleUtilities/GTM declare macOS minimums below Xcode 27's supported 12.0+ range) and delete `EXCLUDED_ARCHS[sdk=macosx*]`.

## Build Flow

```
Original fat binary (x86_64 + arm64)
        |
        |-- lipo -thin arm64 --> arm64 slice --+--> device (keep platform=2; insert 2 when missing)
        |                                      +--> sim arm64 (platform -> 7)
        |                                      +--> catalyst arm64 (platform -> 6)
        |                                      +--> macos arm64 (platform -> 1, minos/sdk 13.0)
        |                     ar archives: patch each .o, then repack with libtool -static
        |
        |-- lipo -thin x86_64 --> x86_64 slice --+--> sim x86_64 (original platform=7)
                                                +--> catalyst x86_64 (platform 7 -> 6)
                                                +--> macos x86_64 (platform 7 -> 1, minos/sdk 13.0)
        v
merge sim / catalyst / macos each as arm64 + x86_64
        v
xcodebuild -create-xcframework (device + simulator + maccatalyst + macos slices)
        v
Final .xcframework (arm64 device + arm64/x86_64 simulator + arm64/x86_64 Mac Catalyst + arm64/x86_64 native macOS)
```

## Dependencies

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

## Usage

### Option 1: Private Spec Repo Integration (GitHub Hosted - Recommended)

This is the most elegant way to integrate. You upload the built binary `.zip` compressed files to GitHub Releases, and use a lightweight private Specs repository to host the podspecs. It keeps your host project's `Podfile` completely clean and **eliminates the need** to modify the `podspec` of any custom React Native modules for simulator debugging.

#### Setup Steps:
1. **Generate Release Files**: Run `./build_local_pods.sh`. This automatically generates:
   - `Releases/`: Contains all packaged `.xcframework.zip` binary archives.
   - `Specs/`: Contains the CocoaPods-compliant custom Specs directory structure for both `MLKitCommon` and `MLKitAbseilStubs` pointing to GitHub.
2. **Publish Binaries**: Create a Release (e.g. `v1.0.3`, matching `GITHUB_TAG` in the script) in your GitHub binary hosting repository and upload all the `.xcframework.zip` files from the `Releases/` directory.
3. **Push Specs Repo**: Create a lightweight Specs repository on GitHub (e.g. `google-mlkit-ios-arm64-simulator-specs`), initialize the local `Specs/` directory as a Git repo, add your files, and push it.
4. **Host App `Podfile` Integration**:
   Add your private source at the top of your host project's `Podfile`, then declare dependencies as usual:
   ```ruby
   source 'https://github.com/iwater/google-mlkit-ios-arm64-simulator-specs.git' # Your private specs repo URL
   source 'https://cdn.cocoapods.org/' # Official source as fallback

   target 'YourApp' do
     # Include your React Native module or MLKit directly.
     # CocoaPods will automatically pull the patched, simulator-compatible packages (MLKitCommon + MLKitAbseilStubs) from your private specs source.
     pod 'react-native-nitro-text-recognition', :path => '../modules/react-native-nitro-text-recognition'
   end
   ```

### Using with Mac Catalyst

1. Enable `SUPPORTS_MACCATALYST = YES` on the host app target; if Xcode asks for a separate Catalyst bundle identifier, configure `PRODUCT_BUNDLE_IDENTIFIER` (or `DERIVE_MACCATALYST_PRODUCT_BUNDLE_IDENTIFIER`).
2. The `Podfile` is identical to iOS (same private spec source); after `pod install`, CocoaPods automatically selects the `ios-arm64_x86_64-maccatalyst` slice for Catalyst targets.
3. Build with `-destination 'platform=macOS,variant=Mac Catalyst'`; verified on native arm64 and on x86_64 via Rosetta.
4. Model resources are copied by the podspec's `s.resources` into `Contents/Resources/<Script>OCRResources.bundle/` (flat layout); no extra host script needed.

### Using with Native macOS

Native macOS (AppKit/SwiftUI target, not Catalyst) uses the same private spec source or local LocalPods with the same pod list as iOS:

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
// Note: do NOT `import UIKit` on macOS; UIImage comes from the MLKitAbseilStubs shim
let uiImage = UIImage(cgImage: cgImage)!   // CGImage from NSImage/CGContext
let visionImage = VisionImage(image: uiImage)
visionImage.orientation = uiImage.imageOrientation
let recognizer = TextRecognizer.textRecognizer()
recognizer.process(visionImage) { text, error in
    print(text?.text ?? "")
}
```

1. Use a native macOS target (`SDKROOT = macosx`, `MACOSX_DEPLOYMENT_TARGET = 13.0`); do not enable Catalyst.
2. After `pod install`, CocoaPods picks the `macos-arm64_x86_64` slice automatically; the `<UIKit/UIKit.h>` text header from `MLKitAbseilStubs` is added to header search paths with no extra setup.
3. Verified with `-destination 'platform=macOS'`: arm64 native and x86_64 via Rosetta both complete Latin / Chinese OCR; model resources are copied by `s.resources` to `Contents/Resources/<Script>OCRResources.bundle/`.
4. iOS and macOS targets can coexist in the same project (each with its own platform and the same pods).

### Option 2: Local LocalPods Integration

1. Copy the `LocalPods/` directory to your project root
2. Copy the Podfile to your project root, change `target 'YourApp'` to your actual target name
3. Run `pod install`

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
  # Include local pods for multi-language OCR if needed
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
      # Required for a native macOS target
      config.build_settings['MACOSX_DEPLOYMENT_TARGET'] = '13.0'
      config.build_settings.delete 'EXCLUDED_ARCHS[sdk=macosx*]'
    end
  end
end
```


### Option 3: Manual Integration

Drag the following 11 `.xcframework` files directly into your Xcode project:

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

Ensure `EXCLUDED_ARCHS[sdk=iphonesimulator*] = arm64` is NOT set in Build Settings.

**Manual integration requires additional steps:**
- Add all source dependencies via SPM or manually (GoogleUtilities, GTMSessionFetcher, etc.)
- Drag and add the `AbseilStubs.mm` source file from `LocalPods/MLKitAbseilStubs` into your Xcode project (to resolve missing `MLKITx_absl` symbol stubs)
- Package `Resources/*OCRResources/` directories from each language pack as corresponding `.bundle` files and add them to the app bundle.

## Rebuilding

To rebuild (e.g. when updating versions), run:

```bash
./build_local_pods.sh
```

The script automatically downloads the specified framework versions, prepares the flat resource bundles, generates the UIKit shim sources, patches platform identifiers (simulator 7 / Catalyst 6 / native macOS 1), generates xcframeworks with all four slices, podspecs, Specs and Releases zips.

> When publishing a new version, keep `GITHUB_TAG` in sync (default `v1.0.3`), upload the zips under `Releases/` to that GitHub Release, and push `Specs/` to the specs repository (the native macOS shim sources `Shims/UIKit/*` ship inside `MLKitCommon.xcframework.zip`).

To change versions: edit the download URLs and version numbers in `build_local_pods.sh`.

## Known Limitations

1. **arm64 Simulator Performance**: Patched binaries may have degraded features on simulator due to missing hardware acceleration (e.g. Neural Engine), but core OCR functionality works correctly.
2. **__.SYMDEF Symbol Table**: The original Google MLKit ar archives may contain `__.SYMDEF` entries referencing symbols from other archives (from merged builds). These symbols are lost after repacking and must be supplemented via stubs.
3. **Mac Catalyst and native macOS are community workarounds**: Google does not officially list either as supported. On native macOS (arm64 native + x86_64 Rosetta), TextRecognition has been runtime-tested with Latin, Chinese, Japanese, Korean, and Devanagari models, plus DigitalInkRecognition + MLKitMDD (downloaded the English model via `ModelManager` from dl.google.com to 10/10 and recognized an ink stroke into candidates). Catalyst (arm64 native + x86_64 Rosetta) has been runtime-tested with all five TextRecognition models plus DigitalInkRecognition + MLKitMDD; the iOS simulator was runtime-tested with TextRecognition Latin + Chinese (other language packs and DigitalInk were not separately regressed on the iOS simulator). GL/GPU paths are stubbed as unsupported while OCR runs on CPU/XNNPACK. The x86_64 Catalyst/macOS slices are retagged x86_64 simulator builds, so recognition output may differ slightly from arm64.
4. **The native macOS UIKit shim is thin**: it only covers symbols used by the MLKit OCR path; other MLKit products or future versions referencing additional UIKit APIs would need more methods in `Shims/UIKit/UIKitShim.mm`. It does not register a module named `UIKit`, so host macOS code cannot `import UIKit`; wrap `CGImage` with the shim's `UIImage(cgImage:)` instead.
5. **Other MLKit products**: MLKitMDD and MLKitDigitalInkRecognition (in this repo) now include `macos-arm64_x86_64` slices and have been runtime-verified (model download + recognition). FaceDetection, BarcodeScanning, etc. are not bundled in this repo and are untested; adding them would require the same slicing plus any missing UIKit selectors in the shim.

## Attribution & License

This project contains prebuilt binaries and model files from **Google ML Kit**, which are subject to the following copyright and license terms:

- **Google ML Kit Text Recognition** — Copyright 2025 Google LLC
- **Google ML Kit Common** — Copyright 2025 Google LLC
- **Google ML Kit Vision** — Copyright 2025 Google LLC
- **Google ML Kit Text Recognition Common** — Copyright 2025 Google LLC
- **Google ML Kit Digital Ink Recognition** — Copyright 2025 Google LLC
- **MLKitMDD** — Copyright 2025 Google LLC
- **MLImage** — Copyright 2025 Google LLC

The prebuilt xcframework binaries, OCR model files (`LatinOCRResources/`), and associated resources are distributed under the [Apache License, Version 2.0](https://www.apache.org/licenses/LICENSE-2.0).

This project applies platform patches (LC_BUILD_VERSION modification) to enable arm64 simulator support. These patches do not alter the functionality of the original libraries and are not considered derivative works under the Apache License.


## File Structure

```
+-- build_local_pods.sh              # Build script
+-- LocalPods/                       # Build artifacts
|   +-- Podfile                      # CocoaPods config template
|   +-- MLKitCommon/
|   |   +-- MLKitCommon.podspec      # Binary podspec linking MLKitCommon framework and MLKitAbseilStubs
|   |   +-- MLKitCommon.xcframework/ # Device/simulator/Catalyst/native macOS slices
|   +-- MLKitAbseilStubs/
|   |   +-- MLKitAbseilStubs.podspec # Source podspec for stubs + macOS UIKit shim
|   |   +-- AbseilStubs.mm           # Abseil/GULOSLog/OpenGLES stubs + NSBundle hook
|   |   +-- Shims/UIKit/UIKit.h      # Native macOS minimal UIKit header (UIImage/UIApplication/UIDevice/NSValue category)
|   |   +-- Shims/UIKit/UIKitShim.mm # Native macOS UIKit compatibility shim implementation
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
|   |   +-- MLKitTextRecognition.podspec  # With s.resources config
|   |   +-- Resources/LatinOCRResources.bundle/  # OCR model files (flat .bundle dir)
|   |   +-- MLKitTextRecognition.xcframework/
|   +-- MLKitMDD/
|   |   +-- MLKitMDD.podspec
|   |   +-- MLKitMDD.xcframework/
|   +-- MLKitDigitalInkRecognition/
|   |   +-- MLKitDigitalInkRecognition.podspec
|   |   +-- Resources/MLKitDigitalInkRecognition_resource.bundle/ # Resource files (flat .bundle dir)
|   |   +-- MLKitDigitalInkRecognition.xcframework/
+-- example/                         # Test project
|   +-- ocrexample/                  # iOS sample app
|   |   +-- ocrexample/
|   |   |   +-- ContentView.swift   # OCR test interface
|   |   |   +-- ocrexampleApp.swift
|   |   +-- ocrexample.xcodeproj/
+-- NOTICES
```
