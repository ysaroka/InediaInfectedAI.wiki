# Configuration guide

This configuration guide contains comprehensive information on setting up the "InediaInfectedAI" modification. **If you didn't find something**, it is most likely because such mechanics **are not present** in the modification. The guide includes descriptions of all the existing mechanics in the modification, with links to the parameters that allow you to configure these mechanics, as well as providing links and information on how to adjust these parameters.

First, you need to add your SteamID to the administrators config to gain access to additional commands (entered in the game chat) and features of this mod. For instance, to be able to reload the mod config without restarting the server, or to receive information in the chat about the damage taken by a zombie/animal/survivor. Also, **in case of errors in the configuration file, you as an administrator will receive a message** about this in the game chat when logging into the server, ⚠ therefore, I strongly recommend making yourself an admin, as this will eliminate 99% of configuration-related troubleshooting and questions. Find out more on how to do this [here](Description#admin-privileges-and-commands).

[Here](Description#configuration-file) you can find information about the mod configuration file, its location, nuances of configuring it, possible errors and reasons why configuration parameters may be ignored, as well as nuances of updating the file to a new version.

If you've changed a parameter and want to revert it back without deleting the current configuration file, you can check the current configuration file with default values [here](Default-configuration-file). It gets updated after each modification update.

Now regarding its configuration...

First and foremost, it's important to understand that ⚠ **ANY** ⚠ _Zombies.*_ parameter (excluding the _Zombies.Groups_, _Zombies.CustomIrritants_ and _Zombies.ThrowingProjectiles_ configuration lists) can be configured for various types of zombies, while some parameters are also configurable for **animals** and **survivors**, as typically **indicated in the parameter description**. If the parameter description **doesn't specify** which creatures it applies to, it ⚠ **works only for infected and does not apply to survivors or animals** ⚠.

Instructions for configuring any parameter for different classes, base classes, as well as groups that zombies can be combined into, can be found [here](Description#configuration-options).

> Next, I will simply provide descriptions of the features and mechanics present in the modification and provide links to the parameters used to configure these features.

> By default, the majority of these features are enabled (unless stated otherwise) and balanced for hardcore gameplay. There is no need to manually enable or disable them unless a specific mechanic doesn't suit your preferences.

---
#### Door Break Mechanic
Settings for breaking doors, lockpicked doors, prohibiting the breaking of certain doors, and so on, are controlled by the parameters _Zombies.BreakingDoors*_. ⚠️ If your server uses custom doors opened by keycards - make sure to read [this FAQ item](FAQ#key-card-doors-can-be-opened-using-the-quiet-door-opening-function-and-can-also-be-kicked-in-by-the-infected-how-to-fix-it).
* [Zombies.BreakingDoors*](Description#zombiesbreakingdoorshandlerisactive)
* When attempting to open a door destroyed by infected, the player receives an informational message. With this parameter, you can customize the type of this message (pop-up notification, in-game chat, disable the message):
    * [Players.DestroyedDoorNotificationType](Description#playersdestroyeddoornotificationtype)
---
#### Damage to Zombies
In this parameter group (_DamageToZombie*_), you can configure the HP of zombies (with a separate setting for leg HP), zombie defense against players/vehicles/explosions for various body parts, disable multi-damage (piercing damage affecting multiple body parts with a single hit), adjust zombie knockback when taking damage (shock), and set damage multipliers for different weapons against various creatures (including animals and characters):
* [Zombies.DamageToZombie*](Description#zombiesdamagetozombiehandlerisactive)
* [Zombies.DamageToZombieHealthPoints](Description#zombiesdamagetozombiehealthpoints)
* [Zombies.DamageToZombieHealthPointsLeg](Description#zombiesdamagetozombiehealthpointsleg)
* [Zombies.DamageToZombieHead*Multiplier](Description#zombiesdamagetozombieheadmeleemultiplier)
* [Zombies.DamageToZombieBody*Multiplier](Description#zombiesdamagetozombiebodymeleemultiplier)
* [Zombies.DamageToZombieFromCarsMultiplier](Description#zombiesdamagetozombiefromcarsmultiplier)
* [Zombies.DamageToZombieFromExplosionsMultiplier](Description#zombiesdamagetozombiefromexplosionsmultiplier)
* [Zombies.DamageToZombieBodyPartsPiercingIsActive](Description#zombiesdamagetozombiebodypartspiercingisactive)
* [Zombies.DamageToZombieShockToStun*](Description#zombiesdamagetozombieshocktostunhandlerisactive)
* [Zombies.DamageToZombieWeaponsMultipliers](Description#zombiesdamagetozombieweaponsmultipliers)
---
#### Damage to Players
This parameter group (_DamageToPlayer*_) contains settings for various types of damage (health, shock, stamina, blood, bleeding chance) inflicted by zombies on players. Separate settings for each type of damage in a block.
* [Zombies.DamageToPlayer*](Description#zombiesdamagetoplayerhandlerisactive)

[The following link](FAQ#infected-deal-damage-through-blocking-how-can-this-be-configured) contains useful information regarding the block-piercing animation, which is also affected by the parameters described above.

---
#### Player Stun Mechanic
When hit by zombies, the player may become stunned (animation is interrupted, for about a second they cannot do anything, and they may also be pushed back and potentially fall from their elevated position). These parameters can be used to adjust the chance or disable this mechanic altogether (set these parameters to `0`).
* [Zombies.StunToPlayer*ChancePercent](Description#zombiesstuntoplayerchancepercent)

---
#### Player Pain Mechanic
Characters (players, npc-survivors) have a pain mechanic. That is, when taking damage to limbs, they will receive various debuffs depending on the limb and the extent of its damage. These are debuffs such as reduced movement speed, decreased attack speed, stamina depletion, and disarming items from the player's hands (the debuffs depend on the damaged limb). The pain system also includes injuries like deep wounds, fractures, gunshot injuries and internal bleeding. If you want to completely disable the pain system, set the parameter _Players.PainSystemIsActive_ to "0", this will completely disable the entire pain system, including debuffs and injuries (deep wounds, fractures, gunshot wounds), reverting everything to vanilla behavior.
* [Players.PainSystemIsActive](Description#playerspainsystemisactive) - this parameter allows you to completely disable the pain system, restoring the vanilla mechanics;
* [Players.LimbsBreakSystemIsActive](Description#playerslimbsbreaksystemisactive) - this parameter allows you to completely disable the fracture mechanic while preserving the other debuffs of the pain system;
* [Players.LimbsBreakIgnoreAmmoList](Description#playerslimbsbreakignoreammolist) - this parameter allows you to exclude specific ammo from the fracture mechanic. This solves the issue with weapon types that deal shock damage but should not cause bone fractures (e.g., a taser);
* [Players.LimbsDeepWoundSystemIsActive](Description#playerslimbsdeepwoundsystemisactive) - this parameter allows you to completely disable the deep wounds mechanic while preserving the other debuffs of the pain system;
* [Players.LimbsBulletSystemIsActive](Description#playerslimbsbulletsystemisactive) - this parameter allows you to completely disable the bullets mechanic while preserving the other debuffs of the pain system;
* [Players.InternalBleedingSystemIsActive](Description#playersinternalbleedingsystemisactive) - this parameter allows you to completely disable the internal bleeding mechanic while preserving the other debuffs of the pain system;
* [Zombies.PainToPlayerHandlerIsActive](Description#zombiespaintoplayerhandlerisactive) - this parameter allows you to completely disable the pain system, but only for damage caused by **specified creatures**. For example, you can disable it for players while keeping it enabled for infected, or disable it for animals, or for a specific type of infected;
* [Zombies.PainToPlayer#LIMB#Multiplier](Description#zombiespaintoplayerheadmultiplier) - this parameter allows you to configure pain damage from **specified creatures** for any limb. You can also use these parameters to disable the pain system for any specific limb by setting its value to `0`;
* [Zombies.PainToPlayerLimbsBreakChancesMultiplier](Description#zombiespaintoplayerlimbsbreakchancesmultiplier) - this parameter allows you to adjust the chance of fractures when taking damage from **specified creatures**;
* [Zombies.PainToPlayerLimbsDeepWoundChancesMultiplier](Description#zombiespaintoplayerlimbsdeepwoundchancesmultiplier) - this parameter allows you to adjust the chance of deep wounds when taking damage from **specified creatures**;

For more detailed information on configuring the pain system, see [here](Inedia-Pain-system-guide). You can also read about the medical system affecting pain and injuries introduced by this mod [here](Inedia-Medicine-guide) (it also describes ways you can influence the chances and duration of surgeries, add your own medications and items, give your medications or items Inedia properties, and many other customization options).

[The following link](FAQ#infected-deal-damage-through-blocking-how-can-this-be-configured) contains useful information regarding the block-piercing animation, which is also affected by the parameters described above.

---
#### Diseases Transfer Mechanic
When receiving damage from infected or animals - with a certain probability and under specific conditions, players may acquire agents of various diseases. Using these parameters, you can configure which agents are transmitted, the amount of agents transmitted, the transmission probability, and much more. Or you can completely disable this mechanic by setting parameter _Zombies.DiseasesToPlayerHandlerIsActive_ to "0". For further details, refer to the parameter descriptions.
* [Zombies.DiseasesToPlayerHandlerIsActive](Description#zombiesdiseasestoplayerhandlerisactive)
* [Zombies.DiseasesToPlayerAgents](Description#zombiesdiseasestoplayeragents)
---
#### Vehicle Attack/Collision/Noise Settings
Settings for zombie attacks on vehicles, vehicle damage, attacks on players inside vehicles, vehicle durability, as well as damage from collisions with vehicles.
* [Zombies.AttackCar*](Description#zombiesattackcarhandlerisactive) - link to the list of all available parameters with descriptions;
* [Zombies.AttackCarElementsMultiplierByCarClassId](Description#zombiesattackcarelementsmultiplierbycarclassid) - this parameter allows you to configure the durability of any vehicle class against any type of damage. With it, you can, for example, make a modded tank completely immune to any damage from infected (attacks and collisions), while still preserving damage for other, less durable types of vehicles;
* [Zombies.AttackCarPlayersIsActive](Description#zombiesattackcarplayersisactive), [Zombies.AttackCarElementsIsActive](Description#zombiesattackcarelementsisactive), [Zombies.AttackCarElementsByCollisionsIsActive](Description#zombiesattackcarelementsbycollisionsisactive) - these parameters allow you to enable or disable attacks from infected of any type on the player while in a vehicle or on the vehicle itself, as well as collision damage from creatures;
* [Zombies.AttackCarElementsGlobalDamageMultiplier](Description#zombiesattackcarelementsglobaldamagemultiplier), [Zombies.AttackCarElementsByCollisionsGlobalDamageMultiplier](Description#zombiesattackcarelementsbycollisionsglobaldamagemultiplier) - if you don’t want to globally disable infected damage to vehicles or damage from collisions with creatures, but instead want to globally reduce it for all vehicles, use these parameters;

In the _Vehicles.*_ section, the _Vehicles.Noise_ parameter allows you to flexibly adjust the radius of zombie attraction caused by the noise of various vehicles. The _Vehicles.CollisionsSoundThreshold_ parameter controls the sound emitted by the vehicle upon collision with infected, depending on the vehicle's speed. The _Vehicles.CollisionsSpeedReductionMultiplier_ parameter sets the slowdown multiplier for the vehicle when colliding with infected. The _Vehicles.CollisionsDamageSpeedThresholdKmH_ parameter sets the minimum speed threshold, above which the vehicle will start taking damage from collisions with creatures.
* [Vehicles.Noise](Description#vehiclesnoise)
* [Vehicles.CollisionsSoundThreshold](Description#vehiclescollisionssoundthreshold)
* [Vehicles.CollisionsSpeedReductionMultiplier](Description#vehiclescollisionsspeedreductionmultiplier)
* [Vehicles.CollisionsDamageSpeedThresholdKmH](Description#vehiclescollisionsdamagespeedthresholdkmh)

Also, if you're interested, you can read [here](FAQ#how-does-the-logic-of-vehicle-attack-work) about how the logic of attacking vehicles works.

---
#### Zombie Movement Speed
Adjusting the zombie movement speed in different modes.
* [Zombies.Speed*](Description#zombiesspeedhandlerisactive)
---
#### Zombie Jump Settings
Settings for jumping infected up and down (уou can configure the maximum jump height, jump frequency, and jump chance). Also, please note that there is a parameter _Zombies.StuckJumpHandlerIsActive_ that allows infected to jump towards the player while attempting to escape from a stuck position. This parameter is independent of the up and down jump handlers and must be disabled separately (☝️ but keep in mind that _Zombies.StuckJumpHandlerIsActive_ is an extremely useful mechanic that allows infected to get out of stuck positions and also reach places where vanilla infected can’t go due to the lack of a navigation mesh - for example, narrow spots that players often abuse to exploit vanilla infected, or areas completely enclosed by walls, such as small pools or reinforced concrete rings like those in the "Stroitel" camp. If you disable this parameter, zombies won’t be able to get there, and players will be able to deal with large numbers of infected for free).
* [Zombies.UpJump*](Description#zombiesupjumphandlerisactive)
* [Zombies.DownJump*](Description#zombiesdownjumphandlerisactive)
* [Zombies.StuckJumpHandlerIsActive](Description#zombiesstuckjumphandlerisactive)

☝️ Keep in mind that all of these mechanics and settings apply only to the additional jump behaviors introduced by the "InediaInfectedAI" mod, and they do not affect the vanilla infected fence-climbing/jumping behavior. That vanilla behavior cannot be disabled or configured using these settings.

---
#### Zombie and Animal Blood and Bleeding System
Infected and animals in this mod have a blood system, meaning they can die from blood loss when wounded. Using these parameters, you can configure various aspects of the blood system, such as blood volume, bleeding severity, regeneration rate. You can also disable blood splatters when creatures take damage, remove the blood trails that wounded creatures leave on the ground, or turn off the pools of blood that creatures leave behind after death. Additionally, if your clients experience performance issues due to a large number of blood particles, there are server parameters that allow you to globally configure a limit on the number of particles and their duration for all clients (_BloodParticlesLimit_, _BloodParticleDurationSeconds_). Ideally, these settings should have been moved to the client, but since I'm too lazy to create an interface, I didn't do that. If interested, you can read about how the blood system for infected and animals works [here](FAQ#how-does-the-blood-and-bleeding-system-work). ⚠️ If you have mutants or bosses on your server, read [this](FAQ#strong-bosses-and-mutants-on-my-server-are-dying-from-bleeding-how-can-i-adjust-this).
* [Zombies.Blood*](Description#zombiesbloodhandlerisactive)
* [BloodParticlesLimit](Description#bloodparticleslimit)
* [BloodParticleDurationSeconds](Description#bloodparticledurationseconds)
---
#### Projectile Throwing System
In this modification, infected have the ability to throw projectiles at players. Similarly, players can throw projectiles at infected and animals. This mechanic can be completely disabled using the _Zombies.ThrowingProjectilesHandlerIsActive_ parameter, but keep in mind that this also disables damage from projectiles thrown by players. To disable projectile throwing only for the infected, refer to the description of the _Zombies.ThrowingProjectilesHandlerIsActive_ parameter. This modification also allows you to globally affect damage/accuracy/throw force (distance) for all projectiles of any type of infected. Below are the settings related to this mechanic. You can also refer to the [FAQ section](FAQ#how-to-configure-the-projectiles-throwing-system) for configuring this mechanic.
* [Zombies.ThrowingProjectilesHandlerIsActive](Description#zombiesthrowingprojectileshandlerisactive) - using this parameter, you can enable or disable the projectiles throwing system;
* [Zombies.ThrowingProjectilesHandlerDamageMultiplier](Description#zombiesthrowingprojectileshandlerdamagemultiplier) - with this parameter, you can adjust the damage multiplier for all projectiles used by the infected or players;
* [Zombies.ThrowingProjectilesHandlerVehiclesDamageMultiplier](Description#zombiesthrowingprojectileshandlervehiclesdamagemultiplier) - with this parameter, you can adjust the damage multiplier inflicted by projectiles when hitting vehicles. Set the value of this parameter to `0` to completely disable projectile damage to vehicles;
* [Zombies.ThrowingProjectilesHandlerThrowForceMultiplier](Description#zombiesthrowingprojectileshandlerthrowforcemultiplier) - with this parameter, you can adjust the throw force multiplier (initial projectile velocity) applied to all projectiles used by the infected. Indirectly, this parameter affects throw distance, since if the infected does not have enough initial velocity to reach the target, it will not perform the throw;
* [Zombies.ThrowingProjectilesHandlerSpreadMultiplier](Description#zombiesthrowingprojectileshandlerspreadmultiplier) - using this parameter, you can adjust the projectile spread (accuracy) multiplier applied to all projectiles used by the infected;
* [Zombies.ThrowingProjectilesHandlerProjectilesList](Description#zombiesthrowingprojectileshandlerprojectileslist) - with this parameter, you can bind projectiles defined in parameter _Zombies.ThrowingProjectiles_ to the infected;
* [Zombies.ThrowingProjectiles](Description#zombiesthrowingprojectiles) - with this parameter, you can define projectiles and their parameters, which can later be added to any type of infected, and they will throw them at players;
---
#### Zombie Range Attack Mechanic
If, for some reason, you are not satisfied with the projectile throwing mechanics or jumping mechanics, this modification offers another mechanic that prevents players from killing infected while sitting on obstacles without consequences. This is the mechanic of ranged attacks, whereby infected will reach out to attack the player at approximately the same distance at which the player reaches them. You can adjust the radius, obstacle height, or leave the parameters at their default values.
* [Zombies.RangeAttacksHandler*](Description#zombiesrangeattackshandlerisactive)
---
#### Zombie Irritant Reactions and Destruction
Infected can react to various irritants, such as light and noise items, player noise, door noise, the noise of another infected's body falling, and the screaming of another infected. Their reaction to such irritants, as well as their ability to destroy light and noise items, is customized by the _Zombies.React*_ parameters.
* [Information about Zombies.React#IRRITANT#* parameters](Description#more-information-about-zombiesreactirritant-parameters)
* [Zombies.React*](Description#zombiesreacthandlerisactive)
* [Zombies.ReactAndDestroy*](Description#zombiesreactanddestroyflashlightsvisual)
---
#### Custom Irritants
This mod supports the configuration of custom irritants, such as toggleable items from other mods. With proper configuration, infected will also react to these items when they are active.
* [Zombies.CustomIrritants](Description#zombiescustomirritants)
* [Zombies.ReactCustomIrritants](Description#zombiesreactcustomirritants)

Additionally, this modification provides [special scripting methods](FAQ#how-can-i-activate-the-search-mode-for-infected-in-my-scripts) that can be used in your own mods to trigger the infected **Search mode**, allowing you to control infected behavior in more complex scenarios.
For example, when there is no actual irritation item, but you still want infected to react and converge on a specific location, such as when a siren is activated or a similar event occurs.

---
#### Loss of Interest in Irritants
You can also influence the time after which an infected will lose interest in the irritant if it cannot reach it. This is a global parameter and cannot be configured for a specific type of zombie.
* [LossInterestToIrritantAfterSeconds](Description#lossinteresttoirritantafterseconds)
---
#### Inedia Long Vision
In this modification, there is **Inedia Long Vision** mechanic, which allows infected in search mode to see very far. This mechanic was introduced because vanilla vision does **not** allow an infected to see further than **40 meters**, which in certain situations wasn’t enough for realism. **By default**, the mechanic **does not work** for infected in **CALM** mode, so there’s no need to worry that it’s extremely dangerous or that they will tear apart players on your server after this update. The mechanic can be fully disabled via _Zombies.LongVisionHandlerIsActive_ parameter. Detailed information about the **Inedia Long Vision** mechanic and configuration parameters can be found [here](FAQ#inedia-long-vision).
* [Zombies.LongVision*](Description#zombieslongvisionhandlerisactive)
---
#### Zombie Return to Spawn Mechanic
In this modification, there is a mechanic that allows infected to return to their spawn area after their Search mode ends. These parameters allow you to disable or configure this mechanic.
* [Zombies.ReturnToSpawn*](Description#zombiesreturntospawnhandlerisactive)
---
#### Zombie Scream Mechanic
Using the parameters in the _Zombies.Scream*_ group, you can configure various mechanics related to the infected's scream. For example, the probability that an infected will scream upon seeing the player (if the infected doesn't scream, they will attack silently, which also adds an element of surprise). You can also adjust the radius within which other infected are attracted by the scream, as well as the cooldown time before the next scream after one has been made.
* [Zombies.Scream*](Description#zombiesscreamhandlerisactive)
---
#### Quiet Door Opening Mechanic
Since infected in the game can hear the sound of doors opening/closing, there is a mechanic for silently opening/closing doors in the game. If you disable the mechanic of quiet door opening/closing for players, zombies will also stop hearing the sound of door opening/closing. By default, the quiet door opening function is disabled in the modification, and only the quiet door closing function is active. However, if for any reason you wish to enable the quiet door opening function, please make sure to read [this FAQ item](FAQ#key-card-doors-can-be-opened-using-the-quiet-door-opening-function-and-can-also-be-kicked-in-by-the-infected-how-to-fix-it).
* [Players.QuietDoorOpeningMechanic*](Description#playersquietdooropeningmechanicisactive)
---
#### Zombie Melee Dodge Mechanic
Infected in close combat have become slightly smarter. Now they recklessly rush only towards the player who has turned their back to them. However, if the player is facing them directly, the infected analyze the threat and may slow down at a certain moment, thereby dodging a powerful blow. This will create significant problems for those accustomed to killing infected with a precise head strike as they approach, already reflexively sensing when to strike. Now battles will become less predictable and more intense, as even a single infected under certain circumstances can inflict damage regardless of the player's experience and level of preparation in close combat. Using the following parameters, you can adjust the infected slow chance and cooldown, or disable this mechanic altogether.
* [Zombies.MeleeAttacksDodge*](Description#zombiesmeleeattacksdodgehandlerisactive)
---
#### Zombie Jump Attack Mechanic
In this modification, there is a mechanic that allows infected to jump toward players when approaching them, attempting to stun. This adds extra challenges in dealing with the infected, as they gain an attack that always stuns the player while bringing the infected right up close. Using the following parameters, you can adjust the jump probability and cooldown, or disable this mechanic altogether.
* [Zombies.JumpAttack*](Description#zombiesjumpattackhandlerisactive)
---
#### Attacks on Unconscious Players by Zombies
In this modification, infected can inflict a certain amount of Health damage to the player after they lose consciousness. The parameter _Zombies.AttackPlayersUnconsciousHealthDamageLimit_ allows you to specify the maximum total amount of HP that infected can deal to the player while the player is unconscious. The purpose of introducing this parameter is to prevent abuse, where players with fractures or low health could deliberately lose consciousness in dangerous situations to avoid threats. Now, each unconscious episode always costs the player a specific amount of HP, making them think twice before losing consciousness. Alternatively, if attacks on unconscious players are handled by another mod or you are not satisfied with this mechanic, you can completely disable it using the _Zombies.AttackPlayersUnconsciousHandlerIsActive_ parameter, reverting to the vanilla behavior.
* [Zombies.AttackPlayersUnconsciousHandlerIsActive](Description#zombiesattackplayersunconscioushandlerisactive)
* [Zombies.AttackPlayersUnconsciousHealthDamageLimit](Description#zombiesattackplayersunconscioushealthdamagelimit)
---
#### Zombies and NPCs Relationships
Configuring the relationship between zombies/animals and NPCs (including AI-controlled bots).
* [Zombies.FriendlyNPC](Description#zombiesfriendlynpc)
---
#### Zombie Injuries and Debuffs
When infected take damage to their arms or legs from players, they receive various debuffs depending on the limb. These settings allow you to configure the strength of debuffs for damaged limbs of infected, as well as the chance of infected spawning with already damaged limbs (this allows you to globally set the percentage of slow, medium, and fast infected on the server). If you're interested in how the system of infected injury and debuffs works, you can read about it [here](FAQ#how-does-the-injury-and-debuff-system-for-the-infected-work). ⚠️ If you have mutants or bosses on your server, read [this](FAQ#strong-bosses-and-mutants-on-my-server-get-attack-and-speed-debuffs-from-damage-how-can-i-adjust-this).
* [Zombies.InjuryHandler*](Description#zombiesinjuryhandlerisactive)
* [Zombies.InjuryHandlerSpawnWithInjured*](Description#zombiesinjuryhandlerspawnwithinjuredonearmchancepercent)
---
#### Fall Damage for Zombies
Settings for infected damage upon falling from height.
* [Zombies.FallHandler*](Description#zombiesfallhandlerisactive)
---
#### Player Weapon Disarm Mechanic
If you need the weapon to be knocked out of the player's hands with a certain chance when they receive damage from a creature, use these parameters. By default, these chances are set to 0%, meaning creatures do not knock weapons out of the character's hands. Do not confuse these parameters with parameter [Zombies.PainToPlayerArms*DisarmMultiplier](Description#zombiespaintoplayerarmsdisarmmultiplier), which depends on the Inedia pain system and only works when the hands are damaged.
* [Zombies.DisarmToPlayer*ChancePercent](Description#zombiesdisarmtoplayerchancepercent)
---
#### Smell Mechanic
This modification includes a smell mechanic that allows the infected to track players by their smell. You can completely disable this mechanic using the _Players.SmellsHandlerIsActive_ parameter or disable it for a specific type of infected using the _Zombies.SmellsHandlerIsActive_ parameter. You can also influence the infected’s smell perception range, as well as the actual smell radii of the player for different states (healthy, wounded, bandaged). Additionally, if that’s not enough and you want to affect the player’s smell radius in some other way - for example, reducing the radius depending on skill levels or hygiene - this modification provides the method `InediaInfectedAI_Restrictions.SmellsSystem_ModifyPlayerSmellRadius()`, which you will need to override to implement the logic you need in your own mod. A detailed description of this mechanic, along with the available parameters, can be found [here](FAQ#how-does-the-smell-mechanic-work):
* [Zombies.Smells*](Description#zombiessmellshandlerisactive)
* [Players.Smells*](Description#playerssmellshandlerisactive)
---
#### Zombie Attack on Animals
The ability for infected to attack animals. If your server features custom animals and you want to flexibly configure their friendship with the infected, pay attention to parameter [Zombies.AttackAnimalsCustom](Description#zombiesattackanimalscustom).
* [Zombies.AttackAnimals*](Description#zombiesattackanimalshandlerisactive)
---
#### Zombie Butchering Mechanic
You can enable or disable the ability to butcher zombies like animals, and also configure the list of items that will drop from them. You can also configure the chances of receiving debuffs (vomit, bloody hands) when butchering zombies without a mask or gloves. You can add custom headgear that protects against vomit, or remove this property from specific hats or masks (parameter _Players.HeadgearItemsWithVomitProtection_).
* [Zombies.CanBeButchered](Description#zombiescanbebutchered)
* [Zombies.Butchering*](Description#zombiesbutcheringseconds)
* [Zombies.ItemsAfterButchering](Description#zombiesitemsafterbutchering)
* [Players.HeadgearItemsWithVomitProtection](Description#playersheadgearitemswithvomitprotection)
---
#### Camera Shake on Player Damage
When taking damage from zombies, the player's camera shakes, but this can be disabled.
* [Zombies.CameraShakeToPlayerIntensity](Description#zombiescamerashaketoplayerintensity)
---
#### Zombie Resistance to Chemical Zones
There is an option to configure the resistance of zombies to chemical zones.
* [Zombies.ResistContaminatedEffect](Description#zombiesresistcontaminatedeffect)
---
#### Zombie Leg Cripple Mechanic
You can disable players ability to cripple infected legs, as well as configure the spawn of zombies with crippled legs.
* [Zombies.AllowCrawling](Description#zombiesallowcrawling)
* [Zombies.RespawnInCrawlingChancePercent](Description#zombiesrespawnincrawlingchancepercent)
---
#### Body Search Mechanic
You can disable or enable the ability for players to search zombie/player bodies, as well as adjust the search time or forbid searching if the player is holding something in their hands. There is also an option to enable/disable debuffs (vomit, bloody hands) if a player searches a body without gloves or a mask. You can also add custom headgear that protects against vomit, or remove this property from specific hats or masks (parameter _Players.HeadgearItemsWithVomitProtection_).
* [Zombies.SearchBody*](Description#zombiessearchbodytoviewcargo)
* [Players.SearchBodyToViewCargo](Description#playerssearchbodytoviewcargo)
* [Players.HeadgearItemsWithVomitProtection](Description#playersheadgearitemswithvomitprotection)
---
#### Ability to backstab
If necessary, you can disable the ability for a player to perform a backstab on an infected.
* [Zombies.CanBeBackstabbed*](Description#zombiescanbebackstabbedhandlerisactive)
---
#### Vanilla Player Visibility Multiplier
The following parameters can affect the vanilla visibility multiplier of a player by infected, for any time of day.
* [Zombies.VisionRangeMultiplier*](Description#zombiesvisionrangemultiplierday)
---
#### Vanilla Player Noise Multiplier
There is an option to influence the multiplier of the vanilla noise level emitted by the player. In general, if you are interested in making infected less sensitive to player sounds, you need to study [this FAQ item](FAQ#how-to-make-zombies-less-sensitive-to-player-noise), as several mechanics are responsible for this.
* [Players.NoiseMultiplier*](Description#playersnoisemultiplierday)
---
#### Zombie Size Settings
If necessary, you can configure the size of infected, which will be randomly generated within the specified parameters from and to. By default, this option is disabled.
* [Zombies.Size*](Description#zombiessizehandlerisactive)
---
#### Player Clothing Camouflage
There is an option to make any clothing camouflage, affecting its visibility multipliers. It is possible to set the multiplier to "0", and infected will not see the player at all.
* [Players.CamoClothingVisibilityMultipliers](Description#playerscamoclothingvisibilitymultipliers)
---
#### Silent Weapon Suppressor Mechanic
This modification includes a mechanic that irritates the infected if a silent shot is fired more than once every 5 seconds. This slightly reduces the overpowered nature of silent weapons in the game, while still keeping them effective if you shoot no more than once every 5 seconds. This cooldown is configured by _SuppressorShotCooldownSeconds_ parameter. Set it to "0" if you want to disable this mechanic, or you can also set the value of this parameter to something like "0.3" if you want the infected not to hear single silent shots, but still be able to hear automatic or burst fire. The parameter _SuppressorShotOverfireDistanceMeters_ allows you to set the audibility radius of a shot from a silenced weapon if firing occurs too frequently.
* [SuppressorShotCooldownSeconds](Description#suppressorshotcooldownseconds)
* [SuppressorShotOverfireDistanceMeters](Description#suppressorshotoverfiredistancemeters)
---
#### Zombie Search Mode Settings
Settings for the search sphere and extended Search Mode. Typically, this is not required, as the functionality has been thoroughly tested and is currently well-balanced and functioning as intended. You can learn about what search spheres are by watching [this video](https://youtu.be/bjz2MtyO4Co?t=268) (enable subtitles).
* [Zombies.SearchSphere*](Description#zombiessearchhandlerisactive)

☝️ Keep in mind that the Search Mode is essentially the core around which many features of this mod are built (breaking doors, reaction to light, noise, smells, screams, long vision), so do not disable the _Zombies.SearchHandlerIsActive_ parameter if you need any of these.

---
#### Player Limb Damage Distribution Override
This modification uses its own custom damage distribution system for limbs. For example, infected in this modification can attack the player's head, but if the player is blocking, the damage is redirected to the arms. If for any reason you don't like this mechanic, if you don't like that infected deal damage to the head and damage headgear, and you want to revert to the vanilla system, you can do so using this parameter.
* [Players.OverrideGetHitComponentChances](Description#playersoverridegethitcomponentchances)
---
#### Ability for Zombies to walk on water
In this modification, pathfinding for infected is enabled by default both on water and underwater. This is done through the game config (`config.cpp`) and cannot be disabled through the configuration of this modification. However, you can disable their ability to walk on water, for this, please refer to [this FAQ item](FAQ#infected-walk-in-water-and-underwater-how-can-this-be-fixed).

---

If you still have any questions, you can check the [FAQ](FAQ) section, ask them on [Discord](https://discord.gg/y2kF9PjPts) or [Telegram](https://t.me/inediadayzmods), or browse other sections of the [InediaInfectedAIWiki](Home).

&nbsp;

&nbsp;

&nbsp;

&nbsp;

&nbsp;

&nbsp;

&nbsp;

&nbsp;

&nbsp;

&nbsp;

&nbsp;

&nbsp;

&nbsp;

&nbsp;

&nbsp;

&nbsp;

&nbsp;

&nbsp;

&nbsp;

&nbsp;

&nbsp;

&nbsp;

&nbsp;

&nbsp;

&nbsp;

&nbsp;

&nbsp;

&nbsp;

&nbsp;

&nbsp;

&nbsp;

&nbsp;

&nbsp;

&nbsp;

&nbsp;

&nbsp;

&nbsp;

&nbsp;

&nbsp;

&nbsp;

&nbsp;

&nbsp;

&nbsp;

&nbsp;

&nbsp;

&nbsp;

&nbsp;

&nbsp;

&nbsp;

&nbsp;

