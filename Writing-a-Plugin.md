Writing new plugins for deen should be fairly simple. Each plugin must be a subclass of `DeenPlugin`. The following example plugin (available in `tests/example_plugin.py`) must put in `plugins/codecs/example.py`:

```python
import sys

from .. import DeenPlugin


class DeenPluginExample(DeenPlugin):
    name = 'example'
    display_name = 'Example Plugin'
    aliases = ['ex',
               'myexampleplugin']

    def __init__(self):
        super(DeenPluginExample, self).__init__()

    @staticmethod
    def prerequisites():
        if sys.version_info.major < 3 or \
                (sys.version_info.major == 3 and
                         sys.version_info.minor < 4):
            return False
        else:
            return True

    def process(self, data):
        super(DeenPluginExample, self).process(data)
        try:
            data = data + b'EXAMPLEPLUGINSTUFF'
        except Exception as e:
            self.error = e
        return data

    def unprocess(self, data):
        super(DeenPluginExample, self).unprocess(data)
        if data.endswith(b'EXAMPLEPLUGINSTUFF'):
            data = data[:-18]
        return data
```
In order to use the plugin, it has to be imported in the codecs module (`plugins/codecs/__init__.py`):

```python
from .example import DeenPluginExample
```
### Plugin Metadata

The following three class variables should be set for a plugin:

* `name` (required): The internal plugin name. It should be a short, distinctive name that is unique.
* `display_name` (required): The name of the module that will be displayed in the GUI.
* `aliases` (optional): A list of alias names for the plugin. This can be used to make a plugin available via shorter names. E.g. the Base64 plugin is available via *base64* but has an alias *b64*:

```bash
deen -p base64 -d testdata
```
is the same as:
```bash
deen -p b64 -d testdata
```

### prerequisite()

The `prerequisite()` function will be called when deen loads the plugins. It allows plugins to check whether the plugin can run in the current environment. The example plugin above uses this function to check if the current Python version is at least 3.4. If this requirement is not met, the plugin will not be available.
This can also be used for plugins that require third party modules that might not be available.

### process()

The `process()` function applies the plugin functionality to the input. For codecs it represents encode and for compressions it's compress. Every plugin must have a `process()` function.

### unprocess()

The `unprocess()` function is the counterpart of `process()`. It is e.g. decode or uncompress for codecs and compressions. However, some modules like hashs will not have an `unprocess()` function because their functionality is not (easily) reversible.

## Plugin Categories

Plugins are split into the following modules:

* codecs
* compressions
* formatters
* hashs
* misc

Each plugin must be a submodule of  one of these modules. `codecs` and `compressions` will be able to process and unprocess data. Hashs and Miscellaneous plugins will only be able to process data, but in the GUI the result will be displayed in a new window below the source window. In contrast, Formatters will reformat the data in a corresponding window and will put the reformatted data back to the original window.