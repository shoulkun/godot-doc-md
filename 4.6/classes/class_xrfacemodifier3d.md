:::::::: document
  ------------- ------
  github_url:   hide
  ------------- ------

::::::: {#xrfacemodifier3d .section}
[]{#class-xrfacemodifier3d}

# XRFaceModifier3D

**Experimental:** This class may be changed or removed in future
versions.

**Inherits:** :ref:\`Node3D\<class_Node3D\>\` **\<**
:ref:\`Node\<class_Node\>\` **\<** :ref:\`Object\<class_Object\>\`

A node for driving standard face meshes from
:ref:\`XRFaceTracker\<class_XRFaceTracker\>\` weights.

::: {#description .classref-introduction-group .section}
## Description

This node applies weights from an
:ref:\`XRFaceTracker\<class_XRFaceTracker\>\` to a mesh with supporting
face blend shapes.

The [Unified
Expressions](https://docs.vrcft.io/docs/tutorial-avatars/tutorial-avatars-extras/unified-blendshapes){.reference
.external} blend shapes are supported, as well as ARKit and SRanipal
blend shapes.

The node attempts to identify blend shapes based on name matching. Blend
shapes should match the names listed in the [Unified Expressions
Compatibility](https://docs.vrcft.io/docs/tutorial-avatars/tutorial-avatars-extras/compatibility/overview){.reference
.external} chart.
:::

::: {#tutorials .classref-introduction-group .section}
## Tutorials

- :doc:\`XR documentation index \<../tutorials/xr/index\>\`
:::

::: {#properties .classref-reftable-group .section}
## Properties

  ----------------------------------------- ----------------------------------------------------------------------- -----------------------------------------------------
  :ref:\`StringName\<class_StringName\>\`   :ref:\`face_tracker\<class_XRFaceModifier3D_property_face_tracker\>\`   [`&"/user/face_tracker"`{.docutils .literal}](.pre)
  :ref:\`NodePath\<class_NodePath\>\`       :ref:\`target\<class_XRFaceModifier3D_property_target\>\`               [`NodePath("")`{.docutils .literal}](.pre)
  ----------------------------------------- ----------------------------------------------------------------------- -----------------------------------------------------
:::

------------------------------------------------------------------------

::: {#property-descriptions .classref-descriptions-group .section}
## Property Descriptions

:ref:\`StringName\<class_StringName\>\` **face_tracker** =
[`&"/user/face_tracker"`{.docutils .literal}](.pre)
:ref:\`🔗\<class_XRFaceModifier3D_property_face_tracker\>\`

- \|void\| **set_face_tracker**(value:
  :ref:\`StringName\<class_StringName\>\`)
- :ref:\`StringName\<class_StringName\>\` **get_face_tracker**()

The :ref:\`XRFaceTracker\<class_XRFaceTracker\>\` path.

------------------------------------------------------------------------

:ref:\`NodePath\<class_NodePath\>\` **target** =
[`NodePath("")`{.docutils .literal}](.pre)
:ref:\`🔗\<class_XRFaceModifier3D_property_target\>\`

- \|void\| **set_target**(value: :ref:\`NodePath\<class_NodePath\>\`)
- :ref:\`NodePath\<class_NodePath\>\` **get_target**()

The :ref:\`NodePath\<class_NodePath\>\` of the face
:ref:\`MeshInstance3D\<class_MeshInstance3D\>\`.
:::
:::::::
::::::::
