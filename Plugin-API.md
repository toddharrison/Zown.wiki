## Configure Dependency on Zown

In the Canary.inf file in your plugin, add the following:

`dependencies=Zown`

## Add Maven Dependency

In your pom.xml add the following dependency:

    <dependency>
        <groupId>com.eharrison.canary</groupId>
        <artifactId>zown</artifactId>
        <version>0.0.1</version>
        <scope>provided</scope>
    </dependency>

Zown is not currently hosted anywhere, so you will have to manually add it to your local maven repository.

## Using the Zown API

### Template Manager
`ZownPlugin.getTemplateManager()`

The template manager lets you manage and retrieve the templates that exist in Zown. Templates are universal and span all worlds, and their names must be unique.

* `Collection<? extends ITemplate> getTemplates();` Get a Collection of all of the registered Templates in this manager.
* `ITemplate getTemplate(String name);` Get a Template by name that is registered in this manager.
* `ITemplate createTemplate(String name);` Creates a new Template in this manager.
* `boolean removeTemplate(String name);` Removes a Template from this manager.
* `boolean renameTemplate(String oldName, String newName);` Renames a Template in this manager.
* `boolean saveTemplateConfiguration(String name);` Saves a Template to the database. This can be used to persist configuration changes.

### Zown Manager
`ZownPlugin.getZownManager()`

The zown manager lets you manage and retrieve the zowns that exist in a particular world. Zowns must have a unique name within that world.
