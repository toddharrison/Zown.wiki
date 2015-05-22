## Configure Dependency on Zown

In the Canary.inf file in your plugin, add the following:

`dependencies=Zown`

## Add Maven Dependency

In your pom.xml add the following dependency:

    <dependency>
        <groupId>com.goodformentertainment.canary</groupId>
        <artifactId>zown</artifactId>
        <version>0.0.1</version>
        <scope>provided</scope>
    </dependency>

Zown is not currently hosted anywhere, so you will have to manually add it to your local maven repository.

## Using the Zown API

Using the Zown API involves getting the template and zown managers from the plugin and then using interfaces for zown, template, configuration, etc. There are also several hooks in development to assist.

### Important Classes / Interfaces

`com.goodformentertainment.canary.zown`
* `ZownPlugin` For static methods to get template and zown managers.

`com.goodformentertainment.canary.zown.api`
* `IConfigurable` Classes which implement IConfigurable contain an IConfiguration.
* `IConfiguration` A Configuration is a composition object that contains configuration information. This Configuration includes things like owner permissions, flags, exclusions and command restrictions. Additionally, it implements Cloneable to make copies of this Configuration.
* `ITemplate` A Template is a named object that contains a Configuration. It represents a reusable Configuration that may be shared by and inherited from many Zowns. A Template is aware of which Zowns inherit from it as well.
* `ITemplateManager` A TemplateManager manages a Collection of Templates.
* `IZown` A Zown is an object that specifies a discrete three-dimensional location in the World. It can inherit Configuration from a Template, override that template, or define its own Configuration. A Zown has owner and member Players and may specify entry restrictions for Players.
* `IZownManager` A ZownManager manages a Collection of Zowns.
* `Point` A Point is a discrete block location within a World.

`com.goodformentertainment.canary.zown.api.hook`
* `PlayerZownEntry`
* `PlayerZownExit`
* `ZownCreated`
* `ZownDestroyed`

### Template Manager
`ZownPlugin.getTemplateManager()`

The template manager lets you manage and retrieve the templates that exist in Zown. Templates are universal and span all worlds, and their names must be unique.

* `Collection<? extends ITemplate> getTemplates();` Get a Collection of all of the registered Templates in this manager.
* `ITemplate getTemplate(String name);` Get a Template by name that is registered in this manager.
* `ITemplate copyTemplate(String fromTemplate, String name);` Copies an existing Template to a new Template.
* `ITemplate createTemplate(String name);` Creates a new Template in this manager.
* `boolean removeTemplate(String name);` Removes a Template from this manager.
* `boolean renameTemplate(String oldName, String newName);` Renames a Template in this manager.
* `boolean saveTemplateConfiguration(String name);` Saves a Template to the database. This can be used to persist configuration changes.

### Zown Manager
`ZownPlugin.getZownManager()`

The zown manager lets you manage and retrieve the zowns that exist in a particular world. Zowns must have a unique name within that world.

* `void loadZowns(World world);` Loads the Zowns from the database for the specified World.
* `void unloadZowns(World world);` Unloads the Zowns for the specified World. Does not automatically save the Zowns.
* `Tree<? extends IZown> getZown(World world);` Gets the top-level World Tree of Zowns for the specified World.
* `Tree<? extends IZown> getZown(World world, String name);` Gets the named Tree of Zowns for the specified World.
* `Tree<? extends IZown> getZown(Location location);` Gets the Tree of Zowns for the specified Location.
* `Tree<? extends IZown> createZown(World world, String name, ITemplate template, Point p1, Point p2);` Create a new Zown.
* `Tree<? extends IZown> createZown(World world, String name, ITemplate template, Point p1, Point p2, Player player);`  Create a new Zown with the context of Player.
* `boolean removeZown(World world, String name);` Remove the named Zown and it's children Zowns from the specified World.
* `boolean removeZown(World world, String name, Player player);` Remove the named Zown and it's children Zowns from the specified World with the context of Player.
* `boolean renameZown(World world, String oldName, String newName);` Rename the specified Zown in the specified World.
* `boolean renameZown(World world, String oldName, String newName, Player player);` Rename the specified Zown in the specified World with the context of Player.
* `boolean resizeZown(World world, String name, Point p1, Point p2);` Resize the specified Zown to the new bounding Points.
* `boolean resizeZown(World world, String name, Point p1, Point p2, Player player);` Resize the specified Zown to the new bounding Points with the context of Player.
* `boolean applyTemplate(World world, String name, ITemplate template);` Applies a Template to a Zown, overwriting any current Configuration on the Zown.
* `boolean saveZownConfiguration(World world, String name);` Save this Zown and its Configuration to the database.