# Definitions - Plutonium
Plutonium is a client that improves the security of the game and adds quality of life features, but also adds specific anticheat features for world records in zombies.

On the latest version of Plutonium, the following features exist:

> [!CAUTION]
> It should go without saying that obscuring any of this information is not acceptable.

- `cg_drawIdentifier` dvar, once set to `1` this will display identifying information to prevent splicing.
  - Said information is the following, listed in order as it's seen on the screen, from left to right:
    - Current Unix time
    - Randomly generated value on-game-process-start
    - Randomly generated value on-map-load
    - UUID, generated every map-load/restart
    - Client revision number
    - User ID
    - Session ID's generation time in Unix time
    - Graphic Content and Campaign Difficulty values (r5202+)
  - The dvar `cg_debugInfoCornerOffset` must not be set to less than `0 16` as it will obscure this information.

- `flashScriptHashes` command, once set to `1` at the start of the game, the client will flash unique checksums of each new/edited GSC script loaded. When this is set to `2` it will flash every script loaded instead of what is different.
  - As of Plutonium r5124, this now displays even more information to help prevent injections and memory modification, this is detailed better below.

- `cg_flashScriptHashes` dvar, achieves the same thing as the command mentioned above, but will automatically flash at the start of the game.

- `cg_drawChecksums` dvar, once set to `1` this will draw the checksums of your current game on the top right, this takes everything loaded into account when calculated, these checksums are also specific to the files loaded, and will change upon different patches/scripts being loaded.

- When `sv_cheats` is toggled, the top right of the screen will display `Mod loaded: *` until you change maps completely, it will not remove itself via the `fast_restart` command.
  - This quite literally protects against hundreds of things that were left in the base game, do not ask "what exactly did they do" if someone is called out for that, because its impossible to know, its a simple yes or no answer to if they are using certain cheating methods.
  - Will also show up if a player attempts to do certain things, such as loading a fastfile mid game.

## Game Code Hashes
As of Plutonium r5124, the following information will be displayed at the end of `flashScriptHashes`:

```
pluto (version): 0x00000000
game name: 0x00000000
```

- If a plugin is loaded, the plugin file's hash followed by it's code hash in parentheses will appear first.

- "pluto (version)" is the Plutonium client's code hash, this is specific to the Plutonium version.

- "game name" is the vanilla game's code hash, this will appear as "t4" for WAW, "t5" for BO1, and "t6" for BO2.
  - This may depend on the Plutonium version.

None of these hashes should change mid-game at any point, if it does then something was modified in the sections that did change. What exactly changed is impossible to determine, but it doesn't matter since injecting anything into a game is cheating.

### All of these anticheat features are the best way to verify that world record games are legitimately achieved.

# [Next Page: World at War - Obvious Cheating](../waw/Obvious-Cheating.md)