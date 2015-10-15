The effects system was introduced to make creating custom shaders easier. An effect file uses builtin  emplates and injects shader code at predefined "hooks". That way the effects are compatible with different pipeline versions, even if the template code changes.

Each effect is a yaml file, containing information which shader templates to use and shader code to be injected into the hooks. The default effect file looks like this:

```yaml
Vertex:
    template: default

Fragment.GBuffer:
    template: default

Fragment.Shadows:
    template: default

Fragment.Voxelize:
    template: default
```

This is the simples possible effect, and it does nothing more than including all the default templates. You can find the templates in `Shader/Templates/`. As you can see, there are 4 sections, containing the definition for the vertex shader, and 3 stages, namely the G-Buffer stage, the stage used for rendering shadows, and the stage used to voxelize the scene. The vertex shader is shared for all stages.



