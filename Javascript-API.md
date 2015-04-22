#Javascript API

Na ovoj stranici će se nalaziti kompletan API koji se može koristiti za vreme pisanja taskova.

Svaki task mora sadržati minimum 2 funkcije: `onRun` i `onPause`. Pomoću ove dve funkcije zadatak se obaveštava da je prešao u aktivno stanje (trenutno se izvršava) i pauzirano stanje.

##Logger:
Mehanizam za logovanje je dostupan i u javascriptu preko globalnog objekta `Logger` i metoda:

1. `Logger.debug(message)` 
2. `Logger.warning(message)`
3. `Logger.error(message)`

#Slanje komandi

Komanda se šalje tako što se prvo kreira objekat koji opisuje akciju i pozove se funkcija `Command.send`, funkciji se moraju proslediti i dva parametra - funkcije koje će biti pozvane u slučaju uspešnog ili neuspešnog izvršavanja komande. Moguće je dodati i treću opcionu funkciju koja služi za progress.

##Spisak dostupnih komandi
Ovde se nalazi spisak objekata koje je moguće kreirati i poslati kao komandu.

1. `MoveForward(distance)` Robot se kreće napred za `distance` milimetara.
2. `RotateFor(angle)` Robot se rotira za `angle` stepeni.
3. `RotateTo(angle)` Robot se rotira na ugao `angle stepeni.
4. `MoveToPosition(x, y)` Robot odlazi na poziciju sa koordinatama x i y.
5. `MoveArc(x,y,angle)` Robot se krece oko tacke x,y za ugao angle.
6. `StopMovement(hard)` Robot prekida kretanje, moguce je poslati true ili false koji oznacavaju da li je soft ili hard reset. Ako se nista ne prosledi bice hard reset.
7. `SetSpeedMotion(speed)` Setuje se brzina kretanja robota. Vrednost moze biti od 1-255. Normalna brzina je 100.
8. `SetPosition(x, y)` Postavlja se pozicija robota na x,y koordinatu.
9. `GetMotionState()` Salje se robotu zahtev za ocitavanje trenutnog stanja
10. `ActuatorCommand("executor","action")` Salje executoru ( oderenjen parametrom) akciju ( odrenjenu parametrom) 
11. `SleepCommand(milliseconds)` Napravi se delay za zadati broj milisekundi i posle toga se pozove success funkcija.

### Parametri za ActuatorCommand

executor:    
1. `LiftLeft`  
2. `LiftRight`    
3. `Popcorn`     
4. `Flap`   
5. `EnemyDetector`    
6. `Carpet`
7. `LiftCenter`

action za lift executore:  
1. `StartGetting`    
2. `StopGetting`    
3. `Unload`    

action za flap executor:     
1. `KickLeft`   
2. `KickRight`    
3. `UnkickLeft`   
4. `UnkickRight`     

action za popcorn executor:     
1. `Get`     
2. `Unload`    

action za enemy detector executor:       
1. `StartBrkon`     
2. `StopBrkon`      
3. `StartBeacon`     
4. `StopBeacon`

action za Carpet executor:      
1. `Leave`      

action za LiftCenter executor:      
1. `Get`      
2. `Unload`      
     
##Odgovori na komande sa poljima
Neki odgovori na komande se pozivaju bez parametara a kod nekih je moguće i isčitati vrednosti.
Spisak polja koja se mogu isčitati kao odgovor od komandi.

1. GetMotionState. Progress: `direction`, `orientation`, `x`, `y`, `speed`, `state`.

#Prijem notifikacija
Notifikacije služe za sakupljanje informacija o stanju na terenu. Task može da se prijavi da prima notifikacija tako što će pozvati funkciju `Notification.subscribe` sa imenom notifikacije i funkcijom koja će obraditi to. Svaki objekat notifikacije ima polja koja je moguće isčitati.

##Lista polja za svaku notifikaciju sa njenim imenom.

> MotionNotification

`direction`, `orientation`, `x`, `y`, `speed`, `state`.

> EnemyDetectedNotification

`type` (Brkon=1, Beacon=2, Sensor=3), `angle` (0 stepeni je pravo ispred robota), `detected` (true, false)

> LiftNotification

`side` (right=1, left=2), `count`.

#Podešavanje stanja taska
Svaki task mora da bi se mogao pokrenuti mora obavestiti sistem o svom trenutnom stanju. Na osnovu stanja koje task sam odredi i prioriteta koji je zadat task manager će odlučiti koji task da pokrene. Postavljanje željenog stanja se radi pozivom funkcije `Manager.updateState(stanje)`.

Stanja mogu biti:
* Ready - svi uslovi su ispunjeni da bi se task izvrsavao
* Finished - task je zavrsio sve sto je mogao
* Impossible - task nije zavrsio, ali saznao je da je nemoguce da odradi svoj zadatak
* Suspended - task ne moze trenutno da se izvrsi jer mu nedostaju neki uslovi

Da bi task ušao u red za izvršavanje potrebno je uraditi `Manager.updateState("Ready");`.
Task počinje uvek u stanju Suspended.