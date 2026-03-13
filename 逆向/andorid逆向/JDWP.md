### 📌 什么是 JDWP 线程名检测？

**JDWP 线程名检测** 是一种用于检测 Android 应用是否正在被 Java 调试器（如 Android Studio、JEB、jdb 等）动态调试的安全检测技术。其核心原理是：**当应用进程被 JDWP（Java Debug Wire Protocol）调试器连接时，Android 虚拟机会自动创建一个或多个特定名称的线程，用于处理调试通信。通过枚举进程中的线程并检查其名称，即可判断是否处于被调试状态。**

#### 🔍 技术原理

1. **JDWP 协议机制**  
    Android 使用 Dalvik/ART 虚拟机运行应用，当开启调试模式（如通过 `adb shell am start -D` 或 Android Studio 调试启动），系统会为该进程启用 JDWP 支持。虚拟机会创建一个名为 `JDWP` 或 `jdwp` 的内部线程，用于接收调试指令、响应断点、变量查看等操作。
    
2. **线程命名特征**  
    该调试线程在 Linux 进程模型中表现为一个真实线程，其线程名通常为：
    
    - `jdwp`
    - `JDWP`
    - `jdb`
    - 或包含 `debug` 字样（部分工具）
    
    这些线程信息可通过 Linux 的 `/proc/<pid>/task/<tid>/comm` 文件读取。
    
3. **检测方法**  
    检测代码通过以下步骤判断是否被调试：
    
    - 遍历当前进程的所有线程目录（`/proc/self/task/`）
    - 读取每个线程的名称（`comm` 文件）
    - 检查是否存在 `jdwp`、`JDWP` 等关键词
    - 若匹配成功，则判定为正在被调试