# 序
OceanBase 是一个分布式的C++应用, 相对拥有丰富工具的其他语言(如java, go)的应用来说, 开发, 调试和测试会变的复杂, 给开发者带来更多的门槛, 《OceanBase开发者手册》 帮助开发者如何更简单更快速的参与到OceanBase 的研发中, 帮助开发者快手上手OceanBase 内核研发.

1. [如何编译OceanBase源码](https://github.com/oceanbase/oceanbase/wiki/Compile_CN)
2. [如何设置IDE开发环境](https://github.com/oceanbase/oceanbase/wiki/Set_IDE_CN)
3. [如何部署编译binary](https://github.com/oceanbase/oceanbase/wiki/Deploy_CN)
4. [如何部署docker](https://github.com/oceanbase/oceanbase/wiki/Deploy_with_Docker_CN)
5. [如何调试OceanBase](https://github.com/oceanbase/oceanbase/wiki/Debug_CN)
6. [如何运行测试](https://github.com/oceanbase/oceanbase/wiki/Test_CN)
7. [如何成为OceanBase Contributor](https://github.com/oceanbase/oceanbase/wiki/Contribute-to-OceanBase-CN)

# 概述
本文介绍如何对 OceanBase 进行单步调试.

## 快速开始
如果是通过[如何部署编译binary](https://github.com/oceanbase/oceanbase/wiki/Deploy_CN) 进行部署集群, 则直接使用如下命令
```
cd {your_oceanbase_project}/tools/deploy # 进入项目目录下的tools/deploy目录
./obd.sh gdb
```

即可 attach 到 observer, 并开始 gdb 调试:

```
0x00007fad3e74a9fd in nanosleep () from /lib64/libc.so.6
Missing separate debuginfos, use: debuginfo-install glibc-2.17-326.el7_9.x86_64 libaio-0.3.109-13.el7.x86_64
(gdb) bt
#0  0x00007fad3e74a9fd in nanosleep () from /lib64/libc.so.6
#1  0x00007fad3e74a894 in sleep () from /lib64/libc.so.6
#2  0x00000000064986cd in oceanbase::observer::ObServer::wait() (this=0x10dfcd00 <oceanbase::observer::ObServer::get_instance()::THE_ONE>) at ./src/observer/ob_server.cpp:1085
#3  0x0000000003a9be26 in main (argc=17, argv=0x7ffffe5c98a8) at ./src/observer/main.cpp:535
(gdb) list main
390	./src/observer/main.cpp: 没有那个文件或目录.
(gdb) dir ../../
Source directories searched: /data/longda/observer1/../..:$cdir:$cwd
(gdb) dir /home/longda/repo/oceanbase
Source directories searched: /home/longda/repo/oceanbase:/data/longda/observer1/../..:$cdir:$cwd
(gdb) list main
390	extern "C" {
391	typedef void *(*reasy_pool_realloc_pt)(void *ptr, size_t size);
392	void reasy_pool_set_allocator(reasy_pool_realloc_pt alloc);
393	}
394	int main(int argc, char *argv[])
395	{
396	#ifndef OB_USE_ASAN
397	  init_malloc_hook();
398	#endif
399	  int64_t memory_used = get_virtual_memory_used();
```

## 无参数启动

当 observer 第二次启动的时候, 启动可以不带参数启动, 自动会读取上次启动的参数, 因此可以类似如下操作:

```
[longda@longda-dev observer1]$ cd /data/longda/observer1/
[longda@longda-dev observer1]$ ls
admin  audit  bin  etc  etc2  etc3  lib  log  run  store  tools
[longda@longda-dev observer1]$ bin/observer
bin/observer
[longda@longda-dev observer1]$ ps -ef |grep observer
longda   21636     1 99 17:39 ?        00:00:12 bin/observer
longda   22386 30325  0 17:40 pts/2    00:00:00 grep --color=auto observer
```

因此, 可以支持 gdb 直接运行 observer,  从而可以对 observer 的入口函数进行单步调试:
```
[longda@longda-dev observer1]$ cd /data/longda/observer1/
[longda@longda-dev observer1]$ gdb bin/observer
GNU gdb (GDB) Red Hat Enterprise Linux 7.6.1-120.el7
Copyright (C) 2013 Free Software Foundation, Inc.
License GPLv3+: GNU GPL version 3 or later <http://gnu.org/licenses/gpl.html>
This is free software: you are free to change and redistribute it.
There is NO WARRANTY, to the extent permitted by law.  Type "show copying"
and "show warranty" for details.
This GDB was configured as "x86_64-redhat-linux-gnu".
For bug reporting instructions, please see:
<http://www.gnu.org/software/gdb/bugs/>...
Reading symbols from /data/longda/observer1/bin/observer...done.
(gdb) dir /home/longda/repo/oceanbase
Source directories searched: /home/longda/repo/oceanbase:$cdir:$cwd
(gdb) b main
Breakpoint 1 at 0x3a9b2d9: file ./src/observer/main.cpp, line 397.
(gdb) r
Starting program: /data/longda/observer1/bin/observer
[Thread debugging using libthread_db enabled]
Using host libthread_db library "/lib64/libthread_db.so.1".

Breakpoint 1, main (argc=1, argv=0x7fffffffe268) at ./src/observer/main.cpp:397
397	  init_malloc_hook();
Missing separate debuginfos, use: debuginfo-install glibc-2.17-326.el7_9.x86_64 libaio-0.3.109-13.el7.x86_64
(gdb)
```
