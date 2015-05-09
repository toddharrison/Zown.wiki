* Region Definitions
  * Regions in Zown are called "zowns" (for **z**one **own**ership) and may be either global or defined by absolute x, y, and z inclusive block coordinates.
  * Zowns specify a unique name (per world and domain).
  * On startup, a global zown is created automatically for each world that is loaded.
  * Zowns can define owners and members.
  * Zowns have welcome and farewell messages.
* Zown Hierarchy
  * Zowns can contain other zowns, but zowns may not overlap each other.
  * The lowest-level child zown determines the configuration for a location in the world.
* Template Definitions
  * Configuration of a zown is inherited from a template definition.
  * Templates are optional and a zown does not have to use one at all.
  * Zown customizations can over-ride their templates, which will transfer all of the template configuration into the zown first.
  * Templates optimize the use of memory on the server when they're not overridden.
* Multi-world Support
  * Each world and domain gets it's own global zown automatically.
  * Zown names are localized to a specific world and domain and can be reused in different worlds.
* Configuration Flags
  * Flags, which determine permissions within a zown, can be set on a zown specifically or defined in a common template.
  * In addition to the flags provided by zown, custom flags may be defined and referenced by other plugins.
  * Flags control things like build permissions, explosions, mob / animal zown entry, etc.
* Zown Ownership Permissions
  * Server administrators can control which flags a zown owner can modify on their zowns.
* Plugin API
  * The zown plugin API provides programmatic access to all of the features of zown.
  * Add-on development supported and encouraged. Requests for needed hooks will be supported.
* User Support
  * Additional features are already planned, documented and in development.
  * Full user support for issues and feature requests.

> * Wand Tool: (Planned Feature)
>    An optional tool to use for information, creation and editing of zown data.
