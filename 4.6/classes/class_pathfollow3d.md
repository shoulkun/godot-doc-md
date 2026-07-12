:::::::::: document
  ------------- ------
  github_url:   hide
  ------------- ------

::::::::: {#pathfollow3d .section}
[]{#class-pathfollow3d}

# PathFollow3D

**Inherits:** :ref:\`Node3D\<class_Node3D\>\` **\<**
:ref:\`Node\<class_Node\>\` **\<** :ref:\`Object\<class_Object\>\`

Point sampler for a :ref:\`Path3D\<class_Path3D\>\`.

::: {#description .classref-introduction-group .section}
## Description

This node takes its parent :ref:\`Path3D\<class_Path3D\>\`, and returns
the coordinates of a point within it, given a distance from the first
vertex.

It is useful for making other nodes follow a path, without coding the
movement pattern. For that, the nodes must be children of this node. The
descendant nodes will then move accordingly when setting the
:ref:\`progress\<class_PathFollow3D_property_progress\>\` in this node.
:::

::: {#properties .classref-reftable-group .section}
## Properties

  --------------------------------------------------------- ------------------------------------------------------------------------- -----------------------------
  :ref:\`bool\<class_bool\>\`                               :ref:\`cubic_interp\<class_PathFollow3D_property_cubic_interp\>\`         `true`{.docutils .literal}
  :ref:\`float\<class_float\>\`                             :ref:\`h_offset\<class_PathFollow3D_property_h_offset\>\`                 `0.0`{.docutils .literal}
  :ref:\`bool\<class_bool\>\`                               :ref:\`loop\<class_PathFollow3D_property_loop\>\`                         `true`{.docutils .literal}
  :ref:\`float\<class_float\>\`                             :ref:\`progress\<class_PathFollow3D_property_progress\>\`                 `0.0`{.docutils .literal}
  :ref:\`float\<class_float\>\`                             :ref:\`progress_ratio\<class_PathFollow3D_property_progress_ratio\>\`     `0.0`{.docutils .literal}
  :ref:\`RotationMode\<enum_PathFollow3D_RotationMode\>\`   :ref:\`rotation_mode\<class_PathFollow3D_property_rotation_mode\>\`       `3`{.docutils .literal}
  :ref:\`bool\<class_bool\>\`                               :ref:\`tilt_enabled\<class_PathFollow3D_property_tilt_enabled\>\`         `true`{.docutils .literal}
  :ref:\`bool\<class_bool\>\`                               :ref:\`use_model_front\<class_PathFollow3D_property_use_model_front\>\`   `false`{.docutils .literal}
  :ref:\`float\<class_float\>\`                             :ref:\`v_offset\<class_PathFollow3D_property_v_offset\>\`                 `0.0`{.docutils .literal}
  --------------------------------------------------------- ------------------------------------------------------------------------- -----------------------------
:::

::: {#methods .classref-reftable-group .section}
## Methods

  ------------------------------------------- ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------
  :ref:\`Transform3D\<class_Transform3D\>\`   :ref:\`correct_posture\<class_PathFollow3D_method_correct_posture\>\`(transform: :ref:\`Transform3D\<class_Transform3D\>\`, rotation_mode: :ref:\`RotationMode\<enum_PathFollow3D_RotationMode\>\`) \|static\|
  ------------------------------------------- ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------
:::

------------------------------------------------------------------------

::: {#enumerations .classref-descriptions-group .section}
## Enumerations

enum **RotationMode**: :ref:\`🔗\<enum_PathFollow3D_RotationMode\>\`

:ref:\`RotationMode\<enum_PathFollow3D_RotationMode\>\`
**ROTATION_NONE** = `0`{.docutils .literal}

Forbids the PathFollow3D to rotate.

:ref:\`RotationMode\<enum_PathFollow3D_RotationMode\>\` **ROTATION_Y** =
`1`{.docutils .literal}

Allows the PathFollow3D to rotate in the Y axis only.

:ref:\`RotationMode\<enum_PathFollow3D_RotationMode\>\` **ROTATION_XY**
= `2`{.docutils .literal}

Allows the PathFollow3D to rotate in both the X, and Y axes.

:ref:\`RotationMode\<enum_PathFollow3D_RotationMode\>\` **ROTATION_XYZ**
= `3`{.docutils .literal}

Allows the PathFollow3D to rotate in any axis.

:ref:\`RotationMode\<enum_PathFollow3D_RotationMode\>\`
**ROTATION_ORIENTED** = `4`{.docutils .literal}

Uses the up vector information in a :ref:\`Curve3D\<class_Curve3D\>\` to
enforce orientation. This rotation mode requires the
:ref:\`Path3D\<class_Path3D\>\`\'s
:ref:\`Curve3D.up_vector_enabled\<class_Curve3D_property_up_vector_enabled\>\`
property to be set to `true`{.docutils .literal}.
:::

------------------------------------------------------------------------

::: {#property-descriptions .classref-descriptions-group .section}
## Property Descriptions

:ref:\`bool\<class_bool\>\` **cubic_interp** = `true`{.docutils
.literal} :ref:\`🔗\<class_PathFollow3D_property_cubic_interp\>\`

- \|void\| **set_cubic_interpolation**(value:
  :ref:\`bool\<class_bool\>\`)
- :ref:\`bool\<class_bool\>\` **get_cubic_interpolation**()

If `true`{.docutils .literal}, the position between two cached points is
interpolated cubically, and linearly otherwise.

The points along the :ref:\`Curve3D\<class_Curve3D\>\` of the
:ref:\`Path3D\<class_Path3D\>\` are precomputed before use, for faster
calculations. The point at the requested offset is then calculated
interpolating between two adjacent cached points. This may present a
problem if the curve makes sharp turns, as the cached points may not
follow the curve closely enough.

There are two answers to this problem: either increase the number of
cached points and increase memory consumption, or make a cubic
interpolation between two points at the cost of (slightly) slower
calculations.

------------------------------------------------------------------------

:ref:\`float\<class_float\>\` **h_offset** = `0.0`{.docutils .literal}
:ref:\`🔗\<class_PathFollow3D_property_h_offset\>\`

- \|void\| **set_h_offset**(value: :ref:\`float\<class_float\>\`)
- :ref:\`float\<class_float\>\` **get_h_offset**()

The node\'s offset along the curve.

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **loop** = `true`{.docutils .literal}
:ref:\`🔗\<class_PathFollow3D_property_loop\>\`

- \|void\| **set_loop**(value: :ref:\`bool\<class_bool\>\`)
- :ref:\`bool\<class_bool\>\` **has_loop**()

If `true`{.docutils .literal}, any offset outside the path\'s length
will wrap around, instead of stopping at the ends. Use it for cyclic
paths.

------------------------------------------------------------------------

:ref:\`float\<class_float\>\` **progress** = `0.0`{.docutils .literal}
:ref:\`🔗\<class_PathFollow3D_property_progress\>\`

- \|void\| **set_progress**(value: :ref:\`float\<class_float\>\`)
- :ref:\`float\<class_float\>\` **get_progress**()

The distance from the first vertex, measured in 3D units along the path.
Changing this value sets this node\'s position to a point within the
path.

------------------------------------------------------------------------

:ref:\`float\<class_float\>\` **progress_ratio** = `0.0`{.docutils
.literal} :ref:\`🔗\<class_PathFollow3D_property_progress_ratio\>\`

- \|void\| **set_progress_ratio**(value: :ref:\`float\<class_float\>\`)
- :ref:\`float\<class_float\>\` **get_progress_ratio**()

The distance from the first vertex, considering 0.0 as the first vertex
and 1.0 as the last. This is just another way of expressing the progress
within the path, as the progress supplied is multiplied internally by
the path\'s length.

It can be set or get only if the **PathFollow3D** is the child of a
:ref:\`Path3D\<class_Path3D\>\` which is part of the scene tree, and
that this :ref:\`Path3D\<class_Path3D\>\` has a
:ref:\`Curve3D\<class_Curve3D\>\` with a non-zero length. Otherwise,
trying to set this field will print an error, and getting this field
will return `0.0`{.docutils .literal}.

------------------------------------------------------------------------

:ref:\`RotationMode\<enum_PathFollow3D_RotationMode\>\`
**rotation_mode** = `3`{.docutils .literal}
:ref:\`🔗\<class_PathFollow3D_property_rotation_mode\>\`

- \|void\| **set_rotation_mode**(value:
  :ref:\`RotationMode\<enum_PathFollow3D_RotationMode\>\`)
- :ref:\`RotationMode\<enum_PathFollow3D_RotationMode\>\`
  **get_rotation_mode**()

Allows or forbids rotation on one or more axes, depending on the
:ref:\`RotationMode\<enum_PathFollow3D_RotationMode\>\` constants being
used.

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **tilt_enabled** = `true`{.docutils
.literal} :ref:\`🔗\<class_PathFollow3D_property_tilt_enabled\>\`

- \|void\| **set_tilt_enabled**(value: :ref:\`bool\<class_bool\>\`)
- :ref:\`bool\<class_bool\>\` **is_tilt_enabled**()

If `true`{.docutils .literal}, the tilt property of
:ref:\`Curve3D\<class_Curve3D\>\` takes effect.

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **use_model_front** = `false`{.docutils
.literal} :ref:\`🔗\<class_PathFollow3D_property_use_model_front\>\`

- \|void\| **set_use_model_front**(value: :ref:\`bool\<class_bool\>\`)
- :ref:\`bool\<class_bool\>\` **is_using_model_front**()

If `true`{.docutils .literal}, the node moves on the travel path with
orienting the +Z axis as forward. See also
:ref:\`Vector3.FORWARD\<class_Vector3_constant_FORWARD\>\` and
:ref:\`Vector3.MODEL_FRONT\<class_Vector3_constant_MODEL_FRONT\>\`.

------------------------------------------------------------------------

:ref:\`float\<class_float\>\` **v_offset** = `0.0`{.docutils .literal}
:ref:\`🔗\<class_PathFollow3D_property_v_offset\>\`

- \|void\| **set_v_offset**(value: :ref:\`float\<class_float\>\`)
- :ref:\`float\<class_float\>\` **get_v_offset**()

The node\'s offset perpendicular to the curve.
:::

------------------------------------------------------------------------

::: {#method-descriptions .classref-descriptions-group .section}
## Method Descriptions

:ref:\`Transform3D\<class_Transform3D\>\` **correct_posture**(transform:
:ref:\`Transform3D\<class_Transform3D\>\`, rotation_mode:
:ref:\`RotationMode\<enum_PathFollow3D_RotationMode\>\`) \|static\|
:ref:\`🔗\<class_PathFollow3D_method_correct_posture\>\`

Correct the `transform`{.docutils .literal}. `rotation_mode`{.docutils
.literal} implicitly specifies how posture (forward, up and sideway
direction) is calculated.
:::
:::::::::
::::::::::
