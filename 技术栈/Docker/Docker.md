## 镜像
### 拉取镜像
```
docker pull xxx
```
### 查看镜像
```
docker images
```
### 保存镜像到本地
```
docker save -o 文件名 镜像名：版本(latest)
```
### 删除镜像
```
docker rmi nginx:latest
```
### 查看本地
```
docker ll
```
### 从本地加载镜像
```
docker load -i nginx.tar
```
## 容器
### 创建容器
```
docker run -d --name nginx -p 80:80 nginx
```
### 删除容器
```
docker rm mysql
```
### 查看运行中的容器
```
docker ps
```
### 查看所有容器
```
docker ps -a
```
### 暂停容器
```
docker stop nginx
```
### 运行容器
```
docker start nginx
```
### 查看容器日志
```
docker logs nginx
```
### 进入容器命令行
```
docker exec -it nginx bash
```
## 数据卷
### 创建数据卷
```
docker volumn create
```
### 查看所有数据卷
```
docker volumn ls
```
### 删除指定数据卷
```
docker volumn rm
```
### 查看某个数据卷的详情
```
docker volumn inspect html
```
### 删除所有未使用的数据卷
```
docker volumn prune 
```
### 数据卷挂载
**数据卷挂载只能在创建容器的时候做**
```
docker run -d --name nginx -p 80:80 -v html:/usr/share/nginx/html nginx
```
## 自定义镜像
### 创建镜像
```
docker bulid -t myimage:1.0 .
```

## 自定义网络
### 创建网络
```
docker network create 网络名
```
### 查看所有网络
```
docker network ls
```
### 删除指定网络
```
docker network rm
```
### 清除未使用的网络
```
docker network prune
```
### 使指定容器连接加入某网络
```
docker network connect 网络名 镜像名
```
### 使指定容器连接离开某网络
```
docker network disconnect
```
### 查看网络详情信息
```
docker network inspect
```
