### [FlatCell/Assets/Scripts/Interfaces/IProjectile.cs](https://github.com/nhstaple/FlatCell/blob/dev/ProjectFiles/FlatCell/Assets/Scripts/Interfaces/IProjectile.cs)

# IProjectile - Projectile Interface
This acts as a programatic spawner for all Projectiles. Ie, an [`IWeapon`](https://github.com/nhstaple/FlatCell/wiki/IWeapon) will contain an [`IProjectile`](https://github.com/nhstaple/FlatCell/wiki/IProjectile) that will call `IProjectile.Spawn()` when `IWeapon.Fire()` is called.
   
* Geos contain Weapons
* Weapons contain Projectiles
* Projectiles spawn GameObjects

Projectiles will die `.1f` seconds after impact. See `GeoObject.OnCollision()` for more details.

# Abstract
## Inheritance
1. [`IProjectile`](https://github.com/nhstaple/FlatCell/blob/dev/ProjectFiles/FlatCell/Assets/Scripts/Interfaces/IProjectile.cs) -> [`ProjectileObject`](https://github.com/nhstaple/FlatCell/blob/dev/ProjectFiles/FlatCell/Assets/Scripts/Weapons%20%26%20Projectiles/ProjectileObject.cs)
2. [`ProjectileObject`](https://github.com/nhstaple/FlatCell/blob/dev/ProjectFiles/FlatCell/Assets/Scripts/Weapons%20%26%20Projectiles/ProjectileObject.cs) -> [`DotProjectile`](https://github.com/nhstaple/FlatCell/blob/dev/ProjectFiles/FlatCell/Assets/Scripts/Weapons%20%26%20Projectiles/DotProjectile.cs), `LineProjectile`, ...

## Code
```c#
namespace Projectile.Command
{
    public interface IProjectile
    {

        void init(IWeapon owner, float Damage, float Piercing, float ProjectileLifetime);

        // Spawn the projectile at the location.
        GameObject Spawn(Vector3 Location);

        // Sets the damage and piercing
        void SetDamage(float Damage, float Piercing);

        // Returns a pointer to the weapon that this projectile belongs to.
        // To get the geo the weapon belongs to call GetOwner on the IWeapon.
        IWeapon GetOwner();

        // Gets the damage of the projectile after it's been fired.
        float GetDamage();

        // Gets the armor piercing of the projectile. Not implemented.
        float GetPiercing();

        // Sets the lifetime. Effects successive calls to spawn.
        void SetLifeTime(float time);

        // Returns how long the projectiles will live.
        float GetLifeTime();

        void SetOwner(IWeapon w);
    }
}
```

### Usage
#### From `DotWeapon.Start()`
```c#
this.Projectile = gameObject.AddComponent<DotProjectile>();
DotProjectile boopCast = (DotProjectile) this.Projectile;
boopCast.init(this, Damage, Piercing, ProjectileLifetime);
```
#### From `GeoObject.OnCollision`
```c#
if (collision.gameObject.ToString().Contains("Projectile") && (
    collision.gameObject.tag != "Player" && this.gameObject.tag != "Player"))
{
    IProjectile bullet = collision.gameObject.GetComponent<DotProjectile>();
    if(!shield.active && 
        bullet != null &&
        bullet.GetOwner() != null &&
        bullet.GetOwner().GetOwner() != null)
    {
        lastHitBy = bullet.GetOwner().GetOwner().GetGameObject();
        float armorBuff = armor;
        if (armorBuff > .5f)
        {
            armorBuff = .5f;
        }
        Hurt(bullet.GetDamage() * (1 - armorBuff));
    }
    Destroy(collision.gameObject, .1f);
    deathSource.PlayOneShot(deathSource.clip, 0.4f);
}
```
