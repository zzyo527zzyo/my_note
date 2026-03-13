1.Android Studio创建新项目  
2.将下载的xposedBridgeApi.jar包拖进libs文件夹  
3.右击jar包，选择add as library  
4.修改xml文件配置

```java
<!-- 是否是xposed模块，xposed根据这个来判断是否是模块 -->
<meta-data
    android:name="xposedmodule"
    android:value="true" />
<!-- 模块描述，显示在xposed模块列表那里第二行 -->
<meta-data
    android:name="xposeddescription"
    android:value="这是一个Xposed模块" />
<!-- 最低xposed版本号(lib文件名可知) -->
<meta-data
    android:name="xposedminversion"
    android:value="89" />
```

5.修改build.gradle依赖,将此处修改为compileOnly 默认的是implementation
```java
implementation 使用该方式依赖的库将会参与编译和打包
compileOnly 只在编译时有效，不会参与打包
compileOnly(files("libs\\XposedBridgeAPI-89.jar"))
```

6.新建-->Folder-->Assets Folder，创建xposed_init(不要后缀名):只有一行代码，就是说明入口类 
```
com.example.xposeddemo.Hook
```
7.新建Hook类，实现IXposedHookLoadPackage接口，然后在handleLoadPackage函数内编写Hook逻辑

```java
import de.robv.android.xposed.IXposedHookLoadPackage; 
import de.robv.android.xposed.callbacks.XC_LoadPackage;

public class Hook implements IXposedHookLoadPackage {
    @Override
    public void handleLoadPackage(XC_LoadPackage.LoadPackageParam loadPackageParam) throws Throwable {
		if (!loadPackageParam.packageName.equals("com.zj.wuaipojie")){  
			return;  
		}
    }
}
```

继承了IXposedHookLoadPackag便拥有了hook的能力
打开模拟器lsp，xopsed模块
[[原创]源码编译（2）——Xopsed源码编译详解](https://bbs.kanxue.com/thread-269616.htm#msg_header_h2_0)