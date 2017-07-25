This plugin was built upon the idea that there should not be any extremely long command chains players would have the misfortune of typing. There are currently only three commands that any player will have to type.

## Usage

`/claimchunk`
* Permission: `claimchunk.claim`
* Default: All players
* Claims the chunk that the executor is currently standing on, but only if it is not already claimed.

`/unclaimchunk`
* Permission: `claimchunk.unclaim`
* Default: All players
* Unclaims the chunk that the executor is currently standing on, but only if they are the owner.

`/accesschunk <player>`
* Permission: `claimchunk.access`
* Default: All players
* Gives `<player>` access to all of the executor's chunks. They still cannot claim over the chunks or unclaim them, but they may interact with the blocks inside the chunks.