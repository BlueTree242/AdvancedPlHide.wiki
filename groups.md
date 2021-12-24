# How does groups work?

A group contains a list of tabcomplete, either blacklsit or whitelist. Blacklist means remove some commands, Whitelist Means only show the ones entered. A player can be in whitelist using permission `plhide.whitelist-mode`. 

# Give group to player

If the player has permission `plhide.group.<group_name>` they have the group

# Group Merging

The Groups that the player have are all combined into 1 group when applying. This means that if they have both mod and admin, admin and mod tabcomplete will apply on them

# Default Group

Everyone have the default group, even without permission

# Adding all commands from a plugin
## Only on Spigot 
Add `from:<PluginName-case-sensitive>`