# DevTools Commands Wiki

This document provides a comprehensive list of all commands available in the DevTools mod for Shadows of Doubt, including their functionality and usage.

## General Commands

### `/help`
**Description:** Opens the official DevTools wiki in the steam overlay, browser as fallback.  
**Usage:** `/help`

### `/exec`
**Description:** Executes the defined config from the DevTools mod plugin folder.  
**Usage:** `/exec <configname>`
**Example:** `/exec devconfig`

### `/say <message> <duration> <bool>`
**Description:** Displays a custom message on screen.  
**Usage:** `/say <message text> <duration in seconds> <true/false>`  
**Example:** `/say Hello World 5 true`

### `/pos`
**Description:** Shows your current position coordinates.  
**Usage:** `/pos`

### `/currentNode`
**Description:** Displays the current node you're standing on.  
**Usage:** `/currentNode`

### `/time` <speed>
**Description:** Changes the speed of time using the games built in simulation.  
**Usage:** `/time <slow/normal/fast/veryfast/simulation>`
**Example:** `/time fast`

### `/buy` <entity>
**Description:** Buys the address of the entity's workplace, and allows editing decor.  
**Usage:** `/buy <mwork/vwork>`
**Example:** `/buy mwork`

## Player Commands

### `/god`
**Description:** Toggles godmode, making you invincible.  
**Usage:** `/god`

### `/resetHealth`
**Description:** Restores player health to maximum.  
**Usage:** `/resetHealth`

### `/noclip`
**Description:** Toggles noclip mode, allowing you to fly through walls.  
**Usage:** `/noclip`

### `/giveMoney <amount>`
**Description:** Adds the specified amount of crows to your account.  
**Usage:** `/giveMoney <amount>`  
**Example:** `/giveMoney 1000`

### `/allowEverywhere`
**Description:** Grants you access to all locations in the city.  
**Usage:** `/allowEverywhere`

### `/disableBadEffects`
**Description:** Disables negative effects. 
**Usage:** `/disableBadEffects`

### `/passcode <entity>`
**Description:** Shows the passcode of the specified entity.  
**Usage:** `/passcode <player|murderer|victim|poster|purp|stored>`  
**Example:** `/passcode player`

### `/setPasscode <code>`
**Description:** Sets your passcode to the specified digits.  
**Usage:** `/setPasscode <digits>`  
**Example:** `/setPasscode 1234`

### `/removeAttackers`
**Description:** Makes all citizens stop attacking you.  
**Usage:** `/removeAttackers`

## Teleportation Commands

### `/tp <x> <y> <z>`
**Description:** Teleports you to the specified coordinates.  
**Usage:** `/tp <x> <y> <z>`  
**Example:** `/tp 100 50 200`

### `/tpe <source> <destination>`
**Description:** Teleports one entity to another's location.  
**Usage:** `/tpe <source> <destination>`  
**Example:** `/tpe player murderer` (teleports player to murderer)  
**Valid entities:** player, murderer, victim, poster, purp, stored, all

### `/createTP <name>`
**Description:** Creates a teleport point at your current location.  
**Usage:** `/createTP <name>`  
**Example:** `/createTP home`

### `/tpc <name>`
**Description:** Teleports you to a previously created teleport point.  
**Usage:** `/tpc <name>`  
**Example:** `/tpc home`

### `/showTPList`
**Description:** Shows all saved teleport points.  
**Usage:** `/showTPList`

### `/deleteTP <name>`
**Description:** Deletes a saved teleport point.  
**Usage:** `/deleteTP <name>`  
**Example:** `/deleteTP home`

### `/tpp <preset>`
**Description:** Teleports you to a preset location.  
**Usage:** `/tpp <preset>`  
**Example:** `/tpp home`  
**Available presets:**
- `home` - Your apartment
- `mwork` - Murderer's workplace
- `mhome` - Murderer's home
- `vwork` - Victim's workplace
- `vhome` - Victim's home
- `posterwork` - Job poster's workplace
- `posterhome` - Job poster's home
- `purpwork` - Perpetrator's workplace
- `purphome` - Perpetrator's home
- `swork` - Stored citizen's workplace
- `shome` - Stored citizen's home

## Entity Manipulation Commands

### `/mName`
**Description:** Shows the full name of the current murderer.  
**Usage:** `/mName`

### `/vName`
**Description:** Shows the full name of the current victim.  
**Usage:** `/vName`

### `/sName`
**Description:** Shows the full name of the currently stored citizen.  
**Usage:** `/sName`

### `/poison <entity> <amount>`
**Description:** Poisons the specified entity with the given amount.  
**Usage:** `/poison <entity> <amount>`  
**Example:** `/poison player 10`  
**Valid entities:** player, murderer, victim, stored, all

### `/kill <entity>`
**Description:** Kills the specified entity.  
**Usage:** `/kill <entity>`  
**Example:** `/kill murderer`  
**Valid entities:** player, murderer, victim, poster, purp, stored

### `/ko <entity>`
**Description:** Knocks out the specified entity.  
**Usage:** `/ko <entity>`  
**Example:** `/ko victim`  
**Valid entities:** player, murderer, victim, poster, purp, stored

### `/killAll`
**Description:** Kills all citizens in the city.  
**Usage:** `/killAll`

### `/koAll`
**Description:** Knocks out all citizens in the city.  
**Usage:** `/koAll`

### `/job <entity>`
**Description:** Shows the job of the specified entity.  
**Usage:** `/job <entity>`  
**Example:** `/job murderer`  
**Valid entities:** murderer, victim, poster, purp, stored

## Side Job Commands

### `/compSideJob`
**Description:** Completes the current side job.  
**Usage:** `/compSideJob`

### `/sideJobDetails`
**Description:** Shows details about the current side job.  
**Usage:** `/sideJobDetails`

### `/giveSocialCredit <type>`
**Description:** Gives social credit for completing different types of jobs.  
**Usage:** `/giveSocialCredit <type>`  
**Example:** `/giveSocialCredit murdercase`  
**Valid types:** murdercase, sidejob, lostandfound

## Testing and Debug Commands

### `/testStoredScale <scale>`
**Description:** Changes the scale of the stored citizen.  
**Usage:** `/testStoredScale <scale>`  
**Example:** `/testStoredScale 2`

### `/testStoredSpawn`
**Description:** Spawns a clone of the stored citizen.  
**Usage:** `/testStoredSpawn`

### `/itemTest`
**Description:** Tests functionality with the stored item.  
**Usage:** `/itemTest`

## Export Commands

### `/output <entity>`
**Description:** Exports information about the specified entity to a text file (Saved in the mods plugin folder).  
**Usage:** `/output <entity>`  
**Example:** `/output murderer`  
**Valid entities:** murderer, victim, poster, purp, stored

## MIS Commands

### `/room`
**Description:** Shows information about the current room, the name, preset and floor.  
**Usage:** `/room`  

### `/furni`
**Description:** Exports preset names of the furniture found within the room you are standing in (Saved in the mods plugin folder).  
**Usage:** `/furni`  

