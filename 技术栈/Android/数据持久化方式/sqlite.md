### 数据库版本升级
```
在openhelper里面的onupgrade（）中写入alter table,
在每次调用 getWritableDatabase() 或 getReadableDatabase() 时,
系统会检查当前数据库的实际版本号，如果不一致就会直接调用onupgrade（）方法
```