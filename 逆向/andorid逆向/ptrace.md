`ptrace` 是一个在 Unix 和类 Unix 操作系统（如 Linux）中用于进程跟踪的系统调用。它允许一个进程（通常是调试器）观察和控制另一个进程的执行，包括读写该进程的内存和寄存器、拦截系统调用等。`ptrace` 是 "process trace" 的缩写，是实现调试功能的核心机制之一。

### ptrace 的主要用途

- **调试**：调试器使用 `ptrace` 来监视和控制被调试程序的执行，例如 GDB（GNU Debugger）。
- **性能分析**：性能分析工具可以使用 `ptrace` 来监控应用程序的行为。
- **安全检测**：一些安全软件可能使用 `ptrace` 来监控潜在的恶意行为。
- **反调试**：某些程序可能会使用 `ptrace` 来尝试检测是否正在被调试，并采取相应措施。

### ptrace 的工作原理

`ptrace` 系统调用接受两个主要参数：

1. **请求类型（request）**：指示想要执行的操作类型。常见的操作包括：
    
    - `PTRACE_TRACEME`: 通知内核当前进程希望被其父进程跟踪。
    - `PTRACE_ATTACH`: 将调试器附加到另一个进程中。
    - `PTRACE_DETACH`: 从目标进程中分离调试器。
    - `PTRACE_GETREGS`, `PTRACE_SETREGS`: 获取或设置目标进程的寄存器值。
    - `PTRACE_PEEKTEXT`, `PTRACE_POKETEXT`: 读取或写入目标进程的内存区域。
    - `PTRACE_SYSCALL`: 让目标进程执行系统调用时暂停，以便调试器能够检查或修改系统调用参数。
2. **PID**: 目标进程的进程ID。对于 `PTRACE_TRACEME` 请求，这个参数通常为0，因为它应用于调用者自身。


```c
void anti_dubug() { 
	if (ptrace(PTRACE_TRACEME, 0, 1, 0) == -1) { 
	_exit(0); 
	} 
}
```
### Logcat 输出
```
type=1400 audit(0.0:7207): avc: denied { ptrace } for scontext=u:r:zygote:s0 tcontext=u:r:untrusted_app:s0:c240,c256,c512,c768 tclass=process permissive=0
```

**AVC 拒绝了 `ptrace` 操作：**
- **发起者（scontext）** 是 `zygote` 进程
- **目标（tcontext）** 是一个普通 App（`untrusted_app`）
- **操作类型（tclass）** 是对‘进程’进行调试（`ptrace`）
- **当前模式（permissive=0）** 是强制模式，所以直接拒绝。”

“**系统不允许 `zygote` 对你的 App 使用调试功能（ptrace），因为你的 App 是普通应用（untrusted_app），当前 SELinux 是严格模式（permissive=0），所以拒绝。**”
## SELinux 拦截了！

### ❌ 问题在于：现代 Android 的 SELinux 策略变了

在早期 Android（5.0 以下），普通 App 是可以调用 `ptrace(PTRACE_TRACEME)` 的。

但在 Android 6.0+，特别是 **Treble 架构之后**，SELinux 策略默认禁止：

> `untrusted_app`（普通 App）使用 `ptrace`

即使你是“自己调用自己”，也要经过 SELinux 审计。

|情况|结果|
|---|---|
|没有调试器|`ptrace()` 本应成功 → 但被 SELinux 拒绝 → 返回 -1|
|有调试器|`ptrace()` 失败（正常） → 返回 -1|

👉 **无论是否被调试，都返回 -1！**

所以你的“占坑”和“检测”都失效了。


### 进入 shell 并获取 root
```
adb shell su
```
### 查看当前模式

```
getenforce 
```
### 关闭SELinux
```
setenforce 0
```
### 打开SELinux
```
setenforce 1
```