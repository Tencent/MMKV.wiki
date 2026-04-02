# MMKV for Android
MMKV 是基于 mmap 内存映射的 key-value 组件，底层序列化/反序列化使用 protobuf 实现，性能高，稳定性强。从 2015 年中至今在微信上使用，其性能和稳定性经过了时间的验证。近期也已移植到 Android / macOS / Windows / POSIX / HarmonyOS NEXT 平台，一并开源。

## 使用指南
MMKV 的使用非常简单，所有变更立马生效，无需调用 `sync`、`apply`。

### 配置 MMKV 根目录
* 在 App 启动时初始化 MMKV，设定 MMKV 的根目录（files/mmkv/），例如在 `Application` 里：

    ```java
    public void onCreate() {
        super.onCreate();

        String rootDir = MMKV.initialize(this);
        System.out.println("mmkv root: " + rootDir);
    }
    ```

* 你也可以在初始化时传入 `MMKVHandler` 来重定向日志和处理错误。详见 [Android 进阶教程](android_advance_cn)。

    ```java
    MMKV.initialize(this, null, null, MMKVLogLevel.LevelInfo, myHandler);
    ```

### CRUD 操作
* MMKV 提供一个**全局的实例**，可以直接使用：

    ```java
    import com.tencent.mmkv.MMKV;
    ...
    MMKV kv = MMKV.defaultMMKV();

    kv.encode("bool", true);
    System.out.println("bool: " + kv.decodeBool("bool"));

    kv.encode("int", Integer.MIN_VALUE);
    System.out.println("int: " + kv.decodeInt("int"));

    kv.encode("long", Long.MAX_VALUE);
    System.out.println("long: " + kv.decodeLong("long"));

    kv.encode("float", -3.14f);
    System.out.println("float: " + kv.decodeFloat("float"));

    kv.encode("double", Double.MIN_VALUE);
    System.out.println("double: " + kv.decodeDouble("double"));

    kv.encode("string", "Hello from mmkv");
    System.out.println("string: " + kv.decodeString("string"));

    byte[] bytes = {'m', 'm', 'k', 'v'};
    kv.encode("bytes", bytes);
    System.out.println("bytes: " + new String(kv.decodeBytes("bytes")));
    ```

    可以看到，MMKV 在使用上还是比较简单的。

* **删除 & 查询**：

    ```java
    MMKV kv = MMKV.defaultMMKV();

    kv.removeValueForKey("bool");
    System.out.println("bool: " + kv.decodeBool("bool"));
        
    kv.removeValuesForKeys(new String[]{"int", "long"});
    System.out.println("allKeys: " + Arrays.toString(kv.allKeys()));
    
    boolean hasBool = kv.containsKey("bool");
    ```

* 如果不同业务需要**区别存储**，也可以单独创建自己的实例：

    ```java
    MMKV kv = MMKV.mmkvWithID("MyID");
    kv.encode("bool", true);
    ```

* 如果业务需要**多进程访问**，那么在初始化的时候加上标志位 `MMKV.MULTI_PROCESS_MODE`：

    ```java
    MMKV kv = MMKV.mmkvWithID("InterProcessKV", MMKV.MULTI_PROCESS_MODE);
    kv.encode("bool", true);
    ```

### 支持的数据类型
* 支持以下 Java 语言基础类型：
  - `boolean、int、long、float、double、byte[]`

* 支持以下 Java 类和容器：
  - `String、Set<String>`
  - 任何实现了`Parcelable`的类型

### SharedPreferences 迁移
* MMKV 提供了 `importFromSharedPreferences()` 函数，可以比较方便地迁移数据过来。
* MMKV 还额外实现了一遍 `SharedPreferences`、`SharedPreferences.Editor` 这两个 interface，在迁移的时候只需两三行代码即可，其他 CRUD 操作代码都不用改。

    ```java
    private void testImportSharedPreferences() {
        //SharedPreferences preferences = getSharedPreferences("myData", MODE_PRIVATE);
        MMKV preferences = MMKV.mmkvWithID("myData");
        // 迁移旧数据
        {
            SharedPreferences old_man = getSharedPreferences("myData", MODE_PRIVATE);
            preferences.importFromSharedPreferences(old_man);
            old_man.edit().clear().commit();
        }
        // 跟以前用法一样
        SharedPreferences.Editor editor = preferences.edit();
        editor.putBoolean("bool", true);
        editor.putInt("int", Integer.MIN_VALUE);
        editor.putLong("long", Long.MAX_VALUE);
        editor.putFloat("float", -3.14f);
        editor.putString("string", "hello, imported");
        HashSet<String> set = new HashSet<String>();
        set.add("W"); set.add("e"); set.add("C"); set.add("h"); set.add("a"); set.add("t");
        editor.putStringSet("string-set", set);
        // 无需调用 commit()
        //editor.commit();
	}
    ```

## 下一步
* [MMKV 原理](design)
* [Android 进阶教程](android_advance_cn)
* [Android 多进程设计与实现](android_ipc)
* [Android 性能对比](android_benchmark_cn)
