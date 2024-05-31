Reflectie 29-05-2024

De current build is op een aantal manieren een stap voor maar ook terug. Er zijn animaties, fake players, emotes/pings en een XP bar bijgekomen. Daarentegen is er in het process van deze dingen in een build toevoegen een aantal dingen gebroken. Dit komt door een fout die is gemaakt in de Github waardoor een groot aantal scripts zijn gerevert naar een oude versie. Deze fout werd te laat ontdekt en hierdoor is er dus veel nog steeds disfunctioneel. 

Dit zijn de problemen de we tegenkwamen tijdens gameplay, en de userstories die ervan zijn gemaakt:

-	Melee hitboxes colliden niet altijd, zelfs als ze intersecten.
-	De mouse targeting werkt soms niet goed omdat de targeting raycast objecten kan raken die niet de vloer zijn
      - **US-31: As a player I want to always face my mouse cursor so that I can aim properly**
-	De scaling settings van de UI kloppen niet, dus de elementen staan soms niet op het scherm, of zijn te klein
-	De archer player schiet niet recht (komt door een verkeerde aanpassing in gebruik van de shootpoint)
       - **US-27: As a player I want my projectiles to shoot straight towards the position of my cursor so that I can be accurate with my shots**
-	Omdat de fake players niet altijd bij de speler blijven voelt het vaak niet als een co-op experience.
-	De camera positie en rotatie zorgen voor slecht overzicht. Er zitten soms objecten in de weg, en enemies onderaan het scherm zijn veel moeilijker te zien dan enemies verder boven.
      - **US-29: As a player I want to be clearly able to see everything happening around me so that I can react**
-	De fake players raken soms nogal verward, ze lopen tegen objecten aan en schieten op niets.
-	De game reset niet als de base 0 hp heeft.
      - **US-34: As the player, I want the scene to be reset after the main base HP has been lowered to 0 HP, so the player can continue playing**
-	Enemies, players en fake players kunnen uit de map vallen.
      - **US-35: As the player, I don't want to  fall off the map, which also includes the enemies falling off, or fake players falling off so it won't softlock the game**
-	Het is niet duidelijk wanneer de speler, base of enemies damage krijgen
-	Er is een rogue enemy in de scene actief voordat de speler spawnt, deze begint dus gelijk de base aan te vallen
-	Er is momenteel geen manier om tijdens runtime van class te veranderen.
      - **US-33: As the player, I want be able to change the player's class within the game, So I don't have to restart the game entirely**
-	Enemies duwen de speler weg, terwijl dit niet persé de bedoeling was
-	De player respawnt niet met full health
-	De projectiles van de speler en fake players gaan door muren en objecten
-	Niet elk deel van het kasteel heeft collider, of de colliders kloppen niet.
       - **US-28: As a developer I want the castle walls to have proper colliders so that the players cannot walk trough them**
-	Je kan de XP bar zelf sliden door erop te klikken, dit heeft geen effect op de XP value.
       - **US-30: As developer I want the experience bar UI to be uninteractable as it should only move up if the player gains experience and nothing else.**
-	De speler kan soms bovenop objecten lopen.
      - **US-32: As a developer I want the player to not be able to walk over objects as the player should always remain on the same Y level.**

## Reflectie door uit Sprints 1-3 Voor onze Team en samenwerking:

#### Wat ging er goed?:

- We waren kritisch tijdens de retrospectives.
- We waren zeer vriendelijk met elkaar.
- Goed kunnen lachen sloten niemand buiten.
- We konden elkaar redelijk snel vinden als er een vraag was.
- We gingen naar elkaar toe als we zagen dat iemand moeite had met iets.
- Goed kunnen discussieren. We deden niet kinderachtig over features die wel en niet wouden hebben
- We toonen begrip naar elkaar als iets niet lukte.

#### Wat kan er beter?:

- Er moet een dedicated scrum master zijn die deze taak ook echt doet.
- Iedereen moet zelf meer bijhouden wat er nog gedaan kan worden en deze dingen ook zelf oppakken .
- De verbeterpunten genoemd in retrospectives moeten beter opgevolgd worden.
- Meer elkaar moeten vragen over hoe we bepaalde dingen wouden hebben. Ook aan Artist.
- Tijden de stand up/downs meer over werk vertellen en laten zien wat we hebben gedaan zo dat iedereen meer up to date is met wat er is gebeurd.
- Vaker optijd komen.
- Beter werken met GIT. Altijd opletten wat je pushed en dat je altijd eerst pulled tijdens je een branch maakt.
- Niet vragen stellen dat al bekend zijn. We schrijven veel dus je antwoord zit waarschijnlijk ergens tussen de documenten.
- Er moet beter overzicht komen over het hele project in de vorm van een aparte planning.
- Niet meteen een taak overnemen waar iemand nog mee bezig is als ze niet weten hoe ze die taak moeten afmaken.
- Zorg dat je je trello kaarten up to date houdt
- Oke ik kan echt niks meer bedenken
