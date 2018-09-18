# MMKV for Android
MMKV 是基于 mmap 内存映射的 key-value 组件，底层序列化/反序列化使用 protobuf 实现，性能高，稳定性强。从2015年中至今，在 iOS 微信上使用已有近 3 年，其性能和稳定性经过了时间的验证。

## Android 安装指南

### 基本要求

* MMKV 支持 API level 16 以上平台；
* MMKV 需使用 NDK r16b 或以下进行编译 (通过源码引入 MMKV 的话)

### 安装引入
* **通过 Maven**（推荐）
  1. 在 App 模块的 `build.gradle` 文件里添加:

     ```gradle
     repositories {
         maven {
             url "http://maven.oa.com/nexus/content/repositories/thirdparty"
         }
     }
     dependencies {
         implementation 'com.tencent:mmkv:1.0.8'
     }
     ```

     Gradle 在编译工程的时候会自动从公司内的 maven 仓库下载 AAR 包。

* **通过预先编译好的 AAR Package**
  1. 下载预先编译好的 AAR 包；
  2. 在 Android Studio 里点击 `File -> New -> New Module...` 菜单并选择 `"Import JAR/AAR Package"`；
  3. 在 Android Studio 里点击 `File -> Project Structure...` 菜单, 或者编辑 App 模块的 `build.gradle` 文件，添加 MMKV 依赖:
  
     ```gradle
     dependencies {
         implementation project(':mmkv')
     }
     ```

* **通过编译源码**
  1. 获取 MMKV 源码:
  
     ```
     git clone http://git.code.oa.com/wechat-team/mmkv.git
     cd mmkv
     ```
  
  2. 下载安装 [Android NDK r16b](https://developer.android.com/ndk/downloads/revision_history). 如果 Gradle 找不到 SDK 或 
NDK，你需要在 `Android/MMKV/` 目录创建文件 `local.properties`，输入以下内容：

     ```
     sdk.dir=path/to/sdk
     ndk.dir=path/to/ndk
     ```
     注意：从 NDK r17 开始, Android 官方不再支持 `ARMv5 (armeabi)` 架构。如果你的 App 确定不需要支持这个架构，那么你可以使用最新的 NDK 编译 MMKV。只需要从文件 `Android/MMKV/mmkv/build.gradle` 里删掉这一行即可:
  
     ```gradle
     abiFilters 'armeabi', 'armeabi-v7a', 'arm64-v8a', 'x86', 'x86_64'
     ```
  3. 用 Android Studio 打开项目目录 `Android/MMKV` 即可编译 MMKV，你也可以从命令行编译：
    
     ```
     cd Android/MMKV
     ./gradlew build
     ```

## 下一步

* [Android 使用文档](android_tutorial_cn)
* [Android 性能比较](android_benchmark_cn)
* [Android 多进程设计与实现](android_ipc)
