# Compatibility with Syberia Project

If you know of any additional compatibility details not covered in this guide, please write about them in Discord, and I will update the guide.

### Information on compatibility with Syberia Project received from other players

Please note that the dot in the Inedia parameter indicates JSON nesting.

That is, for example, the parameter _Zombies.ParameterName_ means:

    "Zombies": {
        "ParameterName": ...
    }

### ☑️ 1) Compatibility mod

First and foremost, you need to install the compatibility mod [InediaInfectedAI_SyberiaProject_Compatibility](https://steamcommunity.com/sharedfiles/filedetails/?id=3304820568), which resolves certain compatibility issues with "Syberia Project" that cannot be fixed with scripts.

This mod does not require a client-side component and is only connected on the server with the launch parameter "-servermod". Alternatively, you can pack it into your own mod if you wish.

You are free to repackage, re-upload, modify, and do anything you want with this mod.

### ☑️ 2) _Zombies.SearchBodyToViewCargo_ parameter

"Syberia Project" has its own system for searching corpses, so it can be disabled in "InediaInfectedAI" mod (_Zombies.SearchBodyToViewCargo_ => 0).

### ☑️ 3) _Zombies.CanBeButchered_ parameter

"Syberia Project" doesn't allow modifying "ActionSkinning", or more precisely, the completion of this action, so dropping items after butchering a zombie's body won't work.

Therefore, the _Zombies.CanBeButchered_ parameter is meaningless in combination with the "Syberia Project" mod and should be disabled (_Zombies.CanBeButchered_ => 0).

### ☑️ 4) Disabling "Syberia Project" door-breaking mechanics

You need to disable doors breaking handler in "Syberia Project" (parameter _CfgSyberia.ZombieSystem.zombieOpenDoorEnable_), because there it does not have functionality that is required for "InediaInfectedAI" mod to work correctly, i.e. functionality that switches zombie search mode if he cannot knock down a door. In this case - zombie will simply get stuck in door until the search mode ends, which is a very long time.

### ☑️ 5) Inedia Pain System

The "InediaInfectedAI" modification includes a fully-fledged [limb pain debuff system](FAQ#how-does-the-player-pain-system-work).

The "Syberia Project" also has its own pain system.

While you can use both systems simultaneously, it may create some confusion in understanding what has happened to the character.

Therefore, for those using the "Syberia Project", I recommend increasing the value of the "InediaInfectedAI" parameter:

    "Players": {
        ...
        "PainHealingRatePerSecondPercent": 0.5,
        ...
    },

... thereby speeding up the limb recovery rate and thus making Inedia pain debuffs simply short-term pain debuffs that quickly fade away.

Alternatively, you can completely disable the pain system in "InediaInfectedAI":

    "Players": {
        ...
        "PainSystemIsActive": 0,
        ...
    },

### ☑️ 6) _Players.NoiseMultiplier*_ parameters

"Syberia Project" has its own increased multipliers of noise produced by the player, which are multiplied by the multipliers of this mod, and infected start hearing the player too well.

To prevent this, it is necessary to set all the noise multipliers of "InediaInfectedAI" to "1":

    "Players": {
        ...
        "NoiseMultiplierDay": 1,
        "NoiseMultiplierNight": 1,
        "NoiseMultiplierCrouchDay": 1,
        "NoiseMultiplierCrouchNight": 1,
        ...
    },

### ☑️ 7) Transmission of disease agents

The "InediaInfectedAI" supports transmitting disease agents to the player when taking damage from infected.

By default, the mod is configured to transmit vanilla sepsis when the player gets a cut.

"Syberia Project" has its own sepsis and its own status transmission mechanics.

Essentially, this mechanic is fully compatible with "Syberia Project", and you can use it to transmit any custom diseases to the player.

However, the default parameters are not suitable for "Syberia Project", and if you do not need to transmit any custom diseases to the player, simply disable it:

    Zombies.DiseasesToPlayerHandlerIsActive = 0

### ☑️ 8) Mechanics of attacking unconscious players

Both mods have a mechanic that allows infected to attack unconscious players.

Therefore, if you need to disable this mechanic, you must disable it in both mods: the _CfgSyberia.ZombieSystem.zombieAttackPlayersInUnconscious_ parameter for "Syberia Project" and the _Zombies.AttackPlayersUnconscious_ parameter for "InediaInfectedAI".

In case you need to enable finishing off unconscious players, keep in mind that in "InediaInfectedAI" there is a parameter _Zombies.AttackPlayersUnconsciousHitsLimit_ that allows infected to deliver a limited number of blows while the character is unconscious. If you want the finishing off of infected in "Syberia Project" to work correctly, you need to set this parameter's value to "-1".

### ☑️ 9) _Zombies.VisionRangeMultiplier*_ parameters

"Syberia Project" completely overrides the vanilla method `AITargetCallbacksPlayer.GetMaxVisionRangeModifier(...)`, without calling the parent, and consequently, no other mods can affect the visibility range multiplier for the infected.

Therefore, the parameters "InediaInfectedAI" _Zombies.VisionRangeMultiplier*_ will not work and are meaningless.
