# Roadmap

OceanBase 社区版发布节奏:
1. 每2年一个大版本release, 3个月一个feature版本, 每个月一个bug fix 版本(bp 版本).  
  * 大版本发布即为架构发生升级, 版本升级类似MySQL 5.7 升级到MySQL 8.0, 需要做数据迁移操作. 
  * feature版本即为发布了众多feature或大feature, 本地手动冷升级(本地重启)或者通过OCP 热升级(不停服务). 
  * bp 版本即为纯bug fix 版本, 版本升级直接替换binary 即可, 可以使用ODP直接binary 替换或使用OCP 热升级. 

## 2022
![image.png](https://cdn.nlark.com/yuque/0/2022/png/106206/1650253729035-82b2916e-2a9a-466b-a80b-348f1666ceaa.png#clientId=u3654c908-154c-4&crop=0&crop=0&crop=1&crop=1&from=paste&height=392&id=ubf3eea9d&margin=%5Bobject%20Object%5D&name=image.png&originHeight=784&originWidth=1438&originalType=binary&ratio=1&rotation=0&showTitle=false&size=199084&status=done&style=none&taskId=ue1a35cd2-b297-4d0c-b528-d58a7ebb7bf&title=&width=719)


## 2021
<img src="images/roadmap1.jpg">

## 3.1.3
This version has been released on 3/30/2022
* Please refer to https://github.com/oceanbase/oceanbase/releases/tag/v3.1.3_CE 
* 中文介绍, 请参考 https://open.oceanbase.com/blog/10900260

## 3.1.2 

This version has been released on 12/31/2021. 
 * Please refer to https://github.com/oceanbase/oceanbase/releases/tag/v3.1.2_CE
 * 中文参考 https://open.oceanbase.com/blog/10900168


## 3.1.1 
3.1.1 has been released on 2021/10/12. 

 * Please refer to https://github.com/oceanbase/oceanbase/releases/tag/v3.1.1_CE
 * 中文参考 https://open.oceanbase.com/articles/8600124

## 生态合作
### 对接中
- 2022/5 [navicate](https://www.navicat.com/en/)
- 2022/6 [CNCF Sealer](https://github.com/oceanbase/oceanbase/issues/906) 
- 2022/6 统信软件操作系统默认集成
- 2022/5 通过Chunjun(原flinkx) [对接Chunjun](https://github.com/DTStack/chunjun/)
- 2022/5 对接南京基石数据智能运维平台[D-smart大师问诊软件](https://github.com/oceanbase/oceanbase/wiki/www.dfcdata.com.cn)
### 已经完成
- 2022/4 通过CloudCanal 全量及增量同步 [对接CloudCanal](https://github.com/oceanbase/tutorials-doc/blob/V1.0.0/zh-CN/4.4-0-migrate-data-to-an-oceanbase-database/14.4-13-how-to-use-cloudcanal-to-migrate-and-realtime-sync-data-to-oceanbase.md)
- 2022/4 [大数据流水线系统Piflow 完成和OB 对接](https://mp.weixin.qq.com/s/lGoT1CgyxFUrCapBHTc8IA)
- 2022/3 通过Flink CDC 全量及增量同步 [对接Flink CDC](https://github.com/ververica/flink-cdc-connectors/pull/778)
- 2022/3 通过otter 双向实时同步 [对接otter](https://github.com/alibaba/otter)
- 2022/1 [支持K8S operator](https://github.com/oceanbase/ob-operator) , 会持续演进
- 2021/12 [对接SQLancer](https://github.com/sqlancer/sqlancer/commit/6b7c6f62caf10fab4a6195ef6367ea9ebe6f4f45)
- 2021/10 支持实时同步, 会持续演进, [对接canal](https://github.com/oceanbase/canal/releases), [用户手册](https://open.oceanbase.com/docs/tutorials-cn/V1.0.0/10000000000012275)
- 2021/10 [对接Prometheus/Grafana](https://github.com/oceanbase/obagent), [用户手册](https://open.oceanbase.com/docs/observer-cn/V3.1.2/10000000000015598)
- 2021/9 [对接dbeaver](https://github.com/dbeaver/dbeaver/pull/13748)
- 2021/7 [对接DataX](https://github.com/alibaba/datax), [指导手册](https://open.oceanbase.com/docs/tutorials-cn/V1.0.0/10000000000012271)

