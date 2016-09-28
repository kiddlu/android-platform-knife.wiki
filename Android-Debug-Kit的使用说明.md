[Android Debug Kit](https://github.com/kiddlu/android-platform-knife/blob/android-L/external/adk/adk.sh)是我自己封装的一些Android调试时非常有用的脚本工具。

它把adb命令和本地unix tools做了一些封装，能用简单的指令实现比较复杂的任务。这里做一些简单说明。更详细请阅读脚本。

    adk.sh root
    将adb重启为root权限，并且remount所有ro分区为rw

    adk.sh ftyrst
    执行恢复出厂设置
    
    adk.sh hexdump
    将userdata，system，cache之外的分区，都已二进制形式dump到当前目录中

    adk.sh meminfo
    监控系统的内存状态

    adk.sh pmap-all
    把所有用户进程的pmap打印出来，用来查看动态库被哪些进程引用了

    adk.sh cpu-performance
    将Android设置成高性能状态，锁定在最高频。

    adk.sh listapk
    打印Android当前所有安装的apk

    adk.sh focusedapk
    打印当前主界面的apk名称
    
    adk.sh panic
    触发panic

    adk.sh flash-dir
    或者Android当前版本的刷机包路径

    adk.sh net-shell
    建立一个adb net的shell通道，可以不依赖USB进行调试