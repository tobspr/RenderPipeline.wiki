Using the Render Pipeline only requires a few steps to setup. 

### Initializing the Pipeline

You can find a code-snippet showing how to initialize the pipeline here: [Sample-01](https://github.com/tobspr/RenderPipeline/blob/master/Samples/01-Simple/main.py)

The pipeline expects a `pipeline.ini` file, which stores the most relevant options. You can find a sample pipeline.ini in the repository, right [here](https://github.com/tobspr/RenderPipeline/blob/master/Config/pipeline.ini). This file contains all relevant
settings for the pipeline, and is explained here: [Configuring the Pipeline](Configuring-the-Pipeline)

If you did not install the pipeline in your application directory, or don't have write permissions to the pipeline directory, see [Mount Manager](Mount-Manager) to set the base path.

### Adding Lights

In order to make your objects visible, you have to add some lights. You can find a list of supported lights here: [Lights](Lights). For the beginning, a simple PointLight will do it:

    sampleLight = PointLight() 
    sampleLight.setRadius(400.0)
    sampleLight.setColor(Vec3(1))
    sampleLight.setPos(Vec3(10,10,10))
    self.renderPipeline.addLight(sampleLight)


You can find more information about lights and enabling shadows [here](Lights).




