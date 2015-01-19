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