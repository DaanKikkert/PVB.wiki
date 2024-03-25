# Index

- [Engine](#Engine)
- [Tools](#Tools)
- [Testing](#Testing)
- [Stand up/down](#Stand-updown)
- [Gitflow](#Gitflow)
- [Conventies](#Conventies)
- [Client requirements](#Client-requirements)
- [Styleboard](#Styleboard)

## Engine
### Game engine: **Unity**
We decided to use Unity as most of the team has the most experience in it. Unity also seems the most well-suited for making high-performance web-games out of all considered options. We are using the Universal Render Pipeline because we believe it gives the best balance between visuals and performance.

### Version: **2022.3.19f1**
We decided to use this version of Unity because its the latest Unity version with LTS which is the most stable unity version which means it has a much lower chance of crashing or breaking.

## Models
For modeling we use either Blender , 3DS Max or Maya. A model needs to be exported as an FBX. the scale should be 0.0.0 and the unit-scale should be 1.

## Texturing
for texturing we use Photoshop and Substance designer. Substance designer is used for tiling environmental textures

## Rigging
Rigging is done in Maya or Blender.

## Prefabs
All prefabs should have an empty gameobject as a parent. This is done so that each part of a prefab can easily be scaled and positioned individually without affecting other parts of the prefab. the transform values of the parent object should all be the defaults when the prefab is made.

## Tools
###  **Graphics**: 
- Adobe Photoshop 
- Blender 
- Maya
- 3DS max 
- Indesign
- Substance painter
###  **Version Control**:
- Git
- GitHub
- Github Desktop
###  **Project Management**: 
- Trello 
- Miro
###  **Contact**: 
- Discord
###  **IDE**: 
- Visual studio Code 
- Rider
###  **Packages**
- Probuilder

## Testing

### How will we test
We will test every mechanic during development with 2 methods. The normall way use the mechanic as intended and doing the complete opposite of the mechanic. Example if you walk against something and an even is supposed to trigger then first we will walk against it against each side of the object. And with the gamebreaking method we will try and barely touch the object.

### When will we test
We will test a mechanic after its individuall usage is finished. If it works with diffrent mechanics we will test it again to see if the two mechanics are not breaking the other.

## Stand ups/downs

### Why do we have Stand ups/downs
We have stand ups/downs so we can tell eachother what are we going to do that day and what we have done to keep track of eachothers progress.

### How and when do we do our Stand ups/downs
We have our stand ups when everyone is gatherd. If someone is sick he is dismissed. We tell eachother what we are going to do that day. At our stand down we tell eachother what we have done and give eachother a showcase of our work incase its presentable.

## Github flow
**Gitflow**: [See Gitflow page](https://github.com/DaanKikkert/PVB/wiki/Gitflow)
## Conventies

**Code convetions**:
[See code conventions page](https://github.com/DaanKikkert/PVB/wiki/Code-Conventions)

**Asset naming conventions**:
[See asset naming conventions page](https://github.com/DaanKikkert/PVB/wiki/Asset-Naming-Conventions)


## Client requirements
### Always live
The game must always have a running server. the player should be able to join and immediatly play.
### Co-Op
The game must be able to play with one or more people. It should have as little delay as possible 
### Communication
In the game you should be able to interact with eachother with the use of emotes and no other way so no voice and no text.
### Online progression
After leaving the game the player should be able to rejoin and pick up where they left off.
### Instant gaming
The player should be able to join and play the game after booting it up with a max of 5 seconds delay.
### Meaningfull connections
The players should really work together and feel like if the other wasn't there they couldn't have done it.

## Styleboard

