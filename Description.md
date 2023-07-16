# Introduction

Modification page in steam workshop: [InediaInfectedAI](https://steamcommunity.com/sharedfiles/filedetails/?id=2990236173)

The modification changes zombies AI (all features are optional):
* They can kick and break down doors
* They have a search mode in which they search for a target for a very long time
* They can attack unconscious players
* They can attack wolves and bears
* They can jump up and down obstacles
* They can attack car and player in it if they break the glass;
* Car is damaged when colliding with zombies;
* They can react to car headlights at night, engine sound (radius depends on rpm), car horn;
* At night, they react to luminous objects (bonfire, chemical light, flashlight, lamps, etc.);
* They can react to noise (generator, alarm clock, fireworks, etc.);
* They can destroy objects that irritated them (car headlights, lamps, generator, etc.);
* They do not get stuck at house window if they see a player, but run to him through doors or other available ways

# Configuration file

The configuration file is available here (created after the server starts):

# Configuration options

### Zombies.BreakingDoorsHandlerIsActive

Enable or disable the door breaking handler.

***

### Zombies.BreakingDoorsDestroyAfterOpenChancePercent

Chance that door will be broken when opened and can no longer be closed.

***

### Zombies.BreakingDoorsOpenChancePercent

Chance that when hitting door - it will be opened.

***

`%DayZserverDir%/profiles/Inedia/InediaInfectedAIConfig.json`

If for some reason the server ignores the parameters from the configuration file - check the server crash reports, there may be errors in the json file:
`%DayZserverDir%/profiles/crash_*.log` or `%DayZserverDir%/profiles/script_*.log`

# Reporting bugs

You can do it [here](https://github.com/ysaroka/InediaInfectedAI/issues) by creating a issue.

Or report to e-mail: [inedia49@gmail.com](mailto:inedia49@gmail.com)

# You can use this mod on your server, but repack and re-uploading is not allowed.

Copyright [johnkind](https://steamcommunity.com/id/johnkind/). This item is not authorized for posting on Steam, except under the Steam account [johnkind](https://steamcommunity.com/id/johnkind/).