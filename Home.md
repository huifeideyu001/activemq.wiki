# 一、安装activemq
> 下载http://activemq.apache.org/官网
![](http://olt2no1m4.bkt.clouddn.com/image/%E5%9B%BE%E7%89%871.png)
![](http://olt2no1m4.bkt.clouddn.com/image/%E5%9B%BE%E7%89%872.png)
![](http://olt2no1m4.bkt.clouddn.com/image/%E5%9B%BE%E7%89%873.png)
> 在本地或者服务器中安装activeMq，以Windows为例：
### A、 windows下部署
> ActiveMQ部署其实很简单，和所有Java一样，要跑java程序就必须先安装JDK并配置好环境变量，这个很简单。
> 然后解压下载的apache-activemq-5.10-20140603.133406-78-bin.zip压缩包到一个目录，得到解压后的目录结构如下图：
![](http://olt2no1m4.bkt.clouddn.com/image/%E5%9B%BE%E7%89%874.png)
!进入bin目录，发现有win32和win64两个文件夹，这2个文件夹分别对应windows32位和windows64位操作系统的启动脚本。
![](http://olt2no1m4.bkt.clouddn.com/image/%E5%9B%BE%E7%89%875.png)
> 我的实验环境是windowsXP，就进入win32目录，会看到如下目录结构。
![](http://olt2no1m4.bkt.clouddn.com/image/%E5%9B%BE%E7%89%876.png)
> 其中activemq.bat便是启动脚本，双击启动。
![](http://olt2no1m4.bkt.clouddn.com/image/%E5%9B%BE%E7%89%877.png)
> ActiveMQ默认启动到8161端口，启动完了后在浏览器地址栏输入：http://localhost:8161/admin要求输入用户名密码，默认用户名密码为admin、admin，这个用户名密码是在conf/users.properties中配置的。输入用户名密码后便可看到如下图的ActiveMQ控制台界面了。
![](http://olt2no1m4.bkt.clouddn.com/image/%E5%9B%BE%E7%89%878.png)
# 二、PHP安装php_stomp扩展
> 对于PHP客户端而言，要使用ActiveMQ，可以使用两种方式，一种是rest方式（基于HTTP），一种是借助Stomp：
http://en.wikipedia.org/wiki/Streaming_Text_Orientated_Messaging_Protocol
> 基于rest是无状态的，而基于Stomp则要求保持连接（Stomp基于TCP协议）。
> 基于rest方式，可阅读如下链接，本文不做详解：
http://activemq.apache.org/rest.html

1. http://pecl.php.net/package-search.php?pkg_name=stomp&bool=AND&submit=Search
1. 下载stomp扩展
![](http://olt2no1m4.bkt.clouddn.com/image/%E5%9B%BE%E7%89%879.png)
![](http://olt2no1m4.bkt.clouddn.com/image/%E5%9B%BE%E7%89%8710.png)
![](http://olt2no1m4.bkt.clouddn.com/image/%E5%9B%BE%E7%89%8711.png)
![](http://olt2no1m4.bkt.clouddn.com/image/%E5%9B%BE%E7%89%8712.png)
> 把该文件放入PHP扩展文件夹下面，并且在php.ini配置文件中加载该扩展，重启服务
# 三、执行脚本生产者和消费者
![](http://olt2no1m4.bkt.clouddn.com/image/%E5%9B%BE%E7%89%8713.png)