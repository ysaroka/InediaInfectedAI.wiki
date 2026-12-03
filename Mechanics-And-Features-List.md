# New zombies features
* They have Search mode in which they search for a target for a very long time. The features of Search mode are explained at the beginning of ▶️[this video](https://www.youtube.com/watch?v=bjz2MtyO4Co);
* They no longer get stuck at house window if they see a player, but run to him through doors or other available ways (▶️[video](https://youtu.be/bjz2MtyO4Co?t=444));
* They can kick and destroy doors, damaging them so they can no longer be closed. They can also destroy the locking mechanism, guaranteeing that every subsequent attempt to kick the door open will succeed (100% chance);
* They see and hear better, are more aggressive and stronger (HP, attack speed, power, defense, hearing, vision, and smell can be adjusted in the config);
* At night they see much worse than during the day, but still hear well;
* They scream when player is detected and the scream attracts other zombies (scream chance and attraction radius - configurable);
* They can spot players from up to `120` meters, but only when irritated, [detailed Inedia Long Vision mechanics description](FAQ#inedia-long-vision);
* They can deal fixed damage after the player is unconscious to prevent abuse. The abuse involves players intentionally knocking themselves unconscious to escape zombies. With this mechanic, an infected will only consider a player unconscious after dealing a fixed amount of damage to them;
* They can jump up and down obstacles, jump height - configurable (▶️[video](https://www.youtube.com/watch?v=HUlF3Yo7-to));
* They can swim and attack boats (▶️[video](https://www.youtube.com/shorts/R4DI4RyjADg));
* They can break their legs when falling from a great height and can even die. They also have falling and fall-death animations (▶️[video](https://www.youtube.com/shorts/4LHGutp1Cxw));
* They have a blood system, can die from blood loss (▶️[video blood loss](https://www.youtube.com/watch?v=7slen4aUZTw)), and blood splatters or drops fall to the ground or walls during damage and bleeding (▶️[video blood splatters](https://www.youtube.com/watch?v=R4k9jgGgRBs));
* They can receive various debuffs when their limbs are damaged, such as a reduction in attack when arms are injured or a decrease in speed or jump height when legs are damaged (▶️[video](https://www.youtube.com/watch?v=Li6EGTRbwwo));
* They can throw various items at the player from long distances, similarly, players can throw items at players/infected/animals (▶️[video](https://www.youtube.com/watch?v=hdeVlx3xM8U));
* They can randomly slow down when approached from the front, preventing players from relying on memorized patterns;
* They can use long-reach attacks and other tactics if they get stuck, ▶️[preventing vanilla cheesers from carrying out their dirty deeds](https://www.youtube.com/watch?v=hCm0ML28sqQ);
* They can break through the player's block, dealing reduced damage of various types;
* They can stun the player with regular hits even when they are blocking, but with a lower chance of stunning when in block (more details on how this works and is configured [here](FAQ#when-dealing-damage-the-infected-stun-the-player-and-apply-various-debuffs-how-can-i-configure-this));
* They have an accumulative shock damage system for stunning. That is, a single shot from an MP5 won't stun the infected, but firing in bursts will definitely stun them. The same applies to shotgun shots, the stun animation depends on each pellet hitting the body.
* They can get knocked out. The chance of being knocked out increases if the infected was already heavily stunned when the damage was dealt (▶️[video](https://www.youtube.com/shorts/hxvEkvLBuwA));
* They can adapt to heavy stun effects, preventing players from keeping them in a constant stun-lock (▶️[video](https://www.youtube.com/watch?v=RIQvbWo02yM));
* They can transmit various diseases to the player upon a hit. The probability, conditions, and agents are [adjustable](#zombiesdiseasestoplayeragents);
* They can deal damage to different player limbs, applying various debuffs depending on the limb, and can also break any limb (more details on how this works and is configured [here](FAQ#when-dealing-damage-the-infected-stun-the-player-and-apply-various-debuffs-how-can-i-configure-this));
* They can attack vehicle and player in it if they break window glass (▶️[video](https://youtu.be/bjz2MtyO4Co?t=759));
* They can react to car headlights at night, car engine sound (radius depends on rpm), car horn (▶️[video](https://youtu.be/bjz2MtyO4Co?t=922));
* At night, they react to luminous objects (bonfire, chemical light, flashlights, lamps, etc.), (▶️[video](https://youtu.be/bjz2MtyO4Co?t=1018));
* They can react to noise objects (power generator, alarm clock, fireworks, etc.), (▶️[video](https://youtu.be/bjz2MtyO4Co?t=1107));
* They can destroy objects that irritated them (car headlights, lamps, power generator, etc.);
* They can react to irritants from custom mods (configured [here](#zombiescustomirritants));
* They can react to player's smells (a new mechanic: smells spread with the wind), (▶️[video](https://youtu.be/bjz2MtyO4Co?t=511));
* They can react to the player's symptoms - coughing, sneezing, laughter, severe pain, and vomiting;
* They can react to a player falling from obstacles or jumping over a fence;
* They can react to noise of other zombies bodies falling;
* They can react to the sound of doors closing, to counter this - the player has the ability to close the door quietly;
* To get loot from zombie - player needs to search zombie body (▶️[video](https://youtu.be/bjz2MtyO4Co?t=716));
* Zombie body can be butchered in the same way as animals (received items are configurable for any type of zombie), (▶️[video](https://youtu.be/bjz2MtyO4Co?t=734));
* They can ignore damage from toxic zones (only enabled for NBC Zombies by default);
* They can be made hostile to any animal, including custom ones, but by default, this is disabled;
* You can configure damage multipliers against zombies for any type of weapon or ammo;
* You can define a list of camouflage clothing for the player with corresponding visibility multipliers, thus affecting the likelihood of the player being detected by zombies;
* You can customize the speed of zombies for any mode;
* More than `100` configuration options, customizable for any type of zombie;

# Other features
* There is a [system for pain and injuries](Inedia-Pain-System-Visual-Guide-EN) (deep wounds, fractures of all limbs, internal bleeding, and gunshot wounds). Additionally, there are medical items that allow treating these injuries and relieving pain, with the ability to assign any medical properties to your custom items.
* Vehicle sustains damage upon colliding with zombies, players, and animals. The pain system can be entirely disabled using the parameter _Players.PainSystemIsActive_;
* Vehicle receives impulse from creature collisions and attacks, potentially flipping lightweight vehicles (e.g., motorcycles), (▶️[video](https://youtube.com/shorts/XRmQ-xygWzI));
* Depending on the speed, corresponding collision sounds of the vehicle with zombies, players, or animals are played;
* Bears can attack both elements of the vehicle and the player inside it, while wolves can only attack the player if they break the glass, or if the vehicle is not equipped with glass in its design;
* Animals can die from blood loss (▶️[video](https://youtu.be/7slen4aUZTw?t=213));
* Animals can receive a movement speed debuff when their legs are damaged (▶️[video](https://youtu.be/Li6EGTRbwwo?t=304));
