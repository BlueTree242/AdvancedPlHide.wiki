# * Operator
This Operator is for simply everything, it only works for subargs, which means `* help` will not do anything, but `warp *` will work, This is what it does:

Sub Blacklist Mode: All sub-args will be hidden from user
Sub Whitelist Mode: All sub-args will be visible to user

# ~ Operator

This Operator simply reverts whitelist and blacklist, **ONLY WORKS IF MODE IS ALREADY WHITELIST**, so instead of showing the other commands it will hide them, and show any others. Example:

```yaml
tabcomplete:
  - warp ~
  - warp shop
  - warp crates
```

(as soon as whitelist mode is on) user can see `/warp`, but cannot see `/warp admin`, but also can see `/warp shop` and `/warp crates`

# from: Operator

**Currently Only works on spigot**. Used to define all commands for a plugin, for example `from:WorldEdit`