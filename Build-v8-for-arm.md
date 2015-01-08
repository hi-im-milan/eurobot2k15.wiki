#Bildovanje v8 za cross compile

Zbog nekog bug-a u biblioteci nece da radi kako valja sa najnovijom verzijom kernela na raspberry-ju zato skidamo verziju image-a sa ovog linka: http://downloads.raspberrypi.org/raspbian/images/2013-07-26-wheezy-raspbian/.

Posle toga skinuti v8 sa https://chromium.googlesource.com/v8/v8.git. 

U v8 root direktorijumu pokrenuti build za cross compile na sledeci nacin:

    export CFLAGS = -march=armv6 -mfpu=vfp -mfloat-abi=hard
    export CXXFLAGS = -march=armv6 -mfpu=vfp -mfloat-abi=hard
    export CXX=/path/to/cross-compile-g++
    export LINK=/path/to/cross-compile-g++
    make arm.release armv7=false hardfp=on snapshot=off armfpu=vfp armfloatabi=hard


