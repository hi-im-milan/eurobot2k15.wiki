## Kernel modul - 8188eu 
U zavisno o verzije kernela potrebno je skinuti odgovarajuci modul. 

Verziju kernela: 

       uname -a
za: 

- 3.6.11+ #371 do #520   [8188eu-20130209] (https://dl.dropboxusercontent.com/u/80256631/8188eu-20130209.tar.gz)
- 3.6.11+ #524, #528, #532 [8188eu-20130815] (https://dl.dropboxusercontent.com/u/80256631/8188eu-20130815.tar.gz)
- 3.6.11+ #538, #541, #545, #551, #557 [8188eu-20130830] (https://dl.dropboxusercontent.com/u/80256631/8188eu-20130830.tar.gz)

zatim raspakovati i instalrati modul:

       tar -zxvf 8188eu-201xxxxx.tar.gz  
       sudo install -p -m 644 8188eu.ko /lib/modules/$(uname -r)/kernel/drivers/net/wireless     
       sudo insmod /lib/modules/$(uname -r)/kernel/drivers/net/wireless/8188eu.ko                             
       sudo depmod -a

drugi nacin je da se skine source sa [linka] ( https://github.com/lwfinger/rtl8188eu ) i kompajlira za za koristenu verziju kernela ( korisitit upustvo za kompajliranje kernel modula raspicomrs485 ) 

nakon toga potrebno podesiti wpa_supplicant:

      sudo nano /etc/wpa_supplicant/wpa_supplicant.conf

dodati jedan ili vise profila: 

      network={
      ssid="ESSID"
      psk="passwd"
      priority=N
      }

za konekciju na memristor ruter u G3: 

     network={
     ssid="memristor_net"
     psk="MemoryStore"
     priority=1
     }     

