On this page we will document all the created code for this project.

## Enemy Movement (Older versie), Gemaakt door: Dirk ten Have: 
Ik had een behaviour gemaakt voor de enemy, dat het alleen eerst het kasteel target en als de enemy dichtbij de speler of structure is die het kasteel verdedigd. Target de enemy de speler of structure die in range zitten.

### Functional Design:
De enemy heeft 4 dingen wat het moet volgen:

•	Targeting & Movement: De vijand valt als eerste de main gebouw aan, als de speler in range komt, dan valt hij de speler aan, als de speler uit de range is, dan gaat de vijand weer het main gebouw aanvallen. De enemy doet dat hetzelfde als het een gebouw tegenkomt die de enemy aanvalt.

•	Aanvallen: Als de enemy in een range is waar het dichtbij is bij een gebouw of de speler, dan geeft het damage af, het valt het gebouw aan totdat het dood is, of dat een speler/ander gebouw die wordt neergezet om de vijand tegen te houden, meteen dat gaat aanvallen.

•	Doodgaan: Als de health van de enemy 0 of minder dan 0 is, dan gaat de enemy dood.

### Technical Design:
De Enemy krijgt een script voor targeting, bewegen en aanvallen. Binnen de targetscript zal het script zich op richten om eerst het main gebouw aan te vallen. Als een speler of een ander gebouw die de enemy aanvalt in range komt, dan valt de enemy de speler/gebouw aan.
Voor het bewegings script gebruikt het een navmesh zodat de enemy weet waar het naartoe kan lopen. Waar het kan staan en wat het snelste weg is om daar naar toe te gaan. Het maakt gebruik van de targeting zeer veel, omdat de enemy moet weten, wie het aan moet vallen.
Wanneer de enemy de aanval script gebruikt, zal dit de speler of de structuur die de enemy raakt, dat het damage kan opgeven. Als de speler/gebouw of ook zelfs de enemy 0 HP heeft, gaat het de geaffecteerde dood.

--------------------------------------------------------------------------------------------------------------------------------------------------------

## Healthbar (Merged with Universal Health), Gemaakt door: Dirk ten Have:

