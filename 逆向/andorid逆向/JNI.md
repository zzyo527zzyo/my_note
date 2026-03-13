## 1. 概述

**JNI**（**Java Native Interface**，Java 原生接口）是 Java 平台提供的一套标准编程接口，用于实现 **Java 代码与 Native 代码（C/C++）之间的双向交互**。在 Android 开发中，JNI 是连接 Java/Kotlin 应用层与底层 C/C++ 实现的核心机制，广泛应用于性能优化、加密算法、反调试、音视频处理、硬件控制等场景。

JNI是JDK里面的工具，而NDK中也有JNI，只是对JNI进行了二次封装
**如果是做Windows和native层交互就使用JDK里面的JNI**
**如果是安卓和native层交互就使用NDK里面的JNI**

### 2 基本流程

1. **Java 层声明 native 方法**
```
static {          
System.loadLibrary("native-lib"); 
}
 public static native int ptraceProtect(); // 声明 Native 函数
 
```
2. **Native 层实现对应函数**
```
  jint Java_com_example_security_SecurityChecks_ptraceProtect(
  JNIEnv *env,
  jclass thiz) {
  // 实现反调试逻辑
  	 return 0;
 }
``` 
3. **关键字**
```
extern "C" 表示下面代码采用c的编译方式
JNIEXPORT 表示该方法可以被外部调用
void 表示返回值为空
JNICALL 表示约束函数的入栈顺序，和栈堆内存清理的规则
方法名映射方式：Java_包名_类名_方法名(如果有_号使用1代替)
JNIEnv* JNI 环境指针，提供所有 JNI 函数
jclass  表示字节码文件对象
jobject 表示实例化的对象
```
### JNI工程c++关键词无提示问题
```
打开设置输入clangd，修改code completion为disable clangd completion
```




## 4. 关键组件

| 组件                                  | 说明                                    |
| ----------------------------------- | ------------------------------------- |
| **`jint`, `jboolean`, `jstring` 等** | JNI 定义的跨平台数据类型，确保与 Java 类型一致          |
| **`System.loadLibrary()`**          | Java 端加载 `.so` 文件的入口                  |
| **`JNI_OnLoad()`**                  | Native 库加载时的初始化函数，可注册方法、获取 JNI 版本     |

---

## 5. 函数命名规则

JNI 使用 **全限定名编码** 生成 Native 函数名：


```
Java_包名_类名_方法名
```

- 包名中的 `.` 替换为 `_`
- 若包名或类名含 `_`，则转义为 `_1`

### 示例：

Java 方法：

```
package com.example.secupay_native.security;
class SecurityChecks {
    public static native int ptraceProtect();
}
```

对应 Native 函数名：

```
Java_com_example_secupay_1native_security_SecurityChecks_ptraceProtect
```

> 🔍 注意：`secupay-native` → `secupay_1native`（`-` 被转义为 `_1`）

---

## 6. 数据类型映射

| Java 类型   | JNI 类型       | C/C++ 类型  | 说明                            |
| --------- | ------------ | --------- | ----------------------------- |
| `int`     | `jint`       | `int32_t` | 32 位整数                        |
| `boolean` | `jboolean`   | `uint8_t` | 0=false, 1=true               |
| `long`    | `jlong`      | `int64_t` | 64 位整数                        |
| `String`  | `jstring`    | `void*`   | 不可直接访问，需 `GetStringUTFChars`  |
| `byte[]`  | `jbyteArray` | `void*`   | 需 `GetByteArrayElements` 获取数据 |
| 任意对象      | `jobject`    | `void*`   | 通用对象指针                        |
|           |              |           |                               |

> ⚠️ 注意：`jstring`、`jbyteArray` 等不能直接操作，必须通过 `JNIEnv` 提供的函数转换。

---

## 7. 典型应用场景（安全领域）

| 场景               | 说明                                              |
| ---------------- | ----------------------------------------------- |
| 🔐 **反调试检测**     | 在 Native 层读取 `/proc/self/status` 检测 `TracerPid` |
| 🔒 **加解密算法**     | AES、RSA、SM 等算法用 C 实现，防止 Java 层被 Hook            |
| 🧱 **代码混淆与保护**   | 敏感逻辑放在 `.so` 中，增加逆向难度                           |
| 📦 **完整性校验**     | 计算 dex、so 文件的哈希值，防止篡改                           |
| 🧩 **防 Hook 检测** | 检测 `PLT/GOT` 表是否被修改                             |
