### [Scripts/Controllers/PlayerController.cs](https://github.com/nhstaple/FlatCell/blob/dev/ProjectFiles/FlatCell/Assets/Scripts/Controllers/PlayerController.cs)

The player controller script that handles user input and stuff.

## KYLE TODO Document input logic

# Abstract
## Inheritance
* [`IGeo`](https://github.com/nhstaple/FlatCell/blob/dev/ProjectFiles/FlatCell/Assets/Scripts/Interfaces/IGeo.cs) & `MonoBehaviour` -> [`GeoObject`](https://github.com/nhstaple/FlatCell/blob/dev/ProjectFiles/FlatCell/Assets/Scripts/Geos/GeoObject.cs)
* [`GeoObject`](https://github.com/nhstaple/FlatCell/blob/dev/ProjectFiles/FlatCell/Assets/Scripts/Geos/GeoObject.cs) -> [`DotObject`](https://github.com/nhstaple/FlatCell/blob/dev/ProjectFiles/FlatCell/Assets/Scripts/Geos/DotObject.cs)
* [`DotObject`](https://github.com/nhstaple/FlatCell/blob/dev/ProjectFiles/FlatCell/Assets/Scripts/Geos/DotObject.cs) -> [`PlayerController`](https://github.com/nhstaple/FlatCell/blob/dev/ProjectFiles/FlatCell/Assets/Scripts/Controllers/PlayerController.cs)
## Code
```c#
namespace Geo.Command
{
    public class PlayerController : DotObject
    {
    }
}
```