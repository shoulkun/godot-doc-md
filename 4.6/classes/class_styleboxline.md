::::::: document
  ------------- ------
  github_url:   hide
  ------------- ------

:::::: {#styleboxline .section}
[]{#class-styleboxline}

# StyleBoxLine

**Inherits:** :ref:\`StyleBox\<class_StyleBox\>\` **\<**
:ref:\`Resource\<class_Resource\>\` **\<**
:ref:\`RefCounted\<class_RefCounted\>\` **\<**
:ref:\`Object\<class_Object\>\`

A :ref:\`StyleBox\<class_StyleBox\>\` that displays a single line of a
given color and thickness.

::: {#description .classref-introduction-group .section}
## Description

A :ref:\`StyleBox\<class_StyleBox\>\` that displays a single line of a
given color and thickness. The line can be either horizontal or
vertical. Useful for separators.
:::

::: {#properties .classref-reftable-group .section}
## Properties

  ------------------------------- --------------------------------------------------------------- -----------------------------------------
  :ref:\`Color\<class_Color\>\`   :ref:\`color\<class_StyleBoxLine_property_color\>\`             `Color(0, 0, 0, 1)`{.docutils .literal}
  :ref:\`float\<class_float\>\`   :ref:\`grow_begin\<class_StyleBoxLine_property_grow_begin\>\`   `1.0`{.docutils .literal}
  :ref:\`float\<class_float\>\`   :ref:\`grow_end\<class_StyleBoxLine_property_grow_end\>\`       `1.0`{.docutils .literal}
  :ref:\`int\<class_int\>\`       :ref:\`thickness\<class_StyleBoxLine_property_thickness\>\`     `1`{.docutils .literal}
  :ref:\`bool\<class_bool\>\`     :ref:\`vertical\<class_StyleBoxLine_property_vertical\>\`       `false`{.docutils .literal}
  ------------------------------- --------------------------------------------------------------- -----------------------------------------
:::

------------------------------------------------------------------------

::: {#property-descriptions .classref-descriptions-group .section}
## Property Descriptions

:ref:\`Color\<class_Color\>\` **color** = `Color(0, 0, 0, 1)`{.docutils
.literal} :ref:\`🔗\<class_StyleBoxLine_property_color\>\`

- \|void\| **set_color**(value: :ref:\`Color\<class_Color\>\`)
- :ref:\`Color\<class_Color\>\` **get_color**()

The line\'s color.

------------------------------------------------------------------------

:ref:\`float\<class_float\>\` **grow_begin** = `1.0`{.docutils .literal}
:ref:\`🔗\<class_StyleBoxLine_property_grow_begin\>\`

- \|void\| **set_grow_begin**(value: :ref:\`float\<class_float\>\`)
- :ref:\`float\<class_float\>\` **get_grow_begin**()

The number of pixels the line will extend before the **StyleBoxLine**\'s
bounds. If set to a negative value, the line will begin inside the
**StyleBoxLine**\'s bounds.

------------------------------------------------------------------------

:ref:\`float\<class_float\>\` **grow_end** = `1.0`{.docutils .literal}
:ref:\`🔗\<class_StyleBoxLine_property_grow_end\>\`

- \|void\| **set_grow_end**(value: :ref:\`float\<class_float\>\`)
- :ref:\`float\<class_float\>\` **get_grow_end**()

The number of pixels the line will extend past the **StyleBoxLine**\'s
bounds. If set to a negative value, the line will end inside the
**StyleBoxLine**\'s bounds.

------------------------------------------------------------------------

:ref:\`int\<class_int\>\` **thickness** = `1`{.docutils .literal}
:ref:\`🔗\<class_StyleBoxLine_property_thickness\>\`

- \|void\| **set_thickness**(value: :ref:\`int\<class_int\>\`)
- :ref:\`int\<class_int\>\` **get_thickness**()

The line\'s thickness in pixels.

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **vertical** = `false`{.docutils .literal}
:ref:\`🔗\<class_StyleBoxLine_property_vertical\>\`

- \|void\| **set_vertical**(value: :ref:\`bool\<class_bool\>\`)
- :ref:\`bool\<class_bool\>\` **is_vertical**()

If `true`{.docutils .literal}, the line will be vertical. If
`false`{.docutils .literal}, the line will be horizontal.
:::
::::::
:::::::
