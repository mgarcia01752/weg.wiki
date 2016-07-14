# Getting Started

Before we start, you will need to do the following steps in the order laid out to ensure a clean installation of WEG

# Raspberian

[OS Installation](https://www.raspberrypi.org/documentation/installation/installing-images/README.md)

**Just in case to get the latest Updates**

`sudo apt-get update`

`sudo apt-get upgrade`

# Starting Point

From this point you should be in the pi directory

`cd /home/pi`

Create a weg directory

`mkdir weg`

`cd weg`

From this point the following steps are done in the weg directory

# Java Oracle Hotspot

`sudo apt-get --purge remove openjdk-7-jre sudo apt-get --purge remove openjdk-7-jdk`

`sudo apt-get install oracle-java7-jdk`

`java -version`

# Tangram-es

`brew install cmake`

`sudo apt-get update`

`sudo apt-get install cmake g++-4.7 libcurl4-openssl-dev`

`cd ~`

`git clone https://github.com/tangrams/tangram-es.git`

`export CXX=/usr/bin/g++-4.9`

`git submodule update --init --recursive`

`cd tangram-es`

`git submodule init && git submodule update`

`make rpi`


# WiringPi

`git clone git://git.drogon.net/wiringPi`

`cd wiringPi`

`git pull origin`

`cd wiringPi`

`./build`


# WEG

