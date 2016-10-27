#Android BSP Lesson learn

##Index
* [Kickoff](https://github.com/kiddlu/android-platform-knife/wiki/Android-BSP-Lesson-learn#kickoff)
* [Boot](https://github.com/kiddlu/android-platform-knife/wiki/Android-BSP-Lesson-learn#boot)
* [Linux init](https://github.com/kiddlu/android-platform-knife/wiki/Android-BSP-Lesson-learn#linux-init)
* [Android init](https://github.com/kiddlu/android-platform-knife/wiki/Android-BSP-Lesson-learn#android-init)
* [Stability](https://github.com/kiddlu/android-platform-knife/wiki/Android-BSP-Lesson-learn#stability)
* [Optimize](https://github.com/kiddlu/android-platform-knife/wiki/Android-BSP-Lesson-learn#optimize)
* [Security](https://github.com/kiddlu/android-platform-knife/wiki/Android-BSP-Lesson-learn#security)
* [Branch](https://github.com/kiddlu/android-platform-knife/wiki/Android-BSP-Lesson-learn#branch)
* [Hardware](https://github.com/kiddlu/android-platform-knife/wiki/Android-BSP-Lesson-learn#hardware)

##Kickoff
首先就是project的setup，先与CM合作布置好整个project，建好分支，要跟vendor相似，但又独立与vendor。

- Android与OEM的repo布置，各个子系统的编译，build error fix，在参考板上先把软件跑起来。

- 在参考版上验证vendor的烧录工具，刷机流程，能否支持命令行脚本，adb，fastboot等命令是否兼容。

- device/vendor 下建立对应的项目目录，比如msm8974->sfo，这里坑特别多，但是没有什么好方法避免。<br>
比如一份配置文件复制时，从ASIC格式变成UTF-8，多出来一些不可见字符，导致编译出错，这只能细心+经验。<br>
如果一个平台对应的proj很多（US版本，高低端，CDMA版本），则需要建立common性的架构，再由各个proj来include。

- 在partition加入factory/alterable/security/slash这些自己的分区，调整partition.xml，原则是不改动的分区尽量往上提，如NV，fac，改动的分区往后，最后是userdata可变大小分区。这个也可以放到原生系统稳定后才做。

- 根据项目和硬件批次建立结构化的dts，尽量使用include来做分离和复用，分离的子模块尽量有自己的dtsi。

- 添加项目的defconfig，check vendor defconfig与android base的差异。

- lunch new-proj，build all，flash。


##Boot
这个阶段一般是芯片ROM读取Flash上的bootloader，bootloader再去load lk，lk引导kernel的过程。

- 许多vendor有secure boot的概念，与PM确定是否需要。一般项目初期都不需要这个，后期需要加上。

- bootloader会有初始化ddr，初始化charger，存在线dump，离线dump和传board-id等功能，前期不要改动。

- lk在引导成功后中要加入许多功能，前期除了DTS选择外，同样不改动。<br>
  `1.LCD和Charge的功能`<br>
  `2.添加menu，进入DL和Fastboot模式，UART/Headset切换，是否禁用SELinux，控制kernel loglevel`<br>
  `3.从GPIO引脚状态，或者分区变量，确定cmdline的传参`<br>
  `4.user版本中干掉fastboot flash erase等功能`<br>
  `5.引导选dts时可能会出现选不上的情况，看经验了`<br>

##Linux init
这个阶段可以看作kernel初始化，一直到init进程拉起adb，直到zygote启动前的阶段。

- adb没有启动，adb shell返回/system/bin/sh没法执行，就是system分区没能挂载起来。<br>
这时你可能需要Android-Platform-Knife解析下system分区没有挂载上的原因。

- SELinux同样可能导致系统无法启动，首板时可以关闭SE。

- init拉service时，会检查SE domain，没有规则会报错，开始时可以关闭。

- 使用bootchart和bootgraph分析启动过程，一般耗时在serial driver上，还有camera与media_server的互等。10秒启机是可能的。

##Android init
这个阶段是从zygote启动到界面显示launcher的阶段。这是属于Framework层的事，但在原生版本上，还是需要带起来。

- zygote起不来，很有可能是库文件，资源文件不匹配或者缺失。

- 首次开机，起到launcher之前，需要把没有编译的apk都编译一遍，过程很慢，发热，掉核。

- FTM版本在射频校准之前不会启动Android，否则误测会比较高，用cmdline控制。

## Stability
###Kernel
这个主要是解dump和修复内存泄漏问题，不黑屏，不死机，不无故重启，不突然掉电，不出现内存溢出。<br>
有时候不完全是软件问题，比如上面说那Hardware的问题。一般一个新平台，都要更新一版ramdump parser。<br>
这个可以从高通release出来的包中拿到，也可以从 https://source.codeaurora.org/quic/la 下载。<br>
dump尽量给高通提case，最好提前做好dump解析工具，事半功倍。
内存泄露问题比较难跟，可能需要找技术大牛一起确认了。

###Native
这个也出过不少问题，netd多线程互锁导致了system_server restart。<br>
fingerprintd在zygote重启后，出现fetal error，但是却没有重启，导致指纹无法使用。<br>
daemon没有SE权限导致一些功能不能用或者反复重启，<br>
logcat起不来，或者起来之后莫名其妙挂掉。<br>
段错误，系统调用不返回，没有办法reboot，服务不响应，unix权限不对，多线程互锁，大量僵尸类似这种问题。<br>
有些daemon还是vendor二进制文件，所以调试起来会很困难，一起解决。

###6. Kernel config
主要是检查vendor默认的是不是有些配置项没选上，经常会出现VPN用不了，流量统计用不了，都是因为kernel config没配置好。<br>
以后除了这个，还要在hwinfo中加入对应的inode，共user space使用。还需要一些宏判断当前平台。<br>

###8. Offline log & dump
离线的log和dump，需要起logcat和klogd这两个daemon，user版本开启的机制。

##Optimize
###boot speed up
###remove vendor useless module
###IO
###Net
###

##Security

###Boot & Kernel security
主要是反root，反lk 进行fastboot flash刷机。这些都比较困难。一起攻关吧。<br>

##Branch
###smandroid
原生线，项目初期进行bringup，调试硬件时用的，后期几乎
###Main Line
- 日常开发主线
- Feature 只

###MOL

###Factory
一般是eng的，会有很多工厂需求要进，比如干掉锁屏和输入法，干掉所有第三方App，极速开机，具体需求需要跟PM确定。

	performance optimize(app launch lentency + bootup + system )		
	sdcardfs替换fuse sdcard	替换原生sdcard实现，改为使用sdcardfs，提高IO效率	Enhancemend
	ramdump(sbl+导出脚本+分析脚本)
	Secure boot		
	指纹支付		
	OTA/recovery		
	动态调整kernel loglevel


##Hardware
辅助硬件定位问题，手机系统复杂性，很多问题可能并不是软件原因导致的，但需要软件辅助硬件，帮他们的检查问题。

例子:

- 硬件画原理图的时候，某个点和线没有连接起来，导致校准异常，最后是软件先定位，硬件将原理图放大数百倍才发现的问题

- 硬件设计问题导致了GPS定位不准，电池无法充满，这些都需要一起协同定位问题

- 刷机出现比特位反转，最后查明是电脑USB口的电压和线材问题

- 硬件干扰波拉死RPM导致dump的问题

- 虽然不是自己遇到的，但是一个很经典，软件定位硬件问题的例子，出现在Playstation经典游戏《古惑狼》上<br>
[http://blog.jobbole.com/50995/](http://blog.jobbole.com/50995/)