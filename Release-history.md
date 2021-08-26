## 在线下载驱动
软件本身不包含各个版本的驱动。当你运行软件选择hbase时，会动态在网络上加载（一次）。建议用阿里云的源。

## 离线驱动下载
已支持的各版本驱动，我已经打包上传到百度网盘。maven速度慢的同学可以选择更慢但是稳定的百度网盘来解决此问题
<br>
链接: https://pan.baidu.com/s/1CB1wPA1gW-gN7pcc8bN70g  密码: vmeb
<hr>

下载后的driver.zip。Windows解压到 `用户主目录/.hbase-gui-conf/` 下。Mac用户解压到 `~/.hbase-gui-conf/` 下即可

<hr>

如果未翻墙可能下面的链接无法正常下载，那么请直接在源码的`SOFTWARE`目录中自行获取软件

## `V 1.2.4` 2021·06·21 [下载](https://raw.githubusercontent.com/Observe-secretly/HbaseGUI/master/SOFTWARE/Hbase-GUI-1.2.4.zip)
### 新增功能&Bug Fix
* 新功能：整体UI增加滑动面板，不再因为表名或配置名过长导致界面显示混乱的问题
* 新功能：设置元数据时，不再需要手动填写原始数据类型(避免填写不支持的类型和大小写选择时的疑惑)。改成通过下拉框选择的方式操作
* BUG FIX：修改所有驱动版本中对Float类型支持错误的BUG


## `V 1.2.3` 2020·05·13 [下载](https://raw.githubusercontent.com/Observe-secretly/HbaseGUI/master/SOFTWARE/Hbase-GUI-1.2.3.zip)
### 新增功能&Bug Fix
* 新功能：增加了对社区版本Hbase2.X版本的支持
* 新功能：在创建Hbase表时支持手动指定压缩类型参数
* BUG FIX：修改了在加载Hbase依赖时，如果报错，GUI的进度条显示不准确的问题；

## `V 1.2.2` 2020·03·08 [下载](https://raw.githubusercontent.com/Observe-secretly/HbaseGUI/master/SOFTWARE/Hbase-GUI-1.2.2.zip)
### 新增功能&Bug Fix
* BUG FIX：修改hbase-client默认Maven仓库地址为阿里云镜像仓库地址。（问题：重新从网络加载驱动时，由于之前的仓库地址变更导致下载驱动失败）


## `V 1.2.1` 2019·10·15 [下载](https://raw.githubusercontent.com/Observe-secretly/HbaseGUI/master/SOFTWARE/Hbase-GUI-1.2.1.zip)
### 新增功能&Bug Fix
* 新功能：增加过滤可视化列功能
* 新功能：增加TabInfo Tab页。允许用户查询表结构详情

## `V 1.0.0`  2019·8·05 [下载](https://raw.githubusercontent.com/Observe-secretly/HbaseGUI/master/SOFTWARE/Hbase-GUI-1.0.0.zip)
### 新增功能&Bug Fix
* 新功能：增加对阿里云Hbase2.x版本的支持
* 细节优化和BUG FIX

## `V 0.9.2-Beta`  2019·7·12 [下载](https://raw.githubusercontent.com/Observe-secretly/HbaseGUI/master/SOFTWARE/Hbase-GUI-0.9.2-Beta.zip)
### 新增功能&Bug Fix
* BUG FIX：修复只输入前缀查询无效的问题
* BUG FIX：修复清空表时提示错误的问题
* BUG FIX：修改loginGUI布局方式。放弃表单布局，使用GridBagLayout布局。用来修复在Windows高分屏下，登录窗体大小异常的问题。（请原谅作者驾驭不了表单布局）
* BUG FIX：修改在没有配置文件时，连接hbase报错不明确的问题
* 功能优化：全局异常弹窗提示，直接展示异常栈信息

## `V 0.9.1-Alpha`  2019·6·19 [下载](https://raw.githubusercontent.com/Observe-secretly/HbaseGUI/master/SOFTWARE/Hbase-GUI-0.9.1-Alpha.zip)
### 新增功能&Bug Fix
* BUG FIX：修复创建hbase表时设置ttl和压缩方式无效的问题
* BUG FIX：修复重新载入驱动时可能会失败的问题
* BUG FIX：修复在windows下，登录窗体尺寸过小的问题
* BUG FIX：修复在查询数据时，部分过滤器失效的问题
* 功能优化：hbase配置文件、驱动、元数据和适配器等jar包存放路径改为 System.getProperty("user.home")/.hbase-gui-conf文件夹下，更新版本不再需要重新下载驱动


## `V 0.9.0-Alpha`  2019·5·31 [下载](https://raw.githubusercontent.com/Observe-secretly/HbaseGUI/master/SOFTWARE/Hbase-GUI-0.9.0-Alpha.zip)
### 新增功能
* Hbase数据/操作可视化
* 提供包括Rowkey、版本号、Scan时间和各类Filter在内的高级查询
* 提供元数据管理
* 提供命名空间管理
* 创建表时支持通过设置起始Rowkey和分区数的方式进行预分区
* Hbase版本支持社区版（作者使用Ambari Hbase做的测试）和阿里云版
* 支持v1.*
* 支持版本热切换功能。即：不重启GUI程序的情况下，动态切换不同版本的Hbase数据库
* 原生支持黑暗主题（致谢Jmeter）