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

### Technical Design:
De animaties zijn geïntegreerd via scripts in de player movement script en de player attack script. Als de speler beweegt, dan krijg je een animatie dat de speler loopt, als de speler via de muis aanvalt, doet de speler een aanval animatie. 
De animaties zijn anders voor andere classes, zoals voor de archer en de knight, zijn de animaties anders, want de knight hoeft alleen te zwaaien met zijn zwaard en voor de archer heb je dat de speler eerst een arrow pakt en dan gaat aimen voordat het aanvalt.

--------------------------------------------------------------------------------------------------------------------------------------------------------


# Enemy
Made by: Daan

![EnemyMovementAndAttack](https://github.com/DaanKikkert/PVB/assets/54845837/d310dd75-8ef2-4846-b35f-3434a653bf14)

The first iteration of the enemy system was functional, however it was buggy and didn’t allow for any enemy variation. Therefore we decided to make a 2nd iteration. This system had its movement, targeting and attacking divided into 3 separate scripts, and was altered to use the universal weapon system. This new enemy system allowed for ranged and melee enemies to be made using the same scripts, and also added the ability to select what objects the enemy should target (In case we wanted an enemy that only focused on the base instead of the player, or vice versa). The enemy still used Unity's navmesh system for their pathfinding as this was the quickest and easiest way to do it.

**This flowchart describes the enemy's intended behaviour**
![Enemy flowchart(1)](https://github.com/DaanKikkert/PVB/assets/54845837/b2c8e3c4-6369-49f4-8e05-b926f1794fd9)

## Classes

### Enemy Movement
The ```EnemyMovement``` script is where the scripts communicate with the ```NavMeshAgent``` component to tell the enemy where and when to move. The ```SetTarget``` function is used to communicate the current target to the ```NavMeshAgent```. In the ```Update``` function the script checks wether or not it has reached its set ```stopDistance``` from the target. When it has the ```CheckLineOfSight``` function will start to be called, this checks if there are any obstacles between the enemy and the player, if there are the enemy will continue to move towards the player. If the enemy is within its stopping distance and has line of sight to the player the ```StopMove``` coroutine is called. This coroutine stops the player after a delay, otherwise ranged enemies would often stop halfway behind a wall and shoot it instead. When the enemy is stopped the ```FaceTarget``` will quickly lerp the enemy rotation towards the target, and keep doing so untill the target leaves its stopping distance/line of sight. 

### Enemy Targeting
The ```EnemyTargeting``` is where the target for the enemy is determined. On start the ```ResetTargetToMainBase``` is called so that the enemy will always spawn with a target. The ```DetectPlayers``` function uses an OverlapSphere to check if any players are close, and there are, will call the ```SetNearestPlayerAsTarget``` function with the player as a parameter. If the function stops detecting players ```ResetTargetToMainBase``` is also called. ```SetNearestPlayerAsTarget``` First checks to see if there are multiple players nearby. If there is only a single player then that player will be set as the ```_enemyTarget```. If there are multiple players in range, the function will instead check which is the closest and set that as the target. The ```UpdateTarget``` function is required for the navemesh agent to follow its target if it moves as they do not do so by default. ```UpdateTarget``` simply communicates the current target's position to the navemesh agent every few frames, and also calls the ```GetTargetEdge``` function beforehand. ```GetTargetEdge``` will get the closest edge of the target's hitbox instead of its center so that the enemy doesn't end up walking against the target and doing nothing. ```GetTargetEdge``` then sets the enemy's target to the calculated position.

### Enemy Attack
The ```EnemyAttack``` script does not do a lot by itself, but is made to work with the universal weapon system. The ```Start``` function calls the ```SpawnWeapon``` function on the weapon ScriptableObject thats given to the script to initialize the weapon. The ```Attack``` function calls the attack function on the scriptable object aswell.

![image](https://github.com/DaanKikkert/PVB/assets/54845837/12752386-0b7c-4f82-88e1-89ea276d6a66)


### Enemy References
The ```EnemyReferences``` script simply holds a few references that are required in more than one script to avoid having to do this for each script individually.

![image](https://github.com/DaanKikkert/PVB/assets/54845837/194473e5-1417-4eee-becb-6859176d6f12)

# Weapons
In this game we wanted to handle the attacking using weapons. This was so that the same system could be used for all things that needed to attack, and so that all those things needed a single attack script. We wanted these weapons to be easily adjustable and make it easy to add more of them. For this reason I decided to use Unity's ScriptableObjects. This way we could make a weapon in a few clicks and easily drag and drop them onto whatever we wanted. The ```Weapon``` parent class has all the necessary functions and variables that the scripts using the weapon need to interact with. Then I made the ```RangedWeapon``` and ```MeleeWeapon``` classes that inherit from ```Weapon```.

![image](https://github.com/DaanKikkert/PVB/assets/54845837/533c21ed-57d6-4850-99c8-27058cafd312)


## Classes

### Weapon
This is the parent ScriptableObject class from which all weapon classes inherit.
The ```SpawnWeapon``` function instantiates the model and sets its position to the parent given to the script. ```DespawnWeapon``` destroys the model. ```Attack``` is to be defined in the classes that inherit from this class, it is defined here so that an Attack script can call the ```Attack``` function on every kind of weapon without having to change the script. ```SetAttackDirection``` sets the position where the weapon attack should be done and also sets its direction towards the mouse position.

```c#
public abstract class Weapon : ScriptableObject  
{  
  [Header("Weapon stats")]  
  [SerializeField] protected int damage;  
  [SerializeField] public float attackDelay;  
 
  [Header("Visuals")]  
  [SerializeField] protected GameObject weaponModel;  
  
  public GameObject hitboxHolder;  
  protected Vector3 p_attackSpawnPosition;  
  protected Quaternion p_attackDirection;  
  
  protected GameObject p_model;  
  
public virtual void SpawnWeapon(Transform parent)  
 {  
	  p_model = Instantiate(weaponModel);  
	  p_model.gameObject.transform.SetParent(parent);  
	  p_model.transform.position = parent.transform.position;  
	  p_model.transform.rotation = parent.transform.rotation;  
 }
   
public virtual void DespawnWeapon()  
 {  
	  Destroy(p_model);  
 }  
  
public abstract void Attack();  
  
public void setAttackDirection(Quaternion dir, Vector3 pos)  
 {  
	 p_attackDirection = dir;  
     p_attackSpawnPosition = pos;  
 }
}
 ```

## Ranged Weapon
The ```RangedWeapon``` class inherits from the ```Weapon``` class. The only thing this class changes is that it adds a ```projectile``` variable and that it overrides the ```Attack``` function to instantiate the projectile in the attack direction.

```C#
public class RangedWeapon : Weapon  
{  
 [Header("Projectile settings")]  
 [SerializeField] private GameObject projectile;  
  
  public override void Attack()  
	 {  
		 Instantiate(projectile, p_attackSpawnPosition , p_attackDirection);  
	 }
 }
 ```

## Melee Weapon
The ```MeleeWeapon``` class is a little more complicated. It overrides the ```SpawnWeapon``` function to additionally spawn a Collider for the melee attack and also to apply a script to that collider that handles dealing damage. ```DespawnWeapon``` also additionally destroys those two components. In the ```Attack``` function I wanted to use an Coroutine to toggle the collider, however I quickly realised that this is impossible in this script itself as that requires Monobehaviour. To get around this is I made a simple script called ```WeaponMonoInstance``` that I would use to handle this coroutine instead. The ```ToggleHitbox``` function simply toggles the hitbox on and off.

```c#
public class MeleeWeapon : Weapon
    {
        [Header("Hitbox Settings")]
        [Tooltip("The amount of time the hitbox should be active")]
        [SerializeField] private float hitBoxDuration = 0.1f;
        [Tooltip("How far the hitbox should be placed in front of the player")]
        [SerializeField] private float hitboxOffset = 1;
        [SerializeField] private Vector3 hitboxScale = new Vector3(1, 1, 1);

        private BoxCollider _hitbox;
        private WeaponMonoInstance _monoInstance;
        private DealDamageOnCollision _damageScript;

        public override void Attack()
        {
            if (WeaponMonoInstance.instance != null)
                WeaponMonoInstance.instance.StartCoroutine(ToggleHitbox());
        }

        private IEnumerator ToggleHitbox()
        {
            if(_hitbox != null)
                _hitbox.enabled = true;
            yield return new WaitForSeconds(hitBoxDuration);
            if(_hitbox != null)
                _hitbox.enabled = false;
        }

        public override void SpawnWeapon(Transform parent)
        {
            base.SpawnWeapon(parent);
            _damageScript = hitboxHolder.AddComponent<DealDamageOnCollision>();
            _hitbox = hitboxHolder.AddComponent<BoxCollider>();
            _damageScript.SetDamage(damage);
            _hitbox.size = hitboxScale;
            _hitbox.center = new Vector3( 0, 0, hitboxOffset);
            _hitbox.isTrigger = true;
            _hitbox.enabled = false;
        }

        public override void DespawnWeapon()
        {
            base.DespawnWeapon();
            Destroy(_hitbox);
            Destroy(_damageScript);
        }
    }
   ```
    
## Attack Scripts
The attack scripts are all very similar. In the ```Start``` function they call the ```SpawnWeapon``` function on from the weapon given to the script and give it a ```spawnPoint```. The ```Update``` function is where the attack function is called depending on either input for the player or a condition for enemies. There is also a timer that ticks down in ```Update```. the ```Attack``` function in all of these scripts first checks to see if the ```_attackTimer``` is zero. If it is zero then it will first call the weapon's ```SetAttackDireciton``` function, and after it will call the weapon's ```Attack``` function. It will then set the ```_attackTimer``` equal to the weapon's ```attackDelay``` value.  