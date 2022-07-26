# How does groups work?

A group contains a list of tabcomplete, either blacklsit or whitelist. Blacklist means remove some commands, Whitelist Means only show the ones entered. A player can be in whitelist using permission `plhide.whitelist-mode`. 

## Command Tab Completer
(for example /warp /gamemode etc)
- Blacklist (default) Removes the commands in the config
- Whitelist (`plhide.whitelist-mode`) 
 - Normally removes all all commands EXCEPT the ones in config

## Sub-args TabCompleter
(for example /gamemode creative or /warp shop)
- Blacklist mode (Default) will remove the sub-args in config
- Whitelist mode (`plhide.sub-whitelist-mode`) if you entered the command sub arg in config (for example `gamemode survival`) it will remove all the sub-args (creative, spectator, etc) and keep survival only when you do `/gamemode`, if you didn't mention the command in config it will ignore (all will be shown)

(Currently doesn't support vanilla commands)

# Give group to player

If the player has permission `plhide.group.<group_name>` they have the group

# Group Merging

The Groups that the player have are all combined into 1 group when applying. This means that if they have both mod and admin, admin and mod tabcomplete will apply on them

So simply just give every group it's respective group permission, plugin will combine the permissions it finds

# Default Group

Everyone have the default group, even without permission

# Adding all commands from a plugin
## Only on Spigot 
Add `from:<PluginName-case-sensitive>`