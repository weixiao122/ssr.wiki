## 一键搭建ss/ssr教程**

本文从零开始，手把手教你搭建自己的ssr代理服务器实现科学上网。可用×××方法，史上最全的小白搭建ss教程。内容包括VPS购买，连接VPS，一键搭建ss和ssR，开启bbr加速，客户端配置ss。

**作为共产主义的接班人，不要翻×去做坏事喔！用ssr来使用谷歌查阅资料还是可以的，部署一个vultr的ssr，可以多个朋友使用，平分下来一个月不需要什么钱，看视频查文档速度还是很流畅的，不要以此牟利就行了**

购买VPS
VPS（Virtual private server，虚拟专用服务器），个人用来搭建一些博客，跑跑脚本足够了。今天的教程就用VPS来搭建属于自己的ss，一个人独占一条线路。

Vultr是美国的一个VPS服务商，全球有15个数据中心，可以一键部署服务器。采用小时计费策略，可以在任何时间新建或者摧毁VPS。价格低廉，最便宜的只要2.5一个月，支持支付宝和微信。

新用户注册

优惠注册链接：https://www.vultr.com/?ref=7581764       #这个这个优惠连接没有充值金额要求

优惠注册链接2：https://www.vultr.com/?ref=7880638-4F        #这个是新活动链接，新注册用户充值25美元，可以额外获得50美元


填写邮箱、密码（至少10个字符，并且有一个大写字母&一个小写字母&一个数字），最后点击后面的Create Account即可。注册完会收到一封验证邮件，验证即可~

充值
Vultr实际上是折算成小时来计费的，比如服务器是5美元1个月，那么每小时收费为5/30/24=0.0069美元 会自动从账号中扣费，只要保证账号有钱即可~而费用计算是从你开通时开始计算的，不管你有没有使用都会扣费，即使你处于关机状态，唯一停止计费的方法是Destroy掉这个服务器！Vultr提供的服务器配置包括：

2.5美元/月的服务器配置信息：单核 512M内存 20G SSD硬盘 100M带宽 500G流量/月

3.5美元/月的服务器配置信息：单核 512M内存 20G SSD硬盘 100M带宽 500G流量/月

5美元/月的服务器配置信息：单核 1G内存 25G SSD硬盘 100M带宽 1000G流量/月

10美元/月的服务器配置信息：单核 2G内存 40G SSD硬盘 100M带宽 2000G流量/月

20美元/月的服务器配置信息：2cpu 4G内存 60G SSD硬盘 100M带宽 3000G流量/月

40美元/月的服务器配置信息：4cpu 8G内存 100G SSD硬盘 100M带宽 4000G流量/月

验证并登录后我们会跳转到充值界面，或者从Billing->Make Patment进入：

支持支付宝，充值10刀，按小时扣费，只要保证账户有余额，你的服务器就会一直运行。

