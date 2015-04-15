## Config.xml 

U configu.xml nalaze se podesavanje pozicija za motore i razna vremena. Ovaj xml file potrebno je staviti u isti folder gdese nalazi i aplikacija tj. eurobot2k15.     
Tokom samog projekta bice dve validne postavke ovih fileova tj na raspberry-ima gde se isti i koriste. 
Eventualno njihova kopija bice na githubu.    

### primer sa objasnjenjima 

za izemnu bilo koje vrednosti potrebo je izmeniti i ponovo pokrenuti aplikaciju.

<code>
<pre>
&lt;?xml version="1.0"?&gt;
&lt;LiftLeftExecutor&gt;   -- podesavanje za levi podizac valjaka 
  &lt;LieftLevelsConfig&gt;
    &lt;level0&gt;750&lt;/level0&gt;  -- vrednost servoa kada je spusten levi lift 
    &lt;level1&gt;300&lt;/level1&gt;  -- vrednost levela 1 na koji lift ide po uzimanju poslednjeg valjka 
    &lt;level2&gt;300&lt;/level2&gt;  -- vrednost servoa kada je lift podignut 
  &lt;/LieftLevelsConfig&gt;
  &lt;DoorConfig&gt;  -- podesavanje za "storage" - gornja vata sto pridrzavaju vajke 
    &lt;openGetObject&gt;900&lt;/openGetObject&gt;  -- vrednost servoa za otvorena vrata kada skuplja valjke 
    &lt;openLeaveObject&gt;900&lt;/openLeaveObject&gt; -- vrednost servoa za otvorena vrata kada ostavlja
    &lt;close&gt;780&lt;/close&gt; -- vrednost servoa za zatvorena vrata 
  &lt;/DoorConfig&gt;
  &lt;HandConfig&gt;   -- podesavanje za hvatac valjaka 
    &lt;grab&gt;580&lt;/grab&gt;
    &lt;relese&gt;480&lt;/relese&gt;
  &lt;/HandConfig&gt;
  &lt;TimeConfig&gt;   -- vremenska podesavanja 
    &lt;liftUp&gt;500&lt;/liftUp&gt;   -- vreme da lift podigne valjak 
    &lt;liftDown&gt;800&lt;/liftDown&gt;    -- vreme da lift spusti valjak 
    &lt;doorOpenClose&gt;300&lt;/doorOpenClose&gt;  -- vreme za koje se vrata zatvore/otvore  
    &lt;handOpenClose&gt;300&lt;/handOpenClose&gt;  -- vremen za koje se hvataljka zatvori/otviri 
  &lt;/TimeConfig&gt;
&lt;/LiftLeftExecutor&gt;

&lt;LiftCenterExecutor&gt;
  &lt;DoorConfig&gt;
    &lt;openGetObject&gt;200&lt;/openGetObject&gt;
    &lt;openLeaveObject&gt;200&lt;/openLeaveObject&gt;
    &lt;close&gt;300&lt;/close&gt;
  &lt;/DoorConfig&gt;
  &lt;HandConfig&gt;
    &lt;grab&gt;750&lt;/grab&gt;
    &lt;relese&gt;830&lt;/relese&gt;
  &lt;/HandConfig&gt;
&lt;/LiftCenterExecutor&gt;

&lt;LiftRightExecutor&gt;  -- podesavanja za desni sakupljac valjaka -- isto kao levi 
  &lt;LieftLevelsConfig&gt; 
    &lt;level0&gt;800&lt;/level0&gt;
    &lt;level1&gt;150&lt;/level1&gt;
    &lt;level2&gt;150&lt;/level2&gt;
  &lt;/LieftLevelsConfig&gt;
  &lt;DoorConfig&gt;
    &lt;openGetObject&gt;200&lt;/openGetObject&gt;
    &lt;openLeaveObject&gt;0&lt;/openLeaveObject&gt;
    &lt;close&gt;270&lt;/close&gt;
  &lt;/DoorConfig&gt;
  &lt;HandConfig&gt;
    &lt;grab&gt;750&lt;/grab&gt;
    &lt;relese&gt;830&lt;/relese&gt;
  &lt;/HandConfig&gt;
  &lt;TimeConfig&gt;
    &lt;liftUp&gt;500&lt;/liftUp&gt;
    &lt;liftDown&gt;800&lt;/liftDown&gt; 
    &lt;doorOpenClose&gt;300&lt;/doorOpenClose&gt;
    &lt;handOpenClose&gt;300&lt;/handOpenClose&gt;
  &lt;/TimeConfig&gt;
&lt;/LiftRightExecutor&gt;

&lt;PopcornExecutor&gt;  -- popcorn executor je executor koji skuplja loptice 
  &lt;PipeLeftConfig&gt; -- polozaji servoa za levi sakupljac - ona plasticna cev 
    &lt;open&gt;760&lt;/open&gt;   
    &lt;close&gt;990&lt;/close&gt;
  &lt;/PipeLeftConfig&gt;  -- polozaj servoa za desni sakupljac 
  &lt;PipeRightConfig&gt;
    &lt;open&gt;270&lt;/open&gt;
    &lt;close&gt;50&lt;/close&gt;
  &lt;/PipeRightConfig&gt;
  &lt;BackStorageConfig&gt;   -- polozaj servoa za zandnji otvor za istovaranje loptica 
    &lt;open&gt;470&lt;/open&gt;
    &lt;close&gt;760&lt;/close&gt;
  &lt;/BackStorageConfig&gt;
  &lt;TimeConfig&gt;   
    &lt;getPopcorn&gt;2000&lt;/getPopcorn&gt; -- vreme koje ce sakupljaci da ostanu otvoreni 
    &lt;unloadPopcorn&gt;2000&lt;/unloadPopcorn&gt;  -- vreme koje ce zadnji storage biti otvoren 
  &lt;/TimeConfig&gt;
&lt;/PopcornExecutor&gt;

&lt;FlapExecutor&gt;   -- flap executor je executor sto obara klapne 
  &lt;FlapLeftConfig&gt;  -- levi 
    &lt;open&gt;540&lt;/open&gt;   -- polozaj servoa kada obara klapne 
    &lt;close&gt;990&lt;/close&gt;  -- polozaj servoa kada je zatvoren 
  &lt;/FlapLeftConfig&gt;
  &lt;FlapRightConfig&gt;   -- desni 
    &lt;open&gt;520&lt;/open&gt;
    &lt;close&gt;50&lt;/close&gt;
  &lt;/FlapRightConfig&gt;
&lt;/FlapExecutor&gt;
</pre>
</code>

