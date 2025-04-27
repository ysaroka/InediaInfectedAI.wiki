### ☑️ 1) Fixing compatibility issues with "TerjeSkills".
Fixed an issue where a character with the "Strength -> HeavyAttacksForce" perk at level 5 could kill infected with around 100 HP in a single hit, completely ignoring their defense. In other words, the skill was working incorrectly: it did not increase damage at all up to level 5, and at level 5 it ignored defense entirely, resulting in one-shot kills. If for some reason a character with this skill leveled up to 5 continues to one-shot an infected, you can try increasing the infected HP through the vanilla config (`config.cpp`), as "TerjeSkills" intercepts the `EEHitBy()` handler after "InediaInfectedAI". Consequently, "InediaInfectedAI" cannot control any damage from "TerjeSkills" that exceeds the infected HP in a single hit, as in this case, "TerjeSkills" itself kills the infected. Alternatively, you can reduce the damage percentage increase for the skill itself, so that "TerjeSkills" cannot kill the infected with one hit, which will also work.

As a result, the following skills have been fixed and now work as intended (the impact of these perks will now also be reflected in the final damage output displayed by the \idmgdebug command):
* Strength -> LightAttacksForce (increases damage of light attacks against all creatures)
* Strength -> HeavyAttacksForce (increases damage of heavy attacks against all creatures)
* Hunting -> ExperiencedHunter (increases ranged weapon damage against animals)
* Hunting -> KnowledgeAnatomy (increases melee damage against animals, multiplied by the Strength-multiplier for all creatures)

Fixed a compatibility issue, where the "Stealth -> ShadowTracker" skill was incorrectly affecting the footstep noise of a sprinting character (it should not affect a sprinting character).

Additionally, for those using "TerjeSkills" without "TerjeMedicine", it is recommended to review this new section of the compatibility guide:
https://github.com/ysaroka/InediaInfectedAI/wiki/Compatibility-with-Syberia-Project-2#%EF%B8%8F-2-inedia-fracture-system

### ☑️ 2) Added the ability to modify the default bleed rate for deep wounds, with separate settings for conscious and unconscious characters.
https://github.com/ysaroka/InediaInfectedAI/wiki/Description#playerslimbsdeepwoundconsciousbleedratemultiplier

### ☑️ 3) The ability to specify the time frame in seconds during which shock damage accumulation, activated by the parameter _Zombies.DamageToZombieShockToStunCumulativeDamage_, will be active has been added.
https://github.com/ysaroka/InediaInfectedAI/wiki/Description#zombiesdamagetozombieshocktostuncumulativedamagetimeframeseconds

### ☑️ *) Fixes:
- Fixed a bug where the parent `ZombieBase.EEHitBy()` was sometimes not called, which interfered with the functionality of other mods subscribed to this hook.
- A petrol lighter was added to the custom irritants configuration (parameter _Zombies.CustomIrritants_) because it can be ignited in the "SimpleMatch" mod.

You can always check what has changed in the default configuration file, which is updated after each modification update:
https://github.com/ysaroka/InediaInfectedAI/wiki/Default-configuration-file
