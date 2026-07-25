# Compatibility with PvZ or PvZ Dark Horde

According to information from several players, compatibility issues are also observed with the "PvZmoD_TheDarkHorde" modification, where infected may become invulnerable. Therefore, point [☑️ 3](#%EF%B8%8F-3-disabling-inediainfectedai-damage-control-system), i.e., disabling damage handlers, should also be executed for "Dark Horde." If you are using "Dark Horde", just disable the damage handlers for "InediaInfectedAI" (point [☑️ 3](#%EF%B8%8F-3-disabling-inediainfectedai-damage-control-system))) and use "Dark Horde" in combination with "PvZ". These mods are compatible with each other and do not conflict.

If you know of any additional compatibility details not covered in this guide, please write about them in Discord, and I will update the guide.

### Information on compatibility with PvZ received from other players

Please note that the dot in the Inedia parameter indicates JSON nesting.

That is, for example, the parameter _Zombies.ParameterName_ means:
```json
"Zombies": {
    "ParameterName": ...
}
```

### ☑️ 1) Disabling "PvZ" door-breaking mechanics

You need to disable doors breaking handler in "PvZ" (not necessary in "PvZ" version 1.23 stable and higher).

Note:
If you are using "PvZ" version 1.23 stable or higher, you do not need to complete this step or disable the door-breaking handler, as in this version, it will be automatically disabled if you have the "InediaInfectedAI" mod enabled.

If your "PvZ" version is less than 1.23, then you need to do this because there it does not have functionality that is required for "InediaInfectedAI" mod to work correctly, i.e. functionality that switches zombie search mode if he cannot knock down a door. In this case - zombie will simply get stuck in door until the search mode ends, which is a very long time;

Disabling these mechanics for "PvZ" mod (PvZmoD_CustomisableZombies_Globals.xml):
```cpp
Features_Activation.Zombies_Breaking_Doors_Activated = 0
```

### ☑️ 2) Disabling vehicle attack mechanics

There may probably be problems with car attack functionality working together, you need to disable this in one of the mods.

Disabling these mechanics for "PvZ" mod (PvZmoD_CustomisableZombies_Globals.xml):

(haven't checked, need to confirm)
```cpp
Damages_To_Vehicles_Radiator_When_Cruching_Zombies.Activated = 0
Zombies_Attacking_Stopped_Vehicles.Activated = 0
```

Disabling these mechanics for "InediaInfectedAI" mod:
```cpp
Zombies.AttackCarHandlerIsActive = 0
```

### ☑️ 3) Disabling "InediaInfectedAI" damage control system

For damage mechanics against players and zombies to work correctly you can disable this mechanic for "InediaInfectedAI" mod.

Disabling these mechanics for "InediaInfectedAI" mod:
```cpp
Zombies.DamageToPlayerHandlerIsActive = 0
Zombies.DamageToZombieHandlerIsActive = 0
```

Naturally, after disabling these handlers, you will no longer be able to configure damage to infected using Inedia config - that’s the cost of compatibility. If you are using "PvZ", use the features of that mod to configure damage.

However, if, for example, you are using the "PvZ Dark Horde" mod without "PvZ", there are some workarounds that allow you to keep the Inedia damage handler, though they require more manual setup.

According to information from players - if you’re using "PvZ Dark Horde" and don’t want to disable Inedia damage control system, but with Inedia enabled the infected become invulnerable, you can try setting exact HP values for the infected in the Inedia config. In this case, everything should work: the infected will die, and the damage control system will function. You can specify exact HP values for infected in the _Zombies.DamageToZombieHealthPoints_ parameter, but this requires manually configuring the HP for different types of infected, bosses, etc.

The solution of setting HP works, but it’s quite complicated if you have many bosses and mutants. Therefore, as an alternative, to avoid changing the _Zombies.DamageToZombieHealthPoints_ parameter and manually configuring all infected, you can remove the "PvZ Dark Horde" modification of the `DamageSystem` for `ZombieBase` from `config.cpp` (repacking "PvZ Dark Horde" is allowed). In this case, everything should also work, but again - it hasn’t been thoroughly tested and you may still need to manually adjust the HP of certain strong infected from "PvZ Dark Horde" using the _Zombies.DamageToZombieHealthPoints_ parameter. This guide is mainly based on user feedback and sometimes on assumptions, so use everything at your own risk.

### ☑️ 4) Disabling speed control system in one of the mods

For zombie speed settings to work correctly, you must disable them in one of the mods.

Disabling these mechanics for "PvZ" mod (PvZmoD_CustomisableZombies_Globals.xml):
```cpp
Features_Activation.Zombies_Speed_Activated = 0
Features_Activation.Zombies_Speed_Adjust_Activated = 0
```

Disabling these mechanics for "InediaInfectedAI" mod:
```cpp
Zombies.SpeedHandlerIsActive = 0
```

More information about speed parameters [here](Description#zombiesspeedhandlerisactive).

### ☑️ 5) Mechanics of attacking unconscious players

In "InediaInfectedAI", there is a parameter [Zombies.AttackPlayersUnconsciousHealthDamageLimit](Description#zombiesattackplayersunconscioushealthdamagelimit) that allows infected to deal a certain amount of Health damage to a player after they have lost consciousness. For the purpose of this, see the parameter description.

In PvZ, there is a parameter _Features_Activation.Zombies_Hit_Unconscious_Players_Activated_ which, when enabled, allows infected to finish off unconscious characters. Accordingly, if this parameter is enabled, the aforementioned Inedia mechanic becomes meaningless.
Therefore, if you want to preserve this mechanic, you need to disable the ability for infected to finish off unconscious characters in PvZ:

Disabling the mechanic of infected finishing off characters in the "PvZ" mod (`PvZmoD_CustomisableZombies_Globals.xml`):
```cpp
Features_Activation.Zombies_Hit_Unconscious_Players_Activated = 0
```

### ☑️ 6) Disabling projectile throwing system in one of the mods

In "InediaInfectedAI", there is a system for infected to throw projectiles at the player. In "PvZ", infected also throw stones at players.
To prevent these systems from working simultaneously, you need to disable one of them in one of the mods.

Disabling stones throwing for "PvZ" mod (PvZmoD_CustomisableZombies_Globals.xml):
```cpp
Zombies_Throw_Stones.Zombies_Throw_Stones_Activated = 0
```

Disabling the projectiles throwing system in "InediaInfectedAI":
```cpp
Zombies.ThrowingProjectilesHandlerIsActive = 0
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

