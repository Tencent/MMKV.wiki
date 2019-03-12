# MMKV for Android
MMKV 是基于 mmap 内存映射的 key-value 组件，底层序列化/反序列化使用 protobuf 实现，性能高，稳定性强。从 2015 年中至今在微信上使用，其性能和稳定性经过了时间的验证。近期也已移植到 Android / macOS / Windows 平台，一并开源。

## Android 进阶
MMKV 有一些高级设置，可以使得更符合你的需求。

### 日志
* MMKV 默认将日志打印到 logcat，对线上问题的解决很不便。你可以在 App 启动时接收转发 MMKV 的日志。实现`MMKVHandler`接口，添加类似下面的代码：

    ```Java
    @Override
    public boolean wantLogRedirecting() {
        return true;
    }

    @Override
    public void mmkvLog(MMKVLogLevel level, String file, int line, String func, String message) {
        String log = "<" + file + ":" + line + "::" + func + "> " + message;
        switch (level) {
            case LevelDebug:
                //Log.d("redirect logging MMKV", log);
                break;
            case LevelInfo:
                //Log.i("redirect logging MMKV", log);
                break;
            case LevelWarning:
                //Log.w("redirect logging MMKV", log);
                break;
            case LevelError:
                //Log.e("redirect logging MMKV", log);
                break;
            case LevelNone:
                //Log.e("redirect logging MMKV", log);
                break;
        }
    }
    ```
  至于使用哪个客户端日志组件，我们推荐使用 [xlog](https://github.com/Tencent/mars#mars-xlog-1)，同样也是开源自微信团队。

* 如果你不希望 MMKV 打印日志，你可以一劳永逸地关掉它（虽然我们强烈不建议你这么做）。  

    ```Java
    MMKV.setLogLevel(MMKVLogLevel.LevelNone);
    ```

### 数据恢复
* 在 crc 校验失败，或者文件长度不对的时候，MMKV 默认会丢弃所有数据。你可以让 MMKV 恢复数据。要注意的是修复率无法保证，而且可能修复出奇怪的 key-value。同样地也是实现`MMKVHandler`接口，添加以下代码：

    ```Java
    @Override
    public MMKVRecoverStrategic onMMKVCRCCheckFail(String mmapID) {
        return MMKVRecoverStrategic.OnErrorRecover;
    }

    @Override
    public MMKVRecoverStrategic onMMKVFileLengthError(String mmapID) {
        return MMKVRecoverStrategic.OnErrorRecover;
    }
    ```

### 自定义根目录
* MMKV 默认把文件存放在`$(FilesDir)/mmkv/`目录。你可以在 App 启动时自定义根目录：

    ```Java
    String dir = getFilesDir().getAbsolutePath() + "/mmkv_2";
    String rootDir = MMKV.initialize(dir);
    Log.i("MMKV", "mmkv root: " + rootDir);
    ```

* MMKV 甚至支持自定义某个文件的目录：

    ```Java
    String relativePath = getFilesDir().getAbsolutePath() + "/mmkv_3";
    MMKV kv = MMKV.mmkvWithID("testCustomDir", relativePath);
    ```

### 自定义 library loader
* 一些 Android 设备（API level 19）在安装/更新 APK 时可能出错, 导致 libmmkv.so 找不到。然后就会遇到 `java.lang.UnsatisfiedLinkError` 之类的 crash。有个开源库 [ReLinker](https://github.com/KeepSafe/ReLinker) 专门解决这个问题，你可以用它来加载 MMKV：

    ```Java
    String dir = getFilesDir().getAbsolutePath() + "/mmkv";
    MMKV.initialize(dir, new MMKV.LibLoader() {
        @Override
        public void loadLibrary(String libName) {
            ReLinker.loadLibrary(MainActivity.this, libName);
        }
    });
    ```

## 下一步
* [MMKV 原理](design)
* [Android 多进程设计与实现](android_ipc)
* [Android 性能对比](android_benchmark_cn)
