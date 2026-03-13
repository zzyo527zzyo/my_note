**Hook（钩子）** 是一种在程序运行时 **拦截、修改或增强** 其行为的技术。
思路源自：[Android中Hook 应用签名方法](https://github.com/fourbrother/HookPmsSignature)
### 核心对比：Hook vs 手改 Smali

| 维度              | Hook（如 Frida）     | 手改 Smali                       |
| --------------- | ----------------- | ------------------------------ |
| **是否需要反编译/回编译** | ❌ 不需要             | ✅ 需要（`apktool` 等）              |
| **是否破坏签名**      | ⚠️ 是（但可重签）        | ✅ 是（必须重签）                      |
| **是否触发防篡改检测**   | ❌ 可能绕过            | ✅ 极易被检测（签名校验）                  |
| **修改是否可逆**      | ✅ 完全可逆（不改 APK）    | ❌ 改了 APK，难恢复                   |
| **是否需要重启 App**  | ❌ 不需要             | ✅ 通常需要                         |
| **是否支持快速迭代**    | ✅ 改脚本 → 立即生效      | ❌ 改 Smali → 回编译 → 重签 → 安装 → 测试 |
| **是否适合复杂逻辑**    | ✅ 可写 JS/Python 逻辑 | ⚠️ Smali 复杂逻辑难写难调              |
| **是否绕过反调试**     | ✅ 可隐藏             | ❌ 改 APK 可能触发检测                 |

## Hook vs 热补丁 的核心区别

|维度|Hook|热补丁|
|---|---|---|
|**范围**|更广|更窄（是 Hook 的子集）|
|**用途**|调试、逆向、自动化、安全测试、热修复|只用于修复或更新|
|**权限要求**|通常需要 Root 或框架（如 Xposed）|有些方案不需要 Root（如 Tinker）|
|**稳定性**|可能影响性能，兼容性差|商业级方案更稳定|
|**典型场景**|“我要知道这个 App 怎么加密的”|“线上出 bug 了，赶紧修！”|

#### 1.Hook普通方法

修改返回值
```java
XposedHelpers.findAndHookMethod("com.zj.wuaipojie.Demo", loadPackageParam.classLoader, "a", String.class, new XC_MethodHook() {
    @Override
    protected void afterHookedMethod(MethodHookParam param) throws Throwable {
        super.afterHookedMethod(param);
        param.setResult(999);
    }
});

```


修改参数
```java
XposedHelpers.findAndHookMethod("com.zj.wuaipojie.Demo", loadPackageParam.classLoader, "a", String.class, new XC_MethodHook() {
    @Override
    protected void beforeHookedMethod(MethodHookParam param) throws Throwable {
        super.beforeHookedMethod(param);
        String a = "pt";
        param.args[0] = a;    }
});

```


#### 2.Hook复杂&自定义参数
```java
Class a = loadPackageParam.classLoader.loadClass("类名");
XposedBridge.hookAllMethods(a, "方法名", new XC_MethodHook() {
    @Override
    protected void beforeHookedMethod(MethodHookParam param) throws Throwable {
        super.beforeHookedMethod(param);

        }
});

```

#### 3.Hook替换函数

```java
Class a = classLoader.loadClass("类名")
XposedBridge.hookAllMethods(a,"方法名",new XC_MethodReplacement() {  
    @Override  
    protected Object replaceHookedMethod(MethodHookParam methodHookParam) throws Throwable {  
        return "";  
    }  
});
```


#### 4.Hook加固通杀
```java
XposedHelpers.findAndHookMethod(Application.class, "attach", Context.class, new XC_MethodHook() {  
    @Override  
    protected void afterHookedMethod(MethodHookParam param) throws Throwable {  
        Context context = (Context) param.args[0];  
        ClassLoader classLoader = context.getClassLoader();
        //hook逻辑在这里面写  
    }  
});

```

#### 5.静态变量
```java
final Class clazz = XposedHelpers.findClass("类名", classLoader);  
XposedHelpers.setStaticIntField(clazz, "变量名", 999);
```

# ❗ 静态常量 Hook 失败？警惕编译器内联！
**`static final` 基本类型字面量会被编译器内联成字面量，运行时不再访问字段，因此 `setStaticField` 修改无效。**


## 哪些类型一定会被内联（无法修改）

| 类型                             | 示例                                    | 是否可修改  |
| ------------------------------ | ------------------------------------- | ------ |
| `static final int` 字面量         | `static final int MAX = 100;`         | ❌ 不可修改 |
| `static final long` 字面量        | `static final long ID = 1L;`          | ❌ 不可修改 |
| `static final boolean`         | `static final boolean ENABLE = true;` | ❌ 不可修改 |
| `static final byte/char/short` | `static final byte FLAG = 1;`         | ❌ 不可修改 |
## 不会被内联、可被 Xposed 修改的类型（按优先级排序）

| 类型                     | 示例                                                            | 是否可修改                   |
| ---------------------- | ------------------------------------------------------------- | ----------------------- |
| `String`               | `static final String API_URL = "http://...";`                 | ✅ 可修改（除非 `public` 且跨模块） |
| `Integer` / `Long` 包装类 | `static final Long TIMEOUT = 5000L;`                          | ✅ 可修改（对象引用）             |
| 自定义对象                  | `static final Config CONFIG = new Config();`                  | ✅ 可修改                   |
| 数组                     | `static final int[] MASKS = {1,2,3};`                         | ✅ 可修改                   |
| `List` / `Map`         | `static final List<String> ALLOWED = Arrays.asList("a","b");` | ✅ 可修改                   |
#### 6.实例变量
```java
final Class clazz = XposedHelpers.findClass("类名", classLoader);  
XposedBridge.hookAllConstructors(clazz, new XC_MethodHook() {  
     @Override
    protected void afterHookedMethod(MethodHookParam param) throws Throwable {  
        super.afterHookedMethod(param);  
        //param.thisObject获取当前所属的对象
        Object ob = param.thisObject;  
        XposedHelpers.setIntField(ob,"变量名",9999);  
    }  
});
```
#### 7.无参构造函数
```java
XposedHelpers.findAndHookConstructor("com.zj.wuaipojie.Demo", classLoader, new XC_MethodHook() {
    @Override
    protected void beforeHookedMethod(MethodHookParam param) throws Throwable {
        super.beforeHookedMethod(param);
    }
    @Override
    protected void afterHookedMethod(MethodHookParam param) throws Throwable {
        super.afterHookedMethod(param);
    }
});
```
#### 8.有参构造函数
```java
XposedHelpers.findAndHookConstructor("com.zj.wuaipojie.Demo", classLoader, String.class, new XC_MethodHook() {
    @Override
    protected void beforeHookedMethod(MethodHookParam param) throws Throwable {
        super.beforeHookedMethod(param);
    }
    @Override
    protected void afterHookedMethod(MethodHookParam param) throws Throwable {
        super.afterHookedMethod(param);
    }
});

```

#### 9.Hook multiDex方法
```java
XposedHelpers.findAndHookMethod(Application.class, "attach", Context.class, new XC_MethodHook() {  
    @Override  
    protected void afterHookedMethod(MethodHookParam param) throws Throwable {  
        ClassLoader cl= ((Context)param.args[0]).getClassLoader();  
        Class<?> hookclass=null;  
        try {  
            hookclass=cl.loadClass("类名");  
        }catch (Exception e){  
            Log.e("zj2595","未找到类",e);  
            return;        
        }  
        XposedHelpers.findAndHookMethod(hookclass, "方法名", new XC_MethodHook() {  
            @Override  
            protected void afterHookedMethod(MethodHookParam param) throws Throwable {  
            }        
        });  
    }  
});

```

#### 10.静态方法调用
```java
Class clazz = XposedHelpers.findClass("类名",loadPackageParam.classLoader);
XposedHelpers.callStaticMethod(clazz,"方法名",参数(非必须));
```

#### 11.实例方法调用
```java
Class clazz = XposedHelpers.findClass("类名",loadPackageParam.classLoader);
XposedHelpers.callMethod(clazz.newInstance(),"方法名",参数(非必须));

```
#### 12.Hook内部类
```java
XposedHelpers.findAndHookMethod("com.zj.wuaipojie.Demo$InnerClass", loadPackageParam.classLoader, "innerFunc",String.class,  new XC_MethodHook() {  
    @Override  
    protected void beforeHookedMethod(MethodHookParam param) throws Throwable {  
        super.beforeHookedMethod(param);  

    }  
});

```
#### 13.反射大法
```java
Class clazz = XposedHelpers.findClass("com.zj.wuaipojie.Demo", loadPackageParam.classLoader);
XposedHelpers.findAndHookMethod("com.zj.wuaipojie.Demo$InnerClass", loadPackageParam.classLoader, "innerFunc",String.class,  new XC_MethodHook() {  
    @Override  
    protected void beforeHookedMethod(MethodHookParam param) throws Throwable {  
        super.beforeHookedMethod(param);  
        //第一步找到类
        //找到方法，如果是私有方法就要setAccessible设置访问权限
        //invoke主动调用或者set修改值(变量)
        Class democlass = Class.forName("com.zj.wuaipojie.Demo",false,loadPackageParam
        .classLoader);  
        Method demomethod = democlass.getDeclaredMethod("refl");  
        demomethod.setAccessible(true);  
        demomethod.invoke(clazz.newInstance());  
    }  
});

```
#### 14.遍历所有类下的所有方法
```java
XposedHelpers.findAndHookMethod(ClassLoader.class, "loadClass", String.class, new XC_MethodHook() {  
    @Override  
    protected void afterHookedMethod(MethodHookParam param) throws Throwable {  
        super.afterHookedMethod(param);  
        Class clazz = (Class) param.getResult();  
        String clazzName = clazz.getName();  
        //排除非包名的类  
        if(clazzName.contains("com.zj.wuaipojie")){  
            Method[] mds = clazz.getDeclaredMethods();  
            for(int i =0;i<mds.length;i++){  
                final Method md = mds[i];  
                int mod = mds[i].getModifiers();  
                //去除抽象、native、接口方法  
                if(!Modifier.isAbstract(mod)  
                    && !Modifier.isNative(mod)  
                    &&!Modifier.isAbstract(mod)){  
                    XposedBridge.hookMethod(mds[i], new XC_MethodHook() {  
                        @Override  
                        protected void beforeHookedMethod(MethodHookParam param) throws Throwable {  
                            super.beforeHookedMethod(param);  
                            Log.d("zj2595",md.toString());  
                        }  
                    });  
                }  

           }  
        }  

    }  
});

```
#### 15.字符串赋值定位
```java
XposedHelpers.findAndHookMethod("android.widget.TextView", lpparam.classLoader, "setText", CharSequence.class, new XC_MethodHook() {  
    @Override  
    protected void beforeHookedMethod(MethodHookParam param) throws Throwable {  
        super.beforeHookedMethod(param);  
        Log.d("zj2595",param.args[0].toString());  
                if(param.args[0].equals("已过期")){  
                    printStackTrace();  
                }
    }  
});
private static void printStackTrace() {  
    Throwable ex = new Throwable();  
    StackTraceElement[] stackElements = ex.getStackTrace();  
    for (int i = 0; i < stackElements.length; i++) {  
        StackTraceElement element = stackElements[i];  
        Log.d("zj2595","at " + element.getClassName() + "." + element.getMethodName() + "(" + element.getFileName() + ":" + element.getLineNumber() + ")");  
    }  
}
```
#### 16.点击事件监听
```java
Class clazz = XposedHelpers.findClass("android.view.View", lpparam.classLoader);
XposedBridge.hookAllMethods(clazz, "performClick", new XC_MethodHook() {  
    @Override  
    protected void afterHookedMethod(MethodHookParam param) throws Throwable {  
        super.afterHookedMethod(param);  
        Object listenerInfoObject = XposedHelpers.getObjectField(param.thisObject, "mListenerInfo");  
        Object mOnClickListenerObject = XposedHelpers.getObjectField(listenerInfoObject, "mOnClickListener");  
        String callbackType = mOnClickListenerObject.getClass().getName();  
        Log.d("zj2595",callbackType);  
    }  
});

```
#### 17.改写布局
```java
XposedHelpers.findAndHookMethod("com.zj.wuaipojie.ui.ChallengeSixth", lpparam.classLoader,  
        "onCreate", Bundle.class, new XC_MethodHook() {  
    @Override  
    protected void afterHookedMethod(MethodHookParam param) throws Throwable {  
        super.afterHookedMethod(param);  
        View img = (View)XposedHelpers.callMethod(param.thisObject,  
                "findViewById", 0x7f0800de);  
        img.setVisibility(View.GONE);  

    }  
});

```