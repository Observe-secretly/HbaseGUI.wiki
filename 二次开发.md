# 说明
当软件不满足你的诉求或者您想要做二次开发时，这里将会告诉你如何编译和调试它

# 步骤
## 1、环境准备
- JDK1.8
- IDE：Eclipse/Idea
- 你必须会使用Maven
- 次要：你要提供一个可以正常连接使用的Hbase
- 次要：如果你要对GUI进行修改，你需要对Swing编程有一定基础

## 2、你需要下载并按顺序编译以下三个项目
- https://github.com/Observe-secretly/HbaseGui-driver-adapter-entity.git  适配器接口层。它定义了Swing主程序通过什么样的标准去访问HBase
- https://github.com/Observe-secretly/HbaseGui-driver-adapter.git  适配器。通过依赖Hbase-client各版本jar包，并在适配器接口层允许的范围内提供Hbase操作能力。**请注意不要使用master分支的代码**
- https://github.com/Observe-secretly/HbaseGUI.git Swing主程序

之所以需要按顺序编译他们的原因是因为，它们之间是存在依赖关系的，但是这种关系不是通过Maven父子工程的方式去完成的。考虑到需要实现多版本（Hbase版本）的问题，作者必须通过单独编译并`mvn clean install`的方式把这些依赖安装到你的本地仓库。

## 3、如何修改适配器，并且调试
当你想要对GUI进行功能升级，并且这些功能在适配器中没有提供的时候。你首先要通过修改`Hbase-adapter-interface`来定义操作规范（别忘记把它安装到你的本地仓库），然后修改`Hbase-adapter`来实现这些功能；最后通过修改`HbaseGUI`主程序来提供用户可见的服务；
一切还没有结束，如果你有查看作者的源码，你会发现GUI是通过`网络动态加载`不同版本的`Hbase-adapter`，这些网络配置你可以在`HbaseGUI/hbase-gui/conf/remote-driver.properties`文件中找到它们。当你把这些配置都修改正确后，恭喜你，你现在可以执行`com.lm.hbase.swing.HbaseGui.java`中的Main方法在IDE中启动它并调试它了；

## 4、GUI是如何动态加载驱动并管理他们的
### 动态加载驱动
通过remote-driver.properties中定义的版本号，程序会在运行时在 https://mvnrepository.com 中查找并下载相关的jar包和依赖。感兴趣的小伙伴可以了解下`maven-invoker`
### 驱动管理
作者无意中在网上发现一个非常棒的包管理器`org.xeustechnologies/jcl-core`。它可以帮助你在程序运行时，动态加载一部分jar。并且提供非常便捷的方式去访问和管理它们。这样你就不用费劲去自定义Classloader加载和管理它们了。



