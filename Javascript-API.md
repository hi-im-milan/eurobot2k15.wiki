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

#Utils api
U utils.js se nalaze metode i objekti koji omogućuju jednostavnije pisanje taskova i dostupni su u svakoj skripti.

##CommandChain
Radi lakšeg pisanja logike i zadavanja komandi može se koristiti lanac komandi. Prva komanda u lancu se zadaje pozivom `CommandChain()` funkcije kojoj se prosledi komanda (može biti komanda kao u `Command.send()` ili funkcija). `CommandChain()` vraća `CommandChainNode` objekat koji poseduje skup metoda pomoću kojih se kreira lanac (većina takođe vraćaju `CommandChainNode` tako da je moguće ulančavanje). Pozivom `execute()` metode počinje izvršavanje lanca od početka, kada se komanda uspešno izvrši izvršava se sledeći čvor ako postoji. Ukoliko se komanda ne izvrši uspešno poziva se `failure_callback` ako je definisan (ako nije izvršava se naredni čvor kao da je komanda uspela).

```javascript
CommandChain(new SetSpeedMotion(50))
.then(new MoveToPosition(x,y))
.then(new RotateTo(90))
.execute();
```

Kada je komanda objekat (kao u `Command.send()`) moguće je podesiti `progress_callback` pozivom metode progress nad odgovarajućim čvorom.

```javascript
CommandChain(new MoveToPosition(x,y))
.progress(function(msg)
{
    Logger.debug(msg.x+' '+msg.y);
})
.execute();
```

Kada je komanda funkcija ona se izvršava kada čvor dođe na red za izvršavanje i kada se izvrši komanda se tretira kao uspela. Može biti bez parametara ili može da sadrži parametar result koji predstavlja rezultat prethodne komande. Takođe funkcija može vratiti rezultat koji će biti prosleđen narednoj komandi. Ako funkcija baci izuzetak `'command_error'` tretiraće se kao da komanda nije uspešno izvršena. `this` u funkciji predstavlja čvor trenutne komande, tako da je moguće izmeniti lanac komandi unutar nje.

```javascript
CommandChain(new MoveToPosition(x,y))
.then(GetMotionState())
.then(function(motion_state)
{
    if(motion_state.x > 1000)
    {
        this
        .then(new MoveToPosition(x,y)); // umetni komandu u lanac
    }
    else
    {
        throw 'command_error'; // failure
    }
})
.execute();
```

U funkciji koja predstavlja `failure_callback` `this` takođe predstavlja trenutni čvor, tako da je moguće vršiti izmene na lancu i vratiti 'continue' nakon čega će se nastaviti izvršavanje lanca od sledeće komande (kao da je komanda zapravo uspela).

```javascript
CommandChain(new MoveToPosition(x,y))
.failure(function() // ako ne uspe MoveToPosition
{
    if(uslov)
    {
        this
        .then(new MoveForward(750)); // idi jos napred 750
        return 'continue';
    }
})
.execute();
```

Moguće je i pokrenuti izvršavanje komandi paralelno tako što se pokrenu dva lanca komandi u isto vreme.

```javascript
CommandChain(new ActuatorCommand('LiftLeft','Unload')).execute();
CommandChain(new ActuatorCommand('LiftRight','Unload')).execute();
```

Metode koje postoje u `CommandChainNode` su sledeće:

* `then(next_object)` - Dodaje sledeću komandu (`next_object`) u lanac nakon trenutnog čvora i vraća novi čvor. `next_object` može biti komanda kao u `Command.send()`, funkcija ili drugi lanac komandi. Ukoliko se vrši ulančavanje u sredinu lanca (unutar neke komandne funkcije u sred lanca) komanda se umeće u lanac i nasleđuje `failure_callback` prethodne komande (osim ako se umeće novi lanac komandi, u tom slučaju se `failure_callback` ne nasleđuje).
* `failure(failure_callback)` - Podešava `failure_callback` za trenutni čvor i vraća trenutni čvor.
* `progress(progress_callback)` - Podešava `progress_callback` za trenutni čvor i vraća trenutni čvor.
* `catch(failure_callback)` - Podešava `failure_callback` za trenutni čvor i sve prethodne ukoliko nemaju već podešen i vraća trenutni čvor.
```javascript
CommandChain(new SetSpeedMotion(50))
.then(new MoveToPosition(x,y))
.then(new RotateTo(90))
.failure(function()
{
   // ako bas ne uspe na RotateTo(90)
})
.then(new MoveForward(100))
.catch(error) // pozovi error ako ne uspe bilo šta sem RotateTo(90)
.execute();
```
* `ignore_failure()` - Ignoriše se neuspeh za ovu komandu, poziva se sledeća komanda bez obzira na ishod.
```javascript
CommandChain(new SetSpeedMotion(50))
.then(new MoveForward(100)).ignore_failure() // nastavi dalje cak i ako ne stigneš 100 napred
.then(new RotateTo(90))
.catch(error) // za ostale neuspehe pozovi error
.execute();
```
* `abort()` - Prekida dalje izvršavanje lanca.
```javascript
CommandChain(new MoveForward(750))
.then(function()
{
    if(should_abort)
    {
        this.abort(); // prekini dalje izvršavanje
    }
}
.then(new RotateTo(90)) // neće se izvršiti ako je should_abort
.execute();
```
* `alter(next_object)` - Menja lanac, ostatak lanca se odbacuje i nadovezuje se nova komanda ili lanac komandi (kao `abort()`, pa onda `then()`).
```javascript
CommandChain(new MoveForward(750))
.then(function()
{
    if(should_alter)
    {
        this.alter(new RotateTo(270)); // rotiraće se na 270 umesto na 90
    }
}
.then(new RotateTo(90)) // neće se izvršiti ako je should_alter
.execute();
```
* `execute()` - Počinje izvršavanje lanca od početka.

##Task
Objekat koji sadrži metode za lakše rukovanje stanjima zadatka.

* `sleeping` - boolean da li je task uspavan pomoću metoda u Task objektu.
* `wake_up_after(timeout, wake_up)` - Suspenduje task i pokreće wake_up funkciju nakon određenog vremena (timeout), sleeping je true u međuvremenu.
* `ready_after(timeout)` - Suspenduje task i prebacuje ga u "Ready" stanje nakon određenog vremena.

##Commands
Pomoćni objekat koji sadrži metode koje se mogu proslediti u lanac komandi.

* `do_nothing()` - Prazna funkcija.
* `finish_task()` - Prebacuje stanje taska u "Finished".
* `suspend_task()` - Prebacuje stanje taska u "Suspended".
* `wake_up_after(timeout, wake_up)` - Isto kao Task.wake_up_after.
* `ready_after(timeout)` - Isto kao Task.ready_after.
```javascript
CommandChain(new MoveForward(750))
.then(new RotateTo(90))
.then(Commands.finish_task) // kad završiš rotaciju završi zadatak
.catch(Commands.ready_after(5000)) // ako dođe do greške suspenduj na 5 sekundi
.execute();
```