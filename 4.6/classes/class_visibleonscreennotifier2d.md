::::::::::: document
  ------------- ------
  github_url:   hide
  ------------- ------

:::::::::: {#visibleonscreennotifier2d .section}
[]{#class-visibleonscreennotifier2d}

# VisibleOnScreenNotifier2D

**Inherits:** :ref:\`Node2D\<class_Node2D\>\` **\<**
:ref:\`CanvasItem\<class_CanvasItem\>\` **\<**
:ref:\`Node\<class_Node\>\` **\<** :ref:\`Object\<class_Object\>\`

**Inherited By:**
:ref:\`VisibleOnScreenEnabler2D\<class_VisibleOnScreenEnabler2D\>\`

A rectangular region of 2D space that detects whether it is visible on
screen.

::: {#description .classref-introduction-group .section}
## Description

**VisibleOnScreenNotifier2D** represents a rectangular region of 2D
space. When any part of this region becomes visible on screen or in a
viewport, it will emit a
:ref:\`screen_entered\<class_VisibleOnScreenNotifier2D_signal_screen_entered\>\`
signal, and likewise it will emit a
:ref:\`screen_exited\<class_VisibleOnScreenNotifier2D_signal_screen_exited\>\`
signal when no part of it remains visible.

If you want a node to be enabled automatically when this region is
visible on screen, use
:ref:\`VisibleOnScreenEnabler2D\<class_VisibleOnScreenEnabler2D\>\`.

**Note:** **VisibleOnScreenNotifier2D** uses the render culling code to
determine whether it\'s visible on screen, so it won\'t function unless
:ref:\`CanvasItem.visible\<class_CanvasItem_property_visible\>\` is set
to `true`{.docutils .literal}.
:::

::: {#tutorials .classref-introduction-group .section}
## Tutorials

- [2D Dodge The Creeps
  Demo](https://godotengine.org/asset-library/asset/2712){.reference
  .external}
:::

::: {#properties .classref-reftable-group .section}
## Properties

  ------------------------------- -------------------------------------------------------------------------- ---------------------------------------------------------------------------------------------------------------------------------
  :ref:\`Rect2\<class_Rect2\>\`   :ref:\`rect\<class_VisibleOnScreenNotifier2D_property_rect\>\`             [`Rect2(-10,`{.docutils .literal}](.pre)` `{.docutils .literal}[`-10,`{.docutils .literal}](.pre)` 20, 20)`{.docutils .literal}
  :ref:\`bool\<class_bool\>\`     :ref:\`show_rect\<class_VisibleOnScreenNotifier2D_property_show_rect\>\`   `true`{.docutils .literal}
  ------------------------------- -------------------------------------------------------------------------- ---------------------------------------------------------------------------------------------------------------------------------
:::

::: {#methods .classref-reftable-group .section}
## Methods

  ----------------------------- ------------------------------------------------------------------------------------------
  :ref:\`bool\<class_bool\>\`   :ref:\`is_on_screen\<class_VisibleOnScreenNotifier2D_method_is_on_screen\>\`() \|const\|
  ----------------------------- ------------------------------------------------------------------------------------------
:::

------------------------------------------------------------------------

::: {#signals .classref-descriptions-group .section}
## Signals

**screen_entered**()
:ref:\`🔗\<class_VisibleOnScreenNotifier2D_signal_screen_entered\>\`

Emitted when the VisibleOnScreenNotifier2D enters the screen.

------------------------------------------------------------------------

**screen_exited**()
:ref:\`🔗\<class_VisibleOnScreenNotifier2D_signal_screen_exited\>\`

Emitted when the VisibleOnScreenNotifier2D exits the screen.
:::

------------------------------------------------------------------------

::: {#property-descriptions .classref-descriptions-group .section}
## Property Descriptions

:ref:\`Rect2\<class_Rect2\>\` **rect** = [`Rect2(-10,`{.docutils
.literal}](.pre)` `{.docutils .literal}[`-10,`{.docutils
.literal}](.pre)` 20, 20)`{.docutils .literal}
:ref:\`🔗\<class_VisibleOnScreenNotifier2D_property_rect\>\`

- \|void\| **set_rect**(value: :ref:\`Rect2\<class_Rect2\>\`)
- :ref:\`Rect2\<class_Rect2\>\` **get_rect**()

The VisibleOnScreenNotifier2D\'s bounding rectangle.

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **show_rect** = `true`{.docutils .literal}
:ref:\`🔗\<class_VisibleOnScreenNotifier2D_property_show_rect\>\`

- \|void\| **set_show_rect**(value: :ref:\`bool\<class_bool\>\`)
- :ref:\`bool\<class_bool\>\` **is_showing_rect**()

If `true`{.docutils .literal}, shows the rectangle area of
:ref:\`rect\<class_VisibleOnScreenNotifier2D_property_rect\>\` in the
editor with a translucent magenta fill. Unlike changing the visibility
of the VisibleOnScreenNotifier2D, this does not affect the screen
culling detection.
:::

------------------------------------------------------------------------

::: {#method-descriptions .classref-descriptions-group .section}
## Method Descriptions

:ref:\`bool\<class_bool\>\` **is_on_screen**() \|const\|
:ref:\`🔗\<class_VisibleOnScreenNotifier2D_method_is_on_screen\>\`

If `true`{.docutils .literal}, the bounding rectangle is on the screen.

**Note:** It takes one frame for the **VisibleOnScreenNotifier2D**\'s
visibility to be determined once added to the scene tree, so this method
will always return `false`{.docutils .literal} right after it is
instantiated, before the draw pass.
:::
::::::::::
:::::::::::
