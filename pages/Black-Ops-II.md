# Black Ops II
Since this game has a small amount of obvious methods, which are all able to be made into stealth methods, they have been combined into one place.

## Dvars/Commands
The following commands/Dvars can be modified or used to cheat:

| Name                            |                                                         Description                                                         |
| :------------------------------ | :-------------------------------------------------------------------------------------------------------------------------: |
| `sv_cheats`                     |                                          Toggles the use of cheats like god mode.                                           |
| `magic_chest_movable`           |                                           Determines if the box can move or not.                                            |
| `ai_disableSpawn`               |                                              Stops the zombies from spawning.                                               |
| `zombie_reachin_freq`           |                               How often the zombies can reach through a window and slap you.                                |
| `zombie_taunt_freq`             |                          How often the zombies will taunt at the window after ripping a part off.                           |
| `con_gameMsgWindow0MsgTime`     |                        The amount of time that god mode and other printed messages will appear for.                         |
| `player_reviveTriggerRadius`    |                                    The radius of which you can revive another player at.                                    |
| `revive_trigger_radius`         |                                    The radius of which you can revive another player at.                                    |
| `g_speed`                       |                                        The speed of how quickly you can move around.                                        |
| `timescale`                     |                                   Speeds up both the server and client side of the game.                                    |
| `ai_corpseCount`                | Controls the amount of corpses that can be on the map at one time. This can be as low as `3` with the "Corpse Size" option. |
| `developer_script`              |            Toggles specific code that was left in by the developers for debugging, but can be abused by players.            |
| `scr_force_weapon`              |             Sets the weapon you want out of the box, this is only usable when `developer_script` is set to `1`.             |
| `g_banzai_player_fov_buffer`    |      Determines the fraction of a player's FOV that the game uses to determine if a zombie should despawn by distance.      |
| `jump_height`                   |                                          The height that the player will jump at.                                           |
| `jump_stepSize`                 |                                The max you can step up to the top of a jump arc or platform.                                |
| `dtp_exhaustion_window`         |                               The amount of milliseconds you must wait to dolphin dive again.                               |
| `dtp_fall_damage_max_height`    |                               The max height you must dolphin dive from to take fall damage.                                |
| `dtp_fall_damage_min_height`    |             The min height you must dolphin dive from to take fall damage, PHD Flopper will also activate here.             |
| `dtp_min_speed`                 |                        The minimum speed you must be running at to start or sustain a dolphin dive.                         |
| `dtp_new_trajectory`            |                                     Toggles the new dolphin diving trajectory equation.                                     |
| `dtp_new_trajectory_multiplier` |                                         The multiplier for the new dive trajectory.                                         |
| `dtp_post_move_pause`           |                            The amount of milliseconds that you can not move for after flopping.                             |
| `dtp_startup_delay`             |                         Determines how long the player has to sprint for in order to dolphin dive.                          |
| `player_clipSizeMultiplier`     |              Allows you to get more ammo in your weapons, can still be missed if you are not paying attention.              |
| `perk_weapReloadMultiplier`     |                  Secondary multiplier for speed cola, can be used to reload faster in certain situations.                   |
| `perk_weapRateMultiplier`       |               Secondary multiplier for double tap, can be used to shoot faster by a lot or by a small amount.               |
| `perk_sprintRecoveryMultiplier` |                  Multiplier for the sprint recovery time, can allow you to sprint again in a shorter time.                  |
| `perk_weapSwitchMultiplier`     |                                            Multiplier for weapon switching time.                                            |
| `perk_weapMeleeMultiplier`      |                                            Multiplier for knifing recovery time.                                            |
| `loadzone`                      |     Loads a fastfile at any point in the game, does not hot-reload GSC or CSC scripts but can hot-reload other assets.      |
| `loadgump`                      |         Loads a fastfile much like the `loadzone` command, however only one fastfile "gump" can be loaded at once.          |

All of these commands are cheat protected on Plutonium, and if using the community patch then an indicator is displayed when cheats have been toggled on at all during a game.

## No Printing
No printing refers to setting the Dvar `con_gameMsgWindow0MsgTime` to `0`, this removes any on screen messages such as god mode toggle states.

> [!TIP]
> This is only detectable via [Plutonium](/pages/Definitions.md#plutonium).

> [!WARNING]
> This makes it impossible to know if someone is using God Mode or other commnads that show up.

## Modification of Community Patches
The community has created patches that have legitimate use cases such as automatic timers, however there are recompiled versions of them floating around that contain ways to cheat, such as increased box luck on survival maps.

> [!TIP]
> This is only detectable via [Plutonium](/pages/Definitions.md#plutonium).

> [!WARNING]
> Unofficial/modified versions of community patches can include more than just what the base patch has, such as modified luck on many aspects of the game.

## Custom Patches/Scripts
A player can create their own scripts and put them in the scripts folder in order to modify how the base game works.

> [!TIP]
> This is only detectable via [Plutonium](/pages/Definitions.md#plutonium).

## Dvar/Command Writing
This refers to the use of external programs to write to the command buffer to either set a certain Dvar to a custom value or run a certain command.

> [!TIP]
> This is only detectable via [Plutonium](/pages/Definitions.md#plutonium).

> [!CAUTION]
> The god mode state can be activated via a script.
> 
> The only way to detect this is via an external program checking the game's memory.

## Custom Game Executables
The game executable itself can be modified to gain an advantage.

> [!TIP]
> This is only detectable via [Plutonium](/pages/Definitions.md#plutonium).

> [!CAUTION]
> This can lead to a multitude of changes that are not possible via a patch.

## Extra Files in Zone Folder
Any extra files in the zone folder and its subdirectories are a threat to integrity, as the game can be told to load them by third party tools.

> [!TIP]
> This is only detectable via [Plutonium](/pages/Definitions.md#plutonium).

> [!CAUTION]
> An extra file can be any file type, it does not have to be a fastfile, even something as small as a PNG file can be a threat because there are ways of hiding extra data in completely normal looking files.

## Console Stealth Patching
Console can have stealth patches via GSC injector mod menus, but modifying the script to not be a mod menu but something that would provide an advantage, such as a better setup.

> [!CAUTION]
> This is impossible to detect, as console can not have reliable anti-cheating measures.

## Manipulating the Drop Cycle with Cheat Engine
THe drop cycle is a pre-determined array of drops that can be spawned, but there is a separate variable called `zombie_powerup_index` which you can use to find where you are at in the cycle, and also set whatever drop you want, assuming you know most of your drop cycle.

> [!TIP]
> This is only detectable via [Plutonium](/pages/Definitions.md#plutonium).

## Manipulating the Box Cycle with Cheat Engine
Much like the drop cycle, there is an index that you can set and it will set the next box location it moves to.

> [!TIP]
> This is only detectable via [Plutonium](/pages/Definitions.md#plutonium).

## Manipulating Special Rounds with Cheat Engine
Special rounds can also be changed with Cheat Engine, like the drop and box cycle indexes.

> [!TIP]
> This is only detectable via [Plutonium](/pages/Definitions.md#plutonium).

## [Next Page: Black Ops III](/pages/Black-Ops-III.md)