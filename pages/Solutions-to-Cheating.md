# The Solutions to Cheating in Zombies
With all of this information taken into account, at least one of these things should be done to verify a game.

## Preventing Splicing
<details>
<summary>Click to view.</summary>

This is probably one of the longest standing cheating issues in zombies.

There are two solutions to this problem, however one will be better than the other:

</details>

### Streaming with a Unix Timestamp overlay
<details>
<summary>Click to view.</summary>

In addition to just streaming, whether that is on an alternate account or an unlisted YouTube stream, you should use an overlay of some kind that displays the [Unix Timestamp](https://www.epochconverter.com) so that the community can verify that games are played when they are claimed to have been played.

</details>

### Streaming with an Entity Tracker
<details>
<summary>Click to view.</summary>

Basically the same thing as the previous solution, except with an entity tracker on the screen at all times.

</details>

### Live Game Monitoring
<details>
<summary>Click to view.</summary>

A program that monitors when games start and end, including information like the round number and the map name, etc. That information would then be sent to lets say a public discord server via a webhook, this could work extremely well as you will always know when games are actually played. This would have to be created, but it is an idea that would work nonetheless.

</details>

## World at War
Right now, this game is waiting for Plutonium to add the checksum features to T4, however also needs:

- A patch for checking all of the Commands/Dvars.
- Prevention of game executable modification.

## Black Ops

### Plutonium (Recommended)
<details>
  <summary>Click to view.</summary>
  
As of [r4811](https://plutonium.pw/docs/changelog/#r4811---t5-refactor), Plutonium for BO1 has been redone, and all issues that made the client not legit for runs in the past have been fixed.

You may be asking why would you ever use Plutonium for BO1? Because it quite literally has ways to catch cheating:

- `cg_drawChecksums` command, this will take all of the files loaded by the game and create unique hashes based on that information, this can verify if a player is patching at all, running a mod through the client, or running verified patches too, for example animated camo patches.
- Dvar/Command protection is in place now for everything that is listed here, they now require `sv_cheats` to be enabled in order to be used, and is reset once that command is toggled off.
	- In the pause menu and the scoreboard menu, an indicator will appear if `sv_cheats` is ever enabled during a game. 

#### What you as a player need to do

All you have to do is have `cg_drawChecksums` set to `1` at the start of your run once, making sure the text is readable. I would suggest you have it enabled until you get a game going, then toggle it off once you have a run.

Toggle bind: `bind KEY "toggle cg_drawChecksums 0 1"`

Config path: `%LocalAppData%\Plutonium\storage\t5\players\config.cfg`

Finally, at the end of your game, simply show the scoreboard once. If your game ends to a game over, then let the final scoreboard show up.

Do not cover the top right of the game at any point.
</details>

### Steam/BGamer - Showing Files

<details>
<summary>Click to view.</summary>

This is not perfect, but is still worth doing because partial verification is better than no verification at all.

- Showing that you launch the game from `BlackOps.exe` to prevent any runtime injections.
  - Do NOT launch from the BGamer Launcher or any third party launcher, ensure you start from the game executable.
    - If using BGamer, simply start hostmode and then open the game executable.
    - The reason for this is the fact that there are BGamer launchers (and other various launcher scripts) that force the game to load custom fastfiles, which again can do anything.
- Showing the the entire `zone` folder and all of its subdirectories.
  - Make sure any extra files are removed from these folders, as the extra files are deemed as stealth patches, including `frontend_patch.ff` from Game Mod.
  - Custom files were already voted on and are not allowed.
- Showing that hidden files are enabled.
  - This proves that you do not have any extra files, especially in the zone folder and its subdirectories.

Simply watching the gameplay will not cut it, as someone can just drop in a patch to make a certain aspect of the game only slightly easier, so much so that it would go unnoticed by even the top players.

</details>

### The Bare Minimum
<details>
<summary>Click to view.</summary>

In the event that people are against the above solutions for whatever invalid reason:

- Show the intro cutscene of the game that plays before getting to the main menu, as well as the raw session to go along with it.
- Ensure the top right of your game and all HUD elements such as ammo counters are always visible.

It should be known that doing this only proves that you are not using Game Mod and not loading a mod with it, it does not prove anything else.

</details>

## Black Ops II
Existing solution would be to:
- Use the latest version of Plutonium, it has the feature for checksums which is important.
- Use a patch that forces the flashing of the patch checksums or toggling of `cg_drawChecksums`.
- Any patches that are unknown should be an instant game dismissal, as any unknown patch can do anything (as an example, survival map trade luck patches are out there, so this is important), so only use the patch that is trusted.

Things that need to be created/done:
- A patch for checking all of the Commands/Dvars.
- Prevention of game executable modification.

## Black Ops III
A custom [BOIII](https://github.com/Ezz-lol/boiii-free) client would be the best approach, with the following checks in place:

- Verified mod hashing, or their checksums flashing on the screen on certain rounds
- Stop abuse of Dvars/Commands, only allow certain ones that are harmless
- Prevent all zone folder modification
  - Monitoring all file changes
  - Checking for extra zone files of any kind, does not matter
- Check the game executable for modification
- Prevent GSC injection
- Prevent memory writing/reading, but allow verified programs like [LiveSplit](https://livesplit.org/) to read from memory.

# What does the community do with this info?
The ways to verify world records have been laid out, now its just up to the communities of each game to the necessary steps to make the solutions a reality, or even improve off of them.