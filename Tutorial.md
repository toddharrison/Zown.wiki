# Zown Installation/Setup Tutorial

## Zown Overview

Zown is a world management system that allows server administrators to subdivide their worlds into functional areas that can behave differently from each other. This ability can be extended and controlled from the administrator level down to the player level allowing players to create and manage their own protected areas based on the permissions provided by the server administrator. 

Zown also includes an optional template system to help organize and manage the individual zowns. Templates allow administrators to create as many default configurations as they like for their subdivisions and then apply them to new zowns for instant setup. A template providing default claim permissions for player created zowns is a good example of how they might be used. The administrator can predefine a starting setup for players along with restrictions for modifications the player can make to those zowns. 

Through the template system, an administrator can push configuration changes to all associated zowns belonging to a template with one modification. A zown with an assigned template can also later be over-ridden if you decide you want a particular zown to differ slightly from the template.

## Installation

First, download the zown-”version”.jar and place it into the plugin folder of your Canary server. When you start the server (or load the plugin) for the first time, it will setup the following in your server folders (Assuming you are using the Canary XML database):

* config/Zown/Zown.cfg
* db/zown.xml
* db/zown_template.xml

A new, top-level zown will be automatically created in the zown.xml for each world and domain found in the server worlds folder. These default zowns have no permissions or flags set so you should see no difference in behavior from the default Canary world zowns after installation. Several sample templates will also be loaded in the zown_template.xml. These templates can be deleted, renamed or modified in any way you wish. They’re merely a starting point for you to use.

## Configuration

Plugin configurations can be found in the Zown.cfg file of your server config directory.
logging: Set at XXX by default. Full logging of plugin messages can be enabled using XXX as the setting. Useful if you plan to do a lot of direct database edits. It will tell you specifically which records are returning invalid data.

* **Universal Template:** Sets one template that all worlds and domains will use as a default template to start from when a user issues the zown create command. By default, this is set as template null, thus providing a blank zown with no template. 
* **World_Domain Defined Templates:** Overrides the Universal Template designated. Here you can designate the use of different templates by world and domain. It will be the default when a user creates a new zown.

## Permissions
Decide what permissions you need to assign for how you plan to use the plugin. For any admin staff you may have, you will want to carefully consider if you need to give them any of the super permissions. 

### Plugin Super Admin
To give full access to delete, add, modify all zowns and templates for the server

`/groupmod permission add <admin group name> zown.* `

### Moderators or Staff
To allow staff to access zowns and ignore protections in zowns set by flags but not allow them to modify the zown settings use:

`/groupmod permission add <staff group name> zown.admin.view`

Or to additionally give the staff members the ability to modify zown settings they are not members of you could give:

`/groupmod permission add <staff group name> zown.admin.edit`

### Players
If you want your players to be able to create their own zowns you may want to start with some of the global commands and then remove ones you don’t want them to have. (Additional, more fine grained, restrictions can be set through the use of templates and flag access.) You might do something like this:

For generic access to all standard zown area commands:

`/groupmod permission add <player group name> zown.zown.*`

Or add individual subgroup commands:

    `/groupmod permission add <player group name> zown.zown.info`
    `/groupmod permission add <player group name> zown.zown.list`
    `/groupmod permission add <player group name> zown.zown.show`
    `/groupmod permission add <player group name> zown.zown.flag`
    `/groupmod permission add <player group name> zown.zown.message`
    `/groupmod permission add <player group name> zown.zown.player.*`
    `/groupmod permission add <player group name> zown.zown.manage.*`
    `/groupmod permission add <player group name> zown.zown.exception.*`

And remove one specific permission as shown below:

`/groupmod permission add <player group name> zown.zown.exception.build:false`

This gives the group all the “exception” permissions but not “exception build”.

## Enabling Zown Creation

Without permissions and flag settings, the server operator will be the only role allowed to create and modify zowns and templates. To allow other roles access to zown modifications, you’ll first need to enable the correct group permissions. Then you will need to apply the appropriate flags to any zowns they should have access to. See the documentation for available flags and their uses. 

For now, let’s assume you want to allow players to create their own zowns in the world. Zown already created a default zown for the world, so simply add a flag to that zown that enables player zown creation like this:

`/zown flag <world zown name> playerclaim:allow`

Anyone you assigned the zown.create permission to will now be able to create zowns in your world. Without a template, the zowns will not have any special protections or features. If you also provided the zown.flag permission, they will be able to customize their zowns by applying individual flags. However, using a template will be much easier and faster and you as the admin will be able to control which flags are locked and which they can modify.

