# Preface

There are a lot of tools to make it easy to develop, debug, test in Java, Go, Python etc., but OceanBase is one of distributed C++ databases, it is more difficult to be developed, debugged and tested than the application which is being implemented by Java, Scala, Go etc. Here is the OceanBase Developer Guideline, which tell developers how to compile, setup, debug and test,  provide one quick start way for developers:

1. [How to compile?](https://github.com/oceanbase/oceanbase/wiki/Compile)
2. [How to setup IDE?](https://github.com/oceanbase/oceanbase/wiki/Set_IDE)
3. [How to deploy?](https://github.com/oceanbase/oceanbase/wiki/Deploy)
4. [How to deploy with docker?](https://github.com/oceanbase/oceanbase/wiki/Deploy_with_Docker)
5. [How to debug?](https://github.com/oceanbase/oceanbase/wiki/Debug)
6. [How to run tests?](https://github.com/oceanbase/oceanbase/wiki/Test)
7. [How to contribute?](https://github.com/oceanbase/oceanbase/wiki/Contribute-to-OceanBase)

# Abstract
In order to easily read the code of OceanBase, suggest using one IDE which is easily index the symbol of OceanBase, in Windows, recommend `Souce Insight` can be used, in Mac or Linux, recommend that `VSCode + ccls` can be used to read the code. Due to it is very easy to use `Source Ingisht`, so the document skip introduction how to use `Souce Insight`.

This document introduce how to setup `VSCode + ccl`, which is very convenient to read the code of OceanBase. [ccls](https://github.com/MaskRay/ccls) is based on [cquery](https://github.com/jacobdufault/cquery), which is one of C/C++/Objective-C  [LSP](https://en.wikipedia.org/wiki/Language_Server_Protocol)s (In one word, LSP is used to provide programming language-specific features like code completion, syntax highlighting and marking of warnings and errors, as well as refactoring routines. ).

The number of OceanBase code is pretty huge and OceanBase can't be compiled under Mac or Windows, so recommend that download the code on the remote server, start VSCode to access the code under the remote server. 

# config ccls on remote server

**Attention**
The following `/path/to` just means the path example, please replace it with real path. 

## Introduction

In the C/C++ LSP, the famous tools are clangd and ccls, here we recommend ccls, because:

1. The speed of building index of ccls is slower than that of clangd, but after building, the speed of accessing index of ccls is faster than that of clangd. 
2. Unity building doesn't be supported by clangd, but OceanBase is being built by unity, failed to build index through compile_commands.json by clangd. 

**NOTE**:

1. Here are how to setup ccls in CentOS7, please refer to [ccls build wiki](https://github.com/MaskRay/ccls/wiki/Build) for more details.
2. If there are no special version, please do as the following instructions. 

## Dependency

### **CMake installation**

Require 3.8 or higher version, if CMake has been installed, please skip this step. Please download cmake from [cmake official site](https://cmake.org/download/) and install it. 
```shell
# Download cmake
wget https://cmake.org/files/v3.20/cmake-3.20.0-linux-x86_64.tar.gz

# extract
tar -xvf cmake-3.20.0-linux-x86_64.tar.gz

# setup one soft link 
ln -s /path/to/cmake-3.20.0-linux-x86_64/bin/cmake /usr/bin/cmake

# check the cmake's version, here is 3.20.0
cmake --version

```

### **GCC installation**

Require GCC 7.2 or higher version, if GCC has been installed, please skip this step, here is the example how to install gcc-7.4.0.
Before installing gcc, please install the following dependence:

- g++：yum install gcc-c++
- lbzip2：yum -y install lbzip2 bz2
- makeinfo：yum -y install texinfo
```shell
# download gcc-7.4.0 source code
wget https://mirrors.tuna.tsinghua.edu.cn/gnu/gcc/gcc-7.4.0/gcc-7.4.0.tar.gz --no-check-certificate

# extract the source code
tar -xvf gcc-7.4.0.tar.gz

# fetch dependency
cd gcc-7.4.0
./contrib/download_prerequisites

# If failed to download the dependency due to network failure, 
# please manually download the dependency and move them to the root path of gcc, 
# the version of dependency follow the document contrib/download_prerequisites
# The download link is https://gcc.gnu.org/pub/gcc/infrastructure/
# mv mpfr-3.1.4 gcc-7.4.0/mpfr

# create the target installation directory
mkdir build

# generate configuration with target installation path( please use absolutely path). 
./configure --prefix=/path/to/gcc-7.4.0/build -disable-multilib

# build
make -j 8
make install

# setup the env variables
export PATH=/path/to/gcc-7.4.0/build/bin:$PATH
export CC=`which gcc`
export CXX=`which g++`
export LD_LIBRARY_PATH=/path/to/gcc-7.4.0/build/lib64:$LD_LIBRARY_PATH

# update gcc shared library
sudo cp /path/to/gcc-7.4.0/build/lib64/libstdc++.so.6.0.24 /lib64
sudo rm /lib64/libstdc++.so.6
sudo ln -s /lib64/libstdc++.so.6.0.24 /lib64/libstdc++.so.6

# check gcc shared library
ll /lib64/libstdc++.so.6

# check version，here show 7.4.0
gcc --version

```

### **llvm installation**

Require llvm version 7 or higher version, recommend version 11,  here is the example with llvm-11.1.0. 
```shell
# Download "Pre-Built Binaries" from https://releases.llvm.org/download.html
wget https://github.com/llvm/llvm-project/releases/download/llvmorg-11.1.0/clang+llvm-11.1.0-x86_64-linux-gnu-ubuntu-16.04.tar.xz

# extract the package
tar -xvf clang+llvm-11.1.0-x86_64-linux-gnu-ubuntu-16.04.tar.xz

# set path env variable
export PATH=$PATH:/path/to/clang+llvm-11.1.0-x86_64-linux-gnu-ubuntu-16.04/bin

# check version，here is 11.1.0
clang --version
```

## ccls installation
Here demostrate how to install ccls after resolve the previous dependency.
```shell
# download the source code
git clone --depth=1 --recursive https://github.com/MaskRay/ccls
cd ccls

# install zlib-devel
yum install zlib-devel

# set g++、clang/llvm path
cmake -H. -BRelease -DCMAKE_BUILD_TYPE=Release -DCMAKE_CXX_COMPILER=/path/to/gcc-7.4.0/build/bin/g++ -DCMAKE_PREFIX_PATH=/path/to/clang+llvm-11.1.0-x86_64-linux-gnu-ubuntu-16.04
cmake --build Release

# set path, it can be set in ~/.bashrc or ~/.zsh 
# export PATH=$PATH:/path/to/ccls/Release
# there is another way to copy ccls to /usr/bin 
sudo cp /path/to/ccls/Release/ccls /usr/bin

# check the ccls version
ccls --version

```
If everything is fine, ccls's version can be show correctly. 

# VSCode configuration

## Remote Plugin
The source code has been located in the remote machine, it is easy to setup debugging environment in remote machine, at the same time, application can be run faster because remote machine is more powerful.  User can easily access the source code on the remote machine even when something is wrong with the network, just wait reload after reconnect the remote server. 

### installation
Download and install the Remote plugin from the VSCode extension store.

![image.png](https://cdn.nlark.com/yuque/0/2022/png/106206/1672226833170-8961a1e0-f3e0-46c4-9f06-43cb9c2f77ca.png)

### Usage
**NOTE**：Make sure the connection between the local machine and the remote machine is fine. 
After installation the plugin, there is one icon in the left bottom corner of VSCode. 

![image.png](https://cdn.nlark.com/yuque/0/2022/png/106206/1672226909238-32d44036-7899-4657-a4b7-beedd8ae5ca4.png)

Press the icon and select `Connect to Host`, or press shortkey `ctrl+shift+p` and select `Remote-SSH:Connect to Host`:

![image.png](https://cdn.nlark.com/yuque/0/2022/png/106206/1672226980519-43e24803-1339-4f74-8535-17f74745aa66.png)

Input user@remote_ip in the input frame, VSCode will create one new window, please input password in the new window:

![image.png](https://cdn.nlark.com/yuque/0/2022/png/106206/1672370147275-84803eae-af92-4fbd-98c6-109874d9c976.png)

After input the password, VSCode will connect the remote server, it is ready to open the remote machine's file or directory. 

If use the specific port, please choose `Add New SSH Host`, then input ssh command, then choose one configuration file to sore the ssh configuration. 

![image.png](https://cdn.nlark.com/yuque/0/2022/png/106206/1672370296656-9e259c94-e273-4c0b-ab8d-b4e5ab81e4fd.png)

![image.png](https://cdn.nlark.com/yuque/0/2022/png/106206/1672370232586-90efcd62-03d8-4465-b18c-cc8c009f98cf.png)
After that, the configured machines can be found in the `Connect to Host`. 

Password need to be input everytime, if want to skip this action, please configure SSH security login with credential. 

## C/C++ plugin

C/C++ plugin can be download and install in VSCode extension store in the case of simple scenarios:

![image.png](https://cdn.nlark.com/yuque/0/2022/png/106206/1672370378234-b1d264f7-f34a-47e0-b7aa-5b352af9e3dd.png)
C/C++ plugin can automatically code completion and syntax highlighting, but this plugin failed to build index for OceanBase, it is hard to jump the symbol of OceanBase. 

## ccls plugin

### Install ccls plugin

![image.png](https://cdn.nlark.com/yuque/0/2022/png/106206/1672370482529-0007fae8-8e24-42ed-b14b-e163f89d40a0.png)

if ccls will be used, suggest to uninstall C/C++ plugin. 

### Configure ccls plugin
1. press the setting icond and choose **Extension Settings**

![image.png](https://cdn.nlark.com/yuque/0/2022/png/106206/1672370602812-710cb0aa-dc18-44f2-8b65-7291412758b8.png)

2. find the setting Ccls>Clang.Resource Dir ，set ccls clang path `ccls.clang.resourceDir`为`/path/to/clang+llvm-11.1.0-x86_64-linux-gnu-ubuntu-16.04/lib/clang/11.1.0`

![image.png](https://cdn.nlark.com/yuque/0/2022/png/106206/1672370732194-241c0a40-c7e8-4a24-9ffc-f1c70fbd853b.png)

3. Set config ccls.index.threads. CCLS use 80% of the system cpu cores as the parallelism in default. We can search `threads` in vscode config page and set the number like below.

> As default, oceanbase built in unity mode and it costs more memory than usual case. The system maybe hangs if the parallelism is too high such as 8C 16G system.

![image](https://github.com/oceanbase/oceanbase/assets/5187215/b9fb4dff-79e8-4785-902b-dea8436f2f64)


## Usage

1. git clone the source code from [https://github.com/oceanbase/oceanbase](https://github.com/oceanbase/oceanbase)
2. use the following content as one script gen_compile_commands.sh：
```shell
touch ~/gen_compile_commands.sh

echo -e "CURRENT_DIR=`pwd`
TARGET_FILE=compile_commands.json
./build.sh debug --init -DCMAKE_EXPORT_COMPILE_COMMANDS=ON
mv build_debug/\$TARGET_FILE \$CURRENT_DIR
"> ~/gen_compile_commands.sh

chmod +x ~/gen_compile_commands.sh
```

3. Compile OceanBase
```shell
cd code_path_of_oceanbase/
~/gen_compile_commands.sh
sh build.sh ccls --init

```
After that, compile_commands.json can be found in the directory of code_path_of_oceanbase.

After finish previous steps, please restart VSCode, the building index precedure can be found at the bottom of VSCode:

![image.png](https://cdn.nlark.com/yuque/0/2022/png/106206/1672370872215-a995a681-7720-43bb-b690-dab8a11d7fc7.png)

After finish building index, the function's reference and class member can be easily found for any opened file as the following example:

![image.png](https://cdn.nlark.com/yuque/0/2022/png/106206/1672370997746-11beb619-56c5-46ad-88a3-12ead1780109.png?x-oss-process=image%2Fresize%2Cw_674%2Climit_0)

Recommend set ccls shortkey:

![image](https://cdn.nlark.com/yuque/0/2022/png/106206/1672371098121-0ab7249c-a492-4031-a665-15c0e4e53539.png?x-oss-process=image%2Fresize%2Cw_674%2Climit_0)

![image](https://cdn.nlark.com/yuque/0/2022/png/106206/1672371282152-9295a833-b8b4-4a40-ac60-9a88490007b8.png)


