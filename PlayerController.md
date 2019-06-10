### [Scripts/Controllers/PlayerController.cs](https://github.com/nhstaple/FlatCell/blob/dev/ProjectFiles/FlatCell/Assets/Scripts/Controllers/PlayerController.cs)

The player controller script that handles user input and stuff.

## KYLE TODO Document input logic

# Abstract
## Inheritance
* `IGeo` & `MonoBehaviour` -> `GeoObject`
* `GeoObject` -> `DotObject`
* `DotObject` -> `PlayerController`
## Code
```c#
namespace Geo.Command
{
    public class PlayerController : DotObject
    {
    }
}
```