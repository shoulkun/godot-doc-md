::::::::: document
  ------------- ------
  github_url:   hide
  ------------- ------

:::::::: {#xrbodymodifier3d .section}
[]{#class-xrbodymodifier3d}

# XRBodyModifier3D

**Experimental:** This class may be changed or removed in future
versions.

**Inherits:** :ref:\`SkeletonModifier3D\<class_SkeletonModifier3D\>\`
**\<** :ref:\`Node3D\<class_Node3D\>\` **\<**
:ref:\`Node\<class_Node\>\` **\<** :ref:\`Object\<class_Object\>\`

A node for driving body meshes from
:ref:\`XRBodyTracker\<class_XRBodyTracker\>\` data.

::: {#description .classref-introduction-group .section}
## Description

This node uses body tracking data from an
:ref:\`XRBodyTracker\<class_XRBodyTracker\>\` to pose the skeleton of a
body mesh.

Positioning of the body is performed by creating an
:ref:\`XRNode3D\<class_XRNode3D\>\` ancestor of the body mesh driven by
the same :ref:\`XRBodyTracker\<class_XRBodyTracker\>\`.

The body tracking position-data is scaled by
:ref:\`Skeleton3D.motion_scale\<class_Skeleton3D_property_motion_scale\>\`
when applied to the skeleton, which can be used to adjust the tracked
body to match the scale of the body model.
:::

::: {#tutorials .classref-introduction-group .section}
## Tutorials

- :doc:\`XR documentation index \<../tutorials/xr/index\>\`
:::

::: {#properties .classref-reftable-group .section}
## Properties

  ------------------------------------------------------------------------- ----------------------------------------------------------------------- -----------------------------------------------------
  :ref:\`StringName\<class_StringName\>\`                                   :ref:\`body_tracker\<class_XRBodyModifier3D_property_body_tracker\>\`   [`&"/user/body_tracker"`{.docutils .literal}](.pre)
  \|bitfield\|\[:ref:\`BodyUpdate\<enum_XRBodyModifier3D_BodyUpdate\>\`\]   :ref:\`body_update\<class_XRBodyModifier3D_property_body_update\>\`     `7`{.docutils .literal}
  :ref:\`BoneUpdate\<enum_XRBodyModifier3D_BoneUpdate\>\`                   :ref:\`bone_update\<class_XRBodyModifier3D_property_bone_update\>\`     `0`{.docutils .literal}
  ------------------------------------------------------------------------- ----------------------------------------------------------------------- -----------------------------------------------------
:::

------------------------------------------------------------------------

::: {#enumerations .classref-descriptions-group .section}
## Enumerations

flags **BodyUpdate**: :ref:\`🔗\<enum_XRBodyModifier3D_BodyUpdate\>\`

:ref:\`BodyUpdate\<enum_XRBodyModifier3D_BodyUpdate\>\`
**BODY_UPDATE_UPPER_BODY** = `1`{.docutils .literal}

The skeleton\'s upper body joints are updated.

:ref:\`BodyUpdate\<enum_XRBodyModifier3D_BodyUpdate\>\`
**BODY_UPDATE_LOWER_BODY** = `2`{.docutils .literal}

The skeleton\'s lower body joints are updated.

:ref:\`BodyUpdate\<enum_XRBodyModifier3D_BodyUpdate\>\`
**BODY_UPDATE_HANDS** = `4`{.docutils .literal}

The skeleton\'s hand joints are updated.

------------------------------------------------------------------------

enum **BoneUpdate**: :ref:\`🔗\<enum_XRBodyModifier3D_BoneUpdate\>\`

:ref:\`BoneUpdate\<enum_XRBodyModifier3D_BoneUpdate\>\`
**BONE_UPDATE_FULL** = `0`{.docutils .literal}

The skeleton\'s bones are fully updated (both position and rotation) to
match the tracked bones.

:ref:\`BoneUpdate\<enum_XRBodyModifier3D_BoneUpdate\>\`
**BONE_UPDATE_ROTATION_ONLY** = `1`{.docutils .literal}

The skeleton\'s bones are only rotated to align with the tracked bones,
preserving bone length.

:ref:\`BoneUpdate\<enum_XRBodyModifier3D_BoneUpdate\>\`
**BONE_UPDATE_MAX** = `2`{.docutils .literal}

Represents the size of the
:ref:\`BoneUpdate\<enum_XRBodyModifier3D_BoneUpdate\>\` enum.
:::

------------------------------------------------------------------------

::: {#property-descriptions .classref-descriptions-group .section}
## Property Descriptions

:ref:\`StringName\<class_StringName\>\` **body_tracker** =
[`&"/user/body_tracker"`{.docutils .literal}](.pre)
:ref:\`🔗\<class_XRBodyModifier3D_property_body_tracker\>\`

- \|void\| **set_body_tracker**(value:
  :ref:\`StringName\<class_StringName\>\`)
- :ref:\`StringName\<class_StringName\>\` **get_body_tracker**()

The name of the :ref:\`XRBodyTracker\<class_XRBodyTracker\>\` registered
with :ref:\`XRServer\<class_XRServer\>\` to obtain the body tracking
data from.

------------------------------------------------------------------------

\|bitfield\|\[:ref:\`BodyUpdate\<enum_XRBodyModifier3D_BodyUpdate\>\`\]
**body_update** = `7`{.docutils .literal}
:ref:\`🔗\<class_XRBodyModifier3D_property_body_update\>\`

- \|void\| **set_body_update**(value:
  \|bitfield\|\[:ref:\`BodyUpdate\<enum_XRBodyModifier3D_BodyUpdate\>\`\])
- \|bitfield\|\[:ref:\`BodyUpdate\<enum_XRBodyModifier3D_BodyUpdate\>\`\]
  **get_body_update**()

Specifies the body parts to update.

------------------------------------------------------------------------

:ref:\`BoneUpdate\<enum_XRBodyModifier3D_BoneUpdate\>\` **bone_update**
= `0`{.docutils .literal}
:ref:\`🔗\<class_XRBodyModifier3D_property_bone_update\>\`

- \|void\| **set_bone_update**(value:
  :ref:\`BoneUpdate\<enum_XRBodyModifier3D_BoneUpdate\>\`)
- :ref:\`BoneUpdate\<enum_XRBodyModifier3D_BoneUpdate\>\`
  **get_bone_update**()

Specifies the type of updates to perform on the bones.
:::
::::::::
:::::::::
