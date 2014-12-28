#Izbilodvati Boost za ARM
U boost direktorijumu, slično kao za PC pokrenuti bootstrap.

    ./bootstrap.sh --with libraries=chrono,filesystem,locale,serialization,signals,timer,thread,system,regex

Posle toga potrebno je u "project-config.jam" fajlu izmenjati sledeće linije.

    using gcc : arm : arm-linux-gnueabihf-g++ ;
    option.set prefix : $ROOTFS/usr/local ;
    option.set exec-prefix : $ROOTFS/usr/local ;
    option.set libdir : $ROOTFS/usr/local/lib ;
    option.set includedir : $ROOTFS/usr/local/include ;

pokrenuti `./b2`

Izbildovan boost za arm potrebno je staviti u `/libs/boost_arm`, a fajlove iz `/stage/lib` prebaciti na PI u `/usr/lib/`.