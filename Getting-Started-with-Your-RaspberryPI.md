# Getting Started

Before we start, you will need to do the following steps in the order laid out to ensure a clean installation of WEG

# Raspberian

[OS Installation](https://www.raspberrypi.org/documentation/installation/installing-images/README.md)

# Java Oracle Hotspot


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

# WEG

