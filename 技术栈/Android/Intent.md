## intent
### CLEAR_TOP 确保目标 Activity 成为新的栈顶，并清理其上层**
```
Intent intent = new Intent(this, JumpSecondActivity.class); intent.setFlags(Intent.FLAG_ACTIVITY_CLEAR_TOP); 
startActivity(intent);
[ MainActivity ] → [ JumpSecondActivity ] → [ ThirdActivity ]
[ MainActivity ] → [ JumpSecondActivity ]
```
### NEW_TASK | CLEAR_TASK 销毁当前任务栈中所有已存在的 Activity
- **将目标 Activity 作为该栈中唯一的 Activity 启动**
``` 
Intent intent = new Intent(this, LoginActivity.class); intent.setFlags(Intent.FLAG_ACTIVITY_NEW_TASK | Intent.FLAG_ACTIVITY_CLEAR_TASK); startActivity(intent);
[LoginActivity] → [MainActivity] → [ProfileActivity] → [SettingsActivity]
[LoginActivity]
```

| 需求            | 推荐标志                        |     |
| ------------- | --------------------------- | --- |
| 清空所有页面，打开新页面  | `NEW_TASK \| CLEAR_TASK`    |     |
| 返回某个已有页面并清理上方 | `CLEAR_TOP`（配合 `singleTop`） |     |
| 避免重复创建栈顶页面    | `SINGLE_TOP`                |     |
| 页面用完就消失       | `NO_HISTORY`                |     |

### Action
| Action 常量              | 作用          | 示例                                                                   |
| ---------------------- | ----------- | -------------------------------------------------------------------- |
| `Intent.ACTION_VIEW`   | 查看/打开内容     | 打开网页、图片、联系人                                                          |
| `Intent.ACTION_SEND`   | 分享文本/文件     | “分享到微信”、“发送邮件”                                                       |
| `Intent.ACTION_DIAL`   | 打开拨号界面      | `tel:10086`                                                          |
| `Intent.ACTION_CALL`   | 直接拨打电话（需权限） | 需 `<uses-permission android:name="android.permission.CALL_PHONE" />` |
| `Intent.ACTION_SENDTO` | 发送短信/邮件     | `smsto:10086`                                                        |
| `Intent.ACTION_EDIT`   | 编辑某项内容      | 编辑联系人                                                                |
| `Intent.ACTION_MAIN`   | 应用主入口       | Launcher 启动 App 时使用                                                  |
| `Intent.ACTION_PICK`   | 从列表中选择一项    | 选择图片、联系人                                                             |
### intent网络请求
```
Intent intent = new Intent(); intent.setAction(Intent.ACTION_VIEW); 
Action intent.setData(Uri.parse("https://www.google.com")); startActivity(intent); // 系统弹出浏览器选择框
```
### Intent.ACTION_CALL 
```
Intent intent = new Intent(); // 创建一个新意图  
intent.setAction(Intent.ACTION_DIAL); // 设置意图动作为准备拨号  
Uri uri = Uri.parse("tel:" + phoneNo); // 声明一个拨号的Uri  
intent.setData(uri); // 设置意图前往的路径  
startActivity(intent); // 启动意图通往的活动页面
```
### Intent.ACTION_SENDTO
```
Intent intent = new Intent(); // 创建一个新意图  
intent.setAction(Intent.ACTION_SENDTO); // 设置意图动作为发短信  
Uri uri = Uri.parse("smsto:" + phoneNo); // 声明一个发送短信的Uri  
intent.setData(uri); // 设置意图前往的路径  
startActivity(intent); // 启动意图通往的活动页面
```

```
`Intent` 内部使用 **Binder 机制**进行数据传输，而 Binder 要求所有数据必须是 **可跨进程序列化的类型**，包括：

- 基本类型（int, long, boolean, String 等）
- `Parcelable` 对象（Android 推荐的高效序列化接口）
- `Serializable` 对象（效率较低，但也可用）
- `Bundle`（内部元素也需满足上述要求）
- `CharSequence`、`ArrayList`、`ArrayMap` 等系统支持的容器
```