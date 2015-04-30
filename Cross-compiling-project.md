#Pokretanje cross compile-a. 

U root direktorijumu projekta izgenerisati make fajlove sa i pokrenuti make sa:

    cmake -DCMAKE_TOOLCHAIN_FILE=Toolchain-ARM.cmake -DRPI_TOOLS=$RPI_TOOLS -DRPI_ROOTFS=$RPI_ROOTFS -H. -BarmBuild
    cd armBuild
    make

Izgenerisani fajlovi će se nalaziti u `bin` folderu, kopirati ih na PI i pokrenuti.

za bildovanje za velikog     
       ` cmake -DCMAKE_TOOLCHAIN_FILE=Toolchain-ARM.cmake -DROBOT=VECI -DRPI_TOOLS=$RPI_TOOLS -DRPI_ROOTFS=$RPI_ROOTFS -H. -BarmBuild_miokvrag`

za bildovanje za malog      
        `cmake -DCMAKE_TOOLCHAIN_FILE=Toolchain-ARM.cmake -DROBOT=MANJI -DRPI_TOOLS=$RPI_TOOLS -DRPI_ROOTFS=$RPI_ROOTFS -H. -BarmBuild_prcko`