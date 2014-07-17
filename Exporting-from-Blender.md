This pipeline uses Physically Based Shading. In order to create your materials properly in Blender, there are a few important things:

First, **every** material has 4 or 5 textures, in the following order:

0. Diffuse
1. Normal
2. Specular
3. Roughness
4. Displace (Optional)

It is important that you don't skip any of the slots, as the indices change then! If you have a material which does not require a normal texture for example, setup an empty texture for it. There are empty textures included in the pipeline at Data/Textures/EmptyXXXTexture.png. It could look like this then:

![Material with no real assigned textures](http://s7.directupload.net/images/140717/t8rtu3nv.png)

You should use the empty textures provided by the pipeline. Remember to use UV-Mapped coordinates for **all** textures, otherwise yabee can't export them properly.

