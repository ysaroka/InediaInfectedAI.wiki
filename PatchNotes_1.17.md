### ☑️ 1) Excessive blood glow at night has been reduced.
It hasn't been completely removed to keep the blood visible, but it has been significantly minimized so that the blood doesn't appear too unrealistic.

### ☑️ *) Fixes:
- Fixed an issue where infected could sometimes pass through closed doors. The problem occurred because the vanilla game engine, when handling collisions, would push the infected upwards. When they were in this "floating" state, they lost collision with doors. The InediaInfectedAI continued to lead them through the doors, but due to the lack of collision at height, they were able to pass through them. Now, I disable the Inedia-script when an infected is airborne, thereby preventing passage through walls in such states.
- Fixed a bug where the shock damage multipliers _Zombies.DamageToPlayerShockMultiplier_ affected the pain damage received by the player. Now, only the multipliers _Zombies.PainToPlayer*Multiplier_ affect pain damage.
- A flaw has been fixed that caused infected to perform downward jumps from dangerous heights when trying to exit a stuck state, regardless of the player's position. This allowed players to abuse the mechanic in certain buildings by standing in a safe spot and waiting for the infected to break their legs. Now, when attempting to exit a stuck state, the infected will not perform a downward jump if it could harm them.
- Fixed an issue where the Chinese Simplified language was not activated.
