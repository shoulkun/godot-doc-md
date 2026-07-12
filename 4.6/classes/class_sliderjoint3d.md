:::::::::: document
  ------------- ------
  github_url:   hide
  ------------- ------

::::::::: {#sliderjoint3d .section}
[]{#class-sliderjoint3d}

# SliderJoint3D

**Inherits:** :ref:\`Joint3D\<class_Joint3D\>\` **\<**
:ref:\`Node3D\<class_Node3D\>\` **\<** :ref:\`Node\<class_Node\>\`
**\<** :ref:\`Object\<class_Object\>\`

A physics joint that restricts the movement of a 3D physics body along
an axis relative to another physics body.

::: {#description .classref-introduction-group .section}
## Description

A physics joint that restricts the movement of a 3D physics body along
an axis relative to another physics body. For example, Body A could be a
:ref:\`StaticBody3D\<class_StaticBody3D\>\` representing a piston base,
while Body B could be a :ref:\`RigidBody3D\<class_RigidBody3D\>\`
representing the piston head, moving up and down.
:::

::: {#properties .classref-reftable-group .section}
## Properties

  ------------------------------- -------------------------------------------------------------------------------------------------- ------------------------------------
  :ref:\`float\<class_float\>\`   :ref:\`angular_limit/damping\<class_SliderJoint3D_property_angular_limit/damping\>\`               `0.0`{.docutils .literal}
  :ref:\`float\<class_float\>\`   :ref:\`angular_limit/lower_angle\<class_SliderJoint3D_property_angular_limit/lower_angle\>\`       `0.0`{.docutils .literal}
  :ref:\`float\<class_float\>\`   :ref:\`angular_limit/restitution\<class_SliderJoint3D_property_angular_limit/restitution\>\`       `0.7`{.docutils .literal}
  :ref:\`float\<class_float\>\`   :ref:\`angular_limit/softness\<class_SliderJoint3D_property_angular_limit/softness\>\`             `1.0`{.docutils .literal}
  :ref:\`float\<class_float\>\`   :ref:\`angular_limit/upper_angle\<class_SliderJoint3D_property_angular_limit/upper_angle\>\`       `0.0`{.docutils .literal}
  :ref:\`float\<class_float\>\`   :ref:\`angular_motion/damping\<class_SliderJoint3D_property_angular_motion/damping\>\`             `1.0`{.docutils .literal}
  :ref:\`float\<class_float\>\`   :ref:\`angular_motion/restitution\<class_SliderJoint3D_property_angular_motion/restitution\>\`     `0.7`{.docutils .literal}
  :ref:\`float\<class_float\>\`   :ref:\`angular_motion/softness\<class_SliderJoint3D_property_angular_motion/softness\>\`           `1.0`{.docutils .literal}
  :ref:\`float\<class_float\>\`   :ref:\`angular_ortho/damping\<class_SliderJoint3D_property_angular_ortho/damping\>\`               `1.0`{.docutils .literal}
  :ref:\`float\<class_float\>\`   :ref:\`angular_ortho/restitution\<class_SliderJoint3D_property_angular_ortho/restitution\>\`       `0.7`{.docutils .literal}
  :ref:\`float\<class_float\>\`   :ref:\`angular_ortho/softness\<class_SliderJoint3D_property_angular_ortho/softness\>\`             `1.0`{.docutils .literal}
  :ref:\`float\<class_float\>\`   :ref:\`linear_limit/damping\<class_SliderJoint3D_property_linear_limit/damping\>\`                 `1.0`{.docutils .literal}
  :ref:\`float\<class_float\>\`   :ref:\`linear_limit/lower_distance\<class_SliderJoint3D_property_linear_limit/lower_distance\>\`   [`-1.0`{.docutils .literal}](.pre)
  :ref:\`float\<class_float\>\`   :ref:\`linear_limit/restitution\<class_SliderJoint3D_property_linear_limit/restitution\>\`         `0.7`{.docutils .literal}
  :ref:\`float\<class_float\>\`   :ref:\`linear_limit/softness\<class_SliderJoint3D_property_linear_limit/softness\>\`               `1.0`{.docutils .literal}
  :ref:\`float\<class_float\>\`   :ref:\`linear_limit/upper_distance\<class_SliderJoint3D_property_linear_limit/upper_distance\>\`   `1.0`{.docutils .literal}
  :ref:\`float\<class_float\>\`   :ref:\`linear_motion/damping\<class_SliderJoint3D_property_linear_motion/damping\>\`               `0.0`{.docutils .literal}
  :ref:\`float\<class_float\>\`   :ref:\`linear_motion/restitution\<class_SliderJoint3D_property_linear_motion/restitution\>\`       `0.7`{.docutils .literal}
  :ref:\`float\<class_float\>\`   :ref:\`linear_motion/softness\<class_SliderJoint3D_property_linear_motion/softness\>\`             `1.0`{.docutils .literal}
  :ref:\`float\<class_float\>\`   :ref:\`linear_ortho/damping\<class_SliderJoint3D_property_linear_ortho/damping\>\`                 `1.0`{.docutils .literal}
  :ref:\`float\<class_float\>\`   :ref:\`linear_ortho/restitution\<class_SliderJoint3D_property_linear_ortho/restitution\>\`         `0.7`{.docutils .literal}
  :ref:\`float\<class_float\>\`   :ref:\`linear_ortho/softness\<class_SliderJoint3D_property_linear_ortho/softness\>\`               `1.0`{.docutils .literal}
  ------------------------------- -------------------------------------------------------------------------------------------------- ------------------------------------
:::

::: {#methods .classref-reftable-group .section}
## Methods

  ------------------------------- -----------------------------------------------------------------------------------------------------------------------------------------------------
  :ref:\`float\<class_float\>\`   :ref:\`get_param\<class_SliderJoint3D_method_get_param\>\`(param: :ref:\`Param\<enum_SliderJoint3D_Param\>\`) \|const\|
  \|void\|                        :ref:\`set_param\<class_SliderJoint3D_method_set_param\>\`(param: :ref:\`Param\<enum_SliderJoint3D_Param\>\`, value: :ref:\`float\<class_float\>\`)
  ------------------------------- -----------------------------------------------------------------------------------------------------------------------------------------------------
:::

------------------------------------------------------------------------

::: {#enumerations .classref-descriptions-group .section}
## Enumerations

enum **Param**: :ref:\`🔗\<enum_SliderJoint3D_Param\>\`

:ref:\`Param\<enum_SliderJoint3D_Param\>\` **PARAM_LINEAR_LIMIT_UPPER**
= `0`{.docutils .literal}

Constant for accessing
:ref:\`linear_limit/upper_distance\<class_SliderJoint3D_property_linear_limit/upper_distance\>\`.
The maximum difference between the pivot points on their X axis before
damping happens.

:ref:\`Param\<enum_SliderJoint3D_Param\>\` **PARAM_LINEAR_LIMIT_LOWER**
= `1`{.docutils .literal}

Constant for accessing
:ref:\`linear_limit/lower_distance\<class_SliderJoint3D_property_linear_limit/lower_distance\>\`.
The minimum difference between the pivot points on their X axis before
damping happens.

:ref:\`Param\<enum_SliderJoint3D_Param\>\`
**PARAM_LINEAR_LIMIT_SOFTNESS** = `2`{.docutils .literal}

Constant for accessing
:ref:\`linear_limit/softness\<class_SliderJoint3D_property_linear_limit/softness\>\`.
A factor applied to the movement across the slider axis once the limits
get surpassed. The lower, the slower the movement.

:ref:\`Param\<enum_SliderJoint3D_Param\>\`
**PARAM_LINEAR_LIMIT_RESTITUTION** = `3`{.docutils .literal}

Constant for accessing
:ref:\`linear_limit/restitution\<class_SliderJoint3D_property_linear_limit/restitution\>\`.
The amount of restitution once the limits are surpassed. The lower, the
more velocity-energy gets lost.

:ref:\`Param\<enum_SliderJoint3D_Param\>\`
**PARAM_LINEAR_LIMIT_DAMPING** = `4`{.docutils .literal}

Constant for accessing
:ref:\`linear_limit/damping\<class_SliderJoint3D_property_linear_limit/damping\>\`.
The amount of damping once the slider limits are surpassed.

:ref:\`Param\<enum_SliderJoint3D_Param\>\`
**PARAM_LINEAR_MOTION_SOFTNESS** = `5`{.docutils .literal}

Constant for accessing
:ref:\`linear_motion/softness\<class_SliderJoint3D_property_linear_motion/softness\>\`.
A factor applied to the movement across the slider axis as long as the
slider is in the limits. The lower, the slower the movement.

:ref:\`Param\<enum_SliderJoint3D_Param\>\`
**PARAM_LINEAR_MOTION_RESTITUTION** = `6`{.docutils .literal}

Constant for accessing
:ref:\`linear_motion/restitution\<class_SliderJoint3D_property_linear_motion/restitution\>\`.
The amount of restitution inside the slider limits.

:ref:\`Param\<enum_SliderJoint3D_Param\>\`
**PARAM_LINEAR_MOTION_DAMPING** = `7`{.docutils .literal}

Constant for accessing
:ref:\`linear_motion/damping\<class_SliderJoint3D_property_linear_motion/damping\>\`.
The amount of damping inside the slider limits.

:ref:\`Param\<enum_SliderJoint3D_Param\>\`
**PARAM_LINEAR_ORTHOGONAL_SOFTNESS** = `8`{.docutils .literal}

Constant for accessing
:ref:\`linear_ortho/softness\<class_SliderJoint3D_property_linear_ortho/softness\>\`.
A factor applied to the movement across axes orthogonal to the slider.

:ref:\`Param\<enum_SliderJoint3D_Param\>\`
**PARAM_LINEAR_ORTHOGONAL_RESTITUTION** = `9`{.docutils .literal}

Constant for accessing
:ref:\`linear_motion/restitution\<class_SliderJoint3D_property_linear_motion/restitution\>\`.
The amount of restitution when movement is across axes orthogonal to the
slider.

:ref:\`Param\<enum_SliderJoint3D_Param\>\`
**PARAM_LINEAR_ORTHOGONAL_DAMPING** = `10`{.docutils .literal}

Constant for accessing
:ref:\`linear_motion/damping\<class_SliderJoint3D_property_linear_motion/damping\>\`.
The amount of damping when movement is across axes orthogonal to the
slider.

:ref:\`Param\<enum_SliderJoint3D_Param\>\` **PARAM_ANGULAR_LIMIT_UPPER**
= `11`{.docutils .literal}

Constant for accessing
:ref:\`angular_limit/upper_angle\<class_SliderJoint3D_property_angular_limit/upper_angle\>\`.
The upper limit of rotation in the slider.

:ref:\`Param\<enum_SliderJoint3D_Param\>\` **PARAM_ANGULAR_LIMIT_LOWER**
= `12`{.docutils .literal}

Constant for accessing
:ref:\`angular_limit/lower_angle\<class_SliderJoint3D_property_angular_limit/lower_angle\>\`.
The lower limit of rotation in the slider.

:ref:\`Param\<enum_SliderJoint3D_Param\>\`
**PARAM_ANGULAR_LIMIT_SOFTNESS** = `13`{.docutils .literal}

Constant for accessing
:ref:\`angular_limit/softness\<class_SliderJoint3D_property_angular_limit/softness\>\`.
A factor applied to the all rotation once the limit is surpassed.

:ref:\`Param\<enum_SliderJoint3D_Param\>\`
**PARAM_ANGULAR_LIMIT_RESTITUTION** = `14`{.docutils .literal}

Constant for accessing
:ref:\`angular_limit/restitution\<class_SliderJoint3D_property_angular_limit/restitution\>\`.
The amount of restitution of the rotation when the limit is surpassed.

:ref:\`Param\<enum_SliderJoint3D_Param\>\`
**PARAM_ANGULAR_LIMIT_DAMPING** = `15`{.docutils .literal}

Constant for accessing
:ref:\`angular_limit/damping\<class_SliderJoint3D_property_angular_limit/damping\>\`.
The amount of damping of the rotation when the limit is surpassed.

:ref:\`Param\<enum_SliderJoint3D_Param\>\`
**PARAM_ANGULAR_MOTION_SOFTNESS** = `16`{.docutils .literal}

Constant for accessing
:ref:\`angular_motion/softness\<class_SliderJoint3D_property_angular_motion/softness\>\`.
A factor applied to the all rotation in the limits.

:ref:\`Param\<enum_SliderJoint3D_Param\>\`
**PARAM_ANGULAR_MOTION_RESTITUTION** = `17`{.docutils .literal}

Constant for accessing
:ref:\`angular_motion/restitution\<class_SliderJoint3D_property_angular_motion/restitution\>\`.
The amount of restitution of the rotation in the limits.

:ref:\`Param\<enum_SliderJoint3D_Param\>\`
**PARAM_ANGULAR_MOTION_DAMPING** = `18`{.docutils .literal}

Constant for accessing
:ref:\`angular_motion/damping\<class_SliderJoint3D_property_angular_motion/damping\>\`.
The amount of damping of the rotation in the limits.

:ref:\`Param\<enum_SliderJoint3D_Param\>\`
**PARAM_ANGULAR_ORTHOGONAL_SOFTNESS** = `19`{.docutils .literal}

Constant for accessing
:ref:\`angular_ortho/softness\<class_SliderJoint3D_property_angular_ortho/softness\>\`.
A factor applied to the all rotation across axes orthogonal to the
slider.

:ref:\`Param\<enum_SliderJoint3D_Param\>\`
**PARAM_ANGULAR_ORTHOGONAL_RESTITUTION** = `20`{.docutils .literal}

Constant for accessing
:ref:\`angular_ortho/restitution\<class_SliderJoint3D_property_angular_ortho/restitution\>\`.
The amount of restitution of the rotation across axes orthogonal to the
slider.

:ref:\`Param\<enum_SliderJoint3D_Param\>\`
**PARAM_ANGULAR_ORTHOGONAL_DAMPING** = `21`{.docutils .literal}

Constant for accessing
:ref:\`angular_ortho/damping\<class_SliderJoint3D_property_angular_ortho/damping\>\`.
The amount of damping of the rotation across axes orthogonal to the
slider.

:ref:\`Param\<enum_SliderJoint3D_Param\>\` **PARAM_MAX** =
`22`{.docutils .literal}

Represents the size of the :ref:\`Param\<enum_SliderJoint3D_Param\>\`
enum.
:::

------------------------------------------------------------------------

::: {#property-descriptions .classref-descriptions-group .section}
## Property Descriptions

:ref:\`float\<class_float\>\` **angular_limit/damping** =
`0.0`{.docutils .literal}
:ref:\`🔗\<class_SliderJoint3D_property_angular_limit/damping\>\`

- \|void\| **set_param**(param:
  :ref:\`Param\<enum_SliderJoint3D_Param\>\`, value:
  :ref:\`float\<class_float\>\`)
- :ref:\`float\<class_float\>\` **get_param**(param:
  :ref:\`Param\<enum_SliderJoint3D_Param\>\`) \|const\|

The amount of damping of the rotation when the limit is surpassed.

A lower damping value allows a rotation initiated by body A to travel to
body B slower.

------------------------------------------------------------------------

:ref:\`float\<class_float\>\` **angular_limit/lower_angle** =
`0.0`{.docutils .literal}
:ref:\`🔗\<class_SliderJoint3D_property_angular_limit/lower_angle\>\`

- \|void\| **set_param**(param:
  :ref:\`Param\<enum_SliderJoint3D_Param\>\`, value:
  :ref:\`float\<class_float\>\`)
- :ref:\`float\<class_float\>\` **get_param**(param:
  :ref:\`Param\<enum_SliderJoint3D_Param\>\`) \|const\|

The lower limit of rotation in the slider.

------------------------------------------------------------------------

:ref:\`float\<class_float\>\` **angular_limit/restitution** =
`0.7`{.docutils .literal}
:ref:\`🔗\<class_SliderJoint3D_property_angular_limit/restitution\>\`

- \|void\| **set_param**(param:
  :ref:\`Param\<enum_SliderJoint3D_Param\>\`, value:
  :ref:\`float\<class_float\>\`)
- :ref:\`float\<class_float\>\` **get_param**(param:
  :ref:\`Param\<enum_SliderJoint3D_Param\>\`) \|const\|

The amount of restitution of the rotation when the limit is surpassed.

Does not affect damping.

------------------------------------------------------------------------

:ref:\`float\<class_float\>\` **angular_limit/softness** =
`1.0`{.docutils .literal}
:ref:\`🔗\<class_SliderJoint3D_property_angular_limit/softness\>\`

- \|void\| **set_param**(param:
  :ref:\`Param\<enum_SliderJoint3D_Param\>\`, value:
  :ref:\`float\<class_float\>\`)
- :ref:\`float\<class_float\>\` **get_param**(param:
  :ref:\`Param\<enum_SliderJoint3D_Param\>\`) \|const\|

A factor applied to the all rotation once the limit is surpassed.

Makes all rotation slower when between 0 and 1.

------------------------------------------------------------------------

:ref:\`float\<class_float\>\` **angular_limit/upper_angle** =
`0.0`{.docutils .literal}
:ref:\`🔗\<class_SliderJoint3D_property_angular_limit/upper_angle\>\`

- \|void\| **set_param**(param:
  :ref:\`Param\<enum_SliderJoint3D_Param\>\`, value:
  :ref:\`float\<class_float\>\`)
- :ref:\`float\<class_float\>\` **get_param**(param:
  :ref:\`Param\<enum_SliderJoint3D_Param\>\`) \|const\|

The upper limit of rotation in the slider.

------------------------------------------------------------------------

:ref:\`float\<class_float\>\` **angular_motion/damping** =
`1.0`{.docutils .literal}
:ref:\`🔗\<class_SliderJoint3D_property_angular_motion/damping\>\`

- \|void\| **set_param**(param:
  :ref:\`Param\<enum_SliderJoint3D_Param\>\`, value:
  :ref:\`float\<class_float\>\`)
- :ref:\`float\<class_float\>\` **get_param**(param:
  :ref:\`Param\<enum_SliderJoint3D_Param\>\`) \|const\|

The amount of damping of the rotation in the limits.

------------------------------------------------------------------------

:ref:\`float\<class_float\>\` **angular_motion/restitution** =
`0.7`{.docutils .literal}
:ref:\`🔗\<class_SliderJoint3D_property_angular_motion/restitution\>\`

- \|void\| **set_param**(param:
  :ref:\`Param\<enum_SliderJoint3D_Param\>\`, value:
  :ref:\`float\<class_float\>\`)
- :ref:\`float\<class_float\>\` **get_param**(param:
  :ref:\`Param\<enum_SliderJoint3D_Param\>\`) \|const\|

The amount of restitution of the rotation in the limits.

------------------------------------------------------------------------

:ref:\`float\<class_float\>\` **angular_motion/softness** =
`1.0`{.docutils .literal}
:ref:\`🔗\<class_SliderJoint3D_property_angular_motion/softness\>\`

- \|void\| **set_param**(param:
  :ref:\`Param\<enum_SliderJoint3D_Param\>\`, value:
  :ref:\`float\<class_float\>\`)
- :ref:\`float\<class_float\>\` **get_param**(param:
  :ref:\`Param\<enum_SliderJoint3D_Param\>\`) \|const\|

A factor applied to the all rotation in the limits.

------------------------------------------------------------------------

:ref:\`float\<class_float\>\` **angular_ortho/damping** =
`1.0`{.docutils .literal}
:ref:\`🔗\<class_SliderJoint3D_property_angular_ortho/damping\>\`

- \|void\| **set_param**(param:
  :ref:\`Param\<enum_SliderJoint3D_Param\>\`, value:
  :ref:\`float\<class_float\>\`)
- :ref:\`float\<class_float\>\` **get_param**(param:
  :ref:\`Param\<enum_SliderJoint3D_Param\>\`) \|const\|

The amount of damping of the rotation across axes orthogonal to the
slider.

------------------------------------------------------------------------

:ref:\`float\<class_float\>\` **angular_ortho/restitution** =
`0.7`{.docutils .literal}
:ref:\`🔗\<class_SliderJoint3D_property_angular_ortho/restitution\>\`

- \|void\| **set_param**(param:
  :ref:\`Param\<enum_SliderJoint3D_Param\>\`, value:
  :ref:\`float\<class_float\>\`)
- :ref:\`float\<class_float\>\` **get_param**(param:
  :ref:\`Param\<enum_SliderJoint3D_Param\>\`) \|const\|

The amount of restitution of the rotation across axes orthogonal to the
slider.

------------------------------------------------------------------------

:ref:\`float\<class_float\>\` **angular_ortho/softness** =
`1.0`{.docutils .literal}
:ref:\`🔗\<class_SliderJoint3D_property_angular_ortho/softness\>\`

- \|void\| **set_param**(param:
  :ref:\`Param\<enum_SliderJoint3D_Param\>\`, value:
  :ref:\`float\<class_float\>\`)
- :ref:\`float\<class_float\>\` **get_param**(param:
  :ref:\`Param\<enum_SliderJoint3D_Param\>\`) \|const\|

A factor applied to the all rotation across axes orthogonal to the
slider.

------------------------------------------------------------------------

:ref:\`float\<class_float\>\` **linear_limit/damping** = `1.0`{.docutils
.literal}
:ref:\`🔗\<class_SliderJoint3D_property_linear_limit/damping\>\`

- \|void\| **set_param**(param:
  :ref:\`Param\<enum_SliderJoint3D_Param\>\`, value:
  :ref:\`float\<class_float\>\`)
- :ref:\`float\<class_float\>\` **get_param**(param:
  :ref:\`Param\<enum_SliderJoint3D_Param\>\`) \|const\|

The amount of damping that happens once the limit defined by
:ref:\`linear_limit/lower_distance\<class_SliderJoint3D_property_linear_limit/lower_distance\>\`
and
:ref:\`linear_limit/upper_distance\<class_SliderJoint3D_property_linear_limit/upper_distance\>\`
is surpassed.

------------------------------------------------------------------------

:ref:\`float\<class_float\>\` **linear_limit/lower_distance** =
[`-1.0`{.docutils .literal}](.pre)
:ref:\`🔗\<class_SliderJoint3D_property_linear_limit/lower_distance\>\`

- \|void\| **set_param**(param:
  :ref:\`Param\<enum_SliderJoint3D_Param\>\`, value:
  :ref:\`float\<class_float\>\`)
- :ref:\`float\<class_float\>\` **get_param**(param:
  :ref:\`Param\<enum_SliderJoint3D_Param\>\`) \|const\|

The minimum difference between the pivot points on their X axis before
damping happens.

------------------------------------------------------------------------

:ref:\`float\<class_float\>\` **linear_limit/restitution** =
`0.7`{.docutils .literal}
:ref:\`🔗\<class_SliderJoint3D_property_linear_limit/restitution\>\`

- \|void\| **set_param**(param:
  :ref:\`Param\<enum_SliderJoint3D_Param\>\`, value:
  :ref:\`float\<class_float\>\`)
- :ref:\`float\<class_float\>\` **get_param**(param:
  :ref:\`Param\<enum_SliderJoint3D_Param\>\`) \|const\|

The amount of restitution once the limits are surpassed. The lower, the
more velocity-energy gets lost.

------------------------------------------------------------------------

:ref:\`float\<class_float\>\` **linear_limit/softness** =
`1.0`{.docutils .literal}
:ref:\`🔗\<class_SliderJoint3D_property_linear_limit/softness\>\`

- \|void\| **set_param**(param:
  :ref:\`Param\<enum_SliderJoint3D_Param\>\`, value:
  :ref:\`float\<class_float\>\`)
- :ref:\`float\<class_float\>\` **get_param**(param:
  :ref:\`Param\<enum_SliderJoint3D_Param\>\`) \|const\|

A factor applied to the movement across the slider axis once the limits
get surpassed. The lower, the slower the movement.

------------------------------------------------------------------------

:ref:\`float\<class_float\>\` **linear_limit/upper_distance** =
`1.0`{.docutils .literal}
:ref:\`🔗\<class_SliderJoint3D_property_linear_limit/upper_distance\>\`

- \|void\| **set_param**(param:
  :ref:\`Param\<enum_SliderJoint3D_Param\>\`, value:
  :ref:\`float\<class_float\>\`)
- :ref:\`float\<class_float\>\` **get_param**(param:
  :ref:\`Param\<enum_SliderJoint3D_Param\>\`) \|const\|

The maximum difference between the pivot points on their X axis before
damping happens.

------------------------------------------------------------------------

:ref:\`float\<class_float\>\` **linear_motion/damping** =
`0.0`{.docutils .literal}
:ref:\`🔗\<class_SliderJoint3D_property_linear_motion/damping\>\`

- \|void\| **set_param**(param:
  :ref:\`Param\<enum_SliderJoint3D_Param\>\`, value:
  :ref:\`float\<class_float\>\`)
- :ref:\`float\<class_float\>\` **get_param**(param:
  :ref:\`Param\<enum_SliderJoint3D_Param\>\`) \|const\|

The amount of damping inside the slider limits.

------------------------------------------------------------------------

:ref:\`float\<class_float\>\` **linear_motion/restitution** =
`0.7`{.docutils .literal}
:ref:\`🔗\<class_SliderJoint3D_property_linear_motion/restitution\>\`

- \|void\| **set_param**(param:
  :ref:\`Param\<enum_SliderJoint3D_Param\>\`, value:
  :ref:\`float\<class_float\>\`)
- :ref:\`float\<class_float\>\` **get_param**(param:
  :ref:\`Param\<enum_SliderJoint3D_Param\>\`) \|const\|

The amount of restitution inside the slider limits.

------------------------------------------------------------------------

:ref:\`float\<class_float\>\` **linear_motion/softness** =
`1.0`{.docutils .literal}
:ref:\`🔗\<class_SliderJoint3D_property_linear_motion/softness\>\`

- \|void\| **set_param**(param:
  :ref:\`Param\<enum_SliderJoint3D_Param\>\`, value:
  :ref:\`float\<class_float\>\`)
- :ref:\`float\<class_float\>\` **get_param**(param:
  :ref:\`Param\<enum_SliderJoint3D_Param\>\`) \|const\|

A factor applied to the movement across the slider axis as long as the
slider is in the limits. The lower, the slower the movement.

------------------------------------------------------------------------

:ref:\`float\<class_float\>\` **linear_ortho/damping** = `1.0`{.docutils
.literal}
:ref:\`🔗\<class_SliderJoint3D_property_linear_ortho/damping\>\`

- \|void\| **set_param**(param:
  :ref:\`Param\<enum_SliderJoint3D_Param\>\`, value:
  :ref:\`float\<class_float\>\`)
- :ref:\`float\<class_float\>\` **get_param**(param:
  :ref:\`Param\<enum_SliderJoint3D_Param\>\`) \|const\|

The amount of damping when movement is across axes orthogonal to the
slider.

------------------------------------------------------------------------

:ref:\`float\<class_float\>\` **linear_ortho/restitution** =
`0.7`{.docutils .literal}
:ref:\`🔗\<class_SliderJoint3D_property_linear_ortho/restitution\>\`

- \|void\| **set_param**(param:
  :ref:\`Param\<enum_SliderJoint3D_Param\>\`, value:
  :ref:\`float\<class_float\>\`)
- :ref:\`float\<class_float\>\` **get_param**(param:
  :ref:\`Param\<enum_SliderJoint3D_Param\>\`) \|const\|

The amount of restitution when movement is across axes orthogonal to the
slider.

------------------------------------------------------------------------

:ref:\`float\<class_float\>\` **linear_ortho/softness** =
`1.0`{.docutils .literal}
:ref:\`🔗\<class_SliderJoint3D_property_linear_ortho/softness\>\`

- \|void\| **set_param**(param:
  :ref:\`Param\<enum_SliderJoint3D_Param\>\`, value:
  :ref:\`float\<class_float\>\`)
- :ref:\`float\<class_float\>\` **get_param**(param:
  :ref:\`Param\<enum_SliderJoint3D_Param\>\`) \|const\|

A factor applied to the movement across axes orthogonal to the slider.
:::

------------------------------------------------------------------------

::: {#method-descriptions .classref-descriptions-group .section}
## Method Descriptions

:ref:\`float\<class_float\>\` **get_param**(param:
:ref:\`Param\<enum_SliderJoint3D_Param\>\`) \|const\|
:ref:\`🔗\<class_SliderJoint3D_method_get_param\>\`

Returns the value of the given parameter.

------------------------------------------------------------------------

\|void\| **set_param**(param:
:ref:\`Param\<enum_SliderJoint3D_Param\>\`, value:
:ref:\`float\<class_float\>\`)
:ref:\`🔗\<class_SliderJoint3D_method_set_param\>\`

Assigns `value`{.docutils .literal} to the given parameter.
:::
:::::::::
::::::::::
