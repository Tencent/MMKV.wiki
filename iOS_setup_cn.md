# MMKV for iOS/macOS
MMKV 是基于 mmap 内存映射的 key-value 组件，底层序列化/反序列化使用 protobuf 实现，性能高，稳定性强。从 2015 年中至今在微信上使用，其性能和稳定性经过了时间的验证。近期也已移植到 Android / macOS / Windows / POSIX / HarmonyOS NEXT 平台，一并开源。

## iOS/macOS 安装指南

### 基本要求

* MMKV 2.5.0 最低支持 iOS 15.0、macOS 10.15、watchOS 9.0、tvOS 15.0 和 visionOS 1.0。
* 通过 Swift Package Manager 安装时，需要使用 Swift 6.2 或更高版本的工具链。

### 安装引入

请从[已发布的版本](https://github.com/Tencent/MMKV/releases)中选择所需版本。以下示例中，Swift Package Manager 使用版本号 `2.5.0`，CocoaPods 使用对应的 Git 标签 `v2.5.0`。

* **Swift Package Manager（推荐）**

  1. 在 Xcode 中选择 **File → Add Package Dependencies…**，输入 `https://github.com/Tencent/MMKV.git`。
  2. 选择 **Up to Next Major Version**，将最低版本设为 `2.5.0`，然后点击 **Add Package**。
  3. 为 App 或 watchOS target 选择 `MMKV`。为 App Extension 选择动态库 `MMKVAppExtension` 或静态库 `MMKVAppExtension-static`。
  4. 在 Swift 中使用 `import MMKV`，在 Objective-C 中使用 `#import <MMKV/MMKV.h>`。两种 App Extension 产品的模块名都是 `MMKVAppExtension`。

  如果使用 `Package.swift`，在包的 `dependencies` 数组中添加以下依赖。

  ```swift
  .package(url: "https://github.com/Tencent/MMKV.git", from: "2.5.0")
  ```

  在 App target 的 `dependencies` 数组中添加 `.product(name: "MMKV", package: "MMKV")`。

* **通过 CocoaPods 从 Git 安装**

  [安装 CocoaPods](https://guides.cocoapods.org/using/getting-started.html) 后，在 Podfile 中添加以下两个依赖，将 `YourApp` 替换为你的 target 名称。`MMKVCore` 和 `MMKV` 应使用同一个 Git 标签，确保两者来自同一版本。

  ```ruby
  mmkv_source = { :git => 'https://github.com/Tencent/MMKV.git', :tag => 'v2.5.0' }

  target 'YourApp' do
    pod 'MMKVCore', mmkv_source
    pod 'MMKV', mmkv_source
  end
  ```

  每个使用 MMKV 的 target 都需要添加 `pod 'MMKVCore', mmkv_source`，再根据下表添加对应的依赖。

  | Target | Podfile | Swift | Objective-C |
  | --- | --- | --- | --- |
  | App | `pod 'MMKV', mmkv_source` | `import MMKV` | `#import <MMKV/MMKV.h>` |
  | iOS App Extension | `pod 'MMKVAppExtension', mmkv_source` | `import MMKVAppExtension` | `#import <MMKVAppExtension/MMKV.h>` |
  | watchOS Extension | `pod 'MMKVWatchExtension', mmkv_source` | `import MMKVWatchExtension` | `#import <MMKVWatchExtension/MMKV.h>` |

  在 Podfile 所在目录运行 `pod install`，然后用 Xcode 打开生成的 `.xcworkspace`。

* **通过 Carthage：** 
  1. 安装 [Carthage](https://github.com/Carthage/Carthage#installing-carthage)；
  2. 打开 Cartfile, 添加 `github "Tencent/MMKV"`；
  3. 打开命令行, `cd` 到你的 project 目录, 输入 `carthage update`；
  4. 将 `Carthage/Build/` 目录下的 `MMKV.framework` 拖到你的项目工程配置的 `Build Phases` -> `Linked Binary and Libraries` 里面；
  5. 点击你的项目工程配置的 `Build Phases` 中 "+" 按钮，选择 `New Run Script Phase`。在创建的脚本中输入 `carthage copy-frameworks`, 并在 `Input Files ` 中添加路径 `$(SRCROOT)/Carthage/Build/iOS/MMKV.framework`, 在 `Output Files` 中添加路径  `$(BUILT_PRODUCTS_DIR)/$(FRAMEWORKS_FOLDER_PATH)/MMKV.framework`；
  6. 添加头文件 `#import <MMKV/MMKV.h>`，就可以愉快地开始你的 MMKV 之旅了。

  **注意：** Carthage 对于多个 scheme 未能很好地支持，如果你打算在 Extension 里使用 MMKV，建议使用其他方式集成。

* **通过动态库**: 
  1. 获取 MMKV 源码：
     - `git clone https://github.com/Tencent/MMKV.git`
  2. 把 `iOS/MMKV/` 目录下的 `MMKV.xcodeproj` 拖到你的项目里；
  3. 在你的项目工程配置的 `General settings` -> `Embedded Binaries` 添加 `MMKV.framework`； **注意这里有两个库，要选择动态库那个；**
  4. 相应地，如果是 AppExtension 则添加 `MMKVAppextension.framework`，如果是 WatchExtension 则添加 `MMKVWatchExtension.framework`；
  5. 添加头文件 `#import <MMKV/MMKV.h>`，就可以愉快地开始你的 MMKV 之旅了。

  **注:** 如果你确定不需要加密功能，你可以在`Core/MMKVPredef.h` 文件中打开宏`MMKV_DISABLE_CRYPT`，以减小一些二进制大小。

* **通过静态库:**
  1. 获取 MMKV 源码：
     - `git clone https://github.com/Tencent/MMKV.git`
  2. 把 `iOS/MMKV/` 目录下的 `MMKV.xcodeproj` 拖到你的项目里；
  3. 在你的项目工程配置的 `Build Phases` ->  `Target Dependencies` 添加 `libMMKV Static.a`； **注意这里有两个库，要选择静态库那个；**
  4. 在你的项目工程配置的 `Build Phases` -> `Linked Binary and Libraries` 添加 `libMMKV Static.a` 和 `libz.tbd`；
  5. 在你的项目工程配置的 `Build Settings` ->  `Other Linker Flags` 添加 `-ObjC`；
  6. 添加头文件 `#import <MMKV/MMKV.h>`，就可以愉快地开始你的 MMKV 之旅了；
  7.  如果你想在 AppExtension 或 WatchExtension 里使用 MMKV，你应该用动态库的形式集成。

  **注:** 如果你确定不需要加密功能，你可以在`Core/MMKVPredef.h` 文件中打开宏`MMKV_DISABLE_CRYPT`，以减小一些二进制大小。

## 下一步

* [iOS / macOS 使用文档](iOS_tutorial_cn)
* [iOS 性能对比](iOS_benchmark_cn)
