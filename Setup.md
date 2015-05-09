Place the zown-_version_.jar into the server’s plugin folder. When loaded, the following files will be created in the server directory (assuming XML database for Canary):

## Overview

* zown.cfg
  * Contains configuration setup for Zown, such as logging level and default templates to use for zown creation.
* zown.xml
  * Data store for all of the zowns created on the server.
* zown_template.xml
  * Data store for all of the templates created on the server.

See [tutorial](tutorial) documents for additional setup details.

## Configuration
Zown allows for definition of world-specific player and server regions where rules and protections can be independently applied.

### Log Level
Set the level of the logs for the Zown plugin. Options are: off, fatal, error, warn, info, debug, trace, all

`log.level=debug`

### Universal Template
The universal template will be used in any world where a default template is not defined. If the universal template is not set then no template will be used by default.

`universal.template.default=universal_template`

### Default World Template
Default world templates are used in a world when a zown is created and no template is specified. The default can be overridden by providing a template or later setting the zown to not have a template.

`world.<world_domain>.template.default=world_template`

### Future Features

> * Wand = golden_hoe
> * Player Zown Total Limit = 1 (per world_domain)
> * Player Zown Size Limit = 1000 (blocks per zown)
> * Show Duration (in seconds) = 180
> * Heal Delay
> * Heal Power