::::::::::::: document
  ------------- ------
  github_url:   hide
  ------------- ------

:::::::::::: {#colorpickerbutton .section}
[]{#class-colorpickerbutton}

# ColorPickerButton

**Inherits:** :ref:\`Button\<class_Button\>\` **\<**
:ref:\`BaseButton\<class_BaseButton\>\` **\<**
:ref:\`Control\<class_Control\>\` **\<**
:ref:\`CanvasItem\<class_CanvasItem\>\` **\<**
:ref:\`Node\<class_Node\>\` **\<** :ref:\`Object\<class_Object\>\`

A button that brings up a :ref:\`ColorPicker\<class_ColorPicker\>\` when
pressed.

::: {#description .classref-introduction-group .section}
## Description

Encapsulates a :ref:\`ColorPicker\<class_ColorPicker\>\`, making it
accessible by pressing a button. Pressing the button will toggle the
:ref:\`ColorPicker\<class_ColorPicker\>\`\'s visibility.

See also :ref:\`BaseButton\<class_BaseButton\>\` which contains common
properties and methods associated with this node.

**Note:** By default, the button may not be wide enough for the color
preview swatch to be visible. Make sure to set
:ref:\`Control.custom_minimum_size\<class_Control_property_custom_minimum_size\>\`
to a big enough value to give the button enough space.
:::

::: {#tutorials .classref-introduction-group .section}
## Tutorials

- [2D GD Paint
  Demo](https://godotengine.org/asset-library/asset/2768){.reference
  .external}
- [GUI Drag And Drop
  Demo](https://godotengine.org/asset-library/asset/2767){.reference
  .external}
:::

::: {#properties .classref-reftable-group .section}
## Properties

  ------------------------------- ---------------------------------------------------------------------------- -----------------------------------------------------------------------------------------------------
  :ref:\`Color\<class_Color\>\`   :ref:\`color\<class_ColorPickerButton_property_color\>\`                     `Color(0, 0, 0, 1)`{.docutils .literal}
  :ref:\`bool\<class_bool\>\`     :ref:\`edit_alpha\<class_ColorPickerButton_property_edit_alpha\>\`           `true`{.docutils .literal}
  :ref:\`bool\<class_bool\>\`     :ref:\`edit_intensity\<class_ColorPickerButton_property_edit_intensity\>\`   `true`{.docutils .literal}
  :ref:\`bool\<class_bool\>\`     toggle_mode                                                                  `true`{.docutils .literal} (overrides :ref:\`BaseButton\<class_BaseButton_property_toggle_mode\>\`)
  ------------------------------- ---------------------------------------------------------------------------- -----------------------------------------------------------------------------------------------------
:::

::: {#methods .classref-reftable-group .section}
## Methods

  ------------------------------------------- --------------------------------------------------------------------
  :ref:\`ColorPicker\<class_ColorPicker\>\`   :ref:\`get_picker\<class_ColorPickerButton_method_get_picker\>\`()
  :ref:\`PopupPanel\<class_PopupPanel\>\`     :ref:\`get_popup\<class_ColorPickerButton_method_get_popup\>\`()
  ------------------------------------------- --------------------------------------------------------------------
:::

::: {#theme-properties .classref-reftable-group .section}
## Theme Properties

  --------------------------------------- ------------------------------------------------------
  :ref:\`Texture2D\<class_Texture2D\>\`   :ref:\`bg\<class_ColorPickerButton_theme_icon_bg\>\`
  --------------------------------------- ------------------------------------------------------
:::

------------------------------------------------------------------------

::: {#signals .classref-descriptions-group .section}
## Signals

**color_changed**(color: :ref:\`Color\<class_Color\>\`)
:ref:\`🔗\<class_ColorPickerButton_signal_color_changed\>\`

Emitted when the color changes.

------------------------------------------------------------------------

**picker_created**()
:ref:\`🔗\<class_ColorPickerButton_signal_picker_created\>\`

Emitted when the :ref:\`ColorPicker\<class_ColorPicker\>\` is created
(the button is pressed for the first time).

------------------------------------------------------------------------

**popup_closed**()
:ref:\`🔗\<class_ColorPickerButton_signal_popup_closed\>\`

Emitted when the :ref:\`ColorPicker\<class_ColorPicker\>\` is closed.
:::

------------------------------------------------------------------------

::: {#property-descriptions .classref-descriptions-group .section}
## Property Descriptions

:ref:\`Color\<class_Color\>\` **color** = `Color(0, 0, 0, 1)`{.docutils
.literal} :ref:\`🔗\<class_ColorPickerButton_property_color\>\`

- \|void\| **set_pick_color**(value: :ref:\`Color\<class_Color\>\`)
- :ref:\`Color\<class_Color\>\` **get_pick_color**()

The currently selected color.

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **edit_alpha** = `true`{.docutils .literal}
:ref:\`🔗\<class_ColorPickerButton_property_edit_alpha\>\`

- \|void\| **set_edit_alpha**(value: :ref:\`bool\<class_bool\>\`)
- :ref:\`bool\<class_bool\>\` **is_editing_alpha**()

If `true`{.docutils .literal}, the alpha channel in the displayed
:ref:\`ColorPicker\<class_ColorPicker\>\` will be visible.

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **edit_intensity** = `true`{.docutils
.literal} :ref:\`🔗\<class_ColorPickerButton_property_edit_intensity\>\`

- \|void\| **set_edit_intensity**(value: :ref:\`bool\<class_bool\>\`)
- :ref:\`bool\<class_bool\>\` **is_editing_intensity**()

If `true`{.docutils .literal}, the intensity slider in the displayed
:ref:\`ColorPicker\<class_ColorPicker\>\` will be visible.
:::

------------------------------------------------------------------------

::: {#method-descriptions .classref-descriptions-group .section}
## Method Descriptions

:ref:\`ColorPicker\<class_ColorPicker\>\` **get_picker**()
:ref:\`🔗\<class_ColorPickerButton_method_get_picker\>\`

Returns the :ref:\`ColorPicker\<class_ColorPicker\>\` that this node
toggles.

**Warning:** This is a required internal node, removing and freeing it
may cause a crash. If you wish to hide it or any of its children, use
their :ref:\`CanvasItem.visible\<class_CanvasItem_property_visible\>\`
property.

------------------------------------------------------------------------

:ref:\`PopupPanel\<class_PopupPanel\>\` **get_popup**()
:ref:\`🔗\<class_ColorPickerButton_method_get_popup\>\`

Returns the control\'s :ref:\`PopupPanel\<class_PopupPanel\>\` which
allows you to connect to popup signals. This allows you to handle events
when the ColorPicker is shown or hidden.

**Warning:** This is a required internal node, removing and freeing it
may cause a crash. If you wish to hide it or any of its children, use
their :ref:\`Window.visible\<class_Window_property_visible\>\` property.
:::

------------------------------------------------------------------------

::: {#theme-property-descriptions .classref-descriptions-group .section}
## Theme Property Descriptions

:ref:\`Texture2D\<class_Texture2D\>\` **bg**
:ref:\`🔗\<class_ColorPickerButton_theme_icon_bg\>\`

The background of the color preview rect on the button.
:::
::::::::::::
:::::::::::::
