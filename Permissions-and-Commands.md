**Note:** Commands entered from the console typically require an additional `<world_DOMAIN>` designator inserted before the `<zown name>` designation. Templates are the exception since they are universal.

* [Permission List](permission list)
* [Command List](command list)

-----

* [Super Override Permissions](#super-override-permissions)
* [Admin Group Commands](#admin-group-commands)
* [Zown Group Commands](#zown-group-commands)
* [Zown SubGroup Management Commands](#zown-subgroup-management-commands)
* [Zown SubGroup Player Commands](#Zown-subgroup-player-commands)
* [Zown SubGroup Exception Commands](#zown-subgroup-exception-commands)
* [Template Group Commands](#template-group-commands)
* [Wand Group Commands](#wand-group-commands)

-----

## Super Override Permissions
The following permissions provide varying levels of administrator overrides where restrictions set would otherwise prevent access or modification.

* `zown.admin.mod`: Allows unrestricted entry and block interact for all zowns
* `zown.admin.*`: Unrestricted management of all zowns, excludes template commands
* `zown.*`: Complete access to all zown commands, and ability to modify and override of all restrictions to edit or access established zowns

-----

## Admin Group Commands
To allow all permissions in this group use:  `zown.admin.*`. Additional admin commands are documented in the non-admin sections below.

### flagaccess
Allows the admin to set the flags owners should have access to modifying on the zown.
* Permission:	`zown.admin.flagaccess`
* Command:	`/zown flagaccess <zown name> <add | remove> <flag>`

### restrictcommand
Allows admins to place command restrictions that only apply when in the zown
* Permission:	`zown.admin.restrictcommand`
* Command:	`/zown restrictcommand <zown name> /<command>`

> ### limit zowns
> Toggles restriction on/off and designates the total number of zowns a player can have per world_domain if true. Default is 1.
> * Permission:	`zown.admin.limit.zown`
> * Command: 	TBD

> ### limit size
> Toggles restriction on/off and designates the total size in blocks a zown can have if true. Default is 1000.
> * Permission:	`zown.admin.limit.size`
> * Command:	TBD

-----

## Zown Group Commands
To allow all permissions in this group use: `zown.zown.*`

### list
List of zowns the specified player is a member of. No designated player defaults to the requester. Currently lists all server zowns with no player filter.
* Permission:	`zown.zown.list`
* Command:	`/zown list <player>`

### info
View settings, flags, users, etc for the zown specified. If a specific zown is not indicated, the zown the requestor is located in will be returned.
* Permission:	`zown.zown.info`
* Command:	`/zown info <zown name>`

> ### show
> A boundary visible to the requester will appear around the 2D perimeter of the named zown for x (config set) seconds. If no zown name is specified, the zown the requestor is in will be shown.
> * Permission:	`zown.zown.show`
> * Command:	`/zown show <zown name>`

### flag
Flags are settings that usually influence a non-members ability to modify or interact within the zown including mob interactions.
* Permission: 	`zown.zown.flag`, `zown.admin.flag`
* Command: 	`/zown flag <zown name> <flag>:allow/deny`

#### Flag Values
* playerclaim
  * allow = anyone can create a zown within this flagged zown
  * deny = only members/owners can create zowns within this zown
* build
  * allow = Anyone is permitted to build in the zown
  * deny = Only members can place/destroy blocks/entities (includes explosions, liquids, fire)
* interact
  * allow = Anyone is permitted to use/modify entities and block entities
  * deny = Only members can use/modify entities and block entities that have interactions
* flow
  * allow = Placed liquids (water/lava) follow default behavior
  * deny = Placed liquids will not flow
* firespread
  * allow = Fire follows normal spreading behavior
  * deny = Fire will not burn near by flammable objects and spread beyond the block it is on
* playerimmune
  * allow = No player damage is taken
  * deny = Players take damage like normal and can die
* villagerimmune
  * allow = Villagers cannot be damaged
  * deny = Villagers take normal damage
* animalimmune
  * allow = Animals cannot be damaged
  * deny = Normal animal damage
* hostilepermit
  * allow = Hostile mobs can spawn and enter
  * deny = Hostile mobs cannot spawn and are removed when they attempt to enter
* passivepermit
  * allow = Animals and villagers can spawn and enter
  * deny = Animals and villagers cannot spawn and are stopped from entering

### message
The message players receive when entering / leaving the zown or when they try to enter a zown they are restricted from entering. (Leave the message blank to remove the message)
* Permission:	`zown.zown.message`, `zown.admin.message`
* Command:	`/zown message <zown> <welcome | farewell | restrictentry> "<message>"`

-----

## Zown SubGroup Management Commands
To allow all permissions in this group use: `zown.zown.management.*`

### create
Creates a new zown with the given name using the current selection points from the wand or the points specified. Zown properties will be assigned based on the default template assigned in the zown.cfg config file. Alternate templates can be designated by zown administrators.
* Permission:	`zown.zown.manage.create`, `zown.admin.manage.create`
* Command:	`/zown create <zown name> x1 y1 z1 x2 y2 z2`
* Admin Command:	`/zown create <zown name> [template] x1 y1 z1 x2 y2 z2`

### expand
Sets the y-coordinate of the specified zown to the world defined maximums (usually floor(0) to ceiling(255))
* Permission:	`zown.zown.manage.expand`, `zown.admin.manage.resize`
* Command:	`/zown expand <zown name>`

### delete
Deletes the specified zown if the requester is the owner.
* Permission:	`zown.zown.manage.delete`, `zown.admin.manage.delete`
* Command:	`/zown delete <zown name>`

### rename
Sets a new name for the specified zown
* Permission:	`zown.zown.manage.rename`, `zown.admin.manage.rename`
* Command:	`/zown rename <zown name> <new zown name>`

### editpoints
Modifies the existing xyz coordinates of the named zown to the newly specified coordinates
* Permission:	`zown.zown.manage.editpoints`, `zown.admin.manage.resize`
* Command:	`/zown editpoints <zown name> <new x1 y1 z1 x2 y2 z2>`

-----

## Zown SubGroup Player Commands
To allow all permissions in this group use: `zown.zown.player.*` 

**Note:** Players must currently be online to be added and adding groups is not yet supported functionality. We will continue to work on this to improve.

### owner
Add players or groups with the ability to use and modify the zown properties and roles. (Caution! This includes delete and removing other owners!)
* Permission: `zown.zown.player.owner`, `zown.admin.player.owner`
* Command: `/zown owner <zown name> add/remove <playername>`

### member
Add players or groups that can access and use the zown area.
* Permission: `zown.zown.player.member`, `zown.admin.player.member`
* Command: `/zown member <zown name> add/remove <playername>`

-----

## Zown SubGroup Exception Commands
To allow all permissions in this group use: `zown.zown.exception.*` 

Exceptions are considered a more advanced setting that allow for very fine grained control by removing or adding individual items from the build and interact flags.

**NOTE:** These can be entered from the back end but command structure isn’t implemented yet.

> ### exception build
> List individual blocks/entities that non-members of zowns can or cannot place depending on the flag setting for > “build”. Player access to set exceptions of this type is determined by flag access to “build”.
> * Permission:	`zown.zown.exception.build`
> * Command:	`/zown exception build <zown> <block | entity> minecraft:<name>`

> ### exception interact
> List individual blocks/entities that non-members of zowns can or cannot interact with depending on the flag setting for “interact”. Player access to set exceptions of this type is determined by flag access to “interact”.
> * Permission:	`zown.zown.exception.interact`
> * Command:	`/zown exception interact <zown> <block | entity> minecraft:<name>`

> ### exception playerenter
> List of players or groups that are not allowed to enter the zown.
> * Permission:	`zown.zown.exception.playerenter`
> * Command:	`/zown exception playerenter <zown> <player name | group name>`

#### Shortcodes:
Shortcut groups for exceptions that allow entry of many different “like” items at one time.
* minecraft:vehicles (minecarts and all variants, boats)

> * Door (doors, gates, trap doors)
> * Redstone (buttons, plates, levers, repeaters, comparators)
> * Container (chests, hoppers, stoves, dispensers, droppers, jukebox, armor stands, brewing stand, beacon)
> * Utility (workbench, bed, cauldron, note block, enchantment table, daylight sensor, anvil)
> * Hanging (painting, item frame, banners, signs)
> * Living (players/pets (future trade options here), hostile mobs, animals, villagers)
> * Other?: tnt, cake, crops, flower pot, tripwire hook

-----

## Template Group Commands
To allow all permissions in this group use: `zown.template.*`

Templates only save flags, exceptions and command restrictions.

### template list
Will show a list of defined templates
* Permission:	`zown.template.list`
* Command:	`/zown template list`

### template info
Will show the flag settings for the specified template
* Permission:	`zown.template.info`
* Command:	`/zown template info <template name>`

### template copy
Creates a copy of an existing template with the designated name.
* Permission: 	`zown.template.copy`
* Command: 	`/zown template copy <from template name> <template name>`

### template create
Creates a new blank template with the designated name.
* Permission: 	`zown.template.create`
* Command: 	`/zown template create <template name>`

> ### template copy
> Creates a new template by copying an existing template or zown settings. Created from default if not specified.
> * Permission:	`/zown.template.copy`
> * Command:	`/zown template copy <zown | template> <name> <newTemplateName>`

### template apply
Assigns the designated template to the specified zown
* Permission: 	`zown.template.apply`
* Command: 	`/zown template apply <zown name> <template name>`

### template rename
Rename an existing template
* Permission: 	`zown.template.rename`
* Command: 	`/zown template rename <template name> <new template name>`

### template delete
Deletes the named template. Zowns with the template assigned are set to null template.
* Permission:	`zown.template.delete`
* Command:	`/zown template delete <template>`

### template flag
Flags are settings that usually influence a non-members ability to modify or interact within the zown including mob interactions. See the zown flag subgroup for the list of individual flags.
* Permission: 	`zown.template.flag`
* Command: 	`/zown template flag <template> <flag>:<allow | deny>`

### template flagaccess
Allows the admin to set the flags owners should have access to modifying on the zown.
* Permission:	`zown.template.flagaccess`
* Command:	`/zown template flagaccess <template> <add | remove> <flag>`

### template restrictcommand
Allows admins to place command restrictions that only apply when in the zown
* Permission:	`zown.template.restrictcommand`
* Command:	`/zown template restrictcommand <template> /<command>`

> ### template exception build
> List individual blocks/entities that non-members of zowns can or cannot place depending on the flag setting for “build”. Player access to set exceptions of this type is determined by flag access to “build”.
> * Permission:	`zown.template.exception.build`
> * Command:	`/zown template exception build <template> <block | entity> minecraft:<name>`

> ### template exception interact
> List individual blocks/entities that non-members of zowns can or cannot interact with depending on the flag setting for “interact”. Player access to set exceptions of this type is determined by flag access to “interact”.
> * Permission:	`zown.template.exception.interact`
> * Command:	`/zown template exception interact <template> <block | entity> minecraft:<name>`

> ### template exception playerenter
> List of players or groups that are not allowed to enter the zown.
> * Permission:	`zown.template.exception.playerenter`
> * Command:	`/zown template exception playerenter <zown> <player name | group name>`

> ### template assigned
> Produces a list of zowns assigned the designated template.
> * Permission: 	`zown.template.assigned`
> * Command:	`/zown template assigned <template name>`

-----

## Wand Group Commands
To allow all permissions in this group use: `zown.wand.*` 

By default the wand is in the off mode and will return to the off mode when the user logs off. ( or after a set time?)

> ### wand info
> Sets the wand to use the info command to show info on for the zown of a block that is tapped.
> * Permission:	`zown.wand.info`
> * Command:	`/zown wand info`
> 
> ### wand show
> Sets the wand to use the show command to highlight nearby zown walls to a block that is tapped.
> * Permission:	`zown.wand.show`
> * Command:	`/zown wand show`
> 
> ### wand select
> Sets the wand to print to screen and store points that are tapped with the wand. The last two points selected are used with the create command to make a new zown.
> * Permission:	`zown.wand.select`
> * Command:	`/zown wand select`
> 
> ### wand edit
> Sets the wand to edit the walls of the zown (if permissions allow). First select a point on the side to edit, then select a point to expand or contract that side. Or, select a corner to modify two sides at one time. Only works to edit walls.
> * Permission:	`zown.wand.edit`
> * Command:	`/zown wand edit`
> 
> ### wand editall
> Sets the wand to edit the walls of the zown (if permissions allow). First select a point on the side to edit, then select a point to expand or contract that side. Or, select a corner to modify two sides at one time. Works on walls,floors and ceilings.
> * Permission:	`zown.wand.edit.all`
> * Command:	`/zown wand editall`
> 
> ### wand off
> Clears the wand of all modes.
> * Permission:	`zown.wand.off`
> * Command:	`/zown wand off`