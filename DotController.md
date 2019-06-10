# [Scripts/Controllers/DotController.cs](https://github.com/nhstaple/FlatCell/blob/dev/ProjectFiles/FlatCell/Assets/Scripts/Controllers/DotController.cs)

### Dot Controller - dot AI that just moves

This is a basic AI controller for a Dot object. I chose to use inheritence (C++ what up) to derive: `geo` -> `DotObject` & `IAI` -> `DotController`.

This object will have a script attached to it determining it's behaviour, ,see `IDotBehaviour.cs` for more information. 

This AI can have one of the follow `IDotBehaviours`
**V0.1.0**
* Simple : Move (Default behaviour)
* Shield : Move, Toggle Shields
* Shoot  : Move, Toggle Weapon