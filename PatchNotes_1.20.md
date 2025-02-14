### ☑️ *) Fixes + Rebalance:
- Now, the character stun animation will not be triggered when the character is swimming or inside a vehicle, and it will also not be triggered when the character is on a horse (DayZ-Horse mod).
- The actions of lighting a campfire and cooking food on a stick have been added to the list of actions that do not cause shock damage when the hands are injured.
- The phrase "You need to remove the bandage first." has been replaced with "You need to remove the bandage first (look down with empty hands)." in all languages to make it clearer for new players how to remove the bandage.
- A minor optimization of the functionality that prevents a bug where an infected starts running in circles, ignoring the player and the navigation mesh. The bug is extremely difficult to reproduce, so I couldn't determine its exact cause. However, it seems to be related to the vanilla obstacle-jumping mechanics, which conflict with something. During testing, I was unable to reproduce this bug, so I hope it's finally resolved.
- Fixed a bug where a player in god mode received pain system debuffs during a car crash and in some other situations.
- Fixed a bug where the player's arms would not break when punching with bare hands or trying to remove handcuffs and other restraining items.
- The pain threshold after which the possibility of receiving a deep wound from explosions is increased from 3% to 10%, which will prevent deep wounds from weak explosions, such as flash grenade explosions.
