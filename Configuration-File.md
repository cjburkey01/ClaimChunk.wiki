The configuration file for ClaimChunk is really quite simple, but if you need a better explanation, look no further. The config file may be found in this directory: `<SERVER>/plugins/ClaimChunk/config.yml`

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
* Default: `GOLD`
* The color for an unimportant message to be shown.

## Chunk Settings

`blockInteractionInOtherPlayersChunks`
* Default: `true`
* If enabled, players cannot interact with blocks in chunks where they have not been given access by the owner.

`maxChunksClaimed`
* Default: `50`
* If set to an integer above `0`, that integer will be the limit on chunks a single player may own at one time.

## Economy

`enableEconomy`
* Default: `true`
* Whether or not to use the built in economy system. If enabled, Vault and a Vault-supported economy plugin will be required.

`claimPrice`
* Default: `100.0`
* The price to claim a chunk.

`unclaimReward`
* Default: `10.0`
* The refund for unclaiming a chunk.

`particlesWhenClaiming`
* Default: `true`
* Whether or not to show the chunk border particles when a chunk is claimed. (Only to the claimer)

## Dynmap

`useDynmap`
* Default: `true`
* Whether or not to use the build in Dynmap implementation. If true and Dynmap is not found, the console will remind you to install Dynmap, but the plugin will function normally.

## Messages

All the following configuration options allow you to change the messages displayed by the plugin, and should be self-explanatory.

## Example

This is the example configuration file that is provided by default:

```
useTitlesInsteadOfChat: true
titleFadeInTime: 20
titleStayTime: 140
titleFadeOutTime: 20

errorColor: RED
successColor: GREEN
infoColor: GOLD

blockInteractionInOtherPlayersChunks: true
# Set max to any number less than 1 for infinite chunks.
maxChunksClaimed: 50

useEconomy: true
claimPrice: 100.0
unclaimReward: 10.0
particlesWhenClaiming: true

useDynmap: true

langNoPermToUse: 'You do not have permission to use ClaimChunk.'
langNoPermToClaim: 'You do not have permission to claim chunks.'
langChunkAlreadyOwned: 'This chunk is already claimed.'
langTooManyChunks: 'You own the maximum number of chunks.'
langChunkClaimed: 'Chunk claimed!'
langNotEnoughMoney: 'You do not have enough money.'
langMaxChunks: 'You already own the maximum number of chunks.'

langNoPermToUnclaim: 'You do not have permission to unclaim chunks.'
langChunkAlreadyNotClaimed: 'This chunk is not owned.'
langNotYourChunk: 'You do not own this chunk.'
langChunkUnclaimed: 'Chunk unclaimed!'
langUnlclaimReward: 'You have been refunded %%AMT%%.'

landNoPermToAccess: 'You do not have permission to give access to chunks.'
langAccessHelp: 'Gives <player> access to interact with all blocks in your claimed chunks.'
langHasAccess: '%%PLAYER%% now has access to your chunks.'
langNoLongerHasAccess: '%%PLAYER%% no longer has access to your chunks.'
langPlayerNotFound: 'That player has not joined the server before.'
langNotYourself: 'You already have access to your own chunks.'

langChunkOwner: 'Entering the territory of %%PLAYER%%'
langChunkSelf: 'Entering your territory'
langChunkLeave: 'Entering unclaimed territory.'

langCannotEditThisChunk: 'You cannot edit this chunk.'
```