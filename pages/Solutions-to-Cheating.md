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
  
Requiring Plutonium is going to be the only good way to verify games for reasons explained below.

As of [r4811](https://plutonium.pw/docs/changelog/#r4811---t5-refactor), Plutonium for BO1 has been redone, and all issues that made the client not legit for runs in the past have been fixed.

The following things have also been added:

- `cg_drawChecksums` command, this will take all of the files loaded by the game and create unique hashes based on that information, this can verify if a player is patching at all, running a mod through the client, or running verified patches too, for example animated camo patches.
- Dvar/Command protection is in place now for everything that is listed here, they now require `sv_cheats` to be enabled in order to be used, and is reset once that command is toggled off.
	- In the pause menu and the scoreboard menu, an indicator will appear if `sv_cheats` is ever enabled during a game. 

#### What players need to do

- Display the checksums at the start of each game at the very least. You can do this by setting a toggle bind for checksums in your Plutonium config at `%LocalAppData%\Plutonium\storage\t5\players\config.cfg`.
  - Bind: `bind KEY "toggle cg_drawChecksums 0 1"`

- At the end of your game, show the scoreboard at least once. If your game ends to a game over, then let the final scoreboard show up.

- Have `cg_drawIdentifier 1` set at all times, do not cover the top right of the game or any part of the identifier at all.

- Set the `cg_debugInfoCornerOffset` dvar to `0 20` so that the identifier is not covered by the checksums, fps, etc.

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

- Use [BOIII Community](https://gitlab.com/boiii-community/BOIII-Community), it prevents splicing as it has unique game ids on the screen at all times.
- Do not cover the top left of the game at any point, the entire game id must be visible at all times.

Something that may come in the future to BOIII Community:
- Game checksums like Plutonium currently has.
- Stop abuse of Dvars/Commands, only allow certain ones that are harmless
- Check the game executable for modification
- Prevent GSC injection
- Prevent memory writing/reading, but allow verified programs like [LiveSplit](https://livesplit.org/) to read from memory.

</details>

# What does the community do with this info?
The ways to verify world records have been laid out, now its just up to the communities of each game to the necessary steps to make the solutions a reality, or even improve off of them.