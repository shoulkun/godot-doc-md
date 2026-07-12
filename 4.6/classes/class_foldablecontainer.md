::::::::::::: document
  ------------- ------
  github_url:   hide
  ------------- ------

:::::::::::: {#foldablecontainer .section}
[]{#class-foldablecontainer}

# FoldableContainer

**Inherits:** :ref:\`Container\<class_Container\>\` **\<**
:ref:\`Control\<class_Control\>\` **\<**
:ref:\`CanvasItem\<class_CanvasItem\>\` **\<**
:ref:\`Node\<class_Node\>\` **\<** :ref:\`Object\<class_Object\>\`

A container that can be expanded/collapsed.

::: {#description .classref-introduction-group .section}
## Description

A container that can be expanded/collapsed, with a title that can be
filled with controls, such as buttons. This is also called an accordion.

The title can be positioned at the top or bottom of the container. The
container can be expanded or collapsed by clicking the title or by
pressing `ui_accept`{.docutils .literal} when focused. Child control
nodes are hidden when the container is collapsed. Ignores non-control
children.

A FoldableContainer can be grouped with other FoldableContainers so that
only one of them can be opened at a time; see
:ref:\`foldable_group\<class_FoldableContainer_property_foldable_group\>\`
and :ref:\`FoldableGroup\<class_FoldableGroup\>\`.
:::

::: {#properties .classref-reftable-group .section}
## Properties

  ------------------------------------------------------------------------ ------------------------------------------------------------------------------------------------------ ---------------------------------------------------------------------------------------------
  :ref:\`FocusMode\<enum_Control_FocusMode\>\`                             focus_mode                                                                                             `2`{.docutils .literal} (overrides :ref:\`Control\<class_Control_property_focus_mode\>\`)
  :ref:\`FoldableGroup\<class_FoldableGroup\>\`                            :ref:\`foldable_group\<class_FoldableContainer_property_foldable_group\>\`                              
  :ref:\`bool\<class_bool\>\`                                              :ref:\`folded\<class_FoldableContainer_property_folded\>\`                                             `false`{.docutils .literal}
  :ref:\`String\<class_String\>\`                                          :ref:\`language\<class_FoldableContainer_property_language\>\`                                         `""`{.docutils .literal}
  :ref:\`MouseFilter\<enum_Control_MouseFilter\>\`                         mouse_filter                                                                                           `0`{.docutils .literal} (overrides :ref:\`Control\<class_Control_property_mouse_filter\>\`)
  :ref:\`String\<class_String\>\`                                          :ref:\`title\<class_FoldableContainer_property_title\>\`                                               `""`{.docutils .literal}
  :ref:\`HorizontalAlignment\<enum_@GlobalScope_HorizontalAlignment\>\`   :ref:\`title_alignment\<class_FoldableContainer_property_title_alignment\>\`                           `0`{.docutils .literal}
  :ref:\`TitlePosition\<enum_FoldableContainer_TitlePosition\>\`           :ref:\`title_position\<class_FoldableContainer_property_title_position\>\`                             `0`{.docutils .literal}
  :ref:\`TextDirection\<enum_Control_TextDirection\>\`                     :ref:\`title_text_direction\<class_FoldableContainer_property_title_text_direction\>\`                 `0`{.docutils .literal}
  :ref:\`OverrunBehavior\<enum_TextServer_OverrunBehavior\>\`              :ref:\`title_text_overrun_behavior\<class_FoldableContainer_property_title_text_overrun_behavior\>\`   `0`{.docutils .literal}
  ------------------------------------------------------------------------ ------------------------------------------------------------------------------------------------------ ---------------------------------------------------------------------------------------------
:::

::: {#methods .classref-reftable-group .section}
## Methods

  ---------- ------------------------------------------------------------------------------------------------------------------------------------------
  \|void\|   :ref:\`add_title_bar_control\<class_FoldableContainer_method_add_title_bar_control\>\`(control: :ref:\`Control\<class_Control\>\`)
  \|void\|   :ref:\`expand\<class_FoldableContainer_method_expand\>\`()
  \|void\|   :ref:\`fold\<class_FoldableContainer_method_fold\>\`()
  \|void\|   :ref:\`remove_title_bar_control\<class_FoldableContainer_method_remove_title_bar_control\>\`(control: :ref:\`Control\<class_Control\>\`)
  ---------- ------------------------------------------------------------------------------------------------------------------------------------------
:::

::: {#theme-properties .classref-reftable-group .section}
## Theme Properties

  --------------------------------------- --------------------------------------------------------------------------------------------------------- -----------------------------------------------------
  :ref:\`Color\<class_Color\>\`           :ref:\`collapsed_font_color\<class_FoldableContainer_theme_color_collapsed_font_color\>\`                 `Color(1, 1, 1, 1)`{.docutils .literal}
  :ref:\`Color\<class_Color\>\`           :ref:\`font_color\<class_FoldableContainer_theme_color_font_color\>\`                                     `Color(0.875, 0.875, 0.875, 1)`{.docutils .literal}
  :ref:\`Color\<class_Color\>\`           :ref:\`font_outline_color\<class_FoldableContainer_theme_color_font_outline_color\>\`                     `Color(1, 1, 1, 1)`{.docutils .literal}
  :ref:\`Color\<class_Color\>\`           :ref:\`hover_font_color\<class_FoldableContainer_theme_color_hover_font_color\>\`                         `Color(0.95, 0.95, 0.95, 1)`{.docutils .literal}
  :ref:\`int\<class_int\>\`               :ref:\`h_separation\<class_FoldableContainer_theme_constant_h_separation\>\`                              `2`{.docutils .literal}
  :ref:\`int\<class_int\>\`               :ref:\`outline_size\<class_FoldableContainer_theme_constant_outline_size\>\`                              `0`{.docutils .literal}
  :ref:\`Font\<class_Font\>\`             :ref:\`font\<class_FoldableContainer_theme_font_font\>\`                                                   
  :ref:\`int\<class_int\>\`               :ref:\`font_size\<class_FoldableContainer_theme_font_size_font_size\>\`                                    
  :ref:\`Texture2D\<class_Texture2D\>\`   :ref:\`expanded_arrow\<class_FoldableContainer_theme_icon_expanded_arrow\>\`                               
  :ref:\`Texture2D\<class_Texture2D\>\`   :ref:\`expanded_arrow_mirrored\<class_FoldableContainer_theme_icon_expanded_arrow_mirrored\>\`             
  :ref:\`Texture2D\<class_Texture2D\>\`   :ref:\`folded_arrow\<class_FoldableContainer_theme_icon_folded_arrow\>\`                                   
  :ref:\`Texture2D\<class_Texture2D\>\`   :ref:\`folded_arrow_mirrored\<class_FoldableContainer_theme_icon_folded_arrow_mirrored\>\`                 
  :ref:\`StyleBox\<class_StyleBox\>\`     :ref:\`focus\<class_FoldableContainer_theme_style_focus\>\`                                                
  :ref:\`StyleBox\<class_StyleBox\>\`     :ref:\`panel\<class_FoldableContainer_theme_style_panel\>\`                                                
  :ref:\`StyleBox\<class_StyleBox\>\`     :ref:\`title_collapsed_hover_panel\<class_FoldableContainer_theme_style_title_collapsed_hover_panel\>\`    
  :ref:\`StyleBox\<class_StyleBox\>\`     :ref:\`title_collapsed_panel\<class_FoldableContainer_theme_style_title_collapsed_panel\>\`                
  :ref:\`StyleBox\<class_StyleBox\>\`     :ref:\`title_hover_panel\<class_FoldableContainer_theme_style_title_hover_panel\>\`                        
  :ref:\`StyleBox\<class_StyleBox\>\`     :ref:\`title_panel\<class_FoldableContainer_theme_style_title_panel\>\`                                    
  --------------------------------------- --------------------------------------------------------------------------------------------------------- -----------------------------------------------------
:::

------------------------------------------------------------------------

::: {#signals .classref-descriptions-group .section}
## Signals

**folding_changed**(is_folded: :ref:\`bool\<class_bool\>\`)
:ref:\`🔗\<class_FoldableContainer_signal_folding_changed\>\`

Emitted when the container is folded/expanded.
:::

------------------------------------------------------------------------

::: {#enumerations .classref-descriptions-group .section}
## Enumerations

enum **TitlePosition**:
:ref:\`🔗\<enum_FoldableContainer_TitlePosition\>\`

:ref:\`TitlePosition\<enum_FoldableContainer_TitlePosition\>\`
**POSITION_TOP** = `0`{.docutils .literal}

Makes the title appear at the top of the container.

:ref:\`TitlePosition\<enum_FoldableContainer_TitlePosition\>\`
**POSITION_BOTTOM** = `1`{.docutils .literal}

Makes the title appear at the bottom of the container. Also makes all
StyleBoxes flipped vertically.
:::

------------------------------------------------------------------------

::: {#property-descriptions .classref-descriptions-group .section}
## Property Descriptions

:ref:\`FoldableGroup\<class_FoldableGroup\>\` **foldable_group**
:ref:\`🔗\<class_FoldableContainer_property_foldable_group\>\`

- \|void\| **set_foldable_group**(value:
  :ref:\`FoldableGroup\<class_FoldableGroup\>\`)
- :ref:\`FoldableGroup\<class_FoldableGroup\>\` **get_foldable_group**()

The :ref:\`FoldableGroup\<class_FoldableGroup\>\` associated with the
container. When multiple **FoldableContainer** nodes share the same
group, only one of them is allowed to be unfolded.

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **folded** = `false`{.docutils .literal}
:ref:\`🔗\<class_FoldableContainer_property_folded\>\`

- \|void\| **set_folded**(value: :ref:\`bool\<class_bool\>\`)
- :ref:\`bool\<class_bool\>\` **is_folded**()

If `true`{.docutils .literal}, the container will becomes folded and
will hide all its children.

------------------------------------------------------------------------

:ref:\`String\<class_String\>\` **language** = `""`{.docutils .literal}
:ref:\`🔗\<class_FoldableContainer_property_language\>\`

- \|void\| **set_language**(value: :ref:\`String\<class_String\>\`)
- :ref:\`String\<class_String\>\` **get_language**()

Language code used for text shaping algorithms. If left empty, the
current locale is used instead.

------------------------------------------------------------------------

:ref:\`String\<class_String\>\` **title** = `""`{.docutils .literal}
:ref:\`🔗\<class_FoldableContainer_property_title\>\`

- \|void\| **set_title**(value: :ref:\`String\<class_String\>\`)
- :ref:\`String\<class_String\>\` **get_title**()

The container\'s title text.

------------------------------------------------------------------------

:ref:\`HorizontalAlignment\<enum_@GlobalScope_HorizontalAlignment\>\`
**title_alignment** = `0`{.docutils .literal}
:ref:\`🔗\<class_FoldableContainer_property_title_alignment\>\`

- \|void\| **set_title_alignment**(value:
  :ref:\`HorizontalAlignment\<enum_@GlobalScope_HorizontalAlignment\>\`)
- :ref:\`HorizontalAlignment\<enum_@GlobalScope_HorizontalAlignment\>\`
  **get_title_alignment**()

Title\'s horizontal text alignment.

------------------------------------------------------------------------

:ref:\`TitlePosition\<enum_FoldableContainer_TitlePosition\>\`
**title_position** = `0`{.docutils .literal}
:ref:\`🔗\<class_FoldableContainer_property_title_position\>\`

- \|void\| **set_title_position**(value:
  :ref:\`TitlePosition\<enum_FoldableContainer_TitlePosition\>\`)
- :ref:\`TitlePosition\<enum_FoldableContainer_TitlePosition\>\`
  **get_title_position**()

Title\'s position.

------------------------------------------------------------------------

:ref:\`TextDirection\<enum_Control_TextDirection\>\`
**title_text_direction** = `0`{.docutils .literal}
:ref:\`🔗\<class_FoldableContainer_property_title_text_direction\>\`

- \|void\| **set_title_text_direction**(value:
  :ref:\`TextDirection\<enum_Control_TextDirection\>\`)
- :ref:\`TextDirection\<enum_Control_TextDirection\>\`
  **get_title_text_direction**()

Title text writing direction.

------------------------------------------------------------------------

:ref:\`OverrunBehavior\<enum_TextServer_OverrunBehavior\>\`
**title_text_overrun_behavior** = `0`{.docutils .literal}
:ref:\`🔗\<class_FoldableContainer_property_title_text_overrun_behavior\>\`

- \|void\| **set_title_text_overrun_behavior**(value:
  :ref:\`OverrunBehavior\<enum_TextServer_OverrunBehavior\>\`)
- :ref:\`OverrunBehavior\<enum_TextServer_OverrunBehavior\>\`
  **get_title_text_overrun_behavior**()

Defines the behavior of the title when the text is longer than the
available space.
:::

------------------------------------------------------------------------

::: {#method-descriptions .classref-descriptions-group .section}
## Method Descriptions

\|void\| **add_title_bar_control**(control:
:ref:\`Control\<class_Control\>\`)
:ref:\`🔗\<class_FoldableContainer_method_add_title_bar_control\>\`

Adds a :ref:\`Control\<class_Control\>\` that will be placed next to the
container\'s title, obscuring the clickable area. Prime usage is adding
:ref:\`Button\<class_Button\>\` nodes, but it can be any
:ref:\`Control\<class_Control\>\`.

The control will be added as a child of this container and removed from
previous parent if necessary. The controls will be placed aligned to the
right, with the first added control being the leftmost one.

------------------------------------------------------------------------

\|void\| **expand**()
:ref:\`🔗\<class_FoldableContainer_method_expand\>\`

Expands the container and emits
:ref:\`folding_changed\<class_FoldableContainer_signal_folding_changed\>\`.

------------------------------------------------------------------------

\|void\| **fold**() :ref:\`🔗\<class_FoldableContainer_method_fold\>\`

Folds the container and emits
:ref:\`folding_changed\<class_FoldableContainer_signal_folding_changed\>\`.

------------------------------------------------------------------------

\|void\| **remove_title_bar_control**(control:
:ref:\`Control\<class_Control\>\`)
:ref:\`🔗\<class_FoldableContainer_method_remove_title_bar_control\>\`

Removes a :ref:\`Control\<class_Control\>\` added with
:ref:\`add_title_bar_control()\<class_FoldableContainer_method_add_title_bar_control\>\`.
The node is not freed automatically, you need to use
:ref:\`Node.queue_free()\<class_Node_method_queue_free\>\`.
:::

------------------------------------------------------------------------

::: {#theme-property-descriptions .classref-descriptions-group .section}
## Theme Property Descriptions

:ref:\`Color\<class_Color\>\` **collapsed_font_color** =
`Color(1, 1, 1, 1)`{.docutils .literal}
:ref:\`🔗\<class_FoldableContainer_theme_color_collapsed_font_color\>\`

The title\'s font color when collapsed.

------------------------------------------------------------------------

:ref:\`Color\<class_Color\>\` **font_color** =
`Color(0.875, 0.875, 0.875, 1)`{.docutils .literal}
:ref:\`🔗\<class_FoldableContainer_theme_color_font_color\>\`

The title\'s font color when expanded.

------------------------------------------------------------------------

:ref:\`Color\<class_Color\>\` **font_outline_color** =
`Color(1, 1, 1, 1)`{.docutils .literal}
:ref:\`🔗\<class_FoldableContainer_theme_color_font_outline_color\>\`

The title\'s font outline color.

------------------------------------------------------------------------

:ref:\`Color\<class_Color\>\` **hover_font_color** =
`Color(0.95, 0.95, 0.95, 1)`{.docutils .literal}
:ref:\`🔗\<class_FoldableContainer_theme_color_hover_font_color\>\`

The title\'s font hover color.

------------------------------------------------------------------------

:ref:\`int\<class_int\>\` **h_separation** = `2`{.docutils .literal}
:ref:\`🔗\<class_FoldableContainer_theme_constant_h_separation\>\`

The horizontal separation between the title\'s icon and text, and
between title bar controls.

------------------------------------------------------------------------

:ref:\`int\<class_int\>\` **outline_size** = `0`{.docutils .literal}
:ref:\`🔗\<class_FoldableContainer_theme_constant_outline_size\>\`

The title\'s font outline size.

------------------------------------------------------------------------

:ref:\`Font\<class_Font\>\` **font**
:ref:\`🔗\<class_FoldableContainer_theme_font_font\>\`

The title\'s font.

------------------------------------------------------------------------

:ref:\`int\<class_int\>\` **font_size**
:ref:\`🔗\<class_FoldableContainer_theme_font_size_font_size\>\`

The title\'s font size.

------------------------------------------------------------------------

:ref:\`Texture2D\<class_Texture2D\>\` **expanded_arrow**
:ref:\`🔗\<class_FoldableContainer_theme_icon_expanded_arrow\>\`

The title\'s icon used when expanded.

------------------------------------------------------------------------

:ref:\`Texture2D\<class_Texture2D\>\` **expanded_arrow_mirrored**
:ref:\`🔗\<class_FoldableContainer_theme_icon_expanded_arrow_mirrored\>\`

The title\'s icon used when expanded (for bottom title).

------------------------------------------------------------------------

:ref:\`Texture2D\<class_Texture2D\>\` **folded_arrow**
:ref:\`🔗\<class_FoldableContainer_theme_icon_folded_arrow\>\`

The title\'s icon used when folded (for left-to-right layouts).

------------------------------------------------------------------------

:ref:\`Texture2D\<class_Texture2D\>\` **folded_arrow_mirrored**
:ref:\`🔗\<class_FoldableContainer_theme_icon_folded_arrow_mirrored\>\`

The title\'s icon used when collapsed (for right-to-left layouts).

------------------------------------------------------------------------

:ref:\`StyleBox\<class_StyleBox\>\` **focus**
:ref:\`🔗\<class_FoldableContainer_theme_style_focus\>\`

Background used when **FoldableContainer** has GUI focus. The
:ref:\`focus\<class_FoldableContainer_theme_style_focus\>\`
:ref:\`StyleBox\<class_StyleBox\>\` is displayed *over* the base
:ref:\`StyleBox\<class_StyleBox\>\`, so a partially transparent
:ref:\`StyleBox\<class_StyleBox\>\` should be used to ensure the base
:ref:\`StyleBox\<class_StyleBox\>\` remains visible. A
:ref:\`StyleBox\<class_StyleBox\>\` that represents an outline or an
underline works well for this purpose. To disable the focus visual
effect, assign a :ref:\`StyleBoxEmpty\<class_StyleBoxEmpty\>\` resource.
Note that disabling the focus visual effect will harm
keyboard/controller navigation usability, so this is not recommended for
accessibility reasons.

------------------------------------------------------------------------

:ref:\`StyleBox\<class_StyleBox\>\` **panel**
:ref:\`🔗\<class_FoldableContainer_theme_style_panel\>\`

Default background for the **FoldableContainer**.

------------------------------------------------------------------------

:ref:\`StyleBox\<class_StyleBox\>\` **title_collapsed_hover_panel**
:ref:\`🔗\<class_FoldableContainer_theme_style_title_collapsed_hover_panel\>\`

Background used when the mouse cursor enters the title\'s area when
collapsed.

------------------------------------------------------------------------

:ref:\`StyleBox\<class_StyleBox\>\` **title_collapsed_panel**
:ref:\`🔗\<class_FoldableContainer_theme_style_title_collapsed_panel\>\`

Default background for the **FoldableContainer**\'s title when
collapsed.

------------------------------------------------------------------------

:ref:\`StyleBox\<class_StyleBox\>\` **title_hover_panel**
:ref:\`🔗\<class_FoldableContainer_theme_style_title_hover_panel\>\`

Background used when the mouse cursor enters the title\'s area when
expanded.

------------------------------------------------------------------------

:ref:\`StyleBox\<class_StyleBox\>\` **title_panel**
:ref:\`🔗\<class_FoldableContainer_theme_style_title_panel\>\`

Default background for the **FoldableContainer**\'s title when expanded.
:::
::::::::::::
:::::::::::::
