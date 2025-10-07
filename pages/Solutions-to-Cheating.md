# Solutions to Cheating
With all of this information taken into account, there is the solution for each game.

## Preventing Splicing
This is probably one of the longest standing cheating issues in zombies.

The bare minimum is to use a client that contains identifying information about the current game being played, at the minimum it should display the following on screen:

- Current map-load unix timestamp - refreshes every map-load/restart
- Random unique ID - refreshes every map-load/restart
- Current unix timestamp - constantly updating

The following clients have these (and potentially more):
- [Plutonium (WAW, BO1 & BO2)](https://plutonium.pw)
- [BOIII Community (BO3)](https://gitlab.com/boiii-community/BOIII-Community)

## World at War - Black Ops - Black Ops II

<details>
  <summary>Click to view.</summary>

Requiring Plutonium is the only way to verify these games because the anticheat measures are a client-specific feature.

The following things must be done:

- Ensure `cg_flashScriptHashes 1` is set, this is a one time thing and will not change unless you lose your config.
- Ensure `cg_drawIdentifier 1` is set, as this prevents splicing, this is a one time thing and will not change unless you lose your config.
- Run the `flashScriptHashes 1` command at the end of your game if you do not game over, this is to prevent deeper modification of the game.
- At the end of your game, show the scoreboard at least once. If your game ends to a game over, then let the final scoreboard show up.

If the top right displays `Mod loaded` text with a `*` symbol at the end, that game is not legit because that symbol is the "cheat state" which catches a lot more than just splicing and patching, quite literally hundreds of commands.

</details>

## Black Ops III

<details>
  <summary>Click to view.</summary>

- Use [BOIII Community](https://gitlab.com/BOIII-Community/BOIII-Community) c1.1.5+, it prevents splicing and unwanted patching via the top left text.
- Do not cover the top left of the game at any point, the entire game id must be visible at all times.

</details>