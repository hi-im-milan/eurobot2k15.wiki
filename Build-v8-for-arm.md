#Bildovanje v8 za cross compile

Zbog nekog bug-a u biblioteci nece da radi kako valja sa najnovijom verzijom kernela na raspberry-ju zato skidamo verziju image-a sa ovog linka: http://downloads.raspberrypi.org/raspbian/images/2013-07-26-wheezy-raspbian/.

Posle toga skinuti v8 sa https://github.com/v8/v8.git.

U v8 root direktorijumu pokrenuti build na sledeći način za host mašinu:

    make builddeps
    make x64.debug

Ako sve prođe bez problema build za cross compile se pokreće na sledeći način:

    export CXX=/path/to/cross-compile-g++
    export LINK=/path/to/cross-compile-g++
    export CC=/path/to/cross-compile-gcc
    make arm.release arm_version=6 armfpu=vfp armfloatabi=hard




NOTE*  

verzije gcc-a i arm-gcc-a moraju biti iste !    
(radili smo sa gcc-4.8.2 , sa gcc-4.9.1 nije radilo jer je arm-linux-gnueabihf-gcc 4.8.2) 