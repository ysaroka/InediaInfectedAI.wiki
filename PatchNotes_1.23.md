### ☑️ 1) Major changes in the smell mechanics to add immersion and realism.
If you have the parameter _Zombies.SmellsHandlerIsActive_ disabled, meaning the smell mechanics are turned off, then this update item is not relevant to you and can be skipped. Or you can try the updated mechanic, which has become slightly more realistic and should no longer cause strange situations where it seemed like the infected saw or heard the player through a wall, even when the player wasn't moving.

Now, about the change itself.

The smell mechanics as they were before were not very realistic because, instead of actually searching for the player, the infected essentially just walked straight to the player and found them.

To prevent this from happening, the parameter _Zombies.SmellsChaseMultiplier_ was added:
https://github.com/ysaroka/InediaInfectedAI/wiki/Description#zombiessmellschasemultiplier

Its purpose is that after detecting the player, the infected starts searching not exactly at the player’s position but at one of the points located between the player and the infected, thereby creating the appearance of a genuine search. By default, this parameter is set to `0.6`. If you want to revert to the old mechanic, where infected would go straight to the player after detection, you can set this parameter to `1`.

Additionally, the parameter _Zombies.SmellsSphereRadius_ was split into two parameters: _Zombies.SmellsSphereRadiusInCalmMode_ and _Zombies.SmellsSphereRadiusInSearchMode_. This means infected will now bother players much less in calm mode, allowing stealth to be used more often, but at the same time they have become much more dangerous in terms of smell detection in search mode. ⚠️ Please note that if you previously configured the _Zombies.SmellsSphereRadius_ parameter for different types of infected, it will no longer work after this update. You will need to split it into the two aforementioned parameters for the different modes of these infected.

In fact, all these changes to the smell system, which might seem like a nerf, are actually a prelude to a mechanic I plan to add once I have a bit more time. I won’t go into all the details, but the essence is to make infected in search mode much more dangerous when it comes to detecting players than they are now, because search mode is essentially the infected’s high-alert state. This will eliminate some current exploits, such as clearing military locations by shooting near the object to lure infected out without killing or risk. Soon, making such shots and triggering infected into search mode will be a very risky move for both the shooter and anyone nearby.

### ☑️ 2) Improved compatibility between the "DayZ Horse" mod and the projectile-throwing functionality.
Since the player model has no collision with projectiles while on horseback, the projectiles would pass through the player without dealing any damage. And because the projectiles were aimed at the player’s head, they rarely hit the horse itself, which ultimately made throwing weapons almost useless against mounted players.

As a result, a fix was implemented: infected will now throw projectiles at the horse's neck and chest, significantly increasing the chances of hitting the horse even at speed. Since there is still no collision between the projectiles and the player, when a projectile hits the horse, the player now has a 50% chance of taking damage from the hit.

Thus, surviving on horseback near a crowd of infected throwing projectiles will now become quite difficult (I’d say extremely difficult, based on test results).

A projectile parameter _Parameters.ThrowConditionAllowThrowingToHorsePlayers_ was also added, allowing you to disable throwing any projectile at players on horses:
https://github.com/ysaroka/InediaInfectedAI/wiki/Description#parametersthrowconditionallowthrowingtohorseplayers

Thanks to this parameter, you can disable the infected’s ability to throw projectiles at players on horseback, while still keeping the projectile-throwing functionality in all other cases. Or, on the contrary - if the whole projectile-throwing mechanic annoys you, but players on horses annoy you even more 😂 - you can enable _Parameters.ThrowConditionAllowThrowingToHorsePlayers_ parameter for the projectile (e.g., for "GarbageIfPlayerOnObstacle") while disabling the infected’s ability to throw projectiles at regular players using the _Parameters.ThrowConditionAllowThrowingToPlayers_ parameter. These parameters are independent of each other and treat players on horseback and on foot as separate entities.

### ☑️ 3) A new sub-parameter _AddOnlyToPlayers_ has been added for parameter _Zombies.DiseasesToPlayerAgents_.
For disease agents transmitted by infected during player attacks (configured in parameter _Zombies.DiseasesToPlayerAgents_), a sub-parameter _AddOnlyToPlayers_ was added, allowing transmission only to real players, ignoring NPCs and bots.
https://github.com/ysaroka/InediaInfectedAI/wiki/Description#zombiesdiseasestoplayeragents

