# MMKV for iOS
MMKV 是基于 mmap 内存映射的 key-value 组件，底层序列化/反序列化使用 protobuf 实现，性能高，稳定性强。从 2015 年中至今，在 iOS 微信上使用已有近 3 年，其性能和稳定性经过了时间的验证。近期也已移植到 Android 平台，一并开源.

## iOS 安装指南

### 基本要求

* MMKV 支持 iOS 8 以上
* MMKV 需使用 Xcode 9.0 以上进行编译

### 安装引入

* **通过 CocoaPods：**（推荐）
  1. 安装 [CocoaPods](https://guides.CocoaPods.org/using/getting-started.html)；
  2. 打开命令行, `cd` 到你的项目工程目录, 输入 `pod repo update` 让 CocoaPods 感知最新的 MMKV 版本；
  3. 打开 Podfile, 添加 `pod 'MMKV', :git => 'http://git.code.oa.com/wechat-team/mmkv.git'` 到你的 app target 里面；
  4. 在命令行输入 `pod install`；
  5. 用 Xcode 打开由 CocoaPods 自动生成的 `.xcworkspace` 文件；
  6. 添加头文件 `#import <MMKV/MMKV.h>`，就可以愉快地开始你的 MMKV 之旅了。
* **通过 Carthage：** 
  1. 安装 [Carthage][install-carthage]；
  2. 打开 Cartfile, 添加 `git "http://git.code.oa.com/wechat-team/mmkv.git" "master"`；
  3. 打开命令行, `cd` 到你的 project 目录, 输入 `carthage update`；
  4. 将 `Carthage/Build/` 目录下的 `MMKV.framework` 拖到你的项目工程配置的 `Build Phases` -> `Linked Binary and Libraries` 里面；
  5. 点击你的项目工程配置的 `Build Phases` 中 "+" 按钮，选择 `New Run Script Phase`。在创建的脚本中输入 `carthage copy-frameworks`, 并在 `Input Files ` 中添加路径 `$(SRCROOT)/Carthage/Build/iOS/MMKV.framework`, 在 `Output Files` 中添加路径  `$(BUILT_PRODUCTS_DIR)/$(FRAMEWORKS_FOLDER_PATH)/MMKV.framework`；
  6. 添加头文件 `#import <MMKV/MMKV.h>`，就可以愉快地开始你的 MMKV 之旅了。
* **通过动态库**: 
  1. 获取 MMKV 源码：
     - `git clone http://git.code.oa.com/wechat-team/mmkv.git`
  2. 把 `iOS/MMKV/` 目录下的 `MMKV.xcodeproj` 拖到你的项目里；
  3. 在你的项目工程配置的 `General settings` -> `Enbedded Binaries` 添加 `MMKV. framework`； **注意这里有两个库，要选择动态库那个；**
  4. 添加头文件 `#import <MMKV/MMKV.h>`，就可以愉快地开始你的 MMKV 之旅了。
* **通过静态库:**
  1. 获取 MMKV 源码：
     - `git clone http://git.code.oa.com/wechat-team/mmkv.git`
  2. 把 `iOS/MMKV/` 目录下的 `MMKV.xcodeproj` 拖到你的项目里；
  3. 在你的项目工程配置的 `Build Phases` ->  `Target Dependencies` 添加 `libMMKV Static.a`； **注意这里有两个库，要选择静态库那个；**
  4. 在你的项目工程配置的 `Build Phases` -> `Linked Binary and Libraries` 添加 `libMMKV Static.a` 和 `libz.tbd`；
  5. 在你的项目工程配置的 `Build Settings` ->  `Other Linker Flags` 添加 `-all_load` 和 `-ObjC`；
  6. 添加头文件 `#import <MMKV/MMKV.h>`，就可以愉快地开始你的 MMKV 之旅了。

## 下一步

* [iOS 使用文档](iOS_tutorial_cn)
* [iOS 性能对比](iOS_benchmark_cn)
