# Compatibility with TerjeMods (Syberia 2.0)

> This is a compatibility guide for "Terje\*" mods (the new Syberia 2.0). Information about compatibility with the older version (Syberia Project 1.0) can be found [here](Compatibility-with-Syberia-Project).

"InediaInfectedAI" is fully compatible with the "TerjeSkills" and "TerjeMedicine" mods.

Inedia noise irritants from footsteps take into account "TerjeSkills" perks: _Stealth->QuietStep_, _Stealth->Ninja_, and _Stealth->ShadowTracker_.

If you use "TerjeSkills" without "TerjeMedicine", the _Athletic->StrongBones_ perk will affect the chance of fractures added by the Inedia pain system.

Below is a list of actions (compatibility details) provided by mod users that need to be performed for proper compatibility between "InediaInfectedAI", "TerjeSkills", and "TerjeMedicine".

If you know of any additional compatibility details not covered in this guide, please write about them in Discord, and I will update the guide.

### Information on compatibility with TerjeMods received from mod users

Please note that the dot in the Inedia parameter indicates JSON nesting.

That is, for example, the parameter _Zombies.ParameterName_ means:
```json
"Zombies": {
    "ParameterName": ...
}
```

### ☑️ 1) Compatibility mod with TerjeSkills
This point is relevant only if you are using the "TerjeSkills" mod.

For proper compatibility of this mod with "TerjeSkills", it is recommended to use the compatibility mod [InediaTerjeCompatibility](https://steamcommunity.com/sharedfiles/filedetails/?id=3471553607). Please note that this is a general compatibility mod for all Inedia mods with Terje mods, which, in addition to the necessary fixes, also makes some balancing adjustments to the bonuses provided by various perks. For more details, refer to the compatibility mod's steam page. You are free to modify, repackage, and do anything you like with the compatibility mod.

### ☑️ 2) Inedia Pain System

This point is relevant only if you are using the "TerjeMedicine" mod.

The "InediaInfectedAI" modification includes a fully-fledged [limb pain debuff system](Inedia-Pain-system-guide).

The "TerjeMedicine" also has its own pain system.

While you can use both systems simultaneously, it may create some confusion in understanding what has happened to the character, because the Inedia pain system does not affect the Syberia pain system in any way. For example, it will be unclear why a Inedia fracture or wound doesn't cause Syberia pain.

I also noticed that some debuffs reducing shock work strangely in Syberia, it feels like the shock from injured arms is reduced in a way that doesn't match the intended design. Moreover, I believe this is just the tip of the iceberg, so I strongly advise against using the Inedia pain system alongside Syberia. Using two pain systems is illogical and could lead to odd issues.

Therefore, you need to completely disable the Inedia pain system:
```json
"Players": {
    ...
    "PainSystemIsActive": 0,
    ...
},
```

However, if you still want to use Inedia pain debuffs in some form, I recommend keeping only the pain system, disabling fractures, deep wounds, bullet wounds, internal bleeding, and increasing the pain reduction speed, thus making Inedia pain debuffs something temporary and short-lived, but still capable of causing problems in a fight with an infected:
```json
"Players": {
    ...
    "PainSystemIsActive": 1,
    "PainHealingRatePerSecondPercent": 0.5,
    "LimbsBreakSystemIsActive": 0,
    "LimbsDeepWoundSystemIsActive": 0,
    "LimbsBulletSystemIsActive": 0,
    "InternalBleedingSystemIsActive": 0,
    ...
},
```

### ☑️ 3) _Players.NoiseMultiplier*_ parameters

This point is relevant only if you are using the "TerjeSkills" mod.

"TerjeSkills" has its own increased multipliers of noise produced by the player, which are multiplied by the multipliers of this mod, and infected start hearing the player too well.

To prevent this, it is necessary to set all the noise multipliers of "InediaInfectedAI" to "1":
```json
"Players": {
    ...
    "NoiseMultiplierDay": 1,
    "NoiseMultiplierNight": 1,
    "NoiseMultiplierCrouchDay": 1,
    "NoiseMultiplierCrouchNight": 1,
    ...
},
```

### ☑️ 4) Transmission of disease agents

This point is relevant only if you are using the "TerjeMedicine" mod.

The "InediaInfectedAI" supports transmitting disease agents to the player when taking damage from infected.

By default, the mod is configured to transmit vanilla sepsis when the player gets a cut.

"TerjeMedicine" has its own sepsis and its own status transmission mechanics.

Essentially, this mechanic is fully compatible with "TerjeMedicine", and you can use it to transmit any custom diseases to the player.

However, the default parameters are not suitable for "TerjeMedicine", and if you do not need to transmit any custom diseases to the player, simply disable it in "InediaInfectedAI" config:
```json
"Zombies": {
    ...
    "DiseasesToPlayerHandlerIsActive": {
        "all": 0
    },
    ...
},
```

### ☑️ 5) Mechanics of attacking unconscious players

This point is relevant only if you are using the "TerjeSkills" mod.

In summary, this point is less about compatibility and more for **informational purposes**, as some players might wonder why their character occasionally dies even with the **SurvivalInstinct** skill from the "TerjeSkills" set leveled up.

In "InediaInfectedAI", there is a parameter [Zombies.AttackPlayersUnconsciousHealthDamageLimit](Description#zombiesattackplayersunconscioushealthdamagelimit) that allows infected to deal a certain amount of Health damage to a player after they have lost consciousness. For the purpose of this, see the parameter description.

In "TerjeSkills", there is the **SurvivalInstinct** perk, which, when leveled up, prevents infected from finishing off unconscious players.

These mechanics are fully compatible. That is, while the perk is not leveled, infected will still finish off the player. After leveling up the perk, if the aforementioned Inedia mechanic is active, the character will receive a certain amount of damage upon losing consciousness, and whether the infected finishes them off or not will depend on the character’s HP at the moment of unconsciousness.

If you are not satisfied with this Inedia mechanic, you can disable it by setting the _AttackPlayersUnconsciousHandlerIsActive_ parameter to `0`:
```json
"Zombies": {
    ...
    "AttackPlayersUnconsciousHandlerIsActive": {
        "all": 0
    },
    ...
},
```

### ☑️ 6) Disabling Inedia-damage from infected to player stamina

This point is relevant only if you are using the "TerjeSkills" mod.

"TerjeSkills" already includes its own stamina damage system, which depends on certain perks. Therefore, it is recommended to completely disable Inedia stamina damage.
If not disabled, stamina damage will be applied both by "TerjeSkills" and "InediaInfectedAI". However, "TerjeSkills" perks do not affect the damage from "InediaInfectedAI", which will break the intended perk logic.

Inedia stamina damage from infected can be disabled via the Inedia-config:
```json
"Zombies": {
    ...
    "DamageToPlayerStaminaPercent": {
        "all": 0
    },
    "DamageToPlayerInBlockStaminaPercent": {
        "all": 0
    },
    ...
},
```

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

