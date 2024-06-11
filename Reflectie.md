## Reflectie game state 29-05-2024

De current build is op een aantal manieren een stap vooruit maar ook terug vanaf de vorige sprint. Er zijn animaties, fake players, emotes/pings en een XP bar bijgekomen. Daarentegen is er in het process van deze dingen in een build toevoegen een aantal dingen gebroken. Dit komt door een fout die is gemaakt in de Github waardoor een groot aantal scripts zijn gerevert naar een oude versie. Deze fout werd te laat ontdekt en hierdoor is er dus veel nog steeds disfunctioneel.

Omdat veel functies in de game niet werken is de game dus ook niet erg leuk om te spelen. Daarnaast is er weinig gevoel van samenwerking en connectie, het wegvallen van de networking was een groot gemist punt. Ook zijn er een aantal features al vrijwel gebruiksklaar die dankzij tijdsnood niet geïmplementeerd zijn.

De core van de game is eigenlijk dus niet functioneel, en de extra features die onze game leuker zouden maken zijn niet geïmplementeerd. Ook zijn er veel bugs en andere issues die er voor zorgen dat de game niet erg speelbaar is. Toch is er een redelijk goede basis die, met redelijk wat refinement, voor een leuke game zou kunnen zorgen die aan alle core pillars van de opdrachtgever zou voldoen.

We hebben aan de hand van testing een lijst gemaakt met nodige changes, en deze lijst zal samen met de usertest results leiden tot een nieuwe set aan userstories.

Dit zijn de problemen de we tegenkwamen tijdens gameplay, en de userstories die ervan zijn gemaakt:

-	Melee hitboxes colliden niet altijd, zelfs als ze intersecten.
      - **US-41: As a developer I want the melee attacks to deal damage everytime so that the gameplay stays consistent.**
-	De mouse targeting werkt soms niet goed omdat de targeting raycast objecten kan raken die niet de vloer zijn
      - **US-31: As a player I want to always face my mouse cursor so that I can aim properly**
-	De scaling settings van de UI kloppen niet, dus de elementen staan soms niet op het scherm, of zijn te klein
      - **This has been fixed almost instantly since it only required marking a few checkboxes**
-	De archer player schiet niet recht (komt door een verkeerde aanpassing in gebruik van de shootpoint)
       - **US-27: As a player I want my projectiles to shoot straight towards the position of my cursor so that I can be accurate with my shots**
-	Omdat de fake players niet altijd bij de speler blijven voelt het vaak niet als een co-op experience.
       - **US-42: As a developer I want the mockup players to have better behaviour to make them feel more like actual players and to make them feel more cooperative.**
-	De camera positie en rotatie zorgen voor slecht overzicht. Er zitten soms objecten in de weg, en enemies onderaan het scherm zijn veel moeilijker te zien dan enemies verder boven.
      - **US-29: As a player I want to be clearly able to see everything happening around me so that I can react appropriately**
-	De fake players raken soms nogal verward, ze lopen tegen objecten aan en schieten op niets.
      - **US-42: As a developer I want the mockup players to have better behaviour to make them feel more like actual players and to make them feel more cooperative**
-	De game reset niet als de base 0 hp heeft.
      - **US-34: As the player, I want the scene to be reset after the main base HP has been lowered to 0 HP, so the player can continue playing**
-	Enemies, players en fake players kunnen uit de map vallen.
      - **US-35: As the player, I don't want to  fall off the map, which also includes the enemies falling off, or fake players falling off so it won't softlock the game**
-	Het is niet duidelijk wanneer de speler of de base damage krijgen.
      - **US-37: As the player I want to know when I or the base takes damage via flashes or any other indicator so I wont die or lose without knowing**
-	Er is een rogue enemy in de scene actief voordat de speler spawnt, deze begint dus gelijk de base aan te vallen
      - **This enemy has been eradicated**
-	Er is momenteel geen manier om tijdens runtime van class te veranderen.
      - **US-33: As the player, I want be able to change the player's class within the game, So I don't have to restart the game entirely**
-	Enemies duwen de speler weg, terwijl dit niet persé de bedoeling was
      - **US-50: As a player I don't want to be pushed around by the enemies so that I have more control over my movement**
-	De player respawnt niet met full health
      - **US-48: As a player when I die I want to respawn with full health so that I won't get 1 shot when I want to continue playing.**
-	De projectiles van de speler en fake players gaan door muren en objecten.
      - **US-49: As a developer I want the projectiles to be destroyed when they collide with anything so that the gameplay feels more fair.**
-	Niet elk deel van het kasteel heeft collider, of de colliders kloppen niet.
       - **US-28: As a developer I want the castle walls to have proper colliders so that the players cannot walk trough them**
