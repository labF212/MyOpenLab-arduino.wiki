# Welcome to the MyOpenLab-arduino wiki!

# Download and Installation of MyOpenlab
* Stable version 3.11: https://myopenlab.org/descargar-myopenlab/
* Alfa version 3.12:
<blockquote> <li>[Linux and Mac](http://myopenlab.org/Downloads/DeveloperPreview/distribution_linux_3.12.0.zip)</li>
<li>[Windows 32](http://myopenlab.org/Downloads/DeveloperPreview/distribution_win32_3.12.0.zip)</li>
<li>[Windows 32 + Java](http://myopenlab.org/Downloads/DeveloperPreview/distribution_win64_java32_3.12.0.zip)</li>
<li>[Windows 64 + Java 64](http://myopenlab.org/Downloads/DeveloperPreview/distribution_win64_java64_3.12.0.zip)</li></blockquote> 

> * http://myopenlab.org/Downloads/DeveloperPreview/distribution_linux_3.12.0.zip
> * http://myopenlab.org/Downloads/DeveloperPreview/distribution_win32_3.12.0.zip
> * http://myopenlab.org/Downloads/DeveloperPreview/distribution_win64_java32_3.12.0.zip
> * http://myopenlab.org/Downloads/DeveloperPreview/distribution_win64_java64_3.12.0.zip

MyOpenLab, RaspBerry e Arduino
https://www.youtube.com/watch?v=oXuQiDlD284


sudo apt-get update

sudo apt-get install arduino

sudo apt-get install librxtx-java

Open Arduino IDE, connect and upload "Standard Firmata"

sudo cp /usr/share/arduino/lib/RXTXcomm.jar /usr/lib/jvm/jdk-8-oracle-arm32-vfp-hflt/jre/lib/ext

sudo cp /usr/lib/jni/librxtxSerial.so /usr/lib/jvm/jdk-8-oracle-arm32-vfp-hflt/jre/lib/arm

sudo cp /usr/lib/jni/librxtxParallel.so /usr/lib/jvm/jdk-8-oracle-arm32-vfp-hflt/jre/lib/arm

Reboot the Raspberry

Go to your MyOpenLab "distribution" folder and find the folder "lib" to rename de old driver:

/distribuition/lib/RXTXcomm.jar as 

/distribuition/lib/RXTXcomm_JV.jar

Pelo sim pelo não fazer na directoria do myopenlab (supra poderes...):
sudo chmod +x *