![2024-05-2321-36-34-ezgif com-video-to-gif-converter](https://github.com/DaanKikkert/PVB/assets/47526227/c8313337-69b5-43ad-88e4-eec016baeaf3)

De healthbar wordt gebruikt zodat de speler kan weten hoeveel health de speler/main base/enemy/turret nog hebben.
Het kan worden neergezet bij elke character/structure die het nodig heeft.

### Functional Design:
De healthbar script kan de speler laten zien hoeveel de speler/gebouwen/enemy health het nog bijvoorbeeld heeft. Het update constant hoeveel Health het nog heeft, dat de healthbar het ook laat zien via de slider.
Dus als er damage wordt genomen, dan update de slider mee met de value van de health die nog aanwezig is. Als de health op 0 is gekomen, dan gaat de speler/gebouw/enemy dood.

Script Layout: 

![Schermafbeelding 2024-05-24 100817](https://github.com/DaanKikkert/PVB/assets/47526227/787b092f-5713-490c-983d-d1e1f755c37a)

### Technical Design:
De Healthbar wordt gebruikt samen met de universal health, wat de speler, main gebouw, andere gebouwen of enemies kunnen gebruiken, zodat ze niet bijvoorbeeld na een hit dood gaan. 
Als het HP bij de healthbar op 0 is, gaat degene die er aan is geassigned met deze healthbar dood gaat.
Verder is het ook mogelijk om een maximale HP threshold te geven aan degene die de healthbar krijgt. 
Verder als degene die de healthbar heeft damage krijgt, dan veranderd de healthbar ook met de hoeveelheid health het nog heeft.

```mermaid
graph TD;
    A[Player] -->|DealDamage| B[Enemy]
    C[Structure] -->|DealDamage| D[Enemy]
    E[Enemy] -->|DealDamage| F[Player]
    E -->|DealDamage| G[Structure]
    E -->|DealDamage| H[Base]
```

--------------------------------------------------------------------------------------------------------------------------------------------------------

## Tower Placement, Gemaakt door: Dirk ten Have:

![322396299-a1bec06a-38ad-4d4b-893d-e77fbdb19c51](https://github.com/DaanKikkert/PVB/assets/47526227/478521fe-398e-46c9-8ab7-94d813ac3a19)
![322416413-2bb08197-12f9-4d9f-a464-d8e34d1cd50c](https://github.com/DaanKikkert/PVB/assets/47526227/5f0358e0-26da-404c-8ce4-90ac66ffcc05)

Deze scripts worden gebruikt voor als de speler in range is van een plaatsje die marker heeft, daarmee popt er een UI op, waar de speler dan uit kan kiezen wat voor structure de speler wilt neerzetten, zodat de structure de enemies kan doodmaken. 
Als er een structure al daar is neergezet, dan kan de speler geen structure meer zetten op dezelfde plek totdat de structure kapot gaat.

### Functional Design:
In de script voor de towerplacement, wordt gebruikt wanneer de speler een plaats tegenkomt op de map waar de speler op speelt die nog niet bezet is, als de speler op dat punt is aangekomen, kunnen krijgen ze een shop, waar ze gebouwen kunnen daar neerzetten, als daar een gebouw al staat, kan het niet meer zijn dat de speler nog iets daar neerzet.

### Technical Design:
Deze script wordt alleen gebruikt als de speler op de plaats waar het mogelijk is om te plaatsen, als de speler op die plaats is, kunnen ze op E drukken om het menu te openen. 
In dat menu staat alle gebouwen er in die de speler zou moeten helpen om de vijanden dood te maken, als ze op een button drukken, spawnt het gebouw die ze hebben uitgekozen. 
Als er iets al op de plaats iets staat, kan de speler niet meer opnieuw iets daar plaatsen totdat het gebouw weer kapot is gemaakt. 

--------------------------------------------------------------------------------------------------------------------------------------------------------

## Tower Behaviour, Gemaakt door: Dirk ten Have:

![322409063-8e6526a4-fdc6-4005-ba3a-cfccef3c8087](https://github.com/DaanKikkert/PVB/assets/47526227/5943092e-fab2-495d-90a7-00aa773f42b8)

De Structure behaviour wordt gebruikt waar als de structure wordt neergezet via de de tower placement script, als de structure wordt neergezet, zoekt het de dichtstbijzijnde vijand en probeert om de enemy neer te schieten.
Als de enemy uit de range is dan kijkt de structure weer naar de dichtstbijzijnde vijand om die weer voor hoop te schieten.

### Functional Design:
De tower behaviour werkt zoals het volgende, het zoekt naar een vijand die naar het main gebouw gaat, als het een vijand vindt, aimt de tower naar de vijand die het dichtste bij is en gaat er op schieten. Als de vijand uit zijn range komt, dan kan het ook niet meer zijn dat de enemy wordt getargeted, waardoor het gaat zoeken naar de volgende enemy.
De tower kan ook damage krijgen via de vijand, als de tower’s health op 0 is, dan gaat de tower dood.

### Technical Design:
Deze script wordt alleen gebruikt op de tower die je dan hebt geplaatst via de tower placement script, het zoekt een target uit via een trigger range, als het eerste enemy in de trigger range komt, gaat de tower dat alleen aanvallen, tot de enemy dood is gegaan, en zoekt naar de volgende target.

```mermaid
graph TD;
    A[Structure] -->|Look for Target| B[Search State]
    A -->|Found Target| C[Attack State]
    C -->|Out of Range| B
```

--------------------------------------------------------------------------------------------------------------------------------------------------------

## Experience Bar, Gemaakt door: Dirk ten Have & Guido van der Kort:

![2024-05-2322-13-08-ezgif com-video-to-gif-converter](https://github.com/DaanKikkert/PVB/assets/47526227/8c87f5d0-5d13-4476-bd8b-f1c4c5350900)

Bij deze scripts had ik Guido geholpen om dit te maken, omdat hij er moeite mee had. Deze script wordt gebruikt voor als de speler een vijand dood, dan krijgen ze experience, waardoor de speler een idee krijgt voor progressie.
Als een vijand dood gaat, krijgt de speler die de enemy dood Experience. 

### Functional Design:
Zoals deze functie al zegt, dit geeft aan hoeveel experience de speler heeft gekregen door uit hun speeltijd in de game. Als de speler een enemy dood maakt, krijgt de speler experience, simpel als dat. 
De waarde wordt ook geupdated met hoeveel experience je hebt verdient, de speler kan ook een hoger level daarmee krijgen waardoor ze bijvoorbeeld sterker worden. De hoger de spelers level wordt, de hoger de maximale value voor de volgende level wordt, zodat er tenminste een idee is voor progressie.

### Technical Design:
Deze script wordt alleen gebruikt bij de invoke event genaamd: ondeath, via de universal health script, dus als de enemy dood gaat, je kan de waarde voor hoeveel experience de speler krijgt aanpassen via de enemy zelf. 

```mermaid
graph TD;
    A[Enemy] -->|Give experience OnDeath| B[Experience Bar]
```

--------------------------------------------------------------------------------------------------------------------------------------------------------


## Animaties Speler integreren, Gemaakt door: Dirk ten Have (Scripts), Nando Dobal(Animaties):

![2024-05-2321-59-19-ezgif com-video-to-gif-converter](https://github.com/DaanKikkert/PVB/assets/47526227/70a781a7-685f-45f7-bdc8-32d18d921b8b)
![2024-05-2321-54-03-ezgif com-video-to-gif-converter](https://github.com/DaanKikkert/PVB/assets/47526227/ce236ce8-0c1d-40bc-9530-20b4b04d8356)

### Functional Design:
De speler main model wordt dan gebruikt, waar de animaties dan worden afgespeeld, als de speler een bepaalde actie doet, zoals voor de archer, dat de speler tenminste kan schieten, nadat ze aan het aimen zijn. Voor de knight, de speler kan de enemy met de main model de enemy aanvallen. 
Verder heeft de animaties een animatie layer, waardoor als de speler bijvoorbeeld aanvalt, terwijl ze lopen, dan geeft het af dat de speler aanvalt, dan geeft het meer dynamisch af dat er meerdere animaties zijn gebruikt, terwijl wij eigenlijk dezelfde animaties gebruiken met een layer er bij, zodat het die illusie wel geeft. 

### Script Layout:

![Walking](https://github.com/DaanKikkert/PVB/assets/47526227/db9c44b8-6519-4e48-b45c-0e01c2ed4cee)
![Anim](https://github.com/DaanKikkert/PVB/assets/47526227/bd66d4cf-d2c0-4f11-aec4-ebfb2f910464)

De bovenste script is het script voor de movement, als de speler beweegt, gaat de speler ook bewegen met de animatie waarvan het ook nodig is.
De script van beneden is hoe de speler de animatie gebruikt voor bijvoorbeeld de melee attack, of de archer attack.


### Technical Design:
De animaties zijn geïntegreerd via scripts in de player movement script en de player attack script. Als de speler beweegt, dan krijg je een animatie dat de speler loopt, als de speler via de muis aanvalt, doet de speler een aanval animatie. 
De animaties zijn anders voor andere classes, zoals voor de archer en de knight, zijn de animaties anders, want de knight hoeft alleen te zwaaien met zijn zwaard en voor de archer heb je dat de speler eerst een arrow pakt en dan gaat aimen voordat het aanvalt.

--------------------------------------------------------------------------------------------------------------------------------------------------------


