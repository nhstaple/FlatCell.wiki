# Game States
#### Start Menu
**TODO DAVID**

#### Sub Menus
**TODO DAVID**

#### Main Game Loop
##### Death & Respawn
**`GeoObject.cs`** all `geo` objects have a health variable-
```c#
public void Update()
{
    // ...
    if (health <= 0)
    {
        GameObject spawner = GameObject.FindWithTag("Spawner");
        spawner.GetComponent<DotSpawner>().Kill(this.gameObject, lastHitBy);
    }
    // ...
}
```
For more on the spawner see [`DotSpawner.cs`](https://github.com/nhstaple/FlatCell/blob/dev/ProjectFiles/FlatCell/Assets/Scripts/Spawner/DotSpawner.cs).
##### AI Spawn
The spawner keeps track of how many AI are alive in a list. If that amount is less than a certain amount it spawns another variable.
```c#
void Update()
{
    Lottery(1000f);

    if(Alive.Count < NumDots)
    {
        Spawn();
    }
}
```

##### Kill Tracking

# Controllers
#### [PlayerController](https://github.com/nhstaple/FlatCell/wiki/PlayerController)
The player controller script that handles user input and stuff.

#### [DotController](https://github.com/nhstaple/FlatCell/wiki/DotController)
This is a basic AI controller for a Dot object.

# [Interfaces](https://github.com/nhstaple/FlatCell/wiki/Interfaces)
#### [IAI](https://github.com/nhstaple/FlatCell/wiki/IAI)
The abstact interface that handles all AI logic. More functions should be added here if we ant the AI to do more special things.

#### [IAIBehaviour](https://github.com/nhstaple/FlatCell/wiki/IAIBehaviour)
This interface controls all behaviour for AI. To make an AI, define it's Action functions and call them successively in Update().

#### [IGeo](https://github.com/nhstaple/FlatCell/wiki/IGeo)
This is the base interface for all geometric objects in the game, ie all AI and the player.

#### [IPickup](https://github.com/nhstaple/FlatCell/wiki/IPickup)
This bad boy is attached to a GameObject, sits there, and waits to be called in DotSpawner.Kill() when an AI dies.

#### [IProjectile](https://github.com/nhstaple/FlatCell/wiki/IProjectile)
This acts as a programatic spawner for all Projectiles. 

#### [ISpawner](https://github.com/nhstaple/FlatCell/wiki/ISpawner)
This interface handles the spawning for all AI

#### [IWeapon](https://github.com/nhstaple/FlatCell/wiki/IWeapon)
Each piece of geometry has a weapon, think of player in Call of Duty has a gun. 

# [Classes That Nick Didn't Have Time To Abstract](https://github.com/nhstaple/FlatCell/wiki/Classes-That-Nick-Didn't-Have-Time-To-Abstract)
#### [Shield](https://github.com/nhstaple/FlatCell/wiki/Shield)
**Location:**
`Scripts/Geos/Shield.cs`

#### [Animation](https://github.com/nhstaple/FlatCell/wiki/Animation)
**Location:**
`Scripts/Terrain/planeCollision.cs`