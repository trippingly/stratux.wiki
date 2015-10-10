## Overview
This is a slight adaptation from Steven Sokol's [great wiki guidance](https://github.com/ssokol/stratux/wiki/Compiling-Stratux-on-the-Raspberry-Pi-2) combined with Dave Cheney's [instructions for installing Go 1.5 onto RPi2](http://dave.cheney.net/2015/09/04/building-go-1-5-on-the-raspberry-pi) - please read those pages first, as this page is just my experience getting the two to work together. The goal is to start with a Stratux image file on the RPi2 SD card and get the Github Stratux source onto the RPi2 with the latest version of the Go language, so we can play around with up-to-the-moment builds of Stratux.

Note: Pretty much the only differences from Steve Sokol's page are: 1) this installs Golang version 1.5.1 instead of version 1.4.2, and 2) Golang ends up being installed into the user's home directory instead of into /usr/local.

## Starting configuration
[Stratux image v0.4r2](https://github.com/cyoung/stratux/releases/tag/v0.4r2) has been installed on RPi2

You're logged into the RPi2 via an ethernet cable from laptop

You've run `sudo apt-get update` and `sudo apt-get upgrade`

## Building Golang 1.5.1

Follow Dave Cheney's [instructions for installing Go 1.5 onto RPi2](http://dave.cheney.net/2015/09/04/building-go-1-5-on-the-raspberry-pi) with the following small modification: in Step 2, use: 

`curl https://storage.googleapis.com/golang/go1.5.1.src.tar.gz | tar xz` 

to install version 1.5.1 instead of 1.5.

In Step 4, feel free to use:

    env GO_TEST_TIMEOUT_SCALE=10 GOROOT_BOOTSTRAP=$HOME/go-linux-arm-bootstrap ./make.bash

as he suggests. `make.bash` doesn't run all the diagnostic tests that `all.bash` does, and finishes up sooner.


Cloned Stratux to the RPi2 and installed Mercurial (covered in Steven's wiki)

    
    pi@raspberrypi ~ $ rm go1.4.2.linux-arm~multiarch-armv7-1.tar.gz 

Using nano to edit .profile, I added /home/pi/go to path with the line `export PATH=$PATH:$HOME/go:$HOME/go/bin` (Sorry I don't have a screenshot...)

    pi@raspberrypi ~ $ nano .profile  
    
Make sure the new path works:

    pi@raspberrypi ~ $ source .profile 
    
    pi@raspberrypi ~ $ go version
    go version go1.5.1 linux/arm

Building the latest version:

    pi@raspberrypi ~ $ cd stratux/
    
    pi@raspberrypi ~/stratux $ cd dump978
    
    pi@raspberrypi ~/stratux/dump978 $ make lib
    gcc -c -O2 -g -Wall -Werror -Ifec -fpic -DBUILD_LIB=1 dump978.c fec.c fec/decode_rs_char.c fec/init_rs_char.c
    gcc -shared -lm -o ../libdump978.so dump978.o fec.o decode_rs_char.o init_rs_char.o 
    
    pi@raspberrypi ~/stratux/dump978 $ cd ..
    
    pi@raspberrypi ~/stratux $ sudo cp -f libdump978.so /usr/lib/
    
    pi@raspberrypi ~/stratux $ make
    GOOS=linux GOARCH=arm GOARM=7 go build main/gen_gdl90.go main/traffic.go main/ry835ai.go main/network.go main/managementinterface.go main/sdr.go
    
    pi@raspberrypi ~/stratux $ sudo make install
    cp -f gen_gdl90 /usr/bin/gen_gdl90
    chmod 755 /usr/bin/gen_gdl90
    
    pi@raspberrypi ~/stratux $

With a restart, the Stratux fired up with the latest build.