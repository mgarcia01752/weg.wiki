2D/3D Rendering Software for OpenStreeMap Data

[Tangram](https://github.com/tangrams/tangram-es)

## INSTALLING TANGRAM ES

Using Raspbian, here’s how to install the Tangram ES library from the command line and execute the included sample code:

`sudo apt-get update`

`sudo apt-get install cmake g++-4.7 libcurl4-openssl-dev`

`cd ~`

`git clone https://github.com/tangrams/tangram-es.git`

`cd tangram-es`

`git submodule init && git submodule update`

`make rpi`

`cd build/rpi/bin`

`./tangram`