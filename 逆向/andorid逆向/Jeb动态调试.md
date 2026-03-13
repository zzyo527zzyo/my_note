### 设置debug
**在手机开发者选项中开启 `USB` 调试模式**
**通过反编译修改 `AndroidManifest.xml` 文件，添加 **
```
android:debuggable="true"
```
### 连接Jeb
**打开雷电模拟器的ADB连接
打开jeb软件定位签名校验部分打断点
在系统命令行输入**
```
adb shell am start -D -n com.example.env_test/.activity.MainActivity
```

**在jeb中点击调试**