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
This document will show how to compile OceanBase.

## OS compatibility list

| OS | Ver. | Arch | Compilable | Package Deployable | Compiled Binary Deployable | Mysqltest Passed |
| ---- | ---- | ---- | ---- | ---- | ---- | ---- |
| Alibaba Cloud Linux | 2.1903 | x86_64 | ✅ | ✅ | ✅ | ✅ |
| CentOS | 7.2, 8.3 | x86_64 | ✅ | ✅ | ✅ | ✅ |
| Debian | 9.8, 10.9 | x86_64 | ✅ | ✅ | ✅ | ✅ |
| Fedora | 33 | x86_64 | ✅ | ✅ | ✅ | ✅ |
| MacOS | any | x86_64 | ❌ | ❌ | ❌ | ❌ |
| openSUSE | 15.2 | x86_64 | ✅ | ✅ | ✅ | ✅ |
| OpenAnolis | 8.2 | x86_64 | ✅ | ✅ | ✅ | ✅ |
| SteamOS | 3.4.8 | x86_64 | ❓ | ✅ | ✅ | ❓ |
| SUSE | 15.2 | x86_64 | ✅ | ✅ | ✅ | ✅ |
| Ubuntu | 16.04, 18.04, 20.04 | x86_64 | ✅ | ✅ | ✅ | ✅ |
| UOS | 20 | x86_64 | ✅ | ✅ | ✅ | ✅ |

## How to compile

This document will show how to build oceanbase. 

### Preparation

Before building, you need to confirm that your device has installed the necessary software.

#### Redhat based (, including CentOS, Fedora, OpenAnolis, RedHat, UOS, etc.)

```
yum install git wget rpm* cpio make glibc-devel glibc-headers binutils m4
```

#### Debian based (, including Debian, Ubuntu, etc.)

```
apt-get install git wget rpm rpm2cpio cpio make build-essential binutils m4
```

#### SUSE based (, including SUSE, openSUSE, etc.)

```
zypper install git wget rpm cpio make glibc-devel binutils m4
```

### debug mode

```
bash build.sh debug --init --make
```

### release mode

```
bash build.sh release --init --make
```

### RPM packages

```
sudo yum install rpm-build
bash build.sh rpm --init && cd build_rpm && make -j16 rpm
```
