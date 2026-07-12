::::::::::: document
  ------------- ------
  github_url:   hide
  ------------- ------

:::::::::: {#spinbox .section}
[]{#class-spinbox}

# SpinBox

**Inherits:** :ref:\`Range\<class_Range\>\` **\<**
:ref:\`Control\<class_Control\>\` **\<**
:ref:\`CanvasItem\<class_CanvasItem\>\` **\<**
:ref:\`Node\<class_Node\>\` **\<** :ref:\`Object\<class_Object\>\`

An input field for numbers.

::: {#description .classref-introduction-group .section}
## Description

**SpinBox** is a numerical input text field. It allows entering integers
and floating-point numbers. The **SpinBox** also has up and down buttons
that can be clicked increase or decrease the value. The value can also
be changed by dragging the mouse up or down over the **SpinBox**\'s
arrows.

Additionally, mathematical expressions can be entered. These are
evaluated when the user presses :kbd:\`Enter\` while editing the
**SpinBox**\'s text field. This uses the
:ref:\`Expression\<class_Expression\>\` class to parse and evaluate the
expression. The result of the expression is then set as the value of the
**SpinBox**. Some examples of valid expressions are
`5 + 2 * 3`{.docutils .literal}, `pow(2, 4)`{.docutils .literal}, and
`PI + sin(0.5)`{.docutils .literal}. Expressions are case-sensitive.

**Example:** Create a **SpinBox**, disable its context menu and set its
text alignment to right.

See :ref:\`Range\<class_Range\>\` class for more options over the
**SpinBox**.

**Note:** With the **SpinBox**\'s context menu disabled, you can
right-click the bottom half of the spinbox to set the value to its
minimum, while right-clicking the top half sets the value to its
maximum.

**Note:** **SpinBox** relies on an underlying
:ref:\`LineEdit\<class_LineEdit\>\` node. To theme a **SpinBox**\'s
background, add theme items for :ref:\`LineEdit\<class_LineEdit\>\` and
customize them. The :ref:\`LineEdit\<class_LineEdit\>\` has the
`SpinBoxInnerLineEdit`{.docutils .literal} theme variation, so that you
can give it a distinct appearance from regular
:ref:\`LineEdit\<class_LineEdit\>\`s.

**Note:** If you want to implement drag and drop for the underlying
:ref:\`LineEdit\<class_LineEdit\>\`, you can use
:ref:\`Control.set_drag_forwarding()\<class_Control_method_set_drag_forwarding\>\`
on the node returned by
:ref:\`get_line_edit()\<class_SpinBox_method_get_line_edit\>\`.
:::

::: {#properties .classref-reftable-group .section}
## Properties

  ------------------------------------------------------------------------ ---------------------------------------------------------------------------------- ----------------------------------------------------------------------------------------------------
  :ref:\`HorizontalAlignment\<enum_@GlobalScope_HorizontalAlignment\>\`   :ref:\`alignment\<class_SpinBox_property_alignment\>\`                             `0`{.docutils .literal}
  :ref:\`bool\<class_bool\>\`                                              :ref:\`custom_arrow_round\<class_SpinBox_property_custom_arrow_round\>\`           `false`{.docutils .literal}
  :ref:\`float\<class_float\>\`                                            :ref:\`custom_arrow_step\<class_SpinBox_property_custom_arrow_step\>\`             `0.0`{.docutils .literal}
  :ref:\`bool\<class_bool\>\`                                              :ref:\`editable\<class_SpinBox_property_editable\>\`                               `true`{.docutils .literal}
  :ref:\`String\<class_String\>\`                                          :ref:\`prefix\<class_SpinBox_property_prefix\>\`                                   `""`{.docutils .literal}
  :ref:\`bool\<class_bool\>\`                                              :ref:\`select_all_on_focus\<class_SpinBox_property_select_all_on_focus\>\`         `false`{.docutils .literal}
  \|bitfield\|\[:ref:\`SizeFlags\<enum_Control_SizeFlags\>\`\]             size_flags_vertical                                                                `1`{.docutils .literal} (overrides :ref:\`Control\<class_Control_property_size_flags_vertical\>\`)
  :ref:\`float\<class_float\>\`                                            step                                                                               `1.0`{.docutils .literal} (overrides :ref:\`Range\<class_Range_property_step\>\`)
  :ref:\`String\<class_String\>\`                                          :ref:\`suffix\<class_SpinBox_property_suffix\>\`                                   `""`{.docutils .literal}
  :ref:\`bool\<class_bool\>\`                                              :ref:\`update_on_text_changed\<class_SpinBox_property_update_on_text_changed\>\`   `false`{.docutils .literal}
  ------------------------------------------------------------------------ ---------------------------------------------------------------------------------- ----------------------------------------------------------------------------------------------------
:::

::: {#methods .classref-reftable-group .section}
## Methods

  ------------------------------------- ----------------------------------------------------------------
  \|void\|                              :ref:\`apply\<class_SpinBox_method_apply\>\`()
  :ref:\`LineEdit\<class_LineEdit\>\`   :ref:\`get_line_edit\<class_SpinBox_method_get_line_edit\>\`()
  ------------------------------------- ----------------------------------------------------------------
:::

::: {#theme-properties .classref-reftable-group .section}
## Theme Properties

  --------------------------------------- ------------------------------------------------------------------------------------------------------------ -------------------------------------------------------
  :ref:\`Color\<class_Color\>\`           :ref:\`down_disabled_icon_modulate\<class_SpinBox_theme_color_down_disabled_icon_modulate\>\`                `Color(0.875, 0.875, 0.875, 0.5)`{.docutils .literal}
  :ref:\`Color\<class_Color\>\`           :ref:\`down_hover_icon_modulate\<class_SpinBox_theme_color_down_hover_icon_modulate\>\`                      `Color(0.95, 0.95, 0.95, 1)`{.docutils .literal}
  :ref:\`Color\<class_Color\>\`           :ref:\`down_icon_modulate\<class_SpinBox_theme_color_down_icon_modulate\>\`                                  `Color(0.875, 0.875, 0.875, 1)`{.docutils .literal}
  :ref:\`Color\<class_Color\>\`           :ref:\`down_pressed_icon_modulate\<class_SpinBox_theme_color_down_pressed_icon_modulate\>\`                  `Color(0.95, 0.95, 0.95, 1)`{.docutils .literal}
  :ref:\`Color\<class_Color\>\`           :ref:\`up_disabled_icon_modulate\<class_SpinBox_theme_color_up_disabled_icon_modulate\>\`                    `Color(0.875, 0.875, 0.875, 0.5)`{.docutils .literal}
  :ref:\`Color\<class_Color\>\`           :ref:\`up_hover_icon_modulate\<class_SpinBox_theme_color_up_hover_icon_modulate\>\`                          `Color(0.95, 0.95, 0.95, 1)`{.docutils .literal}
  :ref:\`Color\<class_Color\>\`           :ref:\`up_icon_modulate\<class_SpinBox_theme_color_up_icon_modulate\>\`                                      `Color(0.875, 0.875, 0.875, 1)`{.docutils .literal}
  :ref:\`Color\<class_Color\>\`           :ref:\`up_pressed_icon_modulate\<class_SpinBox_theme_color_up_pressed_icon_modulate\>\`                      `Color(0.95, 0.95, 0.95, 1)`{.docutils .literal}
  :ref:\`int\<class_int\>\`               :ref:\`buttons_vertical_separation\<class_SpinBox_theme_constant_buttons_vertical_separation\>\`             `0`{.docutils .literal}
  :ref:\`int\<class_int\>\`               :ref:\`buttons_width\<class_SpinBox_theme_constant_buttons_width\>\`                                         `16`{.docutils .literal}
  :ref:\`int\<class_int\>\`               :ref:\`field_and_buttons_separation\<class_SpinBox_theme_constant_field_and_buttons_separation\>\`           `2`{.docutils .literal}
  :ref:\`int\<class_int\>\`               :ref:\`set_min_buttons_width_from_icons\<class_SpinBox_theme_constant_set_min_buttons_width_from_icons\>\`   `1`{.docutils .literal}
  :ref:\`Texture2D\<class_Texture2D\>\`   :ref:\`down\<class_SpinBox_theme_icon_down\>\`                                                                
  :ref:\`Texture2D\<class_Texture2D\>\`   :ref:\`down_disabled\<class_SpinBox_theme_icon_down_disabled\>\`                                              
  :ref:\`Texture2D\<class_Texture2D\>\`   :ref:\`down_hover\<class_SpinBox_theme_icon_down_hover\>\`                                                    
  :ref:\`Texture2D\<class_Texture2D\>\`   :ref:\`down_pressed\<class_SpinBox_theme_icon_down_pressed\>\`                                                
  :ref:\`Texture2D\<class_Texture2D\>\`   :ref:\`up\<class_SpinBox_theme_icon_up\>\`                                                                    
  :ref:\`Texture2D\<class_Texture2D\>\`   :ref:\`up_disabled\<class_SpinBox_theme_icon_up_disabled\>\`                                                  
  :ref:\`Texture2D\<class_Texture2D\>\`   :ref:\`up_hover\<class_SpinBox_theme_icon_up_hover\>\`                                                        
  :ref:\`Texture2D\<class_Texture2D\>\`   :ref:\`up_pressed\<class_SpinBox_theme_icon_up_pressed\>\`                                                    
  :ref:\`Texture2D\<class_Texture2D\>\`   :ref:\`updown\<class_SpinBox_theme_icon_updown\>\`                                                            
  :ref:\`StyleBox\<class_StyleBox\>\`     :ref:\`down_background\<class_SpinBox_theme_style_down_background\>\`                                         
  :ref:\`StyleBox\<class_StyleBox\>\`     :ref:\`down_background_disabled\<class_SpinBox_theme_style_down_background_disabled\>\`                       
  :ref:\`StyleBox\<class_StyleBox\>\`     :ref:\`down_background_hovered\<class_SpinBox_theme_style_down_background_hovered\>\`                         
  :ref:\`StyleBox\<class_StyleBox\>\`     :ref:\`down_background_pressed\<class_SpinBox_theme_style_down_background_pressed\>\`                         
  :ref:\`StyleBox\<class_StyleBox\>\`     :ref:\`field_and_buttons_separator\<class_SpinBox_theme_style_field_and_buttons_separator\>\`                 
  :ref:\`StyleBox\<class_StyleBox\>\`     :ref:\`up_background\<class_SpinBox_theme_style_up_background\>\`                                             
  :ref:\`StyleBox\<class_StyleBox\>\`     :ref:\`up_background_disabled\<class_SpinBox_theme_style_up_background_disabled\>\`                           
  :ref:\`StyleBox\<class_StyleBox\>\`     :ref:\`up_background_hovered\<class_SpinBox_theme_style_up_background_hovered\>\`                             
  :ref:\`StyleBox\<class_StyleBox\>\`     :ref:\`up_background_pressed\<class_SpinBox_theme_style_up_background_pressed\>\`                             
  :ref:\`StyleBox\<class_StyleBox\>\`     :ref:\`up_down_buttons_separator\<class_SpinBox_theme_style_up_down_buttons_separator\>\`                     
  --------------------------------------- ------------------------------------------------------------------------------------------------------------ -------------------------------------------------------
:::

------------------------------------------------------------------------

::: {#property-descriptions .classref-descriptions-group .section}
## Property Descriptions

:ref:\`HorizontalAlignment\<enum_@GlobalScope_HorizontalAlignment\>\`
**alignment** = `0`{.docutils .literal}
:ref:\`🔗\<class_SpinBox_property_alignment\>\`

- \|void\| **set_horizontal_alignment**(value:
  :ref:\`HorizontalAlignment\<enum_@GlobalScope_HorizontalAlignment\>\`)
- :ref:\`HorizontalAlignment\<enum_@GlobalScope_HorizontalAlignment\>\`
  **get_horizontal_alignment**()

Changes the alignment of the underlying
:ref:\`LineEdit\<class_LineEdit\>\`.

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **custom_arrow_round** = `false`{.docutils
.literal} :ref:\`🔗\<class_SpinBox_property_custom_arrow_round\>\`

- \|void\| **set_custom_arrow_round**(value:
  :ref:\`bool\<class_bool\>\`)
- :ref:\`bool\<class_bool\>\` **is_custom_arrow_rounding**()

If `true`{.docutils .literal}, the value will be rounded to a multiple
of
:ref:\`custom_arrow_step\<class_SpinBox_property_custom_arrow_step\>\`
when interacting with the arrow buttons. Otherwise, increments the value
by
:ref:\`custom_arrow_step\<class_SpinBox_property_custom_arrow_step\>\`
and then rounds it according to
:ref:\`Range.step\<class_Range_property_step\>\`.

------------------------------------------------------------------------

:ref:\`float\<class_float\>\` **custom_arrow_step** = `0.0`{.docutils
.literal} :ref:\`🔗\<class_SpinBox_property_custom_arrow_step\>\`

- \|void\| **set_custom_arrow_step**(value:
  :ref:\`float\<class_float\>\`)
- :ref:\`float\<class_float\>\` **get_custom_arrow_step**()

If not `0`{.docutils .literal}, sets the step when interacting with the
arrow buttons of the **SpinBox**.

**Note:** :ref:\`Range.value\<class_Range_property_value\>\` will still
be rounded to a multiple of
:ref:\`Range.step\<class_Range_property_step\>\`.

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **editable** = `true`{.docutils .literal}
:ref:\`🔗\<class_SpinBox_property_editable\>\`

- \|void\| **set_editable**(value: :ref:\`bool\<class_bool\>\`)
- :ref:\`bool\<class_bool\>\` **is_editable**()

If `true`{.docutils .literal}, the **SpinBox** will be editable.
Otherwise, it will be read only.

------------------------------------------------------------------------

:ref:\`String\<class_String\>\` **prefix** = `""`{.docutils .literal}
:ref:\`🔗\<class_SpinBox_property_prefix\>\`

- \|void\| **set_prefix**(value: :ref:\`String\<class_String\>\`)
- :ref:\`String\<class_String\>\` **get_prefix**()

Adds the specified prefix string before the numerical value of the
**SpinBox**.

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **select_all_on_focus** = `false`{.docutils
.literal} :ref:\`🔗\<class_SpinBox_property_select_all_on_focus\>\`

- \|void\| **set_select_all_on_focus**(value:
  :ref:\`bool\<class_bool\>\`)
- :ref:\`bool\<class_bool\>\` **is_select_all_on_focus**()

If `true`{.docutils .literal}, the **SpinBox** will select the whole
text when the :ref:\`LineEdit\<class_LineEdit\>\` gains focus. Clicking
the up and down arrows won\'t trigger this behavior.

------------------------------------------------------------------------

:ref:\`String\<class_String\>\` **suffix** = `""`{.docutils .literal}
:ref:\`🔗\<class_SpinBox_property_suffix\>\`

- \|void\| **set_suffix**(value: :ref:\`String\<class_String\>\`)
- :ref:\`String\<class_String\>\` **get_suffix**()

Adds the specified suffix string after the numerical value of the
**SpinBox**.

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **update_on_text_changed** =
`false`{.docutils .literal}
:ref:\`🔗\<class_SpinBox_property_update_on_text_changed\>\`

- \|void\| **set_update_on_text_changed**(value:
  :ref:\`bool\<class_bool\>\`)
- :ref:\`bool\<class_bool\>\` **get_update_on_text_changed**()

Sets the value of the :ref:\`Range\<class_Range\>\` for this **SpinBox**
when the :ref:\`LineEdit\<class_LineEdit\>\` text is *changed* instead
of *submitted*. See
:ref:\`LineEdit.text_changed\<class_LineEdit_signal_text_changed\>\` and
:ref:\`LineEdit.text_submitted\<class_LineEdit_signal_text_submitted\>\`.

**Note:** If set to `true`{.docutils .literal}, this will interfere with
entering mathematical expressions in the **SpinBox**. The **SpinBox**
will try to evaluate the expression as you type, which means symbols
like a trailing `+`{.docutils .literal} are removed immediately by the
expression being evaluated.
:::

------------------------------------------------------------------------

::: {#method-descriptions .classref-descriptions-group .section}
## Method Descriptions

\|void\| **apply**() :ref:\`🔗\<class_SpinBox_method_apply\>\`

Applies the current value of this **SpinBox**. This is equivalent to
pressing :kbd:\`Enter\` while editing the
:ref:\`LineEdit\<class_LineEdit\>\` used by the **SpinBox**. This will
cause
:ref:\`LineEdit.text_submitted\<class_LineEdit_signal_text_submitted\>\`
to be emitted and its currently contained expression to be evaluated.

------------------------------------------------------------------------

:ref:\`LineEdit\<class_LineEdit\>\` **get_line_edit**()
:ref:\`🔗\<class_SpinBox_method_get_line_edit\>\`

Returns the :ref:\`LineEdit\<class_LineEdit\>\` instance from this
**SpinBox**. You can use it to access properties and methods of
:ref:\`LineEdit\<class_LineEdit\>\`.

**Warning:** This is a required internal node, removing and freeing it
may cause a crash. If you wish to hide it or any of its children, use
their :ref:\`CanvasItem.visible\<class_CanvasItem_property_visible\>\`
property.
:::

------------------------------------------------------------------------

::: {#theme-property-descriptions .classref-descriptions-group .section}
## Theme Property Descriptions

:ref:\`Color\<class_Color\>\` **down_disabled_icon_modulate** =
`Color(0.875, 0.875, 0.875, 0.5)`{.docutils .literal}
:ref:\`🔗\<class_SpinBox_theme_color_down_disabled_icon_modulate\>\`

Down button icon modulation color, when the button is disabled.

------------------------------------------------------------------------

:ref:\`Color\<class_Color\>\` **down_hover_icon_modulate** =
`Color(0.95, 0.95, 0.95, 1)`{.docutils .literal}
:ref:\`🔗\<class_SpinBox_theme_color_down_hover_icon_modulate\>\`

Down button icon modulation color, when the button is hovered.

------------------------------------------------------------------------

:ref:\`Color\<class_Color\>\` **down_icon_modulate** =
`Color(0.875, 0.875, 0.875, 1)`{.docutils .literal}
:ref:\`🔗\<class_SpinBox_theme_color_down_icon_modulate\>\`

Down button icon modulation color.

------------------------------------------------------------------------

:ref:\`Color\<class_Color\>\` **down_pressed_icon_modulate** =
`Color(0.95, 0.95, 0.95, 1)`{.docutils .literal}
:ref:\`🔗\<class_SpinBox_theme_color_down_pressed_icon_modulate\>\`

Down button icon modulation color, when the button is being pressed.

------------------------------------------------------------------------

:ref:\`Color\<class_Color\>\` **up_disabled_icon_modulate** =
`Color(0.875, 0.875, 0.875, 0.5)`{.docutils .literal}
:ref:\`🔗\<class_SpinBox_theme_color_up_disabled_icon_modulate\>\`

Up button icon modulation color, when the button is disabled.

------------------------------------------------------------------------

:ref:\`Color\<class_Color\>\` **up_hover_icon_modulate** =
`Color(0.95, 0.95, 0.95, 1)`{.docutils .literal}
:ref:\`🔗\<class_SpinBox_theme_color_up_hover_icon_modulate\>\`

Up button icon modulation color, when the button is hovered.

------------------------------------------------------------------------

:ref:\`Color\<class_Color\>\` **up_icon_modulate** =
`Color(0.875, 0.875, 0.875, 1)`{.docutils .literal}
:ref:\`🔗\<class_SpinBox_theme_color_up_icon_modulate\>\`

Up button icon modulation color.

------------------------------------------------------------------------

:ref:\`Color\<class_Color\>\` **up_pressed_icon_modulate** =
`Color(0.95, 0.95, 0.95, 1)`{.docutils .literal}
:ref:\`🔗\<class_SpinBox_theme_color_up_pressed_icon_modulate\>\`

Up button icon modulation color, when the button is being pressed.

------------------------------------------------------------------------

:ref:\`int\<class_int\>\` **buttons_vertical_separation** =
`0`{.docutils .literal}
:ref:\`🔗\<class_SpinBox_theme_constant_buttons_vertical_separation\>\`

Vertical separation between the up and down buttons.

------------------------------------------------------------------------

:ref:\`int\<class_int\>\` **buttons_width** = `16`{.docutils .literal}
:ref:\`🔗\<class_SpinBox_theme_constant_buttons_width\>\`

Width of the up and down buttons. If smaller than any icon set on the
buttons, the respective icon may overlap neighboring elements. If
smaller than `0`{.docutils .literal}, the width is automatically
adjusted from the icon size.

------------------------------------------------------------------------

:ref:\`int\<class_int\>\` **field_and_buttons_separation** =
`2`{.docutils .literal}
:ref:\`🔗\<class_SpinBox_theme_constant_field_and_buttons_separation\>\`

Width of the horizontal separation between the text input field
(:ref:\`LineEdit\<class_LineEdit\>\`) and the buttons.

------------------------------------------------------------------------

:ref:\`int\<class_int\>\` **set_min_buttons_width_from_icons** =
`1`{.docutils .literal}
:ref:\`🔗\<class_SpinBox_theme_constant_set_min_buttons_width_from_icons\>\`

If not `0`{.docutils .literal}, the minimum button width corresponds to
the widest of all icons set on those buttons, even if
:ref:\`buttons_width\<class_SpinBox_theme_constant_buttons_width\>\` is
smaller.

------------------------------------------------------------------------

:ref:\`Texture2D\<class_Texture2D\>\` **down**
:ref:\`🔗\<class_SpinBox_theme_icon_down\>\`

Down button icon, displayed in the middle of the down (value-decreasing)
button.

------------------------------------------------------------------------

:ref:\`Texture2D\<class_Texture2D\>\` **down_disabled**
:ref:\`🔗\<class_SpinBox_theme_icon_down_disabled\>\`

Down button icon when the button is disabled.

------------------------------------------------------------------------

:ref:\`Texture2D\<class_Texture2D\>\` **down_hover**
:ref:\`🔗\<class_SpinBox_theme_icon_down_hover\>\`

Down button icon when the button is hovered.

------------------------------------------------------------------------

:ref:\`Texture2D\<class_Texture2D\>\` **down_pressed**
:ref:\`🔗\<class_SpinBox_theme_icon_down_pressed\>\`

Down button icon when the button is being pressed.

------------------------------------------------------------------------

:ref:\`Texture2D\<class_Texture2D\>\` **up**
:ref:\`🔗\<class_SpinBox_theme_icon_up\>\`

Up button icon, displayed in the middle of the up (value-increasing)
button.

------------------------------------------------------------------------

:ref:\`Texture2D\<class_Texture2D\>\` **up_disabled**
:ref:\`🔗\<class_SpinBox_theme_icon_up_disabled\>\`

Up button icon when the button is disabled.

------------------------------------------------------------------------

:ref:\`Texture2D\<class_Texture2D\>\` **up_hover**
:ref:\`🔗\<class_SpinBox_theme_icon_up_hover\>\`

Up button icon when the button is hovered.

------------------------------------------------------------------------

:ref:\`Texture2D\<class_Texture2D\>\` **up_pressed**
:ref:\`🔗\<class_SpinBox_theme_icon_up_pressed\>\`

Up button icon when the button is being pressed.

------------------------------------------------------------------------

:ref:\`Texture2D\<class_Texture2D\>\` **updown**
:ref:\`🔗\<class_SpinBox_theme_icon_updown\>\`

Single texture representing both the up and down buttons icons. It is
displayed in the middle of the buttons and does not change upon
interaction. If a valid icon is assigned, it will replace
:ref:\`up\<class_SpinBox_theme_icon_up\>\` and
:ref:\`down\<class_SpinBox_theme_icon_down\>\`.

------------------------------------------------------------------------

:ref:\`StyleBox\<class_StyleBox\>\` **down_background**
:ref:\`🔗\<class_SpinBox_theme_style_down_background\>\`

Background style of the down button.

------------------------------------------------------------------------

:ref:\`StyleBox\<class_StyleBox\>\` **down_background_disabled**
:ref:\`🔗\<class_SpinBox_theme_style_down_background_disabled\>\`

Background style of the down button when disabled.

------------------------------------------------------------------------

:ref:\`StyleBox\<class_StyleBox\>\` **down_background_hovered**
:ref:\`🔗\<class_SpinBox_theme_style_down_background_hovered\>\`

Background style of the down button when hovered.

------------------------------------------------------------------------

:ref:\`StyleBox\<class_StyleBox\>\` **down_background_pressed**
:ref:\`🔗\<class_SpinBox_theme_style_down_background_pressed\>\`

Background style of the down button when being pressed.

------------------------------------------------------------------------

:ref:\`StyleBox\<class_StyleBox\>\` **field_and_buttons_separator**
:ref:\`🔗\<class_SpinBox_theme_style_field_and_buttons_separator\>\`

:ref:\`StyleBox\<class_StyleBox\>\` drawn in the space occupied by the
separation between the input field and the buttons.

------------------------------------------------------------------------

:ref:\`StyleBox\<class_StyleBox\>\` **up_background**
:ref:\`🔗\<class_SpinBox_theme_style_up_background\>\`

Background style of the up button.

------------------------------------------------------------------------

:ref:\`StyleBox\<class_StyleBox\>\` **up_background_disabled**
:ref:\`🔗\<class_SpinBox_theme_style_up_background_disabled\>\`

Background style of the up button when disabled.

------------------------------------------------------------------------

:ref:\`StyleBox\<class_StyleBox\>\` **up_background_hovered**
:ref:\`🔗\<class_SpinBox_theme_style_up_background_hovered\>\`

Background style of the up button when hovered.

------------------------------------------------------------------------

:ref:\`StyleBox\<class_StyleBox\>\` **up_background_pressed**
:ref:\`🔗\<class_SpinBox_theme_style_up_background_pressed\>\`

Background style of the up button when being pressed.

------------------------------------------------------------------------

:ref:\`StyleBox\<class_StyleBox\>\` **up_down_buttons_separator**
:ref:\`🔗\<class_SpinBox_theme_style_up_down_buttons_separator\>\`

:ref:\`StyleBox\<class_StyleBox\>\` drawn in the space occupied by the
separation between the up and down buttons.
:::
::::::::::
:::::::::::
