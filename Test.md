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
This document will demostrate how to run OceanBase unit test and MySQL test. 

# Run Unit Tests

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

Because there are many test cases need to be ran,  it may take more than 1 hour to finish.

### run single unittest

If you want to run a specific unit test, you can find the directory where the corresponding unit test is located, and after compiling, run the corresponding binary file. The following takes test_base64_encode as an example. The test_base64_encode test is in the unittest/sql/common directory, execute the steps:
```cpp
cd build_debug/unittest/sql/common
make -j 4
./test_base64_encode
```

# Run MySQL Tests

## Preconditions

Before running mysqltest,  we need to start up a cluster frist,  here we recommend you using OBD (OceanBase Deploy) to start up a cluster. For how to use OBD,  please refer to [How to use OBD](https://github.com/oceanbase/obdeploy).

Also，we need to understand the meaning of the following two nouns before we start running mysqltest：

- case:  The smallest unit for executing mysqltest. A case contains at least one test file and one result file.
- suite:  A collection of cases, called a suite.

## How to start
We provide three different test modes, they are Full test、Single suite test and single case test,  the following is the introduction of these three test modes

### Full test

If you want to execute all test cases under the path of mysql_test/test_suite,  you can use the command as follows: 
```cpp
cd tools/deploy/mysql_test/
obd test mysqltest <deploy name> --all
```

### Single suite test

If you want to execute the test cases in the suite specified under mysql_test/test_suite,  takes testing ./mysql_test/test_suite/alter as example,  you can use the command as follows
```cpp
cd tools/deploy/mysql_test/
obd test mysqltest <deploy name> --suite=alter
```

### Single case test

If you want to test a special case, such as mysql_test/test_suite/alter/t/alter_log_archive_option.test,  the command is as follows:
```cpp
cd tools/deploy/mysql_test/
obd test mysqltest <deploy name> --test-dir ./mysql_test/test_suite/alter/t --result-dir ./mysql_test/test_suite/alter/r --test-set alter_log_archive_option
```

### Parameter description

For more information about parameters, please refer to [OBD tools parameters description](https://www.oceanbase.com/docs/community-obd-cn-10000000001031935).

#### deploy name
The parameter <deploy name>  is the name of the cluster,  which is the cluster name specified when you use obd to start the cluster
#### --suite-dir
The option --suite-dir is the directory where the suite is located,  the default is ./mysql_test/test_suite.
#### --all
The option --all means to execute all suites under --suite-dir. 
#### --suite
The option --suite means that a collection of suites needs to be executed. If you want to execute multiple suites, you need to use commas (,) to separate them.
#### --test-dir
The option --test-dir means the directory where the test file is located, the default is ./t
#### --result-dir
The option --result-dir means the directory where the result file is located, the default is ./r.
#### --test-set
The option --test-set means the set of cases to be executed. If you want to execute multiple cases, please use commas (,) to separate them.

## Notice

- If you are not in the ./test directory when you execute the above obd operation command, please adjust the specific paths of --test-dir and --result-dir
- Some cases contain relative paths, we strongly recommend that you need to execute mysql_test in the ./test directory, otherwise it may cause the failure of the test case
- If you want to retry when test case failed, you can add --auto-retry
