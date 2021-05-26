# MMKV for Android
MMKV is an **efficient**, **small**, **easy-to-use** mobile key-value storage framework used in the WeChat application. It's currently available on both **Android**, **iOS/macOS**, **Win32** and **POSIX**.

## Getting Started

### Prerequisites

* API level 16 and above are supported.
* NDK r16b and below (should you choose to build MMKV from source)

### Installation
* **Via Maven**  
  Starting from v1.2.8, MMKV has been **migrated to Maven Central**. Older versions (<= v1.2.7) are still available on JCenter.  

  1. Add the following lines to `build.gradle` on your app module:

     ```gradle
     dependencies {
         implementation 'com.tencent:mmkv-static:1.2.9'
         // replace "1.2.9" with any available version
     }
     ```

     This will cause Gradle to download AAR package while building your application. 

  2. By default, MMKV links libc++ with static library. The libc++ will consume about 2 MB size unpacked if shared linked. If you really care about bundle size and your project already include `libc++_shared.so` by other JNI libs. You can use MMKV with **shared linking of libc++**, by adding this line to your gradle:
  
     ```gradle
     dependencies {
          implementation 'com.tencent:mmkv:1.2.9'
          // replace "1.2.9" with any available version
     }
   ```
* **Via Prebuilt AAR Package**
  1. Download AAR package from release page;
  2. Import the AAR as new module. In Android Studio, select `File -> New -> New Module...` menu and choose `"Import JAR/AAR Package"`;
  3. Add a dependency on the new module. This can be done using `File -> Project Structure...` in Android Studio, or by adding following code to application's `build.gradle`:
  
     ```gradle
     dependencies {
         implementation project(':mmkv')
     }
     ```

* **Build from Source**
  1. Getting source code from git repository:
  
     ```
     git clone https://github.com/Tencent/MMKV.git
     cd mmkv
     ```
  
  2. Install [Android NDK r16b](https://developer.android.com/ndk/downloads/revision_history). If Gradle failed to find your SDK and/or 
NDK, you may need to create a file named `local.properties` on the `Android/MMKV/` directory 
with content:

     ```
     sdk.dir=path/to/sdk
     ndk.dir=path/to/ndk
     ```
     note: Starting from NDK r17, `ARMv5 (armeabi)` is not supported. You can use the latest NDK if your app doesn't need to support that architecture, by deleting this line in `Android/MMKV/mmkv/build.gradle`:
  
     ```gradle
     abiFilters 'armeabi', 'armeabi-v7a', 'arm64-v8a', 'x86', 'x86_64'
     ```
  3. Open `Android/MMKV` project in Android Studio and start building, or you can do it in terminal:
    
     ```
     cd Android/MMKV
     ./gradlew build
     ```
  4. If you are pretty sure that encryption is not needed, you can turn on the preprocess directive `MMKV_DISABLE_CRYPT` in `Core/MMKVPredef.h` to save some binary size.

## What's next

* [Android Tutorial](android_tutorial)
* [Android Performence](android_benchmark)
