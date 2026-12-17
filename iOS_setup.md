# MMKV for iOS/macOS
MMKV is an **efficient**, **small**, **easy-to-use** mobile key-value storage framework used in the WeChat application. It's currently available on **Android**, **iOS/macOS**, **Windows**, **POSIX** and **HarmonyOS NEXT**.

## Getting Started

### Prerequisites

* The minimum deployment targets for MMKV 2.5.0 are iOS 15.0, macOS 10.15, watchOS 9.0, tvOS 15.0, and visionOS 1.0.
* Swift Package Manager requires a Swift 6.2 or newer toolchain for this package.

### Installation

Choose a [published release](https://github.com/Tencent/MMKV/releases). The examples below use `2.5.0` in Swift Package Manager and the matching Git tag `v2.5.0` in CocoaPods.

* **Swift Package Manager (recommended)**

  1. In Xcode, choose **File → Add Package Dependencies…** and enter `https://github.com/Tencent/MMKV.git`.
  2. Choose **Up to Next Major Version** starting at `2.5.0`, then click **Add Package**.
  3. Add `MMKV` to your app or watchOS target. For an app extension, choose `MMKVAppExtension` (dynamic) or `MMKVAppExtension-static` (static).
  4. Use `import MMKV` in Swift or `#import <MMKV/MMKV.h>` in Objective-C. Both app extension products use the `MMKVAppExtension` module.

  If you use `Package.swift`, add this entry to the package’s `dependencies` array.

  ```swift
  .package(url: "https://github.com/Tencent/MMKV.git", from: "2.5.0")
  ```

  Add `.product(name: "MMKV", package: "MMKV")` to your app target’s `dependencies` array.

* **CocoaPods from Git**

  [Install CocoaPods](https://guides.cocoapods.org/using/getting-started.html) and add both pods to your Podfile. Replace `YourApp` with your target name. Pin `MMKVCore` and `MMKV` to the same Git tag so CocoaPods fetches both from the same release.

  ```ruby
  mmkv_source = { :git => 'https://github.com/Tencent/MMKV.git', :tag => 'v2.5.0' }

  target 'YourApp' do
    pod 'MMKVCore', mmkv_source
    pod 'MMKV', mmkv_source
  end
  ```

  In each target that uses MMKV, include `pod 'MMKVCore', mmkv_source` and the matching pod from the table.

  | Target | Podfile | Swift | Objective-C |
  | --- | --- | --- | --- |
  | App | `pod 'MMKV', mmkv_source` | `import MMKV` | `#import <MMKV/MMKV.h>` |
  | iOS App Extension | `pod 'MMKVAppExtension', mmkv_source` | `import MMKVAppExtension` | `#import <MMKVAppExtension/MMKV.h>` |
  | watchOS Extension | `pod 'MMKVWatchExtension', mmkv_source` | `import MMKVWatchExtension` | `#import <MMKVWatchExtension/MMKV.h>` |

  Run `pod install` in the directory containing your Podfile, then open the generated `.xcworkspace` in Xcode.

* **Via Carthage:** 
  1. Install [Carthage](https://github.com/Carthage/Carthage#installing-carthage);
  2. Edit your Cartfile, add `github "Tencent/MMKV"`;
  3. Open the terminal, `cd` to your project directory, run `carthage update`;
  4. Drag `MMKV.framework` from the appropriate platform directory in `Carthage/Build/` to the `Linked Binary and Libraries` section of your Xcode project’s `Build Phases` settings;
  5. On your application target's `Build Phases` settings tab, click the "+" icon and choose `New Run Script Phase`. Create a Run Script with  `carthage copy-frameworks`, add the paths to the framework under `Input Files`: `$(SRCROOT)/Carthage/Build/iOS/MMKV.framework`, and add the paths to the copied frameworks to the `Output Files`: `$(BUILT_PRODUCTS_DIR)/$(FRAMEWORKS_FOLDER_PATH)/MMKV.framework`;
  6. Add `#import <MMKV/MMKV.h>` to your source file and we are done.
  
  **Note:** Carthage has trouble building multi schemes. If you want to use MMKV in AppExtensions, you should choose other methods.
  
* **Via Dynamic Framework**: 
  1. Getting source code from the git repository:
     - `git clone https://github.com/Tencent/MMKV.git`
  2. Drag `MMKV.xcodeproj` in `iOS/MMKV/` into your project;
  3. Add `MMKV.framework` to the `Embedded Binaries` section of your Xcode project's `General settings`; **Note that there are two frameworks here and the dynamic one should be chosen. You can check it at `Build Phases`->`Target Dependencies`. The right one is `MMKV` while `MMKV Static` is used for static lib.** 
  4. Accordingly replace the `MMKV.framework` with `MMKVAppextension.framework` for AppExtension, and `MMKVWatchExtension.framework` for WatchExtension.
  5. Add `#import <MMKV/MMKV.h>` to your source file and we are done.

  **Note:** If you are pretty sure that encryption is not needed, you can turn on the preprocess directive `MMKV_DISABLE_CRYPT` in `Core/MMKVPredef.h` to save some binary size.

* **Via Static Framework:**
  1. Getting source code from git repository:
     - `git clone https://github.com/Tencent/MMKV.git`
  2. Drag `MMKV.xcodeproj ` in `iOS/MMKV/` into your project;
  3. Add `MMKV Static` to the `Target Dependencies` section of your Xcode project's `Build Phases` settings;
  4. Add `libMMKV Static.a`, `libz.tbd` to the `Linked Binary and Libraries` section of your Xcode project's `Build Phases` settings;
  5. Add `-ObjC` to the `Other Linker Flags` section of your Xcode project's `Build Settings`.
  6. Add `#import <MMKV/MMKV.h>` to your source file and we are done.
  7. If you want to use MMKV for AppExtensions, you should link them as dynamic frameworks as written above.

  **Note:** If you are pretty sure that encryption is not needed, you can turn on the preprocess directive `MMKV_DISABLE_CRYPT` in `Core/MMKVPredef.h` to save some binary size.

## What's Next

* [iOS / macOS Tutorials](iOS_tutorial).
* [iOS Performance](iOS_benchmark).
