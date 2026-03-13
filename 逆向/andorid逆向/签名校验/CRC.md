**CRC 是 "Cyclic Redundancy Check" 的缩写，中文叫“循环冗余校验”。**
它是一种**用于检测数据是否发生意外改变**的校验算法。
在 Android 中，APK 是一个 ZIP 压缩包，里面的每个文件（如 `classes.dex`）都有一个 CRC 值。
ZIP 格式（APK 本质是 ZIP）在存储每个文件时，都会自动计算并存储该文件的 CRC32 值在文件头中。

| 方法                           | 作用                                    | 数据来源         | 是否可伪造                     |
| ---------------------------- | ------------------------------------- | ------------ | ------------------------- |
| `zipEntry.getCrc()`          | 获取 `classes.dex` 在 ZIP 元数据中声明的 CRC    | 从 ZIP 头部字段读取 | ✅ 可伪造（改 dex 后手动改 CRC 字段）  |
| `calculateFileCrc(filePath)` | 自己打开 `classes.dex` 文件，逐字节读内容，重新计算 CRC | 从文件真实二进制数据计算 | ❌ 难伪造（必须同步修复内容和 CRC 计算逻辑） |

### CRC 自校验的构建时悖论

在开发阶段，可通过运行时日志动态获取 `classes.dex` 的 CRC32 校验值，此时源码可修改，校验逻辑可同步更新。  
但正式打包后，APK 内容固化，`classes.dex` 的 CRC32 值随之锁定，此时无法再修改代码以适配新 CRC。  
若对 APK 进行反编译并重新打包，无论是否修改代码，`classes.dex` 的内容哈希（CRC32）均发生变化，导致预置的静态校验值失效。

由于 **校验值依赖于代码内容，而代码内容又依赖于校验值**，形成循环依赖，故无法在构建后阶段实现自洽的完整性校验。

**这个时候就不能使用反编译手撕代码或者动态调试了，而是要使用到hook技术**


### CRC32 hook方法
```java
XposedHelpers.findAndHookMethod("com.example.secupay.security.SecurityChecks", loadPackageParam.classLoader,  
	"verifyFileCrc", Context.class, String.class, long.class, new XC_MethodHook() {  
	@Override  
	protected void beforeHookedMethod(MethodHookParam param) throws Throwable {  
	XposedBridge.log("🔧 Hook 到 verifyFileCrc 调用！");  
	param.args[2] = 2196128884L;  
		}  
	}  
);
```

### CRC hook方法
```java
XposedHelpers.findAndHookMethod("com.example.secupay.security.SecurityChecks", loadPackageParam.classLoader, "check_crc", Context.class, new XC_MethodHook() {  
	@Override  
	protected void afterHookedMethod(MethodHookParam param) throws Throwable {  
	super.afterHookedMethod(param);  
	param.setResult(true);  
		}  
	});
```