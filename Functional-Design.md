- [See Dirk's Functional Designs](#Functional-Designs-Made-by-Dirk-ten-Have)
- [See Byron's Functional Designs](#Functional-designs-made-by-Byron)


# Assignment

This project came from **Lynx Interactive**, a game company known for making social games that seek to connect people in unique ways. They asked us to make an online cooperative experience. They wanted this game to be **always-live** meaning players should be able to join an active server at any moment. They also wanted this game to connect people from all over the world, without language barriers forming. To this end they wanted the game to have no sort of verbal or text communication. Another core requirement was a sort of permanent, and persistent, progression. They wanted every minute of gameplay to offer some sort of reward for the player. Finally the game needed to load very quickly, so that dropping in feels smooth.

The client requested a proof-of-concept rather than an entirely finished product. For this reason some of the core pillars were not a hard requirement, specifically the Networking and the Load time.

# Core Gameplay

Top-down/Isometric horde survival game
In this game players need to defend a central base from waves of enemy hordes. Enemies continue to spawn in waves until the base is destroyed. The players need to keep defeating all the enemies until it becomes too difficult to keep up. If the base is destroyed the match will automatically reset after a short loss screen. 

### Player
When the player first joins the game they will be prompted with a class selection menu. The classes all have different weapons and skills/spells. After the player selects a class they will be spawned into the level. The player can move along the x/z axis using WASD and can look and aim in a 360 degree radius using the mouse. Attacks can be performed with left mouse button. The player can attack and move at the same time. The executed attack depends on the player's selected class, weapon and projectile type. There are melee and ranged weapon type attacks. Players can non-verbally communicate with each other trough emotes (social) and pings (tactical). If a player dies they will respawn after a short time.

### Enemies
Enemies will spawn at predetermined spawn points on the map and move towards the base, if a player gets close enough to them they will move to attack them instead. There will be several enemy types, some melee and some ranged. Ranged enemies are significantly less common, otherwise the game would become a total bullet hell. Only the weakest enemies will spawn in the early waves but as the game progresses stronger enemies will begin to spawn. Enemies use the same weapon system that players do.

### Weapons
We wanted a system that allowed us to quickly add more weapons for players and enemies to use. The weapons needed to be easy to put together and easy to apply to an attack script. The weapons also needed to be usable by both players and enemies alike. for the ranged weapon we also need to be able to change what projectile is fired and for melee weapons the hitbox needs to be adjustable.

### Shop
The unlocked weapons and projectiles/spells need to be bought in a shop during gameplay. The players start with no money on wave 1 and will gain money by killing enemies. When a player leaves or the game is lost and resets they will lose all bought items and money.

### Structures
Players can build structures such as ballistas in order to help them hold back the horde. These structures will need to be built on pre-determined locations on the map. These structures can also be destroyed by enemies that get too close.

# Features

## Player Functions

The player has to have the following features at its core:

- Movement:
The player needs to be able to move around using WASD, and turn around using the mouse. The player can only move on the X&Z Axis, they cannot go up or down. The player's speed should be ajustable. The player should always face the exact position of the mouse on the screen.

- Attacking:
The player should be able to attack using Left Click. The attack performed should be based on the weapon system, and can be either melee or ranged.

- Emoting:
We wanted to implement the universal communication core pillar using emotes that the players can perform in order to non-verbally communicate emotions and thoughts.

## Dynamic Player Spawning:
The player can spawn at any point which we desire. It will be flexible so it's adjustable to the map. 

## Universal Health
Health Features:

•	Healing

•	Setting max health

•	Death


The universal health script has 3 main functions:

1: Setting the max health for objects which use the Universal Health script. The objects can differentiate in health so its required that we can set the health value via the inspector.

2: The amount of healing an object which uses the Universal Health script receives can differentiate per object and changes according to the healing source.

3: When an object reaches 0 health, the Death function will be called which causes the object with 0 health to die and either destroy or respawn depending on if its and enemy/structure or a player/structure.

# Functional Designs Made by Dirk ten Have
---------------------------------------------------------------------------------------------------------------------------------------------------------

## Enemy Features (Older Version):

The enemy has 4 main things to follow, like:
- Targeting
- Movement
- Attacking
- Dying

![boom](https://github.com/DaanKikkert/PVB/assets/47526227/151d8e5e-360e-4385-9a1c-1469aea9697d)

**Targeting:**
The Enemy will target the nearest structure to attack, if the player is in range, despite the structure being the nearest target, the enemy will constantly follow the player and attack the player, because the player has the highest priority point to attack.

**Movement:**
The Enemy is able to walk towards the target to attack them, which can be either the players or a structure. If they target the player, they will stop for nothing to catch the player, if the enemy is going for a structure instead, it will target and go to the nearest structure to destroy it.

**Attacking:**
The enemy is able to attack the structure or player it's targeting, until the player or structure has 0 health which results in either killing the player or destroying the structure.

**Dying:**
The enemy is able to die after the health of the enemy reaches 0 after the player or the structure that is attacking the enemy has shot them with a gun/ranged weapon or attacked them with a sword.

## Health Bar:

![2024-05-2321-36-34-ezgif com-video-to-gif-converter](https://github.com/DaanKikkert/PVB/assets/47526227/ff229800-28f9-4e6a-a605-3fc76d542758)

The health bar is a part of the Universal Health, because it shows how much health the Main Building/Enemies/Player/Structures still have. If the health bar reaches 0. The one with the health bar dies. 

## Structure Placement

When the player comes upon an place that isn't occupied and on an placeholder in the map, the player gains the chance to place an structure there to defend the main base against the enemies that try to attack the main base.

![Lmao](https://github.com/DaanKikkert/PVB/assets/47526227/a1bec06a-38ad-4d4b-893d-e77fbdb19c51)

If the player is upon the placeholder site where they can build, they can open the shop menu, by pressing E, they have an list with structures they can choose to place. 

![Shop](https://github.com/DaanKikkert/PVB/assets/47526227/2bb08197-12f9-4d9f-a464-d8e34d1cd50c)

## Structure Behaviour

After the structure is spawned in, the structure will target the nearest enemy and shoot at it until it's dead. 

![StructureShoots](https://github.com/DaanKikkert/PVB/assets/47526227/8e6526a4-fdc6-4005-ba3a-cfccef3c8087)

The structure will constantly look for an target to kill. If the enemy is in range of the structure, the structure will shoot towards the enemy, until the enemy is killed, it will only focus on one enemy, so if an second enemy would enter it's radius, the enemy would be safe for at the moment. Until the enemy is out of range or killed by the structure.

## Player Animations:

![2024-05-2321-59-19-ezgif com-video-to-gif-converter](https://github.com/DaanKikkert/PVB/assets/47526227/ee2b7004-c55f-4b71-866f-221fd01a3b63)

The player animations play off after the player begins to move or attack with their respective weapon of class.
Like for the archer, the archer picks first an arrow up and shoots it from his bow, while for the knight, it has an animation where the player just swings his sword to attack their enemies. 

## Experience bar (Samen gemaakt met Guido):

![2024-05-2322-13-08-ezgif com-video-to-gif-converter](https://github.com/DaanKikkert/PVB/assets/47526227/d5da4ade-8ccd-4534-8ab4-f3d8194da7c3)

Zoals deze functie al zegt, dit geeft aan hoeveel experience de speler heeft gekregen door uit hun speeltijd in de game. Als de speler een enemy dood maakt, krijgt de speler experience, simpel als dat. De waarde wordt ook geupdated met hoeveel experience je hebt verdient, de speler kan ook een hoger level daarmee krijgen waardoor ze bijvoorbeeld sterker worden. De hoger de spelers level wordt, de hoger de maximale value voor de volgende level wordt, zodat er tenminste een idee is voor progressie.

# Functional designs made by Byron
## Classes system
As stated earlier when joining the game the player must make a choice which class he wants to play as. Each class has its strength and weaknesses which each class has a different type of playstyle. Classes will have different weapons depending on their type, ranged or close range for example. Classes have a progression aspect to them each level will give their stats a little boost aswell as unlock new weapons.
![Classes](https://github.com/DaanKikkert/PVB/assets/70703520/a26cbf66-ca05-42ec-8169-5810557260ee)

As you can see in this visualsheet the player selects the knight class. Its a close range fighter with high defense and the player is level 10 so he has some experience playing with this class when he loads he'll have the same base stats as a level 10 knight. The other classes also have their speciality written the wizard has long range and high damage with the player level being level 7. The archer class is also range with medium defense and the player level is 15. 

## Ping System
When pressing a button you will place down a "ping" that is an object with a picture that will tell the other people that you need somethingg such as a warning sign to other players that the castle is under attack or that the you need healing. Also since we dont have any other players we can make the fake players walk towards the ping
see the gif below for a preview of the ping menu. 

![PingShowcase](https://github.com/DaanKikkert/PVB/assets/70703520/35d197a7-124f-4cb6-b5e4-fd243e373f78)

## Fake player
The fake player walks around the mapin a random direction after a set amount of seconds he’ll pick another direction. This will loop the entire time untill an enemy is within range or the player has pinged. If Enemy is within its range the fake player will look at it and shoot the enemy. It will also walk a diffrent direction the enemy is coming from. This will give the fake player a longer lifetime as he manages to perfectly walk away however due to the enemy being faster than the players he will eventually get caught if there is no support. The real player can ping the fake player to come over for whatever reason they desire. All the fake players immediately ignore everything come to that pinged location as fast as they can. This gives the real player the sense of communication between his teammates. 
 
Another feature the fake players can do is responding to emotes of the real player. The real player can emote with certain keybinds. The fake players will repond with the same emote to make the player feel as if they are talking to eachother. The client wanted communication within the game so this was the best solution for his desire. 


### This is an little visualization of the fake players interaction with the pings 

![Screenshot 2024-05-24 172617](https://github.com/DaanKikkert/PVB/assets/70703520/babccb0e-7f4b-4cc0-998e-7b1acf30283c)

The yellow exclamation point is an ping all the black dots are fake players which immediatly get a path to the ping. It will take the shortest path there no matter where they are.

## Reworked Emotes
A required core pillar is universal communication so we decied to fix this with emotes. Press an key and an emote will appear over your head. To make it feel like your actually talking to someone cause we didn't manage to implement multi-player an clever idea was to make the fake players respond with an emote. For now they will respond with the same emote.

## Player turning
I used an “Raycast” which shoots a line from my mouse to the floor. That position ill use and subtract it with the players current position to get the offset / direction. Then I set that direction on the players forward axis and it will turn to the specific position your mouse was hovering over.

## A visual representation
![image](https://github.com/DaanKikkert/PVB/assets/70703520/e329313f-be7e-4b8d-b858-0c8c1d1a0246)

## Enemy wave spawning
At a determined distance of the base in each direction there will be enemies spawned. Then on each spawner location there will be an area where the enemies are allowed to spawn. In that area the enemies will be generated either randomly or strictly in a row depending on what we the developers want. The spawners will have access to all the enemies and with logic it'll spawn which enemy for which wave. After every enemy has been killed a new wave will occur. In the new wave there will be more enemies and the enemies themselves will have some extra health

![Spawn](https://github.com/DaanKikkert/PVB/assets/70703520/467b2db5-4ed4-4d2a-a8fa-cc7aedf1fde2)


In this visual sheet you can see the zones and the base(The distance between them and the zone size are not on the same scale as the image). In the green zones/the spawn zones the zombies are allowed to spawn in that region they are allowed to pick any range which is inside of the zone or every enemies will spawn in a row and drop down every collumn. They player isn't allowed to go inside of the enemy spawn zones.

Universal Health system

 

1. Variabelen
maximaleGezondheid: Dit is de maximale hoeveelheid gezondheid die een object kan
hebben.
bijGezondheidVerandering`: Een Unity-event dat wordt geactiveerd telkens wanneer de gezondheid van het object verandert.


bijOverlijden:
Een Unity-event dat wordt geactiveerd wanneer het object sterft (wanneer de gezondheid nul bereikt).
isvolledigeGezondheid: Een booleaanse waarde die bijhoudt of het object zijn maximale gezondheid heeft.
huidigeGezondheid: De huidige hoeveelheid gezondheid die het object heeft.
heeftSchadeGehad en huidige Transform 
Deze worden in deze code niet gebruikt, maar kunnen eventueel later worden uitgebreid voor extra functionaliteit.


2. Functies
KrijgMaximaleGezondheid Geeft de maximale hoeveelheid gezondheid van het object
terug.
StelMaximaleGezondheidIn
 Stelt de maximale gezondheid van het object in.
KrijgHuidigeGezondheid
 Geeft de huidige hoeveelheid gezondheid van het object terug.
StelHuidigeGezondheidIn
Stelt de huidige gezondheid van het object in en activeert het bijGezondheidVerandering event.
Awake
Een Unity-functie die wordt aangeroepen wanneer het object wordt aangemaakt. Hierin wordt de huidige gezondheid ingesteld op de maximale gezondheid.
NeemSchade
Vermindert de huidige gezondheid met een bepaalde hoeveelheid schade en activeert het bijGezondheidVerandering` event. Als de gezondheid nul of minder wordt, wordt de `Overlijden` functie aangeroepen.
GeneesGezondheid: Verhoogt de huidige gezondheid met een bepaalde hoeveelheid genezing en activeert het `bijGezondheidVerandering` event. Als de huidige gezondheid de maximale gezondheid bereikt of overschrijdt, wordt deze ingesteld op de maximale gezondheid en `isVolledigeGezondheid wordt `true`, anders wordt deze `false`.
Overlijden Activeert het bijoverlijden event, wat aangeeft dat het object is gestorven.


Ping System

Deze code zorgt ervoor dat spelers in een spel specifieke locaties op de kaart kunnen markeren, vergelijkbaar met hoe je in sommige spellen een markering kunt plaatsen om je teamgenoten iets te laten zien. Hier is een eenvoudige uitleg van wat de speler ervaart:

Wat Gebeurt Er in het Spel:

1. Ping Activeren:
Druk op de 'E' toets
Wanneer je op de 'E' toets drukt, verschijnt er een klein menu op je scherm. Dit menu wordt gebruikt om een markering (ping) op de kaart te plaatsen.

2. Ping Plaatsen
Selecteer een Type Ping
Terwijl het menu zichtbaar is, kun je een type ping kiezen (bijvoorbeeld een waarschuwing of een richtpunt). De ping wordt dan geplaatst op de locatie waar je muis op de kaart stond toen je op 'E' drukte.

3. Ping Op Locatie
Nauwkeurige Plaatsing
De plek waar je muis op de kaart stond wordt geregistreerd, zodat de ping precies op die locatie verschijnt.

4. Ping Verwijderen
Tijdslimiet
De ping blijft een bepaalde tijd zichtbaar (bijvoorbeeld 5 seconden) en verdwijnt daarna vanzelf.

Hoe Gebruik Je Het:

1. Menu Openen
Druk op de 'E' toets om een menu te openen op de plek waar je muis is. Dit menu laat je kiezen welk type ping je wilt plaatsen.


2. Ping Kiezen en Plaatsen:
Terwijl het menu open is, selecteer je het gewenste type ping. De ping verschijnt dan direct op de plek waar je muis was toen je het menu opende.

3. Automatische Verwijdering:
De ping blijft gedurende een ingestelde tijd op de kaart zichtbaar en verdwijnt dan automatisch.
 Je
hoeft niets te doen om het te verwijderen.

Voorbeeldsituatie:
Stel je voor dat je in een teamspel bent en je ziet een vijand op een bepaalde plek. Je kunt op 'E' drukken om het pingmenu te openen, een waarschuwing ping kiezen, en de ping verschijnt op de plek waar je de vijand zag. Je teamgenoten zien deze ping en weten precies waar ze moeten kijken.
Dit systeem helpt je om snel en effectief te communiceren met je team zonder te typen of te praten, gewoon door pings op belangrijke plekken te plaatsen.

Experience System

Deze code zorgt ervoor dat spelers in een Unity-game ervaringspunten kunnen verdienen en hun voortgang kunnen zien. Stel je voor dat je een personage bestuurt in een avonturenspel. Telkens wanneer je uitdagingen overwint of taken voltooit, verdien je ervaringspunten. Deze punten helpen je om sterker te worden en hogere niveaus te bereiken.

De code doet het volgende:

Ervaring bijhouden
Het houdt bij hoeveel ervaringspunten je hebt verdiend terwijl je speelt.

Niveau bijhouden
Het houdt ook je huidige niveau bij, dat stijgt naarmate je meer ervaring opdoet.



UI-weergave
Het toont deze informatie aan de speler via een tekstveld dat je niveau laat zien, een ander tekstveld dat je huidige ervaring en het maximale ervaringsniveau laat zien, en een schuifregelaar die je voortgang visueel weergeeft.

Level Up
Telkens wanneer je genoeg ervaringspunten verdient om een nieuw niveau te bereiken, zal je niveau stijgen en zal de game je vertellen dat je sterker bent geworden.

Kort gezegd, het is een belangrijk onderdeel van de RPG (Role-Playing Game) ervaring in de game, omdat het laat zien hoe je personage groeit en sterker wordt naarmate je het spel speelt.

## minimap weergave

De minimap biedt de speler de mogelijkheid om in en uit te zoomen op een kleine kaart van de spelwereld voor beter overzicht en detailweergave.

Inzoomen op de Minimap
De speler drukt op de `=` toets op het toetsenbord.
De minimap toont een groter gebied van de spelwereld, waardoor de speler meer van de omgeving kan zien.
Het zoomniveau kan niet groter worden dan een vooraf ingesteld maximum value.

Uitzoomen op de Minimap
De speler drukt op de `-` toets op het toetsenbord.
De minimap toont een kleiner, gedetailleerder gebied van de spelwereld.
Het zoomniveau kan niet kleiner worden dan een vooraf ingesteld minimum value.

Camera: 
De minimap wordt weergegeven via een aparte camera in het spel die anders is dan de speler camera
Zoominstellingen
`maxZoomSize`: Maximale grootte van de minimapweergave.
`minZoomSize`: Minimale grootte van de minimapweergave.
`zoomSizeAdjustAmount`: De hoeveelheid waarmee de zoom verandert bij elke toetsaanslag.

De speler gebruikt de toetsen `=` en `-` om snel de schaal van de minimap aan te passen voor een beter speloverzicht.

Dit ontwerp zorgt ervoor dat spelers gemakkelijk kunnen wisselen tussen een breed overzicht en gedetailleerde weergave van de spelomgeving, wat hun navigatie en strategische planning verbetert.


## Healthbar functie

HealthbarPlayer: 
Centrale controller voor de gezondheidsbalk en tekstweergave.
UniversalHealth: 
Houdt de huidige en maximale gezondheid bij.
Slider: 
Visuele gezondheidsbalk.
Text: 
Tekstuele weergave van de gezondheid.

Initialisatie (Awake)
   - Haalt de maximale gezondheid op van `UniversalHealth`.
   - Stelt de gezondheidsbalk in op deze current waarde.
   - Toont de maximale gezondheid als tekst (bijv. "100/100 HP").

ShowsHealth:
Haalt de huidige gezondheid op.
Werkt de balk en tekst bij met de actuele gezondheid (bijv. "75/100 HP").

Veranderen Gezondheidswaarde (ChangeHealthValue)
Werkt alleen de balk bij met de huidige gezondheidswaarde.

Dit ontwerp zorgt voor een duidelijke en accurate weergave van de gezondheid van de speler in het spel.


## DamageNotifier Player

Stel je voor dat je een personage speelt in een videospel. Soms kan je personage schade oplopen van vijanden of andere gevaren in het spel. De `PlayerDamageNotifier` is als een soort waarschuwingsmechanisme dat jou laat weten wanneer je personage geraakt is en damage heeft opgelopen.
Schade-tekst: 
Dit is een deel van het scherm dat laat zien hoeveel schade je personage heeft opgelopen. Bijvoorbeeld, het kan zeggen "5" als je 5 damage hebt opgelopen.
Bloedspetters: 
Dit is een afbeelding die op het scherm verschijnt om aan te geven dat je personage geraakt is. Het ziet eruit als spetters bloed die tijdelijk verschijnen en dan verdwijnen.
Vertraging: 
Het duurt een korte tijd voordat de damage verschijnt en weer verdwijnt. Dit is zodat het niet te snel op en neer gaat en je kan concentreren op het spel.

Hoe het werkt:
Stel je voor dat je personage wordt geraakt door een vijand. Op dat moment vertelt het spel aan de `PlayerDamageNotifier` om de damage te laten zien.
De damage verschijnt dan op het scherm, met de damage -tekst en de bloedspetters.
Na een korte tijd verdwijnt de damage indicator weer, zodat het niet in de weg zit van het spel.

Kort gezegd, de `PlayerDamageNotifier` is als een alarm dat afgaat wanneer je personage geraakt wordt, zodat je weet dat je voorzichtig moet zijn en je gezondheid moet controleren.


## DamageNotifier Castle

De Castle Damage Notifier is als een waarschuwing die spelers informeert wanneer hun kasteel damage krijgt in een spel. Het is er om spelers op de hoogte te houden van wat er met hun kasteel gebeurt tijdens het spelen.

Stel je voor dat je een spel speelt waarin je een kasteel moet verdedigen.
Wanneer jouw kasteel wordt geraakt door iets (zoals een vijandelijke aanval), stuurt het spel een signaal.
Dit signaal activeert de Castle Damage Notifier.
De notifier toont snel een bericht op het scherm, waarin staat dat jouw kasteel damage heeft opgelopen.
Na een korte tijd verdwijnt het bericht weer, zodat het je scherm niet overbelast.

Er is een klein programma (denk aan een klein vriendje) dat dit meldingsysteem beheert.
Dit programma houdt bij of de melding op dat moment wordt weergegeven of niet.
Wanneer het een signaal ontvangt dat je kasteel schade heeft opgelopen, controleert het of het al een melding weergeeft.
Als er nog geen melding wordt weergegeven, toont het snel het bericht op het scherm.
Daarna wacht het even voordat het het bericht weer verbergt.
Het zorgt ervoor dat het bericht niet herhaaldelijk wordt weergegeven, alleen wanneer dat nodig is.

Deze notifier helpt je op de hoogte te blijven van wat er in het spel gebeurt.
Als jouw kasteel steeds wordt geraakt, maar je weet het niet, kun je het spel verliezen zonder te begrijpen waarom.
Met de notifier zie je wanneer je kasteel in gevaar is en kun je actie ondernemen om het te verdedigen.


