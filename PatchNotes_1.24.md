### ☑️ 1) Compatibility of the Inedia Pain System with the "sGunplay" mod + replacement of shake with sway.
I finally figured out the issue with the sight lens ("sGunplay" mod) drifting outside of the scope during hand tremors caused by arm pain.
I had to apply a few workarounds to get everything working properly without using a compatibility mod, and now the lens correctly tracks the scope even under heavy shaking.

Also, due to certain issues with the weapon shake effect while aiming - such as the lack of reticle movement when the character looks through a scope - the weapon movement system was changed (now the entire weapon moves, not just the front sight). However, because of some rather awkward jerks caused by this movement, the original shake effect was replaced with smooth sway, which looks much more realistic but still causes aiming difficulties that are just as significant as those caused by the original shake.
Additionally, this change resolved a problem where hip fire had virtually no spread despite high debuff levels. Now, with high debuffs, hip fire becomes just as difficult as aiming down sights due to significant spread caused by the sway.

### ☑️ 2) The drug "Vikasol" has been replaced with "Tranexam" (no server changes are required).
It turned out that "Vikasol" is completely unsuitable for the purposes it's used for in the game - namely, reducing bleeding and accelerating wound healing. In reality, this drug is simply a form of Vitamin K, meaning it would only have any effect in people who are deficient in this vitamin. Furthermore, "Vikasol" takes about 20 hours to take effect and is entirely ineffective for treating combat wounds.

As a result, "Vikasol" has been replaced with a drug that is much more appropriate for treating combat wounds and reducing bleeding - "Tranexam". This medication is based on tranexamic acid, which can indeed be used in combat situations as an intravenous solution. There is also a tablet form that still has some effectiveness. "Tranexam" works much faster and operates on a completely different principle, enhancing the formation of fibrin clots regardless of other conditions. Therefore, it will function in the game exactly as "Vikasol" currently does, but in a way that better reflects real-world medical practice.

"Tranexam" uses the class _InediaPain_Tranexam_, but for backward compatibility, the class _InediaPain_Vikasol_ has been retained. _InediaPain_Vikasol_ fully inherits from _InediaPain_Tranexam_, so if you prefer, you don’t need to change anything on the server - any existing _InediaPain_Vikasol_ medications will appear as "Tranexam" and function accordingly.

### ☑️ 3) Small improvements to the Inedia pain system.
- Now, if a character moves while carrying an item weighing more than 10 kg in their hands and has moderate or severe arm pain, they will receive shock damage based on the item's weight. This damage also naturally increases if the limb is fractured or has bullets lodged in it. This behavior can be disabled using the _Players.ShockIfRunsWithPainedArms_ parameter.
- Now, when climbing a ladder, a character with moderate or severe arm/leg pain will receive shock damage based on the pain level. This damage is naturally increased by fractures and bullets in the limb. This can be disabled using the _Players.ShockIfRunsWithPainedArms_ parameter.
- Added the effect of the character's load weight on shock damage received while moving with leg pain. This effect is negligible for weights up to 20 kg, moderate for 20–40 kg, and very strong (growing exponentially) for weights above 40 kg.

### ☑️ 4) The visual guides of the Inedia pain system have been updated.
"Vikasol" was replaced with "Tranexam", the information on preventing deep wounds, gunshot wounds, and internal bleeding (the "Recovery" column) was optimized, duplicate information removed, and all changes to the pain system affected by this update were reflected:
* EN: https://github.com/ysaroka/InediaInfectedAI/wiki/Inedia-Pain-System-Visual-Guide-EN
* RU: https://github.com/ysaroka/InediaInfectedAI/wiki/Inedia-Pain-System-Visual-Guide-RU

On the same pages, links have also been added to download the guides in .docx (Microsoft Word) format, for your convenience in making edits - especially if you've made changes to any of the Inedia pain system mechanics.

### ☑️ *) Fixes:
- Fixes for infected interaction with doors:
    - Fixed an issue where infected could sometimes attack doors while facing away from them - i.e., when the door was behind them.
    - The frequency with which infected check for nearby doors has been increased. This should significantly reduce the number of situations where an infected partially clips through a door, allowing the player to hit them through a closed door. Additionally, the frequency of infected attacking doors has been slightly increased (by about 30%), making them a bit more dangerous when it comes to breaking doors down.
    - The door detection mechanism has also been slightly improved, as infected could still occasionally ignore certain doors (for example, doors in greenhouses or in low fences).
- Now the action of removing a bandage or stabilizing is no longer interrupted when the player moves the camera.
- Fixed an issue where "Metoclopramide" only removed the vomiting symptom but did not prevent the loss of food and water during vomiting. The medication now affects both the symptom and the loss of food and water for all types of vomiting, including vanilla ones.
- The force with which a creature knocks a weapon out of the player's hands has been slightly increased. This means that now, when a weapon is knocked out, it will fly a bit farther instead of just dropping at the player's feet. It will also gain a slight spin, which wasn’t present before.
- A minimum pain damage threshold of 2% has been added for certain negative effects, below which they will not trigger. This applies to effects such as dropping a weapon due to arm pain, lowering arms at a critical pain level in the arms, or crouching from critical torso pain. Obviously, none of these effects should activate if the pain damage is too minor - like when the character is bitten by, say, a mosquito, even a mutant one. 😂
- Fixed an issue where the chance to inflict a Deep Wound with thrown projectiles did not depend on the blood damage resistance of the armor worn by the player.
- The method of checking for a motorcycle helmet on a player during the infected body search functionality has been changed. The helmet will now function as a mask, supporting a much wider range of custom modded helmets.
- Fixed an issue where, in some parameters, the priority of the exact class was not working over the base class. For example, in the _Players.CamoClothingVisibilityMultipliers_ parameter, you could set a value like `0.2` for "GhillieTop_Tan", but it would be overridden by the value `0.8` set for "GhillieTop_ColorBase" - the base class value - because the item "GhillieTop_Tan" also matched that rule. Now, specifying an exact class will always take precedence over the base class. The same issue has also been fixed in the following parameters: _Zombies.DamageToZombieWeaponsMultipliers_, _Zombies.AttackCarElementsMultiplierByCarClassId_, _Vehicles.Noise_, _Vehicles.CollisionsDamageSpeedThresholdKmH_, _Vehicles.CollisionsSpeedReductionMultiplier_, _Vehicles.CollisionsSoundThreshold_, _Players.ArmsPainUnrestrainItems_.
