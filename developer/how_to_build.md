## How to build
This document will show how to build oceanbase. 

### Preparation

Before building, you need to confirm that your device has installed the necessary software.

#### Redhat based (, including CentOS, Fedora, OpenAnolis, RedHat, UOS, etc.)

```sh
yum install git wget rpm* cpio make glibc-devel glibc-headers binutils
```

#### Debian based (, including Debian, Ubuntu, etc.)

```sh
apt-get install git wget rpm rpm2cpio cpio make build-essential binutils
```

#### SUSE based (, including SUSE, openSUSE, etc.)

```sh
zypper install git wget rpm cpio make glibc-devel binutils
```

### debug mode

```bash
bash build.sh debug --init --make
```

### release mode

```bash
bash build.sh release --init --make
```

### RPM packages

```bash
bash build.sh rpm --init && cd build_rpm && make -j16 rpm
```
