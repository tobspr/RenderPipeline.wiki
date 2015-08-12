Using the Render Pipeline only requires a few steps to setup. 

### Initializing the Pipeline

You can find a code-snippet showing how to initialize the pipeline here: [Sample-01](https://github.com/tobspr/RenderPipeline/blob/master/Samples/01-Simple/main.py)

The sample shows the basic code required to run the pipeline. In the most cases, you want to store the pipeline in a subfolder, check out [Mount Manager](Mount-Manager) to find out how to adjust the paths.

### Adding Lights

In order to make your objects visible, you have to add some lights. You can find a list of supported lights at the [Lights](Lights) page, also more detailed information how to create a light. For now, a simple PointLight will do it:

    sampleLight = PointLight() 
    sampleLight.setRadius(400.0)
    sampleLight.setColor(1, 1, 1))
    sampleLight.setPos(10,10,10))
    self.renderPipeline.addLight(sampleLight)

Thats it! Make sure you don't do `from panda3d.core import *` since panda also has a class called PointLight!