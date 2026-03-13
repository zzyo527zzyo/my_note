### 定义
定义：Log插桩指的是反编译APK文件时，在对应的smali文件里，添加相应的smali代码，将程序中的关键信息以log日志的形式进行输出。
### 第一步
**把插桩文件放到dex同级文件目录下，重命名为classes2.dex
### 第二部
**把下面代码放置到需要插桩的地方，并填入对应的寄存器**
```java
invoke-static {对应的对象}, Lcom/mtools/LogUtils;->v (Ljava/lang/Object;)V
```