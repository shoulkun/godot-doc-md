:::::::: document
  ------------- ------
  github_url:   hide
  ------------- ------

::::::: {#checkbox .section}
[]{#class-checkbox}

# CheckBox

**Inherits:** :ref:\`Button\<class_Button\>\` **\<**
:ref:\`BaseButton\<class_BaseButton\>\` **\<**
:ref:\`Control\<class_Control\>\` **\<**
:ref:\`CanvasItem\<class_CanvasItem\>\` **\<**
:ref:\`Node\<class_Node\>\` **\<** :ref:\`Object\<class_Object\>\`

A button that represents a binary choice.

::: {#description .classref-introduction-group .section}
## Description

**CheckBox** allows the user to choose one of only two possible options.
It\'s similar to :ref:\`CheckButton\<class_CheckButton\>\` in
functionality, but it has a different appearance. To follow established
UX patterns, it\'s recommended to use **CheckBox** when toggling it has
**no** immediate effect on something. For example, it could be used when
toggling it will only do something once a confirmation button is
pressed.

See also :ref:\`BaseButton\<class_BaseButton\>\` which contains common
properties and methods associated with this node.

When
:ref:\`BaseButton.button_group\<class_BaseButton_property_button_group\>\`
specifies a :ref:\`ButtonGroup\<class_ButtonGroup\>\`, **CheckBox**
changes its appearance to that of a radio button and uses the various
`radio_*`{.docutils .literal} theme properties.
:::

::: {#properties .classref-reftable-group .section}
## Properties

  ------------------------------------------------------------------------ ------------- -----------------------------------------------------------------------------------------------------
  :ref:\`HorizontalAlignment\<enum_@GlobalScope_HorizontalAlignment\>\`   alignment     `0`{.docutils .literal} (overrides :ref:\`Button\<class_Button_property_alignment\>\`)
  :ref:\`bool\<class_bool\>\`                                              toggle_mode   `true`{.docutils .literal} (overrides :ref:\`BaseButton\<class_BaseButton_property_toggle_mode\>\`)
  ------------------------------------------------------------------------ ------------- -----------------------------------------------------------------------------------------------------
:::

::: {#theme-properties .classref-reftable-group .section}
## Theme Properties

  --------------------------------------- ------------------------------------------------------------------------------------------ -----------------------------------------
  :ref:\`Color\<class_Color\>\`           :ref:\`checkbox_checked_color\<class_CheckBox_theme_color_checkbox_checked_color\>\`       `Color(1, 1, 1, 1)`{.docutils .literal}
  :ref:\`Color\<class_Color\>\`           :ref:\`checkbox_unchecked_color\<class_CheckBox_theme_color_checkbox_unchecked_color\>\`   `Color(1, 1, 1, 1)`{.docutils .literal}
  :ref:\`int\<class_int\>\`               :ref:\`check_v_offset\<class_CheckBox_theme_constant_check_v_offset\>\`                    `0`{.docutils .literal}
  :ref:\`Texture2D\<class_Texture2D\>\`   :ref:\`checked\<class_CheckBox_theme_icon_checked\>\`                                       
  :ref:\`Texture2D\<class_Texture2D\>\`   :ref:\`checked_disabled\<class_CheckBox_theme_icon_checked_disabled\>\`                     
  :ref:\`Texture2D\<class_Texture2D\>\`   :ref:\`radio_checked\<class_CheckBox_theme_icon_radio_checked\>\`                           
  :ref:\`Texture2D\<class_Texture2D\>\`   :ref:\`radio_checked_disabled\<class_CheckBox_theme_icon_radio_checked_disabled\>\`         
  :ref:\`Texture2D\<class_Texture2D\>\`   :ref:\`radio_unchecked\<class_CheckBox_theme_icon_radio_unchecked\>\`                       
  :ref:\`Texture2D\<class_Texture2D\>\`   :ref:\`radio_unchecked_disabled\<class_CheckBox_theme_icon_radio_unchecked_disabled\>\`     
  :ref:\`Texture2D\<class_Texture2D\>\`   :ref:\`unchecked\<class_CheckBox_theme_icon_unchecked\>\`                                   
  :ref:\`Texture2D\<class_Texture2D\>\`   :ref:\`unchecked_disabled\<class_CheckBox_theme_icon_unchecked_disabled\>\`                 
  --------------------------------------- ------------------------------------------------------------------------------------------ -----------------------------------------
:::

------------------------------------------------------------------------

::: {#theme-property-descriptions .classref-descriptions-group .section}
## Theme Property Descriptions

:ref:\`Color\<class_Color\>\` **checkbox_checked_color** =
`Color(1, 1, 1, 1)`{.docutils .literal}
:ref:\`🔗\<class_CheckBox_theme_color_checkbox_checked_color\>\`

The color of the checked icon when the checkbox is pressed.

------------------------------------------------------------------------

:ref:\`Color\<class_Color\>\` **checkbox_unchecked_color** =
`Color(1, 1, 1, 1)`{.docutils .literal}
:ref:\`🔗\<class_CheckBox_theme_color_checkbox_unchecked_color\>\`

The color of the unchecked icon when the checkbox is not pressed.

------------------------------------------------------------------------

:ref:\`int\<class_int\>\` **check_v_offset** = `0`{.docutils .literal}
:ref:\`🔗\<class_CheckBox_theme_constant_check_v_offset\>\`

The vertical offset used when rendering the check icons (in pixels).

------------------------------------------------------------------------

:ref:\`Texture2D\<class_Texture2D\>\` **checked**
:ref:\`🔗\<class_CheckBox_theme_icon_checked\>\`

The check icon to display when the **CheckBox** is checked.

------------------------------------------------------------------------

:ref:\`Texture2D\<class_Texture2D\>\` **checked_disabled**
:ref:\`🔗\<class_CheckBox_theme_icon_checked_disabled\>\`

The check icon to display when the **CheckBox** is checked and is
disabled.

------------------------------------------------------------------------

:ref:\`Texture2D\<class_Texture2D\>\` **radio_checked**
:ref:\`🔗\<class_CheckBox_theme_icon_radio_checked\>\`

The check icon to display when the **CheckBox** is configured as a radio
button and is checked.

------------------------------------------------------------------------

:ref:\`Texture2D\<class_Texture2D\>\` **radio_checked_disabled**
:ref:\`🔗\<class_CheckBox_theme_icon_radio_checked_disabled\>\`

The check icon to display when the **CheckBox** is configured as a radio
button, is disabled, and is unchecked.

------------------------------------------------------------------------

:ref:\`Texture2D\<class_Texture2D\>\` **radio_unchecked**
:ref:\`🔗\<class_CheckBox_theme_icon_radio_unchecked\>\`

The check icon to display when the **CheckBox** is configured as a radio
button and is unchecked.

------------------------------------------------------------------------

:ref:\`Texture2D\<class_Texture2D\>\` **radio_unchecked_disabled**
:ref:\`🔗\<class_CheckBox_theme_icon_radio_unchecked_disabled\>\`

The check icon to display when the **CheckBox** is configured as a radio
button, is disabled, and is unchecked.

------------------------------------------------------------------------

:ref:\`Texture2D\<class_Texture2D\>\` **unchecked**
:ref:\`🔗\<class_CheckBox_theme_icon_unchecked\>\`

The check icon to display when the **CheckBox** is unchecked.

------------------------------------------------------------------------

:ref:\`Texture2D\<class_Texture2D\>\` **unchecked_disabled**
:ref:\`🔗\<class_CheckBox_theme_icon_unchecked_disabled\>\`

The check icon to display when the **CheckBox** is unchecked and is
disabled.
:::
:::::::
::::::::
