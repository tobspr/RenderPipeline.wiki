The pipeline supports OpenGL 4.0 Tesselation. In order to use tesselation, you have to create an [Effect](Effects)
which uses tesselation.

**Important:** Every mesh which has a tesselation shader needs to get converted to patches first. Otherwise you will get a lot of `GL_INVALID_OPERATION`. You can convert your geometry to patches by using a helper function provided by the pipeline:

```python
self.renderPipeline.convert_to_patches(myModel)
```