-	Je kan de XP bar zelf sliden door erop te klikken, dit heeft geen effect op de XP value.
       - **US-30: As developer I want the experience bar UI to be uninteractable as it should only move up if the player gains experience and nothing else.**
-	De speler kan soms bovenop objecten lopen.
      - **US-32: As a developer I want the player to not be able to walk over objects as the player should always remain on the same Y level.**

## Reflectie proces & samenwerking 1-3:

### Wat ging er goed?:
- Git ging goed tot laatste week vanwege het niet pull development.
- We gaven goed kritiek op elkaars werk.
- Wij konden goed met elkaar overweg
- Wij wisten wat wij eruit konden houden en wat niet.
- Trello board was goed onderhouden
- Code conventies waren redelijk goed aangehouden.
- Folder structuur werd aan gedacht
- Wij gingen naar elkaar toe als iemand het moeilijk had met een feature.
- We hadden goed gedocumenteerd over de mechanics die waren gemaakt
- Pull requests waren goed bekeken en goed bij elkaar gezet naar Develop
- Duidelijke regels over lunch tijd
- Daily Stand up was goed behandeld
- Goed kunnen discussieren. We deden niet kinderachtig over features die wel en niet wouden hebben
- Concepten bedenken ging best snel en vloeiend.
- Presentaties waren goed ge-optimalizeerd
- Plannen voor de volgende sprints gingen goed
- Wij werkten met een actieve tempo

## Wat kan er beter?:
- We moeten proberen om de concentratie te houden
- Er moet een dedicated scrum master zijn die deze taak ook echt doet
- Tijd proberen te maken om de code te optimalizeren
- Minder onnodige vragen stellen.
- We hadden onze features vaker moeten testen.
- Iedereen moet zelf meer bijhouden wat er nog gedaan kan worden en deze dingen ook zelf oppakken
- Daily Stand up/Stand downs had meer breder moeten zijn en in stand downs hadden we moeten laten zien wat wij hadden gedaan.
- In overleg met de artists gaan zodat we weten hoe hun visueels wilden hebben.
- Alloewel ging goed met het volgen van conventies, het kon beter.
- Discord Schoon houden
- Wij hadden meer de whiteboard moeten gebruiken en meer overzichtelijker moeten maken
- We hadden duidelijkere deadlines moeten opzetten voor niet alleen todo's en userstories maar ook het project in general.
- Git altijd laten pullen via Develop Branch als je een nieuwe branch gaat maken
- Zelf op letten op kaarten via Trello, ga niet meteen proberen om iemands trello kaarten over te nemen waar iemand bezig op is.
- Kom vaker op tijd, meeste mensen komen niet op tijd opdagen, waardoor het best vervelend is voor andere teamleden.
- We hadden eerder user tests moeten doen.
- Daily stand up moest wel nog meer besproken worden.

## Hoe gaan we verbeteren?:

### Voor de daily stand up/downs gaan we laten zien wat we hebben gedaan of nog gaan doen zodat het hele team weet waar we zijn op dit moment.
-  Hoe gaan we dit bereiken:
We wijzen nog een keer een scrum master aan, en deze zal ook echt zijn rol moeten vullen. Als de scrum master belangrijke taken laat liggen en iemand heeft het door, herinner ze er aan totdat de scrum master het niet meer vergeet. Deze scrum master zal tijdens de stand-ups/downs doorvragen tot er echt een duidelijk beeld is van wat iemand gaat doen.

### Laat pull requests altijd peer reviewen, en pull altijd eerst naar develop voordat je iets naar een andere branch pulled.
- Hoe gaan we dit bereiken:
Pull requests peer reviewen is geforceerd als je naar develop wilt mergen. Mergen van branch naar branch moet gewoon niet gedaan worden. Deze les ik waarschijnlijk wel geleerd nadat het voor erg veel problemen heeft gezorgd

### Tijdens de daily stand up/down gaan we kijken naar de trello cards en die aanpassen indien nodig en voor het overneem probleem gaan de gene die het wil overnemen en de origine toegewezen persoon een gesprek hebben.
-  Hoe gaan we dit bereiken:
Deadlines zetten op de trello cards zodat mails naar je account worden gestuurd en ook de scrum master die hierbij ook oplet. We zullen tijdens de daily standup de trello openhouden en opnoemen aan welke to-dos wij gaan werken, in plaats van alleen de feature opnoemen.

### Probeer om altijd op tijd te komen op school, zodat wij dan tenminste goed kunnen beginnen.
- Hoe gaan we dit bereiken:
Probeer om eerder naar school toe te komen, dus neem bijvoorbeeld een eerdere trein, of wordt eerder wakker, als je langer wilt slapen, dan zou het beste zijn om dan ook eerder naar bed toe te gaan. Als er iemand niet op tijd is zal diegene bij de stand-up als afwezig worden genoteerd.

