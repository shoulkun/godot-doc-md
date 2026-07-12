:::::::: document
  ------------- ------
  github_url:   hide
  ------------- ------

::::::: {#path3d .section}
[]{#class-path3d}

# Path3D

**Inherits:** :ref:\`Node3D\<class_Node3D\>\` **\<**
:ref:\`Node\<class_Node\>\` **\<** :ref:\`Object\<class_Object\>\`

Contains a :ref:\`Curve3D\<class_Curve3D\>\` path for
:ref:\`PathFollow3D\<class_PathFollow3D\>\` nodes to follow.

::: {#description .classref-introduction-group .section}
## Description

Can have :ref:\`PathFollow3D\<class_PathFollow3D\>\` child nodes moving
along the :ref:\`Curve3D\<class_Curve3D\>\`. See
:ref:\`PathFollow3D\<class_PathFollow3D\>\` for more information on the
usage.

Note that the path is considered as relative to the moved nodes
(children of :ref:\`PathFollow3D\<class_PathFollow3D\>\`). As such, the
curve should usually start with a zero vector `(0, 0, 0)`{.docutils
.literal}.
:::

::: {#properties .classref-reftable-group .section}
## Properties

  ----------------------------------- ------------------------------------------------------------------------- -----------------------------------------
  :ref:\`Curve3D\<class_Curve3D\>\`   :ref:\`curve\<class_Path3D_property_curve\>\`                              
  :ref:\`Color\<class_Color\>\`       :ref:\`debug_custom_color\<class_Path3D_property_debug_custom_color\>\`   `Color(0, 0, 0, 1)`{.docutils .literal}
  ----------------------------------- ------------------------------------------------------------------------- -----------------------------------------
:::

------------------------------------------------------------------------

::: {#signals .classref-descriptions-group .section}
## Signals

**curve_changed**() :ref:\`🔗\<class_Path3D_signal_curve_changed\>\`

Emitted when the :ref:\`curve\<class_Path3D_property_curve\>\` changes.

------------------------------------------------------------------------

**debug_color_changed**()
:ref:\`🔗\<class_Path3D_signal_debug_color_changed\>\`

Emitted when the
:ref:\`debug_custom_color\<class_Path3D_property_debug_custom_color\>\`
changes.
:::

------------------------------------------------------------------------

::: {#property-descriptions .classref-descriptions-group .section}
## Property Descriptions

:ref:\`Curve3D\<class_Curve3D\>\` **curve**
:ref:\`🔗\<class_Path3D_property_curve\>\`

- \|void\| **set_curve**(value: :ref:\`Curve3D\<class_Curve3D\>\`)
- :ref:\`Curve3D\<class_Curve3D\>\` **get_curve**()

A :ref:\`Curve3D\<class_Curve3D\>\` describing the path.

------------------------------------------------------------------------

:ref:\`Color\<class_Color\>\` **debug_custom_color** =
`Color(0, 0, 0, 1)`{.docutils .literal}
:ref:\`🔗\<class_Path3D_property_debug_custom_color\>\`

- \|void\| **set_debug_custom_color**(value:
  :ref:\`Color\<class_Color\>\`)
- :ref:\`Color\<class_Color\>\` **get_debug_custom_color**()

The custom color used to draw the path in the editor. If set to
:ref:\`Color.BLACK\<class_Color_constant_BLACK\>\` (as by default), the
color set in
:ref:\`ProjectSettings.debug/shapes/paths/geometry_color\<class_ProjectSettings_property_debug/shapes/paths/geometry_color\>\`
is used.
:::
:::::::
::::::::
