### [FlatCell/Assets/Scripts/Interfaces/IWeapon.cs](https://github.com/nhstaple/FlatCell/blob/dev/ProjectFiles/FlatCell/Assets/Scripts/Interfaces/IWeapon.cs)

# IWeapon - Weapon Interface
Each piece of geometry has a weapon, think of player in _Call of Duty_ has a gun. Each weapon has an associate [`IProjectile`](https://github.com/nhstaple/FlatCell/wiki/IProjectile) that is used to spawn new projectiles. If you want to make special ammunition, new weapons, etc., see `DotProjectile.cs` for an example.

# Abstract
## Inheritance
1. [`IWeapon`](https://github.com/nhstaple/FlatCell/blob/dev/ProjectFiles/FlatCell/Assets/Scripts/Interfaces/IWeapon.cs) -> [`DotWeapon`](https://github.com/nhstaple/FlatCell/blob/dev/ProjectFiles/FlatCell/Assets/Scripts/Weapons%20%26%20Projectiles/DotWeapon.cs), `LineWeapon`, ...
## Code
```c#
namespace Weapon.Command
{
    public interface IWeapon
    {
        void init(IGeo GeoOwner, AudioClip Sound,
                  float Damage = 1, float Pierce = 0, float Rate = 0.125f, float lifeTime = 2.5f);

        // Sets the damage and piercing
        void SetDamage(float Damage, float Piercing);

        // Fires a projectile.
        void Fire(Vector3 movementDir, Vector3 pos, float push, float SpawnOffset);

        // Returns the IGeo owner of the weapon.
        IGeo GetOwner();

        // Sets the owner of the weapon.
        void SetOwner(IGeo geo);
    }
}
```

### Usage
#### From `GeoObject.Start()`
If the prefab in the level editor has an Initial Weapon initialized. ie, this is used for the player.
```c#
if (InitWeapon != null)
{
    ActiveGun = Instantiate(InitWeapon);
    IWeapon ptr = ActiveGun.GetComponents<IWeapon>()[0];
    ptr.SetOwner(this);
    weapon.Add(ptr);
}
```
#### From `DotObject.Start()`
If the Dot doesn't have an active gun the copy the prefab and initialize it.
```c#
if (ActiveGun == null)
{
    // Add the weapon.
    ActiveGun = Instantiate(Resources.Load("Player Items/Dot Gun")) as GameObject;
    DotWeapon dotGun = ActiveGun.GetComponents<IWeapon>()[0] as DotWeapon;
    dotGun.init(this, Resources.Load<AudioClip>(Dot_Shoot_Soundfile), DotDamage, DotPiercing, FireRate);
    weapon.Add(dotGun);
}
```