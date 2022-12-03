# AntiGhost

### Commands
| Command | Permission | Key |                   Description                   |
|:-------:|:----------:|-----|:-----------------------------------------------:|
| `ghost` |            | G   | Requests 4 block cube radius update from server |

# Default Options
CurseForge: [default-options](https://www.curseforge.com/minecraft/mc-mods/default-options)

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
Docs: [Chunky/wiki/Commands](https://github.com/pop4959/Chunky/wiki/Commands)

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
Docs: [ChunkyBorder/wiki/Commands](https://github.com/pop4959/ChunkyBorder/wiki/Commands)

### Commands
| Command                         | Permission              | Description                         |
|:--------------------------------|:------------------------|:------------------------------------|
| `chunky border add [world]`     | `chunky.command.border` | Create a world border               |
| `chunky border remove`          | `chunky.command.border` | Remove a world border               |
| `chunky border wrap [type]`     | `chunky.command.border` | Set the world border wrap type      |
| `chunky border list`            | `chunky.command.border` | List active world borders           |
| `chunky border load [world]`    | `chunky.command.border` | Load the world border in a world    |
| `chunky border bypass [player]` | `chunky.command.border` | Temporarily bypass the world border |

# Simple Voice Chat
Docs: [voicechat/wiki](https://modrepo.de/minecraft/voicechat/wiki/)  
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
Docs: [B1n-ry/Youre-in-grave-danger/wiki](https://github.com/B1n-ry/Youre-in-grave-danger/wiki)  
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