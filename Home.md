本项目是MaxCompute主要开源数据采集工具的集合，包括如下几个子项目。

* [Flume插件](https://github.com/aliyun/aliyun-maxcompute-data-collectors/wiki/flume_plugin)
* [OGG插件](https://yq.aliyun.com/articles/66139?spm=5176.8091938.0.0.W5SyGl)
* [Sqoop](https://github.com/aliyun/aliyun-maxcompute-data-collectors/wiki/odps-sqoop)
* [Kettle插件](https://yq.aliyun.com/articles/68911?spm=5176.8091938.0.0.zPhZ2i)
* [Hive Data Transfer UDTF](https://github.com/aliyun/aliyun-maxcompute-data-collectors/wiki/hive_data_transfer_udtf)
* [presto-odps connector](https://github.com/aliyun/aliyun-maxcompute-data-collectors/tree/master/presto-connector)

从这些数据采集工具的实现技术上来看，Flume和OGG插件是基于DataHub的SDK实现的，而Sqoop，Kettle，presto-connector以及Hive Data Transfer UDTF是基于Tunnel的SDK实现的。DataHub和Tunnel分别是MaxCompute系统的实时和批量数据通道。这样，Flume插件和OGG插件是面向于实时数据传输的，而Sqoop，Kettle、presto-connector和Hive Data Transfer UDTF则是适合用于离线批量的数据传输。