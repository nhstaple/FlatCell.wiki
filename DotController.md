### [Scripts/Controllers/DotController.cs](https://github.com/nhstaple/FlatCell/blob/dev/ProjectFiles/FlatCell/Assets/Scripts/Controllers/DotController.cs)

# Dot Controller - dot AI that just moves

For more information see [`IAI`](https://github.com/nhstaple/FlatCell/wiki/IAI) to see what methods are available on this object.

This is a basic AI controller for a Dot object.

This object will have a script attached to it determining it's behaviour, see [`IDotBehaviour.cs`](https://github.com/nhstaple/FlatCell/wiki/IAIBehaviour) for more information. 

This AI can have one of the follow [`IDotBehaviours`](https://github.com/nhstaple/FlatCell/wiki/IAIBehaviour)
**V0.1.0**
* Simple : Move (Default behaviour)
* Shield : Move, Toggle Shields
* Shoot  : Move, Toggle Weapon

# Abstract
## Inheritance
1. [`IGeo`](https://github.com/nhstaple/FlatCell/blob/dev/ProjectFiles/FlatCell/Assets/Scripts/Interfaces/IGeo.cs) & `MonoBehaviour` -> [`GeoObject`](https://github.com/nhstaple/FlatCell/blob/dev/ProjectFiles/FlatCell/Assets/Scripts/Geos/GeoObject.cs)
2. [`GeoObject`](https://github.com/nhstaple/FlatCell/blob/dev/ProjectFiles/FlatCell/Assets/Scripts/Geos/GeoObject.cs) -> [`DotObject`](https://github.com/nhstaple/FlatCell/blob/dev/ProjectFiles/FlatCell/Assets/Scripts/Geos/DotObject.cs) & [`IAI`](https://github.com/nhstaple/FlatCell/blob/dev/ProjectFiles/FlatCell/Assets/Scripts/Interfaces/IAI.cs)
3. [`DotObject`](https://github.com/nhstaple/FlatCell/blob/dev/ProjectFiles/FlatCell/Assets/Scripts/Geos/DotObject.cs) -> [`DotController`](https://github.com/nhstaple/FlatCell/blob/dev/ProjectFiles/FlatCell/Assets/Scripts/Controllers/DotController.cs)

## Code
```c#
namespace Geo.Command
{
    public class DotObject : GeoObject
    {
    }
}
```

# Usage
#### From `DotSpawner.Spawn()`
```c#
// Make a Game Object.
GameObject Dot = new GameObject("Geo Shooter Dot" + counter);

// Attach an AI controller.
IGeo ai = Dot.AddComponent<DotController>();
ai.init(Speed, MaxHealth, FireRate, FireChance, ShieldChance, EnableTrail);

// Attach a shooter behaviour and init.
ShooterDotBehaviour b = Dot.AddComponent<ShooterDotBehaviour>();
b.init(ai); 
```