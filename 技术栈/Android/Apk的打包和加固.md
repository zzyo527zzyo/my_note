**### apk的打包流程
```
1.把资源文件打包成R.java文件 
2.将aidl文件打包成java(aidl是进程间的通信接口，例如用于生成绑定service中的内部类iBinder的代码模版)
3.将前两者和java代码合并生成.class字节码文件 
4.把class字节码转变成dex文件 
5.使用apkbuider工具合并升apk包 
6.最后签名发布
```
### apk加固流程
```
1.把打包好的apk文件解压缩，分离classes.dex文件和其他文件 
2.对源dex文件进行加密 
3.处理arr，获得壳dex并写入源dex文件的目录 
4.打包（即压缩成zip包）签名
```
### apk脱壳流程
```
1.把加固后的apk文件解压缩，找出加密的dex文件 
2.解密 
3.手动进行dex文件加载（hook覆盖未解密的dex文件1） 
4.正常运行
```