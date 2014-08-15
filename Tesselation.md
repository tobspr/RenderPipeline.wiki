The pipeline supports OpenGL 4.0 Tesselation. You can fetch a sample tesselation shader from the pipeline with
`self.renderPipeline.getDefaultObjectShader(tesselation=True)`. 

If you want to create your own tesselation shaders, have a look at the sources of the default tesselation shaders, located [here](https://github.com/tobspr/RenderPipeline/tree/master/Shader/DefaultObjectShader).

**Important:** Every mesh which has a tesselation shader needs to get converted to patches first. Otherwise you will get a lot of `GL_INVALID_OPERATION`. You can convert your geometry to patches with a simple function like this:

```python
def convertToPatches(model):
    for node in model.find_all_matches("**/+GeomNode"):
        geom_node = node.node()
        num_geoms = geom_node.get_num_geoms()
        for i in range(num_geoms):
            geom_node.modify_geom(i).make_patches_in_place()
```