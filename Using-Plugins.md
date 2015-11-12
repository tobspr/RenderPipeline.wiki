## Enabling/Disabling Plugins
Using plugins in the pipeline is pretty straightforward.
The list of enabled plugins is stored in `Config/plugins.yaml`.
To disable a plugin, add a `#` infront of the line, this will comment that line and thus prevent the
pipeline from loading that plugin. To enable it again, just remove the `#`.

## Configuring Plugins

Right now there is no way to configure plugins. A plugin configurator GUI is planned tho.