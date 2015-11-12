### Main-Class

Each plugin should consist of a `Plugin` base class which derives from `BasePlugin`. This is the default `Plugin.py` from the Plugin Prefab:

```python
# Load the plugin api
from .. import *

# Load your additional plugin classes here, if required

class Plugin(BasePlugin):

    def __init__(self, pipeline):
        BasePlugin.__init__(self, pipeline)

    @PluginHook("on_stage_setup"):
    def setup_stages(self):
        """ This method gets called when the pipeline setups the render
        stages. You should create your custom stages here """

    @PluginHook("on_pipeline_created")
    def on_created(self):
        """ This method gets called after the pipeline finished the setup,
        and is about to start rendering """

    @SettingChanged("some_setting")
    def update_some_setting(self):
        """ This method gets called when the setting "some_setting"
        of your plugin gets called. You should do all work to update required
        inputs etc. yourself. """
```

### Hooks

Each plugin can specify hooks it would like to bind to. When a hook gets triggered, your function bound to that hook will get called. You can find a list of hooks here: [Plugin Hooks](Plugin Hooks). 
Binding to a hook looks like this:

```python
@PluginHook("hook_name")
def my_method(self):
    # Do something
    pass
```

### Setting changes

When a setting gets changed, which is marked as `runtime` or `shader_runtime` (see [Plugin Configuration](Plugin Configuration)), you can specify a custom handler which gets called then. For example, to bind to the setting "my_setting", you would use:

```python
@SettingChanged("my_setting")
def my_method(self):
    # Do some work here, e.g. update shader inputs and so on
    pass
```




