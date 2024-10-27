### ☑️ 1) A medication has been added to increase the healing speed of broken limbs: "Calcium hydroxyapatite caps", item class - "InediaInfectedAI_Calcium".
Parameters [Players.LimbsBreakCalciumDurationSeconds](https://github.com/ysaroka/InediaInfectedAI/wiki/Description#playerslimbsbreakcalciumdurationseconds) for setting the medication duration and [Players.LimbsBreakCalciumHealingMultiplier](https://github.com/ysaroka/InediaInfectedAI/wiki/Description#playerslimbsbreakcalciumhealingmultiplier) for adjusting the limb healing speed multiplier have also been added.

Please note that the medication also affects the healing speed of vanilla leg breaks.

Since one capsule heals breaks over its duration, the medication's spawn rate has been made quite rare. You can find the _types.xml_ for this medication in the root of the modification add-on, directory "types".

### ☑️ 2) A parameter _Zombies.DamageToZombieBodyPartsPiercingIsActive_ has been added, allowing you to disable penetrating bullet damage to multiple body parts of the infected.
https://github.com/ysaroka/InediaInfectedAI/wiki/Description#zombiesdamagetozombiebodypartspiercingisactive

### ☑️ 3) Added the option to configure the type of notification message the player receives when attempting to open destroyed door.
This can be done using the [Players.DestroyedDoorNotificationType](Description#playersdestroyeddoornotificationtype) parameter.

### ☑️ 4) The logic for dealing melee damage with heavy attacks when the arms are injured has been changed.
Now, a character with heavily injured arms can perform a heavy attack on the infected, however, this attack will not be able to heavily stun the infected.

### ☑️ 5) Rebalance:
- The default duration of breaks (parameters _Players.#LIMB#BreakDurationSeconds_) has been changed from "900" to "1000" seconds to match the vanilla leg break, which lasts "1000" seconds under the effect of a splint.

### ☑️ *) Fixes:
- The issue where the player's death was logged multiple times by KillFeed mods has been fixed. Also the bug that caused KillFeed mods to register player headshots as suicides has been fixed. If you disabled the _Zombies.DamageToPlayerHandlerIsActive_ parameter for "SurvivorBase" for this reason, you can enable it back now.
- Fixed a bug that caused _Players.SearchBodyToViewCargo*_ and some other configuration parameters to not work.
- The synchronization of boolean variables has been reworked using a bitmask to reduce the number of variables individually registered via _RegisterNetSyncVariable*()_ and to avoid potential issues, as the number of variables registered through _RegisterNetSyncVariable*()_ is limited.
- The bug where painkillers always reduced the speed debuff regardless of the limb pain level after use has been fixed. Now, after taking painkillers, the speed debuff will correspond to the limb pain level after their use.
- The speed debuff for the orange level of leg pain has been changed, it is now slightly weaker, and the character at this level of leg pain now has the ability to sprint lightly.
