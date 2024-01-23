* [I set some parameters in configuration file, but server ignores them](#i-set-some-parameters-in-configuration-file-but-server-ignores-them)
* [Problems after installation/Server FPS drop](#problems-after-installationserver-fps-drop)
* [Where can I view the default configuration file?](#where-can-i-view-the-default-configuration-file)
* [How to make zombies less sensitive to player noise?](#how-to-make-zombies-less-sensitive-to-player-noise)
* [The infected can hear the silencer shot very well. Why is that?](#the-infected-can-hear-the-silencer-shot-very-well-why-is-that)
* [Key card doors can be opened using the quiet door opening function and can also be kicked in by the infected. How to fix it?](#key-card-doors-can-be-opened-using-the-quiet-door-opening-function-and-can-also-be-kicked-in-by-the-infected-how-to-fix-it)
* [How does the logic of vehicle attack work?](#how-does-the-logic-of-vehicle-attack-work)
* [Strong bosses and mutants on my server are dying from bleeding, how can I adjust this?](#strong-bosses-and-mutants-on-my-server-are-dying-from-bleeding-how-can-i-adjust-this)
* [How does the blood and bleeding system work?](#how-does-the-blood-and-bleeding-system-work)

***

### I set some parameters in configuration file, but server ignores them

If there is an parse error in configuration file, the server will ignore all parameters from the configuration file and will use the default parameters.

If for some reason server ignores parameters from configuration file - check content of the config file using:

JSON validator: https://jsonlint.com

Just copy contents of the file, paste it into text area and click "Validate JSON" button, the validator will output errors if there are any.

Also be sure to check the server crash report, as the online validator cannot detect parameter type mismatch errors:

`%DayZserverDir%/profiles/crash_*.log`

***

### Problems after installation/Server FPS drop

Usually, after installing new mods or game updates, admins wipe the server, because the game gets access to context variables on a sequential basis. When installing new mods, the sequence is broken and mods may either break or behave strangely.

I have also observed that variables marked for synchronization between the client and the server change their values randomly.

I don't know why this happens, perhaps there is again some saved access sequence, or maybe for some other reason. And these are only the known issues with variables. This is the architecture of the game, and nothing can be done about it.  Naturally, due to such random changes in variables after installing a mod, something may break, something may start working slowly, and conflicts may arise.

At the moment, one thing is clear - server wiping after installing a new mod solves all these potential problems.

If you don't wipe server, then it's lottery. If you're lucky, nothing will break.

So, if you have encountered any issue, asserting its existence can only be done if you wiped the server after installing the mod and subsequently did not install any other mods without wiping.

To wipe, you need to delete the directory:

`%DayZserverDir%\mpmissions\map.name\storage_1`

Naturally, for testing and issue identification, the wipe must be done on test server, since this will **DESTROY ALL PLAYERS DATA**.

***

### Where can I view the default configuration file?

If you've changed a parameter and want to revert it back without deleting the current configuration file, you can check the current configuration file with default values [here](Default-configuration-file). It gets updated after each modification update.

***

### How to make zombies less sensitive to player noise?

In this modification, zombies can react to player noise and enter search mode through multiple methods:

1. Reacting to player's vanilla noise;
2. Reacting to the irritant specific to this mod, activated by the player when moving every 5 seconds, with a radius that depends on the type of movement;

In the first case, you can try adjusting the  "[Players.NoiseMultiplier*](Description#playersnoisemultiplierday)" and "[Players.NoiseMultiplierCrouch*](Description#playersnoisemultipliercrouchday)" parameters.

This multipliers is not dependent on the zombie type and only modifies the vanilla sounds produced by the player. The default value in the vanilla version of the game is "1". In this modification, the default value is set to "2" for all states except crouching (which means that the vanilla noise produced by the player is twice as loud, and consequently, zombies react to this vanilla player noise twice as effectively as in the standard version of the game), and "1" for the crouching state, indicating that a player in the crouching state produces the same noise as in the vanilla game.

For the second case, there is a flexible configuration for the response of any zombie type to the sound of footsteps during different player movement types.

You can try configuring the response of specific zombies to footsteps using the parameters [Zombies.ReactFootsteps*](Description#zombiesreactfootstepsjogdaynoise). This functionality is not related to the vanilla mechanics but is part of the irritant mechanics of this mod, so it is separate from the aforementioned _Players.NoiseMultiplier*_ and should be adjusted independently.

***

### The infected can hear the silencer shot very well. Why is that?

First of all, you need to realize that there are several irritants that you might have confused with the reaction of infected to a shot from a silencer:
* Reaction to the fall of another infected's body (about 15 meters radius from where the body falls by default);
* Reaction to the fall of the bullet if you shoot into a bush, ground or wall - the infected hear it well and react;

If it's not about these irritants, consider how the vanilla mechanics of infected irritation work. In vanilla mechanics, zombies have a cumulative irritation scale. If you shoot with a silencer too often - it will reach a critical level and irritation will occur. Try to shoot once every 5 seconds - and there will be no problems, because the irritation scale is lowered if there are no sounds.

My trigger reacts to vanilla irritation mechanic and triggers when the infected's mindstate changes from CALM to ALERTED/DISTURBED and the infected has a target.

If in a vanilla game you shoot 3-4 times very quickly with a silencer, this is exactly what will happen.

The MKII and AS VAL are the quietest weapons in the game, so they raise the infected's irritation scale very slowly, however if you fire the MKII long like a machine gun they will react the same way, well, maybe the irritation radius will be a little smaller.

After the irritation happens - in my modification they run to the source of irritation, in vanilla they can run in different directions, so they don't run to you and you don't have the whole city of infected. That's the difference.

But they get irritated in both cases.

To prevent the entire infected city from flocking to you after such shots, you can try adjusting the "[Zombies.ReactVanillaMindstateChange](Description#zombiesreactvanillamindstatechange)" parameter. Learn how it works by clicking the link. However, I do not recommend setting its value below "0.3".

***

### Key card doors can be opened using the quiet door opening function and can also be kicked in by the infected. How to fix it?

Currently, InediaInfectedAI supports the following modifications that add doors with keycards: DNA Keycards, Custom Keycards, KeyCard-Rooms. If you are using them, you probably won't encounter any issues, and you can proceed without further reading. If you encounter any issues with these modifications, please submit a report.

As for other modifications - InediaInfectedAI doesn't have information about custom doors to exclude them.

So custom doors locked with a key card - will open with the quiet door opening feature.

In this case, it depends on the modification that adds custom doors and how it closes these doors. If this modification closes them with a lock pick - then everything will be fine, because the function of quiet door opening - does not open doors closed with a lock. If it uses its own mechanisms for closing doors, InediaInfectedAI does not know anything about such mechanisms, and therefore such doors will be opened by the quiet door opening function.

In order for the quiet door opening function not to work for such doors, a special parameter [Players.QuietDoorOpeningMechanicRestrictedBuildings](Description#playersquietdooropeningmechanicrestrictedbuildings) has been created, allowing their exclusion.

In extreme case - you can completely disable the function of quiet door opening for all server doors with the following parameter: [Players.QuietDoorOpeningMechanicIsActive](Description#playersquietdooropeningMechanicisactive)

As for the situation where the infected are kicking in key-card locked doors.

As mentioned above, InediaInfectedAI knows nothing about such doors. The exclusion of such doors can be done by the server owner using a configuration parameter specifically introduced for this purpose: [Zombies.BreakingDoorsRestrictedDoors](Description#zombiesbreakingdoorsrestricteddoors)

***

### How does the logic of vehicle attack work?

Damage to a vehicle can be of two types:
* Damage from collisions with entities;
* Damage from entity strikes;

**Damage from collisions with entities.**

Damage is distributed randomly among the vehicle's components. Initially, protective elements of the vehicle (such as bumpers, fenders, and the hood) take the damage. Only after these elements are completely destroyed, damage is applied to important components of the vehicle (engine, radiator, car battery, spark plug, fuel tank, etc.).

Protective elements essentially act as the vehicle's armor, which must be maintained in good condition to prevent damage to important vehicle components.

Vehicle doors, including the rear door, are not damaged in collisions with entities and are neither protective nor important components. However, they play a crucial role in player protection, which will be explained below.

**Damage from entity strikes.**

In this case, the entity is searching for a player to attack within the radius of _Zombies.AttackCarPlayersDistanceMeters_ meters.

If the player is found and there are no doors in the path to the player, the player is attacked.

If there are doors in the path to the player and there is glass on the doors, the door glass is attacked first, and only after that, the door and the player. The door itself plays a crucial role in protecting the player because if the door is not destroyed, there is a _Zombies.AttackCarDoorChancePercent_% chance that the damage intended for the player will be redirected to the door, damaging it.

If the door is destroyed, the player will receive damage with a 100% probability.

If no players are detected around the entity, all possible elements of the vehicle within _Zombies.AttackCarElementsDistanceMeters_ meter radius are considered for attack. Elements are attacked based on the collision logic described above, starting with protective elements and then important ones.

***

### Strong bosses and mutants on my server are dying from bleeding, how can I adjust this?

There are several ways to address this issue.

You can disable the bleeding system for the specific boss/mutant by setting the parameter _Zombies.BloodHandlerIsActive_ to "0".

If you don't want to disable the bleeding system, you can try increasing the blood volume with _Zombies.BloodVolumeMl_. The default value for a regular zombie is 5000 ml. Depending on the boss's strength, you can set it to 10000, 20000, or even 30000, and the boss/mutant will bleed for a much longer time.

Alternatively, you can reduce _Zombies.BloodLossRateMaxMl_. The default value is 50 ml, which means that regardless of injuries, the bleeding rate cannot exceed 50 ml. Set it to 20 ml or even 10 ml, and the boss will bleed very slowly.

You can find information on how to configure the parameter for different types of zombies [here](Description#configuration-options).

More information on how the blood and bleeding system works can be found [here](#how-does-the-blood-and-bleeding-system-work).

***

### How does the blood and bleeding system work?

It's quite simple.

Unlike players, entities have only one parameter, which is the bleeding rate in seconds.

The initial blood volume (liters) in an entity is determined based on its weight:

`WeightKG * 0.07`

For regular infected, it's approximately 5000 ml, for a bear, it's 11000 ml, deer - 14000 ml, cow - 40000 ml.

After taking damage from a weapon that causes bleeding, the bleeding rate per second is determined by the formula:

`BleedingRatePerSecond = DamageTakenHP * 0.3`

Upon receiving the next hit, the existing bleeding rate is increased by the value determined by this formula.

If after taking damage, the bleeding rate is lower than _Zombies.BloodLossRateMinMl_, it's set to _Zombies.BloodLossRateMinMl_.

If after taking damage, the bleeding rate becomes higher than _Zombies.BloodLossRateMaxMl_, it's set to _Zombies.BloodLossRateMaxMl_.

Every second, the bleeding rate decreases by _Zombies.BloodLossRateRegenMl_, meaning the wounds are healing.

**Let's look at an example:**

An infected entity takes 30HP damage from a CZ75 pistol.

It starts bleeding at a rate of `30HP * 0.3 = 10 ml/sec`.

Then, it's immediately hit for another 25 HP, so the bleeding rate becomes:

`10 ml/sec + 25HP * 0.3 = 17.5 ml/sec`

Consequently, the entity loses 17.5 ml of blood every second.

And wounds heal every second, subtracting _Zombies.BloodLossRateRegenMl_ from this value. By default, it's set to 0.2 ml, so with default settings, the current wounds will heal in:

`17.5 / 0.2 = 87.5 seconds`

If an entity or infected loses more than **40%** of its blood within this time, they will die.

If an animal loses more than **30%** of its blood, it will switch to a trot, allowing players to catch or run away from it without sprinting.

If an infected loses more than **20%** of its blood, it won't be able to run quickly.
If an infected loses more than **30%** of its blood, it won't be able to run at all, only move at a walking pace. It also won't be able to jump, break doors, and its attacks will be half as strong.

The _Zombies.DamageToZombie*Multiplier_ defense parameters do not affect the weapon damage (DamageTakenHP) used in the above formulas.

Speed reduction will not work if _Zombies.SpeedHandlerIsActive_ is disabled ("0").

***