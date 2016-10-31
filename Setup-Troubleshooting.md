## Requirements check

If the step 'Checking requirements' fails, this might have the following reasons:

- Your GPU does not support compute shaders
    - On Windows, make sure you have the newest drivers. If you already have, your GPU might just not support them
    - On Linux, try different drivers, the default drivers lack support for newer OpenGL features

## Downloading module builder

If the step 'Downloading the module builder ...' fails, this might have the following resasons:

- No or bad internet connection
- No write permissions to the render pipeline folder
- Can not reach github

Try checking your internet connection and then rerun the setup.


## Building the native code

When building the native code fails, check out this page: [Building the C++ Modules](https://github.com/tobspr/RenderPipeline/wiki/Building%20the%20CPP%20Modules#requirements-for-building-the-c-modules)

## Extracting txo files

When the step `Extracting txo files` fails, this might have the following reasons:

- No write permissions to the render pipeline folder




