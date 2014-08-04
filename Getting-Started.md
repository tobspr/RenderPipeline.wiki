Using the Render Pipeline only requires a few steps to setup:

### Initializing the Pipeline

**After** creating the ShowBase, you have to insert the following lines to initialize the Pipeline in your ShowBase instance:

    self.renderPipeline = RenderingPipeline(self)
    self.renderPipeline.loadSettings("pipeline.ini")
    self.renderPipeline.create()

You can find a sample pipeline.ini in the repository, right [here](https://github.com/tobspr/RenderPipeline/blob/master/Config/pipeline.ini). This file contains all relevant
settings for the pipeline, and is explained here: [Configuring the Pipeline](Configuring-the-Pipeline)

The pipeline needs a temporary directory for writing the shader cache. The default write directory is "temp/". However, if the application does not have write access to that directory, you should pass a writeable directory path with:

    self.renderPipeline.getMountManager().setWritePath(writeDirectory)

You can use tempfile.mkdtemp for example. When calling `renderPipeline.destroy()`, the writeDirectory will be removed from disk. So always point it to an empty directory! 

If the RenderPipeline files are not in your applications directory, you can set the pipeline base path with:

    self.renderPipeline.getMountManager().setBasePath(pipelinePath)


### Custom shaders

The Pipeline uses Physically Based Shading (todo: Add link to wiki page). Your shaders have to output 4 constraints: metallic, roughness, specular, baseColor. You can find a very well explanation of them at the documentation of the UnrealEngine 4 [here](https://docs.unrealengine.com/latest/INT/Engine/Rendering/Materials/PhysicallyBased/index.html).

When you don't need any special features, you can just use the Default Shader, which you can get with `renderPipeline.getDefaultObjectShader(tesselation=False)`. Your object should have the textures and materials applied like in [Exporting from Blender](Exporting-from-Blender).
 
Otherwise the pipeline already provides a bunch of functions which simplify the material handling. You can have a look at the default fragment shader [DefaultShader.fragment](https://github.com/tobspr/RenderPipeline/blob/master/Shader/DefaultObjectShader/fragment.glsl), which should be pretty self explanatory. Your shader also has to set the position and normal in **world** space, also velocity, you can find a basic vertex shader [here](https://github.com/tobspr/RenderPipeline/blob/master/Shader/DefaultObjectShader/vertex.glsl).

### Adding Lights

In order to make your objects visible, you have to add some lights. You can find a list of supported lights here: [Lights](Lights). For the beginning, a simple PointLight will do it:

    sampleLight = PointLight() 
    sampleLight.setRadius(400.0)
    sampleLight.setColor(Vec3(1))
    sampleLight.setPos(Vec3(10,10,10))
    self.renderPipeline.addLight(sampleLight)


You can find more information about lights and enabling shadows here (todo: link lights page).




