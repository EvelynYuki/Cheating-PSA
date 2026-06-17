# Black Ops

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
This toggles all AI targeting of the player.

> [!TIP]
> You can toggle no target with the `notarget` command.

> [!TIP]
> This is only detectable via [Plutonium](/pages/Definitions.md#plutonium).

> [!WARNING]
> This affects monkey bombs and the upgraded crossbow, as it will make zombies target the weapon faster.

### Common Zombie Patching
This is referring to modification of `common_zombie_patch.ff`. Once this file is extracted with a certain extractor, the animation for drinking a perk will be reverted to the World at War animation.

> [!TIP]
> This is only detectable via [Plutonium](/pages/Definitions.md#plutonium).

> [!WARNING]
> There are publicly available tools that keep this animation intact once the fastfile is recompiled.

### Map Patching
This refers to modification of any fastfile with the naming scheme `(map_name)_patch.ff`. Once this file is extracted with an extractor, certain sounds when drinking perks will play twice.

> [!TIP]
> This is only detectable via [Plutonium](/pages/Definitions.md#plutonium).

> [!WARNING]
> This makes audio for games important.

> [!WARNING]
> There are publicly available tools that keep the sounds intact once the fastfile is recompiled.

### Game Mod
Game Mod is a mod loader for Black Ops, however heavily abused, and the source code is publicly available.

> [!TIP]
> This is only detectable via [Plutonium](/pages/Definitions.md#plutonium).

> [!WARNING]
> Game Mod modifies the game in such a way that makes the game completely different, even with no mod loaded.
> 
> Explosives in certain situations will not damage you where in the base game it would.
> 
> You can have 4 Gersh Devices or 5 Frag Grenades.
> 
> Staminup works different, it is 1/3 the sprint difference.

### Missing Starting Cutscene
When you open the the base version of Black Ops, the "Treyarch/Activision presents" cutscene will appear, but on Game Mod this is completely removed.

> [!TIP]
> This can be detected by simply showing the intro cutscene, but would require the full session.

### Mod Loaded Text
When you load a map with a mod loaded, text will appear on the top right, displaying which mod is loaded.

> [!WARNING]
> If the top right is completely covered, this is a good indicator that they are using Game Mod.

### Missing Hostname
Missing hostname text on the scoreboard (typically `BlackOpsZombie` or `BGamerZombie` depending on how the game is played) indicates the use of Game Mod.

> [!WARNING]
> There are commands to bring this text back.

</details>

## Stealth Cheating
<details>
    <summary>Click to view.</summary>

### Dvars/Commands
The following commands/Dvars can be modified or used to cheat:

| Name                             |                                                         Description                                                         |
| :------------------------------- | :-------------------------------------------------------------------------------------------------------------------------: |
| `cl_noprint`                     |                                Stops printing on the screen when certain commands are used.                                 |
| `cl_nodelta`                     |                              Stops sending snapshot info to the server, increases reset time.                               |
| `sv_cheats`                      |                                          Toggles the use of cheats like god mode.                                           |
| `magic_chest_movable`            |                       Determines if the box can move or not. This is set to `0` on Nacht Der Untoten.                       |
| `ai_disableSpawn`                |                                              Stops the zombies from spawning.                                               |
| `zombie_reachin_freq`            |                               How often the zombies can reach through a window and slap you.                                |
| `zombie_taunt_freq`              |                          How often the zombies will taunt at the window after ripping a part off.                           |
| `cg_hudDamageIconTime`           |                                     How long the damage indicator is on the screen for.                                     |
| `player_reviveTriggerRadius`     |                                    The radius of which you can revive another player at.                                    |
| `revive_trigger_radius`          |                                    The radius of which you can revive another player at.                                    |
| `g_speed`                        |                                        The speed of how quickly you can move around.                                        |
| `sv_fps`                         |                       The rate that the internal server updates at, the client does not get affected.                       |
| `timescale`                      |                                   Speeds up both the server and client side of the game.                                    |
| `ai_corpseCount`                 | Controls the amount of corpses that can be on the map at one time. This can be as low as `3` with the "Corpse Size" option. |
| `difficultyEasy`                 |      Sets your difficulty to "Recruit", this makes you take less trap damage but makes your health regenerate slower.       |
| `difficultyHard`                 | Sets your difficulty to "Hardened", this makes you take slightly more trap damage but makes your health regenerate faster.  |
| `difficultyFu`                   | Sets your difficulty to "Veteran", this makes you take a lot more trap damage but makes your health regenerate way faster.  |
| `developer_script`               |            Toggles specific code that was left in by the developers for debugging, but can be abused by players.            |
| `scr_force_weapon`               |             Sets the weapon you want out of the box, this is only usable when `developer_script` is set to `1`.             |
| `scr_force_quantum_bomb_result`  |        Sets the result you want out of the QEDs on Moon, this is only usable when `developer_script` is set to `1`.         |
| `g_banzai_player_fov_buffer`     |      Determines the fraction of a player's FOV that the game uses to determine if a zombie should despawn by distance.      |
| `jump_height`                    |                                          The height that the player will jump at.                                           |
| `jump_stepSize`                  |                                The max you can step up to the top of a jump arc or platform.                                |
| `cl_dtpHoldTime`                 |                 The amount of milliseconds you must hold the `Change Stance` key in order to dolphin dive.                  |
| `dtp_exhaustion_window`          |                               The amount of milliseconds you must wait to dolphin dive again.                               |
| `dtp_fall_damage_max_height`     |                               The max height you must dolphin dive from to take fall damage.                                |
| `dtp_fall_damage_min_height`     |             The min height you must dolphin dive from to take fall damage, PHD Flopper will also activate here.             |
| `dtp_min_speed`                  |                        The minimum speed you must be running at to start or sustain a dolphin dive.                         |
| `dtp_new_trajectory`             |                                     Toggles the new dolphin diving trajectory equation.                                     |
| `dtp_new_trajectory_multiplier`  |                                         The multiplier for the new dive trajectory.                                         |
| `dtp_post_move_pause`            |                            The amount of milliseconds that you can not move for after flopping.                             |
| `dtp_startup_delay`              |                         Determines how long the player has to sprint for in order to dolphin dive.                          |
| `ai_meleeRange`                  |                             Affects the distance that hellhounds and other AI can hit you from.                             |
| `scr_dog_run_distance`           |                                  The range at which hellhounds will start running at you.                                   |
| `scr_dog_health_walk_multiplier` |                                 Health multiplier for when hellhounds start running at you.                                 |
| `factoryAftereffectOverride`     |                                     Controls the teleporter after effect on Der Riese.                                      |
| `theaterAftereffectOverride`     |                                   Controls the teleporter after effect on Kino Der Toten.                                   |
| `zombie_unlock_all`              |                  When set to anything above `0` on some maps, you can buy any door without losing points.                   |
| `player_clipSizeMultiplier`      |              Allows you to get more ammo in your weapons, can still be missed if you are not paying attention.              |
| `perk_weapReloadMultiplier`      |                  Secondary multiplier for speed cola, can be used to reload faster in certain situations.                   |
| `perk_weapRateMultiplier`        |               Secondary multiplier for double tap, can be used to shoot faster by a lot or by a small amount.               |
| `perk_sprintRecoveryMultiplier`  |                  Multiplier for the sprint recovery time, can allow you to sprint again in a shorter time.                  |
| `perk_weapSwitchMultiplier`      |                                            Multiplier for weapon switching time.                                            |
| `perk_weapMeleeMultiplier`       |                                            Multiplier for knifing recovery time.                                            |
| `player_burstFireCooldown`       |                                 The cooldown between each semi automatic weapon burst fire.                                 |
| `loadzone`                       |     Loads a fastfile at any point in the game, does not hot-reload GSC or CSC scripts but can hot-reload other assets.      |
| `precachefastfile`               |                                     Loads a fastfile much like the `loadzone` command.                                      |
| `loadgump`                       |         Loads a fastfile much like the `loadzone` command, however only one fastfile "gump" can be loaded at once.          |

All of these commands are cheat protected on Plutonium. A `*` indicator will be on the top right of the scoreboard or pause menu when cheats have been toggled on at all during a game.

### No Printing
No printing refers to setting the Dvar `cl_noprint` to `1`, this removes any on screen messages such as god mode toggle states.

> [!TIP]
> This is only detectable via [Plutonium](/pages/Definitions.md#plutonium).

> [!WARNING]
> This makes it impossible to know if someone is using God Mode, Demi God Mode, or No Target.

### Ingame Save States
The game has a command called `devsave` that saves the exact state of a game at any certain point, however the entity counter does not reset back to what it was.

> [!TIP]
> This is only detectable via [Plutonium](/pages/Definitions.md#plutonium).

> [!WARNING]
> This can be detected if the game is being streamed live. However if the game is played offline, combined with no printing, this is impossible to detect.

### Stealth Patching - Game Mod
This refers to the use of Game Mod combined with a custom fastfile in the form of a map patch, but with the suffix `_override.ff` in the file name, instead of just `_patch.ff`.

> [!TIP]
> This can be detected by watching how a player launches the game. It must be via the game's executable file.

> [!TIP]
> This is only detectable via [Plutonium](/pages/Definitions.md#plutonium).

> [!WARNING]
> This is not a perfect method of cheating due to how much gets changed with Game Mod. However, since the project is fully open source, a custom version of Game Mod can be built to remove the things that make it obvious that someone is using it.

### Stealth Patching - DLL Injection
This refers to the end of the last point of a modified Game Mod DLL with everything except the map override fastfile loading removed.

> [!TIP]
> This is only detectable via [Plutonium](/pages/Definitions.md#plutonium).

> [!WARNING]
> This DLL can be injected at any point in the game and the custom fastfile can be swapped out/in at any point.
>
> The only way to detect this is via an external program checking the game's memory and loaded DLL files.

### Stealth Patching - Existing FF Modification
There exists tools to compile a new fastfile while including all the assets from an original game file.

This keeps animations and sounds intact.

> [!TIP]
> This is only detectable via [Plutonium](/pages/Definitions.md#plutonium).

> [!WARNING]
> The file size of this will be lower, potentially reducing any ingame errors such as box error.

### Dvar/Command Writing
This refers to the use of external programs to write to the command buffer, to either set a certain Dvar or run a certain command.

> [!TIP]
> This is only detectable via [Plutonium](/pages/Definitions.md#plutonium).

> [!WARNING]
> The only way to detect this is via an external program checking the game's memory.

### Zolfernos
Zolfernos is a trainer for Black Ops Zombies, it allows you to write to memory on a multitude of different levels, such as toggling god mode with no indicator.

> [!TIP]
> This is only detectable via [Plutonium](/pages/Definitions.md#plutonium).

> [!WARNING]
> This is undetectable and changes multiple aspects of the game.

### Custom BGamer Launchers
Launching the game from certain BGamer launchers that have been modified by players is known to inject the Stealth Patch DLL mentioned [here](#stealth-patching---dll-injection).

> [!WARNING]
> This can be detected but there are ways to spoof the date modified. The estimated file size can remain the same as well as it doesn't take much to modify the launcher.

### Custom Game Executables
The game executable itself can be modified to gain an advantage.

> [!TIP]
> This is only detectable via [Plutonium](/pages/Definitions.md#plutonium).

> [!WARNING]
> This can lead to a multitude of changes that are not possible via a patch.
> 
> The only way to detect this is via an external program checking the memory size of the executable.

### Extra Files in Zone Folder
Any extra files in the zone folder and its subdirectories are a threat to integrity, as the game can be told to load them by third party tools.

> [!TIP]
> This is only detectable via [Plutonium](/pages/Definitions.md#plutonium).

> [!WARNING]
> An extra file can be any file type, it does not have to be a fastfile, even something as small as a PNG file can be a threat because there are ways of hiding extra data in completely normal looking files.
> 
> This includes the `frontend_patch.ff` file from Game Mod, as that can be modified and loaded with a map's fastfiles.

### Deleting Map Patch Files
This does not require the use of any kind of tool. You can load any map even with it's `(map name)_patch.ff` file removed.

This affects your reset time and a lot of other things across all maps, on some maps the effects are more prevelant than others, but on maps that it changes only an entity or two, and very small changes, it would be much more difficult to notice. In fact the community didn't notice when someone did this *by accident* on Moon.

|      Map Name     | Entity difference without the patch |
|:-----------------:|:-----------------------------------:|
|   Kino Der Toten  |                10-11                |
|       "FIVE"      |                21-22                |
|     Ascension     |                 3-4                 |
|        COTD       |                 8-9                 |
|       Shang       |                 1-2                 |
|        Moon       |                 2-3                 |
| Nacht Der Untoten |                  0                  |
|      Verruckt     |                  0                  |
|    Shi No Numa    |                 2-3                 |
|     Der Riese     |                  0                  |

> [!TIP]
> This is mainly only detectable via [Plutonium](/pages/Definitions.md#plutonium), but again the maps it does not affect much on will be difficult to tell if done or not.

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

### Console Stealth Patching
Console can have stealth patches via GSC injector mod menus, but modifying the script to not be a mod menu but something that would provide an advantage, such as a better setup.

> [!CAUTION]
> This is impossible to detect, as console can not have reliable anti-cheating measures.

### Shader Warming
Shader warming can be used to splice a raw session or run very easily, as it is a completely static black screen.

> [!TIP]
> This is only detectable via [Plutonium](/pages/Definitions.md#plutonium).

### Patch Insertion Programs
Players have created programs to place both modified and vanilla fastfiles in the `zone` folder.

> [!TIP]
> This is only detectable via [Plutonium](/pages/Definitions.md#plutonium).

> [!WARNING]
> This does appear to place vanilla files into the game if a player selects it. However, I must reiterate that vanilla fastfiles can be modified with zero indication that they've been modified.
>
> This is a semi private tool, you have no idea whats in the fastfiles from it. Any tool that does this can put any kind of patch in the game.

### Health Bar
Players have created health bar programs that tell you the exact amount of health you have, along with a bar to visualize the amount. This exists in older versions of TIM.

</details>

## [Next Page: Black Ops II](/pages/Black-Ops-II.md)