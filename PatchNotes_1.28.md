### ☑️ 1) Improved the ranged attack mechanics of infected (_Zombies.RangeAttacksHandlerIsActive_).

Now the check for whether an attack can be performed happens more frequently, and damage zones vary depending on the type of strike:
- Bottom-up attacks - typically damage the players legs, sometimes arms and torso, and do not damage the head.
- Top-down attacks - have a high chance of damaging the head, a medium chance for arms and torso, and no chance to damage the legs.
- Center attacks - standard weight distribution.

Minor fixes:
- Fixed an issue where attacks performed by this mechanic were applied without delay, i.e., at the moment the animation started.
- Zombies will no longer deal damage if their attack animation is interrupted as a result of the infected being stunned by the players attack.
- Zombies will now try to turn toward the player before starting their attack animation.

### ☑️ 2) New infected parameters have been added that allow you to globally affect the throw force (distance) and spread (accuracy) of all projectiles for any type of infected.

- [Zombies.ThrowingProjectilesHandlerThrowForceMultiplier](Description#zombiesthrowingprojectileshandlerthrowforcemultiplier) - with this parameter, you can adjust the throw force multiplier (initial projectile velocity) applied to all projectiles used by the infected. Indirectly, this parameter affects throw distance, since if the infected does not have enough initial velocity to reach the target, it will not perform the throw.
- [Zombies.ThrowingProjectilesHandlerSpreadMultiplier](Description#zombiesthrowingprojectileshandlerspreadmultiplier) - using this parameter, you can adjust the projectile spread multiplier (accuracy) applied to all projectiles used by the infected. The higher this multiplier is, the less accurately the infected will throw projectiles, correspondingly, the lower it is, the more accurate they will be.

### ☑️ 3) A parameter _Players.HeadgearItemsWithVomitProtection_ has been added, allowing configuration of masks and headgear that protect against vomit caused by the mechanics of searching and butchering infected.

With [Players.HeadgearItemsWithVomitProtection](Description#playersheadgearitemswithvomitprotection), you can include or exclude headgear items that provide protection against vomit caused by the mechanics of searching and butchering of infected bodies.

By default, protection against vomit is added for motorcycle helmets, and removed for certain masks that are not supposed to provide it:
```json
"Players": {
    ...
    "HeadgearItemsWithVomitProtection": {
        "CrookedNose": 0,
        "SantasBeard": 0,
        "HockeyMask": 0,
        "MotoHelmet_ColorBase": 1
    }
    ...
}
```

☝️ The vomit protection that was previously provided by motorcycle helmets has been removed from the code and moved into the config. Therefore, in order for motorcycle helmets to provide protection again, you need to add this parameter mentioned above to your configuration file, as it will not appear there automatically.

Keep in mind that if a mask is not included in this list, it is assumed by default to provide protection against vomit (since most masks do), and if a headwear item is not included in this list, it is assumed not to provide protection against vomit (since most headwear items do not protect against vomit).


### ☑️ *) Fixes:
- A speed limit has been added for infected in water depending on depth: above `0.2` meters - jogging speed, above `0.7` meters - walking speed. This makes infected less dangerous at greater depths and allows the player to escape by swimming away.
- The frequency of the infected vehicle-attack handler has been increased several times, allowing infected to detect attack opportunities more often. Overall, this has reduced cases where infected behave sluggishly near vehicles instead of attacking them.
- Now, when a player is stunned while on a ladder, they will slightly fall to the ground as if from a light knockout. The old method of detaching a player from a ladder at great height through unconsciousness has also been removed, this will now happen via a light knockout trigger as well, without screen blackout. Actually, I quite liked the animation of this "knockout", and it’s possible that in the future a full handler and configuration parameters will be added, allowing creatures to put the player into a light knockout with various chances and conditions.
- Added speed adjustment for infected in Search Mode based on their turning angle, resulting in smoother movement and reducing the number of situations where they got stuck on environmental objects due to overshooting their path at high speed.
- A small refactor of the infected speed adjustment functionality has been made, so those who configured the _Zombies.Speed*_ parameters should be attentive. If you encounter any speed-related issues after this update, please report them to me on [Discord](https://discord.gg/y2kF9PjPts).
- The conflict between the vanilla Vault command and Inedia commands has likely been fixed. This issue caused infected to perform long double-jumps over fences, occasionally clip through walls, and exhibit strange behavior. "likely" because these issues are extremely difficult to reproduce, and the fixes are essentially being applied blindly. While there are a few test cases to identify the main symptoms, they may not cover the full spectrum of the problem. Consequently, infected might still behave oddly after jumping over obstacles, this will require further observation. Fortunately, the bug occurs quite rarely and isn't critical.
- It is likely that the bug causing occasional double hits has been fixed, where an infected, before finishing the first attack, manages to perform a second one.
- A small delay has been added after the animation of a creature striking vehicles/irritating items, but without an additional check to see whether the strike is still possible after the delay, since that would require significant reworking of the attack logic for vehicles/irritating items, and there isn’t enough time for that at the moment.

You can always check what has changed in the [Default configuration file](Default-configuration-file), which is updated after each modification update. You can also view the configuration file DIFF between the latest versions [here](https://www.diffchecker.com/PBm2QMBr/).

### ☑️ *) 🔥Hotfixes (25.07.2026):
- Added stomach content clearing after vomiting, but only when it is caused by Inedia, vanilla triggers remain unchanged. It appears to be an issue or feature of the vanilla game after a certain update. However, in my opinion, it shouldn't work like this: after vomiting, the stomach contents should be emptied instead of continuing to restore food/water values. In vanilla mechanics, the issue is most noticeable when trying to eat or drink more than the stomach can hold. The BI report is [here](https://feedback.bistudio.com/T199924), they might fix it someday.
- Fixed an issue that allowed creatures to attack dead players while they were inside vehicles. The same issue also allowed creatures to attack the vehicle itself if it contained a dead player.
- Fixed a compatibility issue with `VPP` that prevented Inedia debuffs from being removed when healing the character using the "J" key.
- Apparently, after one of the vanilla game updates, infected started targeting the player in situations where they shouldn't - for example, when the player silently shoots and detonates a fuel station. Because infected now target the player in this (and possibly some other) situations, their Search Mode is being activated in response to this vanilla trigger. As a result, they immediately switch their search target from the fuel station to the player. This issue has been fixed by preventing infected from responding to any vanilla irritants for a certain number of seconds after their Search Mode is activated. This may potentially introduce some other, currently unforeseen issues, but I think it should be fine. We'll see.
- Added a workaround that temporarily disables infected from acquiring their vanilla target when taking damage from silent weapons. This was necessary because, in the vanilla game, when infected are damaged by a silent weapon, they target the player who dealt the damage, regardless of the distance. This caused `InediaInfectedAI` to activate the Search Mode, making the infected immediately run toward the player, which is unrealistic and should not happen. In short, now infected will no longer immediately detect the player when taking damage from a suppressed weapon.
- The issue was fixed where infected would not become irritated when the return-to-spawn mode was activated, causing them to return extremely slowly. Now they sprint back to the spawn point. The value of the `Zombies.ReturnToSpawnRadiusMeters` parameter was also reduced from `80` to `60` (in already generated configs, this value will have to be changed manually), as testing showed that a value of `80` created a return area that was too large and this did not cause problems for players because infected often returned to a location that was quite far away from the actual spawn point.
- Fixed an issue where the `Inedia Long Vision` mechanic was not activated when infected became irritated without entering Search Mode, for example, after taking damage from a suppressed weapon. Now, in such cases, infected will also search for a target within a large range (`Inedia Long Vision` mechanic) for `Zombies.LongVisionPersistAfterIrritationSeconds` seconds, similarly to how it works after entering Search Mode.
- Fixed an issue where phantom gunshot sounds from certain weapons, triggered by head pain (`Inedia Pain System`), were not being played.
- Now, if the `Inedia Pain System` triggers vomiting, its animation will not be queued (only the food/water loss effect will remain). Previously, if a character vomited while inside a vehicle, on a ladder, or while swimming, the animation would be queued and only played after the character finished the current animation, for example, after getting out of the vehicle.
- A bug has been fixed that caused intermittent `ScriptCallQueue::Call()`-related errors to appear in the logs and, in some cases, server crashes.
The issue was caused by the fact that when invoking a function via `CallLater()`, `optional` parameters still had to be explicitly passed, otherwise, they were being passed as `void`, which led to the problems.

You can always check what has changed in the [Default configuration file](https://github.com/ysaroka/InediaInfectedAI/wiki/Default-configuration-file), which is updated after each modification update. You can also view the configuration file DIFF between the latest versions [here](https://www.diffchecker.com/zI2MXeUx/).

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


