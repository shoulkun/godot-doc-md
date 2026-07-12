::::::: document
  ------------- ------
  github_url:   hide
  ------------- ------

:::::: {#openxrcompositionlayerequirect .section}
[]{#class-openxrcompositionlayerequirect}

# OpenXRCompositionLayerEquirect

**Experimental:** This class may be changed or removed in future
versions.

**Inherits:**
:ref:\`OpenXRCompositionLayer\<class_OpenXRCompositionLayer\>\` **\<**
:ref:\`Node3D\<class_Node3D\>\` **\<** :ref:\`Node\<class_Node\>\`
**\<** :ref:\`Object\<class_Object\>\`

An OpenXR composition layer that is rendered as an internal slice of a
sphere.

::: {#description .classref-introduction-group .section}
## Description

An OpenXR composition layer that allows rendering a
:ref:\`SubViewport\<class_SubViewport\>\` on an internal slice of a
sphere.
:::

::: {#properties .classref-reftable-group .section}
## Properties

  ------------------------------- ------------------------------------------------------------------------------------------------------------- ---------------------------------
  :ref:\`float\<class_float\>\`   :ref:\`central_horizontal_angle\<class_OpenXRCompositionLayerEquirect_property_central_horizontal_angle\>\`   `1.5707964`{.docutils .literal}
  :ref:\`int\<class_int\>\`       :ref:\`fallback_segments\<class_OpenXRCompositionLayerEquirect_property_fallback_segments\>\`                 `10`{.docutils .literal}
  :ref:\`float\<class_float\>\`   :ref:\`lower_vertical_angle\<class_OpenXRCompositionLayerEquirect_property_lower_vertical_angle\>\`           `0.7853982`{.docutils .literal}
  :ref:\`float\<class_float\>\`   :ref:\`radius\<class_OpenXRCompositionLayerEquirect_property_radius\>\`                                       `1.0`{.docutils .literal}
  :ref:\`float\<class_float\>\`   :ref:\`upper_vertical_angle\<class_OpenXRCompositionLayerEquirect_property_upper_vertical_angle\>\`           `0.7853982`{.docutils .literal}
  ------------------------------- ------------------------------------------------------------------------------------------------------------- ---------------------------------
:::

------------------------------------------------------------------------

::: {#property-descriptions .classref-descriptions-group .section}
## Property Descriptions

:ref:\`float\<class_float\>\` **central_horizontal_angle** =
`1.5707964`{.docutils .literal}
:ref:\`🔗\<class_OpenXRCompositionLayerEquirect_property_central_horizontal_angle\>\`

- \|void\| **set_central_horizontal_angle**(value:
  :ref:\`float\<class_float\>\`)
- :ref:\`float\<class_float\>\` **get_central_horizontal_angle**()

The central horizontal angle of the sphere. Used to set the width.

------------------------------------------------------------------------

:ref:\`int\<class_int\>\` **fallback_segments** = `10`{.docutils
.literal}
:ref:\`🔗\<class_OpenXRCompositionLayerEquirect_property_fallback_segments\>\`

- \|void\| **set_fallback_segments**(value: :ref:\`int\<class_int\>\`)
- :ref:\`int\<class_int\>\` **get_fallback_segments**()

The number of segments to use in the fallback mesh.

------------------------------------------------------------------------

:ref:\`float\<class_float\>\` **lower_vertical_angle** =
`0.7853982`{.docutils .literal}
:ref:\`🔗\<class_OpenXRCompositionLayerEquirect_property_lower_vertical_angle\>\`

- \|void\| **set_lower_vertical_angle**(value:
  :ref:\`float\<class_float\>\`)
- :ref:\`float\<class_float\>\` **get_lower_vertical_angle**()

The lower vertical angle of the sphere. Used (together with
:ref:\`upper_vertical_angle\<class_OpenXRCompositionLayerEquirect_property_upper_vertical_angle\>\`)
to set the height.

------------------------------------------------------------------------

:ref:\`float\<class_float\>\` **radius** = `1.0`{.docutils .literal}
:ref:\`🔗\<class_OpenXRCompositionLayerEquirect_property_radius\>\`

- \|void\| **set_radius**(value: :ref:\`float\<class_float\>\`)
- :ref:\`float\<class_float\>\` **get_radius**()

The radius of the sphere.

------------------------------------------------------------------------

:ref:\`float\<class_float\>\` **upper_vertical_angle** =
`0.7853982`{.docutils .literal}
:ref:\`🔗\<class_OpenXRCompositionLayerEquirect_property_upper_vertical_angle\>\`

- \|void\| **set_upper_vertical_angle**(value:
  :ref:\`float\<class_float\>\`)
- :ref:\`float\<class_float\>\` **get_upper_vertical_angle**()

The upper vertical angle of the sphere. Used (together with
:ref:\`lower_vertical_angle\<class_OpenXRCompositionLayerEquirect_property_lower_vertical_angle\>\`)
to set the height.
:::
::::::
:::::::
