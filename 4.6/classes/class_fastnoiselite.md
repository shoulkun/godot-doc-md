:::::::: document
  ------------- ------
  github_url:   hide
  ------------- ------

::::::: {#fastnoiselite .section}
[]{#class-fastnoiselite}

# FastNoiseLite

**Inherits:** :ref:\`Noise\<class_Noise\>\` **\<**
:ref:\`Resource\<class_Resource\>\` **\<**
:ref:\`RefCounted\<class_RefCounted\>\` **\<**
:ref:\`Object\<class_Object\>\`

Generates noise using the FastNoiseLite library.

::: {#description .classref-introduction-group .section}
## Description

This class generates noise using the FastNoiseLite library, which is a
collection of several noise algorithms including Cellular, Perlin,
Value, and more.

Most generated noise values are in the range of [`[-1,`{.docutils
.literal}](.pre)` 1]`{.docutils .literal}, but not always. Some of the
cellular noise algorithms return results above `1`{.docutils .literal}.
:::

::: {#properties .classref-reftable-group .section}
## Properties

  ---------------------------------------------------------------------------------- -------------------------------------------------------------------------------------------------------- ----------------------------------------
  :ref:\`CellularDistanceFunction\<enum_FastNoiseLite_CellularDistanceFunction\>\`   :ref:\`cellular_distance_function\<class_FastNoiseLite_property_cellular_distance_function\>\`           `0`{.docutils .literal}
  :ref:\`float\<class_float\>\`                                                      :ref:\`cellular_jitter\<class_FastNoiseLite_property_cellular_jitter\>\`                                 `1.0`{.docutils .literal}
  :ref:\`CellularReturnType\<enum_FastNoiseLite_CellularReturnType\>\`               :ref:\`cellular_return_type\<class_FastNoiseLite_property_cellular_return_type\>\`                       `1`{.docutils .literal}
  :ref:\`float\<class_float\>\`                                                      :ref:\`domain_warp_amplitude\<class_FastNoiseLite_property_domain_warp_amplitude\>\`                     `30.0`{.docutils .literal}
  :ref:\`bool\<class_bool\>\`                                                        :ref:\`domain_warp_enabled\<class_FastNoiseLite_property_domain_warp_enabled\>\`                         `false`{.docutils .literal}
  :ref:\`float\<class_float\>\`                                                      :ref:\`domain_warp_fractal_gain\<class_FastNoiseLite_property_domain_warp_fractal_gain\>\`               `0.5`{.docutils .literal}
  :ref:\`float\<class_float\>\`                                                      :ref:\`domain_warp_fractal_lacunarity\<class_FastNoiseLite_property_domain_warp_fractal_lacunarity\>\`   `6.0`{.docutils .literal}
  :ref:\`int\<class_int\>\`                                                          :ref:\`domain_warp_fractal_octaves\<class_FastNoiseLite_property_domain_warp_fractal_octaves\>\`         `5`{.docutils .literal}
  :ref:\`DomainWarpFractalType\<enum_FastNoiseLite_DomainWarpFractalType\>\`         :ref:\`domain_warp_fractal_type\<class_FastNoiseLite_property_domain_warp_fractal_type\>\`               `1`{.docutils .literal}
  :ref:\`float\<class_float\>\`                                                      :ref:\`domain_warp_frequency\<class_FastNoiseLite_property_domain_warp_frequency\>\`                     `0.05`{.docutils .literal}
  :ref:\`DomainWarpType\<enum_FastNoiseLite_DomainWarpType\>\`                       :ref:\`domain_warp_type\<class_FastNoiseLite_property_domain_warp_type\>\`                               `0`{.docutils .literal}
  :ref:\`float\<class_float\>\`                                                      :ref:\`fractal_gain\<class_FastNoiseLite_property_fractal_gain\>\`                                       `0.5`{.docutils .literal}
  :ref:\`float\<class_float\>\`                                                      :ref:\`fractal_lacunarity\<class_FastNoiseLite_property_fractal_lacunarity\>\`                           `2.0`{.docutils .literal}
  :ref:\`int\<class_int\>\`                                                          :ref:\`fractal_octaves\<class_FastNoiseLite_property_fractal_octaves\>\`                                 `5`{.docutils .literal}
  :ref:\`float\<class_float\>\`                                                      :ref:\`fractal_ping_pong_strength\<class_FastNoiseLite_property_fractal_ping_pong_strength\>\`           `2.0`{.docutils .literal}
  :ref:\`FractalType\<enum_FastNoiseLite_FractalType\>\`                             :ref:\`fractal_type\<class_FastNoiseLite_property_fractal_type\>\`                                       `1`{.docutils .literal}
  :ref:\`float\<class_float\>\`                                                      :ref:\`fractal_weighted_strength\<class_FastNoiseLite_property_fractal_weighted_strength\>\`             `0.0`{.docutils .literal}
  :ref:\`float\<class_float\>\`                                                      :ref:\`frequency\<class_FastNoiseLite_property_frequency\>\`                                             `0.01`{.docutils .literal}
  :ref:\`NoiseType\<enum_FastNoiseLite_NoiseType\>\`                                 :ref:\`noise_type\<class_FastNoiseLite_property_noise_type\>\`                                           `1`{.docutils .literal}
  :ref:\`Vector3\<class_Vector3\>\`                                                  :ref:\`offset\<class_FastNoiseLite_property_offset\>\`                                                   `Vector3(0, 0, 0)`{.docutils .literal}
  :ref:\`int\<class_int\>\`                                                          :ref:\`seed\<class_FastNoiseLite_property_seed\>\`                                                       `0`{.docutils .literal}
  ---------------------------------------------------------------------------------- -------------------------------------------------------------------------------------------------------- ----------------------------------------
:::

------------------------------------------------------------------------

::: {#enumerations .classref-descriptions-group .section}
## Enumerations

enum **NoiseType**: :ref:\`🔗\<enum_FastNoiseLite_NoiseType\>\`

:ref:\`NoiseType\<enum_FastNoiseLite_NoiseType\>\` **TYPE_VALUE** =
`5`{.docutils .literal}

A lattice of points are assigned random values then interpolated based
on neighboring values.

:ref:\`NoiseType\<enum_FastNoiseLite_NoiseType\>\` **TYPE_VALUE_CUBIC**
= `4`{.docutils .literal}

Similar to value noise
(:ref:\`TYPE_VALUE\<class_FastNoiseLite_constant_TYPE_VALUE\>\`), but
slower. Has more variance in peaks and valleys.

Cubic noise can be used to avoid certain artifacts when using value
noise to create a bumpmap. In general, you should always use this mode
if the value noise is being used for a heightmap or bumpmap.

:ref:\`NoiseType\<enum_FastNoiseLite_NoiseType\>\` **TYPE_PERLIN** =
`3`{.docutils .literal}

A lattice of random gradients. Their dot products are interpolated to
obtain values in between the lattices.

:ref:\`NoiseType\<enum_FastNoiseLite_NoiseType\>\` **TYPE_CELLULAR** =
`2`{.docutils .literal}

Cellular includes both Worley noise and Voronoi diagrams which creates
various regions of the same value.

:ref:\`NoiseType\<enum_FastNoiseLite_NoiseType\>\` **TYPE_SIMPLEX** =
`0`{.docutils .literal}

As opposed to
:ref:\`TYPE_PERLIN\<class_FastNoiseLite_constant_TYPE_PERLIN\>\`,
gradients exist in a simplex lattice rather than a grid lattice,
avoiding directional artifacts. Internally uses FastNoiseLite\'s
OpenSimplex2 noise type.

:ref:\`NoiseType\<enum_FastNoiseLite_NoiseType\>\`
**TYPE_SIMPLEX_SMOOTH** = `1`{.docutils .literal}

Modified, higher quality version of
:ref:\`TYPE_SIMPLEX\<class_FastNoiseLite_constant_TYPE_SIMPLEX\>\`, but
slower. Internally uses FastNoiseLite\'s OpenSimplex2S noise type.

------------------------------------------------------------------------

enum **FractalType**: :ref:\`🔗\<enum_FastNoiseLite_FractalType\>\`

:ref:\`FractalType\<enum_FastNoiseLite_FractalType\>\` **FRACTAL_NONE**
= `0`{.docutils .literal}

No fractal noise.

:ref:\`FractalType\<enum_FastNoiseLite_FractalType\>\` **FRACTAL_FBM** =
`1`{.docutils .literal}

Method using Fractional Brownian Motion to combine octaves into a
fractal.

:ref:\`FractalType\<enum_FastNoiseLite_FractalType\>\`
**FRACTAL_RIDGED** = `2`{.docutils .literal}

Method of combining octaves into a fractal resulting in a \"ridged\"
look.

:ref:\`FractalType\<enum_FastNoiseLite_FractalType\>\`
**FRACTAL_PING_PONG** = `3`{.docutils .literal}

Method of combining octaves into a fractal with a ping pong effect.

------------------------------------------------------------------------

enum **CellularDistanceFunction**:
:ref:\`🔗\<enum_FastNoiseLite_CellularDistanceFunction\>\`

:ref:\`CellularDistanceFunction\<enum_FastNoiseLite_CellularDistanceFunction\>\`
**DISTANCE_EUCLIDEAN** = `0`{.docutils .literal}

Euclidean distance to the nearest point.

:ref:\`CellularDistanceFunction\<enum_FastNoiseLite_CellularDistanceFunction\>\`
**DISTANCE_EUCLIDEAN_SQUARED** = `1`{.docutils .literal}

Squared Euclidean distance to the nearest point.

:ref:\`CellularDistanceFunction\<enum_FastNoiseLite_CellularDistanceFunction\>\`
**DISTANCE_MANHATTAN** = `2`{.docutils .literal}

Manhattan distance (taxicab metric) to the nearest point.

:ref:\`CellularDistanceFunction\<enum_FastNoiseLite_CellularDistanceFunction\>\`
**DISTANCE_HYBRID** = `3`{.docutils .literal}

Blend of
:ref:\`DISTANCE_EUCLIDEAN\<class_FastNoiseLite_constant_DISTANCE_EUCLIDEAN\>\`
and
:ref:\`DISTANCE_MANHATTAN\<class_FastNoiseLite_constant_DISTANCE_MANHATTAN\>\`
to give curved cell boundaries.

------------------------------------------------------------------------

enum **CellularReturnType**:
:ref:\`🔗\<enum_FastNoiseLite_CellularReturnType\>\`

:ref:\`CellularReturnType\<enum_FastNoiseLite_CellularReturnType\>\`
**RETURN_CELL_VALUE** = `0`{.docutils .literal}

The cellular distance function will return the same value for all points
within a cell.

:ref:\`CellularReturnType\<enum_FastNoiseLite_CellularReturnType\>\`
**RETURN_DISTANCE** = `1`{.docutils .literal}

The cellular distance function will return a value determined by the
distance to the nearest point.

:ref:\`CellularReturnType\<enum_FastNoiseLite_CellularReturnType\>\`
**RETURN_DISTANCE2** = `2`{.docutils .literal}

The cellular distance function returns the distance to the
second-nearest point.

:ref:\`CellularReturnType\<enum_FastNoiseLite_CellularReturnType\>\`
**RETURN_DISTANCE2_ADD** = `3`{.docutils .literal}

The distance to the nearest point is added to the distance to the
second-nearest point.

:ref:\`CellularReturnType\<enum_FastNoiseLite_CellularReturnType\>\`
**RETURN_DISTANCE2_SUB** = `4`{.docutils .literal}

The distance to the nearest point is subtracted from the distance to the
second-nearest point.

:ref:\`CellularReturnType\<enum_FastNoiseLite_CellularReturnType\>\`
**RETURN_DISTANCE2_MUL** = `5`{.docutils .literal}

The distance to the nearest point is multiplied with the distance to the
second-nearest point.

:ref:\`CellularReturnType\<enum_FastNoiseLite_CellularReturnType\>\`
**RETURN_DISTANCE2_DIV** = `6`{.docutils .literal}

The distance to the nearest point is divided by the distance to the
second-nearest point.

------------------------------------------------------------------------

enum **DomainWarpType**:
:ref:\`🔗\<enum_FastNoiseLite_DomainWarpType\>\`

:ref:\`DomainWarpType\<enum_FastNoiseLite_DomainWarpType\>\`
**DOMAIN_WARP_SIMPLEX** = `0`{.docutils .literal}

The domain is warped using the simplex noise algorithm.

:ref:\`DomainWarpType\<enum_FastNoiseLite_DomainWarpType\>\`
**DOMAIN_WARP_SIMPLEX_REDUCED** = `1`{.docutils .literal}

The domain is warped using a simplified version of the simplex noise
algorithm.

:ref:\`DomainWarpType\<enum_FastNoiseLite_DomainWarpType\>\`
**DOMAIN_WARP_BASIC_GRID** = `2`{.docutils .literal}

The domain is warped using a simple noise grid (not as smooth as the
other methods, but more performant).

------------------------------------------------------------------------

enum **DomainWarpFractalType**:
:ref:\`🔗\<enum_FastNoiseLite_DomainWarpFractalType\>\`

:ref:\`DomainWarpFractalType\<enum_FastNoiseLite_DomainWarpFractalType\>\`
**DOMAIN_WARP_FRACTAL_NONE** = `0`{.docutils .literal}

No fractal noise for warping the space.

:ref:\`DomainWarpFractalType\<enum_FastNoiseLite_DomainWarpFractalType\>\`
**DOMAIN_WARP_FRACTAL_PROGRESSIVE** = `1`{.docutils .literal}

Warping the space progressively, octave for octave, resulting in a more
\"liquified\" distortion.

:ref:\`DomainWarpFractalType\<enum_FastNoiseLite_DomainWarpFractalType\>\`
**DOMAIN_WARP_FRACTAL_INDEPENDENT** = `2`{.docutils .literal}

Warping the space independently for each octave, resulting in a more
chaotic distortion.
:::

------------------------------------------------------------------------

::: {#property-descriptions .classref-descriptions-group .section}
## Property Descriptions

:ref:\`CellularDistanceFunction\<enum_FastNoiseLite_CellularDistanceFunction\>\`
**cellular_distance_function** = `0`{.docutils .literal}
:ref:\`🔗\<class_FastNoiseLite_property_cellular_distance_function\>\`

- \|void\| **set_cellular_distance_function**(value:
  :ref:\`CellularDistanceFunction\<enum_FastNoiseLite_CellularDistanceFunction\>\`)
- :ref:\`CellularDistanceFunction\<enum_FastNoiseLite_CellularDistanceFunction\>\`
  **get_cellular_distance_function**()

Determines how the distance to the nearest/second-nearest point is
computed.

------------------------------------------------------------------------

:ref:\`float\<class_float\>\` **cellular_jitter** = `1.0`{.docutils
.literal} :ref:\`🔗\<class_FastNoiseLite_property_cellular_jitter\>\`

- \|void\| **set_cellular_jitter**(value: :ref:\`float\<class_float\>\`)
- :ref:\`float\<class_float\>\` **get_cellular_jitter**()

Maximum distance a point can move off of its grid position. Set to
`0`{.docutils .literal} for an even grid.

------------------------------------------------------------------------

:ref:\`CellularReturnType\<enum_FastNoiseLite_CellularReturnType\>\`
**cellular_return_type** = `1`{.docutils .literal}
:ref:\`🔗\<class_FastNoiseLite_property_cellular_return_type\>\`

- \|void\| **set_cellular_return_type**(value:
  :ref:\`CellularReturnType\<enum_FastNoiseLite_CellularReturnType\>\`)
- :ref:\`CellularReturnType\<enum_FastNoiseLite_CellularReturnType\>\`
  **get_cellular_return_type**()

Return type from cellular noise calculations.

------------------------------------------------------------------------

:ref:\`float\<class_float\>\` **domain_warp_amplitude** =
`30.0`{.docutils .literal}
:ref:\`🔗\<class_FastNoiseLite_property_domain_warp_amplitude\>\`

- \|void\| **set_domain_warp_amplitude**(value:
  :ref:\`float\<class_float\>\`)
- :ref:\`float\<class_float\>\` **get_domain_warp_amplitude**()

Sets the maximum warp distance from the origin.

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **domain_warp_enabled** = `false`{.docutils
.literal}
:ref:\`🔗\<class_FastNoiseLite_property_domain_warp_enabled\>\`

- \|void\| **set_domain_warp_enabled**(value:
  :ref:\`bool\<class_bool\>\`)
- :ref:\`bool\<class_bool\>\` **is_domain_warp_enabled**()

If enabled, another FastNoiseLite instance is used to warp the space,
resulting in a distortion of the noise.

------------------------------------------------------------------------

:ref:\`float\<class_float\>\` **domain_warp_fractal_gain** =
`0.5`{.docutils .literal}
:ref:\`🔗\<class_FastNoiseLite_property_domain_warp_fractal_gain\>\`

- \|void\| **set_domain_warp_fractal_gain**(value:
  :ref:\`float\<class_float\>\`)
- :ref:\`float\<class_float\>\` **get_domain_warp_fractal_gain**()

Determines the strength of each subsequent layer of the noise which is
used to warp the space.

A low value places more emphasis on the lower frequency base layers,
while a high value puts more emphasis on the higher frequency layers.

------------------------------------------------------------------------

:ref:\`float\<class_float\>\` **domain_warp_fractal_lacunarity** =
`6.0`{.docutils .literal}
:ref:\`🔗\<class_FastNoiseLite_property_domain_warp_fractal_lacunarity\>\`

- \|void\| **set_domain_warp_fractal_lacunarity**(value:
  :ref:\`float\<class_float\>\`)
- :ref:\`float\<class_float\>\` **get_domain_warp_fractal_lacunarity**()

The change in frequency between octaves, also known as \"lacunarity\",
of the fractal noise which warps the space. Increasing this value
results in higher octaves, producing noise with finer details and a
rougher appearance.

------------------------------------------------------------------------

:ref:\`int\<class_int\>\` **domain_warp_fractal_octaves** =
`5`{.docutils .literal}
:ref:\`🔗\<class_FastNoiseLite_property_domain_warp_fractal_octaves\>\`

- \|void\| **set_domain_warp_fractal_octaves**(value:
  :ref:\`int\<class_int\>\`)
- :ref:\`int\<class_int\>\` **get_domain_warp_fractal_octaves**()

The number of noise layers that are sampled to get the final value for
the fractal noise which warps the space.

------------------------------------------------------------------------

:ref:\`DomainWarpFractalType\<enum_FastNoiseLite_DomainWarpFractalType\>\`
**domain_warp_fractal_type** = `1`{.docutils .literal}
:ref:\`🔗\<class_FastNoiseLite_property_domain_warp_fractal_type\>\`

- \|void\| **set_domain_warp_fractal_type**(value:
  :ref:\`DomainWarpFractalType\<enum_FastNoiseLite_DomainWarpFractalType\>\`)
- :ref:\`DomainWarpFractalType\<enum_FastNoiseLite_DomainWarpFractalType\>\`
  **get_domain_warp_fractal_type**()

The method for combining octaves into a fractal which is used to warp
the space.

------------------------------------------------------------------------

:ref:\`float\<class_float\>\` **domain_warp_frequency** =
`0.05`{.docutils .literal}
:ref:\`🔗\<class_FastNoiseLite_property_domain_warp_frequency\>\`

- \|void\| **set_domain_warp_frequency**(value:
  :ref:\`float\<class_float\>\`)
- :ref:\`float\<class_float\>\` **get_domain_warp_frequency**()

Frequency of the noise which warps the space. Low frequency results in
smooth noise while high frequency results in rougher, more granular
noise.

------------------------------------------------------------------------

:ref:\`DomainWarpType\<enum_FastNoiseLite_DomainWarpType\>\`
**domain_warp_type** = `0`{.docutils .literal}
:ref:\`🔗\<class_FastNoiseLite_property_domain_warp_type\>\`

- \|void\| **set_domain_warp_type**(value:
  :ref:\`DomainWarpType\<enum_FastNoiseLite_DomainWarpType\>\`)
- :ref:\`DomainWarpType\<enum_FastNoiseLite_DomainWarpType\>\`
  **get_domain_warp_type**()

The warp algorithm.

------------------------------------------------------------------------

:ref:\`float\<class_float\>\` **fractal_gain** = `0.5`{.docutils
.literal} :ref:\`🔗\<class_FastNoiseLite_property_fractal_gain\>\`

- \|void\| **set_fractal_gain**(value: :ref:\`float\<class_float\>\`)
- :ref:\`float\<class_float\>\` **get_fractal_gain**()

Determines the strength of each subsequent layer of noise in fractal
noise.

A low value places more emphasis on the lower frequency base layers,
while a high value puts more emphasis on the higher frequency layers.

------------------------------------------------------------------------

:ref:\`float\<class_float\>\` **fractal_lacunarity** = `2.0`{.docutils
.literal} :ref:\`🔗\<class_FastNoiseLite_property_fractal_lacunarity\>\`

- \|void\| **set_fractal_lacunarity**(value:
  :ref:\`float\<class_float\>\`)
- :ref:\`float\<class_float\>\` **get_fractal_lacunarity**()

Frequency multiplier between subsequent octaves. Increasing this value
results in higher octaves producing noise with finer details and a
rougher appearance.

------------------------------------------------------------------------

:ref:\`int\<class_int\>\` **fractal_octaves** = `5`{.docutils .literal}
:ref:\`🔗\<class_FastNoiseLite_property_fractal_octaves\>\`

- \|void\| **set_fractal_octaves**(value: :ref:\`int\<class_int\>\`)
- :ref:\`int\<class_int\>\` **get_fractal_octaves**()

The number of noise layers that are sampled to get the final value for
fractal noise types.

------------------------------------------------------------------------

:ref:\`float\<class_float\>\` **fractal_ping_pong_strength** =
`2.0`{.docutils .literal}
:ref:\`🔗\<class_FastNoiseLite_property_fractal_ping_pong_strength\>\`

- \|void\| **set_fractal_ping_pong_strength**(value:
  :ref:\`float\<class_float\>\`)
- :ref:\`float\<class_float\>\` **get_fractal_ping_pong_strength**()

Sets the strength of the fractal ping pong type.

------------------------------------------------------------------------

:ref:\`FractalType\<enum_FastNoiseLite_FractalType\>\` **fractal_type**
= `1`{.docutils .literal}
:ref:\`🔗\<class_FastNoiseLite_property_fractal_type\>\`

- \|void\| **set_fractal_type**(value:
  :ref:\`FractalType\<enum_FastNoiseLite_FractalType\>\`)
- :ref:\`FractalType\<enum_FastNoiseLite_FractalType\>\`
  **get_fractal_type**()

The method for combining octaves into a fractal.

------------------------------------------------------------------------

:ref:\`float\<class_float\>\` **fractal_weighted_strength** =
`0.0`{.docutils .literal}
:ref:\`🔗\<class_FastNoiseLite_property_fractal_weighted_strength\>\`

- \|void\| **set_fractal_weighted_strength**(value:
  :ref:\`float\<class_float\>\`)
- :ref:\`float\<class_float\>\` **get_fractal_weighted_strength**()

Higher weighting means higher octaves have less impact if lower octaves
have a large impact.

------------------------------------------------------------------------

:ref:\`float\<class_float\>\` **frequency** = `0.01`{.docutils .literal}
:ref:\`🔗\<class_FastNoiseLite_property_frequency\>\`

- \|void\| **set_frequency**(value: :ref:\`float\<class_float\>\`)
- :ref:\`float\<class_float\>\` **get_frequency**()

The frequency for all noise types. Low frequency results in smooth noise
while high frequency results in rougher, more granular noise.

------------------------------------------------------------------------

:ref:\`NoiseType\<enum_FastNoiseLite_NoiseType\>\` **noise_type** =
`1`{.docutils .literal}
:ref:\`🔗\<class_FastNoiseLite_property_noise_type\>\`

- \|void\| **set_noise_type**(value:
  :ref:\`NoiseType\<enum_FastNoiseLite_NoiseType\>\`)
- :ref:\`NoiseType\<enum_FastNoiseLite_NoiseType\>\`
  **get_noise_type**()

The noise algorithm used.

------------------------------------------------------------------------

:ref:\`Vector3\<class_Vector3\>\` **offset** =
`Vector3(0, 0, 0)`{.docutils .literal}
:ref:\`🔗\<class_FastNoiseLite_property_offset\>\`

- \|void\| **set_offset**(value: :ref:\`Vector3\<class_Vector3\>\`)
- :ref:\`Vector3\<class_Vector3\>\` **get_offset**()

Translate the noise input coordinates by the given
:ref:\`Vector3\<class_Vector3\>\`.

------------------------------------------------------------------------

:ref:\`int\<class_int\>\` **seed** = `0`{.docutils .literal}
:ref:\`🔗\<class_FastNoiseLite_property_seed\>\`

- \|void\| **set_seed**(value: :ref:\`int\<class_int\>\`)
- :ref:\`int\<class_int\>\` **get_seed**()

The random number seed for all noise types.
:::
:::::::
::::::::
