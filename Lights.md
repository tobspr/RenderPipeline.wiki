There are several light types in the Pipeline. All lights share some properties:

```python
light.set_position(Vec3 position)  /or/  light.set_position(float x, float y, float z)
light.set_color(Vec3 color)  /or/  light.set_color(float r, float g, float b)
light.set_ies_profile(int ies_profile)
```

### Light position

The light position specified the lights position in world space. (TODO: Add support for lights attached to node paths).

### Light color

The light color controls the appearance of the light. A value of `(1.0, 1.0, 1.0)` means plain white. Notice you can use colors way over 1.0, for example `(7.0,6.0,6.5)`.

### IES Profile

See [IES Profiles](IES Profiles).


# Light Types


## PointLight

This is a radial light positioned at a point. Point Lights have an additional radius and inner radius property, which can be set with:
```python
light.set_radius(float radius)
light.set_inner_radius(float inner_radius)
```

The radius controls the maximum distance in world space, which the light affects. The inner radius controls the size of the light, for point lights this is 0.0, but if you want to have area spherical lights, set this to a value greater than zero.

## SpotLight


--- 

More will follow 