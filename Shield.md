### [FlatCell/Assets/Scripts/Geos/Shield.cs](https://github.com/nhstaple/FlatCell/blob/dev/ProjectFiles/FlatCell/Assets/Scripts/Geos/Shield.cs)

# Shield 
This is an abstraction for the geometry's shield. Only handles the logical operations, doesn't actually
manipulate the player's color and stuff. That's in `Geo.FlameOn()` and `Geo.FlameOff()`.

# Documentation Comments
This abstraction was made during a phase to clean up the code in `GeoObject`. If time were permitted *all* shield logic would be moved to this object- _shield chance_, _shield color lerp_, _`geo` color lerp_, etc. In interest of time and "don't break it if it's not broken", a logically functional shield without cosmetic operations will be turned it.

# Abstract
## Code
```c#
namespace Geo.Command
{
    public class Shield : MonoBehaviour
    {
    /** Data Members **/
        // The shield's energy in seconds.
        [SerializeField] public float energy { get; private set; } = 0;

        // Indicates if the shield is charging.
        [SerializeField] public bool charging { get; private set; } = false;

        // Indicates if the shields are on.
        [SerializeField] public bool active { get; private set; } = false;

        // The max value of the energy in seconds.
        [SerializeField] public float MaxEnergy { get; private set; } = 2;

    /** Methods **/
        // Sets the max energy
        public void SetMaxEnergy(float f);

        // Returns ernergy/max
        public float GetPercent();

        // Adds the energy to this.energy. +/- is handle internally.
        public void AddEnergy(float e);
  
        // Turns the shields on or off. ie, sets this.active
        public void TurnOn();
        public  void TurnOff();

        // Drains energy from the shield.
        // If the energy is empty, then the shield needs to cooldown.
        private void Drain(float e);

        // Adds energy back to the shield.
        // If the energy exceeds max then cap it and clear the cooldown flag
        private void Charge(float e);
    }
}
```

### Update()
```c#
public void Update()
{
    if(active && !charging)
    {
        Drain(Time.deltaTime);
    }
    else if(charging)
    {
        Charge(Time.deltaTime);
    }
    else
    {

    }
}
```

### Usage
#### From `GeoObject.FlameOn()`
```c#
if (!shield.active)
{
    shield.TurnOn();
    rend.material.EnableKeyword("_EMISSION");
    geoColorLerpCounter = 0f;
    trail.enabled = false;
}
```
#### From `GeoObject.FlameOff()`
```c#
public void FlameOff()
{
    if (shield.active)
    {
        shield.TurnOff();
        rend.material.DisableKeyword("_EMISSION");
        trail.enabled = true;
        shieldLerpCounter = 0;
        newShieldColor = Random.ColorHSV(0f, 1f, 1f, 1f, 0.5f, 1f);
    }

    shield.Charge(Time.deltaTime);
}
```
#### From `UI`
```c#
GameObject player = GameObject.FindWithTag("Player");
IGeo p = player.GetComponent<PlayerController>();
Shield shieldCopy = p.GetShield();
float fillPercent = shieldCopy.GetPercent();
```