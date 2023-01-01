# Preface

There are a lot of tools to make it easy to develop, debug, test in Java, Go, Python etc, but OceanBase is one of distributed C++ databases, it is more difficult to be developed, debugged and tested than the application which is being implemented by Java, Scala, Go etc. Here is the OceanBase Developer Guideline, which tell developers how to compile, setup, debug and test,  provide one quick start way for developers:

1. [How to compile?](https://github.com/oceanbase/oceanbase/wiki/Compile)
2. [How to setup IDE?](https://github.com/oceanbase/oceanbase/wiki/Set_IDE)
3. [How to deploy?](https://github.com/oceanbase/oceanbase/wiki/Deploy)
4. [How to deploy with docker?](https://github.com/oceanbase/oceanbase/wiki/Deploy_with_Docker)
5. [How to debug?](https://github.com/oceanbase/oceanbase/wiki/Debug)
6. [How to run tests?](https://github.com/oceanbase/oceanbase/wiki/Test)
7. [How to contribute?](https://github.com/oceanbase/oceanbase/wiki/Contribute-to-OceanBase)

# Abstract

This document will demostrate how to debug OceanBase. 

## QuickStart

If the cluster is being deployed according to this document [How to deploy?](https://github.com/oceanbase/oceanbase/wiki/Deploy), please do as the following command:
```
cd {your_oceanbase_project}/tools/deploy # 进入项目目录下的tools/deploy目录
./obd.sh gdb
```

This command will attach observer and start to debug:

```
0x00007fad3e74a9fd in nanosleep () from /lib64/libc.so.6
Missing separate debuginfos, use: debuginfo-install glibc-2.17-326.el7_9.x86_64 libaio-0.3.109-13.el7.x86_64
(gdb) bt
#0  0x00007fad3e74a9fd in nanosleep () from /lib64/libc.so.6
#1  0x00007fad3e74a894 in sleep () from /lib64/libc.so.6
#2  0x00000000064986cd in oceanbase::observer::ObServer::wait() (this=0x10dfcd00 <oceanbase::observer::ObServer::get_instance()::THE_ONE>) at ./src/observer/ob_server.cpp:1085
#3  0x0000000003a9be26 in main (argc=17, argv=0x7ffffe5c98a8) at ./src/observer/main.cpp:535
(gdb) list main
390	./src/observer/main.cpp: there is no the target file.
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

## start observer

When start observer in the second time, it can be started without paramets, it will automatically load the parameter in the last time, so it can be done as the following: 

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

So, it is able to start to debug observer by directly run `gdb observer`:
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
