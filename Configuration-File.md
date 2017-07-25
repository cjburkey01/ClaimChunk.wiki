The configuration file for ClaimChunk is really quite simple, but if you need a better explanation, look no further.

## Title Settings
`useTitlesInsteadOfChat`
* Default: `true`
* Whether or not to use the title api. Messages will rarely be shown in chat if this is true.

`titleFadeInTime`
* Default: `20`
* The time (in ticks) during which the titles (if enabled) will fade in.

`titleStayTime`
* Default: `140`
* The time (in ticks) during which the titles (if enabled) will remain on the screen.

`titleFadeOutTime`
* Default: `20`
* The time (in ticks) during which the titles (if enabled) will fade out.

## Color Settings
These colors apply to the messages whether or not `useTitlesInsteadOfChat` is enabled.

`errorColor`
* Default: `RED`
* The color for error messages to appear.

`successColor`
* Default: `GREEN`
* The color for a success message to be shown.

`infoColor`
* Default: `DARK_GREEN`
* The color for an unimportant message to be shown.

## Chunk Settings

`blockInteractionInOtherPlayersChunks`
* Default: `true`
* If enabled, players cannot interact with blocks in chunks where they have not been given access by the owner.

## Economy

`enableEconomy`
* Default: `true`
* Whether or not to use the built in economy system. If enabled, Vault and a Vault-supported economy plugin will be required.

`claimPrice`
* Default: 100.0
* The price to claim a chunk.

`unclaimReward`
* Default: 0.0
* The refund for unclaiming a chunk.

## Dynmap

`useDynmap`
* Default: `true`
* Whether or not to use the build in Dynmap implementation. If true and Dynmap is not found, the console will remind you to install Dynmap, but the plugin will function normally.

## Messages

All the following configuration options allow you to change the messages displayed by the plugin, and should be self-explanatory.