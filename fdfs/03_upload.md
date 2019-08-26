FastDFS文件上传原理
----

文件上传的原理如下图所示

![upload原理](./resource/images/upload.png)

1. client询问tracker可以上传到哪一个storage,或者指定获取**某个组**的storage
2. tracker返回一台可用的storage
3. client直接和storage通讯完成文件上传
