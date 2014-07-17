Using the Render Pipeline only requires a few steps to setup:

### Initializing the Pipeline

**After** creating the ShowBase, you have to insert the following lines to initialize the Pipeline in your ShowBase instance:

    self.renderPipeline = RenderingPipeline(self)
    self.renderPipeline.loadSettings("pipeline.ini")
    self.renderPipeline.create()


You can find a sample pipeline.ini in the repository, right [here](https://github.com/tobspr/RenderPipeline/blob/master/pipeline.ini). This file contains all relevant
settings for the pipeline, and is explained here: [Configuring the Pipeline](Configuring-the-Pipeline)

### Modifying your shaders

The Pipeline uses Physically Based Shading (todo: Add link to wiki page). Your shaders have to output 4 constraints: metallic, roughness, specular, baseColor. You can find a very well explanation of them at the documentation of the UnrealEngine 4 [here](https://docs.unrealengine.com/latest/INT/Engine/Rendering/Materials/PhysicallyBased/index.html).

The pipeline already provides a bunch of functions which simplify the material handling. You can have a look at the default shader [here](https://github.com/tobspr/RenderPipeline/blob/master/Shader/DefaultObjectShader.fragment), which should be pretty self explanatory. Your shader also has to set the position and normal in **world** space, you can find an example vertex shader [here](https://github.com/tobspr/RenderPipeline/blob/master/Shader/DefaultObjectShader.vertex).

### Adding Lights

In order to make your objects visible, you have to add some lights. You can find a list of supported lights here (todo: link lights page). For the beginning, a simple PointLight will do:

    sampleLight = PointLight() 
    sampleLight.setRadius(40.0)
    sampleLight.setColor(Vec3(1))
    sampleLight.setPos(Vec3(10,10,10))
    self.renderPipeline.addLight(sampleLight)


You can find more information about lights and enabling shadows here (todo: link lights page).




