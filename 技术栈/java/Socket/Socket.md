### UDP
```
通过使用socket和packet进行多收多发
```
### TCP
```
客户端使用socket指定服务端的主机名和端口，服务端使用packet，
由于TCP是建立连接的稳定通信，所以实现多收多发需要为每一个socket建立线程
```