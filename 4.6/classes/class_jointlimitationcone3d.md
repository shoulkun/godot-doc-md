::::::: document
  ------------- ------
  github_url:   hide
  ------------- ------

:::::: {#jointlimitationcone3d .section}
[]{#class-jointlimitationcone3d}

# JointLimitationCone3D

**Inherits:** :ref:\`JointLimitation3D\<class_JointLimitation3D\>\`
**\<** :ref:\`Resource\<class_Resource\>\` **\<**
:ref:\`RefCounted\<class_RefCounted\>\` **\<**
:ref:\`Object\<class_Object\>\`

A cone shape limitation that interacts with
:ref:\`ChainIK3D\<class_ChainIK3D\>\`.

::: {#description .classref-introduction-group .section}
## Description

A cone shape limitation that interacts with
:ref:\`ChainIK3D\<class_ChainIK3D\>\`.
:::

::: {#properties .classref-reftable-group .section}
## Properties

  ------------------------------- -------------------------------------------------------------- ---------------------------------
  :ref:\`float\<class_float\>\`   :ref:\`angle\<class_JointLimitationCone3D_property_angle\>\`   `1.5707964`{.docutils .literal}
  ------------------------------- -------------------------------------------------------------- ---------------------------------
:::

------------------------------------------------------------------------

::: {#property-descriptions .classref-descriptions-group .section}
## Property Descriptions

:ref:\`float\<class_float\>\` **angle** = `1.5707964`{.docutils
.literal} :ref:\`🔗\<class_JointLimitationCone3D_property_angle\>\`

- \|void\| **set_angle**(value: :ref:\`float\<class_float\>\`)
- :ref:\`float\<class_float\>\` **get_angle**()

The radius range of the hole made by the cone.

`0`{.docutils .literal} degrees makes a sphere without hole,
`180`{.docutils .literal} degrees makes a hemisphere, and
`360`{.docutils .literal} degrees become empty (no limitation).
:::
::::::
:::::::
