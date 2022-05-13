# 《OceanBase开发者手册》之二 如何运行测试



《OceanBase开发者手册》 主要指导开发者如何参与到OceanBase 的研发, 铺平参与OceanBase 开发的准备工作遇到的问题, 当前章节大概这几篇文章, 未来可能会增加部分文章, 目前OceanBase 源码参考OceanBase 开源官网的[《开源数据库OceanBase源码解读》 系列](https://open.oceanbase.com/articles/8600129) :

1. [如何编译OceanBase源码](how_to_build)
2. [如何设置IDE开发环境](how_to_setup_ide)
3. [如何成为OceanBase Contributor](how_to_contribute)
4. [如何修改OceanBase文档](how_to_modify_docs)
5. [如何debug OceanBase](how_to_debug)
6. [如何运行测试](how_to_test)
7. [如何修bug](how_to_fix_bug)
8. [RoadMap](roadmap)

本文将介绍, 完成代码开发后, 如何做自我测试, 保证代码质量, OceanBase 有一整套完整测试, 但当前在开源外部环境下, 比较难部署和自动化测试, 目前放出来完成最简单的单元测试, 未来会增加cicd 甚至一些简单的集成测试, 如sqllancer等等. 未来待补充. 


## 单元测试
前提条件, 需要已经完整编译了源码, 参考[如何编译OceanBase源码](how_to_build). 
```
# cd build_debug/unittest/
#make -j 4
#./run_tests.sh
```
整个过程, 需要1个小时。

### 运行特定单元测试用户

如果需要运行某个特定的单元测试，可以找到对应单元测试所在的目录，编译后，运行对应的二进制文件即可。下面以 `test_base64_encode` 为例说明。
`test_base64_encode` 测试在 `unittest/sql/common` 目录下，执行步骤：
```
1. cd build_debug/unittest/sql/common
2. make
3. ./test_base64_encode
```