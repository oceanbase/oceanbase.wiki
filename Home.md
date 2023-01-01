# What is OceanBase Database

OceanBase is a distributed relational SQL database built from scratch. It is highly scalable, resilient and can take on both transactional and analytical workloads, and it is highly compatible with MySQL syntax and features. OceanBase can be deployed on virtual machines in any cloud or physical hosts on-premise. Meanwhile, since it is a multi-tenant cluster, users can achieve database resource pooling and improve their efficiency.


## Core features

- Scalable OLTP
   - Linear scalability by adding nodes to the cluster
   - Continuous availability with Paxos-based regional disaster tolerance
   - Partition-level leader distribution and transparent data shuffling
   - Convert distributed transactions across multi-node into local transactions via "table group" technology
   - Highly concurrent updates on hot row through early lock release (ELR)
   - Nearly unlimited connections in one instance on scalable nodes through decoupled session & thread
   - Prevent silent data corruption (SDC) through multidimensional data consistency checksum
   - No.1 in TPC-C benchmark with 707 million tpmC
- Operational OLAP
   - Process analytical tasks in one engine, no need to migrate data to OLAP engine
   - Analyze large amounts of data on multiple nodes in one OceanBase cluster with MPP architecture
   - Advanced SQL engine with CBO optimizer, distributed execution scheduler and global index
   - Fast data loading through parallel DML, and with 50% storage cost under compression in most cases
   - No.2 in TPC-H 30,000 GB benchmark with 15.26 million QphH
- Multi-tenant
   - Create multiple tenants (instances) in one OceanBase cluster with isolated resource and access
   - Multidimensional and transparently scale up/out for each tenant, and scaling up takes effect immediately
   - Database consolidation: multi-tenant and flexible scaling can achieve resource pooling and improve utilization
   - Improve management efficiency and reduce costs without compromising performance and availability

## Developer Documentation
If you have a bug or an idea, read the [contributing guidelines](https://github.com/oceanbase/oceanbase/wiki/Contribute-to-OceanBase ) before opening an issue.
If you are willing to tackle some open issues, try on some [good first issues](https://github.com/oceanbase/oceanbase/issues?q=is%3Aopen+is%3Aissue+label%3A%22good+first+issue%22).
The links below provide access to the OceanBase developer documents.
- [OceanBase Developer Document](https://github.com/oceanbase/oceanbase/wiki/Compile) 
- [OceanBase开发者手册](https://github.com/oceanbase/oceanbase/wiki/Compile_CN)

#### Developer Tutorials
We hope these tutorials can help you get started with OceanBase.

- [OceanBase Native Distributed Database Kernel Hands-on from 0 to 1 (Basic Edition)](https://github.com/oceanbase/kernel-quickstart/tree/V1.0.0/zh-CN) 
- [OceanBase Native Distributed Database Kernel Hands-on from 0 to 1 (Advanced Edition)](https://github.com/oceanbase/kernel-advanced/tree/V1.0.0/zh-CN)

#### Developer Blogs
If you are ready to deeply dive OceanBase source code, [OceanBase Database Source Code Interpretation](https://open.oceanbase.com/blog/1100222) will be good stuff to help you.
## User Documentation
The links below provide access to the OceanBase user documents.

- [OceanBase Documentation](https://en.oceanbase.com/docs/community-observer-en-10000000000829647)
- [OceanBase Tutorials](https://github.com/oceanbase/tutorials-doc/tree/V1.0.0/zh-CN)
## OceanBase Roadmap
![image.png](https://cdn.nlark.com/yuque/0/2022/png/106206/1660643534293-a5f53258-a9ac-462c-b9fd-9832901853c2.png#clientId=u5d9acd3a-25ad-4&crop=0&crop=0&crop=1&crop=1&from=paste&height=352&id=u0f71535e&margin=%5Bobject%20Object%5D&name=image.png&originHeight=528&originWidth=1683&originalType=binary&ratio=1&rotation=0&showTitle=false&size=719961&status=done&style=none&taskId=u676e97dd-1309-42b9-b380-a423c27199c&title=&width=1122)
Link: [Release Note](https://github.com/oceanbase/oceanbase/releases)

## Contributing
OceanBase welcomes everyone to contribute code to the community. If you are interested in contributing code to OceanBase, please start from [here](https://github.com/oceanbase/oceanbase/wiki/Contribute-to-OceanBase).

## Support

- [Home page (Simplified Chinese)](https://open.oceanbase.com)
- [Forum (Simplified Chinese)](https://ask.oceanbase.com/)
- [DingTalk (Simplified Chinese)](https://h5.dingtalk.com/circle/healthCheckin.html?corpId=ding12cfbe0afb058f3cde5ce625ff4abdf6&53108=bb418&cbdbhh=qwertyuiop&origin=1)
- [WeChat (Simplified Chinese)](https://cdn.nlark.com/yuque/0/2022/png/106206/1669169298516-0133f3d8-7a5a-4893-a59f-55d42d92a35a.png?x-oss-process=image%2Fresize%2Cw_675%2Climit_0)
