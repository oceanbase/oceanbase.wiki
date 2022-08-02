## Before start
If you want to run unit testing, you need to compile the source code completely. For how to compile the source code, please refer to [Build from source code](https://github.com/oceanbase/oceanbase/wiki/Build-from-source-code)
## How to start
### run all unittest
If we debug build OceanBase project，we need to open debug_build folder and execute build command just like：
```cpp
cd build_debug/unittest/
make -j 4
./run_tests.sh
```

Because there are many test cases need to be ran,  it may take more than 1 hour to finish
### run single unittest
If you want to run a specific unit test, you can find the directory where the corresponding unit test is located, and after compiling, run the corresponding binary file. The following takes test_base64_encode as an example. The test_base64_encode test is in the unittest/sql/common directory, execute the steps:
```cpp
cd build_debug/unittest/sql/common
make -j 4
./test_base64_encode
```
