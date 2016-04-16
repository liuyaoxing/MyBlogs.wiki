## Android SDK

首先，你得下载一个Android SDK包：[https://dl.google.com/android/android-sdk_r24.4.1-windows.zip](https://dl.google.com/android/android-sdk_r24.4.1-windows.zip)，请自备梯子或使用迅雷。
下载之后解压，双击运行SDK Manager.exe，选择Tools > Options 菜单，配置Proxy Setting：android-mirror.bugly.qq.com 端口：8080

推荐下载：<p>
![Android SDK Manager](https://raw.githubusercontent.com/liuyaoxing/Android-Blogs/master/Android_SDK_Manager.png)

## Eclipse ADT

还是比较喜欢Eclipse，虽然Google不再支持ADT更新，但目前功能是满足开发，推荐Eclipse 4.5.2，下载地址：[http://www.eclipse.org/downloads/download.php?file=/eclipse/downloads/drops4/R-4.5.2-201602121500/eclipse-SDK-4.5.2-win32.zip&mirror_id=1](http://www.eclipse.org/downloads/download.php?file=/eclipse/downloads/drops4/R-4.5.2-201602121500/eclipse-SDK-4.5.2-win32.zip)，ADT下载地址：[http://dl.google.com/android/ADT-23.0.7.zip](http://dl.google.com/android/ADT-23.0.7.zip)，建议通过Help > Install New Software 菜单安装ADT。

## Java JDK

使用的是1.7版本

## Android System Image

开发环境搭建完毕后，需要使用模拟器，Android提供了两种类型模拟器，ARM EABI和Intel x86架构的，Intel x86提升了运行速度，允许Android模拟器能够以原始速度（真机运行速度）运行在使用Intel x86处理器的电脑。<p>
在安装之前，需要在BIOS中的CPU选项启用虚拟技术和VT-x。<p>
启用Intel x86需要在SDK Manager中安装“Intel x86 Emulator Accelerator(HAXM install)”，SDK Manager会将程序下载至SDK 主目录下面的extras目录，虽然SDK Manager显示Installed，实际上仍需要运行安装程序完成安装。运行android-sdk-windows\extras\intel\Hardware_Accelerated_Execution_Manager\intelhaxm-android.exe ,并遵照安装指导执行。<p>

模拟器配置：<p>
![模拟器配置](https://github.com/liuyaoxing/Android-Blogs/raw/master/AVD_Manager_x86.png)