**Note:** Commands entered from the console typically require an additional <world_DOMAIN> designator inserted before the <zown name> designation. Templates are the exception since they are universal.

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