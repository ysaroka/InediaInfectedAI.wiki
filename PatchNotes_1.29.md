### ☑️ 1) Numerous improvements to infected AI behavior.
A massive refactoring has been carried out, with the architecture of approximately `50%` of the codebase redesigned and numerous aspects of the AI improved. An enormous number of improvements have been made, and there's no point in listing them all here.

For example, Search Mode now works much more smoothly, with inertia added both when starting to move towards a target and when approaching it. Navigation path calculations are also performed much less frequently and are essentially disabled whenever an infected is moving in a straight line. Overall, this should significantly reduce server load. Delays when switching between vanilla behavior and Inedia Search mode have been removed where they were unnecessary, and the door-breaking handler now runs more frequently while chasing a target, this means infected will react much faster when they encounter a closed door instead of standing around doing nothing for a while, and they will no longer freeze inside buildings when switching modes.

<!--
I sincerely hope that, after making so many changes, I haven't accidentally broken anything that was already working well. In any case, testing the features in the [experimental version](https://steamcommunity.com/sharedfiles/filedetails/?id=3239329124) should reveal any existing issues - hopefully, there won't be any. Therefore, I'd like to ask everyone to test the key mechanics, or at least one random mechanic. The experimental version will be tested for 1–2 weeks, after which, provided no critical issues are found, it will be released.
-->

