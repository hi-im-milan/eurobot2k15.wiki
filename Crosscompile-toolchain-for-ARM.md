#Podešavanje crosscompile toolchain-a
Skinuti cross compiler za raspberry pi https://github.com/raspberrypi/tools i raspakovati ga negde na disku ($RPI_TOOLS).
Sa raspberry-ja kopirati /usr i /lib foldere u rootfs folder koji je potrebno takođe negde kreirati ($ROOTFS).

    rsync -rl --delete-after --safe-links pi@192.168.0.PI:/{usr,lib} .

U system path dodati

    $RPI_TOOLS/arm-bcm2708/gcc-linaro-arm-linux-gnueabihf-raspbian/bin