FastDFS分布式文件系统概述
----

## 概述

* FastDFS是一个轻量级的开源分布式文件系统
* FastDFS主要解决了大容量的文件存储和高并发访问的问题，文件存取时实现了负载均衡
* FastDFS实现了软件方式的RAID，可以使用廉价的IDE硬盘进行存储
* 支持存储服务器在线扩容
* 支持相同内容的文件只保存一份，节约磁盘空间
* FastDFS只能通过Client API访问，不支持POSIX访问方式
* FastDFS特别适合大中型网站使用，用来存储资源文件（如：图片、文档、音频、视频等等）

## FastDFS与集中存储方案的对比

![FdfsVsNFS](./resource/images/fdfsVsNFS.png)
