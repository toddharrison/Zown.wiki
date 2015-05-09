**Note:** Commands entered from the console typically require an additional `<world_DOMAIN>` designator inserted before the `<zown name>` designation. Templates are the exception since they are universal.

## Super Override Permissions
The following permissions provide varying levels of administrator overrides where restrictions set would otherwise prevent access or modification.

* `zown.admin.view`: No access to modify the zown but flag restrictions that prevent entry or interaction will have no effect
* `zown.admin.edit`: Allows modifications to zown configurations and settings
* `zown.admin.*`: Allows both edit and view access
* `zown.*`: Complete access to all zown commands, and ability to modify and override of all restrictions to edit or access established zowns.

## Admin Group Commands
Add all admin command permissions using `zown.admin.*` and DENY individually or ALLOW by adding each individually.

### flagaccess
Allows the admin to set the flags owners should have access to modifying on the zown.
* Permission:	`zown.admin.flagaccess`
* Command:	`/zown flagaccess <zown name> <add | remove> <flag>`

### restrictcommand
Allows admins to place command restrictions that only apply when in the zown
* Permission:	`zown.admin.restrictcommand`
* Command:	`/zown restrictcommand <zown name></command>`

> ### limit zowns
> Toggles restriction on/off and designates the total number of zowns a player can have per world_domain if true. Default is 1.
> * Permission:	`zown.admin.limit.zown`
> * Command: 	TBD

> ### limit size
> Toggles restriction on/off and designates the total size in blocks a zown can have if true. Default is 1000.
> * Permission:	`zown.admin.limit.size`
> * Command:	TBD

## Zown Group
Add all zown and zown subgroup permissions using `zown.zown.*` and DENY individually or ALLOW by adding each individually.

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

### message
The message players receive when entering / leaving the zown or when they try to enter a zown they are restricted from entering. (Leave the message blank to remove the message)
* Permission:	`zown.zown.message`
* Command:	`/zown message <zown> <welcome | farewell | restrictentry> "<message>"`
