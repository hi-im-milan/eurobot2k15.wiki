#Welcome to the eurobot2k15 wiki!

#Boost biblioteka
Potrebno je skinuti i boost biblioteku i smestiti je u /lib/boost folder.
Najjednostavniji način je da se biblioteka skine sa http://www.boost.org/users/history/version_1_57_0.html i raspakuje u /lib/boost i izbilduje sledećim komandama:

    ./bootstrap.sh --with libraries=chrono,filesystem,locale,serialization,signals,timer,thread,system,regex
    ./b2
Kada se proces završi proveriti da li se izgenerisane biblioteke nalaze u /libs/boost/stage/lib.

#Podešavanje crosscompile toolchain-a
Skinuti cross compiler za raspberry pi https://github.com/raspberrypi/tools i raspakovati ga negde na disku ($RPI_TOOLS).
Sa raspberry-ja kopirati /usr i /lib foldere u rootfs folder koji je potrebno takođe negde kreirati ($ROOTFS).

    rsync -rl --delete-after --safe-links pi@192.168.0.PI:/{usr,lib} .

U system path dodati

    $RPI_TOOLS/arm-bcm2708/gcc-linaro-arm-linux-gnueabihf-raspbian/bin
 
##Izbilodvati Boost za ARM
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

##Pokretanje cross compile-a. 

U root direktorijumu projekta izgenerisati make fajlove sa i pokrenuti make sa:

    cmake -DCMAKE_TOOLCHAIN_FILE=Toolchain-ARM.cmake -DRPI_TOOLS=$RPI_TOOLS -DRPI_ROOTFS=$RPI_ROOTFS -H. -BarmBuild
    cd armBuild
    make

Izgenerisani fajlovi će se nalaziti u `bin` folderu, kopirati ih na PI i pokrenuti.


