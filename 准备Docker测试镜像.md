使用Docker准备测试环境非常方便：

选择1. 使用Dockerfile创建镜像是一个好主意参考： https://github.com/phinexdaz/fdfs_tracker

选择2. 使用tobato上传的测试镜像
* Windows版本(https://cloud.docker.com/swarm/tobato/repository/docker/tobato/centos7_fdfs/general) 

```
docker pull tobato/centos7_fdfs
docker run -it -a stdin --net=host --privileged --name centos7-fastdfs -v centos7_fdfs:latest /usr/sbin/init -D
```

* MAC版本(https://cloud.docker.com/swarm/tobato/repository/docker/tobato/centos7_fdfs_mac/general)

```
docker pull tobato/centos7_fdfs_mac
docker run -it -a stdin --privileged --name centos7-fastdfs_mac -v centos7_fdfs_mac:latest /usr/sbin/init -D -p 22122:22122 -p 32776:80 -p 23000:23000

```

