### ☑️ *) A new section related to stamina damage has been added to the compatibility guide with Terje mods.
https://github.com/ysaroka/InediaInfectedAI/wiki/Compatibility-with-Syberia-Project-2#%EF%B8%8F-6-disabling-inedia-damage-from-infected-to-player-stamina

### ☑️ *) Fixes:
- Fixed an issue where infected sometimes didn’t throw projectiles at certain types of vehicles because the vanilla vehicle coordinates were slightly underground, causing the condition for detecting a target on an obstacle to fail. It may have also affected projectile throws by infected when the player was underground inside certain mapping objects.
- A minor optimization of the functionality for handling damage from thrown projectiles to vehicles.
- Now, if an infected strikes a vehicle with a melee attack, the sound of a heavy hit will only play if the damage exceeds 3%. In other cases, a light hit sound will be played. This adds a bit more realism when hitting vehicles with high protection.
- The default value of the parameter _Vehicles.CollisionsSoundThreshold_ has been changed to 50 km/h, as it is unlikely that a loud sound of vehicle destruction would occur at lower speeds.
- Fixed a bug where infected that jumped onto user vehicles or objects were unable to jump off.
