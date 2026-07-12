::::::::: document
  ------------- ------
  github_url:   hide
  ------------- ------

:::::::: {#splineik3d .section}
[]{#class-splineik3d}

# SplineIK3D

**Inherits:** :ref:\`ChainIK3D\<class_ChainIK3D\>\` **\<**
:ref:\`IKModifier3D\<class_IKModifier3D\>\` **\<**
:ref:\`SkeletonModifier3D\<class_SkeletonModifier3D\>\` **\<**
:ref:\`Node3D\<class_Node3D\>\` **\<** :ref:\`Node\<class_Node\>\`
**\<** :ref:\`Object\<class_Object\>\`

A :ref:\`SkeletonModifier3D\<class_SkeletonModifier3D\>\` for aligning
bones along a :ref:\`Path3D\<class_Path3D\>\`.

::: {#description .classref-introduction-group .section}
## Description

A :ref:\`SkeletonModifier3D\<class_SkeletonModifier3D\>\` for aligning
bones along a :ref:\`Path3D\<class_Path3D\>\`. The smoothness of the
fitting depends on the
:ref:\`Curve3D.bake_interval\<class_Curve3D_property_bake_interval\>\`.

If you want the :ref:\`Path3D\<class_Path3D\>\` to attach to a specific
bone, it is recommended to place a
:ref:\`ModifierBoneTarget3D\<class_ModifierBoneTarget3D\>\` before the
**SplineIK3D** in the
:ref:\`SkeletonModifier3D\<class_SkeletonModifier3D\>\` list (children
of the :ref:\`Skeleton3D\<class_Skeleton3D\>\`), and then place a
:ref:\`Path3D\<class_Path3D\>\` as the
:ref:\`ModifierBoneTarget3D\<class_ModifierBoneTarget3D\>\`\'s child.

Bone twist is determined based on the
:ref:\`Curve3D.get_point_tilt()\<class_Curve3D_method_get_point_tilt\>\`.

If the root bone joint and the start point of the
:ref:\`Curve3D\<class_Curve3D\>\` are separated, it assumes that there
is a linear line segment between them. This means that the vector
pointing toward the start point of the :ref:\`Curve3D\<class_Curve3D\>\`
takes precedence over the shortest intersection point along the
:ref:\`Curve3D\<class_Curve3D\>\`.

If the end bone joint exceeds the path length, it is bent as close as
possible to the end point of the :ref:\`Curve3D\<class_Curve3D\>\`.
:::

::: {#properties .classref-reftable-group .section}
## Properties

  --------------------------- ------------------------------------------------------------------- -------------------------
  :ref:\`int\<class_int\>\`   :ref:\`setting_count\<class_SplineIK3D_property_setting_count\>\`   `0`{.docutils .literal}
  --------------------------- ------------------------------------------------------------------- -------------------------
:::

::: {#methods .classref-reftable-group .section}
## Methods

  ------------------------------------- -----------------------------------------------------------------------------------------------------------------------------------------------
  :ref:\`NodePath\<class_NodePath\>\`   :ref:\`get_path_3d\<class_SplineIK3D_method_get_path_3d\>\`(index: :ref:\`int\<class_int\>\`) \|const\|
  :ref:\`int\<class_int\>\`             :ref:\`get_tilt_fade_in\<class_SplineIK3D_method_get_tilt_fade_in\>\`(index: :ref:\`int\<class_int\>\`) \|const\|
  :ref:\`int\<class_int\>\`             :ref:\`get_tilt_fade_out\<class_SplineIK3D_method_get_tilt_fade_out\>\`(index: :ref:\`int\<class_int\>\`) \|const\|
  :ref:\`bool\<class_bool\>\`           :ref:\`is_tilt_enabled\<class_SplineIK3D_method_is_tilt_enabled\>\`(index: :ref:\`int\<class_int\>\`) \|const\|
  \|void\|                              :ref:\`set_path_3d\<class_SplineIK3D_method_set_path_3d\>\`(index: :ref:\`int\<class_int\>\`, path_3d: :ref:\`NodePath\<class_NodePath\>\`)
  \|void\|                              :ref:\`set_tilt_enabled\<class_SplineIK3D_method_set_tilt_enabled\>\`(index: :ref:\`int\<class_int\>\`, enabled: :ref:\`bool\<class_bool\>\`)
  \|void\|                              :ref:\`set_tilt_fade_in\<class_SplineIK3D_method_set_tilt_fade_in\>\`(index: :ref:\`int\<class_int\>\`, size: :ref:\`int\<class_int\>\`)
  \|void\|                              :ref:\`set_tilt_fade_out\<class_SplineIK3D_method_set_tilt_fade_out\>\`(index: :ref:\`int\<class_int\>\`, size: :ref:\`int\<class_int\>\`)
  ------------------------------------- -----------------------------------------------------------------------------------------------------------------------------------------------
:::

------------------------------------------------------------------------

::: {#property-descriptions .classref-descriptions-group .section}
## Property Descriptions

:ref:\`int\<class_int\>\` **setting_count** = `0`{.docutils .literal}
:ref:\`🔗\<class_SplineIK3D_property_setting_count\>\`

- \|void\| **set_setting_count**(value: :ref:\`int\<class_int\>\`)
- :ref:\`int\<class_int\>\` **get_setting_count**()

The number of settings.
:::

------------------------------------------------------------------------

::: {#method-descriptions .classref-descriptions-group .section}
## Method Descriptions

:ref:\`NodePath\<class_NodePath\>\` **get_path_3d**(index:
:ref:\`int\<class_int\>\`) \|const\|
:ref:\`🔗\<class_SplineIK3D_method_get_path_3d\>\`

Returns the node path of the :ref:\`Path3D\<class_Path3D\>\` which is
describing the path.

------------------------------------------------------------------------

:ref:\`int\<class_int\>\` **get_tilt_fade_in**(index:
:ref:\`int\<class_int\>\`) \|const\|
:ref:\`🔗\<class_SplineIK3D_method_get_tilt_fade_in\>\`

Returns the tilt interpolation method used between the root bone and the
start point of the :ref:\`Curve3D\<class_Curve3D\>\` when they are
apart. See also
:ref:\`set_tilt_fade_in()\<class_SplineIK3D_method_set_tilt_fade_in\>\`.

------------------------------------------------------------------------

:ref:\`int\<class_int\>\` **get_tilt_fade_out**(index:
:ref:\`int\<class_int\>\`) \|const\|
:ref:\`🔗\<class_SplineIK3D_method_get_tilt_fade_out\>\`

Returns the tilt interpolation method used between the end bone and the
end point of the :ref:\`Curve3D\<class_Curve3D\>\` when they are apart.
See also
:ref:\`set_tilt_fade_out()\<class_SplineIK3D_method_set_tilt_fade_out\>\`.

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **is_tilt_enabled**(index:
:ref:\`int\<class_int\>\`) \|const\|
:ref:\`🔗\<class_SplineIK3D_method_is_tilt_enabled\>\`

Returns if the tilt property of the :ref:\`Curve3D\<class_Curve3D\>\`
affects the bone twist.

------------------------------------------------------------------------

\|void\| **set_path_3d**(index: :ref:\`int\<class_int\>\`, path_3d:
:ref:\`NodePath\<class_NodePath\>\`)
:ref:\`🔗\<class_SplineIK3D_method_set_path_3d\>\`

Sets the node path of the :ref:\`Path3D\<class_Path3D\>\` which is
describing the path.

------------------------------------------------------------------------

\|void\| **set_tilt_enabled**(index: :ref:\`int\<class_int\>\`, enabled:
:ref:\`bool\<class_bool\>\`)
:ref:\`🔗\<class_SplineIK3D_method_set_tilt_enabled\>\`

Sets if the tilt property of the :ref:\`Curve3D\<class_Curve3D\>\`
should affect the bone twist.

------------------------------------------------------------------------

\|void\| **set_tilt_fade_in**(index: :ref:\`int\<class_int\>\`, size:
:ref:\`int\<class_int\>\`)
:ref:\`🔗\<class_SplineIK3D_method_set_tilt_fade_in\>\`

If `size`{.docutils .literal} is greater than `0`{.docutils .literal},
the tilt is interpolated between `size`{.docutils .literal} start bones
from the start point of the :ref:\`Curve3D\<class_Curve3D\>\` when they
are apart.

If `size`{.docutils .literal} is equal `0`{.docutils .literal}, the
tilts between the root bone head and the start point of the
:ref:\`Curve3D\<class_Curve3D\>\` are unified with a tilt of the start
point of the :ref:\`Curve3D\<class_Curve3D\>\`.

If `size`{.docutils .literal} is less than `0`{.docutils .literal}, the
tilts between the root bone and the start point of the
:ref:\`Curve3D\<class_Curve3D\>\` are `0.0`{.docutils .literal}.

------------------------------------------------------------------------

\|void\| **set_tilt_fade_out**(index: :ref:\`int\<class_int\>\`, size:
:ref:\`int\<class_int\>\`)
:ref:\`🔗\<class_SplineIK3D_method_set_tilt_fade_out\>\`

If `size`{.docutils .literal} is greater than `0`{.docutils .literal},
the tilt is interpolated between `size`{.docutils .literal} end bones
from the end point of the :ref:\`Curve3D\<class_Curve3D\>\` when they
are apart.

If `size`{.docutils .literal} is equal `0`{.docutils .literal}, the
tilts between the end bone tail and the end point of the
:ref:\`Curve3D\<class_Curve3D\>\` are unified with a tilt of the end
point of the :ref:\`Curve3D\<class_Curve3D\>\`.

If `size`{.docutils .literal} is less than `0`{.docutils .literal}, the
tilts between the end bone and the end point of the
:ref:\`Curve3D\<class_Curve3D\>\` are `0.0`{.docutils .literal}.
:::
::::::::
:::::::::
