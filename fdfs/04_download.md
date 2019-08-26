FastDFS文件下载原理
----

文件下载的原理如下图所示

![upload原理](./resource/images/download.png)

1. client询问tracker下载文件的storage，参数为文件标识（组名和文件名）
2. tracker返回一台可用的storage
3. client直接和storage通讯完成文件下载
