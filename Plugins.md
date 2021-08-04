`api-router` has a rudimentary plugin system that supports plugin route additions and custom commands that can be registered to the application console. The related classes are defined [here](https://github.com/peacefulcraft-network/api-router/tree/main/src/api). Our test suite contains a [very rudimentary plugin](https://github.com/peacefulcraft-network/api-router/blob/main/test/src/api/DummyPlugin.php) that provides a route and a console command.

**Name Collisions**\
Note that routes and commands are prefixed to avoid collisions between first-party resources and other plugin resources. The prefix is set via the `getPrefix(): string {}` method  in your main plugin class. If an empty string is provided, the default is `strtolower((new ReflectionClass(YourPlugin::class))->getShortName());`

### Using a plugin
```php
<?php
$Application = new Application();
$Application->usePlugin(new MainPluginClass());
?>
```

### Creating plugins
```php
<?php
<?php namespace ...
use net\peacefulcraft\apirouter\api\ApplicationCommandProvider;
use net\peacefulcraft\apirouter\api\ApplicationRouteProvider;

class ExamplePlugin implements ApplicationRouteProvider, ApplicationCommandProvider {
  /**
    See the interface doc-blocks for a description of what their required methods do.
    A plugin can implement 1 or both of the provided interfaces. Technically a plugin
    can implement the super interface ApplicationPlugin, though you will likely need to
    register routes and or commands.

    https://github.com/peacefulcraft-network/api-router/tree/main/src/api

    Plugins [auto]load | require | include any other files they need. Use the Application*Provider
    as the entry point supplied to the Application and integrate your other resources per your
    conventions.
  */
}

?>
```