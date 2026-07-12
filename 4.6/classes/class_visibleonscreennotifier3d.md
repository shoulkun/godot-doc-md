:::::::::: document
  ------------- ------
  github_url:   hide
  ------------- ------

::::::::: {#visibleonscreennotifier3d .section}
[]{#class-visibleonscreennotifier3d}

# VisibleOnScreenNotifier3D

**Inherits:** :ref:\`VisualInstance3D\<class_VisualInstance3D\>\` **\<**
:ref:\`Node3D\<class_Node3D\>\` **\<** :ref:\`Node\<class_Node\>\`
**\<** :ref:\`Object\<class_Object\>\`

**Inherited By:**
:ref:\`VisibleOnScreenEnabler3D\<class_VisibleOnScreenEnabler3D\>\`

A box-shaped region of 3D space that detects whether it is visible on
screen.

::: {#description .classref-introduction-group .section}
## Description

**VisibleOnScreenNotifier3D** represents a box-shaped region of 3D
space. When any part of this region becomes visible on screen or in a
:ref:\`Camera3D\<class_Camera3D\>\`\'s view, it will emit a
:ref:\`screen_entered\<class_VisibleOnScreenNotifier3D_signal_screen_entered\>\`
signal, and likewise it will emit a
:ref:\`screen_exited\<class_VisibleOnScreenNotifier3D_signal_screen_exited\>\`
signal when no part of it remains visible.

If you want a node to be enabled automatically when this region is
visible on screen, use
:ref:\`VisibleOnScreenEnabler3D\<class_VisibleOnScreenEnabler3D\>\`.

**Note:** **VisibleOnScreenNotifier3D** uses an approximate heuristic
that doesn\'t take walls and other occlusion into account, unless
occlusion culling is used. It also won\'t function unless
:ref:\`Node3D.visible\<class_Node3D_property_visible\>\` is set to
`true`{.docutils .literal}.
:::

::: {#properties .classref-reftable-group .section}
## Properties

  ----------------------------- ---------------------------------------------------------------- ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------
  :ref:\`AABB\<class_AABB\>\`   :ref:\`aabb\<class_VisibleOnScreenNotifier3D_property_aabb\>\`   [`AABB(-1,`{.docutils .literal}](.pre)` `{.docutils .literal}[`-1,`{.docutils .literal}](.pre)` `{.docutils .literal}[`-1,`{.docutils .literal}](.pre)` 2, 2, 2)`{.docutils .literal}
  ----------------------------- ---------------------------------------------------------------- ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------
:::

::: {#methods .classref-reftable-group .section}
## Methods

  ----------------------------- ------------------------------------------------------------------------------------------
  :ref:\`bool\<class_bool\>\`   :ref:\`is_on_screen\<class_VisibleOnScreenNotifier3D_method_is_on_screen\>\`() \|const\|
  ----------------------------- ------------------------------------------------------------------------------------------
:::

------------------------------------------------------------------------

::: {#signals .classref-descriptions-group .section}
## Signals

**screen_entered**()
:ref:\`🔗\<class_VisibleOnScreenNotifier3D_signal_screen_entered\>\`

Emitted when the **VisibleOnScreenNotifier3D** enters the screen.

------------------------------------------------------------------------

**screen_exited**()
:ref:\`🔗\<class_VisibleOnScreenNotifier3D_signal_screen_exited\>\`

Emitted when the **VisibleOnScreenNotifier3D** exits the screen.
:::

------------------------------------------------------------------------

::: {#property-descriptions .classref-descriptions-group .section}
## Property Descriptions

:ref:\`AABB\<class_AABB\>\` **aabb** = [`AABB(-1,`{.docutils
.literal}](.pre)` `{.docutils .literal}[`-1,`{.docutils
.literal}](.pre)` `{.docutils .literal}[`-1,`{.docutils
.literal}](.pre)` 2, 2, 2)`{.docutils .literal}
:ref:\`🔗\<class_VisibleOnScreenNotifier3D_property_aabb\>\`

- \|void\| **set_aabb**(value: :ref:\`AABB\<class_AABB\>\`)
- :ref:\`AABB\<class_AABB\>\` **get_aabb**()

The **VisibleOnScreenNotifier3D**\'s bounding box.
:::

------------------------------------------------------------------------

::: {#method-descriptions .classref-descriptions-group .section}
## Method Descriptions

:ref:\`bool\<class_bool\>\` **is_on_screen**() \|const\|
:ref:\`🔗\<class_VisibleOnScreenNotifier3D_method_is_on_screen\>\`

Returns `true`{.docutils .literal} if the bounding box is on the screen.

**Note:** It takes one frame for the **VisibleOnScreenNotifier3D**\'s
visibility to be assessed once added to the scene tree, so this method
will always return `false`{.docutils .literal} right after it is
instantiated.
:::
:::::::::
::::::::::
