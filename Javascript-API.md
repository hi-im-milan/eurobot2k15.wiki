#Javascript API

Na ovoj stranici će se nalaziti kompletan API koji se može koristiti za vreme pisanja taskova.

Svaki task mora sadržati minimum 2 funkcije: `onRun` i `onPause`. Pomoću ove dve funkcije zadatak se obaveštava da je prešao u aktivno stanje (trenutno se izvršava) i pauzirano stanje.

##Logger:
Mehanizam za logovanje je dostupan i u javascriptu preko globalnog objekta `Logger` i metoda:

1. `Logger.debug(message)` 
2. `Logger.warning(message)`
3. `Logger.error(message)`

##Primer javascript taska:

    Logger.debug("Starting task");

    function onRun(){
	Logger.debug("Task started");
    }


    function onPause(){
	Logger.debug("Task paused");
    }

    var a=35;
    var b=7;
    var c=a+b;
    Logger.debug("The answer is: "+c);

#Slanje komandi

Komanda se šalje tako što se prvo kreira objekat koji opisuje akciju i pozove se funkcija `Command.send`, funkciji se moraju proslediti i dva parametra - funkcije koje će biti pozvane u slučaju uspešnog ili neuspešnog izvršavanja komande. Moguće je dodati i treću opcionu funkciju koja služi za progress.

##Spisak dostupnih komandi
Ovde se nalazi spisak objekata koje je moguće kreirati i poslati kao komandu.

1. `MoveForward(distance)` Robot se kreće napred za `distance` milimetara.
2. `RotateFor(angle)` Robot se rotira za `angle` stepeni.
3. `RotateTo(angle)` Robot se rotira na ugao `angle stepeni.
4. `MoveToPosition(x, y)` Robot odlazi na poziciju sa koordinatama x i y.
5. `MoveArc(x,y,angle)` Robot se krece oko tacke x,y za ugao angle.
6. `StopMovement()` Robot prekida kretanje.
7. `SetSpeedMotion(speed)` Setuje se brzina kretanja robota. Vrednost moze biti od 1-255. Normalna brzina je 100.
8. `SetPosition(x, y)` Postavlja se pozicija robota na x,y koordinatu.
9. `GetMotionState()` Salje se robotu zahtev za ocitavanje trenutnog stanja

##Odgovori na komande sa poljima
Neki odgovori na komande se pozivaju bez parametara a kod nekih je moguće i isčitati vrednosti.
Spisak polja koja se mogu isčitati kao odgovor od komandi.

1. GetMotionState. Progress: `direction`, `orientation`, `x`, `y`, `speed`, `state`.

#Prijem notifikacija
Notifikacije služe za sakupljanje informacija o stanju na terenu. Task može da se prijavi da prima notifikacija tako što će pozvati funkciju `Notification.subscribe` sa imenom notifikacije i funkcijom koja će obraditi to. Svaki objekat notifikacije ima polja koja je moguće isčitati.

##Lista polja za svaku notifikaciju sa njenim imenom.

> MotionNotification

`direction`, `orientation`, `x`, `y`, `speed`, `state`.