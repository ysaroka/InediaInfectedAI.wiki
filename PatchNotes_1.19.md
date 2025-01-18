### ☑️ 1) *

### ☑️ *) Fixes:
- The chance of inflicting deep wounds with empty hands by one player on another is significantly reduced. Also now, when receiving damage to the head, the chance of sustaining a deep wound increases by 3 times.
- Fixed a type conversion error that caused pain system multipliers to round to whole numbers in hints.
- The vanilla sound position for doors in the building "land_mil_atc_small" has been fixed, allowing infected to break down doors in this building.
- Sometimes, possibly due to mods interfering with the character respawn process or server issues during restarts, Inedia debuffs would persist for players after death and respawn because the server did not recreate the PlayerBase object. Now, upon a player's death, Inedia debuffs are cleared, which theoretically should prevent such situations.
- Now, the infected cannot throw projectiles when they are underwater.
- The character can no longer receive deep wounds from a collision with a vehicle or a grenade if the damage dealt per hit is less than 3%.
