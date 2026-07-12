:::::::::: document
  ------------- ------
  github_url:   hide
  ------------- ------

::::::::: {#pinjoint3d .section}
[]{#class-pinjoint3d}

# PinJoint3D

**Inherits:** :ref:\`Joint3D\<class_Joint3D\>\` **\<**
:ref:\`Node3D\<class_Node3D\>\` **\<** :ref:\`Node\<class_Node\>\`
**\<** :ref:\`Object\<class_Object\>\`

A physics joint that attaches two 3D physics bodies at a single point,
allowing them to freely rotate.

::: {#description .classref-introduction-group .section}
## Description

A physics joint that attaches two 3D physics bodies at a single point,
allowing them to freely rotate. For example, a
:ref:\`RigidBody3D\<class_RigidBody3D\>\` can be attached to a
:ref:\`StaticBody3D\<class_StaticBody3D\>\` to create a pendulum or a
seesaw.
:::

::: {#properties .classref-reftable-group .section}
## Properties

  ------------------------------- --------------------------------------------------------------------------------- ---------------------------
  :ref:\`float\<class_float\>\`   :ref:\`params/bias\<class_PinJoint3D_property_params/bias\>\`                     `0.3`{.docutils .literal}
  :ref:\`float\<class_float\>\`   :ref:\`params/damping\<class_PinJoint3D_property_params/damping\>\`               `1.0`{.docutils .literal}
  :ref:\`float\<class_float\>\`   :ref:\`params/impulse_clamp\<class_PinJoint3D_property_params/impulse_clamp\>\`   `0.0`{.docutils .literal}
  ------------------------------- --------------------------------------------------------------------------------- ---------------------------
:::

::: {#methods .classref-reftable-group .section}
## Methods

  ------------------------------- -----------------------------------------------------------------------------------------------------------------------------------------------
  :ref:\`float\<class_float\>\`   :ref:\`get_param\<class_PinJoint3D_method_get_param\>\`(param: :ref:\`Param\<enum_PinJoint3D_Param\>\`) \|const\|
  \|void\|                        :ref:\`set_param\<class_PinJoint3D_method_set_param\>\`(param: :ref:\`Param\<enum_PinJoint3D_Param\>\`, value: :ref:\`float\<class_float\>\`)
  ------------------------------- -----------------------------------------------------------------------------------------------------------------------------------------------
:::

------------------------------------------------------------------------

::: {#enumerations .classref-descriptions-group .section}
## Enumerations

enum **Param**: :ref:\`🔗\<enum_PinJoint3D_Param\>\`

:ref:\`Param\<enum_PinJoint3D_Param\>\` **PARAM_BIAS** = `0`{.docutils
.literal}

The force with which the pinned objects stay in positional relation to
each other. The higher, the stronger.

:ref:\`Param\<enum_PinJoint3D_Param\>\` **PARAM_DAMPING** =
`1`{.docutils .literal}

The force with which the pinned objects stay in velocity relation to
each other. The higher, the stronger.

:ref:\`Param\<enum_PinJoint3D_Param\>\` **PARAM_IMPULSE_CLAMP** =
`2`{.docutils .literal}

If above 0, this value is the maximum value for an impulse that this
Joint3D produces.
:::

------------------------------------------------------------------------

::: {#property-descriptions .classref-descriptions-group .section}
## Property Descriptions

:ref:\`float\<class_float\>\` **params/bias** = `0.3`{.docutils
.literal} :ref:\`🔗\<class_PinJoint3D_property_params/bias\>\`

- \|void\| **set_param**(param: :ref:\`Param\<enum_PinJoint3D_Param\>\`,
  value: :ref:\`float\<class_float\>\`)
- :ref:\`float\<class_float\>\` **get_param**(param:
  :ref:\`Param\<enum_PinJoint3D_Param\>\`) \|const\|

The force with which the pinned objects stay in positional relation to
each other. The higher, the stronger.

------------------------------------------------------------------------

:ref:\`float\<class_float\>\` **params/damping** = `1.0`{.docutils
.literal} :ref:\`🔗\<class_PinJoint3D_property_params/damping\>\`

- \|void\| **set_param**(param: :ref:\`Param\<enum_PinJoint3D_Param\>\`,
  value: :ref:\`float\<class_float\>\`)
- :ref:\`float\<class_float\>\` **get_param**(param:
  :ref:\`Param\<enum_PinJoint3D_Param\>\`) \|const\|

The force with which the pinned objects stay in velocity relation to
each other. The higher, the stronger.

------------------------------------------------------------------------

:ref:\`float\<class_float\>\` **params/impulse_clamp** = `0.0`{.docutils
.literal} :ref:\`🔗\<class_PinJoint3D_property_params/impulse_clamp\>\`

- \|void\| **set_param**(param: :ref:\`Param\<enum_PinJoint3D_Param\>\`,
  value: :ref:\`float\<class_float\>\`)
- :ref:\`float\<class_float\>\` **get_param**(param:
  :ref:\`Param\<enum_PinJoint3D_Param\>\`) \|const\|

If above 0, this value is the maximum value for an impulse that this
Joint3D produces.
:::

------------------------------------------------------------------------

::: {#method-descriptions .classref-descriptions-group .section}
## Method Descriptions

:ref:\`float\<class_float\>\` **get_param**(param:
:ref:\`Param\<enum_PinJoint3D_Param\>\`) \|const\|
:ref:\`🔗\<class_PinJoint3D_method_get_param\>\`

Returns the value of the specified parameter.

------------------------------------------------------------------------

\|void\| **set_param**(param: :ref:\`Param\<enum_PinJoint3D_Param\>\`,
value: :ref:\`float\<class_float\>\`)
:ref:\`🔗\<class_PinJoint3D_method_set_param\>\`

Sets the value of the specified parameter.
:::
:::::::::
::::::::::
