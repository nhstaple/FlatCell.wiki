### [FlatCell/Assets/Scripts/Interfaces/ISpawner.cs](https://github.com/nhstaple/FlatCell/blob/dev/ProjectFiles/FlatCell/Assets/Scripts/Interfaces/ISpawner.cs)

# ISpawner - Spawner Interface
This interface handles the spawning for all AI. See `DotSpawner.cs` for an example implmentation of the spawner.

# Documentation Comments
It would have been better to have a base `AbstractSpawner` class to derive the [`DotSpawner`](https://github.com/nhstaple/FlatCell/blob/dev/ProjectFiles/FlatCell/Assets/Scripts/Spawner/DotSpawner.cs) from. I chose the approach presented because we decided to decrease the scope of our project to just `dot`s and didn't feel it necessary to waste time abstracting this stage further when the code already works for `dot`s.

# Abstract
## Inheritance
1. [`ISpawner`](https://github.com/nhstaple/FlatCell/blob/dev/ProjectFiles/FlatCell/Assets/Scripts/Interfaces/ISpawner.cs) -> [`DotSpawner`](https://github.com/nhstaple/FlatCell/blob/dev/ProjectFiles/FlatCell/Assets/Scripts/Spawner/DotSpawner.cs), `LineSpawner`, ...

## Code
```c#
namespace Spawner.Command
{
    public interface ISpawner
    {
        // Spawns an AI
        void Spawn();

        // Kills an AI. If it's the player, they respawn. See IGeo.Respawn()
        void Kill(GameObject geo, GameObject killer);

        // Kills an AI if Random.Range(0, cap) <= 1
        void Lottery(float cap);
    }
}
```