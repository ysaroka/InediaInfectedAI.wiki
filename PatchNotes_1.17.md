### ☑️ 1) Support for Syberia Project and TerjeMods (Syberia 2.0).
The config that modified head damage for the infected was removed from config.cpp because it created conflicts with some mods that changed the same parameters, such as the "Syberia Project".

Now, the increase in head damage to the infected is handled through scripts, rather than through the game configuration.

⚠️⚠️⚠️ As a result, the server mod "InediaInfectedAI_SyberiaProject_Compatibility" is no longer needed and will be removed from the workshop. Also, those who have this mod installed ⚠️must delete it⚠️, otherwise the head damage to the infected will be increased by 4 times, as it will be amplified both by the scripts and the compatibility mod.

Added compatibility with "TerjeSkills" and "TerjeMedicine" (Syberia 2.0):
* Now the perks Stealth->QuietStep, Stealth->Ninja, Stealth->ShadowTracker affect the noise of footsteps in "InediaInfectedAI".

It was decided to abandon the compatibility of the Inedia pain system with the Syberia pain system, as their simultaneous operation is quite illogical and also leads to strange issues. Therefore, if you are using Syberia, it is highly recommended to completely disable the Inedia pain system:

    "Players": {
        ...
        "PainSystemIsActive": 0,
        ...
    },

Accordingly, the compatibility guides have been updated with this information. There, you can also find more detailed information about the issues with the simultaneous operation of the two pain systems.

Initial guide for compatibility with Syberia 2.0 (will probably be expanded over time):
https://github.com/ysaroka/InediaInfectedAI/wiki/Compatibility-with-Syberia-Project-2

### ☑️ 2) A new parameter _Players.LimbsBreakSystemIsActive_ has been added, allowing you to completely disable the limbs break system.
Previously, this was done using the parameter _Players.LimbsBreakChancesMultiplier_, and I did not like this method. However, using the parameter _Players.LimbsBreakChancesMultiplier_, the limbs break system can still be disabled by setting it to "0".

### ☑️ 3) A new parameter _Zombies.AttackPlayersUnconsciousHandlerIsActive_ has been added, allowing the disabling of the infected attack handler for unconscious players.
This is necessary because some mods manage this mechanic themselves, and a mechanism for fully disabling it was required. For example, in the new Syberia 2.0, there is a separate perk that controls this mechanic.

The _Zombies.AttackPlayersUnconscious_ parameter has been removed due to redundancy.

### ☑️ 4) Excessive blood glow at night has been reduced.
It hasn't been completely removed to keep the blood visible, but it has been significantly minimized so that the blood doesn't appear too unrealistic.

### ☑️ *) Fixes:
- Fixed an issue where infected could sometimes pass through closed doors. The problem occurred because the vanilla game engine, when handling collisions, would push the infected upwards. When they were in this "floating" state, they lost collision with doors. The "InediaInfectedAI" continued to lead them through the doors, but due to the lack of collision at height, they were able to pass through them. Now, I disable the Inedia-script when an infected is airborne, thereby preventing passage through walls in such states.
- Fixed a bug where the shock damage multipliers _Zombies.DamageToPlayerShockMultiplier_ affected the pain damage received by the player. Now, only the multipliers _Zombies.PainToPlayer*Multiplier_ affect pain damage.
- A flaw has been fixed that caused infected to perform downward jumps from dangerous heights when trying to exit a stuck state, regardless of the player's position. This allowed players to abuse the mechanic in certain buildings by standing in a safe spot and waiting for the infected to break their legs. Now, when attempting to exit a stuck state, the infected will not perform a downward jump if it could harm them.
- Fixed an issue where the Chinese Simplified language was not activated.
