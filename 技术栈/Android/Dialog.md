 ### Dialog
```
// 创建提醒对话框的建造器  
AlertDialog.Builder builder = new AlertDialog.Builder(this);  
builder.setTitle("尊敬的用户"); // 设置对话框的标题文本  
builder.setMessage("你真的要卸载我吗？"); // 设置对话框的内容文本  
// 设置对话框的肯定按钮文本及其点击监听器  
builder.setPositiveButton("残忍卸载", new DialogInterface.OnClickListener() {  
@Override  
public void onClick(DialogInterface dialog, int which) {  
tv_alert.setText("虽然依依不舍，但是只能离开了");  
}  
});  
// 设置对话框的否定按钮文本及其点击监听器  
builder.setNegativeButton("我再想想", new DialogInterface.OnClickListener() {  
@Override  
public void onClick(DialogInterface dialog, int which) {  
tv_alert.setText("让我再陪你三百六十五个日夜");  
}  
});  
AlertDialog alert = builder.create(); // 根据建造器构建提醒对话框对象  
alert.show(); // 显示提醒对话框
```
### 屏幕旋转时Dialog消失的问题
```
当屏幕旋转时，AlertDialog会消失，不会保存如EditText上的文字，DialogFragment解决了横竖屏幕切换Dialog消失的问题，

使用时不能使用传统的fragment添加方式，要使用AlertDialogFragment dialog = new AlertDialogFragment(); dialog.show(getSupportFragmentManager(), "dialogFragment"); 添加才能保证显示出对话框
```
### ContentProvider
| URI 示例                                                           | 来源     | 说明                        |
| ---------------------------------------------------------------- | ------ | ------------------------- |
| `content://com.example.chapter07.provider.UserInfoProvider/user` | 你自己定义的 | `authorities` 是你自定义的包名+类名 |
| `content://contacts/people`                                      | 系统自带   | 访问联系人                     |
| `content://sms/`                                                 | 系统自带   | 访问短信（需权限）                 |
| `content://media/external/images/media`                          | 系统自带   | 访问相册                      |
```
//联系人容器
Uri raw_uri = Uri.parse("content://com.android.contacts/raw_contacts");
//联系人数据
Uri uri = Uri.parse("content://com.android.contacts/data");
```