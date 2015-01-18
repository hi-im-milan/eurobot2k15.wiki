#Bildovanje v8 za cross compile

Zbog nekog bug-a u biblioteci nece da radi kako valja sa najnovijom verzijom kernela na raspberry-ju zato skidamo verziju image-a sa ovog linka: http://downloads.raspberrypi.org/raspbian/images/2013-07-26-wheezy-raspbian/.

Posle toga skinuti v8 sa https://chromium.googlesource.com/v8/v8.git. 

U v8 root direktorijumu pokrenuti build na sledeći način za host mašinu:

    make dependencies
    make x64.debug

Ako sve prođe bez problema build za cross compile se pokreće na sledeći način:

    export CXX=/path/to/cross-compile-g++
    export LINK=/path/to/cross-compile-g++
    make arm.release arm_version=6 armfpu=vfp armfloatabi=hard
