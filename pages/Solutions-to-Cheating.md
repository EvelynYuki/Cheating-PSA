# The Solutions to Cheating in Zombies
With all of this information taken into account, I have come up with some solutions that are basically perfect.

## Preventing Splicing
This is probably one of the longest standing cheating issues in zombies.

There are multiple solutions to this problem, however one will be better than the other:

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

<details>
  <summary>Click to view.</summary>

Right now, this game is waiting for Plutonium to add the checksum features to T4. Once that is done then community patch can be created to force the checksums.

</details>

## Black Ops

<details>
  <summary>Click to view.</summary>
  
Requiring Plutonium is going to be the only way to verify games for reasons explained below.

As of [r4811](https://plutonium.pw/docs/changelog/#r4811---t5-refactor), Plutonium for BO1 has been redone, and all issues that made the client not legit for runs in the past have been fixed.

The following things have also been added:

- `cg_flashScriptHashes` command, will list off every new/edited GSC script and its CRC32 checksum.
- Cheat state, will flag if certain dvars or commands are used.
	- In the pause menu and the scoreboard menu, an indicator will appear if `sv_cheats` is ever enabled during a game.

#### What players need to do

- Put these two lines in the console:
  - `cg_flashScriptHashes 1`
  - `cg_drawIdentifier 1`

- At the end of your game, show the scoreboard at least once. If your game ends to a game over, then let the final scoreboard show up.

</details>

## Black Ops II
<details>
  <summary>Click to view.</summary>

- Use the latest version of Plutonium, it has the feature for checksums which is important.
- Have `cg_drawIdentifier 1` set at all times (unless the patch you use forces this on), do not cover the top right of the game or any part of the identifier at all.
- Ideally, use a patch that forces the flashing of the patch checksums or toggling of `cg_drawChecksums`.
- Any patches that are unknown should be an instant game dismissal, as any unknown patch can do anything, so only use patches that are trusted.

</details>

## Black Ops III

<details>
  <summary>Click to view.</summary>

- Use [BOIII Community](https://gitlab.com/BOIII-Community/BOIII-Community), it prevents splicing and unwanted patching via the top left text.
- Do not cover the top left of the game at any point, the entire game id must be visible at all times.

Something that may come in the future to BOIII Community:
- Prevent memory writing/reading, but allow verified programs like [LiveSplit](https://livesplit.org/) to read from memory.

</details>

# What does the community do with this info?
The ways to verify world records have been laid out, now its just up to the communities of each game to the necessary steps to make the solutions a reality, or even improve off of them.