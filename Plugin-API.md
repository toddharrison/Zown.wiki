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

### Zown Manager
`ZownPlugin.getZownManager()`

The zown manager lets you manage and retrieve the zowns that exist in a particular world. Zowns must have a unique name within that world.