1.新机器创建
选择右上角的蓝色+号按钮，进入Deploy页面，选择服务器配置：
![在这里插入图片描述](https://img-blog.csdnimg.cn/20190612092815166.png?x-oss-process=image/watermark,type_ZmFuZ3poZW5naGVpdGk,shadow_10,text_aHR0cHM6Ly9ibG9nLmNzZG4ubmV0L3FxXzM1NTQ1ODA4,size_16,color_FFFFFF,t_70)


目前2.5的纽约的没有售罄，对于ping值和速度要求不是特别高的可以选择这里的（毕竟美国东海岸城市，离国内有点远）~


推荐服务器**使用纽约或者Atlanta** ,洛杉矶和日本的最近被大规模封IP
![在这里插入图片描述](https://img-blog.csdnimg.cn/20190612092944697.png?x-oss-process=image/watermark,type_ZmFuZ3poZW5naGVpdGk,shadow_10,text_aHR0cHM6Ly9ibG9nLmNzZG4ubmV0L3FxXzM1NTQ1ODA4,size_16,color_FFFFFF,t_70)

注意：记得系统选择centos7

选择套餐
![在这里插入图片描述](https://img-blog.csdnimg.cn/20190612093300763.png?x-oss-process=image/watermark,type_ZmFuZ3poZW5naGVpdGk,shadow_10,text_aHR0cHM6Ly9ibG9nLmNzZG4ubmV0L3FxXzM1NTQ1ODA4,size_16,color_FFFFFF,t_70)


其他都直接默认即可，最后点击右下角的Deploy Now开始新建。

获取VPS登录信息
选择Deploy后，过个几分钟，就可以看到自己的服务器信息了，具体位置在.Products，点击选择你新建的实例：
![在这里插入图片描述](https://img-blog.csdnimg.cn/20190612093605248.png?x-oss-process=image/watermark,type_ZmFuZ3poZW5naGVpdGk,shadow_10,text_aHR0cHM6Ly9ibG9nLmNzZG4ubmV0L3FxXzM1NTQ1ODA4,size_16,color_FFFFFF,t_70)

其中，红框选中的部分从上到下依次是IP，用户名和密码~
![在这里插入图片描述](https://img-blog.csdnimg.cn/20190612093944991.png?x-oss-process=image/watermark,type_ZmFuZ3poZW5naGVpdGk,shadow_10,text_aHR0cHM6Ly9ibG9nLmNzZG4ubmV0L3FxXzM1NTQ1ODA4,size_16,color_FFFFFF,t_70)

检查IP是否可以ping通，因为有时会ip冲突（别人占用了你的ip），或者ip被墙了，**如果无法ping通，先创建几个实例，选择一个能ping通ip的，然后再把不需要的实力删除，如果你先删除实例，再创建实例，可能会分配回原来的ip给你的实例，切记**
![在这里插入图片描述](https://img-blog.csdnimg.cn/20190612094251217.png)


![在这里插入图片描述](https://img-blog.csdnimg.cn/20190612094608850.png?x-oss-process=image/watermark,type_ZmFuZ3poZW5naGVpdGk,shadow_10,text_aHR0cHM6Ly9ibG9nLmNzZG4ubmV0L3FxXzM1NTQ1ODA4,size_16,color_FFFFFF,t_70)


连接VPS
Windows连接VPS
1.下载Xsehll

直接在百度软件中心下载，下载后正常安装即可（如果失效了就去别的地方下一个，很多地方可以下载）~

2.连接linux

选择文件->新建：
![在这里插入图片描述](https://img-blog.csdnimg.cn/20190612094724627.png?x-oss-process=image/watermark,type_ZmFuZ3poZW5naGVpdGk,shadow_10,text_aHR0cHM6Ly9ibG9nLmNzZG4ubmV0L3FxXzM1NTQ1ODA4,size_16,color_FFFFFF,t_70)


在主机位置输入你的VPS IP：

![在这里插入图片描述](https://img-blog.csdnimg.cn/20190612094843259.png?x-oss-process=image/watermark,type_ZmFuZ3poZW5naGVpdGk,shadow_10,text_aHR0cHM6Ly9ibG9nLmNzZG4ubmV0L3FxXzM1NTQ1ODA4,size_16,color_FFFFFF,t_70)
这里的账号和密码就是服务器信息里面的Username和Password
![在这里插入图片描述](https://img-blog.csdnimg.cn/2019061209493112.png?x-oss-process=image/watermark,type_ZmFuZ3poZW5naGVpdGk,shadow_10,text_aHR0cHM6Ly9ibG9nLmNzZG4ubmV0L3FxXzM1NTQ1ODA4,size_16,color_FFFFFF,t_70)
点击确定保存就行了

![在这里插入图片描述](https://img-blog.csdnimg.cn/20190612095213878.png)
如果显示如下图所示就表示连接成功了（如果是Vultr，那么连接成功标志应该是root@vultr）：


Mac OS连接VPS
直接打开Terminal终端，输入：ssh root@43.45.43.21，之后输入你的密码就可以登录了（输入密码的时候屏幕上不会有显示）


一键搭建ss/ssR
注意，ss/ssR这两个只需要搭建一个就可以了！！！！SS与×××之间的比较一直是各有各的说法，王婆卖瓜自卖自夸。我用的是ssR

一键搭建ssR
1.下载wget 
wget是linux的下载命令
yum -y install wget
![在这里插入图片描述](https://img-blog.csdnimg.cn/20190612095752628.png)

2.安装依赖包
yum -y install gcc* 

3.下载一键搭建ssr脚本文件（直接复制这段代码运行即可）
wget --no-check-certificate https://raw.githubusercontent.com/teddysun/shadowsocks_install/master/shadowsocksR.sh 


4.运行搭建ss脚本代码

chmod +x shadowsocksR.sh

./shadowsocksR.sh 2>&1 | tee shadowsocksR.log
#一般按照默认的就行了，端口也是随机分配的（点击enter键下一步下一步就行）

5.安装最后会出现下面信息
![在这里插入图片描述](https://img-blog.csdnimg.cn/20190612100139575.png?x-oss-process=image/watermark,type_ZmFuZ3poZW5naGVpdGk,shadow_10,text_aHR0cHM6Ly9ibG9nLmNzZG4ubmV0L3FxXzM1NTQ1ODA4,size_16,color_FFFFFF,t_70)

6.相关ss操作

卸载方法： 使用 root 用户登录，运行命令：./shadowsocksR.sh uninstall

安装完成后即已后台启动 ShadowsocksR ，运行：/etc/init.d/shadowsocks status 可以查看 ShadowsocksR 进程是否已经启动。 
本脚本安装完成后，已将 ShadowsocksR 自动加入开机自启动。

使用命令： 
启动：/etc/init.d/shadowsocks start 

停止：/etc/init.d/shadowsocks stop 

重启：/etc/init.d/shadowsocks restart 

状态：/etc/init.d/shadowsocks status

配置文件路径：/etc/shadowsocks.json 

日志文件路径：/var/log/shadowsocks.log 

代码安装目录：/usr/local/shadowsocks



**一键开启BBR加速**
BBR是Google开源的一套内核加速算法，可以让你搭建的shadowsocks/shadowsocksR速度上一个台阶
BBR支持4.9以上的，如果低于这个版本则会自动下载最新内容版本的内核后开启BBR加速并重启，如果高于4.9以上则自动开启BBR加速，执行如下脚本命令即可自动开启BBR加速：

1.安装一键脚本 
wget --no-check-certificate https://github.com/teddysun/across/raw/master/bbr.sh 

2.授权脚本并执行
chmod +x bbr.sh | ./bbr.sh


3.装完后需要重启系统，输入y即可立即重启，或者之后输入reboot命令重启。
rebbot

判断BBR加速有没有开启成功。输入以下命令：

sysctl net.ipv4.tcp_available_congestion_control

如果返回值为：

net.ipv4.tcp_available_congestion_control = bbr cubic reno

后面有bbr，则说明已经开启成功了。

**开启TCP Fast Open**   （不熟悉vi编辑的可以选择不开启这个功能）
1.vi /etc/rc.local
在最后一行增加以下内容
echo 3 > /proc/sys/net/ipv4/tcp_fastopen

2.vi /etc/sysctl.conf
在最后一行增加：
net.ipv4.tcp_fastopen = 3

3.编辑配置文件
vi /etc/shadowsocks.json
添加一项
"fast_open":true

4.最后重启
/etc/init.d/shadowsocks restart


**本机配置shadowsocks**
各版本的shadowsocks客户端下载地址可以参考：Android/Windows/iOS/Mac/Linux shadowsocks客户端下载地址（打不开就去github搜，或者直接百度搜下载地址）或者可以在以下网址下面
https://pan.baidu.com/s/1PR2Cl6nJghaDXeFjdRb7aw      #提取码2k7u

**WIndows客户端配置**
双击运行shadowsocks.exe，之后会在任务栏有一个小飞机图标，右击小飞机图标，选择服务器->编辑服务器：
![在这里插入图片描述](https://img-blog.csdnimg.cn/20190612100953367.png?x-oss-process=image/watermark,type_ZmFuZ3poZW5naGVpdGk,shadow_10,text_aHR0cHM6Ly9ibG9nLmNzZG4ubmV0L3FxXzM1NTQ1ODA4,size_16,color_FFFFFF,t_70)

在shadowsocks的windows客户端中，服务器IP指你购买的VPS的IP，服务器端口指你服务器的配置文件中的端口，密码指你服务器的配置文件中的密码，加密指你服务器的配置文件中的加密方式，代理端口默认为1080不需要改动。其他都可以默认。设置好后，点击添加按钮即可。


**MAC OS客户端配置**
双击运行shadowsocksX-NG.app，之后会在任务栏有一个小飞机图标，右击小飞机图标，选择服务器->服务器设置：


在shadowsocks的Mac OS客户端中，地址指你购买的VPS的IP，冒号后面跟上配置文件中的端口，密码指你服务器的配置文件中的密码，加密指你服务器的配置文件中的加密方式。其他都可以默认。设置好后，点击确认即可。

**安卓客户端配置**
下载apk安装好后，打开影梭客户端，点击主界面左上角的编辑按钮（铅笔形状）：

手把手教你搭建shadowsocks科学上网 搭建ss教程

在shadowsocks安卓客户端的配置中填入相应配置信息，其中，功能设置中，路由改成如上图所示，其他都可以默认。

苹果客户端配置
shadowsocks苹果客户端经常会被App Store下架，可以在App Store搜索关键字shadowsock或者wingy，找到一个软件截图中包括填写ip，加密方式，密码的软件一般就是对的了（目前可以用的是FirstWingy）。当然，你也可以下载PP助手，之后在PP助手上下载Wingy（Wingy支持）或者shadowrocket（shadowrocket支持）。

手把手教你搭建shadowsocks科学上网 搭建ss教程

总结
如上就是手把手教你搭建shadowsocks的全部内容。在国内，***是不允许的了，所以还不如自己搭建ss，可以独享一个线路。

 [1]: http://blog.51cto.com/13756513/2118075