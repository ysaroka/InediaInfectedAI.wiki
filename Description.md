# Introduction

The modification changes zombies AI and some characteristics and mechanics (all features are optional and flexibly configured).

⚠️⚠️⚠️ Before installation, be sure to read [this FAQ item](FAQ#problems-after-installationserver-fps-drop) ⚠️⚠️⚠️

🎮 Modification page in steam workshop: [InediaInfectedAI](https://steamcommunity.com/sharedfiles/filedetails/?id=3031784065)

❓ Frequently Asked Questions: [FAQ](FAQ)

💬 Discord link: [Discord](https://discord.gg/y2kF9PjPts)

Videos showcasing the description and features of the modification:
* 🎬 [@InediaInfectedAI - Mod for DayZ Standalone game](https://www.youtube.com/watch?v=bjz2MtyO4Co)
* 🎬 [@InediaInfectedAI - Stun system](https://www.youtube.com/watch?v=n_j5j_OwEhE)
* 🎬 [@InediaInfectedAI - Blood and Bleeding System](https://www.youtube.com/watch?v=7slen4aUZTw)
* 🎬 [@InediaInfectedAI - Infected and animals Injury System](https://www.youtube.com/watch?v=Li6EGTRbwwo)
* 🎬 [@InediaInfectedAI - Falling System](https://www.youtube.com/watch?v=zejZi91WFLU)
* 🎬 [@InediaInfectedAI - Car speed reduction from collision with entities](https://www.youtube.com/watch?v=WJggWQo-uaU)

New zombies features:
* They have search mode in which they search for a target for a very long time;
* They can kick and break down (door can no longer be closed) doors (⚠️ If your server uses custom doors opened by keycards - make sure to read [this FAQ item](FAQ#key-card-doors-can-be-opened-using-the-quiet-door-opening-function-and-can-also-be-kicked-in-by-the-infected-how-to-fix-it));
* They see and hear better, more aggressive and stronger (power, defense, hearing, vision, smell are configured in config);
* At night they see much worse than during the day, but still hear well;
* They scream when player is detected and the scream attracts other zombies (scream chance and attraction radius - configurable);
* They can deal shock damage to player in block and can cause unconsciousness;
* They can attack unconscious players;
* They can attack wolves, bears (disabled by default, enabled in config) and other animals;
* They can jump up and down obstacles (jump height - configurable);
* While jumping, they can knock the player off an elevation they are sitting on;
* They can stun the player with regular hits even when they are blocking, but with a lower chance of stunning when in block (more details on how this works and is configured [here](FAQ#when-dealing-damage-the-infected-stun-the-player-and-apply-various-debuffs-how-can-i-configure-this));
* They can apply various debuffs to the player upon dealing damage, such as speed reduction, tremors, disabling high jumps, and stamina regeneration disabling (more details on how this works and is configured [here](FAQ#when-dealing-damage-the-infected-stun-the-player-and-apply-various-debuffs-how-can-i-configure-this));
* They can attack vehicle and player in it if they break window glass;
* Vehicle is damaged when colliding with zombies;
* They can react to car headlights at night, car engine sound (radius depends on rpm), car horn;
* At night, they react to luminous objects (bonfire, chemical light, flashlights, lamps, etc.);
* They can react to noise objects (power generator, alarm clock, fireworks, etc.);
* They can destroy objects that irritated them (car headlights, lamps, power generator, etc.);
* They can react to irritants from custom mods, for this, you should configure [your own](#zombiescustomirritants) irritating items to which they will react;
* They can react to player's smells;
* They can react to noise of other zombies bodies falling;
* They can react to the sound of doors opening and closing, to counter this - the player has the ability to open/close the door quietly (⚠️ If your server uses custom doors opened by keycards - make sure to read [this FAQ item](FAQ#key-card-doors-can-be-opened-using-the-quiet-door-opening-function-and-can-also-be-kicked-in-by-the-infected-how-to-fix-it));
* You can configure damage multipliers against zombies for any type of weapon;
* You can have flexible adjustment of stunning zombies when taking damage from ranged or melee weapons;
* You can modify the damage for any weapon for any type of zombie;
* They can die from blood loss (⚠️ If you have mutants or bosses on your server, read [this](FAQ#strong-bosses-and-mutants-on-my-server-are-dying-from-bleeding-how-can-i-adjust-this));
* They can receive various debuffs when their limbs are damaged, such as a reduction in attack when arms are injured or a decrease in speed when legs are damaged (⚠️ If you have mutants or bosses on your server, read [this](FAQ#strong-bosses-and-mutants-on-my-server-get-attack-and-speed-debuffs-from-damage-how-can-i-adjust-this));
* They can break their legs when falling from a great height and can even die;
* You can define a list of camouflage clothing for the player with corresponding visibility multipliers, thus affecting the likelihood of the player being detected by zombies;
* To get loot from zombie - player needs to search zombie body;
* Zombie speed can be limited in both search and chase modes;
* Zombie body can be butchered in the same way as animals (received items are configurable for any type of zombie);
* They can ignore damage from toxic zones (only enabled for NBC Zombies by default);
* They no longer get stuck at house window if they see a player, but run to him through doors or other available ways;
* More than 100 configuration options, customizable for any type of zombie or for all at once by default;

Other features:
* Vehicle sustains damage upon colliding with zombies, players, and animals;
* Vehicle decelerates according to the law of conservation of momentum upon colliding with zombies, players, and animals;
* Depending on the speed, corresponding collision sounds of the vehicle with zombies, players, or animals are played;
* Bears can attack both elements of the vehicle and the player inside it, while wolves can only attack the player if they break the glass, or if the vehicle is not equipped with glass in its design;
* Animals can die from blood loss (⚠️ If you have mutants or bosses on your server, read [this](FAQ#strong-bosses-and-mutants-on-my-server-are-dying-from-bleeding-how-can-i-adjust-this));
* Animals can receive a movement speed debuff when their legs are damaged (⚠️ If you have mutants or bosses on your server, read [this](FAQ#strong-bosses-and-mutants-on-my-server-get-attack-and-speed-debuffs-from-damage-how-can-i-adjust-this));

# Configuration file

The configuration file is available here (created after server starts):
`%DayZserverDir%/profiles/Inedia/InediaInfectedAIConfig.json`

If there is an parse error in the configuration file, the server will ignore all parameters from the configuration file and will use the default parameters.

If for some reason server ignores parameters from configuration file - check content of the config file using : [JSON validator](https://jsonlint.com/).
Just copy contents of the file, paste it into text area and click "Validate JSON" button, the validator will output errors if there are any.

Also be sure to check the server crash report, as the online validator cannot detect parameter type mismatch errors:
`%DayZserverDir%/profiles/crash_*.log`

You don't need to update the configuration after the modification update. If certain parameters are not present, default values will be used. You should only add new parameters if you want to change the default value if it doesn't suit your needs. You can always check the default parameters [here](Default-configuration-file). This file is updated after each modification update.

Additionally, there is a parameter "SaveConfigAfterInit" that allows automatic addition of new parameters to the file after the update.

I believe that auto-editing your configuration file after an update is a bad practice, so you should enable this feature yourself, but please read the description carefully:

[SaveConfigAfterInit](#saveconfigafterinit)

# Configuration options

Any configuration parameter can be set for all or for a specific zombie class or group.

The class name of the zombie is case-sensitive. Base classes are not supported.

For example, this is how you can set resistance to toxic zones only for NBC zombies:

    "Zombies": {
        ...
        "ResistContaminatedEffect": {
            "all": 0,
            "ZmbM_NBC_Grey": 1,
            "ZmbM_NBC_Yellow": 1
        },
        ...
    }

In this case - NBC zombies will be immune to toxic zones, while all other zombies will not. "all" - means that this value will be applied to all zombies on the server if a separate value is not configured for them.

You can also set parameter for specific group of zombies.

For example, this is how you can give all military zombies immunity to toxic zones:

    "Zombies": {
        ...
        "ResistContaminatedEffect": {
            "all": 0,
            "military": 1
        },
        ...
    }

Exact zombie class name takes precedence over group, and group takes precedence over "all".

In the event that a zombie belongs to multiple groups simultaneously, the multiplier of the first encountered group will be selected. Currently, there is no implemented priority between groups, and due to the peculiarities of the JSON parser's operation, the priority is independent of the sequence, thus, a completely random group may be selected.

Therefore, if a zombie belongs to multiple groups, the optimal solution would be to specify the multiplier for the precise class of that zombie, as the specific class takes precedence over the group.

The default is three groups of infected:
* military
* police
* medic

Some parameters (this is indicated in their description) are also configured for animals, so two groups of predatory animals have been added:
* bears
* wolves

The contents of the groups can be viewed in the [default configuration file](Default-configuration-file).

Some parameters (this is indicated in their description) are customizable for survivors as well. In this case, a special class "SurvivorBase" is used for all survivors.

The zombie classes in the group are case-sensitive. Base classes are not supported.

You can change them or add your own groups in _Zombies.Groups_ parameter.

***

### AdminsSteamIds

With this parameter, you can specify the SteamIDs of administrators for whom the following commands will be available:
* \iiaigm - Activates/deactivates god mode for the current player. This means that infected will stop attacking them, and mechanics such as irritation, smells, and so on introduced by this mod will cease to function;
* \iiaigm \<playerName|playerSteamID\> - Activates/deactivates god mode for the specified player. This means that infected will stop attacking them, and mechanics such as irritation, smells, and so on introduced by this mod will cease to function;
* \iiaiheal- Heals the current player, including this mod's specialized debuffs;
* \iiaiheal \<playerName|playerSteamID\> - Heals the player, including this mod's specialized debuffs;

⚠️ It's important that the SteamID is a string, otherwise, the configuration file will be completely ignored.

✅ Correct:

    "AdminsSteamIds": ["77777777777777777", "78888888888888888"],

❌ Incorrect:

    "AdminsSteamIds": [77777777777777777, 78888888888888888],

***

### Zombies.Groups

Creature groups that can be used in configuration options instead of specifying the exact class of the creature.

By default there are three groups of infected: military, police and medics, and two groups of predatory animals: bears and wolves.

The contents of the groups can be viewed in the [default configuration file](Default-configuration-file).

The zombie classes in the group are case-sensitive. Base classes are not supported.

***

### Zombies.CustomIrritants

Here you can define a list of custom zombie irritant items.

You can't specify vanilla irritants (flashlights, chemlight, etc.) and the mod objects that inherit from them here. The reaction to vanilla irritants is adjusted by  parameters _Zombies.React#IRRITANT#_ and _Zombies.ReactAndDestroy#IRRITANT#_. The radii of vanilla irritants are fixed and cannot be affected at this time. Information on vanilla irritants radii can be found [here](Description#more-information-about-zombiesreactirritant-parameters).

Now, about custom irritants...

A mandatory condition is that the custom irritant item must be a descendant of "ItemBase" class, and it must operate through the "ComponentEnergyManager" (all vanilla items that can be turned on and off operate through it).

For example, this is how you can add custom irritant items like matches and candles from the "SimpleMatch" modification:

    "Zombies": {
        ...
        "CustomIrritants": {
            "matches": {
                "Classes": [
                    "Single_Match",
                    "New_Candle"
                ],
                "RadiusOutdoorDay": 0.0,
                "RadiusOutdoorNight": 25.0,
                "RadiusIndoorDay": 0.0,
                "RadiusIndoorNight": 5.0,
                "Type": 0,
                "Priority": 1
            },
            "othercustomirritantname": {
                "Classes": [
                    "Class1",
                    "Class2",
                    "Class3"
                ],
                "RadiusOutdoorDay": 50,
                "RadiusOutdoorNight": 50,
                "RadiusIndoorDay": 10,
                "RadiusIndoorNight": 10,
                "Type": 1,
                "Priority": 1
            }
        },
        ...
    }

Where:
* "_matches, othercustomirritantname_" - the irritant's name, it must be unique among other irritants. It can be used to configure the reaction to the irritant for a specific type of zombie.
* "_Classes_" - item classes related to this irritant, for which the irritant's radius and priority settings will apply. You can specify not only the exact class name but also the name of the base class from which it inherits. The class name is not case-sensitive.
* "_RadiusOutdoorDay_", "_RadiusOutdoorNight_", "_RadiusIndoorDay_", "_RadiusIndoorNight_" - the radius of effect for the irritant under different conditions (day, night, indoors, or outdoors).
* "_Type_" - an integer, type of irritant. "0" - visual irritant, "1" - noise irritant. The type of irritant determines whether certain features will affect the radius of irritation. For example, noise irritants can be heard worse when it is raining. Also, the type of irritant affects the mechanics of the _Zombies.ReactBehind*Multiplier_ multipliers.
* "_Priority_" - an integer, the irritant's priority. The higher the number, the higher the priority of this irritant for zombies compared to other irritants. This means that if a zombie is within the range of several irritants, it will prefer the irritant with the highest priority. If priorities are equal, the zombie will follow the irritant it first reacted to.

By default, vanilla irritants in the game have the following priorities:
* Weapon Shot, Explosive Items, Fireworks, FuelStation Explosion, Player Footsteps, Zombie Scream - **777**;
* Fireplace Night, Spotlight, Car Light, Car Horn, Car Engine, Power Generator, Doors Sounds - **4**;
* Roadflare, Torch, Portable Gas Lamp, Smoke Grenade - **3**;
* Fireplace Day, Flashlights, Broom, Kitchen Timer, Alarm Clock - **2**;
* Chemlight, Bodyfall, Bodyfall Backstab - **1**;

The _LightInHouseMultiplier_ and _SoundInHouseMultiplier_ parameters have no effect on custom irritants, this effect is configured in the irritant itself (_RadiusOutdoor*_, _RadiusIndoor*_).

Configuring the reaction of a specific type of zombie to custom irritants can be done in the _Zombies.ReactCustomIrritants_ parameter.

***

### Zombies.BreakingDoorsHandlerIsActive

Enable or disable door breaking handler.

This parameter should only be disabled if you are using door-breaking functionality from another mod. If you disable this functionality without connecting the features of another mod, the infected will get stuck at the doors for a long time, attempting to pass through.

If you are not using other mods but still want to disable the door-breaking feature, do it through parameters _Zombies.BreakingDoorsOpenChancePercent_ and _Zombies.BreakingDoorsOpenLockPickChancePercent_ by setting the door-breaking chance to 0%. In this case, the infected will lose interest in the door after one hit, change the target and everything will work correctly.

***

### Zombies.BreakingDoorsRestrictedDoors

Here you can specify doors that zombies cannot break down.

In this case, zombies will still try to break down such doors, but will not be able to knock them down and will lose interest in it, just as they lose interest when trying to break down a door locked with lockpick.

Example:

    "Zombies": {
        ...
        "BreakingDoorsRestrictedDoors": {
            "all": {
                "land_house_1w07": []
            },
            "police": {
                "land_house_1w07": [2, 0, 1],
                "land_factory_lathes": [1]
            },
            "military": {}
        },
        ...
    }

Explanation of logic in the example above:
* Military zombies - can knock down any door of any building;
* Police zombies are prohibited from knocking down doors with indexes "0", "1", "2" in building "land_house_1w07", as well as door with index "1" in building "land_factory_lathes", they are allowed to knock down all other doors of other buildings;
* Rest of zombies are prohibited from knocking down all doors of building "land_house_1w07" (if the array of door indexes is left empty, this will mean "all doors"). They are allowed to knock down all doors of other buildings;

In case you are using modifications that add custom doors - just add door class as a building (since all custom doors are buildings), and leave door indexes array empty, example for "DNA Keycards" modification:

    "Zombies": {
        ...
        "BreakingDoorsRestrictedDoors": {
            "all": {
                "DNA_Strongroom_ColourBase": [],
                "DNA_Strongroom_Open_Base": [],
                "DNA_Lockout_ColourBase": [],
                "DNA_Lockout_OneWayDoor": [],
                "DNA_Lockout_Dbl_ColourBase": [],
                "DNA_Door_NoLock_ColourBase": [],
                "DNA_WarpDoor_NoLock": [],
                "DNA_Door_NoLock_Dbl_ColourBase": [],
                "DNA_LockoutSteel_ColourBase": []
            }
        },
        ...
    }

You can find the door classes in the documentation of the modification that adds them or by contacting the author of that modification.

By default, I have already included support for the following mods in the config file: "DNA Keycards", "Custom Keycards", "KeyCard-Rooms", "Banov". So if you are using any of these mods and you have an up-to-date config file, you don't need to add anything. If you have an old configuration file, the current list of doors can be found in the default configuration file, which is available at [this link](Default-configuration-file).

You can specify not only the exact class name but also the name of the base class from which it inherits.

The class name of the building is not case-sensitive.

***

### Zombies.BreakingDoorsDestroyAfterOpenChancePercent

Chance that door will be broken when opened and can no longer be closed.

***

### Zombies.BreakingDoorsOpenChancePercent

Chance that when hitting door - it will be opened.

***

### Zombies.BreakingDoorsOpenLockPickChancePercent

Chance that when hitting a door locked with lockpick - it will be opened.

***

### Zombies.BreakingDoorsLossInterestAfterHitChancePercent

Chance that after hitting a door  - zombie will lose interest in its current goal and choose a new goal.

This only works in search mode. In chase mode - zombie will never change goal, but if the zombie does not see target - chase mode does not last long.

***

### Zombies.BreakingDoorsLossInterestAfterHitLockPickChancePercent

Chance that after hitting a door closed with lockpick - zombie will lose interest in its current goal and choose a new goal.

This only works in search mode. In chase mode - zombie will never change goal, but if the zombie does not see target - chase mode does not last long.

***

### Zombies.AttackPlayersUnconscious

Whether to attack unconscious players.

If this option is disabled - the infected will behave like in vanilla game, i.e. run away from the unconscious player.

I'll describe how losing interest in an unconscious player works now, to avoid unnecessary questions and misunderstandings:

After losing consciousness - the player becomes a beacon, which every 5 seconds puts all infected within a radius of 50 meters - in vanilla mode for 5 seconds, thus keeping in vanilla mode all the infected around, including those who have entered the area of the beacon again.

Since in vanilla mode the infected don't kick down doors and don't search for players - here it is possible to abuse, when one player is unconscious and the other player kills the infected safely.

To prevent this, the above logic of switching infected to vanilla mode will not work if there is another player within 30 meters of the unconscious player.

***

### Zombies.AttackAnimalsHandlerIsActive

Disables all _Zombies.AttackAnimal*_ functions.

I recommend disabling this parameter only if the processing of relationships between infected and animals is handled by another mod, otherwise, by disabling this parameter, all infected and animals will default to being enemies.

Keep in mind that _Zombies.AttackAnimals*_ parameters may not function correctly if one of your mods affects the relationships between infected and predators in the config.cpp file. For instance, some mods may make infected and predators friends by altering the parameters:

`AIParams AgentTeams Predator friends[]` or `AIParams AgentTeams Zombies friends[]`

Be cautious not to waste a lot of time figuring out potential issues.

***

### Zombies.AttackAnimalsWolfs

Whether zombies can attack wolves.

This parameter affects all animals inherited from the base class. If you are using custom animals inherited from the same class and need to configure their relationships with infected separately, use the _Zombies.AttackAnimalsCustom_ parameter, as it takes precedence over this parameter.

If _Zombies.AttackAnimalsHandlerIsActive_ parameter is disabled, this parameter will not work.

Yes, there is a grammatical error in the parameter name, but fixing it would mean breaking the current functioning configurations :)

***

### Zombies.AttackAnimalsBears

Whether zombies can attack bears.

This parameter affects all animals inherited from the base class. If you are using custom animals inherited from the same class and need to configure their relationships with infected separately, use the _Zombies.AttackAnimalsCustom_ parameter, as it takes precedence over this parameter.

If _Zombies.AttackAnimalsHandlerIsActive_ parameter is disabled, this parameter will not work.

***

### Zombies.AttackAnimalsCow

Whether zombies can attack cows.

This parameter affects all animals inherited from the base class. If you are using custom animals inherited from the same class and need to configure their relationships with infected separately, use the _Zombies.AttackAnimalsCustom_ parameter, as it takes precedence over this parameter.

If _Zombies.AttackAnimalsHandlerIsActive_ parameter is disabled, this parameter will not work.

***

### Zombies.AttackAnimalsPig

Whether zombies can attack pigs.

This parameter affects all animals inherited from the base class. If you are using custom animals inherited from the same class and need to configure their relationships with infected separately, use the _Zombies.AttackAnimalsCustom_ parameter, as it takes precedence over this parameter.

If _Zombies.AttackAnimalsHandlerIsActive_ parameter is disabled, this parameter will not work.

***

### Zombies.AttackAnimalsSheep

Whether zombies can attack sheeps.

This parameter affects all animals inherited from the base class. If you are using custom animals inherited from the same class and need to configure their relationships with infected separately, use the _Zombies.AttackAnimalsCustom_ parameter, as it takes precedence over this parameter.

If _Zombies.AttackAnimalsHandlerIsActive_ parameter is disabled, this parameter will not work.

***

### Zombies.AttackAnimalsGoat

Whether zombies can attack goats.

This parameter affects all animals inherited from the base class. If you are using custom animals inherited from the same class and need to configure their relationships with infected separately, use the _Zombies.AttackAnimalsCustom_ parameter, as it takes precedence over this parameter.

If _Zombies.AttackAnimalsHandlerIsActive_ parameter is disabled, this parameter will not work.

***

### Zombies.AttackAnimalsWildBoar

Whether zombies can attack wild boars.

This parameter affects all animals inherited from the base class. If you are using custom animals inherited from the same class and need to configure their relationships with infected separately, use the _Zombies.AttackAnimalsCustom_ parameter, as it takes precedence over this parameter.

If _Zombies.AttackAnimalsHandlerIsActive_ parameter is disabled, this parameter will not work.

***

### Zombies.AttackAnimalsDeer

Whether zombies can attack deers.

This parameter affects all animals inherited from the base class. If you are using custom animals inherited from the same class and need to configure their relationships with infected separately, use the _Zombies.AttackAnimalsCustom_ parameter, as it takes precedence over this parameter.

If _Zombies.AttackAnimalsHandlerIsActive_ parameter is disabled, this parameter will not work.

***

### Zombies.AttackAnimalsRoeDeer

Whether zombies can attack roe deers.

This parameter affects all animals inherited from the base class. If you are using custom animals inherited from the same class and need to configure their relationships with infected separately, use the _Zombies.AttackAnimalsCustom_ parameter, as it takes precedence over this parameter.

If _Zombies.AttackAnimalsHandlerIsActive_ parameter is disabled, this parameter will not work.

***

### Zombies.AttackAnimalsCustom

If you are using custom animals on your server, you can use this parameter to specify the relationships between these animals and infected. By default, all custom animals and infected are friends.

This parameter takes precedence over any _Zombies.AttackAnimals*_ parameter, so you can use it if you are using custom animals inherited from one of the vanilla classes and you need to customize their relationship with infected separately.

Here is an example of how you can add several custom wolves that are hostile to infected:

    "Zombies": {
        ...
        "AttackAnimalsCustom": {
            "all": {
                "all": 0,
                "CustomWolfClass1": 1,
                "CustomWolfClass2": 1
            }
        },
        ...
    }

The class name of a custom animal can take either the exact class name or the name of the base class, and it is not case-sensitive.

If a custom animal is not present in the list and is not inherited from any of the vanilla animal classes, it will use the "all" value. In the example above, this value is set to "0", meaning that such an animal will be friendly with infected.

If _Zombies.AttackAnimalsHandlerIsActive_ parameter is disabled, this parameter will not work.

***

### Zombies.FriendlyNPC

With this parameter, you can specify the classes of survivor NPCs (including AI bots) that infected will not attack. They will also not react to the irritants of these NPCs, such as shots, smells, noise, and light. An important condition is that the NPC class must be a descendant of "SurvivorBase".

Thus, it becomes possible to make certain infected friendly towards NPCs, while leaving others hostile.

Currently, NPC support from the "DayZ-Expansion-AI" modification is fully implemented. This means that if an NPC from this modification is specified, not only will the infected  cease attacking it, but the NPC will also stop attacking the infected.

As for other modifications, it's hard to say. Most likely, using this parameter will disable attacks by infected on NPCs, but not vice versa. This is because to disable attacks by NPCs on infected, one would need to study and modify the specific mod. This has been done for "DayZ-Expansion-AI" but not for other mods.

Here's an example of how to make multiple survivor NPCs from "DayZ-Expansion-AI" friendly to infected:

    "Zombies": {
        ...
        "FriendlyNPC": {
            "all": [
                "eAI_SurvivorM_Boris",
                "eAI_SurvivorM_Mirek"
            ]
        },
        ...
    }

If you want to make an infected friendly towards all NPCs on the server, use the "SurvivorBase" class.

***

### Zombies.SearchHandlerIsActive

Enables or disables search mode, in which zombie searches for a player for a long time. When this mode is disabled, many other functions (breaking doors, reaction to light, noise, smells, screams) will not work.

***

### Zombies.SearchSphereRadiusIncreaseEverySeconds

By how many meters will radius of search sphere increase every second.

***

### Zombies.SearchSphereDistanceToRadiusMultiplier

The multiplier by which distance from zombie to source of irritation will be multiplied and as a result radius of search sphere will be obtained.

***

### Zombies.SearchSphereRadiusMin

Minimum radius of search sphere.

If, after creating the sphere, its radius is less than the value specified in this parameter, it will be set to the value specified in this parameter.

***

### Zombies.SearchSphereRadiusMax

The maximum radius of search sphere.

If, after creating the sphere, its radius exceeds the value specified in this parameter, it will be set to the value specified in this parameter.

***

### Zombies.SearchSphereRadiusBurst

The maximum radius of search sphere. If this radius is exceeded, the sphere bursts and zombie goes into vanilla calm mode.

***

### Zombies.SpeedHandlerIsActive

Switches zombie speed processing to vanilla mode.

If vanilla mechanics are required or zombie speed is handled by another mod - set this parameter to "0".

***

### Zombies.SpeedLimitInSearchMode

Limit maximum speed of zombie in search mode.

Value of this parameter probably depends on zombie model you are using, but for standard models the value ranges from 0...3.

Based on my tests, these values correspond to the following types of movement:
* "1" - walking
* "2.1" - jogging
* "3" - sprinting

The infected speed does not have intermediate values, i.e., any number will be converted to walking, jogging, or sprinting. Therefore, use precise and validated values above, corresponding to one of the three types of movement of standard infected. Why did I introduce a float parameter instead of an enum of three speed options? Because I'm not confident that these numbers correspond to the three types of movement of any custom modded infected models.

If _Zombies.SpeedHandlerIsActive_ parameter is disabled, this parameter will not work.

***

### Zombies.SpeedLimitInChaseMode

Limit maximum speed of zombie in chase mode.

Value of this parameter probably depends on zombie model you are using, but for standard models the value ranges from 0...3.

Based on my tests, these values correspond to the following types of movement:
* "1" - walking
* "2.1" - jogging
* "3" - sprinting

The infected speed does not have intermediate values, i.e., any number will be converted to walking, jogging, or sprinting. Therefore, use precise and validated values above, corresponding to one of the three types of movement of standard infected. Why did I introduce a float parameter instead of an enum of three speed options? Because I'm not confident that these numbers correspond to the three types of movement of any custom modded infected models.

If _Zombies.SpeedHandlerIsActive_ parameter is disabled, this parameter will not work.

***

### Zombies.SpeedNoLimitsFromDistanceMeters

This parameter allows specifying the distance in meters between the player and the infected, within which there will be no speed restrictions for the infected.

In this way, for those who prefer slow, walking infected, there is an opportunity to make them slightly more dangerous, as they approach the player, they will be able to accelerate from a certain distance.

If _Zombies.SpeedHandlerIsActive_ parameter is disabled, this parameter will not work.

***

### Zombies.SmellsHandlerIsActive

Whether smells handler is active. If "1" - zombie will react to players smells.

***

### Zombies.SmellsSphereRadius

The radius of sphere around zombie that it smells inside.

If _Zombies.SmellsHandlerIsActive_ parameter is disabled, this parameter will not work.

***

### Zombies.SmellsAllowStealthKills

The parameter takes a boolean value, "0" or "1".

If the parameter is enabled, the infected will not react to the player smell when they are nearby from behind the infected. This eliminates situations where the infected would respond to the smell of a player attempting a stealth kill, preventing them from completing it. Now, performing a stealth kill will be much easier.

The player being nearby means being within a distance less than _Zombies.SmellsSphereRadius_ * 3 meters.

If _Zombies.SmellsHandlerIsActive_ parameter is disabled, this parameter will not work.

***

### Zombies.SmellsLossInterestAfterReactionForSeconds

The parameter allows specifying the number of seconds for which the smell mechanics will be disabled after the infected detects the player's smell.

This is necessary in situations where the radius of the infected's olfaction sphere (parameter _Zombies.SmellsSphereRadius_) is significantly increased.

For example, if the olfaction sphere radius is set to 30 meters, infected will constantly react to the player's smell and won't disperse even if the player hides on a rooftop, preventing them from escaping.

If you set this parameter to, for example, 300 seconds (5 minutes), after the initial reaction, the infected won't respond to the player's smell for 5 minutes. Consequently, they will disperse while the player remains on the rooftop, thus enabling the player to escape.

If _Zombies.SmellsHandlerIsActive_ parameter is disabled, this parameter will not work.

***

### Zombies.UpJumpHandlerIsActive

Whether zombies can jump on obstacles up.

***

### Zombies.UpJumpHeightMax

Maximum height a zombie can jump.

This parameter will not work if _Zombies.UpJumpHandlerIsActive_ is disabled.

***

### Zombies.UpJumpImpulseDamageChancePercent

With this parameter, you can set the percentage chance that a zombie, during the moment of collision with a player while jumping, will inflict damage on them.

This parameter will not work if _Zombies.UpJumpHandlerIsActive_ is disabled.

***

### Zombies.UpJumpChancePercent

With this parameter, you can specify the chance in percent that the infected will jump when given the opportunity.

This parameter works well in conjunction with the _Zombies.UpJumpCooldownSeconds_ parameter, allowing you to specify a cooldown in seconds. During this cooldown, the infected is not allowed to jump, whether it is after successfully executing a jump or experiencing a failed attempt.

This parameter will not work if _Zombies.UpJumpHandlerIsActive_ is disabled.

***

### Zombies.UpJumpCooldownSeconds

With this parameter, you can specify the cooldown in seconds, during which the infected is not allowed to jump after either successfully executing a jump or experiencing a failed attempt.

The cooldown is activated anyway, even if the jump chance failed due to the _Zombies.UpJumpChancePercent_ parameter being less than 100%.

This parameter will not work if _Zombies.UpJumpHandlerIsActive_ is disabled.

***

### Zombies.DownJumpHandlerIsActive

Whether zombies can jump on obstacles down.

***

### Zombies.DownJumpHeightMax

Maximum height a zombie can jump from.

This parameter will not work if _Zombies.DownJumpHandlerIsActive_ is disabled.

***

### Zombies.FallHandlerIsActive

If this option is enabled - the infected may break legs when falling and even die if the height is sufficient.

The fall logic is calculated after the infected has made a jump, so in the case of infected flying as a result of glitches or collisions - they will not be damaged.

***

### Zombies.FallHandlerLegBreakHeightMin

The minimum fall height, after exceeding which the infected has a chance of breaking their legs.

The percentage chance that an infected will break their legs is calculated using a formula:

`100 * (#FALL_HEIGHT# - Zombies.FallHandlerLegBreakHeightMin) / (Zombies.FallHandlerLegBreakHeightMax - Zombies.FallHandlerLegBreakHeightMin)`

If _Zombies.FallHandlerLegBreakHeightMax_ and _Zombies.FallHandlerLegBreakHeightMin_ are equal, then if the jump height is less or equal than _Zombies.FallHandlerLegBreakHeightMax_ - the chance will be 0%, and if greater than - 100%.

This parameter will not work if _Zombies.FallHandlerIsActive_ is disabled.

***

### Zombies.FallHandlerLegBreakHeightMax

The height of the fall, after exceeding which the infected will break their legs with a 100% chance.

The percentage chance that an infected will break their legs is calculated using a formula:

`100 * (#FALL_HEIGHT# - Zombies.FallHandlerLegBreakHeightMin) / (Zombies.FallHandlerLegBreakHeightMax - Zombies.FallHandlerLegBreakHeightMin)`

If _Zombies.FallHandlerLegBreakHeightMax_ and _Zombies.FallHandlerLegBreakHeightMin_ are equal, then if the jump height is less or equal than _Zombies.FallHandlerLegBreakHeightMax_ - the chance will be 0%, and if greater than - 100%.

This parameter will not work if _Zombies.FallHandlerIsActive_ is disabled.

***

### Zombies.FallHandlerDeathHeightMin

The minimum fall height, after exceeding which the infected has a chance of dying.

The percentage chance that an infected will die is calculated using a formula:

`100 * (#FALL_HEIGHT# - Zombies.FallHandlerDeathHeightMin) / (Zombies.FallHandlerDeathHeightMax - Zombies.FallHandlerDeathHeightMin)`

If _Zombies.FallHandlerDeathHeightMax_ and _Zombies.FallHandlerDeathHeightMin_ are equal, then if the jump height is less or equal than _Zombies.FallHandlerDeathHeightMax_ - the chance will be 0%, and if greater than - 100%.

This parameter will not work if _Zombies.FallHandlerIsActive_ is disabled.

***

### Zombies.FallHandlerDeathHeightMax

The height of the fall, after exceeding which the infected will die with a 100% chance.

The percentage chance that an infected will die is calculated using a formula:

`100 * (#FALL_HEIGHT# - Zombies.FallHandlerDeathHeightMin) / (Zombies.FallHandlerDeathHeightMax - Zombies.FallHandlerDeathHeightMin)`

If _Zombies.FallHandlerDeathHeightMax_ and _Zombies.FallHandlerDeathHeightMin_ are equal, then if the jump height is less or equal than _Zombies.FallHandlerDeathHeightMax_ - the chance will be 0%, and if greater than - 100%.

This parameter will not work if _Zombies.FallHandlerIsActive_ is disabled.

***

### Zombies.InjuryHandlerIsActive

The parameter takes a boolean value, "0" or "1".

If this parameter is enabled, the infected will be susceptible to various debuffs when taking damage. For instance, their attacks may become weaker when their arm is damaged, or they may experience difficulty running and jumping when their legs are injured.

This parameter can be set not only for infected classes, but also for animals.

You can find more detailed information about the injury mechanics [here](FAQ#how-does-the-injury-and-debuff-system-work).

***

### Zombies.InjuryHandlerInjuryOnExplosiveDamageChancePercent

With this parameter, you can adjust the chance that a creature takes limb injury when it takes explosion damage.

This parameter can be set not only for infected classes, but also for animals.

You can find more detailed information about the injury mechanics [here](FAQ#how-does-the-injury-and-debuff-system-work).

***

### Zombies.InjuryHandlerDamageThresholdToInjuryArm

This parameter sets the damage that the arm needs to accumulate to sustain an injury. The accumulated damage is compared to this parameter.

For example, if the infected arm receives several hits, one for 10 HP and another for 15 HP, and the value of this parameter is 20 HP, then the arm will be injured because (10 + 15) > 20.

You can find more detailed information about the injury mechanics [here](FAQ#how-does-the-injury-and-debuff-system-work).

This parameter will not work if parameter _Zombies.InjuryHandlerIsActive_ is disabled.

***

### Zombies.InjuryHandlerRestoreInjuredArmAfterSeconds

This parameter allows you to set the time in seconds, after which the arm of the infected will completely regenerate after being damaged.

If you specify 0 seconds, it will mean never.

This parameter does not affect infected that have spawned with damaged arms.

You can find more detailed information about the injury mechanics [here](FAQ#how-does-the-injury-and-debuff-system-work).

This parameter will not work if parameter _Zombies.InjuryHandlerIsActive_ is disabled.

***

### Zombies.InjuryHandlerInjuredOneArmAttackMultiplier

Attack multiplier for the infected when only one of their arms is damaged.

You can find more detailed information about the injury mechanics [here](FAQ#how-does-the-injury-and-debuff-system-work).

This parameter will not work if parameter _Zombies.DamageToPlayerHandlerIsActive_ is disabled.

This parameter will not work if parameter _Zombies.InjuryHandlerIsActive_ is disabled.

***

### Zombies.InjuryHandlerInjuredBothArmsAttackMultiplier

The attack multiplier for the infected when both of its arms are damaged.

You can find more detailed information about the injury mechanics [here](FAQ#how-does-the-injury-and-debuff-system-work).

This parameter will not work if parameter _Zombies.DamageToPlayerHandlerIsActive_ is disabled.

This parameter will not work if parameter _Zombies.InjuryHandlerIsActive_ is disabled.

***

### Zombies.InjuryHandlerInjuredOneArmBreakingDoorChanceMultiplier

The multiplier for the chance of infected breaking down doors when only one of their arms is damaged.

You can find more detailed information about the injury mechanics [here](FAQ#how-does-the-injury-and-debuff-system-work).

This parameter will not work if parameter _Zombies.InjuryHandlerIsActive_ is disabled.

***

### Zombies.InjuryHandlerInjuredBothArmsBreakingDoorChanceMultiplier

The multiplier for the chance of infected breaking doors when both of their arms are damaged.

You can find more detailed information about the injury mechanics [here](FAQ#how-does-the-injury-and-debuff-system-work).

This parameter will not work if parameter _Zombies.InjuryHandlerIsActive_ is disabled.

***

### Zombies.InjuryHandlerInjuredOneArmStunChanceMultiplier

Chance multiplier for stunning the player (_Zombies.StunToPlayer*_ mechanic), applied when only one of the infected's arms is damaged.

You can find more detailed information about the injury mechanics [here](FAQ#how-does-the-injury-and-debuff-system-work).

This parameter will not work if parameter _Zombies.InjuryHandlerIsActive_ is disabled.

***

### Zombies.InjuryHandlerInjuredBothArmsStunChanceMultiplier

Chance multiplier for stunning the player (_Zombies.StunToPlayer*_ mechanic), applied when both arms of the infected are damaged.

You can find more detailed information about the injury mechanics [here](FAQ#how-does-the-injury-and-debuff-system-work).

This parameter will not work if parameter _Zombies.InjuryHandlerIsActive_ is disabled.

***

### Zombies.InjuryHandlerInjuredOneArmPainMultiplier

A multiplier for pain inflicted on the player (_Zombies.PainToPlayer*_ mechanic), applied when only one of the infected's arms is damaged.

You can find more detailed information about the injury mechanics [here](FAQ#how-does-the-injury-and-debuff-system-work).

This parameter will not work if parameter _Zombies.InjuryHandlerIsActive_ is disabled.

***

### Zombies.InjuryHandlerInjuredBothArmsPainMultiplier

A multiplier for pain inflicted on the player (_Zombies.PainToPlayer*_ mechanic), applied when both arms of the infected are damaged.

You can find more detailed information about the injury mechanics [here](FAQ#how-does-the-injury-and-debuff-system-work).

This parameter will not work if parameter _Zombies.InjuryHandlerIsActive_ is disabled.

***

### Zombies.InjuryHandlerInjuredOneArmBleedingChanceMultiplier

A multiplier for the chance of causing bleeding to a player (_Zombies.DamageToPlayerBleeding*_ mechanic), applied when only one of the infected's arms is damaged.

This will only work with the bleeding mechanics introduced by this mod (parameters _Zombies.DamageToPlayerBleeding*_) and will not work with the vanilla mechanics.

You can find more detailed information about the injury mechanics [here](FAQ#how-does-the-injury-and-debuff-system-work).

This parameter will not work if parameter _Zombies.InjuryHandlerIsActive_ is disabled.

***

### Zombies.InjuryHandlerInjuredBothArmsBleedingChanceMultiplier

A multiplier for the chance of causing bleeding to a player (_Zombies.DamageToPlayerBleeding*_ mechanic), applied when both arms of the infected are damaged.

This will only work with the bleeding mechanics introduced by this mod (parameters _Zombies.DamageToPlayerBleeding*_) and will not work with the vanilla mechanics.

You can find more detailed information about the injury mechanics [here](FAQ#how-does-the-injury-and-debuff-system-work).

This parameter will not work if parameter _Zombies.InjuryHandlerIsActive_ is disabled.

***

### Zombies.InjuryHandlerDamageThresholdToInjuryLeg

This parameter sets the damage that the leg needs to accumulate to sustain an injury. The accumulated damage is compared to this parameter.

For example, if the infected leg receives several hits, one for 10 HP and another for 15 HP, and the value of this parameter is 20 HP, then the leg will be injured because (10 + 15) > 20.

This parameter can be set not only for infected classes, but also for animals.

You can find more detailed information about the injury mechanics [here](FAQ#how-does-the-injury-and-debuff-system-work).

This parameter will not work if parameter _Zombies.InjuryHandlerIsActive_ is disabled.

***

### Zombies.InjuryHandlerRestoreInjuredLegAfterSeconds

This parameter allows you to set the time in seconds, after which the leg of the infected will completely regenerate after being damaged.

If you specify 0 seconds, it will mean never.

This parameter does not affect infected that have spawned with damaged legs.

This parameter can be set not only for infected classes, but also for animals.

You can find more detailed information about the injury mechanics [here](FAQ#how-does-the-injury-and-debuff-system-work).

This parameter will not work if parameter _Zombies.InjuryHandlerIsActive_ is disabled.

***

### Zombies.InjuryHandlerInjuredOneLegSpeedLimit

The speed limit for the infected if only one leg is damaged.

Value of this parameter probably depends on zombie model you are using, but for standard models the value ranges from 0...3.

Based on my tests, these values correspond to the following types of movement:
* "1" - walking
* "2.1" - jogging
* "3" - sprinting

The infected speed does not have intermediate values, i.e., any number will be converted to walking, jogging, or sprinting. Therefore, use precise and validated values above, corresponding to one of the three types of movement of standard infected. Why did I introduce a float parameter instead of an enum of three speed options? Because I'm not confident that these numbers correspond to the three types of movement of any custom modded infected models.

You can find more detailed information about the injury mechanics [here](FAQ#how-does-the-injury-and-debuff-system-work).

This parameter will not work if parameter _Zombies.SpeedHandlerIsActive_ is disabled.

This parameter will not work if parameter _Zombies.InjuryHandlerIsActive_ is disabled.

***

### Zombies.InjuryHandlerInjuredBothLegsSpeedLimit

The speed limit for the infected if both legs are damaged.

Value of this parameter probably depends on zombie model you are using, but for standard models the value ranges from 0...3.

Based on my tests, these values correspond to the following types of movement:
* "1" - walking
* "2.1" - jogging
* "3" - sprinting

The infected speed does not have intermediate values, i.e., any number will be converted to walking, jogging, or sprinting. Therefore, use precise and validated values above, corresponding to one of the three types of movement of standard infected. Why did I introduce a float parameter instead of an enum of three speed options? Because I'm not confident that these numbers correspond to the three types of movement of any custom modded infected models.

You can find more detailed information about the injury mechanics [here](FAQ#how-does-the-injury-and-debuff-system-work).

This parameter will not work if parameter _Zombies.SpeedHandlerIsActive_ is disabled.

This parameter will not work if parameter _Zombies.InjuryHandlerIsActive_ is disabled.

***

### Zombies.InjuryHandlerInjuredOneLegJumpHeightMultiplier

Multiplier of the infected's maximum up jump height if only one leg is damaged.

This multiplier does not affect vanilla jumps, only jumps introduced by this mod.

You can find more detailed information about the injury mechanics [here](FAQ#how-does-the-injury-and-debuff-system-work).

This parameter will not work if parameter _Zombies.InjuryHandlerIsActive_ is disabled.

***

### Zombies.InjuryHandlerInjuredBothLegsJumpHeightMultiplier

Multiplier of the infected's maximum up jump height if both legs are damaged.

This multiplier does not affect vanilla jumps, only jumps introduced by this mod.

You can find more detailed information about the injury mechanics [here](FAQ#how-does-the-injury-and-debuff-system-work).

This parameter will not work if parameter _Zombies.InjuryHandlerIsActive_ is disabled.

***

### Zombies.InjuryHandlerSpawnWithInjuredOneArmChancePercent
### Zombies.InjuryHandlerSpawnWithInjuredBothArmsChancePercent
### Zombies.InjuryHandlerSpawnWithInjuredOneLegChancePercent
### Zombies.InjuryHandlerSpawnWithInjuredBothLegsChancePercent

These parameters take a floating-point percentage value ranging from 0 to 100.

Using these parameters, it is possible to specify the chances that, upon the spawn of an infected, any of its limbs will be damaged.

First and foremost, the chance of damaging both limbs is calculated, and in case of failure, the chance of damaging a single limb is then computed.

You can find more detailed information about the injury mechanics [here](FAQ#how-does-the-injury-and-debuff-system-work).

This parameter will not work if parameter _Zombies.InjuryHandlerIsActive_ is disabled.

***

### Zombies.AttackCarHandlerIsActive

If "0" - disables all _Zombies.AttackCar*_ functions.

All _Zombies.AttackCar*_ parameters can also accept animals (predator classes groups: "bears", "wolves") alongside zombie classes.

***

### Zombies.AttackCarPlayersIsActive

Whether zombies or animals (bears, wolves) can attack players in car.

This parameter can be configured not only for infected but also for animals.

***

### Zombies.AttackCarPlayersDistanceMeters

Distance at which zombie or animals (bears, wolves) can attack player (if there are no doors with intact glass on the way).

This parameter can be configured not only for infected but also for animals.

***

### Zombies.AttackCarElementsIsActive

Whether zombies or animals (bears, wolves) can attack car elements (fenders, bumbers, engine, etc.).

This parameter can be configured not only for infected but also for animals.

***

### Zombies.AttackCarElementsDistanceMeters

Distance at which zombie or animals (bears, wolves) can attack car elements (fenders, bumbers, engine, etc.).

This parameter can be configured not only for infected but also for animals.

***

### Zombies.AttackCarElementsGlobalDamageMultiplier

Global damage multiplier for car elements when receiving damage from zombies or animals (bears, wolves).

The resulting damage that the car element will sustain is calculated using the formula:

`Zombies.AttackCar#ELEMENT#DamagePercent * Zombies.AttackCarElementsGlobalDamageMultiplier * Zombies.AttackCarElementsMultiplierByCarClassId`

For example, if:
* Radiator takes damage (Zombies.AttackCarRadiatorDamagePercent = 10%);
* Zombies.AttackCarElementsGlobalDamageMultiplier = 1;
* For this car Zombies.AttackCarElementsMultiplierByCarClassId = 0.35;

In this case, the radiator will take damage:

`10% x 1 x 0.35 = 3.5%`

This parameter can be configured not only for infected but also for animals.

***

### Zombies.AttackCarElementsByCollisionsIsActive

Whether car can be damaged by a collision with zombies or animals (bears, wolves).

This parameter can be configured not only for infected but also for animals.

***

### Zombies.AttackCarElementsByCollisionsGlobalDamageMultiplier

Global damage multiplier for car elements when colliding with zombies or animals (bears, wolves).

The resulting damage that the car element will sustain is calculated using the formula:

`Zombies.AttackCar#ELEMENT#DamagePercent * 0.05 * ZombieDamageReceivedInHP * Zombies.AttackCarElementsByCollisionsGlobalDamageMultiplier * Zombies.AttackCarElementsMultiplierByCarClassId`

For example, if:
* Radiator takes damage during a collision (Zombies.AttackCarRadiatorDamagePercent = 10%);
* Zombies.AttackCarElementsByCollisionsGlobalDamageMultiplier = 1;
* Zombie takes 27 HP damage (ZombieDamageReceivedInHP);
* For this car Zombies.AttackCarElementsMultiplierByCarClassId = 0.35;

In this case, the radiator will take damage after collision:

`10% x 0.05 x 27 x 1 x 0.35 = 4.725%`

This parameter can be configured not only for infected but also for animals.

***

### Zombies.AttackCarElementsMultiplierByCarClassId

Damage multiplier of zombies or animals (bears, wolves) against a specific class of vehicle.

"1" is the vanilla damage multiplier.

In other words, if, for example, a vehicle receives from attacker 80 HP of vanilla damage, then if you set the multiplier to "0.1", it will receive only 80 * 0.1 = 8 HP of damage.

You can specify not only the exact class name but also the name of the base class from which it inherits.

Class name is not case-sensitive.

This parameter can be configured not only for infected but also for animals.

***

### Zombies.AttackCarWindowDamagePercent

Percentage of damage to window when it is hit by zombie or animals (bears, wolves).

This parameter can be configured not only for infected but also for animals.

***

### Zombies.AttackCarDoorDamagePercent

Percentage of damage to car door when it is hit by zombie or animals (bears, wolves).

This parameter can be configured not only for infected but also for animals.

***

### Zombies.AttackCarDoorChancePercent

The chance that when attacking the player, a zombie will damage a door, thus the door will act as a shield for the player, absorbing damage on their behalf.

This parameter can be configured not only for infected but also for animals.

***

### Zombies.AttackCarRadiatorDamagePercent

Percentage of damage to radiator when it is hit by zombie or animals (bears, wolves).

This parameter can be configured not only for infected but also for animals.

***

### Zombies.AttackCarCarBatteryDamagePercent

Percentage of damage to car battery when it is hit by zombie or animals (bears, wolves).

This parameter can be configured not only for infected but also for animals.

***

### Zombies.AttackCarPlugDamagePercent

Percentage of damage to spark or glow plug when it is hit by zombie or animals (bears, wolves).

This parameter can be configured not only for infected but also for animals.

***

### Zombies.AttackCarEngineDamagePercent

Percentage of damage to car engine when it is hit by zombie or animals (bears, wolves).

This parameter can be configured not only for infected but also for animals.

***

### Zombies.AttackCarLightsDamagePercent

Percentage of damage to car headlight when it is hit by zombie or animals (bears, wolves).

This parameter can be configured not only for infected but also for animals.

***

### Zombies.AttackCarFenderDamagePercent

Percentage of damage to fender when it is hit by zombie or animals (bears, wolves).

This parameter can be configured not only for infected but also for animals.

***

### Zombies.AttackCarBumperDamagePercent

Percentage of damage to bumper when it is hit by zombie or animals (bears, wolves).

This parameter can be configured not only for infected but also for animals.

***

### Zombies.AttackCarHoodDamagePercent

Percentage of damage to hood when it is hit by zombie or animals (bears, wolves).

This parameter can be configured not only for infected but also for animals.

***

### Zombies.AttackCarFuelTankDamagePercent

Percentage of damage to fuel tank when it is hit by zombie or animals (bears, wolves).

This parameter can be configured not only for infected but also for animals.

***

### Zombies.ReactHandlerIsActive

If "0" - disables all _Zombies.React*_ functions.

Be careful when disabling this parameter, as it will also disable the _Zombies.ReactWeaponShotNoise_ and _Zombies.ReactFootsteps*_ settings. This means that infected in ALERTED mode won't react to player footsteps and gunshots until they exit this mode and calm down. For more details, refer to the description of the _Players.FootstepsNoiseHandlerIsActive_ parameter. Its description states the reason why they won't react to the sounds of gunshots and footsteps if you disable the reaction settings.

Disables only search mode activation, this does not affect vanilla functionality, which remained unchanged.

***

### Zombies.ReactBehindVisualMultiplier, Zombies.ReactBehindNoiseMultiplier

This is floating value from "0" to "1".

The parameters allow specifying a multiplier for the radius of the object irritation if it is located behind the infected. That is, shining a light in the face and in the back of the infected will have a different effect.

For example, the radius of the flashlight irritation is 50 meters. If you set _Zombies.ReactBehindVisualMultiplier_ to "0.2", the irritation radius in the face of the infected will be 50 meters, and in the back it will be 50 * 0.2 = 10 meters.

The same applies to noise irritants, the parameter _Zombies.ReactBehindNoiseMultiplier_.

This only affects the irritation mechanics of this mod and does not affect the vanilla sound irritation mechanics.

If _Zombies.ReactHandlerIsActive_ parameter is disabled, these parameters will not work.

***

### Zombies.ReactFireplaceVisual

Zombie reaction to fireplace at night.

[Here](#more-information-about-zombiesreactirritant-parameters) you can read about the values this parameter can take.

If _Zombies.ReactHandlerIsActive_ parameter is disabled, this parameter will not work.

***

### Zombies.ReactFireplaceDayVisual

Zombie reaction to fireplace (smoke, crackling fire, etc.) at daytime.

[Here](#more-information-about-zombiesreactirritant-parameters) you can read about the values this parameter can take.

If _Zombies.ReactHandlerIsActive_ parameter is disabled, this parameter will not work.

***

### Zombies.ReactFlashlightsVisual

Zombie reaction to flashlights (flashlight, headtorch, weapon flashlights) at night.

[Here](#more-information-about-zombiesreactirritant-parameters) you can read about the values this parameter can take.

If _Zombies.ReactHandlerIsActive_ parameter is disabled, this parameter will not work.

***

### Zombies.ReactHeadtorchRedVisual

Zombie reaction to red headtorch at night.

[Here](#more-information-about-zombiesreactirritant-parameters) you can read about the values this parameter can take.

If _Zombies.ReactHandlerIsActive_ parameter is disabled, this parameter will not work.

***

### Zombies.ReactRoadflareVisual

Zombie reaction to roadflare at night.

[Here](#more-information-about-zombiesreactirritant-parameters) you can read about the values this parameter can take.

If _Zombies.ReactHandlerIsActive_ parameter is disabled, this parameter will not work.

***

### Zombies.ReactChemlightVisual

Zombie reaction to chemlight at night.

[Here](#more-information-about-zombiesreactirritant-parameters) you can read about the values this parameter can take.

If _Zombies.ReactHandlerIsActive_ parameter is disabled, this parameter will not work.

***

### Zombies.ReactChemlightRedVisual

Zombie reaction to red chemlight at night.

[Here](#more-information-about-zombiesreactirritant-parameters) you can read about the values this parameter can take.

If _Zombies.ReactHandlerIsActive_ parameter is disabled, this parameter will not work.

***

### Zombies.ReactPortableGasLampVisual

Zombie reaction to portable gas lamp at night.

[Here](#more-information-about-zombiesreactirritant-parameters) you can read about the values this parameter can take.

If _Zombies.ReactHandlerIsActive_ parameter is disabled, this parameter will not work.

***

### Zombies.ReactFlammablesVisual

Zombie reaction to flammable items (torches, burning broom) at night.

[Here](#more-information-about-zombiesreactirritant-parameters) you can read about the values this parameter can take.

If _Zombies.ReactHandlerIsActive_ parameter is disabled, this parameter will not work.

***

### Zombies.ReactSpotlightVisual

Zombie reaction to spotlight at night.

[Here](#more-information-about-zombiesreactirritant-parameters) you can read about the values this parameter can take.

If _Zombies.ReactHandlerIsActive_ parameter is disabled, this parameter will not work.

***

### Zombies.ReactCarLightVisual

Zombie reaction to car headlights at night.

[Here](#more-information-about-zombiesreactirritant-parameters) you can read about the values this parameter can take.

If _Zombies.ReactHandlerIsActive_ parameter is disabled, this parameter will not work.

***

### Zombies.ReactPowerGeneratorNoise

Zombie reaction to power generator noise.

[Here](#more-information-about-zombiesreactirritant-parameters) you can read about the values this parameter can take.

If _Zombies.ReactHandlerIsActive_ parameter is disabled, this parameter will not work.

***

### Zombies.ReactCarHornNoise

Zombie reaction to car horn noise.

[Here](#more-information-about-zombiesreactirritant-parameters) you can read about the values this parameter can take.

Disables only search mode activation, this does not affect vanilla functionality, which remained unchanged.

If _Zombies.ReactHandlerIsActive_ parameter is disabled, this parameter will not work.

***

### Zombies.ReactKitchenTimerNoise

Zombie reaction to kitchen timer noise.

[Here](#more-information-about-zombiesreactirritant-parameters) you can read about the values this parameter can take.

Disables only search mode activation, this does not affect vanilla functionality, which remained unchanged.

If _Zombies.ReactHandlerIsActive_ parameter is disabled, this parameter will not work.

***

### Zombies.ReactAlarmClockNoise

Zombie reaction to alarm clock noise.

[Here](#more-information-about-zombiesreactirritant-parameters) you can read about the values this parameter can take.

Disables only search mode activation, this does not affect vanilla functionality, which remained unchanged.

If _Zombies.ReactHandlerIsActive_ parameter is disabled, this parameter will not work.

***

### Zombies.ReactFuelStationNoise

Zombie reaction to fuel station explosion noise.

[Here](#more-information-about-zombiesreactirritant-parameters) you can read about the values this parameter can take.

Disables only search mode activation, this does not affect vanilla functionality, which remained unchanged.

If _Zombies.ReactHandlerIsActive_ parameter is disabled, this parameter will not work.

***

### Zombies.ReactFireworksNoise

Zombie reaction to fireworks explosions noise.

[Here](#more-information-about-zombiesreactirritant-parameters) you can read about the values this parameter can take.

Disables only search mode activation, this does not affect vanilla functionality, which remained unchanged.

If _Zombies.ReactHandlerIsActive_ parameter is disabled, this parameter will not work.

***

### Zombies.ReactExplosiveItemNoise

Zombie reaction to grenade and other explosive items explosion noise.

[Here](#more-information-about-zombiesreactirritant-parameters) you can read about the values this parameter can take.

Disables only search mode activation, this does not affect vanilla functionality, which remained unchanged.

If _Zombies.ReactHandlerIsActive_ parameter is disabled, this parameter will not work.

***

### Zombies.ReactCarEngineNoise

Zombie reaction to car engine noise.

[Here](#more-information-about-zombiesreactirritant-parameters) you can read about the values this parameter can take.

Disables only search mode activation, this does not affect vanilla functionality, which remained unchanged.

If _Zombies.ReactHandlerIsActive_ parameter is disabled, this parameter will not work.

***

### Zombies.ReactSmokeGrenadeVisual

Zombie reaction to smoke from smoke grenades.

[Here](#more-information-about-zombiesreactirritant-parameters) you can read about the values this parameter can take.

If _Zombies.ReactHandlerIsActive_ parameter is disabled, this parameter will not work.

***

### Zombies.ReactScreamNoise

Zombie reaction to other zombies screams.

[Here](#more-information-about-zombiesreactirritant-parameters) you can read about the values this parameter can take.

If _Zombies.ReactHandlerIsActive_ parameter is disabled, this parameter will not work.

***

### Zombies.ReactWeaponShotNoise

Zombie reaction to weapon shot noise.

[Here](#more-information-about-zombiesreactirritant-parameters) you can read about the values this parameter can take.

Be careful when disabling this parameter, as infected in ALERTED mode won't be able to react to player shots noise until they exit this mode and calm down. For more details, refer to the description of the _Players.FootstepsNoiseHandlerIsActive_ parameter. The reasons why you should not disable this parameter are similar to the reasons why it is dangerous to disable the reaction to the noise of footsteps.

Disables only search mode activation, this does not affect vanilla functionality, which remained unchanged.

If _Zombies.ReactHandlerIsActive_ parameter is disabled, this parameter will not work.

***

### Zombies.ReactFootstepsJogDayNoise

Zombie reaction to noise of player jogging at daytime.

[Here](#more-information-about-zombiesreactirritant-parameters) you can read about the values this parameter can take.

Be careful when disabling this parameter, as infected in ALERTED mode won't be able to react to player footsteps noise until they exit this mode and calm down. For more details, refer to the description of the _Players.FootstepsNoiseHandlerIsActive_ parameter.

Disables only search mode activation, this does not affect vanilla functionality, which remained unchanged.

If _Players.FootstepsNoiseHandlerIsActive_ parameter is disabled, this parameter will not work.

If _Zombies.ReactHandlerIsActive_ parameter is disabled, this parameter will not work.

***

### Zombies.ReactFootstepsJogNightNoise

Zombie reaction to noise of player jogging at night.

[Here](#more-information-about-zombiesreactirritant-parameters) you can read about the values this parameter can take.

Be careful when disabling this parameter, as infected in ALERTED mode won't be able to react to player footsteps noise until they exit this mode and calm down. For more details, refer to the description of the _Players.FootstepsNoiseHandlerIsActive_ parameter.

Disables only search mode activation, this does not affect vanilla functionality, which remained unchanged.

If _Players.FootstepsNoiseHandlerIsActive_ parameter is disabled, this parameter will not work.

If _Zombies.ReactHandlerIsActive_ parameter is disabled, this parameter will not work.

***

### Zombies.ReactFootstepsCrouchSprintDayNoise

Zombie reaction to noise of player crouch sprinting at daytiime.

[Here](#more-information-about-zombiesreactirritant-parameters) you can read about the values this parameter can take.

Be careful when disabling this parameter, as infected in ALERTED mode won't be able to react to player footsteps noise until they exit this mode and calm down. For more details, refer to the description of the _Players.FootstepsNoiseHandlerIsActive_ parameter.

Disables only search mode activation, this does not affect vanilla functionality, which remained unchanged.

If _Players.FootstepsNoiseHandlerIsActive_ parameter is disabled, this parameter will not work.

If _Zombies.ReactHandlerIsActive_ parameter is disabled, this parameter will not work.

***

### Zombies.ReactFootstepsCrouchSprintNightNoise

Zombie reaction to noise of player crouch sprinting at night.

[Here](#more-information-about-zombiesreactirritant-parameters) you can read about the values this parameter can take.

Be careful when disabling this parameter, as infected in ALERTED mode won't be able to react to player footsteps noise until they exit this mode and calm down. For more details, refer to the description of the _Players.FootstepsNoiseHandlerIsActive_ parameter.

Disables only search mode activation, this does not affect vanilla functionality, which remained unchanged.

If _Players.FootstepsNoiseHandlerIsActive_ parameter is disabled, this parameter will not work.

If _Zombies.ReactHandlerIsActive_ parameter is disabled, this parameter will not work.

***

### Zombies.ReactFootstepsSprintDayNoise

Zombie reaction to noise of player sprinting at daytiime.

[Here](#more-information-about-zombiesreactirritant-parameters) you can read about the values this parameter can take.

Be careful when disabling this parameter, as infected in ALERTED mode won't be able to react to player footsteps noise until they exit this mode and calm down. For more details, refer to the description of the _Players.FootstepsNoiseHandlerIsActive_ parameter.

Disables only search mode activation, this does not affect vanilla functionality, which remained unchanged.

If _Players.FootstepsNoiseHandlerIsActive_ parameter is disabled, this parameter will not work.

If _Zombies.ReactHandlerIsActive_ parameter is disabled, this parameter will not work.

***

### Zombies.ReactFootstepsSprintNightNoise

Zombie reaction to noise of player sprinting at night.

[Here](#more-information-about-zombiesreactirritant-parameters) you can read about the values this parameter can take.

Be careful when disabling this parameter, as infected in ALERTED mode won't be able to react to player footsteps noise until they exit this mode and calm down. For more details, refer to the description of the _Players.FootstepsNoiseHandlerIsActive_ parameter.

Disables only search mode activation, this does not affect vanilla functionality, which remained unchanged.

If _Players.FootstepsNoiseHandlerIsActive_ parameter is disabled, this parameter will not work.

If _Zombies.ReactHandlerIsActive_ parameter is disabled, this parameter will not work.

***

### Zombies.ReactDoorsDayNoise

Zombie reaction to noise made by doors when player opens or closes them at daytime.

[Here](#more-information-about-zombiesreactirritant-parameters) you can read about the values this parameter can take.

Disables only search mode activation, this does not affect vanilla functionality, which remained unchanged.

If _Zombies.ReactHandlerIsActive_ parameter is disabled, this parameter will not work.

***

### Zombies.ReactDoorsNightNoise

Zombie reaction to noise made by doors when player opens or closes them at night.

[Here](#more-information-about-zombiesreactirritant-parameters) you can read about the values this parameter can take.

Disables only search mode activation, this does not affect vanilla functionality, which remained unchanged.

If _Zombies.ReactHandlerIsActive_ parameter is disabled, this parameter will not work.

***

### Zombies.ReactBodyfallDayNoise

When you kill zombie, its body makes noise when it falls. This parameter allows you to configure other zombies reaction to this sound.

Also, it's important to remember that if a zombie has reacted to a body fall once, it will not react to the same irritant for the next 4-8 minutes. This is done to prevent abuses related to constantly irritating zombies from a distance using a suppressed weapon.

The parameter only works during the day.

[Here](#more-information-about-zombiesreactirritant-parameters) you can read about the values this parameter can take.

Disables only search mode activation, this does not affect vanilla functionality, which remained unchanged.

If _Zombies.ReactHandlerIsActive_ parameter is disabled, this parameter will not work.

***

### Zombies.ReactBodyfallNightNoise

When you kill zombie, its body makes noise when it falls. This parameter allows you to configure other zombies reaction to this sound.

Also, it's important to remember that if a zombie has reacted to a body fall once, it will not react to the same irritant for the next 4-8 minutes. This is done to prevent abuses related to constantly irritating zombies from a distance using a suppressed weapon.

The parameter only works at night.

[Here](#more-information-about-zombiesreactirritant-parameters) you can read about the values this parameter can take.

Disables only search mode activation, this does not affect vanilla functionality, which remained unchanged.

If _Zombies.ReactHandlerIsActive_ parameter is disabled, this parameter will not work.

***

### Zombies.ReactBodyfallBackstabDayNoise

When you kill zombie with backstab, its body makes noise when it falls. This parameter allows you to configure other zombies reaction to this sound.

Also, it's important to remember that if a zombie has reacted to a body fall once, it will not react to the same irritant for the next 4-8 minutes. This is done to prevent abuses related to constantly irritating zombies from a distance using a suppressed weapon.

The parameter only works during the day.

[Here](#more-information-about-zombiesreactirritant-parameters) you can read about the values this parameter can take.

Disables only search mode activation, this does not affect vanilla functionality, which remained unchanged.

If _Zombies.ReactHandlerIsActive_ parameter is disabled, this parameter will not work.

***

### Zombies.ReactBodyfallBackstabNightNoise

When you kill zombie with backstab, its body makes noise when it falls. This parameter allows you to configure other zombies reaction to this sound.

Also, it's important to remember that if a zombie has reacted to a body fall once, it will not react to the same irritant for the next 4-8 minutes. This is done to prevent abuses related to constantly irritating zombies from a distance using a suppressed weapon.

The parameter only works at night.

[Here](#more-information-about-zombiesreactirritant-parameters) you can read about the values this parameter can take.

Disables only search mode activation, this does not affect vanilla functionality, which remained unchanged.

If _Zombies.ReactHandlerIsActive_ parameter is disabled, this parameter will not work.

***

### Zombies.ReactVanillaMindstateChange

In the modification to trigger zombies into search mode, I use my custom triggers. Each irritant has its own activation trigger. For any reaction described in the _Zombies.React*_ parameters, there is its own dedicated trigger.

However, there is also vanilla mechanic that should transition zombies into search mode. To activate the search mode in the vanilla mechanic, I monitor the zombies mindstate. If it increases from MINDSTATE_CALM to MINDSTATE_DISTURBED/MINDSTATE_ALERTED, and at the same time, a target appears for the zombie, I switch the zombie to search mode.

In some cases, this switching to search mode based on vanilla triggers can create certain issues. For example, the _Zombies.ReactWeaponShotNoise_ parameter loses its meaning because zombies continue to transition into search mode, being triggered by the player's gunshot.

To address this, the _Zombies.ReactVanillaMindstateChange_ parameter was introduced. It allows limiting the trigger activation radius for the search mode based on vanilla mechanics. The default radius is set to 200 meters. So, by setting this parameter to, for example, `0.3`, we get a search mode activation radius in the event of vanilla mechanics triggering, which is `200 * 0.3 = 60 meters`. All zombies located beyond 60 meters will not activate the search mode upon a gunshot but will behave entirely vanilla. However, please note that even in vanilla mode, they continue running for a while after a gunshot. If they run into the search mode activation zone, they will trigger it.

This parameter does not limit the radius of action of any irritant described in the 'Zombies.React*' parameters. It only restricts the radius of activation for the search mode in response to vanilla irritants.

I do not recommend disabling this parameter completely because there are other vanilla irritants that require a reaction to trigger the search mode. For example, when a zombie sees you, it's a vanilla irritant, and the mindstate change logic described above is used to activate the search mode. Therefore, I do not recommend reducing this radius to less than 50 meters.

[Here](#more-information-about-zombiesreactirritant-parameters) you can read about the values this parameter can take. Unlike other Zombies.React* parameters - this parameter can take values greater than "1".

If _Zombies.ReactHandlerIsActive_ parameter is disabled, this parameter will not work.

***

### Zombies.ReactCustomIrritants

With this parameter, you can configure the reaction to custom irritants for a specific type of zombie.

For example, you can configure a zombie's reaction to matches and candles from the "SimpleMatch" modification as follows:

    "Zombies": {
        ...
        "ReactCustomIrritants": {
            "all": {
                "matches": {
                    "React": 1,
                    "Destroy": 1
                }
            }
        },
        ...
    }

Where:
* "_matches_" - the name of the irritant for which we want to configure the reaction. Irritants are defined in the _Zombies.CustomIrritants_ parameter;
* "_React_" - takes a fractional value from "0" to "1", which will be multiplied by the radius of action of the irritant specified in _Zombies.CustomIrritants_. If set to "0", the zombie will stop reacting to the irritant; if set to "1", it will react with the radius specified in _Zombies.CustomIrritants_ for that irritant;
* "_Destroy_" - whether the zombie will destroy the irritant item when it gets close. It only has two possible values, "0" and "1";

If some irritant is not listed in this configuration - default parameters "React = 1" and "Destroy = 1" will be used for it. Therefore, when adding new irritants, there is no need to list them all in this parameter. This should only be done if a specific type of zombie requires a different reaction radius than the others.

If _Zombies.ReactHandlerIsActive_ parameter is disabled, this parameter will not work.

***

### More information about _Zombies.React\#IRRITANT\#*_ parameters

This is floating value from "0" to "1" that determines distance at which zombie will react to irritant. The only exception is the _Zombies.ReactVanillaMindstateChange_ parameter, which can take values greater than "1".

Each irritant has fixed range of action. For example, for flashlight it is 50 meters.

Accordingly, by setting this parameter to "0.5", the zombie will react only from distance of _50 * 0.5 = 25_ meters.

In this way, it is possible to create zombies that are less or more sensitive to various irritants, such as red light flashlight or footsteps noise.

You cannot specify a value greater than "1", since zombie cannot react outside range of irritant beacon.

If you set this value to "0", zombie will stop reacting to this irritant and will not attack it.

Fixed range (meters) for various irritants:
* Explosive grenade, day+night = 120
* Flash grenade, day = 80, night = 120
* Smoke grenade, day = 60, night = 0
* Fireworks launcher, day+night = 120
* Fuelstation explosion, day+night = 120
* Power generator, day+night = 80
* Alarm clock, day+night = 50
* Kitchen timer, day+night = 50
* Car engine, day+night = depending on engine RPM and settings in _Vehicles.Noise_
* Car horn, day+night = 100
* Car light, day = 0, night = 120
* Weapon shot, day+night = depending on weapon type and silencer, data is taken from game configuration
* Flashlights (all), day = 0, night = 50
* Roadflare, day = 0, night = 60
* Chemlight, day = 0, night = 40
* Portable gas lamp, day = 0, night = 60
* Torch, day = 0, night = 60
* Broom, day = 0, night = 50
* Spotlight, day = 0, night = 100
* Fireplace, day = 40, night = 80
* Footsteps noise when jogging, day+night = 30 (depends on the surface, with grass being 20% less and gravel being 20% more)
* Footsteps noise when crouch sprinting, day+night = 15 (depends on the surface, with grass being 20% less and gravel being 20% more)
* Footsteps noise when sprinting, day+night = 40 (depends on the surface, with grass being 20% less and gravel being 20% more)
* Opening door noise, day+night = 20
* Closing door noise, day+night = 30
* Zombie scream, day+night = 50, but configured by parameter Zombies.ScreamAttractsZombiesInRadius
* Zombie body fall noise, day+night = 30
* Vanilla mindstate change, day+night = 200 (it depends on nothing but the _Zombies.ReactVanillaMindstateChange_ parameter)

***

### Zombies.ReactAndDestroyFlashlightsVisual

Whether zombie can destroy item that irritates him, reaction to which is activated by option _Zombies.ReactFlashlightsVisual_.

This parameter does not disable the reaction to the irritant, it only prohibits the destroying of the irritant.

If the _Zombies.ReactFlashlightsVisual_ option is zero - this option will also not work.

If _Zombies.ReactHandlerIsActive_ parameter is disabled, this parameter will not work.

***

### Zombies.ReactAndDestroyHeadtorchRedVisual

Whether zombie can destroy item that irritates him, reaction to which is activated by option _Zombies.ReactHeadtorchRedVisual_.

This parameter does not disable the reaction to the irritant, it only prohibits the destroying of the irritant.

If the _Zombies.ReactHeadtorchRedVisual_ option is zero - this option will also not work.

If _Zombies.ReactHandlerIsActive_ parameter is disabled, this parameter will not work.

***

### Zombies.ReactAndDestroyRoadflareVisual

Whether zombie can destroy item that irritates him, reaction to which is activated by option _Zombies.ReactRoadflareVisual_.

This parameter does not disable the reaction to the irritant, it only prohibits the destroying of the irritant.

If the _Zombies.ReactRoadflareVisual_ option is zero - this option will also not work.

If _Zombies.ReactHandlerIsActive_ parameter is disabled, this parameter will not work.

***

### Zombies.ReactAndDestroyChemlightVisual

Whether zombie can destroy item that irritates him, reaction to which is activated by option _Zombies.ReactChemlightVisual_.

This parameter does not disable the reaction to the irritant, it only prohibits the destroying of the irritant.

If the _Zombies.ReactChemlightVisual_ option is zero - this option will also not work.

If _Zombies.ReactHandlerIsActive_ parameter is disabled, this parameter will not work.

***

### Zombies.ReactAndDestroyChemlightRedVisual

Whether zombie can destroy item that irritates him, reaction to which is activated by option _Zombies.ReactChemlightRedVisual_.

This parameter does not disable the reaction to the irritant, it only prohibits the destroying of the irritant.

If the _Zombies.ReactChemlightRedVisual_ option is zero - this option will also not work.

If _Zombies.ReactHandlerIsActive_ parameter is disabled, this parameter will not work.

***

### Zombies.ReactAndDestroyPortableGasLampVisual

Whether zombie can destroy item that irritates him, reaction to which is activated by option _Zombies.ReactPortableGasLampVisual_.

This parameter does not disable the reaction to the irritant, it only prohibits the destroying of the irritant.

If the _Zombies.ReactPortableGasLampVisual_ option is zero - this option will also not work.

If _Zombies.ReactHandlerIsActive_ parameter is disabled, this parameter will not work.

***

### Zombies.ReactAndDestroyFlammablesVisual

Whether zombie can destroy item that irritates him, reaction to which is activated by option _Zombies.ReactFlammablesVisual_.

This parameter does not disable the reaction to the irritant, it only prohibits the destroying of the irritant.

If the _Zombies.ReactFlammablesVisual_ option is zero - this option will also not work.

If _Zombies.ReactHandlerIsActive_ parameter is disabled, this parameter will not work.

***

### Zombies.ReactAndDestroySpotlightVisual

Whether zombie can destroy item that irritates him, reaction to which is activated by option _Zombies.ReactSpotlightVisual_.

This parameter does not disable the reaction to the irritant, it only prohibits the destroying of the irritant.

If the _Zombies.ReactSpotlightVisual_ option is zero - this option will also not work.

If _Zombies.ReactHandlerIsActive_ parameter is disabled, this parameter will not work.

***

### Zombies.ReactAndDestroyFireplaceVisual

Whether zombie can destroy item that irritates him, reaction to which is activated by option _Zombies.ReactFireplaceVisual_.

This parameter does not disable the reaction to the irritant, it only prohibits the destroying of the irritant.

If the _Zombies.ReactFireplaceVisual_ option is zero - this option will also not work.

If _Zombies.ReactHandlerIsActive_ parameter is disabled, this parameter will not work.

***

### Zombies.ReactAndDestroyFireplaceDayVisual

Whether zombie can destroy item that irritates him, reaction to which is activated by option _Zombies.ReactFireplaceDayVisual_.

This parameter does not disable the reaction to the irritant, it only prohibits the destroying of the irritant.

If the _Zombies.ReactFireplaceDayVisual_ option is zero - this option will also not work.

If _Zombies.ReactHandlerIsActive_ parameter is disabled, this parameter will not work.

***

### Zombies.ReactAndDestroyCarLightVisual

Whether zombie can destroy item that irritates him, reaction to which is activated by option _Zombies.ReactCarLightVisual_.

This parameter does not disable the reaction to the irritant, it only prohibits the destroying of the irritant.

If the _Zombies.ReactCarLightVisual_ option is zero - this option will also not work.

If _Zombies.ReactHandlerIsActive_ parameter is disabled, this parameter will not work.

***

### Zombies.ReactAndDestroyFireworksNoise

Whether zombie can destroy item that irritates him, reaction to which is activated by option _Zombies.ReactFireworksNoise_.

This parameter does not disable the reaction to the irritant, it only prohibits the destroying of the irritant.

If the _Zombies.ReactFireworksNoise_ option is zero - this option will also not work.

If _Zombies.ReactHandlerIsActive_ parameter is disabled, this parameter will not work.

***

### Zombies.ReactAndDestroyPowerGeneratorNoise

Whether zombie can destroy item that irritates him, reaction to which is activated by option _Zombies.ReactPowerGeneratorNoise_.

This parameter does not disable the reaction to the irritant, it only prohibits the destroying of the irritant.

If the _Zombies.ReactPowerGeneratorNoise_ option is zero - this option will also not work.

If _Zombies.ReactHandlerIsActive_ parameter is disabled, this parameter will not work.

***

### Zombies.ReactAndDestroyAlarmClockNoise

Whether zombie can destroy item that irritates him, reaction to which is activated by option _Zombies.ReactAlarmClockNoise_.

This parameter does not disable the reaction to the irritant, it only prohibits the destroying of the irritant.

If the _Zombies.ReactAlarmClockNoise_ option is zero - this option will also not work.

If _Zombies.ReactHandlerIsActive_ parameter is disabled, this parameter will not work.

***

### Zombies.ReactAndDestroyKitchenTimerNoise

Whether zombie can destroy item that irritates him, reaction to which is activated by option _Zombies.ReactKitchenTimerNoise_.

This parameter does not disable the reaction to the irritant, it only prohibits the destroying of the irritant.

If the _Zombies.ReactKitchenTimerNoise_ option is zero - this option will also not work.

If _Zombies.ReactHandlerIsActive_ parameter is disabled, this parameter will not work.

***

### Zombies.ReactAndDestroySmokeGrenadeVisual

Whether zombie can destroy item that irritates him, reaction to which is activated by option _Zombies.ReactSmokeGrenadeVisual_.

This parameter does not disable the reaction to the irritant, it only prohibits the destroying of the irritant.

If the _Zombies.ReactSmokeGrenadeVisual_ option is zero - this option will also not work.

If _Zombies.ReactHandlerIsActive_ parameter is disabled, this parameter will not work.

***

### Zombies.DamageToPlayerHandlerIsActive

Disables all _Zombies.DamageToPlayer*_ functions.

Disable this if it is being handled by another mod.

***

### Zombies.DamageToPlayerHealthMultiplier

Multiplier for health damage dealt by zombie to player.

"1" is the vanilla damage multiplier.

In other words, if, for example, a player receives 80 HP of vanilla health damage, then if you set the multiplier to "0.1", it will receive only 80 * 0.1 = 8 HP of damage.

This parameter will not work if _Zombies.DamageToPlayerHandlerIsActive_ parameter is disabled.

***

### Zombies.DamageToPlayerShockMultiplier

Multiplier for shock damage dealt by zombie to player.

"1" is the vanilla shock multiplier.

In other words, if, for example, a player receives 10 HP of vanilla shock damage, then if you set the multiplier to "2", it will receive 10 * 2 = 20 HP of shock damage.

This parameter will not work if _Zombies.DamageToPlayerHandlerIsActive_ parameter is disabled.

***

### Zombies.DamageToPlayerStaminaPercent

Stamina damage percentage inflicted by the infected to the player while the player is not in a block.

This parameter will not work if _Zombies.DamageToPlayerHandlerIsActive_ parameter is disabled.

***

### Zombies.DamageToPlayerBleedingHandlerIsActive

Enables or disables bleed handler when attacked by zombies.

If this parameter is disabled, vanilla bleeding processing will be used, otherwise, vanilla mechanics will be disabled and bleeding will be processed by InediaInfectedAI mod.

This parameter will not work if _Zombies.DamageToPlayerHandlerIsActive_ parameter is disabled. And in this case - vanilla bleeding mechanics will be used.

***

### Zombies.DamageToPlayerBleedingChancePercent

Percent chance that player is bleeding when zombie hits them.

This parameter will not work if _Zombies.DamageToPlayerBleedingHandlerIsActive_ or _Zombies.DamageToPlayerHandlerIsActive_  parameters is disabled.

***

### Zombies.DamageToPlayerInBlockHealthMultiplier

Multiplier for health damage dealt by zombie to player when the player is in a block.

"1" is the vanilla damage multiplier.

In other words, if, for example, a player on the block receives 80 HP of vanilla health damage, then if you set the multiplier to "0.1", it will receive only 80 * 0.1 = 8 HP of damage.

This parameter will not work if _Zombies.DamageToPlayerHandlerIsActive_ parameter is disabled.

***

### Zombies.DamageToPlayerInBlockShockMultiplier

Multiplier for shock damage dealt by zombie to player when the player is in a block.

"1" is the vanilla shock multiplier.

In other words, if, for example, a player on the block receives 80 HP of vanilla shock damage, then if you set the multiplier to "0.1", it will receive only 80 * 0.1 = 8 HP of damage.

This parameter will not work if _Zombies.DamageToPlayerHandlerIsActive_ parameter is disabled.

***

### Zombies.DamageToPlayerInBlockStaminaPercent

Stamina damage percentage inflicted by the infected on the player while the player is in a block.

This parameter will not work if _Zombies.DamageToPlayerHandlerIsActive_ parameter is disabled.

***

### Zombies.DamageToPlayerInBlockBleedingChancePercent

Percent chance that player in block is bleeding when zombie hits them. Vanilla chance = 0%.

This parameter will not work if _Zombies.DamageToPlayerBleedingHandlerIsActive_ or _Zombies.DamageToPlayerHandlerIsActive_  parameters is disabled.

***

### Zombies.StunToPlayerChancePercent

In this parameter, the percentage chance is set that when hit from zombie, the player will get stunned. This means that a staggering animation will be triggered, and they won't be able to do anything for approximately one second. Additionally, when stunned, the player is pushed away, potentially resulting in a fall from their elevated position.

***

### Zombies.StunToPlayerInBlockChancePercent

In this parameter, the percentage chance is set that when taking damage from zombie to the block, the player will get stunned. This means that a staggering animation will be triggered, and they won't be able to do anything for approximately one second. Additionally, when stunned, the player is pushed away, potentially resulting in a fall from their elevated position.

***

### Zombies.CameraShakeToPlayerIntensity

Parameter accepts float values from 0 to infinity.

Using this parameter, you can set the level of player's camera (screen) shake when player receiving hit from an infected.

The default level is set to "10".

Set this value to "0" to disable player's camera shake.

***

### Zombies.PainToPlayerHandlerIsActive

The parameter takes a boolean value, "0" or "1".

Completely disables the pain system and debuffs, accordingly, when this parameter is disabled, all _Zombies.PainToPlayer*_ parameters will cease to function.

If you want to disable the pain system for the damage that players receive from other players but leave it for damage from infected and animals, disable this parameter for the class "SurvivorBase":

    "PainToPlayerHandlerIsActive": {
        "all": 1,
        "SurvivorBase": 0
    },

This parameter can be configured not only for infected but also for animals and players. For players, use the class "SurvivorBase".

***

### Zombies.PainToPlayerHeadMultiplier
### Zombies.PainToPlayerHeadInBlockMultiplier
### Zombies.PainToPlayerArmsMultiplier
### Zombies.PainToPlayerArmsInBlockMultiplier
### Zombies.PainToPlayerLegsMultiplier
### Zombies.PainToPlayerLegsInBlockMultiplier
### Zombies.PainToPlayerTorsoMultiplier
### Zombies.PainToPlayerTorsoInBlockMultiplier

Upon receiving shock damage, the player incurs injury (pain) to the limb that was hit.

With this parameter, you can specify the multiplier for this injury, or set the parameter value to "0" to completely disable injury to a specific limb.

The _Zombies.PainToPlayer#LIMB#InBlockMultiplier_ multipliers only work for melee damage. If a character takes ranged damage, the _Zombies.PainToPlayer#LIMB#Multiplier_ multipliers are always used, even if the character is in a block.

You can read more about the pain system [here](FAQ#how-does-the-player-pain-system-work).

This parameters can be configured not only for infected but also for animals and players. For players, use the class "SurvivorBase".

This parameter will not work if _Zombies.PainToPlayerHandlerIsActive_ parameter is disabled.

***

### Zombies.DamageToZombieHandlerIsActive

Disables all _Zombies.DamageToZombie*_ functions.

Disable if this is being handled by another mod.

***

### Zombies.DamageToZombieHeadMeleeMultiplier

Zombie head taken damage from melee weapons, multiplier.

"1" is the vanilla damage multiplier.

In other words, if, for example, a zombie receives 80 HP of vanilla damage, then if you set the multiplier to "0.1", it will receive only 80 * 0.1 = 8 HP of damage.

This parameter will not work if _Zombies.DamageToZombieHandlerIsActive_ parameter is disabled.

***

### Zombies.DamageToZombieHeadRangeMultiplier

Zombie head taken damage from range weapons, multiplier.

"1" is the vanilla damage multiplier.

In other words, if, for example, a zombie receives 80 HP of vanilla damage, then if you set the multiplier to "0.1", it will receive only 80 * 0.1 = 8 HP of damage.

This parameter will not work if _Zombies.DamageToZombieHandlerIsActive_ parameter is disabled.

***

### Zombies.DamageToZombieBodyMeleeMultiplier

Zombie body taken damage from melee weapons, multiplier.

"1" is the vanilla damage multiplier.

In other words, if, for example, a zombie receives 80 HP of vanilla damage, then if you set the multiplier to "0.1", it will receive only 80 * 0.1 = 8 HP of damage.

This parameter will not work if _Zombies.DamageToZombieHandlerIsActive_ parameter is disabled.

***

### Zombies.DamageToZombieBodyRangeMultiplier

Zombie body taken damage from range weapons, multiplier.

"1" is the vanilla damage multiplier.

In other words, if, for example, a zombie receives 80 HP of vanilla damage, then if you set the multiplier to "0.1", it will receive only 80 * 0.1 = 8 HP of damage.

This parameter will not work if _Zombies.DamageToZombieHandlerIsActive_ parameter is disabled.

***

### Zombies.DamageToZombieFromCarsMultiplier

Damage multiplier when zombie collides with a car.

"1" is the vanilla damage multiplier.

In other words, if, for example, a zombie receives 80 HP of vanilla damage, then if you set the multiplier to "0.1", it will receive only 80 * 0.1 = 8 HP of damage.

For car collision damage - this option ignores other multipliers.

This parameter will not work if _Zombies.DamageToZombieHandlerIsActive_ parameter is disabled.

***

### Zombies.DamageToZombieFromExplosionsMultiplier

Damage multiplier when zombies take explosion damage.

"1" is the vanilla damage multiplier.

In other words, if, for example, a zombie receives 80 HP of vanilla damage, then if you set the multiplier to "0.1", it will receive only 80 * 0.1 = 8 HP of damage.

For explosions - this option ignores other multipliers.

This parameter will not work if _Zombies.DamageToZombieHandlerIsActive_ parameter is disabled.

***

### Zombies.DamageToZombieFromHotItemsHp

Using this parameter, you can specify the HP damage a zombie will receive when it hits a hazardous object (bonfire, fireworks).

The default value is 10 HP.

In vanilla game, zombies have 100 HP by default. In PvZ mod, zombies have 10000 HP by default.

This parameter will not work if _Zombies.DamageToZombieHandlerIsActive_ parameter is disabled.

***

### Zombies.DamageToZombieShockToStunHandlerIsActive

When receiving various types of damage, zombies will become stunned (pushed back). If this parameter is turned off, vanilla stun mechanics will be used.

Otherwise, the mechanics of this mod will be used, the description of which can be found in the _Zombies.DamageToZombieShockToStunThresholdMelee_ and _Zombies.DamageToZombieShockToStunThresholdRange_ parameters.

***

### Zombies.DamageToZombieShockToStunThresholdMelee, Zombies.DamageToZombieShockToStunThresholdRange

Using these parameters, you can configure the threshold value of shock damage that zombies receive, upon exceeding which, the zombies become stunned.

If the inflicted shock damage is below the specified threshold, the zombies do not become stunned, i.e., they do not experience any pushing effect at all.

Important to remember that this parameters does not affect zombies in the CALM state, meaning zombies in this state will always become stunned.

How it works.

For example, we have set _Zombies.DamageToZombieShockToStunThresholdRange_ = 100.

The CZ75 pistol inflicts 38 units of shock damage upon hitting. Therefore, when shooting a zombie with the CZ75, the zombie will not be stunned because 38 is less than the value we have set, which is 100.

However, for instance, the SKS inflicts 110 shock damage, so zombies will become stunned when hit by SKS shots.

The shock damage thresholds are set separately for melee and range damage.

Here is a list of range weapons and the vanilla shock damage they inflict, so you can roughly assess how to configure this parameter.
Remember that this is the maximum shock damage at close range. As the distance from the target increases, the damage decreases:
* MKII = 20
* MP133 Shotgun (buckshot, red) = 35
* CZ75, Glock = 38
* MP5K = 40
* AKS74U = 72
* Deagle = 88
* AK74 = 89
* AKM = 106
* M16A2 = 107
* MP133 Shotgun (bullet, green) = 110
* SKS, Scout = 110
* Mosin9130 = 150

Here is a list of melee weapons and the vanilla shock damage (Light/Heavy attack) they inflict, so you can roughly assess how to configure this parameter:
* Kitchen Knife = 8 / 14
* Machete = 10 / 16
* Empty hands = 12 / 17
* Combat Knife, Hunting Knife = 12 / 18
* Firefighter Axe = 14 / 20
* Hammer = 15 / 25
* Baseball Bat 18 / 40
* SledgeHammer = 30 / 75

This parameters will not work if parameter _Zombies.DamageToZombieHandlerIsActive_ or _Zombies.DamageToZombieShockToStunHandlerIsActive_ is disabled.

***

### Zombies.DamageToZombieShockToStunLightHeavyAnimationThresholdMelee

Threshold of shock damage in HP for melee attacks.

If a zombie receives shock damage below this threshold, a light shock animation is triggered, otherwise, a heavy one.

This parameters will not work if parameter _Zombies.DamageToZombieHandlerIsActive_ or _Zombies.DamageToZombieShockToStunHandlerIsActive_ is disabled.

***

### Zombies.DamageToZombieShockToStunLightHeavyAnimationThresholdRange

Threshold of shock damage in HP for range attacks.

If a zombie receives shock damage below this threshold, a light shock animation is triggered, otherwise, a heavy one.

This parameters will not work if parameter _Zombies.DamageToZombieHandlerIsActive_ or _Zombies.DamageToZombieShockToStunHandlerIsActive_ is disabled.

***

### Zombies.DamageToZombieWeaponsMultipliers

Here, you can specify damage multipliers for any type of weapon, increasing or decreasing the damage for that weapon type.

How it works.

Let's assume we add "AS VAL" and set a damage multiplier of "0.5":

    "Zombies": {
        ...
        "DamageToZombieWeaponsMultipliers": {
            "all": {
                "all": 1.0,
                "ASVAL": 0.5
            }
        },
        ...
    }

In this case, if a zombie takes 80 HP of damage from the "AS VAL" weapon, the resulting damage it will receive will not be 80 HP, but 80 * 0.5 = 40 HP.

However, if you set the multiplier to, for example, "100", then it will receive 80 * 100 = 8000 HP of damage. This way, we can make any weapon a one-shot-kill weapon.

You can specify any weapon, whether it's melee or ranged.

Additionally, you can set the class "SurvivorBase", which refers to all attacks the player makes with their bare hands.

You can specify not only the exact class name but also the name of the base class from which it inherits.

Class name is not case-sensitive.

This parameter will not work if _Zombies.DamageToZombieHandlerIsActive_ parameter is disabled.

***

### Zombies.BloodHandlerIsActive

If the parameter is enabled, the infected or animal will be able to bleed like a player.

You can find more detailed information about the mechanics of blood and bleeding [here](FAQ#how-does-the-blood-and-bleeding-system-work).

If it's disabled, the vanilla mechanic will be used, meaning no bleeding, not even visually.

***

### Zombies.BloodVolumeMl

The volume of blood contained in an infected or animal.

If this parameter is set to "0", the blood volume in liters will be determined from the entity weight using the formula:

weightKg * 0.07

You can find more detailed information about the mechanics of blood and bleeding [here](FAQ#how-does-the-blood-and-bleeding-system-work).

This parameter can be configured not only for infected but also for animals.

If the _Zombies.BloodHandlerIsActive_ parameter is disabled, this parameter will also not function.

***

### Zombies.BloodLossRateMinMl

This parameter defines the minimum blood loss rate when a wound is sustained.

You can find more detailed information about the mechanics of blood and bleeding [here](FAQ#how-does-the-blood-and-bleeding-system-work).

This parameter can be configured not only for infected but also for animals.

If the _Zombies.BloodHandlerIsActive_ parameter is disabled, this parameter will also not function.

***

### Zombies.BloodLossRateMaxMl

This parameter defines the maximum blood loss rate when receiving a wound.

You can find more detailed information about the mechanics of blood and bleeding [here](FAQ#how-does-the-blood-and-bleeding-system-work).

This parameter can be configured not only for infected but also for animals.

If the _Zombies.BloodHandlerIsActive_ parameter is disabled, this parameter will also not function.

***

### Zombies.BloodLossRateRegenMl

This parameter allows you to set the bleeding reduction rate, which is the speed at which the current bleeding rate will decrease.

This should not be confused with the blood regeneration rate, which is a fixed value, "0" for infected and "0.5" for animals.

You can find more detailed information about the mechanics of blood and bleeding [here](FAQ#how-does-the-blood-and-bleeding-system-work).

This parameter can be configured not only for infected but also for animals.

If the _Zombies.BloodHandlerIsActive_ parameter is disabled, this parameter will also not function.

***

### Zombies.BloodOnExplosiveDamageChancePercent

With this parameter, you can adjust the chance that a creature will bleed when it takes damage from an explosion.

You can find more detailed information about the mechanics of blood and bleeding [here](FAQ#how-does-the-blood-and-bleeding-system-work).

This parameter can be configured not only for infected but also for animals.

If the _Zombies.BloodHandlerIsActive_ parameter is disabled, this parameter will also not function.

***

### Zombies.ResistContaminatedEffectHandlerIsActive

Disables ResistContaminatedEffect handler.

Set "0" if resistance to toxic zones is handled by another mod.

***

### Zombies.ResistContaminatedEffect

If "1" - the toxic zone will not damage zombies, otherwise - yes.

This parameter will not work if _Zombies.ResistContaminatedEffectHandlerIsActive_ is disabled.

***

### Zombies.AllowCrawling

Whether zombie are allowed to switch to crawl mode when taking damage to their legs.

This parameter does not affect zombies spawning in a crawling state (parameter _Zombies.RespawnInCrawlingChancePercent_).

***

### Zombies.RespawnInCrawlingChancePercent

Using this parameter, you can specify the percentage chance of spawning zombies in crawling state.

The _Zombies.AllowCrawling_ parameter does not affect the spawning of zombies in crawling state when the chance is triggered.

***

### Zombies.ScreamHandlerIsActive

Set "0" to disable attraction zombies by other zombies screaming. In this case - vanilla scream mechanic will be used.

***

### Zombies.ScreamAttractsZombiesInRadius

If zombie screams when a player is detected - all zombies within a radius of "_Zombies.ScreamAttractsZombiesInRadius_" meters from the zombie go into search mode, center of which is at the player's position.

All zombies who have been attracted by screaming - cannot scream for 3 minutes.

This parameter will not work if _Zombies.ScreamHandlerIsActive_ is disabled.

***

### Zombies.ScreamChancePercent

Chance that when a player is detected - the zombie will scream.

If zombie screams when a player is detected - all zombies within a radius of "_Zombies.ScreamAttractsZombiesInRadius_" meters from the zombie go into search mode, center of which is at the player's position.

Once the zombie has made an attempt to scream (even if unsuccessful) - he cannot scream for 3 minutes.

All zombies who have been attracted by screaming - cannot scream for 3 minutes.

This parameter will not work if _Zombies.ScreamHandlerIsActive_ is disabled.

***

### Zombies.SearchBodyToViewCargo

If "1" - loot in zombie becomes visible only after searching his body.

This only applies to loot in the cargo. Inventory slots (hat, backpack, etc.) are available without searching.

***

### Zombies.SearchBodyToViewCargoSeconds

Time in seconds that player will spend searching the body of zombie.

***

### Zombies.SearchBodyOnlyEmptyHands

Set this parameter to "1" if you want to enable body search on zombies only when the player performing the search has nothing in their hands.

***

### Zombies.SearchBodyWithoutGlovesBloodyHandsChancePercent

Chance that when searching body of zombie without gloves, player will receive effect of bloody hands.

***

### Zombies.SearchBodyWithoutMaskVomitChancePercent

Chance that when searching body of zombie without mask, player will vomit.

***

### Zombies.CanBeButchered

If "1" - zombie body can be butchered in the same way as animals.

***

### Zombies.ButcheringSeconds

Time in seconds that player will spend butchering body of zombie.

***

### Zombies.ButcheringWithoutGlovesBloodyHandsChancePercent

Chance that when butchering zombie body without gloves, player will receive effect of bloody hands.

***

### Zombies.ButcheringWithoutMaskVomitChancePercent

Chance that when butchering zombie body without mask, player will vomit.

***

### Zombies.ItemsAfterButchering

List of items that player will receive after butchering body of zombie.

Items example:

    "Zombies": {
        ...
        "ItemsAfterButchering": {
            "all": [
                ...
                {
                    "ClassId": "Guts",
                    "DropChancePercent": 100.0,
                    "QuantityInStackFromPercent": 30.0,
                    "QuantityInStackToPercent": 100.0,
                    "ConditionFrom": 2,
                    "ConditionTo": 3,
                    "Foodstages": []
                },
                {
                    "ClassId": "HumanSteakMeat",
                    "DropChancePercent": 100.0,
                    "QuantityInStackFromPercent": 30.0,
                    "QuantityInStackToPercent": 100.0,
                    "ConditionFrom": 2,
                    "ConditionTo": 3,
                    "Foodstages": [1, 6]
                },
                ...
            ]
        },
        ...
    }


Where:
* _ClassId_ - Item class name (ID), case-sensitive;
* _DropChancePercent_ - chance that this item will drop after butchering zombie;
* _QuantityInStackFromPercent_, _QuantityInStackToPercent_ - item quantity percentage relative to stack, random value from and to. For example, for matches 30% would mean 30 pieces, since there are 100 pieces in the stack (matchbox);
* _ConditionFrom_, _ConditionTo_ - item condition, random value from and to. Conditions: **0** - _PRISTINE_, **1** - _WORN_, **2** - _DAMAGED_, **3** - _BADLY_DAMAGED_, **4** - _RUINED_;
* _Foodstages_ - if the item is food, there is an option to specify an array of food stage identifiers for it. From this array, a random stage will be selected. Stages: **1** - _RAW_, **2** - _BAKED_, **3** - _BOILED_, **4** - _DRIED_, **5** - _BURNED_, **6** - _ROTTEN_;

***

### Zombies.CanBeBackstabbedHandlerIsActive

Disables CanBeBackstabbed handler.

Set to "0" if backstab is handled by another mod or if you want to use vanilla mechanics.

***

### Zombies.CanBeBackstabbed

If "1" - zombies can be killed with backstab, otherwise - not.

This parameter will not work if _Zombies.CanBeBackstabbedHandlerIsActive_ is disabled.

***

### Zombies.VisionRangeMultiplierDay

Zombie vision range multiplier at day time. Vanilla vision range multiplier = 1.

***

### Zombies.VisionRangeMultiplierNight

Zombie vision range multiplier at night time. Vanilla vision range multiplier = 1.

***

### Zombies.SizeHandlerIsActive

Enabling or disabling the zombie size handler.

Disable it if another mod handles this functionality.

***

### Zombies.SizeFromMultiplier, Zombies.SizeToMultiplier

Using these parameters, you can specify the range of sizes in which zombies will spawn.

The vanilla size is '1'.

For example, if you set _Zombies.SizeFromMultiplier_ to "0.9" and _Zombies.SizeToMultiplier_ to "1.1", zombies will spawn with a size range from 90% to 110% of the vanilla size.

If the _Zombies.SizeHandlerIsActive_ parameter is disabled, these settings will not work.

***

### Zombies.SizeDamageScalingIsActive

The parameter takes a boolean value, "0" or "1".

If this parameter is enabled, the size of the infected, determined by the _Zombies.Size(From/To)Multiplier_ parameters, will affect the damage the infected receive from the player, as well as the damage the infected inflict on the player.

The larger the size of the infected, the more damage they inflict and the less they receive.

If the _Zombies.SizeHandlerIsActive_ parameter is disabled, these settings will not work.

If the _Zombies.DamageToPlayerHandlerIsActive_ parameter is disabled, the damage multiplier to the player will not function.

If the _Zombies.DamageToZombieHandlerIsActive_ parameter is disabled, the damage multiplier to the infected will not function.

***

### Zombies.SizeBloodVolumeScalingIsActive

The parameter takes a boolean value, "0" or "1".

If this parameter is enabled, the size of the infected, determined by the _Zombies.Size(From/To)Multiplier_ parameters, will affect the volume of the infected's blood.

The larger the size of the infected, the greater their blood volume.

If the _Zombies.SizeHandlerIsActive_ parameter is disabled, these settings will not work.

***

### Zombies.PreventClustering

The parameter takes a boolean value, "0" or "1".

If this parameter is enabled, the mechanic preventing clustering of infected at one point will be activated, thereby reducing the likelihood of collisions in the game engine, which could cause the infected to scatter at high speed in different directions.

By default, the parameter is enabled, and it may have made no sense to add it at all, leaving the mechanic enabled by default. However, I cannot test all the nuances of this mechanic, and it may potentially cause specific issues for someone, so the option to disable it has been retained.

In [this short video](https://www.youtube.com/watch?v=zPKUPPXsqJw), you can see what impact this parameter has.

***

### Players.SmellsHandlerIsActive

Whether smells handler is active. If "0" - players will not create smells, and smells will not be processed by server.

***

### Players.SmellLifetimeSeconds

Lifetime of player smell in seconds.

***

### Players.SmellsCountOnMapLimit

The maximum number of players smells that can be present on the map. If this limit is reached, new smells will not be added until the old ones expire. If the smell mechanic is causing performance issues, you can try reducing this parameter. However, make sure that it is indeed the smell mechanic causing the problems. To do so, you can attempt to disable the smell handler by setting _Players.SmellsHandlerIsActive_ to "0" and test the functionality with the smell mechanic completely turned off. Only after that, you can attempt to reduce this parameter.

The parameter only accepts positive whole numbers.

By default, the parameter value is set to 1000.

***

### Players.FootstepsNoiseHandlerIsActive

Enabling or disabling mechanics of irritating zombies with footsteps noise.

Disable it if it is causing any performance issues or if your zombies reaction to footsteps noise is disabled.

If you disable this parameter, the _Zombies.ReactFootsteps*_ settings will not work.

Originally, I didn't plan to introduce this parameter because I was completely satisfied with activating the search mode when zombies react to the vanilla footstep noise.
Unfortunately, when the zombie was already in MINDSTATE_ALERTED mode, I had no way to somehow process its irritation caused by footstep noise and change the search goal.
That's precisely why this mechanic was introduced, allowing you to change the zombie's goal independently of the vanilla mindstate mode.

Keep in mind that by disabling this parameter, your zombies will stop reacting to footsteps noise in the MINDSTATE_ALERTED mode for some time (while they remain in the MINDSTATE_ALERTED mode). For example, a zombie will run towards a gunshot or any other irritant and won't react to the vanilla footsteps noise for some time. These are the trade-offs of disabling this parameter.

***

### Players.SearchBodyToViewCargo

If "1" - loot in players corpses becomes visible only after searching their bodies.

***

### Players.SearchBodyToViewCargoSeconds

Time in seconds that a player will spend looting another player's corpse.

***

### Players.SearchBodyOnlyEmptyHands

Set this parameter to "1" if you want to enable body search on players only when the player performing the search has nothing in their hands.

***

### Players.QuietDoorOpeningMechanicIsActive

Using this parameter, you can completely disable the door noise mechanics.

If disabled, player will not be able to quietly open or close doors, and zombies will no longer respond to door noises.

Disables only search mode activation, this does not affect vanilla functionality, which remained unchanged.

***

### Players.QuietDoorOpeningMechanicSeconds

Time in seconds that player will spend silently opening or closing doors.

***

### Players.QuietDoorOpeningMechanicRestrictedBuildings

Here you can specify a list of buildings for which the quiet door opening function will not work.

In case you are using modifications that add custom keycard doors - just add door class as a building (since all custom doors are buildings).

What is this for?
The thing is, there are modifications that add custom doors to the game, which can only be opened with special keys. The quiet door opening function is not aware of such doors, so these doors would open using this function, which is not ideal and creates the potential for abuse of this mechanic.

Since any custom door is a building, simply add the classes of the custom doors introduced by your modification to this list, and the quiet door opening function will not work for them.
Here's an example for "DNA Keycards" modification:

    "Players": {
        ...
        "QuietDoorOpeningMechanicRestrictedBuildings": [
            "DNA_Strongroom_ColourBase",
            "DNA_Strongroom_Open_Base",
            "DNA_Lockout_ColourBase",
            "DNA_Lockout_OneWayDoor",
            "DNA_Door_NoLock_ColourBase",
            "DNA_WarpDoor_NoLock",
            "DNA_Lockout_Dbl_ColourBase",
            "DNA_Door_NoLock_Dbl_ColourBase",
            "DNA_LockoutSteel_ColourBase"
        ],
        ...
    }

After this, the quiet door opening function will not work for doors "DNA Keycards" doors.

You can find the door classes in the documentation of the modification that adds them or by contacting the author of that modification.

By default, I have already included support for the following mods in the config file: "DNA Keycards", "Custom Keycards", "KeyCard-Rooms", "Banov". So if you are using any of these mods and you have an up-to-date config file, you don't need to add anything. If you have an old configuration file, the current list of doors can be found in the default configuration file, which is available at [this link](Default-configuration-file).

You can specify not only the exact class name but also the name of the base class from which it inherits.

The class name of the building is not case-sensitive.

***

### Players.ShowPainBadges

The parameter takes a boolean value, "0" or "1".

By using this parameter, you can disable debuff badges introduced by the _Zombies.PainToPlayer*_ mechanics.

Please note that this will not disable the mechanics itself or the debuffs, it only disables the visual representation of debuffs.

To disable the mechanics itself, refer to the _Zombies.PainToPlayer*_ parameters.

***

### Players.PainHealingRatePerSecondPercent

The parameter takes a float value >0.

With this parameter, you can specify the percentage by which any injured limb (InediaInfectedAI pain system) will heal every second.

***

### Players.HealthDrainWithOverPainedLimbPerSecondPercent

The parameter takes a float value >=0.

Using this parameter, you can specify the percentage of health a character will lose per second if their limb is damaged by more than 90% (InediaInfectedAI pain system).

This value is cumulative for each limb. For example, if it is set to 0.1%, then when both arms and legs are damaged by more than 90%, the total health loss rate would be 0.1% + 0.1% = 0.2% per second.

***

### Players.DisableVanillaLegsDamageSystem

The parameter takes a boolean value, "0" or "1".

With this parameter, you can disable vanilla leg injury (the white icon of a damaged leg will no longer be displayed), for example, from falling or from trap damage.

***

### Players.ShowPainBlur

The parameter takes a boolean value, "0" or "1".

With this parameter, you can disable the blur effect that occurs when a player's limbs are injured.

***

### Players.UnconsciousWhenOverPainedHeadReceivingHits

The parameter takes a boolean value, "0" or "1".

If this parameter is enabled, when head injury (pain) exceeds 90% (InediaInfectedAI pain system) from the hits of any entities, the character will lose consciousness for a long time.

***

### Players.BreakOverPainedLegsWhenReceivingHits

The parameter takes a boolean value, "0" or "1".

If this parameter is enabled, when leg injury (pain) exceeds 90% (InediaInfectedAI pain system) from the hits of any entities, the character will suffer a leg fracture.

***

### Players.BreakOverPainedLegsWhenOtherFactors

The parameter takes a boolean value, "0" or "1".

If this parameter is enabled, when leg damage exceeds 90% (InediaInfectedAI pain system) from falls and traps, the character will suffer a leg fracture.

***

### Players.CrouchWhenOverPainedTorsoReceivingHits

The parameter takes a boolean value, "0" or "1".

If this parameter is enabled, when torso injury (pain) exceeds 90% (InediaInfectedAI pain system) from the hits of any entities, the character will be forced to crouch.

***

### Players.ArmsLowerWhenAimingWithInjuredArms

The parameter takes a boolean value, "0" or "1".

If this parameter is active, then if the character looks through the sight of the weapon, holding it with injured arms, he will lower his arms after some time has passed. The time the character can hold the weapon depends on the weight of the weapon and the level of arm injury.

This debuff will not take effect if the character is lying down.

***

### Players.ArmsLowerWhenOverPainedArmsReceivingHits

The parameter takes a boolean value, "0" or "1".

If this parameter is enabled, when arms injury (pain) exceeds 90% (InediaInfectedAI pain system) from the hits of any entities, then if the character takes aim, he will lower his arms.

This debuff will not take effect if the character is lying down.

***

### Players.AuditoryHallucinationsWithPainedHead

The parameter takes a boolean value, "0" or "1".

With this parameter, you can disable auditory hallucinations caused by head injury (InediaInfectedAI pain system).

***

### Players.PainArmsWhenHitWithoutGloves

The parameter takes a boolean value, "0" or "1".

With this parameter, you can disable arm injury (pain, not vanilla, but in the InediaInfectedAI pain system) that the character incurs when dealing damage without gloves to entities or walls.

***

### Players.ShockIfRunsWithPainedLegs

The parameter takes a boolean value, "0" or "1".

With this parameter, you can disable the shock that the character receives when trying to run with severely damaged legs (InediaInfectedAI pain system).

***

### Players.ShockIfAttackingWithPainedArms

The parameter takes a boolean value, "0" or "1".

With this parameter, you can disable the shock that the character receives when attempting a melee attack with damaged arms (InediaInfectedAI pain system).

***

### Players.AllowPainFromGrenades

The parameter takes a boolean value, "0" or "1".

With this parameter, you can enable limb damage (InediaInfectedAI pain system) to the character from grenade explosions.

The head is always damaged (concussed). The other zones are damaged randomly.

***

### Players.NoiseMultiplierDay

Player noise level multiplier at day time (all states except crouching). Vanilla noise multiplier = 1.

***

### Players.NoiseMultiplierNight

Player noise level multiplier at night time (all states except crouching). Vanilla noise multiplier = 1.

***

### Players.NoiseMultiplierCrouchDay

Multiplier of the vanilla noise emitted by the player while crouched at day time. Vanilla noise multiplier = 1.

***

### Players.NoiseMultiplierCrouchNight

Multiplier of the vanilla noise emitted by the player while crouched at night time. Vanilla noise multiplier = 1.

***

### Players.CamoClothingVisibilityMultipliers

Using this parameter, you can define a list of camouflage clothing. If a player is wearing such clothing, they will receive a bonus to invisibility, or conversely, become more visible.

How it works.

For example, you add "Ghillie Hood" to this list:

    "Players": {
        ...
        "CamoClothingVisibilityMultipliers": {
            "all": 1.0,
            "GhillieHood_ColorBase": 0.5
        },
        ...
    }

Let's imagine that the radius at which zombies can hear or see a player is 40 meters. When a player wears "Ghillie Hood", the detection and audibility radius for zombies is reduced to 40 * 0.5 = 20 meters.

If you set the multiplier to "0", zombies will completely stop detecting such a player.

You can specify almost anything that a player can wear as clothing: "Vest", "Body", "Hips", "Legs", "Back", "Headgear", "Mask", "Eyewear", "Gloves", "Feet", "Armband".

The multiplier can be greater than "1", and in this case, the detection radius for zombies will increase, making such clothing anti-camouflage.

If you are wearing multiple camouflage clothing items, their multipliers will multiply.

For example, if you are simultaneously wearing clothing with a multiplier of 0.5 and clothing with a multiplier of 0.8, the resulting multiplier will be: 0.5 * 0.8 = 0.4.

You can specify not only the exact class name but also the name of the base class from which it inherits.

Class name is not case-sensitive.

***

### Vehicles.Noise

This parameter allows you to configure radius of attracting zombies with engine noise for each vehicle separately.

Example:

    "Vehicles": {
        "Noise": {
            "all": {
                "RpmMaxMeters": 120.0,
                "RpmIdleMeters": 40.0
            },
            "Truck_01_Base": {
                "RpmMaxMeters": 150.0,
                "RpmIdleMeters": 60.0
            }
        }
    }

Where:
* _RpmIdleMeters_ - radius of attracting zombies by engine noise at idle speed;
* _RpmMaxMeters_ - radius of attracting zombies by engine noise at maximum speed;

If _Vehicles_ or _Noise_ option is missing in configuration, the following parameters will be set for all vehicles:
_RpmIdleMeters_ = 40
_RpmMaxMeters_ = 120

You can specify not only the exact class name but also the name of the base class from which it inherits.

The class name of the vehicle is not case-sensitive.

***

### Vehicles.CollisionsSoundThreshold

Using this parameter, you can set vehicle speed threshold in km/h, after which sound of vehicle colliding with targets (zombies, animals, players) will be loud, before this threshold it will be quiet.

If you set this parameter to "0", the zombie collision sounds with vehicle will be disabled for that vehicle.

Default value for this parameter is 30 km/h.

You can specify not only the exact class name but also the name of the base class from which it inherits.

The class name of the vehicle is not case-sensitive.

This parameter can be configured not only for infected but also for animals and players. For players, use the class "SurvivorBase".

***

### Vehicles.CollisionsSpeedReductionMultiplier

Using this parameter, you can influence the reduction in speed that the vehicle receives from collisions with zombies.

Speed of the vehicle after collision is calculated according to the law of conservation of momentum, final speed of the vehicle after collision with zombie is calculated by formula:

`vehicleSpeedAfterCollisionKmH = (vehicleWeightKg - targetWeightKg) * vehicleSpeedBeforeCollisionKmH / (vehicleWeightKg + targetWeightKg)`

With this parameter you can reduce this impact since the resulting impact on speed is calculated using this formula:

`(vehicleSpeedAfterCollisionKmH - vehicleSpeedBeforeCollisionKmH) * Vehicles.CollisionsSpeedReductionMultiplier`

Thus, if you set this parameter to "0", there will be no speed reduction.

If this parameter is equal to "1", a realistic effect on speed will be used according to the formula above.

If this parameter is less than "1", effect on speed will decrease, i.e. lower the parameter value, the less the vehicle will lose speed when colliding with zombies.

If this parameter is greater than "1", influence will increase, i.e. higher value of parameter, the more the vehicle will lose speed when colliding with zombies.

Default value for this parameter is "1".

You can specify not only the exact class name but also the name of the base class from which it inherits.

The class name of the vehicle is not case-sensitive.

This parameter can be configured not only for infected but also for animals and players. For players, use the class "SurvivorBase".

[Short video showing how it now works](https://www.youtube.com/watch?v=WJggWQo-uaU).

***

### LossInterestToIrritantAfterSeconds

Number of seconds after which zombie loses interest to lighting or noisy item if it cannot reach it.

***

### LightInHouseMultiplier

Range multiplier for all luminous items inside building.

***

### SoundInHouseMultiplier

Range multiplier for all noisy items inside building.

***

### SaveConfigAfterInit

If this parameter is enabled - the configuration file on disk will be synchronized with the configuration file in the server memory after the server starts.

This means that all parameters missing from the configuration file on disk will be added to the file after the server starts.

This will not overwrite the parameters you have already configured, it will only add missing ones.

The functionality has not been tested, use it at your own risk. I also recommend saving your current configuration file before use, just in case.

By default, this parameter is disabled.

To enable, set this parameter to "1" and restart the server. All parameters that are missing in the configuration file will appear in it.

***

### NavMeshChernarusFixes

For emergency cases when you need to make certain fixes in the navmesh.
These options will not be described yet.

***

### NavMeshEnochFixes

For emergency cases when you need to make certain fixes in the navmesh.
These options will not be described yet.

***

# Reporting bugs

Before reporting a bug, it is very important to read this:
* [I set some parameters in configuration file, but server ignores them](FAQ#i-set-some-parameters-in-configuration-file-but-server-ignores-them)
* [Problems after installation/Server FPS drop](FAQ#problems-after-installationserver-fps-drop)

When writing a report, please mention that you have read these points in the FAQ, otherwise you will be asked to review them.

It is also desirable to attach your configuration file.

You can report a bug [here](https://github.com/ysaroka/InediaInfectedAI/issues) by creating a issue.

Or report to e-mail: [inedia49@gmail.com](mailto:inedia49@gmail.com)

***

# You can use this mod on your server, but repack and re-uploading is not allowed.

Copyright [johnkind](https://steamcommunity.com/id/johnkind/). This item is not authorized for posting on Steam, except under the Steam account [johnkind](https://steamcommunity.com/id/johnkind/).
