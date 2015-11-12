## Enabling/Disabling Plugins
Using plugins in the pipeline is pretty straightforward.
The list of enabled plugins is stored in `Config/plugins.yaml`.
To disable a plugin, add a `#` infront of the line, this will comment that line and thus prevent the
pipeline from loading that plugin. To enable it again, just remove the `#`.

## Configuring Plugins

To configure the plugins, just run the Plugin Configurator which can be found in `Toolkit/PluginConfigurator/`:

![Plugin Configurator](http://fs5.directupload.net/images/151112/6o5m3knl.png)