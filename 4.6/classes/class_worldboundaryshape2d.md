::::::: document
  ------------- ------
  github_url:   hide
  ------------- ------

:::::: {#worldboundaryshape2d .section}
[]{#class-worldboundaryshape2d}

# WorldBoundaryShape2D

**Inherits:** :ref:\`Shape2D\<class_Shape2D\>\` **\<**
:ref:\`Resource\<class_Resource\>\` **\<**
:ref:\`RefCounted\<class_RefCounted\>\` **\<**
:ref:\`Object\<class_Object\>\`

A 2D world boundary (half-plane) shape used for physics collision.

::: {#description .classref-introduction-group .section}
## Description

A 2D world boundary shape, intended for use in physics.
**WorldBoundaryShape2D** works like an infinite straight line that
forces all physics bodies to stay above it. The line\'s normal
determines which direction is considered as \"above\" and in the editor,
the smaller line over it represents this direction. It can for example
be used for endless flat floors.
:::

::: {#properties .classref-reftable-group .section}
## Properties

  ----------------------------------- ------------------------------------------------------------------- --------------------------------------------------------------------
  :ref:\`float\<class_float\>\`       :ref:\`distance\<class_WorldBoundaryShape2D_property_distance\>\`   `0.0`{.docutils .literal}
  :ref:\`Vector2\<class_Vector2\>\`   :ref:\`normal\<class_WorldBoundaryShape2D_property_normal\>\`       `Vector2(0, `{.docutils .literal}[`-1)`{.docutils .literal}](.pre)
  ----------------------------------- ------------------------------------------------------------------- --------------------------------------------------------------------
:::

------------------------------------------------------------------------

::: {#property-descriptions .classref-descriptions-group .section}
## Property Descriptions

:ref:\`float\<class_float\>\` **distance** = `0.0`{.docutils .literal}
:ref:\`🔗\<class_WorldBoundaryShape2D_property_distance\>\`

- \|void\| **set_distance**(value: :ref:\`float\<class_float\>\`)
- :ref:\`float\<class_float\>\` **get_distance**()

The distance from the origin to the line, expressed in terms of
:ref:\`normal\<class_WorldBoundaryShape2D_property_normal\>\` (according
to its direction and magnitude). Actual absolute distance from the
origin to the line can be calculated as
`abs(distance) / normal.length()`{.docutils .literal}.

In the scalar equation of the line `ax + by = d`{.docutils .literal},
this is `d`{.docutils .literal}, while the `(a, b)`{.docutils .literal}
coordinates are represented by the
:ref:\`normal\<class_WorldBoundaryShape2D_property_normal\>\` property.

------------------------------------------------------------------------

:ref:\`Vector2\<class_Vector2\>\` **normal** = `Vector2(0, `{.docutils
.literal}[`-1)`{.docutils .literal}](.pre)
:ref:\`🔗\<class_WorldBoundaryShape2D_property_normal\>\`

- \|void\| **set_normal**(value: :ref:\`Vector2\<class_Vector2\>\`)
- :ref:\`Vector2\<class_Vector2\>\` **get_normal**()

The line\'s normal, typically a unit vector. Its direction indicates the
non-colliding half-plane. Can be of any length but zero. Defaults to
:ref:\`Vector2.UP\<class_Vector2_constant_UP\>\`.
:::
::::::
:::::::
