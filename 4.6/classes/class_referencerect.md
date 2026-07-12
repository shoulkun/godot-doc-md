::::::: document
  ------------- ------
  github_url:   hide
  ------------- ------

:::::: {#referencerect .section}
[]{#class-referencerect}

# ReferenceRect

**Inherits:** :ref:\`Control\<class_Control\>\` **\<**
:ref:\`CanvasItem\<class_CanvasItem\>\` **\<**
:ref:\`Node\<class_Node\>\` **\<** :ref:\`Object\<class_Object\>\`

A rectangular box for designing UIs.

::: {#description .classref-introduction-group .section}
## Description

A rectangular box that displays only a colored border around its
rectangle (see
:ref:\`Control.get_rect()\<class_Control_method_get_rect\>\`). It can be
used to visualize the extents of a :ref:\`Control\<class_Control\>\`
node, for testing purposes.
:::

::: {#properties .classref-reftable-group .section}
## Properties

  ------------------------------- -------------------------------------------------------------------- -----------------------------------------
  :ref:\`Color\<class_Color\>\`   :ref:\`border_color\<class_ReferenceRect_property_border_color\>\`   `Color(1, 0, 0, 1)`{.docutils .literal}
  :ref:\`float\<class_float\>\`   :ref:\`border_width\<class_ReferenceRect_property_border_width\>\`   `1.0`{.docutils .literal}
  :ref:\`bool\<class_bool\>\`     :ref:\`editor_only\<class_ReferenceRect_property_editor_only\>\`     `true`{.docutils .literal}
  ------------------------------- -------------------------------------------------------------------- -----------------------------------------
:::

------------------------------------------------------------------------

::: {#property-descriptions .classref-descriptions-group .section}
## Property Descriptions

:ref:\`Color\<class_Color\>\` **border_color** =
`Color(1, 0, 0, 1)`{.docutils .literal}
:ref:\`🔗\<class_ReferenceRect_property_border_color\>\`

- \|void\| **set_border_color**(value: :ref:\`Color\<class_Color\>\`)
- :ref:\`Color\<class_Color\>\` **get_border_color**()

Sets the border color of the **ReferenceRect**.

------------------------------------------------------------------------

:ref:\`float\<class_float\>\` **border_width** = `1.0`{.docutils
.literal} :ref:\`🔗\<class_ReferenceRect_property_border_width\>\`

- \|void\| **set_border_width**(value: :ref:\`float\<class_float\>\`)
- :ref:\`float\<class_float\>\` **get_border_width**()

Sets the border width of the **ReferenceRect**. The border grows both
inwards and outwards with respect to the rectangle box.

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **editor_only** = `true`{.docutils .literal}
:ref:\`🔗\<class_ReferenceRect_property_editor_only\>\`

- \|void\| **set_editor_only**(value: :ref:\`bool\<class_bool\>\`)
- :ref:\`bool\<class_bool\>\` **get_editor_only**()

If `true`{.docutils .literal}, the **ReferenceRect** will only be
visible while in editor. Otherwise, **ReferenceRect** will be visible in
the running project.
:::
::::::
:::::::
