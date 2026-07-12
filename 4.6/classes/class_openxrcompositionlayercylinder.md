::::::: document
  ------------- ------
  github_url:   hide
  ------------- ------

:::::: {#openxrcompositionlayercylinder .section}
[]{#class-openxrcompositionlayercylinder}

# OpenXRCompositionLayerCylinder

**Experimental:** This class may be changed or removed in future
versions.

**Inherits:**
:ref:\`OpenXRCompositionLayer\<class_OpenXRCompositionLayer\>\` **\<**
:ref:\`Node3D\<class_Node3D\>\` **\<** :ref:\`Node\<class_Node\>\`
**\<** :ref:\`Object\<class_Object\>\`

An OpenXR composition layer that is rendered as an internal slice of a
cylinder.

::: {#description .classref-introduction-group .section}
## Description

An OpenXR composition layer that allows rendering a
:ref:\`SubViewport\<class_SubViewport\>\` on an internal slice of a
cylinder.
:::

::: {#properties .classref-reftable-group .section}
## Properties

  ------------------------------- ----------------------------------------------------------------------------------------------- ---------------------------------
  :ref:\`float\<class_float\>\`   :ref:\`aspect_ratio\<class_OpenXRCompositionLayerCylinder_property_aspect_ratio\>\`             `1.0`{.docutils .literal}
  :ref:\`float\<class_float\>\`   :ref:\`central_angle\<class_OpenXRCompositionLayerCylinder_property_central_angle\>\`           `1.5707964`{.docutils .literal}
  :ref:\`int\<class_int\>\`       :ref:\`fallback_segments\<class_OpenXRCompositionLayerCylinder_property_fallback_segments\>\`   `10`{.docutils .literal}
  :ref:\`float\<class_float\>\`   :ref:\`radius\<class_OpenXRCompositionLayerCylinder_property_radius\>\`                         `1.0`{.docutils .literal}
  ------------------------------- ----------------------------------------------------------------------------------------------- ---------------------------------
:::

------------------------------------------------------------------------

::: {#property-descriptions .classref-descriptions-group .section}
## Property Descriptions

:ref:\`float\<class_float\>\` **aspect_ratio** = `1.0`{.docutils
.literal}
:ref:\`🔗\<class_OpenXRCompositionLayerCylinder_property_aspect_ratio\>\`

- \|void\| **set_aspect_ratio**(value: :ref:\`float\<class_float\>\`)
- :ref:\`float\<class_float\>\` **get_aspect_ratio**()

The aspect ratio of the slice. Used to set the height relative to the
width.

------------------------------------------------------------------------

:ref:\`float\<class_float\>\` **central_angle** = `1.5707964`{.docutils
.literal}
:ref:\`🔗\<class_OpenXRCompositionLayerCylinder_property_central_angle\>\`

- \|void\| **set_central_angle**(value: :ref:\`float\<class_float\>\`)
- :ref:\`float\<class_float\>\` **get_central_angle**()

The central angle of the cylinder. Used to set the width.

------------------------------------------------------------------------

:ref:\`int\<class_int\>\` **fallback_segments** = `10`{.docutils
.literal}
:ref:\`🔗\<class_OpenXRCompositionLayerCylinder_property_fallback_segments\>\`

- \|void\| **set_fallback_segments**(value: :ref:\`int\<class_int\>\`)
- :ref:\`int\<class_int\>\` **get_fallback_segments**()

The number of segments to use in the fallback mesh.

------------------------------------------------------------------------

:ref:\`float\<class_float\>\` **radius** = `1.0`{.docutils .literal}
:ref:\`🔗\<class_OpenXRCompositionLayerCylinder_property_radius\>\`

- \|void\| **set_radius**(value: :ref:\`float\<class_float\>\`)
- :ref:\`float\<class_float\>\` **get_radius**()

The radius of the cylinder.
:::
::::::
:::::::
