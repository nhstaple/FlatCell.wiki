### This is the main development wiki for the ECS 189L crowd of people.
[Trello board.](https://github.com/nhstaple/FlatCell/projects/1)

# [Dev History](https://github.com/nhstaple/FlatCell/wiki/DevHistory)
Summary of the development process... see [Releases.](https://github.com/nhstaple/FlatCell/releases)

### Note on object tagging
Instead of using the built-in _tag_ feature for everything, I encoding the tag information for all objects in their name when they're called with `new GameObject(str)`. I use a unique counter for each class that's in charge of spawning to ensure that all objects in the game scene have their own unique name.

* [Case 1](https://github.com/nhstaple/FlatCell/blob/c7c58a1c8f4b5e3cf7b76719fe2783dc9fc3c64b/ProjectFiles/FlatCell/Assets/Scripts/Weapons%20%26%20Projectiles/ProjectileObject.cs#L61) projectiles
* [Case 2](https://github.com/nhstaple/FlatCell/blob/c7c58a1c8f4b5e3cf7b76719fe2783dc9fc3c64b/ProjectFiles/FlatCell/Assets/Scripts/Spawner/DotSpawner.cs#L100) ai spawner
* [Case 3](https://github.com/nhstaple/FlatCell/blob/c7c58a1c8f4b5e3cf7b76719fe2783dc9fc3c64b/ProjectFiles/FlatCell/Assets/Scripts/Spawner/DotSpawner.cs#L111) ai spawner
* [Case 4](https://github.com/nhstaple/FlatCell/blob/c7c58a1c8f4b5e3cf7b76719fe2783dc9fc3c64b/ProjectFiles/FlatCell/Assets/Scripts/Spawner/DotSpawner.cs#L124) ai spawner

# [Game States](https://github.com/nhstaple/FlatCell/wiki/GameStates)
How we managed different game states and such.

# [Controllers](https://github.com/nhstaple/FlatCell/wiki/Controllers)
Information about the Player/AI controllers.

# [Interfaces](https://github.com/nhstaple/FlatCell/wiki/Interfaces)
Information about... _abstraction_ 😲

# [UI](https://github.com/nhstaple/FlatCell/wiki/UI)
Information about the UI.

# [Classes That Nick Didn't Have Time To Abstract](https://github.com/nhstaple/FlatCell/wiki/Classes-That-Nick-Didn't-Have-Time-To-Abstract)
Classes that Nick just made and didn't have time to formalize.