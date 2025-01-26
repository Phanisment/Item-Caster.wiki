# Item Caster Plugin Documentation
This wiki explains how the Item Caster plugin works, including its mechanics, conditions, and NBT structure used in the plugin.

For tutorial configuration, visit the [Configuration Guide](https://github.com/Phanisment/Item-Caster/wiki/Configuration).

## Command
Command Aliases for `/itemcaster`:
- `itemcast`
- `icaster`
- `itemc`
- `icast`
- `ic`

> [!NOTE] 
> If argument has this 2 character:
> - `<>`: This argument is required and not allowed to empty.
> - `[]`: This argument is optional and allowed to empty.

`/ic reload`
- For Reloading the configuration.

`/ic get <item> [amount]`
- Getting Custom Item to the player.

`/ic give <player> <item> [amount]`
- Give Custom item to the player.

`/ic test <skill> <activator> [-c <numbr>] [-p <number>] [-v <key>:<value>]`
- Give test item that have flag like `-c`, `-p`, and `-v`. for testing the skill with item.

`/ic hand <set/remove/removeAll> [skill] [activator]`
- Cast Mythicmobs skill without item.

For aliass argument, will not showing on the tab completion.
- `/ic reload`: `/ic r`
- `/ic get`: `/ic g`
- `/ic test`: `/ic t`
- `/ic hand`: `/ic h`

## Permissions
`itemcaster.admin`
- Only for detect if player is admin or not.