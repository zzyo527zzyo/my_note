### APK 文件结构说明
```
- assets 目录：存放 APK 的静态资源文件，比如视频、音频、图片等
- lib 目录：armeabi-v7a 基本适用于所有 Android 设备，arm64-v8a 只适用于 64 位的 Android 设备，x86 常见于 Android 模拟器。其目录下的 .so 文件是 C 或 C++ 编译的动态链接库文件
- META-INF 目录：保存应用的签名信息，签名信息可以验证 APK 文件的完整性，相当于 APK 的身份证（验证文件是否被修改）
- res 目录：res 目录存放资源文件，包括图片、字符串等，APK 的界面由其 layout 文件设计
- AndroidManifest.xml 文件：APK 的应用清单信息，它描述了应用的名字、版本、权限、引用的库文件等信息
- classes.dex 文件：classes.dex 是 Java 源码编译后生成的 Java 字节码文件
```
### 汉化
```
-xml文件汉化：包括res/values/strings.xml和activity.xml（android:text="登录"）
-resource.arsc文件汉化，里面存储的字符串以及对应的哈希值。如果在这里汉化，本质上只能看见二进制的数据的，使用MT等工具就会显示出原本字符串，减少了我们汉化的难度。
-dex文件汉化，主要就是java文件定义的string类型
-so文件汉化
```

|来源|是否会被记录到`resources.arsc`|说明|
|---|---|---|
|`res/values/strings.xml`|✅ 是|最常见，会被编译进 `.arsc`|
|`res/layout/*.xml`（如 `android:text="Login"`）|✅ 是|被引用时也会进入 `.arsc`|
|`classes.dex`（Java 代码中硬编码字符串）|❌ 否|不会进入 `.arsc`，独立存在|
|`assets/` 或 `raw/` 目录中的文本文件|❌ 否|不经过资源系统，不会写入 `.arsc`|
### 弹窗
```
修改版本号
使用算法助手“弹窗定位功能”，取消返回键劫持，查看方法栈
使用算法助手“屏蔽关键词弹窗”
静态分析注释show方法
修改高度为0
修改visibility=0
```
### 开启debug权限
```
-设置debuggaable=true
-使用XappDebug模块（需要重新模拟器）
-使用Maisk命令(重启失效)
adb shell #adb进入命令行模式
su #切换至超级用户
magisk resetprop ro.debuggable 1
stop;start;#一定要通过该方式重启`
```
### 连接到夜神模拟器
```
adb connect 127.0.0.1:62001
```