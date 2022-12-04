Arguments Key:
* `<required>` - you must specify this argument
* `[optional]` - you don't need to specify this argument

# AntiGhost

### Commands
| Command | Permission | Key |                   Description                   |
|:-------:|:----------:|-----|:-----------------------------------------------:|
| `ghost` |            | G   | Requests 4 block cube radius update from server |

# Default Options
CurseForge: [curseforge.com/default-options](https://www.curseforge.com/minecraft/mc-mods/default-options)

### Usage
1. Configure options, keybinds and server list
1. Join a world and run `/defaultoptions saveAll`
1. Do not include options.txt and servers.dat in the modpack root
1. Fresh installations will now start with default options

### Commands
| Command                      | Permission | Description                                     |
|------------------------------|------------|-------------------------------------------------|
| `defaultoptions saveOptions` |            |                                                 |
| `defaultoptions saveAll`     |            | Save current options to `config/defaultoptions` |

# Dynamp

# Chunky
Docs: [github.com/Chunky/wiki](https://github.com/pop4959/Chunky/wiki/Commands)

### Commands
| Command                                                    | Permission                   | Description                                           |
|------------------------------------------------------------|------------------------------|-------------------------------------------------------|
| `chunky start [world] [shape] [<x> <z>] [radius] [radius]` | `chunky.command.start`       | Start a new chunk generation task                     |
| `chunky pause [world]`                                     | `chunky.command.pause`       | Pause current tasks and save progress                 |
| `chunky continue [world]`                                  | `chunky.command.continue`    | Continues pre-generation for all worlds               |
| `chunky cancel [world]`                                    | `chunky.command.cancel`      | Stop and delete current or saved tasks                |
| `chunky world [world]`                                     | `chunky.command.world`       | Sets the target world                                 |
| `chunky shape [shape]`                                     | `chunky.command.shape`       | Set the shape to generate                             |
| `chunky center [<x> <z>]`                                  | `chunky.command.center`      | Set the center block location                         |
| `chunky radius  [radius]`                                  | `chunky.command.radius`      | Set the radius (or radii)                             |
| `chunky worldborder`                                       | `chunky.command.worldborder` | Set the center and radius to match the world border   |
| `chunky spawn`                                             | `chunky.command.spawn`       | Set the center to the default vanilla spawn point     |
| `chunky corners <x1> <z1> <x2> <z2>`                       | `chunky.command.corners`     | Set the center and radius automatically               |
| `chunky pattern`                                           | `chunky.command.pattern`     | Set the generation pattern                            |
| `chunky selection`                                         | `chunky.command.selection`   | Display the current selection                         |
| `chunky silent`                                            | `chunky.command.silent`      | Toggle displaying update messages from tasks          |
| `chunky quiet <interval>`                                  | `chunky.command.quiet`       | Set the quiet interval for update messages from tasks |
| `chunky progress`                                          | `chunky.command.progress`    | Display pre-generation progress in-game for all tasks |
| `chunky reload`                                            | `chunky.command.reload`      | Reload the configuration or tasks                     |
| `chunky trim [world] [shape] [<x> <z>] [radius] [radius]`  | `chunky.command.trim`        | Delete chunks outside the selection                      |

# Chunky Border
Docs: [github.com/ChunkyBorder/wiki](https://github.com/pop4959/ChunkyBorder/wiki/Commands)

### Commands
| Command                         | Permission              | Description                         |
|:--------------------------------|:------------------------|:------------------------------------|
| `chunky border add [world]`     | `chunky.command.border` | Create a world border               |
| `chunky border remove`          | `chunky.command.border` | Remove a world border               |
| `chunky border wrap [type]`     | `chunky.command.border` | Set the world border wrap type      |
| `chunky border list`            | `chunky.command.border` | List active world borders           |
| `chunky border load [world]`    | `chunky.command.border` | Load the world border in a world    |
| `chunky border bypass [player]` | `chunky.command.border` | Temporarily bypass the world border |

# Luck Perms
Docs: [luckperms.net/wiki](https://luckperms.net/wiki/Home)


### General Commands
General commands used to operate LuckPerms functions.

| Command                                             | Permission | Description |
| --------------------------------------------------- | ---------- | ----------- |
| `lp sync`                                           |            |             |
| `lp info`                                           |            |             |
| `lp editor`                                         |            |             |
| `lp verbose <on | record | off | upload > [filter]` |            |             |
| `lp tree [scope] [player]`                          |            |             |
| `lp search [comparison] <permission>`               |            |             |
| `lp networksync`                                    |            |             |
| `lp import <file | code --upload> [--replace]`      |            |             |
| `lp export <file> [--upload]`                       |            |             |
| `lp reloadconfig`                                   |            |             |
| `lp bulkupdate`                                     |            |             |
| `lp translations`                                   |            |             |
| `lp creategroup <group> [weight] [displayname]`     |            |             |
| `lp deletegroup <group>`                            |            |             |
| `lp listgroups`                                     |            |             |
| `lp createtrack <track>`                            |            |             |
| `lp deletetrack <track>`                            |            |             |
| `lp listtracks`                                     |            |             |

### User Commands
Commands used to view or modify a specific user.  
Formed of `lp user <user> ...` - where `<user>` is the username or uuid of the user being queried / modified.  

| Command                                       | Permission | Description |
| --------------------------------------------- | ---------- | ----------- |
| `lp user <user> info`                         |            |             |
| `lp user <user> permission`                   |            |             |
| `lp user <user> parent`                       |            |             |
| `lp user <user> meta`                         |            |             |
| `lp user <user> editor`                       |            |             |
| `lp user <user> promote <track> [context...]` |            |             |
| `lp user <user> demote <track> [context...]`  |            |             |
| `lp user <user> showtracks`                   |            |             |
| `lp user <user> clear [context...]`           |            |             |
| `lp user <user> clone <user>`                 |            |             |

### Group Commands
Commands used to view or modify a specific group.  
Formed of `lp group <group> ...` - where `<group>` is the name of the group being queried / modified.  

| Command                                  | Permission | Description |
| ---------------------------------------- | ---------- | ----------- |
| `lp group <group> info`                  |            |             |
| `lp group <group> permission`            |            |             |
| `lp group <group> parent`                |            |             |
| `lp group <group> meta`                  |            |             |
| `lp group <group> editor`                |            |             |
| `lp group <group> listmembers [page]`    |            |             |
| `lp group <group> setweight <weight>`    |            |             |
| `lp group <group> setdisplayname <name>` |            |             |
| `lp group <group> showtracks`            |            |             |
| `lp group <group> clear [context...]`    |            |             |
| `lp group <group> rename <new name>`     |            |             |
| `lp group <group> clone <name of clone>` |            |             |

### Permission Commands
Commands used to view or modify the permissions data of a specific user or group.  
Formed of either `lp user <user> permission ...` or `lp group <group> permission ...`.  

| Command                                                                    | Permission | Description |
| -------------------------------------------------------------------------- | ---------- | ----------- |
| `info`                                                                     |            |             |
| `set <node> <true/false> [context...]`                                     |            |             |
| `unset <node> [context...]`                                                |            |             |
| `settemp <node> <true/false> <duration> [temporary modifier] [context...]` |            |             |
| `unsettemp <node> [duration] [context...]`                                 |            |             |
| `check <node>`                                                             |            |             |
| `clear [context...]`                                                       |            |             |

### Parent Commands
Commands used to view or modify the inheritance properties (parents) of a specific user or group.  
Formed of either `lp user <user> parent ...` or `lp group <group> parent ...`.  

| Command                                                        | Permission | Description |
| -------------------------------------------------------------- | ---------- | ----------- |
| `info`                                                         |            |             |
| `set <group> [context...]`                                     |            |             |
| `add <group> [context...]`                                     |            |             |
| `remove <group> [context...]`                                  |            |             |
| `settrack <track> <group> [context...]`                        |            |             |
| `addtemp <group> <duration> [temporary modifier] [context...]` |            |             |
| `removetemp <group> [duration] [context...]`                   |            |             |
| `clear [context...]`                                           |            |             |
| `cleartrack <track> [context...]`                              |            |             |
| `switchprimarygroup <group>`                                   |            |             |

### Meta Commands
Commands used to view or modify the metadata of a specific user or group.  
Formed of either `lp user <user> meta ...` or `lp group <group> meta ...`.  

| Command                                                                          | Permission | Description |
| -------------------------------------------------------------------------------- | ---------- | ----------- |
| `info`                                                                           |            |             |
| `set <key> <value> [context...]`                                                 |            |             |
| `unset <key> [context...]`                                                       |            |             |
| `settemp <key> <value> <duration> [temporary modifier] [context...]`             |            |             |
| `unsettemp <key> [context...]`                                                   |            |             |
| `addprefix <priority> <prefix> [context...]`                                     |            |             |
| `addsuffix <priority> <suffix> [context...]`                                     |            |             |
| `setprefix [priority] <prefix> [context...]`                                     |            |             |
| `setsuffix [priority] <suffix> [context...]`                                     |            |             |
| `removeprefix <priority> [prefix] [context...]`                                  |            |             |
| `removesuffix <priority> [suffix] [context...]`                                  |            |             |
| `addtempprefix <priority> <prefix> <duration> [temporary modifier] [context...]` |            |             |
| `addtempsuffix <priority> <suffix> <duration> [temporary modifier] [context...]` |            |             |
| `settempprefix [priority] <prefix> <duration> [temporary modifier] [context...]` |            |             |
| `settempsuffix [priority] <suffix> <duration> [temporary modifier] [context...]` |            |             |
| `removetempprefix <priority> [prefix] [context...]`                              |            |             |
| `removetempsuffix <priority> [suffix] [context...]`                              |            |             |
| `clear [context...]`                                                             |            |             |

### Track Commands
Commands used to view or modify a specific track.  

| Command                                      | Permission | Description |
| -------------------------------------------- | ---------- | ----------- |
| `lp track <track> info`                      |            |             |
| `lp track <track> editor`                    |            |             |
| `lp track <track> append <group>`            |            |             |
| `lp track <track> insert <group> <position>` |            |             |
| `lp track <track> remove <group>`            |            |             |
| `lp track <track> clear`                     |            |             |
| `lp track <track> rename <new name>`         |            |             |
| `lp track <track> clone <name of clone>`     |            |             |

### Log Commands
Commands used to view the action log.  

| Command                              | Permission | Description |
| ------------------------------------ | ---------- | ----------- |
| `lp log recent [user] [page]`        |            |             |
| `lp log search <query> [page]`       |            |             |
| `lp log notify [on|off]`             |            |             |
| `lp log userhistory <user> [page]`   |            |             |
| `lp log grouphistory <group> [page]` |            |             |
| `lp log trackhistory <track> [page]` |            |             |

# Simple Voice Chat
Docs: [modrepo.de/voicechat/wiki](https://modrepo.de/minecraft/voicechat/wiki/)  
Config: `config/voicechat/*`  

### Setup
* Open port `24454/UDP` (can be changed in config)

### Commands
| Command                     | Permission         | Description                                 |
|:----------------------------|:-------------------|:--------------------------------------------|
| `voicechat help`            |                    | Shows all possible commands                 |
| `voicechat test [player]`   | `voicechat.admin`  | Tests the voice chat connection of a player |
| `voicechat invite [player]` |                    | Invites the player to your group            |
| `voicechat join [group]`    | `voicechat.groups` | Connects you to the group                   |
| `voicechat leave`           |                    | Disconnects you from your group             |
|                             | `voicechat.listen` |                                             |
|                             | `voicechat.speak`  |                                             |

# You're in Grave Danger
Docs: [github.com/Youre-in-grave-danger/wiki](https://github.com/B1n-ry/Youre-in-grave-danger/wiki)  
Config: `config/yigd.toml`

### Commands
| Command             | Permission               | Description         |
|---------------------|--------------------------|---------------------|
| `yigd moderate`     | `yigd.command.moderate`  |                     |
| `yigd rob [user]`   | `yigd.command.rob`       |                     |
| `yigd restore`      | `yigd.command.restore`   |                     |
| `yigd grave [user]` | `yigd.command.view`      |                     |
| `yigd clear [user]` | `yigd.command.clear`     |                     |
| `yigd whitelist`    | `yigd.command.whitelist` |                     |
|                     | `yigd.command.delete`    | Delete grave in GUI |