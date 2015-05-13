## Rapport
### 10 Apr
Vi har skapat 4 activity-vyer, 
Main, GPS, ACCEL och Light. 
Main är en startvy som möjliggör navigering till de övriga.
De tre övriga vyerna skriver ut sina sensorers värde på skärmen. En enkel startimplementation i linje med veckansuppgift.

### 11 Apr
Lagt in en karta från Google Maps som visar nuvarande position på en karta. Kartan kommer förmodligen att försvinna lite senare, och har rekat hur färgkod skall kunna läsas av på detaljnivå.

### 15 Apr
Presenterade vår progress. 
Om arbetade vår idé. Nu ska vi inte använda en karta i mobilen, vi ska ha en informaionskärm som har ett antal olika informationsfält. Ex. Monkeymon tabell, Active terrain, Active time osv.
Till nästa gång:
* Notificationer med popupfunktion
* Terrain information och utvidgad startskärm.
* Enkel fånga implementation, interaktionen i focus
* Enkel slåss implementation, mindre grafik, interaktionen i focus 

### 22 Apr
I syfte att minska skärmberoendet i applikationen fattade vi beslut om att plocka bort den "aktiva" delen av letandet efter en Monkeymon - vilket blev ett ganska naturligt steg efter att vi tog bort den visuella kartan. Istället skall man få en notifikation om när man kan slåss mot en apa.

** Kodmässigt **
Lagt till layout och bilder för notifikationen och har klurat ut hur en notifikation skapas i telefonen.