### Elkaar motiveren  om te werken zodat we kunnen concentratie houden
-  Hoe gaan we dit bereiken:
Als de groep opvalt dat iemand niet werkt vanaf een bepaalde tijd wordt dit tijdens de stand-down genoteerd. Dit zal waarschijnlijk leiden tot meer motivatie aangezien er anders een patroon zal verschijnen.

### We moeten de code optimalizeren en verbeteren met gebruik van Unity profiler en ook daar de tijd voor maken
-  Hoe gaan we dit bereiken:
Byron's laptop is de zwakste en dus gaan we zijn laptop gebruiken om te zien hoe het spel speelt op lower end laptops. Geen onnodige features schrijven en een direct werken aan wat we willen doen en waar we willen zijn.

### Geen onnodige vragen meer stellen terwijl ze all gedocumenteerd zijn
-  Hoe gaan we dit bereiken:
Lees de git wiki of de discord daar gaat waarschijnlijk alle antwoorden staan en zo niet dat schrijf je het maar op en stel je het wanneer de vraag kan gesteld worden. Als iets belangrijks niet op de Git Wiki staat, geef het pas aan. Dan kan het toegevoegd worden.

### Scrum master aan wijzen
-  Hoe gaan we dit bereiken:
We gaan een meeting houden en zorgen dat iemand de taak van scrum master op zich neemt. Hij gaat veel verantwoordelijk hebben. De rest gaat zorgen dat hij nog aan zijn eigen taken kan werken. De scrum master houdt vooral de trello bij om te zien of alles wordt bijgehouden en of de progressie soepel verloopt.

### Aan het einde van week een nieuwe build maken
-  Hoe gaan we dit bereiken:
Elke week aan het einde van de week gaan we een nieuwe build maken. Maakt niet uit of er bugs of fouten in de build zitten, hij wordt gewoon gemaakt om zodat iedereen het kan testen. Deze build wordt ook door iedereen gespeeld zodat er voor iedereen duidelijk is waar het project staat. Dit word geforceed door de scrum master.

### We gaan usertests op tijd in plannen en gewoon uitvoeren op de geplande datum
- Hoe gaan we dit bereiken:
Omdat we elke week een build gaan maken zal er altijd een redelijk up-to-date build zijn om te gebruiken. We zullen in de sprint planning dus altijd dagen inplannen voor usertests, en deze ook echt op deze dag uitvoeren, onafhankelijk van de status van de game.

### We gaan de whiteboard gebruiken voor nuttige info en om datums bij tehouden
-  Hoe gaan we dit bereiken:
We gaan tijdens gesprekken/meetings deadlines, datums en handige informantie opschrijven op het whiteboard. Belangrijke info op het whiteboard moet digitaal genoteerd of gefotografeerd worden voordat het wordt verwijderd. Als er een foto wordt gemaakt moet dis alsnog digitaal genoteerd worden.

### We gaan naast Trello ook een planning bijhouden voor grote deadlines en afspraken voor het gehele project
-  Hoe gaan we dit bereiken:
We zullen in een extern programma een calender planning bijhouden waar alle belangrijke datums in staan, dit zijn dingen zoals de dagen die we inplannen voor usertests en de sprint reviews.

### De sprints kleiner inplannen zodat er tijd is voor polish
- Hoe gaan we dit bereiken:
We zullen minder Userstories per sprint inplannen, en vooral minder nieuwe features. Onze game heeft nu veel issues die niet gefixt worden omdat mensen al met andere userstories bezig zijn. Als we kleiner inplannen en er later achterkomen dat we meer tijd hebben is dat een beter probleem om te hebben dan andersom.

### Zelf bijhouden wat er te doen is
- Hoe gaan we dit bereiken:
Als je klaar bent met werk en niet direct weet wat je kan doen, check de trello voor taken. Als de trello geen taken meer heeft, denk na over wat er misschien nog gedaan kan worden dat we niet hebben ingeplant, bijvoorbeeld polish of optimalizatie. Als er geen taken openstaan en je kan niets bedenken, geef het aan, dan kunnen we het bespreken als dat nodig is.

### 

# Project reflectie samenvatting op 03/06/2024
We hebben samen gezeten en goed en lang nagedacht over hoe we samen hebben gewerkt. We hebben veel gesproken en nu dat we terug kijken zouden we veel dingen anders doen maar ook een goed deel dat we goed hebben gedaan. We konden goed zien wat beter kon en we begrijpen elkaar nu beter waarom we met sommige dingen moeite hadden en hoe we het kunnnen verbeteren voor later.




 