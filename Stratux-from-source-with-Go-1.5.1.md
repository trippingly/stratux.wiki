## Overview
This is a slight adaptation from Steven Sokal's [great wiki guidance](https://github.com/ssokol/stratux/wiki/Compiling-Stratux-on-the-Raspberry-Pi-2) combined with Dave Cheney's [instructions for installing Go 1.5 onto RPi2](http://dave.cheney.net/2015/09/04/building-go-1-5-on-the-raspberry-pi) - please read those pages first, as this page is just my experience getting the two to work together. The goal is to start with a Stratux image file on the RPi2 SD card and get the Github Stratux source onto the RPi2 with the latest version of the Go language, so we can play around with up-to-the-moment builds of Stratux.

## Starting configuration
[Stratux image v0.3b2](https://github.com/cyoung/stratux/releases/tag/v0.3b2) installed on RPi2

Ran `sudo apt-get update` and `sudo apt-get upgrade`

Installed Golang 1.4.2 into /usr/local following Steven Sokal's instructions.

Cloned Stratux to the RPi2 and installed Mercurial (covered in Steven's wiki)

Logged into the RPi2 via an ethernet cable from laptop

## Building Golang 1.5.1

Verifying Golang 1.4.2 is active:

    pi@raspberrypi ~ $ go version
    go version go1.4.2 linux/arm

Make sure gen_gdl90 is inactive (I don't know if this is necessary):

    pi@raspberrypi ~/stratux $ top

    top - 17:21:19 up 9 min,  1 user,  load average: 2.57, 1.63, 0.82
    Tasks:  89 total,   2 running,  87 sleeping,   0 stopped,   0 zombie
    ...
    
     PID USER      PR  NI  VIRT  RES  SHR S  %CPU %MEM    TIME+  COMMAND           
    2578 root      20   0  866m 7200 5604 S  86.8  0.8   1:55.07 gen_gdl90         
    2704 pi        20   0  4684 2460 2116 R   0.7  0.3   0:00.12 top               
    1566 root      20   0  1764 1236 1140 S   0.3  0.1   0:00.38 ifplugd           
    ...     
    
    pi@raspberrypi ~/stratux $ sudo kill 2578
    
    pi@raspberrypi ~/stratux $ top
    
    top - 17:21:32 up 9 min,  1 user,  load average: 2.50, 1.64, 0.83
    Tasks:  83 total,   1 running,  82 sleeping,   0 stopped,   0 zombie
    ...
    
     PID USER      PR  NI  VIRT  RES  SHR S  %CPU %MEM    TIME+  COMMAND           
    2709 pi        20   0  4680 2404 2080 R   6.1  0.3   0:00.03 top               
    1 root      20   0  2156 1272 1168 S   0.0  0.1   0:00.79 init              
    ...    

Get the latest Golang source. (In Dave Cheney's post, the link is to Golang 1.5 - I loaded 1.5.1.) Note: the installation location Dave uses for 1.4.2 is different from what Steven uses, which is why I ended up modifying paths below.

    pi@raspberrypi ~/stratux $ cd $HOME
    
    pi@raspberrypi ~ $ curl https://storage.googleapis.com/golang/go1.5.1.src.tar.gz | tar xz
      % Total    % Received % Xferd  Average Speed   Time    Time     Time  Current
                                     Dload  Upload   Total   Spent    Left  Speed
    100 11.4M  100 11.4M    0     0   585k      0  0:00:20  0:00:20 --:--:-- 1921k

Following Dave Cheney's suggestions for the build:

    pi@raspberrypi ~ $ ulimit -s
    8192
    
    pi@raspberrypi ~ $ ulimit -s 1024
    
    pi@raspberrypi ~ $ ulimit -s
    1024

Building Go 1.5.1, bootstrapping with Go 1.4.2. This is where the Bootstrap path differs from Dave's instructions:

    pi@raspberrypi ~ $ cd $HOME/go/src
    
    pi@raspberrypi ~/go/src $ env GO_TEST_TIMEOUT_SCALE=10 GOROOT_BOOTSTRAP=/usr/local/go ./make.bash
    ##### Building Go bootstrap tool.
    cmd/dist
    
    ##### Building Go toolchain using /usr/local/go.
    ...
    
    ##### Building go_bootstrap for host, linux/arm.
    ...
    
    ##### Building packages and commands for linux/arm.
    ...
    
    
    ---
    Installed Go for linux/arm in /home/pi/go
    Installed commands in /home/pi/go/bin

The old version is still what the RPi2 is looking for...

    pi@raspberrypi ~/go/src $ go version
    go version go1.4.2 linux/arm

    pi@raspberrypi ~/go/src $ cd ..
    pi@raspberrypi ~/go $ ls
    api      CONTRIBUTING.md  favicon.ico  misc     README.md   test
    AUTHORS  CONTRIBUTORS     lib          PATENTS  robots.txt  VERSION
    bin      doc              LICENSE      pkg      src
    
    pi@raspberrypi ~/go $ cd bin
    
    pi@raspberrypi ~/go/bin $ ls
    go  gofmt

But the new one is there:

    pi@raspberrypi ~/go/bin $ ./go version
    go version go1.5.1 linux/arm

Cleaning up:

    pi@raspberrypi ~/go/bin $ cd ~
    
    pi@raspberrypi ~ $ ls
    go  go1.4.2.linux-arm~multiarch-armv7-1.tar.gz  stratux
    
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