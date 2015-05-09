## Creating a Zown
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
