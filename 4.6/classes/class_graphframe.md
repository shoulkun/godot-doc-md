:::::::::::: document
  ------------- ------
  github_url:   hide
  ------------- ------

::::::::::: {#graphframe .section}
[]{#class-graphframe}

# GraphFrame

**Inherits:** :ref:\`GraphElement\<class_GraphElement\>\` **\<**
:ref:\`Container\<class_Container\>\` **\<**
:ref:\`Control\<class_Control\>\` **\<**
:ref:\`CanvasItem\<class_CanvasItem\>\` **\<**
:ref:\`Node\<class_Node\>\` **\<** :ref:\`Object\<class_Object\>\`

GraphFrame is a special :ref:\`GraphElement\<class_GraphElement\>\` that
can be used to organize other
:ref:\`GraphElement\<class_GraphElement\>\`s inside a
:ref:\`GraphEdit\<class_GraphEdit\>\`.

::: {#description .classref-introduction-group .section}
## Description

GraphFrame is a special :ref:\`GraphElement\<class_GraphElement\>\` to
which other :ref:\`GraphElement\<class_GraphElement\>\`s can be
attached. It can be configured to automatically resize to enclose all
attached :ref:\`GraphElement\<class_GraphElement\>\`s. If the frame is
moved, all the attached :ref:\`GraphElement\<class_GraphElement\>\`s
inside it will be moved as well.

A GraphFrame is always kept behind the connection layer and other
:ref:\`GraphElement\<class_GraphElement\>\`s inside a
:ref:\`GraphEdit\<class_GraphEdit\>\`.
:::

::: {#properties .classref-reftable-group .section}
## Properties

  -------------------------------------------------- ----------------------------------------------------------------------------- ---------------------------------------------------------------------------------------------
  :ref:\`bool\<class_bool\>\`                        :ref:\`autoshrink_enabled\<class_GraphFrame_property_autoshrink_enabled\>\`   `true`{.docutils .literal}
  :ref:\`int\<class_int\>\`                          :ref:\`autoshrink_margin\<class_GraphFrame_property_autoshrink_margin\>\`     `40`{.docutils .literal}
  :ref:\`int\<class_int\>\`                          :ref:\`drag_margin\<class_GraphFrame_property_drag_margin\>\`                 `16`{.docutils .literal}
  :ref:\`MouseFilter\<enum_Control_MouseFilter\>\`   mouse_filter                                                                  `0`{.docutils .literal} (overrides :ref:\`Control\<class_Control_property_mouse_filter\>\`)
  :ref:\`Color\<class_Color\>\`                      :ref:\`tint_color\<class_GraphFrame_property_tint_color\>\`                   `Color(0.3, 0.3, 0.3, 0.75)`{.docutils .literal}
  :ref:\`bool\<class_bool\>\`                        :ref:\`tint_color_enabled\<class_GraphFrame_property_tint_color_enabled\>\`   `false`{.docutils .literal}
  :ref:\`String\<class_String\>\`                    :ref:\`title\<class_GraphFrame_property_title\>\`                             `""`{.docutils .literal}
  -------------------------------------------------- ----------------------------------------------------------------------------- ---------------------------------------------------------------------------------------------
:::

::: {#methods .classref-reftable-group .section}
## Methods

  ----------------------------------------------- ---------------------------------------------------------------------------
  :ref:\`HBoxContainer\<class_HBoxContainer\>\`   :ref:\`get_titlebar_hbox\<class_GraphFrame_method_get_titlebar_hbox\>\`()
  ----------------------------------------------- ---------------------------------------------------------------------------
:::

::: {#theme-properties .classref-reftable-group .section}
## Theme Properties

  ------------------------------------- ------------------------------------------------------------------------------ -----------------------------------------------------
  :ref:\`Color\<class_Color\>\`         :ref:\`resizer_color\<class_GraphFrame_theme_color_resizer_color\>\`           `Color(0.875, 0.875, 0.875, 1)`{.docutils .literal}
  :ref:\`StyleBox\<class_StyleBox\>\`   :ref:\`panel\<class_GraphFrame_theme_style_panel\>\`                            
  :ref:\`StyleBox\<class_StyleBox\>\`   :ref:\`panel_selected\<class_GraphFrame_theme_style_panel_selected\>\`          
  :ref:\`StyleBox\<class_StyleBox\>\`   :ref:\`titlebar\<class_GraphFrame_theme_style_titlebar\>\`                      
  :ref:\`StyleBox\<class_StyleBox\>\`   :ref:\`titlebar_selected\<class_GraphFrame_theme_style_titlebar_selected\>\`    
  ------------------------------------- ------------------------------------------------------------------------------ -----------------------------------------------------
:::

------------------------------------------------------------------------

::: {#signals .classref-descriptions-group .section}
## Signals

**autoshrink_changed**()
:ref:\`🔗\<class_GraphFrame_signal_autoshrink_changed\>\`

Emitted when
:ref:\`autoshrink_enabled\<class_GraphFrame_property_autoshrink_enabled\>\`
or
:ref:\`autoshrink_margin\<class_GraphFrame_property_autoshrink_margin\>\`
changes.
:::

------------------------------------------------------------------------

::: {#property-descriptions .classref-descriptions-group .section}
## Property Descriptions

:ref:\`bool\<class_bool\>\` **autoshrink_enabled** = `true`{.docutils
.literal} :ref:\`🔗\<class_GraphFrame_property_autoshrink_enabled\>\`

- \|void\| **set_autoshrink_enabled**(value:
  :ref:\`bool\<class_bool\>\`)
- :ref:\`bool\<class_bool\>\` **is_autoshrink_enabled**()

If `true`{.docutils .literal}, the frame\'s rect will be adjusted
automatically to enclose all attached
:ref:\`GraphElement\<class_GraphElement\>\`s.

------------------------------------------------------------------------

:ref:\`int\<class_int\>\` **autoshrink_margin** = `40`{.docutils
.literal} :ref:\`🔗\<class_GraphFrame_property_autoshrink_margin\>\`

- \|void\| **set_autoshrink_margin**(value: :ref:\`int\<class_int\>\`)
- :ref:\`int\<class_int\>\` **get_autoshrink_margin**()

The margin around the attached nodes that is used to calculate the size
of the frame when
:ref:\`autoshrink_enabled\<class_GraphFrame_property_autoshrink_enabled\>\`
is `true`{.docutils .literal}.

------------------------------------------------------------------------

:ref:\`int\<class_int\>\` **drag_margin** = `16`{.docutils .literal}
:ref:\`🔗\<class_GraphFrame_property_drag_margin\>\`

- \|void\| **set_drag_margin**(value: :ref:\`int\<class_int\>\`)
- :ref:\`int\<class_int\>\` **get_drag_margin**()

The margin inside the frame that can be used to drag the frame.

------------------------------------------------------------------------

:ref:\`Color\<class_Color\>\` **tint_color** =
`Color(0.3, 0.3, 0.3, 0.75)`{.docutils .literal}
:ref:\`🔗\<class_GraphFrame_property_tint_color\>\`

- \|void\| **set_tint_color**(value: :ref:\`Color\<class_Color\>\`)
- :ref:\`Color\<class_Color\>\` **get_tint_color**()

The color of the frame when
:ref:\`tint_color_enabled\<class_GraphFrame_property_tint_color_enabled\>\`
is `true`{.docutils .literal}.

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **tint_color_enabled** = `false`{.docutils
.literal} :ref:\`🔗\<class_GraphFrame_property_tint_color_enabled\>\`

- \|void\| **set_tint_color_enabled**(value:
  :ref:\`bool\<class_bool\>\`)
- :ref:\`bool\<class_bool\>\` **is_tint_color_enabled**()

If `true`{.docutils .literal}, the tint color will be used to tint the
frame.

------------------------------------------------------------------------

:ref:\`String\<class_String\>\` **title** = `""`{.docutils .literal}
:ref:\`🔗\<class_GraphFrame_property_title\>\`

- \|void\| **set_title**(value: :ref:\`String\<class_String\>\`)
- :ref:\`String\<class_String\>\` **get_title**()

Title of the frame.
:::

------------------------------------------------------------------------

::: {#method-descriptions .classref-descriptions-group .section}
## Method Descriptions

:ref:\`HBoxContainer\<class_HBoxContainer\>\` **get_titlebar_hbox**()
:ref:\`🔗\<class_GraphFrame_method_get_titlebar_hbox\>\`

Returns the :ref:\`HBoxContainer\<class_HBoxContainer\>\` used for the
title bar, only containing a :ref:\`Label\<class_Label\>\` for
displaying the title by default.

This can be used to add custom controls to the title bar such as option
or close buttons.
:::

------------------------------------------------------------------------

::: {#theme-property-descriptions .classref-descriptions-group .section}
## Theme Property Descriptions

:ref:\`Color\<class_Color\>\` **resizer_color** =
`Color(0.875, 0.875, 0.875, 1)`{.docutils .literal}
:ref:\`🔗\<class_GraphFrame_theme_color_resizer_color\>\`

The color modulation applied to the resizer icon.

------------------------------------------------------------------------

:ref:\`StyleBox\<class_StyleBox\>\` **panel**
:ref:\`🔗\<class_GraphFrame_theme_style_panel\>\`

The default :ref:\`StyleBox\<class_StyleBox\>\` used for the background
of the **GraphFrame**.

------------------------------------------------------------------------

:ref:\`StyleBox\<class_StyleBox\>\` **panel_selected**
:ref:\`🔗\<class_GraphFrame_theme_style_panel_selected\>\`

The :ref:\`StyleBox\<class_StyleBox\>\` used for the background of the
**GraphFrame** when it is selected.

------------------------------------------------------------------------

:ref:\`StyleBox\<class_StyleBox\>\` **titlebar**
:ref:\`🔗\<class_GraphFrame_theme_style_titlebar\>\`

The :ref:\`StyleBox\<class_StyleBox\>\` used for the title bar of the
**GraphFrame**.

------------------------------------------------------------------------

:ref:\`StyleBox\<class_StyleBox\>\` **titlebar_selected**
:ref:\`🔗\<class_GraphFrame_theme_style_titlebar_selected\>\`

The :ref:\`StyleBox\<class_StyleBox\>\` used for the title bar of the
**GraphFrame** when it is selected.
:::
:::::::::::
::::::::::::
