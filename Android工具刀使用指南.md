# Welcome to the android-host-knife wiki!

欢迎大家来到这里，本Wiki主旨的介绍该项目输出的工具具体使用方法。方便大家debug和快速定位问题。

（去哪下载？把git仓拉到本地，[prebuild](https://github.com/kiddlu/android-host-knife/tree/android-L/prebuild/host)中就有我已经编译好的工具了，也可以根据[主页](https://github.com/kiddlu/android-host-knife)的说明自己编译）


#### 如何解包并重新打包boot.img(recovery.img同理)
首先需要了解boot.img是怎么生成的。

boot.img是使用mkbootimage，将六项参数打包生成的。其中包括zImage, dt.img，ramdisk.gz, cmdline参数，page值，还有内核基地址。

mkbootimage的源码在[这里](https://github.com/kiddlu/android-host-knife/blob/android-L/system/core/mkbootimg/mkbootimg.c)，不同android版本之间可能有差异。

mkbootimage将这几项参数拼接成boot.img，并在头部记录上它们的偏移。所以，理论上可以根据头部，将boot.img重新还原成zImage, ramdisk.gz, dt.img.....

于是CM写了一个叫做[unpackbootimage](https://github.com/kiddlu/android-host-knife/blob/android-L/system/core/mkbootimg/unpackbootimg.c)的工具，我在它的base上做了修改，将依赖的参数全部生成文件，并重建重新打包的shell脚本，还有Windows平台的移植。

最主要的用途当然就是快速修改ramdisk中配置文件，init.rc，还有调试system分区挂载不上的这类问题。

具体使用方法:

    1.解压到指定路径: unpackbootimage -i boot.img -o /output_path/
    2.到output目录下,解开ramdisk.gz: unpackramdisk.sh ramdisk.img
    3.到ramdisk目录下，修改对应文件，添加需要的二进制程序， 重新打包ramdisk: packramdisk.sh ramdisk/
    4.生成了新的ramdisk.img之后，重新打包boot.img: bash repack.sh