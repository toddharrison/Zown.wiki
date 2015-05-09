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

### Zown Manager
`ZownPlugin.getZownManager()`
