### 前台服务权限（Android 9+ 必需）
```
<uses-permission android:name="android.permission.FOREGROUND_SERVICE" />
```
### 如果是媒体播放类前台服务（Android 14+ 需要）
```
<uses-permissionandroid:name="android.permission.FOREGROUND_SERVICE_MEDIA_PLAYBACK" />
```
### 创建通知
```
// 1. 创建通知（使用 NotificationCompat.Builder） 
val notification = NotificationCompat.Builder(this, "channel_id") .setSmallIcon(R.drawable.ic_baseline_notifications_none_24) 
.setContentTitle("这是通知标题") 
.setContentText("这是通知内容") 
.setPriority(NotificationCompat.PRIORITY_LOW) 
.setOngoing(true) 
// 表示持续运行，不能被用户滑动关闭 
.build() 
// 2. 启动前台服务 
startForeground(1, notification)
```
### Service的生命周期
```
onCreate(),
onStartCommand(),
onBind(),
onUnbind(),
onRebind(),
onDestroy()
```
### 开关service
```
startService()、bindService()开启绑定service，
stopSelf()、stopService()停止Service的运行
```
### 绑定service
``` java
private ServiceConnection conn = new ServiceConnection() {
    @Override
    public void onServiceConnected(ComponentName name, IBinder service) {
        // 服务连接成功，获取服务实例
        MyService.MyBinder binder = (MyService.MyBinder) service;
        myService = binder.getService(); // 获取 Service 实例
        // 可在此处调用服务方法
        // myService.doSomething();
    }

    @Override
    public void onServiceDisconnected(ComponentName name) {
        // 服务断开连接（如进程被杀死）
        myService = null; // 清理引用，避免空指针
    }
};
绑定式service通过ServiceConneciton，重写onServiceConnection和onServiceDisConneciton方法，通过ibander建立连接
绑定后service就跟activity的生命周期进行绑定
```
