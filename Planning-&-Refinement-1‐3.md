# Planning Sprint 1: 
---------------------------------------------------------------
Sprint 1 staat in het thema van core gameplay. We willen graag een basis hebben voor de game om op verder te bouwen.

De volgende features zullen deze sprint gedeveloped worden:

- Basic WASD player movement
- Mouse to world postion turning
- Health script adjustable for any object needing an health script
- Enemies
- Wave spawner
- Basic attack system adjustable for anything which needs to attack

# Planning Sprint 2: 
---------------------------------------------------------------
Deze sprint wordt gebruikt voor het implementeren van de core pillars. Deze core pillars zijn naast de pure core gameplay de belangrijkste elementen van de game. We hebben voor elke core pillar een feature bedacht.

**Always live:**
-	Voor deze pillar zouden we graag networking willen toevoegen, maar onderzoek loopt niet soepel. Als alternatief hebben we het idee om fake AI players toe te voegen.

**Cooperative gameplay:**
-	Ons core game concept zorgt in theorie al voor cooperative gameplay.

**Universal communication:**
-	We hebben bedacht om Ping en Emotes toe te voegen voor communicatie. Emotes zijn de meer sociale/leuke communicatie, en pings meer tactisch/serieus.

**Online persistence:**
-	We wilden weapon unlocks hebben voor de speler doormiddel van het spelen van de game.

**Instant gaming:**
-	We zullen bij het maken van assets simpelweg moeten letten op performance.

Ook gaan we deze sprint de gameplay loop afronden en een aantal features aanscherpen.

**De volgende features zullen deze sprint gedeveloped worden:**
- Class manager 
- Props
- Shop
- Game reset
- Re made enemies
- Animations
- Enemy models imported
- Castle model imported
- Player model imported
- Bug fixes
- Emotes
- Fake Player
- Build for the game

# Sprint refinement Sprint 2:
**-US-01: As a player I want to be able to move so I can go to important locations**\
The player movement is fully functional and implemented in the development branch and is therefore complete

**-US-02: As a player I want enemies that come for me so I have something that threatens me**\
The enemy script is functional and implemented in development and is therefore complete

**US-03: As a player I want to play the game online so I can play with my friends and have more fun in the game.**\
The networking is being researched. We already expected this userstory to last more than one sprint as all of us had little experience with networking.

**US-04: As a player I want to be able to attack so I can defeat the enemies.**\
The player has a simple attack system that is able to damage the enemies. This has been implemented into development and is therefore done.

**US-05: As a player I want to be able to use different weapons with different ammunition types so I can have some gameplay variety.**\
The system itself is completed, however it still needs to be implemented into the develop branch and is therefore barely unfinished.

**US-06: As a player I want a base to defend from enemies so that I can lose the game**\
  The base uses the universal health script and can be destroyed which resets the game. However the reset script has not been implemented into develop and the feature is therefore not complete.

**US-07: As a player I want the enemies to spawn in scaling waves so that the game gets more challenging**\
There is a system to spawn waves of enemies, however it doesn’t yet spawn waves when the previous wave is completed. Therefore the feature is not finished.

**US-19: As a developer I want a generic health script which I can apply to any item so I can use it on anything which has health**\
The health script is done and has been implemented into development and the feature is complete.


# Planning Sprint 3: 
---------------------------------------------------------------
Sprint planning sprint 3

Dit sprint gaat vrijwel puur om het afronden, integraten en refinen van de features die al bestaan. We zullen niet starten met het maken van nieuwe features.
Het snel hebben van een betere build en deze (user)testen gaat erg belangrijk zijn deze sprint. Vanuit deze tests moeten duidelijke test result logs gemaakt worden vanuit waar we nieuwe bugfix todo’s moeten gaan maken.
We hebben besloten om networking te laten liggen en in plaats daarvan AI players toe te voegen. Omdat het onderzoek naar networking niet soepel verliep zouden we nu elk script om moeten bouwen naar een network object, en dat leek ons niet realistisch.

**Features die nog afgerond moeten worden:**
-	Ping system 

Het ping system moet andere visuals krijgen per ping
-	Experience system

De player moet nog experience krijgen als enemies worden verslagen
-	AI players

De AI players moeten nog attacken

**Features die nog geintegrate moeten worden:**
-	Ping system
-	Emote system

Deze features zijn beide ready for integration.

**Known bugs om te fixen:**
-	Als de enemy/speler doodgaat tijdens een melee attack crasht de game
-	De enemy hit soms het kasteel niet

**Punten voor optimalisatie:**
-	Enemy targeting system moet geoptimaliseerd worden aangezien er veel spawnen.

**Verdere potentielë bugfixes en optimalisatie zal moeten blijken uit testing.**

## Sprint refinement sprint 3:
**-	US-10: As a player I want to gain experience for my classes so that I have a sense of progression**\
This mechanic is required to fufill one of the core pillars. And therefore we must continue to work on it.

**-	US-11: As player I want to be able to use emotes to interact with other players so that I can make meaningful connections**\
This mechanic too is a requirement for one of the core pillars of the game and therefore must be finished.

**-	US-12: As a player I want to be able to build structures to help defend my base more easily**\
This is an extra feature. It is close to finished but will go back into the product backlog, and is unlikely to be finished.

**-	US-14: As a player, I want to a shop in order to build buildings or buy weapons**\
While this feature was originally part of our core design, it is also not necessarily a requirement for the game to be shippable. There it has been put back into the product backlog but will likely not be finished.

**-	US-17: As a player I want the enemies to drop currency so that I can buy items**\
As the shop will no longer be worked on in sprint 3, this is also no longer necessary.

# Planning sprint 4:

Deze sprint gaat gebruikt worden om de onderdelen van ons examen die we onvoldoende hebben te verbeteren. 

Dit zijn (als team) de volgende onderdelen:

- Kerntaak 1: Werkproces 4: Test Software
Beoordeling: Team: O
Wie: Daan, Byron, Dirk & Guido.
Een nieuwe usertest met minimaal 2x verschillende personen in de doelgroep.
Dit wordt gefilmd
De vragen worden vooraf opgeschreven.
Er wordt een samenvatting uit opschrijven en daaruit komen minimaal 3 nieuwe User Stories voor deze sprint. 3 user stories als groep.

- Kerntaak 1: Werkproces 5: Doet verbetervoorstellen voor de software
Beoordeling: Team: O
Wie: Daan, Byron, Dirk & Guido.
Er komt een reflectie door het hele team op de huidige versie van de game die jullie nu hebben. Deze bevat: verbeterpunten, goede punten. Dit is dezelfde reflectie als in 2.3.
Hier komen nieuwe user stories uit, iedereen gaat minimaal 3 user stories schrijven en daarvan 1 maken van hoe de game beter kan.
Niet kijken naar wat jullie al van plan waren, echt concreet kijken wat er nu staat.

- Kerntaak 2: Werkproces 3: Reflecteert op het werk
Beoordeling: Team: O
Wie: Daan, Byron, Dirk & Guido.
Er komt een reflectie door het hele team op de huidige versie van de game die jullie nu hebben. Deze bevat: verbeterpunten, goede punten. Dit is dezelfde reflectie als in 1.5.
Er komt een reflectie door het hele team op het proces & samenwerking. Deze bevat: verbeterpunten & goede punten.

We zullen meteen van start gaan met K1W5 en K2W3, dus we gaan gezamelijk overleggen over onze samenwerking en de staat van de game. ook gaan we de game gezamenlijk spelen en noteren wat ons opvalt. Vanuit dit overleg en testing komen afspraken en userstories.

Op Maandag 3 Juni zullen wij 2 usertests afnemen

