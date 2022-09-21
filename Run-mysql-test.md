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
### Parameter Description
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

For more information about parameters, please refer to [OBD tools parameters description](https://open.oceanbase.com/docs/obd-cn/V1.4.0/10000000000437008)
## Notice

- If you are not in the ./test directory when you execute the above obd operation command, please adjust the specific paths of --test-dir and --result-dir
- Some cases contain relative paths, we strongly recommend that you need to execute mysql_test in the ./test directory, otherwise it may cause the failure of the test case
- If you want to retry when test case failed, you can add --auto-retry
