### ☑️ 1) Don’t Wake the Sleeping...

Vanilla infected, **regardless of the vision multiplier** setting, could not see beyond **40 meters**, which created certain inconvenient limitations in specific situations, so the **Inedia Long Vision** mechanic has been added:
* **Agitated** infected in **Search mode** can now detect **moving** players up to **120 meters**, making them significantly more dangerous.
* **By default**, the mechanic **does not work** for infected in **CALM** mode, so there’s no need to worry that it’s extremely dangerous or that they will tear apart players on your server after this update.
* The **detection chance** depends on the infected’s **visual acuity** and the player's **movement and stance** (running, walking, crouching, or prone), and infected **cannot detect** a target using this mechanic if the target is **not moving**.
* The mechanic can be fully disabled via _Zombies.LongVisionHandlerIsActive_ parameter.

For the most part, this mechanic is about **preventing exploits** where players would, for example, shoot near a military base to lure infected away without risk, then **loot freely**.
Now, if players **agitate** the infected in this way, the infected will become **highly alert** and can easily spot those who are irritating them. The rule is very simple - you must not irritate the infected in any way, especially large groups, because now, after that, they turn into extremely alert and dangerous opponents.

This mechanic has **many settings**. You can:
- Adjust the **detection distance** of the infected in **any mode** at any **time of day**;
- Adjust the **visual acuity** of the infected in **any mode** at any **time of day**;
- Allow them to see in **CALM** mode (the default mode for most infected in DayZ when undisturbed), thus creating very dangerous bosses capable of seeing over long distances. However, keep in mind that enabling this mechanic in **CALM** mode for a large number of infected (>1000) or setting excessively large ranges could theoretically affect server FPS - but this is purely theoretical, as I haven’t thoroughly tested these aspects. All I did was spawn **300 infected** with a **120-meter** range and **didn’t notice any performance drops**. Therefore, if you want to use them in **CALM** mode or significantly increase their detection ranges, test everything yourself and proceed at your own risk.

