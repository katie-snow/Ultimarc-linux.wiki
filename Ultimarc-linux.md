Library and command line utility.  This utility configures [Ultimarc](http://ultimarc.com/) boards on Linux. 

#### Required Libraries ####

[json-c (0.11)] (https://github.com/json-c/json-c/wiki)
[libusb-1.0 (1.0.18)] (http://libusb.info)
libtool

#### Building ####
* ./autogen.sh
* ./configure
* make

If you need additional debug information
* ./configure CFLAGS='-DDEBUG'

