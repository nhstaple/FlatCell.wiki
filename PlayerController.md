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
    class PlayerController : DotObject
    {
        [SerializeField] Vector3 SpawnLocation = new Vector3(0, 25, 0);

        /** Script variables **/
        [SerializeField] public bool EnableBoost = false;
        private float modifiedSpeed;
        // Added to track the 3 moves we can use
        private int weaponSelect;

        /** Evolution variables **/
        private float initSpawnOffset;
        private bool GrowFlag = false;

        new private void Start()
        {
            // Call parent class's method.
            base.Start();

            prevPos = SpawnLocation;
            weaponSelect = 1;
            initSpawnOffset = ProjectileSpawnOffset;
            this.color = Color.clear;
        }

        void Awake()
        {
            transform.position = new Vector3(0, 25, 0);
            transform.localScale = new Vector3(25, 25, 25);
        }

        new void Update()
        {
            base.Update();
            gameObject.GetComponent<Rigidbody>().velocity = Vector3.zero;
            /*
            if(transform.localScale.x <= 25 && GrowFlag)
            {
                transform.localScale += new Vector3(0.1f, 0.00f, 0.0f);
                if(transform.localScale.x >= 25)
                {
                    GrowFlag = false;
                }
            }
            else if(transform.localScale.x >= 5 && !GrowFlag)
            {
                transform.localScale -= new Vector3(0.1f, 0.00f, 0.0f);
                if (transform.localScale.x <= 5)
                {
                    GrowFlag = true;
                }
            }

            // Check for incremental evolution.
            if (GetScore() >= 25)
            {
                transform.localScale = new Vector3(50, 1, 1);
                SpawnOffset = initSpawnOffset + 15;
            }
            else
            {
                transform.localScale = new Vector3(25 + killHistory["Dot"], 25 - killHistory["Dot"], 25 - killHistory["Dot"]);
                SpawnOffset = initSpawnOffset + (int)killHistory["Dot"];
            }
            */

            modifiedSpeed = Speed;

            if (Input.GetButton("Jump") && EnableBoost)
            {
                modifiedSpeed *= BoostFactor;
                trail.widthMultiplier = BoostFactor;
            }
            else if (Input.GetButton("Fire2") && !shield.IsCharging())
            {
                Debug.Log("Flame On, Flame On!");
                // Shields on.
                FlameOn();
            }
            else if (Input.GetButton("Fire1") && !shield.active)
            {
                // Fire me matey!
                Shoot(ProjectileSpawnOffset);
            }
            else
            {
                // Debug.Log("Oh man I need some water.");
                // Shields off.
                FlameOff();
                if (trail.widthMultiplier >= 1.0f)
                {
                    trail.widthMultiplier -= Time.deltaTime * trailDecay;
                }
            }

            if (Input.GetButtonDown("SortWeapon"))
            {
                Debug.Log("Switching Weapons");
                SwitchWeapon();
            }
            movementDirection = new Vector3(Input.GetAxis("Horizontal"), 0.0f, Input.GetAxis("Vertical"));
            MoveTo(transform.position + movementDirection * modifiedSpeed, movementDirection, modifiedSpeed * Time.deltaTime);
        }

        void SwitchWeapon()
        {
            if (weaponSelect == 1)
            {
                weaponSelect = 2;
                Debug.Log("Switching to Weapon 2");
            }
            else if (weaponSelect == 2)
            {
                weaponSelect = 3;
                Debug.Log("Switching to Weapon 3");
            }
            else if (weaponSelect == 3)
            {
                weaponSelect = 1;
                Debug.Log("Switching to Weapon 1");
            }

        }

    }
}
```