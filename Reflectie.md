Reflectie 29-05-2024

De current build is op een aantal manieren een stap voor maar ook terug. Er zijn animaties, fake players, emotes/pings en een XP bar bijgekomen. Daarentegen is er in het process van deze dingen in een build toevoegen een aantal dingen gebroken. Dit komt door een fout die is gemaakt in de Github waardoor een groot aantal scripts zijn gerevert naar een oude versie. Deze fout werd te laat ontdekt en hierdoor is er dus veel nog steeds disfunctioneel. 

De volgende punten vallen ons op:

-	Melee hitboxes colliden niet altijd, zelfs als ze intersecten.
-	De mouse targeting werkt soms niet goed omdat de targeting raycast objecten kan raken die niet de vloer zijn
-	De scaling settings van de UI kloppen niet, dus de elementen staan soms niet op het scherm, of zijn te klein
-	De archer player schiet niet recht (komt door een verkeerde aanpassing in gebruik van de shootpoint)
-	Omdat de fake players niet altijd bij de speler blijven voelt het vaak niet als een co-op experience.
-	De camera positie en rotatie zorgen voor slecht overzicht. Er zitten soms objecten in de weg, en enemies onderaan het scherm zijn veel moeilijker te zien dan enemies verder boven.
-	De fake players raken soms nogal verward, ze lopen tegen objecten aan en schieten op niets.
-	De game reset niet als de base 0 hp heeft.
-	Enemies, players en fake players kunnen uit de map vallen
-	Het is niet duidelijk wanneer de speler, base of enemies damage krijgen
-	Er is een rogue enemy in de scene actief voordat de speler spawnt, deze begint dus gelijk de base aan te vallen
-	Er is momenteel geen manier om tijdens runtime van class te veranderen.
-	Enemies duwen de speler weg, terwijl dit niet persé de bedoeling was
-	De player respawnt niet met full health
-	De projectiles van de speler en fake players gaan door muren en objecten
-	Niet elk deel van het kasteel heeft collider, of de colliders kloppen niet.
-	Je kan de XP bar zelf sliden door erop te klikken, dit heeft geen effect op de XP value.
-	De speler kan soms bovenop objecten lopen.