### ☑️ 4) A new section related to stamina damage has been added to the compatibility guide with Terje mods.
https://github.com/ysaroka/InediaInfectedAI/wiki/Compatibility-with-Syberia-Project-2#%EF%B8%8F-6-disabling-inedia-damage-from-infected-to-player-stamina

### ☑️ *) Fixes:
- The DayZ developers increased the vanilla ranged damage to the body of infected by about `40%` in update `1.28`. Since "InediaInfectedAI" damage is based on vanilla damage, this also affected it. Therefore, the new `1.42` multiplier for ranged damage to the torso was overridden back to `1` in the vanilla config.
- In `DayZ 1.28`, the collision handling trigger in `ItemBase` unexpectedly started working, which broke the condition that prevented creatures from taking damage from their own thrown projectiles. While this didn’t significantly affect vanilla infected, it had a major impact on modded creatures with enlarged hitboxes - they were essentially killing themselves by throwing projectiles straight into their own heads. This issue has now been fixed.
- Now, if any mod makes the infected friendly toward the player or NPCs, Inedia-irritants will no longer trigger. For example, previously, if you tried to enter invisibility mode using "VPPAdminTools", the infected would stop attacking you but would still react through the Inedia-irritants, including smells. Now, in that mode, they will completely ignore the player — including their gunshots, and so on. The same applies to various mods that added a friendly mode under certain conditions, such as wearing a specific mask, being at a certain stage of the Z-virus, or using a particular drug.
- Campfire fire now also deals pain damage to the character. Accordingly, a new parameter _Players.FireDamagePainMultiplier_ has been added, allowing you to adjust the multiplier of this damage.
- The logic of the _SuppressorShotCooldownSeconds_ parameter has been improved. Previously, there was no point in setting this value below `1` second, as the trigger for agitating the infected couldn’t be activated more than once per second. Now, however, the parameter works correctly with values below `1` second, allowing you to fine-tune the irritation caused by suppressor noise - for example, making the infected react only during burst fire with a suppressor by setting this parameter to a low value, such as `0.3`. The functionality of irritating the infected with gunfire has also been slightly optimized - the frequency of irritation events per unit of time has been reduced, which should have a positive impact on performance.
- Fixed an issue where infected sometimes didn’t throw projectiles at certain types of vehicles because the vanilla vehicle coordinates were slightly underground, causing the condition for detecting a target on an obstacle to fail. It may have also affected projectile throws by infected when the player was underground inside certain mapping objects.
- A minor optimization of the functionality for handling damage from thrown projectiles to vehicles (the influence of the _Zombies.AttackCarPlayersDistanceMeters_ parameter on throwable projectiles has been removed).
- Now, if an infected strikes a vehicle with a melee attack, the sound of a heavy hit will only play if the damage exceeds `3%`. In other cases, a light hit sound will be played. This adds a bit more realism when hitting vehicles with high protection.
- The default value of the parameter _Vehicles.CollisionsSoundThreshold_ has been changed to `50 km/h`, as it is unlikely that a loud sound of vehicle destruction from colliding with an infected body would occur at lower speeds.
- Fixed a bug where infected that jumped onto user vehicles or objects were unable to jump off.
- Fixed an issue in the "StuckJumpHandler" functionality that allowed infected to jump through the geometry of certain objects. The bug was most noticeable with train cars - in chase mode, infected could jump into a car through its walls and attack the player. This behavior has been fully prevented.
- Fixed an issue where injuries (deep wounds, gunshot wounds, internal bleeding) would still occur even when the _Zombies.PainToPlayer#LIMB#Multiplier_ was set to "0".
- Compatibility issues between the Inedia pain system and "Namalsk Survival" as well as other mods that monopolize vanilla character recovery methods have been fixed. These issues previously caused certain Inedia medicine modifiers (such as HP restoration, blood recovery, bone regeneration, etc.) to stop working.
- A flaw was corrected that prevented a hemostatic bandage from treating a scratch. Obviously, that’s a bit silly, but the option should still be there 😂.

You can always check what has changed in the default configuration file, which is updated after each modification update:
https://github.com/ysaroka/InediaInfectedAI/wiki/Default-configuration-file
