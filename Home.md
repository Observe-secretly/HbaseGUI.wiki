# 简介
HbaseGUI可视化工具，通过Hbase-client直接操作Hbase。提供可视化查询、元数据管理和支持预分区建表三大功能

# 特点
* 响应式设计
* Hbase数据/操作可视化
* 提供包括Rowkey、版本号、Scan时间和各类Filter在内的高级查询
* 提供元数据管理
* 提供命名空间管理
* 创建表时支持通过设置起始Rowkey和分区数的方式进行预分区
* Hbase版本支持社区版（作者使用Ambari Hbase做的测试）和阿里云版
* 支持v1.*~v2.*版本Hbase（2.*版本支持将会在19年6月1日后提供，作者想过完节再来写）
* 支持版本热切换功能。即：不重启GUI程序的情况下，动态切换不同版本的Hbase数据库
* 原生支持黑暗主题（致谢Jmeter）

# 架构图
![](https://github.com/914245697/HbaseGUI/blob/master/README_IMAGE/invok-flow.png)

# 软件图文说明

![](https://github.com/914245697/HbaseGUI/blob/master/README_IMAGE/login.png)

![](https://github.com/914245697/HbaseGUI/blob/master/README_IMAGE/cluster.png)

![](https://github.com/914245697/HbaseGUI/blob/master/README_IMAGE/queryTab.png)

![](https://github.com/914245697/HbaseGUI/blob/master/README_IMAGE/metaTab.png)

![](https://github.com/914245697/HbaseGUI/blob/master/README_IMAGE/createTab.png)