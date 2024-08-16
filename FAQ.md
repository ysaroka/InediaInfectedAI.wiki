* [Is there a guide for initial configuration? Where can I find the configuration options related to the functionality I need?](#is-there-a-guide-for-initial-configuration-where-can-i-find-the-configuration-options-related-to-the-functionality-i-need)
* [I set some parameters in configuration file, but server ignores them](#i-set-some-parameters-in-configuration-file-but-server-ignores-them)
* [Where can I view the default configuration file?](#where-can-i-view-the-default-configuration-file)
* [How to make zombies less sensitive to player noise?](#how-to-make-zombies-less-sensitive-to-player-noise)
* [The infected can hear the silencer shot very well. Why is that?](#the-infected-can-hear-the-silencer-shot-very-well-why-is-that)
* [Infected deal damage through blocking. How can this be configured?](#infected-deal-damage-through-blocking-how-can-this-be-configured)
* [Is there a way to make infected and NPCs (AI Bots) friendly towards each other?](#is-there-a-way-to-make-infected-and-npcs-ai-bots-friendly-towards-each-other)
* [Infected walk in water and underwater. How can this be fixed?](#infected-walk-in-water-and-underwater-how-can-this-be-fixed)
* [How to change the damage of players clothing by projectiles thrown by infected and players?](#how-to-change-the-damage-of-players-clothing-by-projectiles-thrown-by-infected-and-players)
* [Key card doors can be opened using the quiet door opening function and can also be kicked in by the infected. How to fix it?](#key-card-doors-can-be-opened-using-the-quiet-door-opening-function-and-can-also-be-kicked-in-by-the-infected-how-to-fix-it)
* [How does the logic of vehicle attack work?](#how-does-the-logic-of-vehicle-attack-work)
* [How to configure the projectile throwing system?](#how-to-configure-the-projectiles-throwing-system)
* [When dealing damage, the infected stun the player and apply various debuffs. How can I configure this?](#when-dealing-damage-the-infected-stun-the-player-and-apply-various-debuffs-how-can-i-configure-this)
* [How does the player pain system work?](#how-does-the-player-pain-system-work)
* [How to affect the Inedia pain system with custom medicines and statuses from other mods?](#how-to-affect-the-inedia-pain-system-with-custom-medicines-and-statuses-from-other-mods)
* [Strong bosses and mutants on my server are dying from bleeding, how can I adjust this?](#strong-bosses-and-mutants-on-my-server-are-dying-from-bleeding-how-can-i-adjust-this)
* [How does the blood and bleeding system work?](#how-does-the-blood-and-bleeding-system-work)
* [Strong bosses and mutants on my server get attack and speed debuffs from damage, how can I adjust this?](#strong-bosses-and-mutants-on-my-server-get-attack-and-speed-debuffs-from-damage-how-can-i-adjust-this)
* [How does the injury and debuff system work?](#how-does-the-injury-and-debuff-system-work)

***

### Is there a guide for initial configuration? Where can I find the configuration options related to the functionality I need?

You can find a detailed guide on the initial configuration [here](Configuration-guide).

If the server is ignoring your configuration parameters, please refer to [this FAQ item](#i-set-some-parameters-in-configuration-file-but-server-ignores-them).

***

### I set some parameters in configuration file, but server ignores them

If there is an parse error in configuration file, the server will ignore all parameters from the configuration file and will use the default parameters.

If for some reason server ignores parameters from configuration file - check content of the config file using:

JSON validator: https://jsonlint.com

Just copy contents of the file, paste it into text area and click "Validate JSON" button, the validator will output errors if there are any.

Also be sure to check the server crash report, as the online validator cannot detect parameter type mismatch errors:

    %DayZserverDir%/profiles/crash_*.log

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

### Infected deal damage through blocking. How can this be configured?

First and foremost, it's important to understand that block penetration animation does not signify regular health damage, it can occur due to shock damage in block, a chance to inflict bleeding on a blocked hit, or from receiving pain damage in block (InediaInfectedAI pain/injury system, parameters _Zombies.PainToPlayer*InBlockMultiplier_).

However, if default modification settings are used, infected indeed penetrate blocks, but any damage/shock damage/pain damage dealt is halved. Additionally, chances of inflicting various statuses (stunning, bleeding) are also halved.

Essentially, block penetration animation is not activated without reason. Without this animation, certain functionality of this mod regarding block penetration will not work (the handler PlayerBase.EEHitBy() simply won't return damage necessary for applying multipliers and calculating probabilities). Therefore, even if all damage to the block is disabled except, for example, shock damage, this mod activates the block penetration animation for it, as this animation is necessary for the functionality of dealing shock damage to the block, otherwise, it won't work.

If you are using a custom mod that applies statuses due to this animation and this animation interferes with its proper functioning, you can only disable it by turning off all types of damage to the block that trigger the block penetration animation. You can also disable it by turning off just one parameter, _Zombies.DamageToPlayerHandlerIsActive_, but in doing so, you'll lose all functionality of damage control to the player associated with this parameter.

Below are all the mechanics that depend on block penetration animation and activate it if they are active themselves:

The logic of block piercing animation appearance:

    Zombies.DamageToPlayerHandlerIsActive = 1
    AND
    (
        Zombies.DamageToPlayerInBlockHealthMultiplier > 0
        OR
        Zombies.DamageToPlayerInBlockShockMultiplier > 0
        OR
        (
            Zombies.DamageToPlayerBleedingHandlerIsActive = 1
            AND
            Zombies.DamageToPlayerInBlockBleedingChancePercent > 0
        )
        OR
        (
            Players.PainSystemIsActive = 1
            AND
            Zombies.PainToPlayerHandlerIsActive = 1
            AND
            (
                Zombies.PainToPlayerHeadInBlockMultiplier > 0
                OR
                Zombies.PainToPlayerArmsInBlockMultiplier > 0
                OR
                Zombies.PainToPlayerLegsInBlockMultiplier > 0
                OR
                Zombies.PainToPlayerTorsoInBlockMultiplier > 0
            )
        )
    )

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

### Is there a way to make infected and NPCs (AI Bots) friendly towards each other?

Yes, you can do it using parameter "[Zombies.FriendlyNPC](Description#zombiesfriendlynpc)", but not all mods introducing NPCs are available.

This parameter can be set not only for infected classes, but also for animals, meaning animals can be befriended with NPC and AI bots.

***

### Infected walk in water and underwater. How can this be fixed?

This is designed this way in this modification, they are allowed to build a path under any water.

It's toggled via the game config, so this mod cannot provide a setting for toggling it off.

However, you can modify the game configuration by connecting your mod with the following contents in config.cpp:

    class CfgPatches {
        class InediaInfectedAI_PathGraphFiltersNoWater {
            requiredAddons[] = {"InediaInfectedAI"};
        };
    };

    class PathGraphFilters {
        class ZombieAlerted {
            class Flags {
                include[] = {"walk", "door", "inside", "jump", "climb"};
            };
        };
    };


Alternatively, you can use [this mod](https://steamcommunity.com/sharedfiles/filedetails/?id=3119213010) (repackaging is allowed) that will do this for you.

***

### How to change the damage of players clothing by projectiles thrown by infected and players?

It's impossible to achieve through the configuration of this modification due to the specific implementation details of damage application in this modification. It utilizes the vanilla method of damage application, which calculates player clothing damage based on the ammo type provided. For all projectiles, it uses ammo "InediaInfectedAI_ThrowingProjectile", so by modifying the damage of ammo "InediaInfectedAI_ThrowingProjectile" in config.cpp, we can influence the degree of clothing damage caused to the player when hit by a projectile.

Due to the above-mentioned reasons, it's not possible to influence the damage of individual projectiles, it can only be adjusted universally for all projectiles, as they all use ammo "InediaInfectedAI_ThrowingProjectile".

To modify the damage caused by ammo "InediaInfectedAI_ThrowingProjectile", you need to create your own modification of config.cpp with the following content:

    class CfgPatches {
        class InediaInfectedAI_ThrowingProjectile {
            requiredAddons[] = {"InediaInfectedAI"};
        };
    };

    class CfgAmmo
    {
        class MeleeDamage;
        class InediaInfectedAI_ThrowingProjectile: MeleeDamage
        {
            class DamageApplied
            {
                class Health
                {
                    damage=10
                };
            };
        };
    };

Instead of "damage=10", you can specify any damage value greater than 0 and less than 30. The default damage is set to 10. It's advisable not to set it higher than 30, as hitting a player in the head could result in death, since the head has just over 30 hit points.

***

### Key card doors can be opened using the quiet door opening function and can also be kicked in by the infected. How to fix it?

Currently, InediaInfectedAI supports the following modifications that add doors with keycards: "DNA Keycards", "Custom Keycards", "KeyCard-Rooms", "Banov". If you are using them and you have an updated configuration file, you probably won't encounter any issues, and you can proceed without further reading. If you encounter any issues with these modifications, please submit a report.

As for other modifications - InediaInfectedAI doesn't have information about custom doors to exclude them.

**Thus, infected will be breaking down these doors.**

The exclusion of such doors for infected can be done by the server owner using a configuration parameter specifically introduced for this purpose: [Zombies.BreakingDoorsRestrictedDoors](Description#zombiesbreakingdoorsrestricteddoors)

**Regarding the quiet door opening function.**

By default, this feature is disabled in the modification, and no further action is required, and the text can be disregarded from this point.

However, if you intentionally enabled this feature, _Players.QuietDoorOpeningMechanicDisabledForOpening_ = 0, then custom doors locked with a key card - will open with the quiet door opening feature.

In this case, it depends on the modification that adds custom doors and how it closes these doors. If this modification closes them with a lock pick - then everything will be fine, because the function of quiet door opening - does not open doors closed with a lock. If it uses its own mechanisms for closing doors, InediaInfectedAI does not know anything about such mechanisms, and therefore such doors will be opened by the quiet door opening function.

In order for the quiet door opening function not to work for such doors, a special parameter [Players.QuietDoorOpeningMechanicRestrictedBuildings](Description#playersquietdooropeningmechanicrestrictedbuildings) has been created, allowing their exclusion.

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

### How to configure the projectiles throwing system?

First and foremost, you need to configure the projectiles themselves, their type, conditions of use, this is done using parameter [Zombies.ThrowingProjectiles](Description#zombiesthrowingprojectiles).

If you have an updated configuration file, then by default the following types of projectiles are already set up: "GarbageIfPlayerOnObstacle", "FlashGrenade", "HEGrenade", "GasGrenade", as well as some thematic projectiles. If you have an old configuration file or you deleted some projectiles, you can always find the default parameter values in the [default configuration file](Default-configuration-file).

After you have configured the projectiles or if you are satisfied with the default projectiles, you need to bind them to the infected. This is done using parameter [Zombies.ThrowingProjectilesHandlerProjectilesList](Description#zombiesthrowingprojectileshandlerprojectileslist).

If you have an updated configuration file, projectiles such as "GarbageIfPlayerOnObstacle" and some thematic projectiles will already be bound to the infected.
* "GarbageIfPlayerOnObstacle" is ground garbage (sticks, stones). This projectile is infinite, but they can only throw it when the player is on an obstacle. They also throw this projectile very often.
* Thematic projectiles consist of several projectiles depending on the infected locations (village, city, industrial zone, etc.). These projectiles are available only in limited quantities, with a 10% chance of throwing them and a 10-second cooldown even after an unsuccessful attempt. However, they can throw them even when the player is not on an obstacle. The damage, bleeding, or stun chance of these projectiles is determined by the type of thrown item and its weight. For example, a kitchen knife is more likely to cause bleeding when hitting a player, but it won't stun them, whereas a frying pan is more likely to stun a player without causing bleeding, whereas an axe is more likely to cause both bleeding and stun.

After binding the projectiles, or if you are satisfied with the default binding, the configured infected should start throwing the specified projectiles according to the conditions described in the projectile settings.

Since the same projectile, for example a stick, can cause different damage depending on the person who threw it, a multiplier [Zombies.ThrowingProjectilesHandlerDamageMultiplier](Description#zombiesthrowingprojectileshandlerdamagemultiplier) has been added. This global multiplier allows for adjusting the damage of all projectiles associated with the infected, thereby implementing the logic of damage alteration based on the infected's strength. By default, this parameter is already configured for infected groups "lowstr", "mediumstr", and "highstr".

You can also disable their ability to throw projectiles at vehicles using parameter [Zombies.ThrowingProjectilesHandlerVehiclesDamageMultiplier](Description#zombiesthrowingprojectileshandlervehiclesdamagemultiplier). Simply set the value of this parameter to "0".

Keep in mind that regardless of the conditions, the infected cannot make a throw more often than once every 3 seconds, and also cannot make a throw if the distance to the player exceeds 50 meters. This is done to save server FPS, reduce the distance of raycasts, and their quantity. He can also throw projectiles only in a state of chasing, otherwise he simply does not see the target.

Also, please note that damage from projectiles is not considered damage from infected, so all damage configuration multipliers of this mod will not affect this damage. This is done deliberately to avoid conflicts with mods that apply various statuses on damage from infected, such as virus Z, and these statuses should not be transmitted through projectiles.

If for some reason you are not satisfied with the projectile throwing system, or if another mod handles this mechanic and you want to disable it, you can do so using parameter [Zombies.ThrowingProjectilesHandlerIsActive](Description#zombiesthrowingprojectileshandlerisactive), simply set it to "0".

Within this mechanic, a pleasant bonus has been implemented: projectiles thrown by players at infected, animals or other players now deal damage to them. To disable this mechanic, you will need to deactivate the [Zombies.ThrowingProjectilesHandlerIsActive](Description#zombiesthrowingprojectileshandlerisactive) parameter for class "SurvivorBase":

    "ThrowingProjectilesHandlerIsActive": {
        "all": 1,
        "SurvivorBase": 0
    },

Alternatively, if you want to prevent infected from throwing projectiles but allow projectiles thrown by players to cause damage to infected, set this parameter as follows:

    "ThrowingProjectilesHandlerIsActive": {
        "all": 0,
        "SurvivorBase": 1
    },

***

### When dealing damage, the infected stun the player and apply various debuffs. How can I configure this?

**Stun mechanic.**

The purpose of this mechanic is to prevent players from easily engaging in close-quarters combat alone against a large number of infected. While facing a single infected may not pose much of a problem, dealing with three or more simultaneously may make players think twice before entering such a battle, just as they would in real life.

The essence of the mechanic is that when dealing damage, there is a chance that the infected may stun the player. The stun lasts for approximately a second, interrupting any player animation, whether it be climbing a ladder, reloading, entering a vehicle, block, or any other action, and deprives the player of the ability to do anything. Additionally, when stunned, the player is pushed away, potentially resulting in a fall from their elevated position.

The stun chance is adjustable in the parameters _Zombies.StunToPlayerChancePercent_ and _Zombies.StunToPlayerInBlockChancePercent_. Set the value of these parameters to "0" to disable this mechanic or choose a value that suits your preferences.

**Pain mechanic.**

When receiving damage to any part of the body (head, arms, legs, torso), the player incurs injuries (pain) that apply a specific debuff corresponding to that body part.

You can completely disable the pain system by setting the parameter _Players.PainSystemIsActive_ to "0".

Alternatively, you can customize pain system by increasing limb recovery time or reducing limb damage. You can read more about the player pain system [here](#how-does-the-player-pain-system-work).

If you want to disable the pain system for the damage that players receive from other players but leave it for damage from infected and animals, disable the parameter _Zombies.PainToPlayerHandlerIsActive_ for the class "SurvivorBase":

    "PainToPlayerHandlerIsActive": {
        "all": 1,
        "SurvivorBase": 0
    },

Please note that in the InediaInfectedAI modification, there is also damage from projectiles, which are separate entities themselves, inflicting damage and not affected by this parameter. To disable the pain inflicted by projectiles, it is necessary to set the projectile parameter _Parameters.TargetPainMultiplier_ to "0" for all projectiles.
The projectiles themselves are configured in the parameter [Zombies.ThrowingProjectiles](Description#zombiesthrowingprojectiles).

You can find information on how to configure the parameters for different types of entities [here](Description#configuration-options).

***

### How does the player pain system work?

When receiving shock damage to any limb (head, arms, legs, torso), the player incurs injuries (pain) that apply a specific debuff corresponding to that body part.

This can be any damage, damage from infected, from animals, from players, as well as from explosions (explosions always damage the head, and can also damage multiple limbs at the same time). Hitting walls and creatures with your bare hands will also cause damage to your hands, and falling from heights will cause damage to your legs.

When damage is received, the corresponding icon appears at the bottom right of the screen. The color of the icon changes depending on the intensity of the pain, ranging from yellow to red.

Each limb has a percentage of injury (pain) ranging from 0% to 100%. When an injury is sustained to a limb, the percentage increases.

The injury received by limbs depends on the character's armor, so it makes sense to wear a helmet and vest even on PvE servers to reduce pain and injuries. There is also the possibility to influence the resulting damage for any type of infected using multipliers, parameters _Zombies.PainToPlayer#LIMB#Multiplier_ and _Zombies.PainToPlayer#LIMB#InBlockMultiplier_. If you want to disable injury to a particular limb, simply set this multiplier to "0".

If you want to completely disable the pain system, set parameter _Players.PainSystemIsActive_ to "0".

If you want to disable the pain system for the damage that players receive from other players but leave it for damage from infected and animals, disable the parameter _Zombies.PainToPlayerHandlerIsActive_ for the class "SurvivorBase". Please note that in the InediaInfectedAI modification, there is also damage from projectiles, which are separate entities themselves, inflicting damage and not affected by this parameter. To disable the pain inflicted by projectiles, it is necessary to set the projectile parameter _Parameters.TargetPainMultiplier_ to "0" for all projectiles.
The projectiles themselves are configured in the parameter [Zombies.ThrowingProjectiles](Description#zombiesthrowingprojectiles).

Each limb naturally regenerates by 0.1% per second by default, but this can be adjusted using parameter _Players.PainHealingRatePerSecondPercent_. If you need to accelerate limb recovery (debuffs will be active for less time), simply increase the value of this parameter.

There are 3 levels of limb injury:
* Level 1 (yellow icon) - limb is injured from 10% to 30%;
* Level 2 (orange icon) - limb is injured from 30% to 50%;
* Level 3 (red icon) - limb is injured from 50% to 100%;

Depending on the level of damage, corresponding debuffs are applied to the limb:

**Head Damage**
* Level 1 (yellow icon):
    * With a 0.1% chance per second, the player hears auditory hallucinations (infected sounds, gunfire, bullet whizzes);
* Level 2 (orange icon):
    * With a 0.3% chance per second, the player hears auditory hallucinations;
    * Slight decrease in movement speed;
* Level 3 (red icon):
    * With a 0.5% chance per second, the player hears auditory hallucinations;
    * Medium decrease in movement speed;
    * _Players.BleedingChanceMultiplierWhenOverPainedLimbReceivingHits_ times increased chance of bleeding upon head damage;
    * If the percentage of head injury exceeds 90% after receiving damage, the character loses consciousness for a long time.

\* If the head injury level upon receiving head damage is >=1 - ambient sounds are muted by 70%, the player hears ringing in the ears, vision is blurred (for a duration of 2.5 to 10 seconds depending on the head protection and damage received), and movement speed is severely reduced (for a duration of 5 to 20 seconds depending on the head protection and damage received). The effects are activated no more than once every 60 seconds. Any of these effects can be turned off: _Players.TinnitusWhenHeadReceivingHits_, _Players.BlurWhenHeadReceivingHits_, _Players.SoundAttenuationWhenHeadReceivingHits_, _Players.MovementCoordinationImpairmentWhenHeadReceivingHits_.

\* Head cannot be injured by melee attacks if the player is in a block, in this case, all the damage is redirected to other parts of the body.

**Arms Damage**
* Level 1 (yellow icon):
    * Slight hand tremors when aiming;
    * Close combat damage reduced by 10%;
    * Cannot use combo attacks (combination attacks with frequent left mouse button presses);
    * The character's arms lower after a certain duration (a large amount of time) of aiming, which depends on the level of injury to the arms and the weight of the weapon;
* Level 2 (orange icon):
    * Slight decrease in movement speed;
    * Medium hand tremors when aiming;
    * Close combat damage reduced by 30%;
    * Cannot use combo attacks and heavy attacks (attacks with SHIFT key held);
    * Performing close combat attacks causes the character to receive minor shock damage;
    * The character's arms lower after a certain duration (a medium amount of time) of aiming, which depends on the level of injury to the arms and the weight of the weapon;
* Level 3 (red icon):
    * Medium decrease in movement speed;
    * Strong hand tremors when aiming;
    * Close combat damage reduced by 50%;
    * Cannot use combo attacks and heavy attacks (attacks with SHIFT key held);
    * Performing close combat attacks causes the character to receive minor shock damage;
    * The character's arms lower after a certain duration (a small amount of time) of aiming, which depends on the level of injury to the arms and the weight of the weapon;
    * The likelihood of bleeding increases by _Players.BleedingChanceMultiplierWhenOverPainedLimbReceivingHits_ times if a limb receives damage;
    * If the percentage of arms injury exceeds 90% after receiving damage, then if the character takes aim, he will lower his arms;

\* If the character is lying down, the debuff of lowering the weapon, as well as the debuff of tremors in the arms, do not apply.

\* If the percentage of arms injury exceeds 10%, there is a chance that a creature, when dealing damage to the player's arms, will disarm them (the chance is adjusted by parameters _Zombies.PainToPlayerArms\*DisarmMultiplier_).

**Legs Damage**
* Level 1 (yellow icon):
    * Medium decrease in movement speed;
* Level 2 (orange icon):
    * Significant decrease in movement speed and the character cannot sprint and jump over high obstacles;
    * Incurs minor shock damage while running;
* Level 3 (red icon):
    * Significant decrease in movement speed and the character cannot sprint and jump over high obstacles;
    * Incurs minor shock damage while running;
    * The likelihood of bleeding increases by _Players.BleedingChanceMultiplierWhenOverPainedLimbReceivingHits_ times if a limb receives damage;
    * If the percentage of leg injury exceeds 90% after receiving damage, the character incurs a fracture;

\* Pain from the injured legs does not drop below 80% if a fracture is active.

**Torso Damage**
* Level 1 (yellow icon):
    * 5% chance per second of completely draining stamina;
* Level 2 (orange icon):
    * Slight decrease in movement speed;
    * 10% chance per second of completely draining stamina;
* Level 3 (red icon):
    * Medium decrease in movement speed;
    * 15% chance per second of completely draining stamina;
    * The likelihood of bleeding increases by _Players.BleedingChanceMultiplierWhenOverPainedLimbReceivingHits_ times if a limb receives damage;
    * If the percentage of torso injury exceeds 90% after receiving damage, the character will be forced to crouch;

Notes:
* For the bleeding chance to increase by _Players.BleedingChanceMultiplierWhenOverPainedLimbReceivingHits_ times at level 3, parameters _Zombies.DamageToPlayerHandlerIsActive_ and _Zombies.DamageToPlayerBleedingHandlerIsActive_ must be enabled, along with the bleeding chance upon hit parameter _Zombies.DamageToPlayerBleedingChancePercent_ set to a value greater than zero.

If injury to any limb exceeds 90%, the player will take health damage at a rate of _Players.HealthDrainWithOverPainedLimbPerSecondPercent_ percent HP per second. The rate for multiple limbs is cumulative.

**Painkillers** and **Adrenaline** reduce limb damage (pain) percentage by 30% during their effect. And they also slightly restore the character's movement speed. Thus, previously almost useless painkiller tablets now become much more useful as they can slightly alleviate pain, thereby removing debuff symptoms.

**Morphine** reduces limb damage (pain) percentage by 100% during its effect, meaning it removes all debuffs.

If you have your own medical items and you want their effects to affect the Inedia pain system - read [this](#how-to-affect-the-inedia-pain-system-with-custom-medicines-and-statuses-from-other-mods).

Remember, these medications do not heal the limb but only temporarily reduce its injury (pain) level. After the medication's effect wears off, the pain will return (unless the limb naturally heals itself by that time).

If you want to keep the pain system and debuffs but only disable debuff badges, use parameter _Players.ShowPainBadges_.

There are also parameters that allow you to influence the characteristics of debuffs, you can read about them in the wiki documentation:
* [Players.HealthDrainWithOverPainedLimbPerSecondPercent](Description#playershealthdrainwithoverpainedlimbpersecondpercent)
* [Players.BleedingChanceMultiplierWhenOverPainedLimbReceivingHits](Description#playersbleedingchancemultiplierwhenoverpainedlimbreceivinghits)
* [Players.ShowPainBlur](Description#playersshowpainblur)
* [Players.UnconsciousWhenOverPainedHeadReceivingHits](Description#playersunconsciouswhenoverpainedheadreceivinghits)
* [Players.BreakOverPainedLegsWhenReceivingHits](Description#playersbreakoverpainedlegswhenreceivinghits)
* [Players.BreakOverPainedLegsWhenOtherFactors](Description#playersbreakoverpainedlegswhenotherfactors)
* [Players.CrouchWhenOverPainedTorsoReceivingHits](Description#playerscrouchwhenoverpainedtorsoreceivinghits)
* [Players.ArmsLowerWhenAimingWithInjuredArms](Description#playersarmslowerwhenaimingwithinjuredarms)
* [Players.ArmsLowerWhenOverPainedArmsReceivingHits](Description#playersarmslowerwhenoverpainedarmsreceivinghits)
* [Players.AuditoryHallucinationsWithPainedHead](Description#playersauditoryhallucinationswithpainedhead)
* [Players.TinnitusWhenHeadReceivingHits](Description#playerstinnituswhenheadreceivinghits)
* [Players.BlurWhenHeadReceivingHits](Description#playersblurwhenheadreceivinghits)
* [Players.SoundAttenuationWhenHeadReceivingHits](Description#playerssoundattenuationwhenheadreceivinghits)
* [Players.MovementCoordinationImpairmentWhenHeadReceivingHits](Description#playersmovementcoordinationimpairmentwhenheadreceivinghits)
* [Players.PainArmsWhenHitWithoutGloves](Description#playerspainarmswhenhitwithoutgloves)
* [Players.ShockIfRunsWithPainedLegs](Description#playersshockifrunswithpainedlegs)
* [Players.ShockIfAttackingWithPainedArms](Description#playersshockifattackingwithpainedarms)
* [Players.AllowPainFromGrenades](Description#playersallowpainfromgrenades)

***

### How to affect the Inedia pain system with custom medicines and statuses from other mods?

If you have your own medical items and you want their effects to affect limb pain just like vanilla morphine or painkillers do, simply override methods _InediaInfectedAI_Restrictions.PainSystem_MorphineEffectIsActive(...)_ or _InediaInfectedAI_Restrictions.PainSystem_PainkillersEffectIsActive(...)_ in your mod and return true if any of your effects are active:

    modded class InediaInfectedAI_Restrictions
    {
        override static bool PainSystem_PainkillersEffectIsActive(PlayerBase player)
        {
            if ( #your conditions# ) {
                // If the method returns true, it will be considered that the player is under the effect of painkillers.
                return true;
            }

            return false;
        }

        override static bool PainSystem_MorphineEffectIsActive(PlayerBase player)
        {
            if ( #your conditions# ) {
                // If the method returns true, it will be considered that the player is under the effect of morphine.
                return true;
            }

            return false;
        }
    }

By default, morphine and painkiller statuses do not heal limbs but only reduce their pain level by removing debuff symptoms.

However, if you need to heal limbs, use the method:

_PlayerBase.InediaInfectedAI_AddLimbPainPercent(string limb, float value, bool injuryActions)_:
* _limb_ => "head", "arms", "legs", "torso";
* _value_ => percentage, negative floating-point value for treatment;
* _injuryActions_ => false;

Call this method when the character consumes the item you need with the desired parameters.

***

### Strong bosses and mutants on my server are dying from bleeding, how can I adjust this?

There are several ways to address this issue.

You can disable the bleeding system entirely for the specific boss/mutant by setting the parameter _Zombies.BloodHandlerIsActive_ to "0".

If you don't want to disable the bleeding system entirely, you can try increasing the blood volume with _Zombies.BloodVolumeMl_. The default value for a regular zombie is 5000 ml. Depending on the boss's strength, you can set it to 10000, 20000, or even 30000, and the boss/mutant will bleed for a much longer time.

Alternatively, you can reduce _Zombies.BloodLossRateMaxMl_. The default value is 50 ml, which means that regardless of injuries, the bleeding rate cannot exceed 50 ml. Set it to 20 ml or even 10 ml, and the boss will bleed very slowly.

You can find information on how to configure the parameter for different types of zombies [here](Description#configuration-options).

More information on how the blood and bleeding system works can be found [here](#how-does-the-blood-and-bleeding-system-work).

***

### How does the blood and bleeding system work?

It's quite simple.

Unlike players, entities have only one parameter, which is the bleeding rate in seconds. Visually, it may seem like they have multiple bleedings, but in reality, "under the hood" they always have only one, and you can adjust the rate of this bleeding.

If you haven't changed the value of the _Zombies.BloodVolumeMl_ parameter - the initial blood volume (liters) in an entity is determined based on its weight:

`WeightKG * 0.07`

For regular infected, it's approximately 5000 ml, for a bear, it's 11000 ml, deer - 14000 ml, cow - 40000 ml.

After taking damage from a weapon that causes bleeding (the chance is determined from the vanilla ammo configuration "_CfgAmmo #AMMO# DamageApplied bleedThreshold_"), the bleeding rate per second is determined by the formula:

`BleedingRatePerSecond = (DamageTakenHealth * DamageTakenBlood) * 0.005`

_DamageTakenBlood_ - blood damage, which is determined from the vanilla configuration of the ammo that inflicts damage. Typically, it is equal to 100 for weapons capable of causing bleeding, but it depends on armor and distance to the target.

The _Zombies.DamageToZombie*Multiplier_ defense parameters do not affect the incurred damage used in the calculation.

Upon receiving the next hit, the existing bleeding rate is increased by the value determined by this formula.

If after taking damage, the bleeding rate is lower than _Zombies.BloodLossRateMinMl_, it's set to _Zombies.BloodLossRateMinMl_.

If after taking damage, the bleeding rate becomes higher than _Zombies.BloodLossRateMaxMl_, it's set to _Zombies.BloodLossRateMaxMl_.

Every second, the bleeding rate decreases by _Zombies.BloodLossRateRegenMl_, meaning the wounds are healing.

**Let's look at an example:**

An infected entity takes 30 Health and 100 Blood damage from a CZ75 pistol.

It starts bleeding at a rate of `30 * 100 * 0.005 = 15 ml/sec`.

Then, it's immediately hit for another 30 Health, so the bleeding rate becomes:

`15 ml/sec + (30 * 100 * 0.005) = 30 ml/sec`

Consequently, the entity loses 30 ml of blood every second.

And wounds heal every second, subtracting _Zombies.BloodLossRateRegenMl_ from this value. By default, it's set to 0.2 ml, so with default settings, the current wounds will heal in:

`30 / 0.2 = 150 seconds`

If an entity or infected loses more than **40%** of its blood within this time, they will die.

If an animal loses more than **30%** of its blood, it will switch to a trot, allowing players to catch or run away from it without sprinting.

If an infected loses more than **20%** of its blood, it won't be able to run quickly.
If an infected loses more than **30%** of its blood, it won't be able to run at all, only move at a walking pace. It also won't be able to jump, break doors, and its attacks will be half as strong.

With the _Zombies.BloodOnExplosiveDamageChancePercent_ parameter, you can adjust the chance that a creature will bleed when it takes damage from an explosion.

Damage reduction will not work if parameter _Zombies.DamageToPlayerHandlerIsActive_ is disabled.

Speed reduction will not work if parameter _Zombies.SpeedHandlerIsActive_ is disabled.

***

### Strong bosses and mutants on my server get attack and speed debuffs from damage, how can I adjust this?

There are several ways to address this issue.

You can disable the injury system entirely for the specific boss/mutant by setting the parameter _Zombies.InjuryHandlerIsActive_ to "0".

If you don't want to disable the injury system entirely, you can try increasing the amount of damage the infected needs to incur limb injury (parameters _InjuryHandlerDamageThresholdToInjury(Arm/Leg)_). By default, it is set to 30 HP, but you can adjust it to 500 HP, 1000 HP, and beyond.

You can find information on how to configure the parameter for different types of zombies [here](Description#configuration-options).

Alternatively, you can influence the effects of the debuffs themselves. You can read more about the effects and the injury system itself [here](#how-does-the-injury-and-debuff-system-work).

***

### How does the injury and debuff system work?

When taking sufficient damage to a limb, the infected incurs limb injury.

Injury occurs if the damage to the limb exceeds _Zombies.InjuryHandlerDamageThresholdToInjuryArm_ for arms and _Zombies.InjuryHandlerDamageThresholdToInjuryLeg_ for legs.

The parameter _Zombies.InjuryHandlerDamageThresholdToInjury(Arm/Leg)_ sets the damage that the arm/leg needs to accumulate to sustain an injury.

For example, if the infected arm receives several hits, one for 10 HP and another for 15 HP, and the value of this parameter is 20 HP, then the arm will be injured because (10 + 15) > 20.

The _Zombies.DamageToZombie*Multiplier_ defense parameters do not affect the incurred damage used in the calculation.

After a limb has been injured, the following debuffs are applied:
* If only one of the arms is injured, multiplier _Zombies.InjuryHandlerInjuredOneArmAttackMultiplier_ is applied to the damage (default - 0.5), multiplier _Zombies.InjuryHandlerInjuredOneArmBreakingDoorChanceMultiplier_ is applied to the door break chance (default - 0.5), multiplier _Zombies.InjuryHandlerInjuredOneArmStunChanceMultiplier_ is applied to the player's stun chance, introduced by the mechanics of parameters _Zombies.StunToPlayer*_ (default - 0.5), multiplier _Zombies.InjuryHandlerInjuredOneArmPainMultiplier_ is applied to the pain damage, introduced by the mechanics of parameters _Zombies.PainToPlayer*_ (default - 0.5), multiplier _Zombies.InjuryHandlerInjuredOneArmBleedingChanceMultiplier_ is applied to the player's bleeding chance, introduced by the mechanics of parameters _Zombies.DamageToPlayerBleeding*_ (default - 0.5);
* If both arms are injured, multiplier _Zombies.InjuryHandlerInjuredBothArmsAttackMultiplier_ is applied to the damage (default - 0.2), multiplier _Zombies.InjuryHandlerInjuredBothArmsBreakingDoorChanceMultiplier_ is applied to the door break chance (default - 0), multiplier _Zombies.InjuryHandlerInjuredBothArmsStunChanceMultiplier_ is applied to the player's stun chance, introduced by the mechanics of parameters _Zombies.StunToPlayer*_ (default - 0), multiplier _Zombies.InjuryHandlerInjuredBothArmsPainMultiplier_ is applied to the pain damage, introduced by the mechanics of parameters _Zombies.PainToPlayer*_ (default - 0), multiplier _Zombies.InjuryHandlerInjuredBothArmsBleedingChanceMultiplier_ is applied to the player's bleeding chance, introduced by the mechanics of parameters _Zombies.DamageToPlayerBleeding*_ (default - 0);
* If only one leg is injured, the speed of the infected is limited to _Zombies.InjuryHandlerInjuredOneLegSpeedLimit_ (default - 2.1) and multiplier of _Zombies.InjuryHandlerInjuredOneLegJumpHeightMultiplier_ is applied to the maximum jump height of the infected (default - 0.5);
* If both legs are injured, the speed of the infected is limited to _Zombies.InjuryHandlerInjuredBothLegsSpeedLimit_ (default - 1) and multiplier of _Zombies.InjuryHandlerInjuredBothLegsJumpHeightMultiplier_ is applied to the maximum jump height of the infected (default - 0);

It is possible to specify which of the infected limbs will be damaged upon its spawn (parameters _Zombies.InjuryHandlerSpawnWithInjured(OneArm|BothArms|OneLeg|BothLegs)ChancePercent_).

There is also an option to set the time in seconds, after which the limb of the infected will completely regenerate after being damaged (parameters _Zombies.InjuryHandlerRestoreInjured(Arm|Leg)AfterSeconds_).

With the _Zombies.InjuryHandlerInjuryOnExplosiveDamageChancePercent_ parameter, you can adjust the chance that a creature takes limb damage when it takes damage from an explosion.

Injury system works for animals too, but in a simplified form, only parameters _Zombies.InjuryHandlerIsActive_ and _Zombies.InjuryHandlerDamageThresholdToInjuryLeg_ are configurable. Accordingly, only one debuff works for animals - the speed limit on leg damage.

Damage reduction will not work if parameter _Zombies.DamageToPlayerHandlerIsActive_ is disabled.

The bleeding chance will not decrease if parameter _Zombies.DamageToPlayerBleedingHandlerIsActive_ is disabled.

Speed reduction will not work if parameter _Zombies.SpeedHandlerIsActive_ is disabled.

***
