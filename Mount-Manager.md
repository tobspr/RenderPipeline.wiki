The mount manager manages the pipeline filesystem, and takes care of locating the shaders and allocating the temporary directories.

### Setting the base path

You can set a base path, in case the pipeline was not installed in your root directory. You can do this with
```python
self.renderPipeline.getMountManager().setBasePath("root_directory/")
```

You can pass a relative or an absolute path. `root_directory` should point to the directory where `Shader` and  `Data` are contained.

### Setting the temporary path

By default, the temporary directory is `<basePath>/temp/`. In that directory the shader cache and other temporary pipeline files will be stored. However, if your application does not have write permission to that directory, the pipeline will fail to load. You can set the write directory with
```python
self.renderPipeline.getMountManager().setWritePath("write_directory/")
```

**Important:** The pipeline will *not* delete the write path! Your application has to take care of cleaning it after closing, e.g:

```python
import atexit
import tempfile
import shutil
# ...
writeDirectory = tempfile.mkdtemp(prefix='Pipeline-tmp')
self.renderPipeline.getMountManager().setWritePath(writeDirectory)
atexit.register(shutil.rmtree, writeDirectory)
```

