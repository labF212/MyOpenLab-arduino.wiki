# O que é o MyOpenLab

MyOpenLab é uma ferramenta gratuita e aberta para Simulação e Modelação de Sistemas Físicos. O projeto foi iniciado por Carmelo Daniel Salafia e transferido em 2017 para o atual programador, Javier Velásquez. Esta ferramenta está disponível gratuitamente sob uma Licença Pública Geral GNU. Foi traduzido e documentado em espanhol por professor José Manuel Ruiz Gutiérrez.

# Welcome to the MyOpenLab-arduino wiki!

# Pré-Requesitos:
1. Arduino IDE
2. Descarregar StandardFirmata para o Arduino. 
3. Java da Oracle versão 8 (https://www.oracle.com/technetwork/java/javase/downloads/jdk8-downloads-2133151.html)

# Download and Installation of MyOpenlab
* Stable version 3.11: https://myopenlab.org/descargar-myopenlab/
* Alfa version 3.12:
> * http://myopenlab.org/Downloads/DeveloperPreview/distribution_linux_3.12.0.zip
> * http://myopenlab.org/Downloads/DeveloperPreview/distribution_win32_3.12.0.zip
> * http://myopenlab.org/Downloads/DeveloperPreview/distribution_win64_java32_3.12.0.zip
> * http://myopenlab.org/Downloads/DeveloperPreview/distribution_win64_java64_3.12.0.zip

# Instalar MyOpenLab em RaspberryPI
https://www.youtube.com/watch?v=oXuQiDlD284

## 1. Installation in RaspberryPI
sudo apt-get update <br />
sudo apt-get install arduino (no caso do arduino IDE deve fazer o download do site pois o arduino da distribuição é muito antigo.)<br />
sudo apt-get install librxtx-java<br />

## 2. Open Arduino IDE, connect and upload "Standard Firmata"

sudo cp /usr/share/arduino/lib/RXTXcomm.jar /usr/lib/jvm/jdk-8-oracle-arm32-vfp-hflt/jre/lib/ext<br />
sudo cp /usr/lib/jni/librxtxSerial.so /usr/lib/jvm/jdk-8-oracle-arm32-vfp-hflt/jre/lib/arm<br />
sudo cp /usr/lib/jni/librxtxParallel.so /usr/lib/jvm/jdk-8-oracle-arm32-vfp-hflt/jre/lib/arm<br />

##  3. Reboot the Raspberry

Go to your MyOpenLab "distribution" folder and find the folder "lib" to rename de old driver:

/distribuition/lib/RXTXcomm.jar as 

/distribuition/lib/RXTXcomm_JV.jar

Pelo sim pelo não fazer na directoria do myopenlab (supra poderes...):
sudo chmod +x *

# Instalação em Ubuntu e derivados (fonte: https://www.linuxuprising.com/2019/09/install-oracle-java-13-on-ubuntu-linux.html)
Vá ao terminal e faça os seguintes comandos:<br />
sudo add-apt-repository ppa:linuxuprising/java<br />
sudo apt update<br />
sudo apt install oracle-java13-installer<br />
sudo apt install oracle-java13-set-default<br />

Verificar se java está instalado:<br />
java -version


Colocar StandardFirmata no Arduino para se poder fazer a comunicação através do Arduino IDE.

Executar o MyOpenLab fazendo sh ./start_linux_mac na pasta onde colocou o MyOpenLab. Pode-se criar um atalho no ambiente de trabalho usado o ficheiro: myopenlab.desktop, fazendo umas pequenas alterações. 

