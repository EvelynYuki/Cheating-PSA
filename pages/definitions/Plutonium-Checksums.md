# Definitions - Plutonium Checksums

On the latest version of Plutonium, the following features have been added:

- `flashScriptHashes` command, once set to `1` at the start of the game, the client will flash unique checksums of each new/edited GSC script loaded. When this is set to `2` it will flash every script loaded instead of what is different.

- `cg_flashScriptHashes` dvar, achieves the same thing as the command mentioned above, but will automatically flash at the start of the game.

- `cg_drawChecksums` dvar, once set to `1` this will draw the checksums of your current game on the top right, this takes everything loaded into account when calculated, these checksums are also specific to the files loaded, and will change upon different patches/scripts being loaded.

These two features are specifically important in verifying that games are using the right fastfiles or community patches.
# [Next Page: World at War - Obvious Cheating](../waw/Obvious-Cheating.md)