Detailed information about the **Inedia Long Vision** mechanic and configuration parameters can be found [here](FAQ#inedia-long-vision).

[Link](Description#zombieslongvisionhandlerisactive) to the parameters in wiki.

### ☑️ 2) Now the infected can return to the spawn area after the Search mode ends.
A mechanic has been added that allows infected to return to a specified area around their spawn point **after their Search mode ends**.

This mechanic, just like the **Inedia Long Vision** mechanic, helps **prevent** situations where players **abuse** the infected by luring them away from points of interest using explosions/gunfire/horses.

Now, in such cases, the infected will usually detect players through the **Inedia Long Vision** mechanic. And if, for some reason, they fail to detect them, once the **Search mode** ends, they will still **return to their spawn area**, preventing players from looting it without consequences.

Accordingly, the _Zombies.ReturnToSpawnHandlerIsActive_ and _Zombies.ReturnToSpawnRadiusMeters_ parameters have been added to disable or configure the return area radius for this mechanic.

Due to this change, the value of the parameter _Zombies.SearchSphereRadiusMax_ has been **reduced** from `50` to `40` meters. For those who already have generated configs, I recommend adjusting this **manually**, as it will increase the time that infected attracted from long distances (`~150` meters) will move toward the target when agitated. If you leave this value at `50` meters, they will move for about `50` seconds before the search sphere expires, which is quite short, and they will almost immediately return. If the value is set to `40`, they will move toward the target for `100` seconds, which is enough not only to cover the `~150`-meter distance but also to spend a bit of time searching for the target upon arrival:
```cpp
{
    "Zombies": {
        // ...
        "SearchSphereRadiusMax": {
            "all": 40.0
        },
        // ...
    }
}
```

### ☑️ 3) Improvements in the smell system.
Now the player's smells have a radius.

You can use the [Players.SmellRadiusDefault](Description#playerssmellradiusdefault) parameter to change the smell radius for a **healthy** player, the [Players.SmellRadiusWounded](Description#playerssmellradiuswounded) parameter to change it for a **wounded** player and the [Players.SmellRadiusBandaged](Description#playerssmellradiusbandaged) parameter to change it for a **bandaged** player.

As you may recall, in the previous update I reworked the smell mechanic and prevented infected from heading straight to the player, while still allowing them to become agitated. This significantly weakened the smell mechanic, and many of you probably noticed that infected almost stopped bothering players by detecting them through smell.

However, this mechanic now poses a **real threat**, as an infected **who has exited CALM** mode can now **see very far** thanks to the **Inedia Long Vision** mechanic described above, which makes the smell mechanic truly dangerous - and for **wounded** players, whose smells are much more easily detected by infected, it becomes doubly dangerous.

A new method, `InediaInfectedAI_Restrictions.SmellsSystem_ModifyPlayerSmellRadius()`, has also been added. By overriding it, you can modify the radius of smells created by the player from your mod, allowing you to implement the desired logic depending on the player's characteristics or skills.

Also, now if the smell radius generated by the player **is zero**, no smell will be created. This allows for more flexible logic, for example, making it so that the infected react **only to wounded or bandaged** players.

⚠️ Due to the aforementioned changes, the _Zombies.SmellsSphereRadiusInCalmMode_ parameter has been modified. The modification does not change already generated values in the config after the update, so you need to **manually** set the _Zombies.SmellsSphereRadiusInCalmMode_ parameter to `1`. If you don’t do this, after this update the infected will detect players without wounds by smell too frequently, which is not very logical and does not align with the original intent of the mod:
```cpp
{
    "Zombies": {
        // ...
        "SmellsSphereRadiusInCalmMode": {
            "all": 1.0
        },
        // ...
    }
}
```

A new parameter, [Zombies.SmellsDisableVanillaIrritationSound](Description#zombiessmellsdisablevanillairritationsound), has also been added. If you are using the default values for infected sphere radii and player smells, you can ignore this information. However, if your infected spheres have radii around 500 meters, or you plan to set them that high, I recommend reviewing it.
In rare cases, users may increase the radii of infected spheres or player smells to large values, around 500 meters - for example, to make the entire city of slow infected gradually converge on the player. In such cases, performance drops are possible, and to address this issue, I recommend reviewing the description of parameter [Zombies.SmellsDisableVanillaIrritationSound](Description#zombiessmellsdisablevanillairritationsound) and enabling it.

For more detailed information about how the smells system works and the parameters for its configuration, you can check [here](FAQ#how-does-the-smell-mechanic-work).

### ☑️ 4) Improvements in the infected stun system.
You can disable all changes introduced by this update item by turning off the four new parameters:
```
Zombies.DamageToZombieShockToStunImmunityAfterMeleeHitSeconds => 0
Zombies.DamageToZombieShockToStunImmunityAfterRangedHitSeconds => 0
Zombies.DamageToZombieShockToStunIgnoreMeleeHitChancePercent => 0
Zombies.DamageToZombieShockToStunIgnoreRangedHitChancePercent => 0
```

\*\*\* _this change might really burn some players up, so there will be a lot of text ahead to explain what I did, why I did it, and what goals I was aiming for_ \*\*\*

The vanilla stun mechanic for infected was rather arcade-like and didn’t match the realism this modification aims for.
The fact that, in the vanilla game, an infected is constantly knocked back ~3 meters by a rifle shot is a cinematic myth far from reality. In reality, when a bullet hits the infected, their body receives the same impulse that the shooter experiences from the weapon's recoil. Considering that a bullet itself has very little mass and most of its momentum is directed into penetrating the body rather than pushing it away, it follows that a rifle shot — or any weapon shot in this game — shouldn’t be knocking the infected back ~3 meters. Instead, it should only slightly stagger them, triggering a brief stun animation. Currently, however, I often see situations where a single bullet repeatedly pushes an infected back, creating a stunlock, which looks extremely silly and unrealistic.

To some extent, this also applies to melee damage.
Yes, a melee hit has much greater weight and really can knock an infected back. But unless you’re Mike Tyson, pinning an infected into a corner by constantly shoving them with powerful strikes and never getting hit in return is unlikely in reality.
In real life, a creature that doesn’t feel pain or shock would quickly adapt to such attacks.

I spent a long time thinking about how to get rid of this ridiculous arcade behavior, where infected shuffle backward like crabs and can’t do anything. In the end, I decided that, in principle, an infected can be heavily stunned after a shot or blow — but not because of the physical impulse itself. Instead, it’s due to the infected being relaxed, unprepared for the hit, and their muscles contracting in response to a "sudden impact". However, after this, the infected adapts for a short time to this kind of shock and gains temporary immunity.

Thus, a new mechanic was added: after receiving a heavy stun, the infected gains brief immunity to further heavy stuns, i.e., heavy stuns will be converted into light ones (this affects only the animation, not the damage). This allows them - albeit slowly - to continue approaching the player under a hail of bullets. It also prevents the player from endlessly stunlocking infected with strong melee attacks: after the first heavy stun, subsequent heavy stuns for a short time will be converted into light stuns, giving the infected a chance to break free and retaliate.

In [this video](https://www.youtube.com/watch?v=RIQvbWo02yM), you can see the main differences between the new system and the default vanilla system.

As a result, the following mechanics and parameters were implemented for configuring these mechanics:
- Now, when receiving a heavy stun from melee or ranged attacks, the infected have the ability to ignore heavy stuns for a short period of time, converting them into light stuns (this affects only the animation, not the damage). This adds an element to the game where, after taking a heavy stun, the infected will be prepared for the next similar hit for a short period of time, bracing and mitigating its effect. This also prevents players from abusing stun-lock by cornering infected with sufficient stamina or by keeping them at bay in the case of ranged attacks. By default, this duration is set to "4" seconds, as my tests showed that this is the ideal time for the player to keep the infected at a distance with shots, while the infected still gradually advances toward them. You can change this duration using the [Zombies.DamageToZombieShockToStunImmunityAfter[Melee/Ranged]HitSeconds](Description#zombiesdamagetozombieshocktostunimmunityaftermeleehitseconds) parameters, or completely disable this mechanic by setting the parameters to "0".
- Now, when receiving a heavy stun from melee or ranged attacks, the infected can ignore it with a certain chance, and a light stun will be applied instead. This adds a random element to the game, where, for example, when dealing damage, a weapon might slip with a certain probability, or a bullet can pass cleanly through soft tissue and fail to knock the infected back. By default, the chance is set to "10" percent for both melee and ranged attacks, but it can be changed or the mechanic can be completely disabled using the [Zombies.DamageToZombieShockToStunIgnore[Melee/Ranged]HitChancePercent](Description#zombiesdamagetozombieshocktostunignoremeleehitchancepercent) parameters.

Please note that the above-mentioned parameters and mechanics will not work if the _Zombies.DamageToZombieShockToStunHandlerIsActive_ parameter is disabled. Previously, the stun mechanic had some issues, and many server owners would disable the _Zombies.DamageToZombieShockToStunHandlerIsActive_ parameter. Now, the shock mechanic works correctly, so if you had it disabled, enable the _Zombies.DamageToZombieShockToStunHandlerIsActive_ parameter for the above-mentioned mechanics to function.

### ☑️ 5) Changes to the attack mechanics of infected on unconscious players.
The previous parameter _Zombies.AttackPlayersUnconsciousHitsLimit_, which allowed setting a limit on the number of hits the infected could inflict on unconscious players, didn’t work quite as I intended. The issue was that it posed a completely different level of danger for new players on the shore compared to fully-geared players. That is, a value of "5", which was used by default, typically led to the death of players on the shore but was practically no problem for fully-equipped players.

Because of this, the _Zombies.AttackPlayersUnconsciousHitsLimit_ parameter **was removed**, marked as deprecated, and is no longer used.

Instead, a **new parameter** [Zombies.AttackPlayersUnconsciousHealthDamageLimit](Description#zombiesattackplayersunconscioushealthdamagelimit) was added, which allows setting not the number of hits, but the **amount of Health damage** the infected can deal to a player **after** the player loses consciousness. This way, regardless of gear, all players will face the same challenges when unconscious. The only downside may be significant damage to the equipment of geared players, since the infected will have to "work through" the gear to absorb the specified HP buffer. Although, arguably, this might even be a plus.

By default, this parameter is set to `20 HP`, allowing the player to survive 2–3 consecutive losses of consciousness. Like the previous parameter, it is shared by all infected. That is, if one of the infected has already dealt `20 HP` to an unconscious player, the other infected will stop attacking that player.

For this mechanic to work, the _Zombies.AttackPlayersUnconsciousHandlerIsActive_ parameter **must be enabled**.

☝️ This mechanic is fully compatible with "TerjeSkills" mod, and you can read about its interaction with "TerjeSkills" [here](Compatibility-with-Syberia-Project-2#%EF%B8%8F-5-mechanics-of-attacking-unconscious-players).

☝️ This mechanic is fully compatible with the "PvZ" mod, and you can read about its specific behavior with "PvZ" [here](Compatibility-with-PvZ#%EF%B8%8F-5-mechanics-of-attacking-unconscious-players).

### ☑️ 6) Changes in the Inedia silent shot mechanics.
The silent shot mechanics, which prevent firing a suppressed weapon more than [SuppressorShotCooldownSeconds](Description#suppressorshotcooldownseconds) times per second, have been slightly modified.
All the complicated calculations for the shot radius when exceeding the firing rate have been removed, and now everything works very simply:
* If the radius of a suppressed shot is below `80` meters and the weapon is fired too frequently, the radius is increased to `80` meters.

Thus, during rapid fire with a suppressor, regardless of the weapon, the detection radius can no longer exceed `80` meters. Naturally, an [SuppressorShotOverfireDistanceMeters](Description#suppressorshotoverfiredistancemeters) parameter has been added, allowing you to adjust this distance however you like.

### ☑️ 7) Changes in the Inedia pain system.
- Changes to the logic of receiving deep wounds from melee damage:
    - Now, the multipliers that reduce the chance of receiving deep wounds (armor, block) are applied after all other multipliers to the chance, capped at `100%`. The reason for this change is the unrealistic behavior of armor when taking blood damage close to `100%` to the head, for example, from a wolf attack. As a result of such an attack, a character would receive `100% × 3 = 300%` blood damage, since head damage is multiplied, while, for instance, a combat helmet providing `80%` protection against blood attacks would reduce this chance only to `60%`, i.e., `300% × 0.2 = 60%`. This created unrealistic situations where wolves could pierce helmets with high probability. Now, these `300%` will be first capped at `100%`, and only then will the helmet multiplier be applied, resulting in a `20%` chance, which is much closer to reality.
    - For damage from players or other survivors - the possibility of causing a deep wound with a punch or blunt item in hand (ammo = "MeleeFist\*") to any body part except the head has been completely removed.
    - The `0.5` chance multiplier for damage from survivors has been removed, as it created unrealistic situations where a survivor's knife strike could cause a deep wound with a `~30%` chance (e.g., `80%` of the knife’s blood damage, `0.8` cutting protection from the player's clothing like hunter pants, and the `0.5` multiplier). Now, receiving deep wounds from players or NPC survivors will be more realistic when sharp weapons are used.
- Now, when the character is stunned after a head hit, in addition to the short-term blur/tinnitus/slowed movement speed, they will also receive a strong weapon sway debuff. Accordingly, the _Players.WeaponSwayWhenHeadReceivingHits_ parameter was added to disable this effect.
- Now, if the character is WALKING with a broken, unstabilized leg, they will receive severe shock damage (shock damage depends on the level of pain in the leg). You can restore the vanilla mechanic by disabling the _Players.DisableVanillaBrokenLegWalk_ parameter.
- Now, if the character is crawling with hand pain, they will receive shock damage.
- Now, the chance of heavy stunning an infected by a character with orange or red arm pain no longer completely disables the ability to stun the infected but instead only reduces the stun chance. A slight reduction in stun chance has also been added for the yellow arm pain level. Additionally, heavy stun will no longer work at all if the character has a broken arm, regardless of the pain level. For this to work, the _Zombies.DamageToZombieHandlerIsActive_ and _Zombies.DamageToZombieShockToStunHandlerIsActive_ handlers must be enabled).
- Explosion pain (shock) damage has been slightly reworked. Previously, shock damage from explosions was calculated based on Health damage, which caused mines to deal too little pain damage. Now the damage is correctly determined from Shock damage, and it falls back to Health damage only if the explosion deals 0 Shock damage.
- The chance of receiving deep wounds from falls/collisions with vehicles/accidents/explosions has been slightly increased. However, armor now reduces this chance. For example, in the event of an accident, a character will no longer receive a deep head wound if they are wearing a helmet that provides 100% protection against melee blood damage. Or if the character falls from a great height while wearing good boots, they won’t get a deep wound on their legs.
- The description of the medication "Sorbifer Durules" has been slightly modified, as the phrase "... support healing processes ..." was misleading, suggesting that the medication restores overall health or heals wounds. In reality, the medication only accelerates blood recovery.
- The multiplier for receiving deep wounds from projectiles, which was previously `0.5` of the original chance of any bleeding, has been removed from the code and moved to the projectile parameter _Parameters.TargetDeepWoundChanceMultiplier_, which now defaults to `0.5`. If you haven’t customized this parameter, you can ignore this information and nothing will change for you. However, if you have modified this parameter for any projectiles, it is recommended to reduce it by half, since the hardcoded `0.5` multiplier has been removed from the code.
- The duration of Morphine's effect has been changed from 60 to 90 seconds, as the 60-second duration was often insufficient for performing a complex surgery to stop internal bleeding.
- Added support for "DayZ-Bicycle" mod. Now, if the character has leg pain, they will receive shock damage while pedaling, depending on the level of pain, the presence of a fracture, and the quality of the splint, similar to the default running mechanic.
- Now removing a leaking bandage takes priority over removing a regular bandage, which will help prevent situations where players accidentally removed an effective bandage instead of the leaking one. Additionally, the action text for removing a leaking bandage has been changed to "Remove the **leaking** bandage" so that players understand what happened to their treated wound and why the bandage needs to be removed.

⚠️ Visual guides for the Inedia pain system have been updated:
- Morphine duration changed: 60 sec → 90 sec
- In the "Recovery" column for the pain status, information on the functionality of protective equipment has been added, similar to how it is presented for the statuses of deep wounds and internal bleeding.
- The information about temporary stun from receiving a headshot has been moved from the "Nuances" column to the "Debuffs" column for head pain. The duration of individual temporary stun debuffs (blurred vision, weapon sway, movement slowdown) and the effect of armor on them have also been specified.
- In the "Debuffs" column for arm pain, the information stating that the ability to heavily stun infected is lost starting at 30% pain level has been replaced with information indicating that, starting at 10% pain level, the chance of heavily stunning infected decreases proportionally as the pain level increases.
- In the "Debuffs" column for fractures, information has been added stating that with a broken arm, the character will not be able to stun an infected with a heavy attack.
- Links:
    - EN: https://github.com/ysaroka/InediaInfectedAI/wiki/Inedia-Pain-System-Visual-Guide-EN
    - RU: https://github.com/ysaroka/InediaInfectedAI/wiki/Inedia-Pain-System-Visual-Guide-RU

### ☑️ 8) Now it is possible to set priorities between creature groups in the config.
Quite often, users encountered a problem during configuration where a single infected could belong to multiple groups. For example, an NBC infected could belong to both the "ATier" group and the "NBC" group at the same time. This caused issues when, for instance, trying to disable damage from toxic zones for the "NBC" group while keeping it enabled for "ATier". In such cases, the infected would randomly select a value from one of the groups during parameter initialization, which meant NBC infected could take damage from toxic zones because they used the value from "ATier".

This can now be avoided thanks to the ability to set a priority in the _Zombies.Groups_ parameter.
For more details on how to do this, you can read about it [here](Description#one-infected-in-multiple-groups).

Because of this, in the existing [InediaInfectedAI config](Default-configuration-file), all default groups were assigned lower priorities so that these groups would not affect newly added custom user groups.

Also, all settings for the global base class "AnimalBase" and other base classes have been removed, since base classes take priority over any groups. Instead, "AnimalBase" has been moved to a separate group called "animals" with lower priority. Accordingly, the _Zombies.DiseasesToPlayerAgents_ settings, which previously applied to "AnimalBase", will now apply to the newly created "predators" group, while the _Zombies.InjuryHandlerRestoreInjuredLegAfterSeconds_ settings will apply to the "animals" group. Cows and horses have been moved to a separate group called "cattle", and the _Zombies.BloodVolumeMl_ settings have been applied to this group instead of the base classes.

### ☑️ 9) Methods have been added that allow you to integrate any skill system with Inedia medicine system.
Methods have been added to the `InediaInfectedAI_Restrictions` class, allowing you to override them in your mod to influence the success chances and duration of performing any Inedia surgical operations based on various conditions (player attributes, item, etc.), as well as to increase the experience of your skills depending on the outcome of the operation.

More details [here](Inedia-Medicine-guide#auxiliary-methods-in-scripts-that-can-influence-the-pain-system).

### ☑️ 10) Added camouflage Inedia medical case and medical kit.
Item classes:
* _InediaPain_FirstAidCase_Camouflage_
* _InediaPain_FirstAidKit_Camouflage_

The types have been updated and are located in the mod directory as before.

Both items spawn only in "Military" zones.

![FirstAid_Case_Camouflage](FirstAid_Case_Camouflage.png)
![FirstAid_Kit_Camouflage](FirstAid_Kit_Camouflage.png)

### ☑️ *) Fixes:
- A significant optimization of infected spawn time has been implemented.
    - Now, the config object for an individual infected is not created each time a new infected spawns; instead, it is taken from a cache that is formed for a single type of infected. That is, the same type of infected now uses a single config object regardless of the number of infected. According to my tests, when spawning 300 infected, this sped up their spawn time by roughly 10 times, correspondingly reducing the server load.
    - In addition, the functionality for caching a zombie's group membership has been heavily optimized, which, according to my tests, further accelerated the spawn time by several times when spawning 300 infected.
- The animation of thrown objects by infected has been greatly improved. Now, the impulse applied to the object is not random; instead, it makes the object rotate perpendicular to the plane of the throw, in the same direction as if it were thrown by a real person. As a result, 95% of objects now have perfect flight animation. You definitely have to see the flight of the "FirefighterAxe" ;). As for the remaining 5% - it seems not all models have a default vertical orientation. Because of this, for example, sticks and logs don’t fly very realistically, rotating in the wrong plane. However, it’s still a big improvement compared to before.
- The default value of the projectile parameter _Parameters.ThrowConditionGroundTargetDistanceMax_ has been changed from `50` meters to `1 000 000` meters, as the low value caused infected to stop throwing items when they were in structures more than 50 meters above the ground.
- Fixed an issue where fracture stabilization did not affect the weapon sway multiplier while aiming.
- The actions of administering blood and saline no longer deal shock damage when the arms are injured.
- Fixed an issue in the mechanics of _Zombies.DiseasesToPlayerAgents_ parameter, where with the _AddOnlyIfBleeding_ sub-parameter enabled, agents were not transmitted if the transmission condition was triggered at the moment bleeding was applied. Now, if a creature causes bleeding and the transmission condition is met, the survivor will receive these agents.
- Fixed an issue where mine explosions did not attract the infected.
- Fixed an issue where the parameter _Zombies.DamageToZombieWeaponsMultipliers_ did not work for damage dealt to players by animals and grenades. Now, if you set a damage multiplier for grenade ammo or an animal attack ammo, it will be applied to the damage received by the player.
- A highly optimized method for generating vanilla noise (a rather resource-intensive procedure) that was used to trigger infected from CALM mode. Now, noise is generated no more often than once every 3 seconds, and multiple noises cannot be created closer than 10 meters from each other. This should resolve some performance issues observed when vanilla noise was generated frequently - for example, when infected were attacking a vehicle (vanilla noise was generated with every hit from each infected to keep them in an aggressive state).
- The speed at which infected switch to search mode has been slightly increased. This should prevent situations where an infected, after being agitated, would spend a few seconds transitioning into search mode, during which it would run completely in the wrong direction because it was still in vanilla mode, then turn around and finally run towards the correct source of irritation.
- Raycasts have been slightly optimized: slower methods were replaced with faster ones where appropriate. It’s unlikely, but hypothetically there could be issues with the functionality of jumping, attacking a player in a vehicle, dodging mechanics, or infected attacking players inside buildings. If you encounter any problems, please report them immediately. However, the issue must be confirmed after a server wipe with only the "InediaInfectedAI" mod installed, without any other mods.
- For infected that use the jumping attack (parameter _Zombies.JumpAttackHandlerIsActive_), the ability to use it against unconscious players has been disabled. This likely sometimes caused the infected to jump onto the player’s back and, when switching to vanilla mode, be unable to get off. That is, they would stay on the player’s back until the player regained consciousness instead of dispersing.
- Fixed a bug in the Inedia Pain System that could cause an item the character was restrained with to be knocked out, effectively freeing them. For example, handcuffs or a rope could be knocked out. Now, the knock-out functionality does not work if the character is in a restrained state.
- The **\idmgdebug** and **\iirrdebug** commands have been replaced with **\idebug dmg** and **\idebug irr**. In the future, more debuggers will likely be added to **\idebug**, but for now, there are only two. You can find all the information about the command on the [wiki](Description#admin-privileges-and-commands).
- Bears were dying very slowly from blood loss because their blood volume (_Zombies.BloodVolumeMl_), determined by weight, was `10 liters`, and the default maximum bleeding rate (_Zombies.BloodLossRateMaxMl_) of `60 ml` was used, which is quite low for a large creature. For cows and horses, the situation was even worse: they had `30 liters` of blood, meaning they died three times slower than bears. As a result, it was decided to increase the blood volume for bears to `15 liters`, while also increasing the maximum bleeding rate to `120 ml`, which will allow them to die slightly faster than before, but for that to happen, it will require dealing twice as much damage as before. The maximum bleeding rate for cows and horses was also increased to `120 ml`. To make all of this work in the current configs, the new settings need to be transferred from the configuration file for the aforementioned parameters. The default configuration file is always available [here](Default-configuration-file).
- Added an anti-clip handler that prevents infected from passing through any objects while jumping. According to tests, this solution fixes about 95% of cases where infected clip through textures. There are still rare instances where they manage to do it for some reason, but it’s no longer a significant issue since the problem was already fairly uncommon.

You can always check what has changed in the [Default configuration file](Default-configuration-file), which is updated after each modification update. You can also view the configuration file DIFF between the latest versions [here](https://www.diffchecker.com/EjgFZXRo/).
