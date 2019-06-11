# Start Menu - David
### [`StartMenu.cs`](https://github.com/nhstaple/FlatCell/blob/dev/ProjectFiles/FlatCell/Assets/Scripts/UI/StartMenu.cs)
4 Buttons are created which are Start, Control, About, and Quit. These buttons take the User from the Title screen to other scenes by using UnityEngine.Scenemanagement and we load scences by doing SceneManagement.LoadScene().
# Win - David
### [`UI.cs`](https://github.com/nhstaple/FlatCell/blob/dev/ProjectFiles/FlatCell/Assets/Scripts/UI/UI.cs)
Once the player gets 20 in their score then the game transitions to a YOU WIN!!! screen. Below is a button that takes the user to the Title screen to restart the game.
# Sub Menus - David
### [`PauseMenu.cs`](https://github.com/nhstaple/FlatCell/blob/dev/ProjectFiles/FlatCell/Assets/Scripts/UI/PauseMenu.cs)
This Menu is the same as the StartMenu except we freeze the game time whenever the pause screen is activated. Once we press Resume then the game time is set back to 1.0f if it is on the pause screen the time is set to 0.0f. In this Menu there are 3 buttons which are Resume, Title Screen, and Quit. 

# Main Game Loop - Nick
**NOTE:** excerpts are not representative of final code, which has boundary checking, error checking, etc.
## Win Condition
Player has an internal hashtable<string, int>

## Death & Respawn
### [`DotSpawner.cs`](https://github.com/nhstaple/FlatCell/blob/dev/ProjectFiles/FlatCell/Assets/Scripts/Spawner/GeoObject.cs)
All `geo` objects have a health variable that gets checked in the update loop. If it's less than 0 than it call the spawner's kill method. 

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

## AI Spawn
The spawner keeps track of how many AI are alive in a list. If that amount is less than a certain amount it spawns another variable.
### [`DotSpawner.cs`](https://github.com/nhstaple/FlatCell/blob/dev/ProjectFiles/FlatCell/Assets/Scripts/Spawner/DotSpawner.cs)
```c#
void Update()
{
    // ...
    if(Alive.Count < NumDots)
    {
        Spawn();
    }
    // ...
}
```

## Kill Tracking
The `geo`s have a hash table that maps the string of the type of AI they kill to the amount of kills that they have. Each time an AI is kill the `geo` that last hit it has it's `killHistory<string, int>` updated.

### [`DotSpawner.cs`](https://github.com/nhstaple/FlatCell/blob/dev/ProjectFiles/FlatCell/Assets/Scripts/Spawner/DotSpawner.cs)
```c#
public void Kill(GameObject dead, GameObject killer = null)
{
    // ...
    IGeo geo = killer.gameObject.GetComponent<DotController>();
    geo.AddKill("Dot");
    // ...
}
```
### [`GeoObject.cs`](https://github.com/nhstaple/FlatCell/blob/dev/ProjectFiles/FlatCell/Assets/Scripts/Spawner/GeoObject.cs)
```c#
Dictionary<string, int> killHistory;

public void AddKill(string name)
{
    // ...
    if (killHistory.ContainsKey(name))
    {
        killHistory[name]++;
    }
    // ...
}
```