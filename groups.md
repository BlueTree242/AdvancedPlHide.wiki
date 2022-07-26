# How does groups work?

A group contains a list of tabcomplete, either blacklsit or whitelist. Blacklist means remove some commands, Whitelist Means only show the ones listed. A player can be in whitelist using permission `plhide.whitelist-mode`. 

## Command Tab Completer
(for example /warp /gamemode etc)
- Blacklist (default) Removes the commands in the config
- Whitelist (`plhide.whitelist-mode`) Normally removes all all commands EXCEPT the ones in config.

## Sub-Command Tab Completer
(for example /warp /gamemode etc)
- Blacklist (default) Removes the commands in the config (does not work if you only listed the command alone in the config, you need `commandname *`
- Whitelist (`plhide.whitelist-mode`) Shows only the commands in config. **Doesn't do anything if you did not mention the command in the config, try adding something like `commandname ~` to remove every subarg (subcommand)**

# Give group to player

If the player has permission `plhide.group.<group_name>` they have the group

# Group Merging

The Groups that the player have are all combined into 1 group when applying. This means that if they have both mod and admin, admin and mod tabcomplete will apply on them

So simply just give every group it's respective group permission, plugin will combine the permissions it finds

# Default Group

The default group is applied to player with no groups found, you should give it's permission to default group in your permissions manager and other groups that inherit default have their corresponding permissions, and groups player has permission to will be merged into one

# Adding all commands from a plugin
## Only on Spigot 
Add `from:<PluginName-case-sensitive>`