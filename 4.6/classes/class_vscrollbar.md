:::::::: document
  ------------- ------
  github_url:   hide
  ------------- ------

::::::: {#vscrollbar .section}
[]{#class-vscrollbar}

# VScrollBar

**Inherits:** :ref:\`ScrollBar\<class_ScrollBar\>\` **\<**
:ref:\`Range\<class_Range\>\` **\<** :ref:\`Control\<class_Control\>\`
**\<** :ref:\`CanvasItem\<class_CanvasItem\>\` **\<**
:ref:\`Node\<class_Node\>\` **\<** :ref:\`Object\<class_Object\>\`

A vertical scrollbar that goes from top (min) to bottom (max).

::: {#description .classref-introduction-group .section}
## Description

A vertical scrollbar, typically used to navigate through content that
extends beyond the visible height of a control. It is a
:ref:\`Range\<class_Range\>\`-based control and goes from top (min) to
bottom (max). Note that this direction is the opposite of
:ref:\`VSlider\<class_VSlider\>\`\'s.
:::

::: {#properties .classref-reftable-group .section}
## Properties

  -------------------------------------------------------------- ----------------------- ------------------------------------------------------------------------------------------------------
  \|bitfield\|\[:ref:\`SizeFlags\<enum_Control_SizeFlags\>\`\]   size_flags_horizontal   `0`{.docutils .literal} (overrides :ref:\`Control\<class_Control_property_size_flags_horizontal\>\`)
  \|bitfield\|\[:ref:\`SizeFlags\<enum_Control_SizeFlags\>\`\]   size_flags_vertical     `1`{.docutils .literal} (overrides :ref:\`Control\<class_Control_property_size_flags_vertical\>\`)
  -------------------------------------------------------------- ----------------------- ------------------------------------------------------------------------------------------------------
:::

::: {#theme-properties .classref-reftable-group .section}
## Theme Properties

  --------------------------- ------------------------------------------------------------------------- -------------------------
  :ref:\`int\<class_int\>\`   :ref:\`padding_left\<class_VScrollBar_theme_constant_padding_left\>\`     `0`{.docutils .literal}
  :ref:\`int\<class_int\>\`   :ref:\`padding_right\<class_VScrollBar_theme_constant_padding_right\>\`   `0`{.docutils .literal}
  --------------------------- ------------------------------------------------------------------------- -------------------------
:::

------------------------------------------------------------------------

::: {#theme-property-descriptions .classref-descriptions-group .section}
## Theme Property Descriptions

:ref:\`int\<class_int\>\` **padding_left** = `0`{.docutils .literal}
:ref:\`🔗\<class_VScrollBar_theme_constant_padding_left\>\`

Padding between the left of the
:ref:\`ScrollBar.scroll\<class_ScrollBar_theme_style_scroll\>\` element
and the
:ref:\`ScrollBar.grabber\<class_ScrollBar_theme_style_grabber\>\`.

**Note:** To apply vertical padding, modify the top/bottom content
margins of
:ref:\`ScrollBar.scroll\<class_ScrollBar_theme_style_scroll\>\` instead.

------------------------------------------------------------------------

:ref:\`int\<class_int\>\` **padding_right** = `0`{.docutils .literal}
:ref:\`🔗\<class_VScrollBar_theme_constant_padding_right\>\`

Padding between the right of the
:ref:\`ScrollBar.scroll\<class_ScrollBar_theme_style_scroll\>\` element
and the
:ref:\`ScrollBar.grabber\<class_ScrollBar_theme_style_grabber\>\`.

**Note:** To apply vertical padding, modify the top/bottom content
margins of
:ref:\`ScrollBar.scroll\<class_ScrollBar_theme_style_scroll\>\` instead.
:::
:::::::
::::::::
