Using the Render Pipeline only requires a few steps to setup:

### 1. Getting an up-to-date Panda3D build

For the pipeline you need a recent Panda3D build, go and grab it [here](https://github.com/panda3d/panda3d). When
you successfully compiled it, head over to the next step. In case you have trouble compiling it, you can always ask or help on the forums or the panda3d irc!

### 2. Getting the Pipeline

You should download the latest version from github. Either clone the repositority or use the "Download ZIP" button. Notice that sometimes I might commit unstable features (I try not to), so in case it is not working it might be worth trying an older commit.

### 3. Installing the Pipeline

**This applies to the refactoring_beta branch only! If you are using the master branch, skip this**.


Place the pipeline in a subfolder of your project, e.g. `RenderPipeline/`, then run the `setup.py`. You can now load the pipeline in your program, see below.

### 4. Initializing the Pipeline

You can find a code-snippet showing how to initialize the pipeline here: [Sample-01](https://github.com/tobspr/RenderPipeline/blob/master/Samples/01-Simple/main.py)

The sample shows the basic code required to run the pipeline. In the most cases, you want to store the pipeline in a subfolder, check out [Mount Manager](Mount-Manager) to find out how to adjust the paths.

### 5. Adding Lights

**Notice: If you are using the master branch instead of the refactoring branch, you have to use `camelCase` instead of `under_score`, e.g. `setRadius` instead of `set_radius`.**

In order to make your objects visible, you have to add some lights. You can find a list of supported lights at the [Lights](Lights) page, also more detailed information how to create a light. For now, a simple PointLight will do it:

    sampleLight = PointLight() 
    sampleLight.set_radius(400.0)
    sampleLight.set_color(1, 1, 1))
    sampleLight.set_pos(10,10,10))
    self.renderPipeline.add_light(sampleLight)

Thats it! Make sure you don't do `from panda3d.core import *` since panda also has a class called PointLight!