### ☑️ 1) XXX
*

### ☑️ *) Fixes:
- Fixed an issue where infected sometimes didn’t throw projectiles at certain types of vehicles because the vanilla vehicle coordinates were slightly underground, causing the condition for detecting a target on an obstacle to fail. It may have also affected projectile throws by infected when the player was underground inside certain mapping objects.
- The default value of the parameter _Vehicles.CollisionsSoundThreshold_ has been changed to 50 km/h, as it is unlikely that a loud sound of vehicle destruction would occur at lower speeds.
