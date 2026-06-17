# World at War

## Obvious Cheating
<details>
    <summary>Click to view.</summary>

### God Mode
This makes you invincible and unable to take any form of damage. Damage indicators will also not appear.

> [!TIP]
> You can toggle god mode with the `god` command.

> [!TIP]
> This is only detectable via [Plutonium](/pages/Definitions.md#plutonium).

### Demi God Mode
This works exactly how the normal god mode does, except you will receive the damage indicators.

> [!TIP]
> You can toggle demi god mode with the `demigod` command.

> [!TIP]
> This is only detectable via [Plutonium](/pages/Definitions.md#plutonium).

### No Target
This toggles the targeting of zombies to a player.

> [!TIP]
> You can toggle demi god mode with the `notarget` command.

> [!TIP]
> This is only detectable via [Plutonium](/pages/Definitions.md#plutonium).

> [!WARNING]
> This affects monkey bombs, as it will make zombies target them faster.

### Mods
The ingame mod system transfers certain aspects of custom maps to normal zombies maps.

> [!TIP]
> This is only detectable via [Plutonium](/pages/Definitions.md#plutonium).

> [!WARNING]
> While obvious on some stuff, this can easily be abused as a form of stealth cheating.

</details>

## Stealth Cheating
<details>
    <summary>Click to view.</summary>

### Dvars/Commands
The following commands/Dvars can be modified or used to cheat:

| Name                            |                                                         Description                                                          |
| :------------------------------ | :--------------------------------------------------------------------------------------------------------------------------: |
| `sv_cheats`                     |                                           Toggles the use of cheats like god mode.                                           |
| `cl_noprint`                    |                                 Stops printing on the screen when certain commands are used.                                 |
| `cl_nodelta`                    |                               Stops sending snapshot info to the server, increases reset time.                               |
| `magic_chest_movable`           |                         Determines if the box can move or not. Does not exist on Nacht Der Untoten.                          |
| `ai_disableSpawn`               |                                               Stops the zombies from spawning.                                               |
| `zombie_reachin_freq`           |                                How often the zombies can reach through a window and slap you.                                |
| `zombie_taunt_freq`             |                           How often the zombies will taunt at the window after ripping a part off.                           |
| `cg_hudDamageIconTime`          |                                     How long the damage indicator is on the screen for.                                      |
| `player_reviveTriggerRadius`    |                                    The radius of which you can revive another player at.                                     |
| `revive_trigger_radius`         |                                    The radius of which you can revive another player at.                                    |
| `g_speed`                       |                                        The speed of how quickly you can move around.                                         |
| `sv_fps`                        |                       The rate that the internal server updates at, the client does not get affected.                        |
| `timescale`                     |                                    Speeds up both the server and client side of the game.                                    |
| `ai_corpseCount`                | Controls the amount of corpses that can be on the map at one time. This can be as low as `3` with the "Corpse Size" option.  |
| `difficultyEasy`                |       Sets your difficulty to "Recruit", this makes you take less trap damage but makes your health regenerate slower.       |
| `difficultyHard`                |  Sets your difficulty to "Hardened", this makes you take slightly more trap damage but makes your health regenerate faster.  |
| `difficultyFu`                  |  Sets your difficulty to "Veteran", this makes you take a lot more trap damage but makes your health regenerate way faster.  |
| `developer_script`              |            Toggles specific code that was left in by the developers for debugging, but can be abused by players.             |
| `g_disable_zombie_grab`         |                             Toggles the "stickiness" effect that the zombies in this game have.                              |
| `jump_height`                   |                                           The height that the player will jump at.                                           |
| `jump_stepSize`                 |                                The max you can step up to the top of a jump arc or platform.                                 |
| `player_clipSizeMultiplier`     |              Allows you to get more ammo in your weapons, can still be missed if you are not paying attention.               |
| `perk_weapReloadMultiplier`     |                   Secondary multiplier for speed cola, can be used to reload faster in certain situations.                   |
| `perk_weapRateMultiplier`       |               Secondary multiplier for double tap, can be used to shoot faster by a lot or by a small amount.                |
| `player_burstFireCooldown`      |                                 The cooldown between each semi automatic weapon burst fire.                                  |
| `player_sprintStrafeSpeedScale` | Changed by certain backspeed patches, however is not actually changed on console, meaning it is unfair with console players. |
| `loadzone`                      |      Loads a fastfile at any point in the game, does not hot-reload GSC or CSC scripts but can hot-reload other assets.      |

### No Printing
No printing refers to setting the Dvar `cl_noprint` to `1`, this removes any on screen messages such as god mode toggle states.

> [!TIP]
> This is only detectable via [Plutonium](/pages/Definitions.md#plutonium).

> [!CAUTION]
> This makes it impossible to know if someone is using God Mode, Demi God Mode, or No Target.

### Ingame Save States
The game has a command called `devsave` that saves the exact state of a game at any certain point, however the entity counter does not reset back to what it was.

> [!TIP]
> This is only detectable via [Plutonium](/pages/Definitions.md#plutonium).

> [!WARNING]
> This can be detected if the game is being streamed live. However if the game is played offline, combined with no printing, this is impossible to detect.

### Stealth Patching
Stealth patching is exactly what it sounds like, a patch with no indication that it is being used or that it exists, with intention of modifying the game as an advantage.

The only ways that this is done on World at War, is via Plutonium with scripts, or via the modding system that exists in the base game.

> [!TIP]
> This is only detectable via [Plutonium](/pages/Definitions.md#plutonium).

> [!WARNING]
> Since the scripts that players put into the game are not compiled, any player can edit and remove printing of any kind that would indicate a type of patch being used.

### Dvar/Command Writing
This refers to the use of external programs to write to the command buffer to either set a certain Dvar or run a certain command.

> [!TIP]
> This is only detectable via [Plutonium](/pages/Definitions.md#plutonium).

### Fastfile Modification
Any of the base game `.ff` files in the `zone` folder can be modified with the use of fastfile extractors.

> [!WARNING]
> If one were to modify one of the fastfiles that are loaded for Zombies, they could hide anything they wanted in it.

### GSC Injectors
These are external programs that inject GSC scripts mid game.

> [!TIP]
> This is only detectable via [Plutonium](/pages/Definitions.md#plutonium).

### Custom Game Executables
The game executable itself can be modified to gain an advantage.

> [!TIP]
> This is only detectable via [Plutonium](/pages/Definitions.md#plutonium).

### Extra Files in Zone Folder
Any extra files in the zone folder and its subdirectories are a threat to integrity, as the game can be told to load them by third party tools.

> [!WARNING]
> An extra file can be any file type, it does not have to be a fastfile, even something as small as a PNG file can be a threat because there are ways of hiding extra data in completely normal looking files.

### Console Stealth Patching
Console can have stealth patches via GSC injector mod menus, but modifying the script to not be a mod menu but something that would provide an advantage, such as a better setup.

> [!WARNING]
> This is impossible to detect, as console can not have reliable anti-cheating measures.

### Manipulating the Drop Cycle with Cheat Engine
THe drop cycle is a pre-determined array of drops that can be spawned, but there is a separate variable called `zombie_powerup_index` which you can use to find where you are at in the cycle, and also set whatever drop you want, assuming you know most of your drop cycle.

> [!TIP]
> This is only detectable via [Plutonium](/pages/Definitions.md#plutonium).

### Manipulating the Box Cycle with Cheat Engine
Much like the drop cycle, there is an index that you can set and it will set the next box location it moves to.

> [!TIP]
> This is only detectable via [Plutonium](/pages/Definitions.md#plutonium).

### Manipulating Special Rounds with Cheat Engine
Special rounds can also be changed with Cheat Engine, like the drop and box cycle indexes.

> [!TIP]
> This is only detectable via [Plutonium](/pages/Definitions.md#plutonium).

</details>

# [Next Page: Black Ops](/pages/Black-Ops.md)