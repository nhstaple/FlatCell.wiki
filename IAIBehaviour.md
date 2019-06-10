### [FlatCell/Assets/Scripts/Interfaces/IDotBehaviour.cs](https://github.com/nhstaple/FlatCell/blob/dev/ProjectFiles/FlatCell/Assets/Scripts/Interfaces/IDotBehaviour.cs)

# IAIBehaviour- AI Behaviour Interface
This interface controls all behaviour for AI. To make an AI, define it's Action functions and call them successively in Update().

##### Actions as of v0.1.0
* Move
* Shoot
* Shield

# Abstract
## Code
```c#
namespace DotBehaviour.Command
{
    public interface IAIBehaviour
    {
        // Sets the parent.
        void init(IGeo geo);

        // Updates the parent's stats according to it's kill record.
        void CheckScore();

        // Move Logic for AI.
        void Move();

        // Returns the type of behaviour script.
        string GetType();

        // Shields Logic for AI.
        void Shields();

        // Shooting Logic for AI.
        void Fire();
    }
}
```