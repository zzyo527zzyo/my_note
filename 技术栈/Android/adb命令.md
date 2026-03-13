### 1️⃣ 设备管理

| 命令 | 作用 |
|------|------|
| `adb devices` | 列出所有已连接的设备（带状态） |
| `adb kill-server` | 关闭 ADB 服务 |
| `adb start-server` | 启动 ADB 服务 |
| `adb connect <ip:port>` | 通过 Wi-Fi 连接设备（需先配对） |
| `adb disconnect <ip>` | 断开 Wi-Fi 连接 |
### 2️⃣ 应用管理

| 命令 | 作用 |
|------|------|
| `adb install app.apk` | 安装 APK |
| `adb install -r app.apk` | 重新安装（保留数据） |
| `adb uninstall <package_name>` | 卸载应用 |
| `adb shell pm list packages` | 列出所有已安装包名 |
| `adb shell pm clear <package>` | 清除应用数据（类似“清除数据”） |
### 3️⃣ 日志查看（Logcat）

| 命令 | 作用 |
|------|------|
| `adb logcat` | 实时输出系统日志（含应用日志） |
| `adb logcat -c` | 清空日志缓冲区 |
| `adb logcat -s "TAG"` | 只看指定 TAG 的日志 |
| `adb logcat > log.txt` | 将日志保存到文件 |
| `adb logcat -v time` | 带时间戳输出 |
### 4️⃣ Shell 与文件操作

| 命令 | 作用 |
|------|------|
| `adb shell` | 进入设备的 Linux shell（可执行 Linux 命令） |
| `adb shell ls /sdcard/` | 查看设备目录 |
| `adb push <本地文件> <设备路径>` | 上传文件到设备 |
| `adb pull <设备文件> <本地路径>` | 从设备下载文件 |
| `adb shell rm /sdcard/test.txt` | 删除设备文件 |
### 5️⃣ 调试与控制

| 命令 | 作用 |
|------|------|
| `adb reboot` | 重启设备 |
| `adb shell input tap x y` | 模拟点击屏幕坐标 (x, y) |
| `adb shell input swipe x1 y1 x2 y2` | 模拟滑动 |
| `adb shell input text "hello"` | 输入文本（注意：不支持中文直接输入） |
| `adb shell dumpsys activity activities` | 查看当前 Activity 栈 |
| `adb shell am start -n <pkg>/<activity>` | 启动指定 Activity |
### 6️⃣ 高级调试
| 命令 | 作用 |
|------|------|
| `adb bugreport` | 生成完整设备诊断报告（用于崩溃分析） |
| `adb shell top` | 查看 CPU/内存实时使用情况 |
| `adb shell dumpsys meminfo <package>` | 查看应用内存详情 |
| `adb shell dumpsys battery` | 查看电池信息 |
| `adb shell getprop` | 查看系统属性（如型号、Android 版本） |


