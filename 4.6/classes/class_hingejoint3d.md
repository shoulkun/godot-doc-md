:::::::::: document
  ------------- ------
  github_url:   hide
  ------------- ------

::::::::: {#hingejoint3d .section}
[]{#class-hingejoint3d}

# HingeJoint3D

**Inherits:** :ref:\`Joint3D\<class_Joint3D\>\` **\<**
:ref:\`Node3D\<class_Node3D\>\` **\<** :ref:\`Node\<class_Node\>\`
**\<** :ref:\`Object\<class_Object\>\`

A physics joint that restricts the rotation of a 3D physics body around
an axis relative to another physics body.

::: {#description .classref-introduction-group .section}
## Description

A physics joint that restricts the rotation of a 3D physics body around
an axis relative to another physics body. For example, Body A can be a
:ref:\`StaticBody3D\<class_StaticBody3D\>\` representing a door hinge
that a :ref:\`RigidBody3D\<class_RigidBody3D\>\` rotates around.
:::

::: {#properties .classref-reftable-group .section}
## Properties

  ------------------------------- ------------------------------------------------------------------------------------------- ------------------------------------------
  :ref:\`float\<class_float\>\`   :ref:\`angular_limit/bias\<class_HingeJoint3D_property_angular_limit/bias\>\`               `0.3`{.docutils .literal}
  :ref:\`bool\<class_bool\>\`     :ref:\`angular_limit/enable\<class_HingeJoint3D_property_angular_limit/enable\>\`           `false`{.docutils .literal}
  :ref:\`float\<class_float\>\`   :ref:\`angular_limit/lower\<class_HingeJoint3D_property_angular_limit/lower\>\`             [`-1.5707964`{.docutils .literal}](.pre)
  :ref:\`float\<class_float\>\`   :ref:\`angular_limit/relaxation\<class_HingeJoint3D_property_angular_limit/relaxation\>\`   `1.0`{.docutils .literal}
  :ref:\`float\<class_float\>\`   :ref:\`angular_limit/softness\<class_HingeJoint3D_property_angular_limit/softness\>\`       `0.9`{.docutils .literal}
  :ref:\`float\<class_float\>\`   :ref:\`angular_limit/upper\<class_HingeJoint3D_property_angular_limit/upper\>\`             `1.5707964`{.docutils .literal}
  :ref:\`bool\<class_bool\>\`     :ref:\`motor/enable\<class_HingeJoint3D_property_motor/enable\>\`                           `false`{.docutils .literal}
  :ref:\`float\<class_float\>\`   :ref:\`motor/max_impulse\<class_HingeJoint3D_property_motor/max_impulse\>\`                 `1.0`{.docutils .literal}
  :ref:\`float\<class_float\>\`   :ref:\`motor/target_velocity\<class_HingeJoint3D_property_motor/target_velocity\>\`         `1.0`{.docutils .literal}
  :ref:\`float\<class_float\>\`   :ref:\`params/bias\<class_HingeJoint3D_property_params/bias\>\`                             `0.3`{.docutils .literal}
  ------------------------------- ------------------------------------------------------------------------------------------- ------------------------------------------
:::

::: {#methods .classref-reftable-group .section}
## Methods

  ------------------------------- ---------------------------------------------------------------------------------------------------------------------------------------------------
  :ref:\`bool\<class_bool\>\`     :ref:\`get_flag\<class_HingeJoint3D_method_get_flag\>\`(flag: :ref:\`Flag\<enum_HingeJoint3D_Flag\>\`) \|const\|
  :ref:\`float\<class_float\>\`   :ref:\`get_param\<class_HingeJoint3D_method_get_param\>\`(param: :ref:\`Param\<enum_HingeJoint3D_Param\>\`) \|const\|
  \|void\|                        :ref:\`set_flag\<class_HingeJoint3D_method_set_flag\>\`(flag: :ref:\`Flag\<enum_HingeJoint3D_Flag\>\`, enabled: :ref:\`bool\<class_bool\>\`)
  \|void\|                        :ref:\`set_param\<class_HingeJoint3D_method_set_param\>\`(param: :ref:\`Param\<enum_HingeJoint3D_Param\>\`, value: :ref:\`float\<class_float\>\`)
  ------------------------------- ---------------------------------------------------------------------------------------------------------------------------------------------------
:::

------------------------------------------------------------------------

::: {#enumerations .classref-descriptions-group .section}
## Enumerations

enum **Param**: :ref:\`🔗\<enum_HingeJoint3D_Param\>\`

:ref:\`Param\<enum_HingeJoint3D_Param\>\` **PARAM_BIAS** = `0`{.docutils
.literal}

The speed with which the two bodies get pulled together when they move
in different directions.

:ref:\`Param\<enum_HingeJoint3D_Param\>\` **PARAM_LIMIT_UPPER** =
`1`{.docutils .literal}

The maximum rotation. Only active if
:ref:\`angular_limit/enable\<class_HingeJoint3D_property_angular_limit/enable\>\`
is `true`{.docutils .literal}.

:ref:\`Param\<enum_HingeJoint3D_Param\>\` **PARAM_LIMIT_LOWER** =
`2`{.docutils .literal}

The minimum rotation. Only active if
:ref:\`angular_limit/enable\<class_HingeJoint3D_property_angular_limit/enable\>\`
is `true`{.docutils .literal}.

:ref:\`Param\<enum_HingeJoint3D_Param\>\` **PARAM_LIMIT_BIAS** =
`3`{.docutils .literal}

The speed with which the rotation across the axis perpendicular to the
hinge gets corrected.

:ref:\`Param\<enum_HingeJoint3D_Param\>\` **PARAM_LIMIT_SOFTNESS** =
`4`{.docutils .literal}

**Deprecated:** This property is never used by the engine and is kept
for compatibility purpose.

:ref:\`Param\<enum_HingeJoint3D_Param\>\` **PARAM_LIMIT_RELAXATION** =
`5`{.docutils .literal}

The lower this value, the more the rotation gets slowed down.

:ref:\`Param\<enum_HingeJoint3D_Param\>\`
**PARAM_MOTOR_TARGET_VELOCITY** = `6`{.docutils .literal}

Target speed for the motor.

:ref:\`Param\<enum_HingeJoint3D_Param\>\` **PARAM_MOTOR_MAX_IMPULSE** =
`7`{.docutils .literal}

Maximum acceleration for the motor.

:ref:\`Param\<enum_HingeJoint3D_Param\>\` **PARAM_MAX** = `8`{.docutils
.literal}

Represents the size of the :ref:\`Param\<enum_HingeJoint3D_Param\>\`
enum.

------------------------------------------------------------------------

enum **Flag**: :ref:\`🔗\<enum_HingeJoint3D_Flag\>\`

:ref:\`Flag\<enum_HingeJoint3D_Flag\>\` **FLAG_USE_LIMIT** =
`0`{.docutils .literal}

If `true`{.docutils .literal}, the hinges maximum and minimum rotation,
defined by
:ref:\`angular_limit/lower\<class_HingeJoint3D_property_angular_limit/lower\>\`
and
:ref:\`angular_limit/upper\<class_HingeJoint3D_property_angular_limit/upper\>\`
has effects.

:ref:\`Flag\<enum_HingeJoint3D_Flag\>\` **FLAG_ENABLE_MOTOR** =
`1`{.docutils .literal}

When activated, a motor turns the hinge.

:ref:\`Flag\<enum_HingeJoint3D_Flag\>\` **FLAG_MAX** = `2`{.docutils
.literal}

Represents the size of the :ref:\`Flag\<enum_HingeJoint3D_Flag\>\` enum.
:::

------------------------------------------------------------------------

::: {#property-descriptions .classref-descriptions-group .section}
## Property Descriptions

:ref:\`float\<class_float\>\` **angular_limit/bias** = `0.3`{.docutils
.literal} :ref:\`🔗\<class_HingeJoint3D_property_angular_limit/bias\>\`

- \|void\| **set_param**(param:
  :ref:\`Param\<enum_HingeJoint3D_Param\>\`, value:
  :ref:\`float\<class_float\>\`)
- :ref:\`float\<class_float\>\` **get_param**(param:
  :ref:\`Param\<enum_HingeJoint3D_Param\>\`) \|const\|

The speed with which the rotation across the axis perpendicular to the
hinge gets corrected.

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **angular_limit/enable** = `false`{.docutils
.literal}
:ref:\`🔗\<class_HingeJoint3D_property_angular_limit/enable\>\`

- \|void\| **set_flag**(flag: :ref:\`Flag\<enum_HingeJoint3D_Flag\>\`,
  enabled: :ref:\`bool\<class_bool\>\`)
- :ref:\`bool\<class_bool\>\` **get_flag**(flag:
  :ref:\`Flag\<enum_HingeJoint3D_Flag\>\`) \|const\|

If `true`{.docutils .literal}, the hinges maximum and minimum rotation,
defined by
:ref:\`angular_limit/lower\<class_HingeJoint3D_property_angular_limit/lower\>\`
and
:ref:\`angular_limit/upper\<class_HingeJoint3D_property_angular_limit/upper\>\`
has effects.

------------------------------------------------------------------------

:ref:\`float\<class_float\>\` **angular_limit/lower** =
[`-1.5707964`{.docutils .literal}](.pre)
:ref:\`🔗\<class_HingeJoint3D_property_angular_limit/lower\>\`

- \|void\| **set_param**(param:
  :ref:\`Param\<enum_HingeJoint3D_Param\>\`, value:
  :ref:\`float\<class_float\>\`)
- :ref:\`float\<class_float\>\` **get_param**(param:
  :ref:\`Param\<enum_HingeJoint3D_Param\>\`) \|const\|

The minimum rotation. Only active if
:ref:\`angular_limit/enable\<class_HingeJoint3D_property_angular_limit/enable\>\`
is `true`{.docutils .literal}.

------------------------------------------------------------------------

:ref:\`float\<class_float\>\` **angular_limit/relaxation** =
`1.0`{.docutils .literal}
:ref:\`🔗\<class_HingeJoint3D_property_angular_limit/relaxation\>\`

- \|void\| **set_param**(param:
  :ref:\`Param\<enum_HingeJoint3D_Param\>\`, value:
  :ref:\`float\<class_float\>\`)
- :ref:\`float\<class_float\>\` **get_param**(param:
  :ref:\`Param\<enum_HingeJoint3D_Param\>\`) \|const\|

The lower this value, the more the rotation gets slowed down.

------------------------------------------------------------------------

:ref:\`float\<class_float\>\` **angular_limit/softness** =
`0.9`{.docutils .literal}
:ref:\`🔗\<class_HingeJoint3D_property_angular_limit/softness\>\`

- \|void\| **set_param**(param:
  :ref:\`Param\<enum_HingeJoint3D_Param\>\`, value:
  :ref:\`float\<class_float\>\`)
- :ref:\`float\<class_float\>\` **get_param**(param:
  :ref:\`Param\<enum_HingeJoint3D_Param\>\`) \|const\|

**Deprecated:** This property is never set by the engine and is kept for
compatibility purposes.

------------------------------------------------------------------------

:ref:\`float\<class_float\>\` **angular_limit/upper** =
`1.5707964`{.docutils .literal}
:ref:\`🔗\<class_HingeJoint3D_property_angular_limit/upper\>\`

- \|void\| **set_param**(param:
  :ref:\`Param\<enum_HingeJoint3D_Param\>\`, value:
  :ref:\`float\<class_float\>\`)
- :ref:\`float\<class_float\>\` **get_param**(param:
  :ref:\`Param\<enum_HingeJoint3D_Param\>\`) \|const\|

The maximum rotation. Only active if
:ref:\`angular_limit/enable\<class_HingeJoint3D_property_angular_limit/enable\>\`
is `true`{.docutils .literal}.

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **motor/enable** = `false`{.docutils
.literal} :ref:\`🔗\<class_HingeJoint3D_property_motor/enable\>\`

- \|void\| **set_flag**(flag: :ref:\`Flag\<enum_HingeJoint3D_Flag\>\`,
  enabled: :ref:\`bool\<class_bool\>\`)
- :ref:\`bool\<class_bool\>\` **get_flag**(flag:
  :ref:\`Flag\<enum_HingeJoint3D_Flag\>\`) \|const\|

When activated, a motor turns the hinge.

------------------------------------------------------------------------

:ref:\`float\<class_float\>\` **motor/max_impulse** = `1.0`{.docutils
.literal} :ref:\`🔗\<class_HingeJoint3D_property_motor/max_impulse\>\`

- \|void\| **set_param**(param:
  :ref:\`Param\<enum_HingeJoint3D_Param\>\`, value:
  :ref:\`float\<class_float\>\`)
- :ref:\`float\<class_float\>\` **get_param**(param:
  :ref:\`Param\<enum_HingeJoint3D_Param\>\`) \|const\|

Maximum acceleration for the motor.

------------------------------------------------------------------------

:ref:\`float\<class_float\>\` **motor/target_velocity** =
`1.0`{.docutils .literal}
:ref:\`🔗\<class_HingeJoint3D_property_motor/target_velocity\>\`

- \|void\| **set_param**(param:
  :ref:\`Param\<enum_HingeJoint3D_Param\>\`, value:
  :ref:\`float\<class_float\>\`)
- :ref:\`float\<class_float\>\` **get_param**(param:
  :ref:\`Param\<enum_HingeJoint3D_Param\>\`) \|const\|

Target speed for the motor.

------------------------------------------------------------------------

:ref:\`float\<class_float\>\` **params/bias** = `0.3`{.docutils
.literal} :ref:\`🔗\<class_HingeJoint3D_property_params/bias\>\`

- \|void\| **set_param**(param:
  :ref:\`Param\<enum_HingeJoint3D_Param\>\`, value:
  :ref:\`float\<class_float\>\`)
- :ref:\`float\<class_float\>\` **get_param**(param:
  :ref:\`Param\<enum_HingeJoint3D_Param\>\`) \|const\|

The speed with which the two bodies get pulled together when they move
in different directions.
:::

------------------------------------------------------------------------

::: {#method-descriptions .classref-descriptions-group .section}
## Method Descriptions

:ref:\`bool\<class_bool\>\` **get_flag**(flag:
:ref:\`Flag\<enum_HingeJoint3D_Flag\>\`) \|const\|
:ref:\`🔗\<class_HingeJoint3D_method_get_flag\>\`

Returns the value of the specified flag.

------------------------------------------------------------------------

:ref:\`float\<class_float\>\` **get_param**(param:
:ref:\`Param\<enum_HingeJoint3D_Param\>\`) \|const\|
:ref:\`🔗\<class_HingeJoint3D_method_get_param\>\`

Returns the value of the specified parameter.

------------------------------------------------------------------------

\|void\| **set_flag**(flag: :ref:\`Flag\<enum_HingeJoint3D_Flag\>\`,
enabled: :ref:\`bool\<class_bool\>\`)
:ref:\`🔗\<class_HingeJoint3D_method_set_flag\>\`

If `true`{.docutils .literal}, enables the specified flag.

------------------------------------------------------------------------

\|void\| **set_param**(param: :ref:\`Param\<enum_HingeJoint3D_Param\>\`,
value: :ref:\`float\<class_float\>\`)
:ref:\`🔗\<class_HingeJoint3D_method_set_param\>\`

Sets the value of the specified parameter.
:::
:::::::::
::::::::::
