:::::::::: document
  ------------- ------
  github_url:   hide
  ------------- ------

::::::::: {#conetwistjoint3d .section}
[]{#class-conetwistjoint3d}

# ConeTwistJoint3D

**Inherits:** :ref:\`Joint3D\<class_Joint3D\>\` **\<**
:ref:\`Node3D\<class_Node3D\>\` **\<** :ref:\`Node\<class_Node\>\`
**\<** :ref:\`Object\<class_Object\>\`

A physics joint that connects two 3D physics bodies in a way that
simulates a ball-and-socket joint.

::: {#description .classref-introduction-group .section}
## Description

A physics joint that connects two 3D physics bodies in a way that
simulates a ball-and-socket joint. The twist axis is initiated as the X
axis of the **ConeTwistJoint3D**. Once the physics bodies swing, the
twist axis is calculated as the middle of the X axes of the joint in the
local space of the two physics bodies. Useful for limbs like shoulders
and hips, lamps hanging off a ceiling, etc.
:::

::: {#properties .classref-reftable-group .section}
## Properties

  ------------------------------- ------------------------------------------------------------------- ---------------------------------
  :ref:\`float\<class_float\>\`   :ref:\`bias\<class_ConeTwistJoint3D_property_bias\>\`               `0.3`{.docutils .literal}
  :ref:\`float\<class_float\>\`   :ref:\`relaxation\<class_ConeTwistJoint3D_property_relaxation\>\`   `1.0`{.docutils .literal}
  :ref:\`float\<class_float\>\`   :ref:\`softness\<class_ConeTwistJoint3D_property_softness\>\`       `0.8`{.docutils .literal}
  :ref:\`float\<class_float\>\`   :ref:\`swing_span\<class_ConeTwistJoint3D_property_swing_span\>\`   `0.7853982`{.docutils .literal}
  :ref:\`float\<class_float\>\`   :ref:\`twist_span\<class_ConeTwistJoint3D_property_twist_span\>\`   `3.1415927`{.docutils .literal}
  ------------------------------- ------------------------------------------------------------------- ---------------------------------
:::

::: {#methods .classref-reftable-group .section}
## Methods

  ------------------------------- -----------------------------------------------------------------------------------------------------------------------------------------------------------
  :ref:\`float\<class_float\>\`   :ref:\`get_param\<class_ConeTwistJoint3D_method_get_param\>\`(param: :ref:\`Param\<enum_ConeTwistJoint3D_Param\>\`) \|const\|
  \|void\|                        :ref:\`set_param\<class_ConeTwistJoint3D_method_set_param\>\`(param: :ref:\`Param\<enum_ConeTwistJoint3D_Param\>\`, value: :ref:\`float\<class_float\>\`)
  ------------------------------- -----------------------------------------------------------------------------------------------------------------------------------------------------------
:::

------------------------------------------------------------------------

::: {#enumerations .classref-descriptions-group .section}
## Enumerations

enum **Param**: :ref:\`🔗\<enum_ConeTwistJoint3D_Param\>\`

:ref:\`Param\<enum_ConeTwistJoint3D_Param\>\` **PARAM_SWING_SPAN** =
`0`{.docutils .literal}

Swing is rotation from side to side, around the axis perpendicular to
the twist axis.

The swing span defines, how much rotation will not get corrected along
the swing axis.

Could be defined as looseness in the **ConeTwistJoint3D**.

If below 0.05, this behavior is locked.

:ref:\`Param\<enum_ConeTwistJoint3D_Param\>\` **PARAM_TWIST_SPAN** =
`1`{.docutils .literal}

Twist is the rotation around the twist axis, this value defined how far
the joint can twist.

Twist is locked if below 0.05.

:ref:\`Param\<enum_ConeTwistJoint3D_Param\>\` **PARAM_BIAS** =
`2`{.docutils .literal}

The speed with which the swing or twist will take place.

The higher, the faster.

:ref:\`Param\<enum_ConeTwistJoint3D_Param\>\` **PARAM_SOFTNESS** =
`3`{.docutils .literal}

The ease with which the joint starts to twist. If it\'s too low, it
takes more force to start twisting the joint.

:ref:\`Param\<enum_ConeTwistJoint3D_Param\>\` **PARAM_RELAXATION** =
`4`{.docutils .literal}

Defines, how fast the swing- and twist-speed-difference on both sides
gets synced.

:ref:\`Param\<enum_ConeTwistJoint3D_Param\>\` **PARAM_MAX** =
`5`{.docutils .literal}

Represents the size of the :ref:\`Param\<enum_ConeTwistJoint3D_Param\>\`
enum.
:::

------------------------------------------------------------------------

::: {#property-descriptions .classref-descriptions-group .section}
## Property Descriptions

:ref:\`float\<class_float\>\` **bias** = `0.3`{.docutils .literal}
:ref:\`🔗\<class_ConeTwistJoint3D_property_bias\>\`

- \|void\| **set_param**(param:
  :ref:\`Param\<enum_ConeTwistJoint3D_Param\>\`, value:
  :ref:\`float\<class_float\>\`)
- :ref:\`float\<class_float\>\` **get_param**(param:
  :ref:\`Param\<enum_ConeTwistJoint3D_Param\>\`) \|const\|

The speed with which the swing or twist will take place.

The higher, the faster.

------------------------------------------------------------------------

:ref:\`float\<class_float\>\` **relaxation** = `1.0`{.docutils .literal}
:ref:\`🔗\<class_ConeTwistJoint3D_property_relaxation\>\`

- \|void\| **set_param**(param:
  :ref:\`Param\<enum_ConeTwistJoint3D_Param\>\`, value:
  :ref:\`float\<class_float\>\`)
- :ref:\`float\<class_float\>\` **get_param**(param:
  :ref:\`Param\<enum_ConeTwistJoint3D_Param\>\`) \|const\|

Defines, how fast the swing- and twist-speed-difference on both sides
gets synced.

------------------------------------------------------------------------

:ref:\`float\<class_float\>\` **softness** = `0.8`{.docutils .literal}
:ref:\`🔗\<class_ConeTwistJoint3D_property_softness\>\`

- \|void\| **set_param**(param:
  :ref:\`Param\<enum_ConeTwistJoint3D_Param\>\`, value:
  :ref:\`float\<class_float\>\`)
- :ref:\`float\<class_float\>\` **get_param**(param:
  :ref:\`Param\<enum_ConeTwistJoint3D_Param\>\`) \|const\|

The ease with which the joint starts to twist. If it\'s too low, it
takes more force to start twisting the joint.

------------------------------------------------------------------------

:ref:\`float\<class_float\>\` **swing_span** = `0.7853982`{.docutils
.literal} :ref:\`🔗\<class_ConeTwistJoint3D_property_swing_span\>\`

- \|void\| **set_param**(param:
  :ref:\`Param\<enum_ConeTwistJoint3D_Param\>\`, value:
  :ref:\`float\<class_float\>\`)
- :ref:\`float\<class_float\>\` **get_param**(param:
  :ref:\`Param\<enum_ConeTwistJoint3D_Param\>\`) \|const\|

Swing is rotation from side to side, around the axis perpendicular to
the twist axis.

The swing span defines, how much rotation will not get corrected along
the swing axis.

Could be defined as looseness in the **ConeTwistJoint3D**.

If below 0.05, this behavior is locked.

------------------------------------------------------------------------

:ref:\`float\<class_float\>\` **twist_span** = `3.1415927`{.docutils
.literal} :ref:\`🔗\<class_ConeTwistJoint3D_property_twist_span\>\`

- \|void\| **set_param**(param:
  :ref:\`Param\<enum_ConeTwistJoint3D_Param\>\`, value:
  :ref:\`float\<class_float\>\`)
- :ref:\`float\<class_float\>\` **get_param**(param:
  :ref:\`Param\<enum_ConeTwistJoint3D_Param\>\`) \|const\|

Twist is the rotation around the twist axis, this value defined how far
the joint can twist.

Twist is locked if below 0.05.
:::

------------------------------------------------------------------------

::: {#method-descriptions .classref-descriptions-group .section}
## Method Descriptions

:ref:\`float\<class_float\>\` **get_param**(param:
:ref:\`Param\<enum_ConeTwistJoint3D_Param\>\`) \|const\|
:ref:\`🔗\<class_ConeTwistJoint3D_method_get_param\>\`

Returns the value of the specified parameter.

------------------------------------------------------------------------

\|void\| **set_param**(param:
:ref:\`Param\<enum_ConeTwistJoint3D_Param\>\`, value:
:ref:\`float\<class_float\>\`)
:ref:\`🔗\<class_ConeTwistJoint3D_method_set_param\>\`

Sets the value of the specified parameter.
:::
:::::::::
::::::::::
