# Roadmap

OceanBase 社区版发布节奏:
1. 每年一个大版本release, 3个月一个feature版本, 每个月一个bug fix 版本(bp 版本).  
  * 大版本发布即为架构发生升级, 版本升级类似MySQL 5.7 升级到MySQL 8.0, 需要做数据迁移操作. 
  * feature版本即为发布了众多feature或大feature, 本地手动冷升级或者通过OCP 热升级. 
  * bp 版本即为纯bug fix 版本, 版本升级直接替换binary 即可, 可以使用ODP直接binary 替换或使用OCP 热升级. 
<img src="images/roadmap.jpg">


## 3.1.2 
计划2022年1月release. 

### 内核
* ARM 支持一期: 在centos 和龙蜥操作系统OpenAnolis 上, 内核(OBServer & OBProxy)支持ARM系列CPU
* 秒杀热点优化: 支持电商系统或直播系统中热点优化. 
* Table API 开源二期: 支持HBase API,  HBase 应用可以无缝迁移至OceanBase 
* JSon support: 多家客户诉求支持JSon
* 并行查询和分布式执行强化, 复制表优化, left join 优化, time filter 优化, CTE 优化 等等. 
* MySQL 8.0 兼容性增强二期: 强化MySQL 8.0 兼容性. 
* 表级恢复到新租户


### 生态工具

* OMS 支持社区版, [数据迁移服务OMS](https://www.oceanbase.com/docs/oceanbase-migration-service/oms/V3.1.0/product-updates) 开放binary, 支持OceanBase社区版
* OCP 支持社区版, [DB 管控平台OCP](https://www.oceanbase.com/docs/oceanbase-cloud-platform/oceanbase-cloud-platform/V3.1.2/product-updates) 开放binary, 支持OceanBase社区版. 
* ODC 支持社区版, [OceanBase 开发者中心ODC](https://www.oceanbase.com/docs/oceanbase-developer-center/odc/V3.2.1/what-is-oceanbase-developer-center) 开放binary, 支持OceanBase社区版. 
* 引入性能诊断工具, 对开源企业用户定位性能问题，提前发现使用不当造成的性能风险
* 开放OB 导入导出工具, OBLoader & OBDumper,  百亿数据2小时加载. 
* OBAgent 支持ob error 日志告警: 让OB error 对接Prometheus + Alertmanager
* ob_admin 二期: slog_tool -- 解析slog 日志, archive_tool -- 解析归档日志,  dumpsst -- 解析数据文件(block_file), dump_backup -- 解析物理备份/恢复元数据和数据宏块

### 研发流程
* 热升级: OCP 支持不停服务热升级, ODP 支持冷升级

### 文档
* 推出英文社区
* 推出英文文档
* 架构视图, 模块设计原理说明
* 运维经验沉淀, 集群profiling, 容量评估, 风险评估, 故障处理
* 性能调优指导手册
* 管理员维护手册

## 3.1.1 
3.1.1 has been released on 2021/10/12. 

 * 详情参考 https://github.com/oceanbase/oceanbase/releases/tag/v3.1.1_CE
 * 中文参考 https://open.oceanbase.com/articles/8600124

### 内核
* 增强 MySQL 的兼容性
* 支持账户资源的限制（max_connections 和 max_user_connections）
* 兼容 MySQL 5.7 驱动和协议
* 备份和恢复
* 集群级备份
* 租户级备份
* 租户级恢复到新租户



### 生态工具

* 开源数据导入和导出功能
* 逻辑数据导出工具 OBDUMPER
* 逻辑数据导入工具 OBLOADER
* 开源 Redo 日志同步组件 liboblog 并支持 Canal
* 开源 Redo 日志解析工具 Logadmin
* 支持 Prometheus 监控平台
* 支持客户端开发工具 Dbeaver


#### 增强易用性
* 错误代码解释工具 ob_error
* OBClient 支持语法提示，如 help 和 select
* 运行日志压缩
* Mini 部署和性能提升
* OBD 支持自动安装
* OBD 支持运行测试框架



