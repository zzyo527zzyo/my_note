### MVC和MVVM的区别
```
MVC 的数据是在 Model 层之后由 Controller 手动传递给 View 的，View 本身无法感知数据变化；

而 MVVM 的数据虽然源头也在 Model，但会通过 ViewModel 这个中间层暴露为可观察的对象，View 可以通过livedata自动监听这些数据的变化并实时更新 UI。
```
### 加载元数据
```
PackageManager pm = getPackageManager(); // 获取应用包管理器  
// 从应用包管理器中获取当前的活动信息  
ActivityInfo act = pm.getActivityInfo(getComponentName(), PackageManager.GET_META_DATA);  
Bundle bundle = act.metaData; // 获取活动附加的元数据信息  
String value = bundle.getString("weather"); // 从包中取出名叫weather的字符串  
tv_meta.setText("来自元数据信息：今天的天气是"+value); // 在文本视图上显示文字
```