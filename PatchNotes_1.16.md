### ☑️ 1) A parameter _Zombies.DamageToZombieBodyPartsPiercingIsActive_ has been added, allowing you to disable penetrating bullet damage to multiple body parts of the infected.
https://github.com/ysaroka/InediaInfectedAI/wiki/Description#zombiesdamagetozombiebodypartspiercingisactive

### ☑️ *) Fixes:
- The issue where the player's death was logged multiple times by KillFeed mods has been fixed. Also the bug that caused KillFeed mods to register player headshots as suicides has been fixed. If you disabled the _Zombies.DamageToPlayerHandlerIsActive_ parameter for "SurvivorBase" for this reason, you can enable it back now.
- Fixed a bug that caused _Players.SearchBodyToViewCargo*_ and some other configuration parameters to not work.
- The synchronization of boolean variables has been reworked using a bitmask to reduce the number of variables individually registered via RegisterNetSyncVariable*() and to avoid potential issues, as the number of variables registered through RegisterNetSyncVariable*() is limited.