### ☑️ 2) New jumping mechanics with proper animations.
[▶️[video demonstrating the mechanic](https://www.youtube.com/watch?v=HUlF3Yo7-to)]

I spent almost a month working on this, and honestly, I'm pretty exhausted from fighting an engine that seems to hate infected and constantly tries to launch them away from surfaces they shouldn't be on at bullet-like speeds.

In the end, I managed to get things into a reasonably acceptable state. Infected can now climb onto most objects correctly. The issue of infected being launched upwards has been mitigated by introducing a speed limiter while they are jumping, although it hasn't been completely eliminated. This means there are still some surfaces that infected can climb onto but will immediately be pushed off, making it impossible for them to stay there. Fortunately, there are very few such surfaces.

The new jumping mechanic, unlike the old one, takes the navigation mesh into account when determining whether a jump is possible. This means Infected will no longer get stuck when standing on an obstacle that is at the same height as their target. Instead, they will jump down from it, choosing the optimal route to reach their target.

Furthermore, the jumping mechanic now also works in Search Mode ☝️. This means that an Infected in Search Mode will treat the center of its search sphere as its target and attempt to reach it using jumps when necessary, just as it does in Chase Mode, always choosing the best possible route. Of course, various details have been carefully designed to prevent abuse. For example, the Infected periodically change their target, so they won't remain stuck on a rooftop indefinitely. After searching for some time, they will eventually jump down and continue their search.

I also fixed an issue where infected would clip through the textures of certain objects (such as car roofs and military HESCO barriers). As it turned out, infected have a complex interaction layer that allows them to stand on these types of surfaces, but they only enable it under certain circumstances. Now, they consistently use this layer for a certain period after jumping, so they no longer fall through these objects.

As a result, a new parameter group, `Zombies.JumpHandler*`, was introduced to configure this mechanic. It combines the previous settings for upward and downward jumps, as well as fall damage settings. ⚠️ The old parameters have been removed and are no longer supported. List of removed parameters:
- All `UpJump*` parameters;
- All `DownJump*` parameters;
- All `StuckJump*` parameters;
- All `FallHandler*` parameters;

The Stuck Jump mechanic has also been removed and replaced with a new mechanic that cannot be disabled and works as follows:
- First, when an infected gets stuck, it attempts to activate the Unstuck command, which makes it slowly move towards the player while ignoring the navigation mesh (considering that they will now frequently jump onto surfaces without a navigation mesh, this will be used quite often). The long-range attack mechanic is also activated while this command is in effect. If the infected still remains stuck after the Unstuck command has been active, a small teleport of half a meter forward is performed (provided there are no obstacles in the way).

Additionally, as a result of this change, the projectile throwing mechanic has been adjusted. For the default projectile most commonly used by infected to throw at players positioned on obstacles, `GarbageIfPlayerOnObstacle`, ⚠️ the minimum throwing height (`ThrowConditionZombieTargetVerticalDistanceMin`) has been increased from `0.5` to `3` meters. This is because throwing these projectiles now only makes sense when the infected cannot jump up to reach the player.


### ☑️ 3) A new falling mechanic with new falling/landing/death animations.
[▶️[video demonstrating the mechanic](https://youtube.com/shorts/4LHGutp1Cxw)]

Now, whenever an infected starts falling from a height, a falling animation is triggered.

Upon landing, a landing animation is played, depending on the height of the fall.

If the fall height is too great, the infected will die upon impact. Accordingly, three infected death animations for falling have been assigned: two original animations and one borrowed from the player animations (the pose with a broken leg).

The mechanic itself has also been slightly improved. Falling is now determined not only by the absence of a surface but also by vertical velocity.

The fall thresholds for leg injuries and death can now be configured in the _Zombies.Jump*_ settings group. These are parameters [Zombies.JumpDownHeightDangerous](Description#zombiesjumpdownheightdangerous) and [Zombies.JumpDownHeightFatal](Description#zombiesjumpdownheightfatal).


### ☑️ 4) A new swimming mechanic has been added.
[▶️[video demonstrating the mechanic](https://youtube.com/shorts/R4DI4RyjADg)]

Infected can now swim, chase players through water, climb aboard boats, and attack them like pirates, just as they do with other vehicles.

Unlike players, infected can damage players while they're in the water. Also, if a player is in the water, taking damage from infected will cause them to be pulled slightly underwater. If you don't like this, you can disable damage dealt in water using the new [Zombies.AttackPlayersInWaterHandlerIsActive](Description#zombiesattackplayersinwaterhandlerisactive) parameter. Although, in that case, there's not much point in giving them the ability to swim in the first place.

⚠️ Please also keep in mind that this mechanic won't work if you've previously disabled their ability to navigate through water via `config.cpp` or a dedicated mod. In that case, you'll need to revert those changes.

If you want to **completely disable** the swimming mechanic - you can use [this mod](https://steamcommunity.com/sharedfiles/filedetails/?id=3849849017), which will disable this ability for infected. It is important to use this mod rather than any configs or other mods because, in addition to the necessary modifications to `config.cpp`, it contains scripts that prevent infected from finding paths through water while in Search mode, as well as from jumping into the water. You are free to repackage, re-upload, modify, and do anything you want with this mod.


### ☑️ 5) Expanded the infected stun mechanics - they can now be knocked out.
[▶️[video demonstrating the mechanic](https://www.youtube.com/shorts/hxvEkvLBuwA)]

Now, whenever an infected triggers the chance to play a heavy stun animation, there is a certain chance that they will be knocked out instead.

Additionally, if damage is dealt while the heavy stun animation is already playing, the chances of knocking the infected out are significantly increased.

A new death animation has been added for infected who die while stunned.

Since the key factor behind this mechanic is the stun system, the [Zombies.DamageToZombieShockToStunHandlerIsActive](Description#zombiesdamagetozombieshocktostunhandlerisactive) parameter and all parameters it depends on must be enabled for this mechanic to work.

The only available setting is the ability to enable or disable knockouts, which can be done using the [Zombies.DamageToZombieShockToStunAllowKnockouts](Description#zombiesdamagetozombieshocktostunallowknockouts) parameter. The mechanics and probabilities are described in the parameter's description.


### ☑️ 6) Changes to the creature-vehicle interaction mechanics.
[▶️[video demonstrating the mechanic](https://youtube.com/shorts/XRmQ-xygWzI)]

When creatures hit a vehicle, an impulse is now applied. The heavier the creature, the greater the impulse, meaning the vehicle will shake when hit. This is not very noticeable on heavy vehicles, but it will be clearly noticeable on light vehicles. Thus, infected now kick and shove the motorcycle, with a small chance of knocking it over, while bears can actually send the motorcycle flying, throwing the player off.

Impulse has also been added to vehicle collisions with creatures: the heavier the creature, the greater the impulse. Essentially, the old method of changing the vehicle’s speed has been replaced with a new one (applying an impulse to it). Now, for example, if you hit a bear, a deer, or a crowd of zombies at high speed, you can end up flying into a ditch, and if you're on a motorcycle, you could fall and even die. As a result, ⚠️ the parameter name _Vehicles.CollisionsSpeedReductionMultiplier_ has also been changed to [Vehicles.CollisionsImpulseMultiplier](Description#vehiclescollisionsimpulsemultiplier). If you have configured this parameter before, please keep this in mind.

The _Zombies.AttackCarPlayersDistanceMeters_ and _Zombies.AttackCarElementsDistanceMeters_ parameters have been removed, as there was little point in configuring them for individual infected types. They are more like constants for the scripts than variables intended for the config.


### ☑️ 7) Changes related to the introduction of the jumping/swinging attack in the DayZ 1.30 update.
New [Zombies.StunToPlayer*FromHeavyAttackChancePercent](Description#zombiesstuntoplayerfromheavyattackchancepercent) parameters have been added to configure the chance of stunning a player when taking damage from infected swinging attacks (including jumping attacks). It is not possible to configure the stun chance separately for jumping attacks, as I was unable to find a way to distinguish this type of attack from regular swinging attacks (they have identical properties in scripts).

The [Zombies.StunToPlayerHandlerIsActive](Description#zombiesstuntoplayerhandlerisactive) parameter has also been added, allowing you to completely disable the ability of infected to stun the player character with vanilla attacks.

⚠️ The new parameters can be configured for different types of infected, but if your config has **already been generated**, you will need to add these values **manually**, otherwise, the **default values** will be used:
```json
"Zombies": {
    ...
    "StunToPlayerHandlerIsActive": {
        "all": 1
    },
    "StunToPlayerFromHeavyAttackChancePercent": {
        "all": 80.0,
        "highstr": 100.0,
        "mediumstr": 90.0,
        "lowstr": 80.0
    },
    "StunToPlayerInBlockFromHeavyAttackChancePercent": {
        "all": 40.0,
        "highstr": 50.0,
        "mediumstr": 45.0,
        "lowstr": 40.0
    },
    ...
}
```

Additionally, after a player is stunned by an infected, a short anti-stun delay (`3` seconds) is applied separately to each infected. During this time, the same infected cannot stun the player again. This should reduce situations where players get stun-locked, especially given the overall increase in stun chances for infected in this update. Keep this in mind when testing these mechanics.

⚠️ Since a vanilla jump attack has been introduced, the Inedia jump attack, which uses the fence-vaulting animation, has been removed from the mod. Accordingly, all _Zombies.JumpAttack*_ parameters have been removed from the default configuration.


### ☑️ 8) Rebalancing the Shock and Health damage multipliers of infected.
The _Zombies.DamageToPlayer*ShockMultiplier_ and _Zombies.DamageToPlayer*HealthMultiplier_ parameters were set to `1` and `0.5` respectively for all creatures, regardless of their power group. ⚠️ Naturally, the values of these parameters in **already-generated** configs will not be changed automatically, so you will need to update them **manually**:
```json
"Zombies": {
    ...
    "DamageToPlayerHealthMultiplier": {
        "all": 1.0
    },
    "DamageToPlayerInBlockHealthMultiplier": {
        "all": 0.5
    },
    "DamageToPlayerShockMultiplier": {
        "all": 1.0
    },
    "DamageToPlayerInBlockShockMultiplier": {
        "all": 0.5
    },
    ...
}
```

These multipliers have no effect on pain damage, so there is no need to worry that changing Health/Shock damage will affect pain damage. Pain damage depends only on the vanilla Shock damage, not on these Inedia multipliers for vanilla damage.

Reason for rebalancing:
> In the vanilla game, Health and Shock damage already scale depending on the infected type. In other words, military infected already deal more damage than regular zombies. Considering that the Inedia damage multipliers were further increased on top of that, the overall damage became extremely high, allowing military infected to kill or knock out even well-equipped players fairly quickly.
> Even with the default Shock multipliers of `1.2`/`0.6`, infected could knock a well-equipped player unconscious fairly quickly.
> These damage multipliers were intentionally set quite high back when the mod did not yet have debuffs or other types of damage. This was done to make infected slightly more dangerous than they are in vanilla.
> However, now that pain debuffs and other types of damage have been added, infected are already quite dangerous, so there is no real reason to keep the damage multipliers this high.
> Moreover, if the unconsciousness penalty is disabled in the mod for some reason, infected with increased Shock damage actually become less dangerous than those with low Shock damage. This is because they quickly knock the player unconscious and then run away without dealing much actual damage.


### ☑️ 9) Infected long-reach attacks against players on obstacles.
The long-reach attack mechanics have been improved. Infected now calculate damage distance not just to the players head, but to different parts of their body. They also deal damage specifically to the body part they manage to reach.

For example, if a player climbs onto an obstacle, making their upper body and head inaccessible, an infected will attempt to attack their legs instead.

Previously, this system didn't work very well: the distance was always calculated to the player's head, while the hit zone was determined by the infected's attack variation. Now, the entire system works much more realistically.

Since this functionality now relies on internal logic, ⚠️ the _Zombies.RangeAttacksHandlerIsActive_, _Zombies.RangeAttacksHandlerZombiePlayerDistance_, and _Zombies.RangeAttacksHandlerPlayerOnObstacleHeight_ parameters have been removed. They have been replaced with two new parameters - [Zombies.AttackPlayersOnObstaclesHandlerIsActive](Description#zombiesattackplayersonobstacleshandlerisactive) and [Zombies.AttackPlayersOnObstaclesRangeMultiplier](Description#zombiesattackplayersonobstaclesrangemultiplier), whose names clearly indicate the purpose of this mechanic. This mechanic is enabled by default.


### ☑️ 10) Changes to door breaching mechanics.
Added the [Zombies.BreakingDoorsDestroyLockMechanismAfterOpen](Description#zombiesbreakingdoorsdestroylockmechanismafteropen) parameter, which enables an anti-abuse mechanic preventing players from repeatedly closing doors in front of infected during combat. When enabled, infected will have a `100%` chance to breach a door after successfully breaching it once. This also makes logical sense, as the door's lock mechanism should break after the first successful breach. Given that the door-breaching handler currently triggers very frequently during Chase mode, once the door is breached, the zombie simply won't let the player close it, repeatedly breaking through until the door is completely destroyed.

This parameter is enabled by default.

The volume of door-breaching sounds has also been reduced by `20%`.

### ☑️ 11) Changes to the infected blood system.
First of all, the infected's death animation when losing blood has been changed. It now looks much more realistic, rather than like an exaggerated, staged fall backwards.

Secondly - the way the creature's blood volume is automatically calculated when parameter [Zombies.BloodVolumeMl](Description#zombiesbloodvolumeml) is set to `0` has been changed.

Previously, in such cases, the blood volume was automatically determined based on the creature's mass using the engine's `dBodyGetMass(...)` method. This worked well for vanilla creatures, but apparently mod authors don't pay much attention to creature mass, and modded creatures often weigh several times more or several times less than their visual appearance would suggest, causing the blood-loss mechanics to work poorly for them.

As a result, I decided to change this behavior. Now, if the aforementioned parameter is set to `0`, the creature's blood volume will be determined based on its base classes. This means that all zombies will have the blood volume of an average human, while animals will have their blood volume determined based on the animal they were inherited from.

If this default behavior is not suitable for a particular creature, its blood volume can still be set manually by changing the value of parameter _Zombies.BloodVolumeMl_ for that modded creature.

⚠️ Accordingly, due to this change, parameter _Zombies.BloodVolumeMl_ was set to `0` for all creatures:
```json
"Zombies": {
    ...
    "BloodVolumeMl": {
        "all": 0
    },
    ...
}
```


### ☑️ 12) Added support for Nasdara map mechanics.
- Added support for Nasdara **Rebuildable Houses**.
    - Zombies now correctly breach these doors, taking their built status into account. They also account for whether the door is secured with a lock (code lock or combination lock).
    - Additionally, logic has been added to prevent these doors from being completely destroyed.
    - Several issues with the quiet door-opening mechanics on these buildings have also been fixed.
- Added the effect of sandstorm intensity on how well infected can hear and see irritants. Accordingly, the information on [how vanilla weather affects "InediaInfectedAI" mechanics](FAQ#how-does-vanilla-weather-affect-the-mechanics-of-this-mod) has been updated.
- Added the `\isandstorm` command, which allows you to activate/deactivate a sandstorm on the map and teleport the player to its edge.


### ☑️ 13) Added an option to disable infected damage while blocking their attacks, without any unnecessary hassle.
This can now be done using the [Zombies.DamageToPlayerAllowBlockPiercing](Description#zombiesdamagetoplayerallowblockpiercing) parameter, which completely disables `Health/Shock/Pain` damage dealt by infected to players while the players are blocking their attacks.


### ☑️ 14) Changes to the InediaPain System.
All changes to the pain system can be found in the `InediaPain` mod's patch notes [here](https://github.com/ysaroka/InediaPain/wiki/PatchNotes_1.11).

The visual guides for the `Inedia Pain System` have been updated to reflect all changes to the pain system introduced in this update:
- [EN](Inedia-Pain-System-Visual-Guide-EN)
- [RU](Inedia-Pain-System-Visual-Guide-RU)


### ☑️ *) Fixes and other improvements:
- Related to the `DayZ 1.30` update:
    - In the paths to JSON configuration files in the scripts, backslashes have been replaced with forward slashes (just in case, as there is a suspicion that they might cause issues on some hosting platforms).
    - Fixed an issue caused by the outdated `CarScript.GenerateCarHornAINoise()` method, which prevented the server from starting;
    - Fixed infected no longer reacting to vehicle horn sounds, and also addressed potential future issues related to the outdated `CarScript.IsScriptedLightsOn()` methods, which affects infected reacting to and attacking vehicles with their headlights turned on;
- Other:
    - Several changes have been added to allow infected to work properly on maps with offset navigation meshes. This issue caused infected to occasionally get stuck in doorways, allowing players to kill them without any risk. At the same time, this problem almost never occurred on maps with a properly aligned navigation mesh, such as vanilla Chernarus.
    - Fixed an issue where the `Inedia Long Vision` mechanic remained active for `5` minutes after an infected spawned, regardless of its mindstate. This was caused by the engine returning an overflowing int for some reason in `ZombieBase.GetInputController().GetMindState()` when an infected spawned.
    - Fixed a bug that caused infected in suspended `Search Mode` to restore and use their old search sphere when becoming irritated and creating a new one.
    - The activation threshold for `Search Mode` in response to vanilla irritants has been changed from `DayZInfectedConstants.MINDSTATE_ALERTED` to `DayZInfectedConstants.MINDSTATE_DISTURBED`. This should hopefully eliminate some strange situations where infected react to players even though they haven't made any noise. It's possible that this was caused by vanilla infected switching to the `DayZInfectedConstants.MINDSTATE_ALERTED` state for some reason simply because a player was nearby, without any actual stimulus. However, there may also be another explanation.
    - Fixed an issue where, when using the zombie melee attack dodging feature (_Zombies.MeleeAttacksDodgeHandlerIsActive_), infected would sometimes slow down too abruptly, in a sudden jerk, making it look like lag. They will now always slow down smoothly.
    - Fixed an issue where the infected config was incorrectly initialized when taking damage in some very rare cases, causing the `Zombies.DamageToZombie*` settings to be ignored.
    - Fixed an issue where an infected would sometimes freeze for a split second when starting to chase a player inside a building or when being slowed down by the `Zombies.MeleeAttacksDodgeHandlerIsActive` mechanic, also inside a building.
    - Now, when the infected deals damage while jumping down, it damages the area closest to its knees.
    - InediaPain: Pain damage has been added to the output of the `\idebug dmg` command.
    - Fixed several implicit type conversion bugs that could lead to memory corruption. This will most likely fix various weird errors in the logs and other random bugs that occasionally occurred on some servers.
    - Added a delay between the infected's projectile-throwing animation and the actual projectile release, so projectile throwing should now look slightly more realistic.
    - Fixed an issue where bleeding severity for zombies and animals wasn’t increased when taking headshot damage compared to hits on other body parts. Their overall bleeding effects have also been slightly reworked and increased.
    - Added the ability to spawn bikes and boats for testing purposes. Use the commands `\ibike` and `\iboat` in the in-game chat.
    - Fixed a typo in the camera offset functionality on hit, which caused the Y-axis offset to be missing and the X-axis offset to be applied twice.
    - Fixed an issue where the `\isnow` command didn't work on some maps.
    - ⚠️ The _Zombies.FastAttackToPlayerChancePercent_ parameter has been changed to _Zombies.FastAttacksHandlerIsActive_. It is now simply an on/off flag for fast attacks, as experience has shown that a percentage-based setting for this mechanic was unnecessary.
    - ⚠️ All _Zombies.AttackAnimals#ANIMAL#_ parameters have been removed as they were unnecessary and replaced with a single _Zombies.AttackAnimalsPeaceful_ parameter. For more granular control over specific animal classes, you can still use the _Zombies.AttackAnimalsCustom_ parameter.
    - Some larger items (shovel/pitchfork/wood axe) were removed from the list of thematic throwable projectiles. The minimum weight required for a thrown projectile to deal damage was also reduced from `200g` to `100g`.
    - Fixed an issue that caused animals to attack vehicles too frequently.
    - Fixed an issue where certain attack types could still trigger the player's stun animation in God Mode.
    - Major refactoring and optimization of the network synchronization system for boolean values.
    - Unnecessary configuration parameters have been removed from the infected injury system. These parameters were unlikely to be customized by anyone, as they were more suitable as script constants rather than configurable options. Therefore, they have been moved to constants, reducing the number of redundant parameters in the config. ⚠️ List of removed parameters:
        - InjuryHandlerInjuredOneArmAttackMultiplier
        - InjuryHandlerInjuredBothArmsAttackMultiplier
        - InjuryHandlerInjuredOneArmBreakingDoorChanceMultiplier
        - InjuryHandlerInjuredBothArmsBreakingDoorChanceMultiplier
        - InjuryHandlerInjuredOneArmStunChanceMultiplier
        - InjuryHandlerInjuredBothArmsStunChanceMultiplier
        - InjuryHandlerInjuredOneArmPainMultiplier
        - InjuryHandlerInjuredBothArmsPainMultiplier
        - InjuryHandlerInjuredOneArmBleedingChanceMultiplier
        - InjuryHandlerInjuredBothArmsBleedingChanceMultiplier
        - InjuryHandlerInjuredOneLegSpeedLimit
        - InjuryHandlerInjuredBothLegsSpeedLimit
        - InjuryHandlerInjuredOneLegJumpHeightMultiplier
        - InjuryHandlerInjuredBothLegsJumpHeightMultiplier

---

You can always check what has changed in the [Default configuration file](https://github.com/ysaroka/InediaInfectedAI/wiki/Default-configuration-file), which is updated after each modification update. You can also view the configuration file DIFF between the latest versions [here](https://www.diffchecker.com/h20iN5sL/).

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


