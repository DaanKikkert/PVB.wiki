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
We decided to use this version of Unity because it's the latest Unity version with LTS. This means it is likely the most stable version of Unity while still being mostly up to date with features.

## Models
For modeling we use either Blender , 3DS Max or Maya. A model needs to be exported as an FBX. The scale should be 0.0.0 and the unit scale should be 1 unit = 1 meter, with X-forward, Z-right, Y-up orientation. Once exported, the artist makes a new GitHub branch to import the model. Once imported, the artist verifies the orientation and scale of the model, imports textures, creates materials, and applies the textures and materials . All static environmental models should be made into a complete prefab by the artist. Once finished, this is uploaded to GitHub and a pull request is made.

## Texturing
for texturing we use Photoshop and Substance designer. Substance designer is used for tiling environmental textures while Photoshop is used for all other textures. All texture resolutions should be in a power of two (for example 512x512 or 256X1024) with preferably equal length and width unless otherwise necessary. Textures should never use the alpha channel, unless it is a color/albedo/diffuse texture that also requires the alpha channel for transparency/opacity.

## Shaders
Shaders must be made in-engine, as shaders from other sources (for example Blender shaders) are not supported in the final product.

## Rigging
Rigging is done in Maya or Blender. Preferably by the artist that made the model.

## Prefabs
All prefabs should have an empty game object as a parent. This is done so that each child object of a prefab can easily be scaled and positioned individually without affecting other parts of the prefab. the transform values of the empty parent object should all be reset to defaults when the object is made into a prefab.

##  Version Control
We use GitHub for our version control, see [Gitflow](https://github.com/DaanKikkert/PVB/wiki/Gitflow)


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
- Photon pun

## Testing

### How will we test
We will test every mechanic during development with 2 methods. The normal way is to use the mechanic as intended and doing the complete opposite of the mechanic. Example if you walk against something and an event is supposed to trigger then first we will walk against it against each side of the object to see if it works as intended. With the gamebreaking method we will try and barely touch the object.

### When will we test
We will test a mechanic after its individual usage is finished. If it works with different mechanics we will test it again to see if the two mechanics are not breaking the other.

## GitHub flow
**Gitflow**: [See Gitflow page](https://github.com/DaanKikkert/PVB/wiki/Gitflow)
## Conventions

**Code conventions**:
[See code conventions page](https://github.com/DaanKikkert/PVB/wiki/Code-Conventions)

**Asset naming conventions**:
[See asset naming conventions page](https://github.com/DaanKikkert/PVB/wiki/Asset-Naming-Conventions)


## Client requirements
### Always live
The game must always have a running server. the player should be able to join and immediately play.
### Co-Op
The game must be able to play with one or more people. It should have as little delay as possible 
### Communication
In the game you should be able to interact with each other with the use of emotes and no other way so no voice and no text.
### Online progression
After leaving the game the player should be able to rejoin and pick up where they left off.
### Instant gaming
The player should be able to join and play the game after booting it up with a max of 5 seconds delay.
### Meaningful connections
The players should really work together and feel like if the other wasn't there they couldn't have done it.

## Styleboard

