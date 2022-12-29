Arguments Key:
* `<required>` - you must specify this argument
* `[optional]` - you don't need to specify this argument

# AntiGhost

## Commands
| Command | Key |                   Description                   |
| :-----: | :-- | :---------------------------------------------: |
| `ghost` | G   | Requests 4 block cube radius update from server |

# Chunky
Docs: [github.com/Chunky/wiki](https://github.com/pop4959/Chunky/wiki/Commands)

## Commands
| Command                                                    | Permission                   | Description                                           |
| :--------------------------------------------------------- | :--------------------------- | :---------------------------------------------------- |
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
| `chunky trim [world] [shape] [<x> <z>] [radius] [radius]`  | `chunky.command.trim`        | Delete chunks outside the selection                   |

# Chunky Border
Docs: [github.com/ChunkyBorder/wiki](https://github.com/pop4959/ChunkyBorder/wiki/Commands)

## Commands
| Command                         | Permission              | Description                         |
| :------------------------------ | :---------------------- | :---------------------------------- |
| `chunky border add [world]`     | `chunky.command.border` | Create a world border               |
| `chunky border remove`          | `chunky.command.border` | Remove a world border               |
| `chunky border wrap [type]`     | `chunky.command.border` | Set the world border wrap type      |
| `chunky border list`            | `chunky.command.border` | List active world borders           |
| `chunky border load [world]`    | `chunky.command.border` | Load the world border in a world    |
| `chunky border bypass [player]` | `chunky.command.border` | Temporarily bypass the world border |

# Connectivity
Docs: [curseforge.com/connectivity](https://www.curseforge.com/minecraft/mc-mods/connectivity)

## Commands
| Command                               | Permission | Description                          |
| :------------------------------------ | :--------- | :----------------------------------- |
| `connectivity packetsClient`          |            | Show outgoing traffic (client)       |
| `connectivity packetsPlayer [player]` |            | Traffic for specific player (server) |
| `connectivity packetsAllPlayers`      |            | Traffic of all players (server)      |
| `connectivity packetsSummary`         |            | Total traffic (server)               |

# Default Options
CurseForge: [curseforge.com/default-options](https://www.curseforge.com/minecraft/mc-mods/default-options)

## Usage
1. Configure options, keybinds and server list
1. Join a world and run `/defaultoptions saveAll`
1. Do not include options.txt and servers.dat in the modpack root
1. Fresh installations will now start with default options

## Commands
| Command                      | Description                                     |
| :--------------------------- | :---------------------------------------------- |
| `defaultoptions saveOptions` |                                                 |
| `defaultoptions saveAll`     | Save current options to `config/defaultoptions` |

# Dynamp
Docs: [github.com/dynmap/wiki](https://github.com/webbukkit/dynmap/wiki/Commands)

## Commands
###  Hiding Players
| Command                | Description                                  |
| :--------------------- | :------------------------------------------- |
| `/dynmap hide`         | Hides the player from the map.               |
| `/dynmap hide thedude` | Hides the player _thedude_ from the map.     |
| `/dynmap show`         | Shows the player on the map again.           |
| `/dynmap show thedude` | Shows the player _thedude_ on the map again. |

###  Rendering
| Command                                   | Description                                                                                                                                          |
| :---------------------------------------- | :--------------------------------------------------------------------------------------------------------------------------------------------------- |
| `/dynmap render`                          | renders one tile of the map where you are standing.                                                                                                  |
| `/dynmap fullrender`                      | Attempts to render all maps of the entire world from your location (or from the center of that world, if issued from the server console).            |
| `/dynmap fullrender world`                | Attempts to render all maps of the world named `world` from the center of that world.                                                                |
| `/dynmap fullrender world|surface`        | Attempts to render the map named `surface` for the world named `world` from the center of that world.                                                |
| `/dynmap fullrender resume <world>`       | Resume render of all maps for world <world>. Skip already rendered tiles.                                                                            |
| `/dynmap fullrender resume <world>:<map>` | Resume render of map <map> of world <world>. Skip already rendered tiles.                                                                            |
| `/dynmap radiusrender radius`             | attempts to render at least a `radius` block area, centered on your current location.                                                                |
| `/dynmap radiusrender radius mapname`     | attempts to render at least a `radius` block area, centered on your current location of map 'mapname'                                                |
| `/dynmap radiusrender world x z radius`   | attempts to render at least a `radius` block area, centered on 'x,64,z' on world 'world'.                                                            |
| `/dynmap updaterender`                    | attempts to render tiles needing updating, starting at current location, for all maps.  Stops at edge of map and at tiles that don't need updating.  |
| `/dynmap updaterender mapname`            | attempts to render tiles needing updating, starting at current location, for given map.  Stops at edge of map and at tiles that don't need updating. |
| `/dynmap updaterender world x z`          | attempts to render tiles needing updating, starting at given location <x,z> on given world, for all maps.  Stops at edge of map and at tiles that    |n't need updating.
| `/dynmap updaterender world x z mapname`  | attempts to render tiles needing updating, starting at given location <x,z> on given world, for given map.  Stops at edge of map and at              |les that don't need updating.
| `/dynmap cancelrender world`              | cancels any active fullrender or radiusrender on the given world.                                                                                    |
| `/dynmap purgequeue`                      | clears the tile update queue                                                                                                                         |
| `/dynmap purgeworld world`                | purge all the map files for world 'world'                                                                                                            |
| `/dynmap purgemap world map`              | purge all the map files for map 'map' on world 'world'                                                                                               |
| `/dynmap pause all`                       | pause all map rendering (updates and full/radius renders)                                                                                            |
| `/dynmap pause none`                      | resume all map rendering                                                                                                                             |
| `/dynmap quiet`                           | toggle render messages                                                                                                                               |

###  Statistics
| Command                    | Description                                             |
| :------------------------- | :------------------------------------------------------ |
| `/dynmap stats`            | shows rendering statistics for all maps on all worlds.  |
| `/dynmap stats world`      | shows rendering statistics for maps on world _world_.   |
| `/dynmap triggerstats`     | shows triggered render statistics for all worlds.       |
| `/dynmap resetstats`       | resets rendering statistics for all maps on all worlds. |
| `/dynmap resetstats world` | resets rendering statistics for maps on world _world_.  |

###  Markers
These commands are only available if the Markers Component has been enabled (v0.22 or later required).  

| Command                                                                                                       | Description                                                                                                                                      |
| :------------------------------------------------------------------------------------------------------------ | :----------------------------------------------------------------------------------------------------------------------------------------------- |
| `/dmarker add <label> icon:<icon> set:<set-id>`                                                               | adds a new marker at the player's current location, with a given label and optional icon and optional marker set                                 |
| `/dmarker add id:<id> <label> icon:<icon> set:<set-id>`                                                       | adds a new marker at the player's current location, with the given ID, the given label and optional icon and optional marker set                 |
| `/dmarker add id:<id> <label> icon:<icon> set:<set-id> x:<x-coord> y:<y-coord> z:<z-coord> world:<Worldname>` | adds a new marker at the given location, with the given ID, the given label and optional icon and optional marker set                            |
| `/dmarker movehere <label>`                                                                                   | updates the location of the first marker matching the given label to match the current player's position                                         |
| `/dmarker movehere id:<id>`                                                                                   | updates the location of the marker with the given ID to match the current player's position                                                      |
| `/dmarker update <label> icon:<newicon> newlabel:<newlabel>`                                                  | updates the icon and/or label of the first marker matching the given label                                                                       |
| `/dmarker update id:<id> icon:<newicon> newlabel:<newlabel>`                                                  | updates the icon and/or label of the marker with the given ID                                                                                    |
| `/dmarker delete <label>`                                                                                     | deletes the first marker matching the given label                                                                                                |
| `/dmarker delete id:<id>`                                                                                     | deletes the marker with the given ID                                                                                                             |
| `/dmarker list`                                                                                               | lists the attributes of all the defined markers in the default marker set                                                                        |
| `/dmarker list set:<set-id>`                                                                                  | lists the attributes of all the defined markers in the given marker set                                                                          |
| `/dmarker icons`                                                                                              | lists the attributes of all the icons defined for use by markers                                                                                 |
| `/dmarker addset <label> hide:<hide-by-def> prio:<priority> minzoom:<minzoom>`                                | add new marker set with given label (ID = label)                                                                                                 |
| `/dmarker addset id:<id> <label> hide:<hide-by-def> prio:<priority> minzoom:<minzoom>`                        | add new marker set with given ID and label                                                                                                       |
| `/dmarker updateset <label> newlabel:<new-label> hide:<hide-by-def> prio:<priority> minzoom:<minzoom>`        | update marker set with given label (ID = label)                                                                                                  |
| `/dmarker updateset id:<id> newlabel:<new-label> hide:<hide-by-def> prio:<priority> minzoom:<minzoom>`        | update marker set with given ID                                                                                                                  |
| `/dmarker deleteset <label>`                                                                                  | delete marker set with given label                                                                                                               |
| `/dmarker deleteset id:<id>`                                                                                  | delete marker set with given ID                                                                                                                  |
| `/dmarker listsets`                                                                                           | list all markers                                                                                                                                 |
| `/dmarker addicon id:<id> <label> file:"filename"`                                                            | Install new icon, with given ID and label, and using given file (path is handled relative to MC server directory, and file contents are copied). |
| `/dmarker updateicon id:<id> newlabel:<label> file:"filename"`                                                | Update icon, replacing existing settings with provided new values.                                                                               |
| `/dmarker deleteicon id:<id>`                                                                                 | delete icon with given ID                                                                                                                        |
| `/dmarker addcorner`                                                                                          | add corner to corner list using current location                                                                                                 |
| `/dmarker addcorner <x> <y> <z> <world>`                                                                      | add corner with given x, y and z coordinate on given world to corner list                                                                        |
| `/dmarker clearcorners`                                                                                       | clear corner list                                                                                                                                |
| `/dmarker addarea <label>`                                                                                    | add new area with given label using corner list                                                                                                  |
| `/dmarker addarea id:<id> <label>`                                                                            | add new area with given ID using corner list                                                                                                     |
| `/dmarker deletearea <label>`                                                                                 | delete area with given label                                                                                                                     |
| `/dmarker deletearea id:<id> <label>`                                                                         | delete area with given ID                                                                                                                        |
| `/dmarker listareas`                                                                                          | list details of all areas                                                                                                                        |
| `/dmarker updatearea <label> <arg>:<value> ...`                                                               | update attributes of area with given label                                                                                                       |
| `/dmarker updatearea <id> <arg>:<value> ...`                                                                  | update attributes of area with given ID                                                                                                          |
| `/dmarker updatearea <id> label:<label> newlabel:<newlabel>`                                                  | update marker label of area with given ID                                                                                                        |
| `/dmarker addcircle <label>`                                                                                  | add new circle with given label using corner list                                                                                                |
| `/dmarker addcircle id:<id> <label>`                                                                          | add new circle with given ID using corner list                                                                                                   |
| `/dmarker deletecircle <label>`                                                                               | delete circle with given label                                                                                                                   |
| `/dmarker deletecircle id:<id> <label>`                                                                       | delete circle with given ID                                                                                                                      |
| `/dmarker listcircles`                                                                                        | list details of all circles                                                                                                                      |
| `/dmarker updatecircle <label> <arg>:<value> ...`                                                             | update attributes of circle with given label                                                                                                     |
| `/dmarker updatecircle <id> <arg>:<value> ...`                                                                | update attributes of circle with given ID                                                                                                        |
| `/dmarker updatecircle <id> label:<label> newlabel:<newlabel>`                                                | update marker label of circle with given ID                                                                                                      |
| `/dmarker addline <label>`                                                                                    | add new line with given label using corner list                                                                                                  |
| `/dmarker addline id:<id> <label>`                                                                            | add new line with given ID using corner list                                                                                                     |
| `/dmarker deleteline <label>`                                                                                 | delete line with given label                                                                                                                     |
| `/dmarker deleteline id:<id> <label>`                                                                         | delete line with given ID                                                                                                                        |
| `/dmarker listlines`                                                                                          | list details of all lines                                                                                                                        |
| `/dmarker updateline <label> <arg>:<value> ...`                                                               | update attributes of line with given label                                                                                                       |
| `/dmarker updateline id:<id> <arg>:<value> ...`                                                               | update attributes of line with given ID                                                                                                          |
| `/dmarker appenddesc id:<id> set:<set-id> desc:"<marker-description>"`                                        | append given text onto description field on a marker                                                                                             |
| `/dmarker resetdesc id:<id> set:<set-id>`                                                                     | reset description of a marker                                                                                                                    |

###  Configuration
| Command                                                                                        | Description                                                                                                                                                                                                                                         |
| :--------------------------------------------------------------------------------------------- | :-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `/dmap worldlist`                                                                              | list all worlds configured (enabled or disabled)                                                                                                                                                                                                    |
| `/dmap worldset worldname enabled:<true|false>`                                                | Set world 'worldname' enabled or disabled                                                                                                                                                                                                           |
| `/dmap worldset worldname center:<x/y/z|here|default>`                                         | Set map center position for world 'worldname'                                                                                                                                                                                                       |
| `/dmap worldset worldname extrazoomout:<N>`                                                    | set extra zoom out levels for world 'worldname'                                                                                                                                                                                                     |
| `/dmap worldset worldname title:<label>`                                                       | set title for  world 'worldname'                                                                                                                                                                                                                    |
| `/dmap worldset worldname sendposition:<true|false> sendhealth:<true|false>`                   | set send-position and/or send-health flags for world 'worldname'                                                                                                                                                                                    |
| `/dmap worldset worldname order:<N>`                                                           | set position of world 'worldname' to Nth position in world list                                                                                                                                                                                     |
| `/dmap worldreset worldname`                                                                   | Reset world 'worldname' to its default template configuration                                                                                                                                                                                       |
| `/dmap worldreset worldname templatename`                                                      | Reset world 'worldname' to template 'templatename' configuration                                                                                                                                                                                    |
| `/dmap maplist worldname`                                                                      | List details of all maps for world 'worldname'                                                                                                                                                                                                      |
| `/dmap mapdelete worldname:mapname`                                                            | Delete map 'mapname' of world 'worldname'                                                                                                                                                                                                           |
| `/dmap mapadd worldname:mapname attrib:val attrib:val`                                         | Create new map 'mapname' on world 'worldname', with given attributes (all 'mapset' parameters are usable)                                                                                                                                           |
| `/dmap mapset worldname:mapname order:<N>`                                                     | Set position of map 'mapname' to Nth in the list of maps for world 'worldname'                                                                                                                                                                      |
| `/dmap mapset worldname:mapname prefix:<prefix>`                                               | Set filename prefix for map 'mapname' of world 'worldname'                                                                                                                                                                                          |
| `/dmap mapset worldname:mapname title:<label>`                                                 | Set title for map 'mapname' of world 'worldname'                                                                                                                                                                                                    |
| `/dmap mapset worldname:mapname icon:<icon-file>`                                              | Set icon filename for map 'mapname' of world 'worldname' (relative to 'webpath' directory)                                                                                                                                                          |
| `/dmap mapset worldname:mapname mapzoomin:<N>`                                                 | Set the map zoom in level for map 'mapname' of world 'worldname'                                                                                                                                                                                    |
| `/dmap mapset worldname:mapname perspective:<perspective> shader:<shader> lighting:<lighting>` | Set perspective, shader and/or lighting for map 'mapname' of world 'worldname'                                                                                                                                                                      |
| `/dmap mapset worldname:mapname img-format:<format>`                                           | Set the image format for map 'mapname' of world 'worldname' (png, jpg, jpg-q90, jpq-q95, etc).                                                                                                                                                      |
| `/dmap perspectivelist`                                                                        | List all defined perspectives                                                                                                                                                                                                                       |
| `/dmap shaderlist`                                                                             | List all defined shaders                                                                                                                                                                                                                            |
| `/dmap lightinglist`                                                                           | List all defined lightings                                                                                                                                                                                                                          |
| `/dmap worldgetlimits <world>`                                                                 | this returns the visibility and hidden limits for a world, as a single list with 'limittype' of visible or hidden, and the settings showing the shape's attributes                                                                                  |
| `/dmap worldaddlimit <world> corner1:<x1>/<z1> corner2:<x2>/<z2>`                              | this adds a visibility limit, shaped as a rectangle, from block coordinate x1, z1 to x2, z2.  You can add as many as you choose.                                                                                                                    |
| `/dmap worldaddlimit <world> type:round center:<x>/<z> radius:<radius>`                        | this adds a visibility limit, shaped as a circle, centered at block x, z and with radius <radius>.  You can add as many as you choose.                                                                                                              |
| `/dmap worldremovelimit <world> <index>`                                                       | this removes the limit with index <index> (as shown in the list from `/dmap worldgetlimits`)                                                                                                                                                        |
| `/dmap worldaddlimit <world> style:<air|stone|ocean>`                                          | The default is 'stone', so be sure to change this to 'air' if you'd prefer hidden chunks to be 'clipped' (for example, if you want chunk generated outside a worldborder, such as happens with structures and the like), changing to 'air' is best. |

###  Miscellaneous
| Command                                      | Description                                                                      |
| :------------------------------------------- | :------------------------------------------------------------------------------- |
| `/dynmap sendtoweb message ...`              | Send a message to the web UIs only                                               |
| `/dynmap ids-for-ip ip-address`              | List player IDs that have logged in from given IP address (most recent to least) |
| `/dynmap ips-for-id player-id`               | List IP addresses that have been used to connect to server by given player ID    |
| `/dynmap add-id-for-ip player-id ip-address` | Add given player ID to front of list of known IDs for given IP address           |
| `/dynmap del-id-for-ip player-id ip-address` | Remove given player ID from list of known IDs for given IP address.              |
| `/dynmap webregister`                        | Start registration of own account for login on web interface                     |
| `/dynmap webregister player-id`              | Start registration of another user's account for login on web interface          |
| `/dynmap url`                                | shows the configured publicURL if defined                                        |

# Luck Perms
Docs: [luckperms.net/wiki](https://luckperms.net/wiki/Home)

## Commands
### General
General commands used to operate LuckPerms functions.

| Command                                             | Description |
| :-------------------------------------------------- | :---------- |
| `lp sync`                                           |             |
| `lp info`                                           |             |
| `lp editor`                                         |             |
| `lp verbose <on | record | off | upload > [filter]` |             |
| `lp tree [scope] [player]`                          |             |
| `lp search [comparison] <permission>`               |             |
| `lp networksync`                                    |             |
| `lp import <file | code --upload> [--replace]`      |             |
| `lp export <file> [--upload]`                       |             |
| `lp reloadconfig`                                   |             |
| `lp bulkupdate`                                     |             |
| `lp translations`                                   |             |
| `lp creategroup <group> [weight] [displayname]`     |             |
| `lp deletegroup <group>`                            |             |
| `lp listgroups`                                     |             |
| `lp createtrack <track>`                            |             |
| `lp deletetrack <track>`                            |             |
| `lp listtracks`                                     |             |

### User
Commands used to view or modify a specific user.  
Formed of `lp user <user> ...` - where `<user>` is the username or uuid of the user being queried / modified.  

| Command                                       | Description |
| :-------------------------------------------- | :---------- |
| `lp user <user> info`                         |             |
| `lp user <user> permission`                   |             |
| `lp user <user> parent`                       |             |
| `lp user <user> meta`                         |             |
| `lp user <user> editor`                       |             |
| `lp user <user> promote <track> [context...]` |             |
| `lp user <user> demote <track> [context...]`  |             |
| `lp user <user> showtracks`                   |             |
| `lp user <user> clear [context...]`           |             |
| `lp user <user> clone <user>`                 |             |

### Group
Commands used to view or modify a specific group.  
Formed of `lp group <group> ...` - where `<group>` is the name of the group being queried / modified.  

| Command                                  | Description |
| :--------------------------------------- | :---------- |
| `lp group <group> info`                  |             |
| `lp group <group> permission`            |             |
| `lp group <group> parent`                |             |
| `lp group <group> meta`                  |             |
| `lp group <group> editor`                |             |
| `lp group <group> listmembers [page]`    |             |
| `lp group <group> setweight <weight>`    |             |
| `lp group <group> setdisplayname <name>` |             |
| `lp group <group> showtracks`            |             |
| `lp group <group> clear [context...]`    |             |
| `lp group <group> rename <new name>`     |             |
| `lp group <group> clone <name of clone>` |             |

### Permission
Commands used to view or modify the permissions data of a specific user or group.  
Formed of either `lp user <user> permission ...` or `lp group <group> permission ...`.  

| Command                                                                    | Description |
| :------------------------------------------------------------------------- | :---------- |
| `info`                                                                     |             |
| `set <node> <true/false> [context...]`                                     |             |
| `unset <node> [context...]`                                                |             |
| `settemp <node> <true/false> <duration> [temporary modifier] [context...]` |             |
| `unsettemp <node> [duration] [context...]`                                 |             |
| `check <node>`                                                             |             |
| `clear [context...]`                                                       |             |

### Parent
Commands used to view or modify the inheritance properties (parents) of a specific user or group.  
Formed of either `lp user <user> parent ...` or `lp group <group> parent ...`.  

| Command                                                        | Description |
| :------------------------------------------------------------- | :---------- |
| `info`                                                         |             |
| `set <group> [context...]`                                     |             |
| `add <group> [context...]`                                     |             |
| `remove <group> [context...]`                                  |             |
| `settrack <track> <group> [context...]`                        |             |
| `addtemp <group> <duration> [temporary modifier] [context...]` |             |
| `removetemp <group> [duration] [context...]`                   |             |
| `clear [context...]`                                           |             |
| `cleartrack <track> [context...]`                              |             |
| `switchprimarygroup <group>`                                   |             |

### Meta
Commands used to view or modify the metadata of a specific user or group.  
Formed of either `lp user <user> meta ...` or `lp group <group> meta ...`.  

| Command                                                                          | Description |
| :------------------------------------------------------------------------------- | :---------- |
| `info`                                                                           |             |
| `set <key> <value> [context...]`                                                 |             |
| `unset <key> [context...]`                                                       |             |
| `settemp <key> <value> <duration> [temporary modifier] [context...]`             |             |
| `unsettemp <key> [context...]`                                                   |             |
| `addprefix <priority> <prefix> [context...]`                                     |             |
| `addsuffix <priority> <suffix> [context...]`                                     |             |
| `setprefix [priority] <prefix> [context...]`                                     |             |
| `setsuffix [priority] <suffix> [context...]`                                     |             |
| `removeprefix <priority> [prefix] [context...]`                                  |             |
| `removesuffix <priority> [suffix] [context...]`                                  |             |
| `addtempprefix <priority> <prefix> <duration> [temporary modifier] [context...]` |             |
| `addtempsuffix <priority> <suffix> <duration> [temporary modifier] [context...]` |             |
| `settempprefix [priority] <prefix> <duration> [temporary modifier] [context...]` |             |
| `settempsuffix [priority] <suffix> <duration> [temporary modifier] [context...]` |             |
| `removetempprefix <priority> [prefix] [context...]`                              |             |
| `removetempsuffix <priority> [suffix] [context...]`                              |             |
| `clear [context...]`                                                             |             |

### Track
Commands used to view or modify a specific track.  

| Command                                      | Description |
| :------------------------------------------- | :---------- |
| `lp track <track> info`                      |             |
| `lp track <track> editor`                    |             |
| `lp track <track> append <group>`            |             |
| `lp track <track> insert <group> <position>` |             |
| `lp track <track> remove <group>`            |             |
| `lp track <track> clear`                     |             |
| `lp track <track> rename <new name>`         |             |
| `lp track <track> clone <name of clone>`     |             |

### Log
Commands used to view the action log.  

| Command                              | Description |
| :----------------------------------- | :---------- |
| `lp log recent [user] [page]`        |             |
| `lp log search <query> [page]`       |             |
| `lp log notify [on|off]`             |             |
| `lp log userhistory <user> [page]`   |             |
| `lp log grouphistory <group> [page]` |             |
| `lp log trackhistory <track> [page]` |             |

# No Chat Reports
Docs: [github.com/No-Chat-Reports](https://github.com/Aizistral-Studios/No-Chat-Reports/wiki/Configuration-Files)

# Simple Voice Chat
Docs: [modrepo.de/voicechat/wiki](https://modrepo.de/minecraft/voicechat/wiki/)  
Config: `config/voicechat/*`  

## Setup
* Open port `24454/UDP` (can be changed in config)

## Commands
| Command                     | Permission         | Description                                 |
| :-------------------------- | :----------------- | :------------------------------------------ |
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

## Commands
| Command             | Permission               | Description         |
| :------------------ | :----------------------- | :------------------ |
| `yigd moderate`     | `yigd.command.moderate`  |                     |
| `yigd rob [user]`   | `yigd.command.rob`       |                     |
| `yigd restore`      | `yigd.command.restore`   |                     |
| `yigd grave [user]` | `yigd.command.view`      |                     |
| `yigd clear [user]` | `yigd.command.clear`     |                     |
| `yigd whitelist`    | `yigd.command.whitelist` |                     |
|                     | `yigd.command.delete`    | Delete grave in GUI |