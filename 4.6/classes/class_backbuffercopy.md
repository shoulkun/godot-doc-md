::::::::: document
  ------------- ------
  github_url:   hide
  ------------- ------

:::::::: {#backbuffercopy .section}
[]{#class-backbuffercopy}

# BackBufferCopy

**Inherits:** :ref:\`Node2D\<class_Node2D\>\` **\<**
:ref:\`CanvasItem\<class_CanvasItem\>\` **\<**
:ref:\`Node\<class_Node\>\` **\<** :ref:\`Object\<class_Object\>\`

A node that copies a region of the screen to a buffer for access in
shader code.

::: {#description .classref-introduction-group .section}
## Description

Node for back-buffering the currently-displayed screen. The region
defined in the **BackBufferCopy** node is buffered with the content of
the screen it covers, or the entire screen according to the
:ref:\`copy_mode\<class_BackBufferCopy_property_copy_mode\>\`. It can be
accessed in shader scripts using the screen texture (i.e. a uniform
sampler with `hint_screen_texture`{.docutils .literal}).

**Note:** Since this node inherits from :ref:\`Node2D\<class_Node2D\>\`
(and not :ref:\`Control\<class_Control\>\`), anchors and margins won\'t
apply to child :ref:\`Control\<class_Control\>\`-derived nodes. This can
be problematic when resizing the window. To avoid this, add
:ref:\`Control\<class_Control\>\`-derived nodes as *siblings* to the
**BackBufferCopy** node instead of adding them as children.
:::

::: {#tutorials .classref-introduction-group .section}
## Tutorials

- :doc:\`Screen-reading shaders
  \<../tutorials/shaders/screen-reading_shaders\>\`
:::

::: {#properties .classref-reftable-group .section}
## Properties

  --------------------------------------------------- --------------------------------------------------------------- -------------------------------------------------------------------------------------------------------------------------------------
  :ref:\`CopyMode\<enum_BackBufferCopy_CopyMode\>\`   :ref:\`copy_mode\<class_BackBufferCopy_property_copy_mode\>\`   `1`{.docutils .literal}
  :ref:\`Rect2\<class_Rect2\>\`                       :ref:\`rect\<class_BackBufferCopy_property_rect\>\`             [`Rect2(-100,`{.docutils .literal}](.pre)` `{.docutils .literal}[`-100,`{.docutils .literal}](.pre)` 200, 200)`{.docutils .literal}
  --------------------------------------------------- --------------------------------------------------------------- -------------------------------------------------------------------------------------------------------------------------------------
:::

------------------------------------------------------------------------

::: {#enumerations .classref-descriptions-group .section}
## Enumerations

enum **CopyMode**: :ref:\`🔗\<enum_BackBufferCopy_CopyMode\>\`

:ref:\`CopyMode\<enum_BackBufferCopy_CopyMode\>\` **COPY_MODE_DISABLED**
= `0`{.docutils .literal}

Disables the buffering mode. This means the **BackBufferCopy** node will
directly use the portion of screen it covers.

:ref:\`CopyMode\<enum_BackBufferCopy_CopyMode\>\` **COPY_MODE_RECT** =
`1`{.docutils .literal}

**BackBufferCopy** buffers a rectangular region.

:ref:\`CopyMode\<enum_BackBufferCopy_CopyMode\>\` **COPY_MODE_VIEWPORT**
= `2`{.docutils .literal}

**BackBufferCopy** buffers the entire screen.
:::

------------------------------------------------------------------------

::: {#property-descriptions .classref-descriptions-group .section}
## Property Descriptions

:ref:\`CopyMode\<enum_BackBufferCopy_CopyMode\>\` **copy_mode** =
`1`{.docutils .literal}
:ref:\`🔗\<class_BackBufferCopy_property_copy_mode\>\`

- \|void\| **set_copy_mode**(value:
  :ref:\`CopyMode\<enum_BackBufferCopy_CopyMode\>\`)
- :ref:\`CopyMode\<enum_BackBufferCopy_CopyMode\>\` **get_copy_mode**()

Buffer mode.

------------------------------------------------------------------------

:ref:\`Rect2\<class_Rect2\>\` **rect** = [`Rect2(-100,`{.docutils
.literal}](.pre)` `{.docutils .literal}[`-100,`{.docutils
.literal}](.pre)` 200, 200)`{.docutils .literal}
:ref:\`🔗\<class_BackBufferCopy_property_rect\>\`

- \|void\| **set_rect**(value: :ref:\`Rect2\<class_Rect2\>\`)
- :ref:\`Rect2\<class_Rect2\>\` **get_rect**()

The area covered by the **BackBufferCopy**. Only used if
:ref:\`copy_mode\<class_BackBufferCopy_property_copy_mode\>\` is
:ref:\`COPY_MODE_RECT\<class_BackBufferCopy_constant_COPY_MODE_RECT\>\`.
:::
::::::::
:::::::::
