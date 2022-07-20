
# 《OceanBase Develop Manual》: how to build OceanBase source code

The article is a guidance about how to build OceanBase source code. 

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
| SUSE | 15.2 | x86_64 | ✅ | ✅ | ✅ | ✅ |
| Ubuntu | 16.04, 18.04, 20.04 | x86_64 | ✅ | ✅ | ✅ | ✅ |
| UOS | 20 | x86_64 | ✅ | ✅ | ✅ | ✅ |


## How to build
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
