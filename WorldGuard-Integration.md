As of version 0.0.8, if [WorldGuard](https://dev.bukkit.org/projects/worldguard) is found, a new flag `chunk-claim` is added. By default, new regions will have this set to `ALLOW` (This can be changed **[[in the config|Configuration File#worldguard-integration]]**).

To disable claiming of chunks within/touching the region, set `chunk-claim` to `DENY`: `/rg flag <REGION-NAME> chunk-claim DENY`