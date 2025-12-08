### ☑️ 1) The old backstab logic with injured hands has been changed.
With the old logic, if you tried to perform a backstab while your arms were in pain, it simply wouldn’t trigger, and players often couldn’t understand why, assuming it was a bug.
Now the character will always play the backstab animation; however, if their arms are injured, they will make a pain sound, and the infected won’t die at the end of the animation.

However, this will only work if the infected has damage processing enabled - parameter _Zombies.DamageToZombieHandlerIsActive_ = 1.
Otherwise, the logic remains the same: the character simply won’t perform the backstab.

### ☑️ 2) Inedia Pain System: Torso pain debuff updated.
As experience has shown, the torso pain was not a very strong debuff, especially on servers with high stamina regeneration multipliers (stamina recovered very quickly between reset intervals).

Therefore, stamina regeneration has been disabled for a certain number of seconds after a reset. By default, this value is `10` seconds, and it can be changed using the parameter [Players.DisableStaminaRegenWhenTorsoPainDurationSeconds](https://github.com/ysaroka/InediaInfectedAI/wiki/Description#playersdisablestaminaregenwhentorsopaindurationseconds).

Due to this change, the chances of stamina depletion were reduced from 5%–15% per second to 3%–10% per second.

### ☑️ 3) Inedia Pain System: Changes to weapon sway mechanics with injured hands.
According to feedback from some mod users, the weapon sway with injured player hands was too intense and unrealistic. Therefore, small adjustments have been made to this mechanic:
* The sway frequency on both axes has been reduced by 25%, making the movement slightly slower and smoother.
* The sway amplitude on both axes has been halved, as it was previously too strong.
* Additionally, the sway amplitude on the X-axis has been reduced by another 50% compared to the Y-axis, since in reality injured hands mainly affect weapon stability along the Y-axis.
* The reduction in sway amplitude on both axes will **not** apply when the character aims from the hip, preserving the additional difficulty of hip aiming with injured hands at its previous level.
* A bug has been fixed where the smoothness of the sway depended on the current client-side FPS.

### ☑️ *) Fixes:
- Often, when zombies jumped, due to the way collisions are implemented in the DayZ engine, they would bounce off walls like balls at very high speed. This looked strange and sometimes caused problems, as zombies could end up in places they weren’t supposed to reach. To address this, a feature was introduced that applies a slowdown whenever their jumping speed exceeds a certain threshold, effectively mitigating this engine quirk. As a result, they will still bounce off objects like balls - since that’s an inherent engine behavior - but they won’t fly off farther than 3 meters.
- Fixed a minor issue that caused parameter values not to work for infected groups when the configuration file was first created (i.e., when it was initially generated on disk).
- Fixed an issue where the reverse damage from the test character (the \iplayer command) did not take into account the weapon damage multipliers specified by the _Zombies.DamageToZombieWeaponsMultipliers_ parameter.
- Fixed an issue where the damage multiplier set by the _Zombies.DamageToZombieWeaponsMultipliers_ parameter did not affect the amount of bleeding received by the infected.

You can always check what has changed in the [Default configuration file](Default-configuration-file), which is updated after each modification update. You can also view the configuration file DIFF between the latest versions [here](https://www.diffchecker.com/8cH7MCAG/).