## Using Templates
**MISSING FEATURE NOTE:** At this time there is no way to create a new template by copying an existing zown or template. You can either create a new one and set all the individual flags, modify one of the sample templates or go into the zown_template.xml and copy and paste a new one into the database and rename it.

If you know you will be setting up areas on your server with the same or similar settings or you want to manage player areas, templates can be a timesaving tool. In this case I’m going to walk you through creating a template for player zown management.

First create a new template or copy one to modify.

If you want to start with a new template you would use the following command:

`/zown template create <new template name>`

Example: `/zown template create myTemplate`

Once you have a template to modify (a new one or a copied one) you can use these commands to add/modify flags and exclusions to the flags.

`/zown template flag <template name> <flag>:allow/deny`

Example: `/zown template flag myTemplate pvp:deny`

After you have added or modified the flags to your liking, decide what flags you want to give the zown owners access to modify and add these to the “flagaccess” list by using the following command:

`/zown template flagaccess <template> <add | remove> <flag>`

**IMPORTANT!** Remember once you’ve configured your player template, you might want to make it the default template in the Zown.cfg configuration file. Doing this will ensure that the template is automatically applied to any newly created zown. Operators can easily override this feature when creating their zowns by declaring the template they wish to use or changing/removing it afterwards.

`/zown template apply <zown name> <template name>`
`/zown template apply MyNewZown admintemplate`

Applying a template will overwrite any existing configuration on the zown.

## Overriding a Template on a Zown
Zowns with set templates can still be individually modified. The zown will remember the template it was assigned, but all the data from the template will be directly transferred to the zown once the template has been overwritten. Any future changes made to the template will not be transferred directly to zowns with overrides. However, an operator can choose to “push” the change downstream to these modified zowns (future feature). Understand that doing so could override the changes that had previously been made.

## Fine Grained Modifications - Applying Exceptions
Zown can be customized to fit many specialized situations with a little extra effort through the use of “exceptions”. Exceptions should be read as the opposite of whatever flag is set. So if the Build flag is set to “deny” in a particular zown, build exceptions would allow certain blocks to be built that would otherwise be restricted by the flag. Exceptions can be entered for block placement, block interactions (opening chests, using signs, etc) and entity interactions (item frames, villagers, vehicles, etc).

Using exceptions will require a little wider understanding of minecraft designations for what are considered blocks, entities and the syntax for each (minecraft:lever). Depending on the type of exception, you would use one of the following commands:

`/zown tbd`
`/zown tbd`

**Note:** for certain groups of items zown provides a “shortcode” method of entry. For example, instead of entering every type of minecart (minecart with tnt, chest, etc) you could simply enter minecraft:vehicle which would include all minecarts and boats. Each item will be designated separately in the database, so if you didn’t want to include boats, you could go into the database and simply remove minecraft:boat from the exceptions list.

(TODO: list the exceptions for each of the types, where applicable)

## Adding Users to Zowns
If additional users need access to a zown they can be given two different levels of access. An owner would give access to modifying all settings on the zown and using the zown. Members are only give access to use the zown. All other users are considered guests and are subject to the zowns protection flags.

To add or remove an owner or member:

`/zown owner add/remove ownerName`
`/zown member add/remove memberName`


# Zown Player Tutorial

Creating a Zown:
**MISSING FEATURE NOTE:** At this time, creating a zown is a manual process but future implementations will automate this more.

You may want to first mark two opposite (diagonal) corners with blocks to make it easy to visualize the area you want to set up as the zown. Make note of the x y z coordinates for each of these points. Note: If the new zown will extend top to bottom vertically, use 0 and 255 for the y coordinate. Otherwise, you will need to know the max and min height for the zown y coordinate. Now you can enter the command to create your new zown like this:

`/zown create (name of your zown) (first point x y z) (second point x y z)`
`/zown create MyNewZown 87 0 -315 120 255 -290`

## Configuring a Zown
It’s likely your server admin has designated the default values for player zowns. They may have given you the freedom to toggle some of the flags on the zown. Start by checking to see what zown configurations your new zown already has by doing a zown info command:

`/zown info zownName`

If there are flags you want to modify use the following command:

`/zown flag <zownName> <flag>:allow/deny`

Example: `/zown flag myNewZown animalinteract:deny`

If you have been given access to modify messages, you can add a welcome or farewell message for your zown with the following command:

`/zown message welcome MyNewZown “You have entered the secret lair of the dark one! Beware!”`

You may also have access to add other players to your zown, either as owners with permissions matching your own, or as members that can use the zown but not make changes to how the zown is configured.

`/zown owner <add | remove> <playerName>`
`/zown member <add | remove> <playerName>`
