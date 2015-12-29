This page lists the already implemented Features, the features to be implemented, and the TODO list:

## Features
- **Full deferred rendering**
- **Physically based shading**
- **Directional shadows with PSSM**
- **Atmospheric scattering supporting different scattering models**
   - Eric Bruneton
   - Hosek & Wilkie
- **Screen space ambient occlusion:**
   - SSAO
   - SSVO
   - HBAO
   - AlchemyAO
   - UE4AO (Modified AlchemyAO as proposed in UE)
- **Bloom**
- **Color correction:**
   - Tonemapping with many operators:
      - Reinhard (Luminance and Color based)
      - Uncharted 2
      - Exponential
   - Dynamic Exposure
   - Film grain
   - Vignetting
   - Chromatic Aberration
   - Color LUT


## To be implemented
- Voxel Cone Tracing (for GI + specular reflections)

## TODO

This is my personal todo-list on stuff I want to get done:
- PointLight shadows
- SpotLight shadow map filtering
- Support for lights attached to node paths
