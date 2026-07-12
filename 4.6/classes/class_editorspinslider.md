::::::::::: document
  ------------- ------
  github_url:   hide
  ------------- ------

:::::::::: {#editorspinslider .section}
[]{#class-editorspinslider}

# EditorSpinSlider

**Inherits:** :ref:\`Range\<class_Range\>\` **\<**
:ref:\`Control\<class_Control\>\` **\<**
:ref:\`CanvasItem\<class_CanvasItem\>\` **\<**
:ref:\`Node\<class_Node\>\` **\<** :ref:\`Object\<class_Object\>\`

Godot editor\'s control for editing numeric values.

::: {#description .classref-introduction-group .section}
## Description

This :ref:\`Control\<class_Control\>\` node is used in the editor\'s
Inspector dock to allow editing of numeric values. Can be used with
:ref:\`EditorInspectorPlugin\<class_EditorInspectorPlugin\>\` to
recreate the same behavior.

If the :ref:\`Range.step\<class_Range_property_step\>\` value is
`1`{.docutils .literal}, the **EditorSpinSlider** will display up/down
arrows, similar to :ref:\`SpinBox\<class_SpinBox\>\`. If the
:ref:\`Range.step\<class_Range_property_step\>\` value is not
`1`{.docutils .literal}, a slider will be displayed instead.
:::

::: {#properties .classref-reftable-group .section}
## Properties

  -------------------------------------------------------------- ----------------------------------------------------------------------------- ----------------------------------------------------------------------------------------------------
  :ref:\`ControlState\<enum_EditorSpinSlider_ControlState\>\`    :ref:\`control_state\<class_EditorSpinSlider_property_control_state\>\`       `0`{.docutils .literal}
  :ref:\`bool\<class_bool\>\`                                    :ref:\`editing_integer\<class_EditorSpinSlider_property_editing_integer\>\`   `false`{.docutils .literal}
  :ref:\`bool\<class_bool\>\`                                    :ref:\`flat\<class_EditorSpinSlider_property_flat\>\`                         `false`{.docutils .literal}
  :ref:\`FocusMode\<enum_Control_FocusMode\>\`                   focus_mode                                                                    `2`{.docutils .literal} (overrides :ref:\`Control\<class_Control_property_focus_mode\>\`)
  :ref:\`bool\<class_bool\>\`                                    :ref:\`hide_slider\<class_EditorSpinSlider_property_hide_slider\>\`           `false`{.docutils .literal}
  :ref:\`String\<class_String\>\`                                :ref:\`label\<class_EditorSpinSlider_property_label\>\`                       `""`{.docutils .literal}
  :ref:\`bool\<class_bool\>\`                                    :ref:\`read_only\<class_EditorSpinSlider_property_read_only\>\`               `false`{.docutils .literal}
  \|bitfield\|\[:ref:\`SizeFlags\<enum_Control_SizeFlags\>\`\]   size_flags_vertical                                                           `1`{.docutils .literal} (overrides :ref:\`Control\<class_Control_property_size_flags_vertical\>\`)
  :ref:\`float\<class_float\>\`                                  step                                                                          `1.0`{.docutils .literal} (overrides :ref:\`Range\<class_Range_property_step\>\`)
  :ref:\`String\<class_String\>\`                                :ref:\`suffix\<class_EditorSpinSlider_property_suffix\>\`                     `""`{.docutils .literal}
  -------------------------------------------------------------- ----------------------------------------------------------------------------- ----------------------------------------------------------------------------------------------------
:::

::: {#theme-properties .classref-reftable-group .section}
## Theme Properties

  --------------------------------------- -------------------------------------------------------------------------------
  :ref:\`Texture2D\<class_Texture2D\>\`   :ref:\`updown\<class_EditorSpinSlider_theme_icon_updown\>\`
  :ref:\`Texture2D\<class_Texture2D\>\`   :ref:\`updown_disabled\<class_EditorSpinSlider_theme_icon_updown_disabled\>\`
  --------------------------------------- -------------------------------------------------------------------------------
:::

------------------------------------------------------------------------

::: {#signals .classref-descriptions-group .section}
## Signals

**grabbed**() :ref:\`🔗\<class_EditorSpinSlider_signal_grabbed\>\`

Emitted when the spinner/slider is grabbed.

------------------------------------------------------------------------

**ungrabbed**() :ref:\`🔗\<class_EditorSpinSlider_signal_ungrabbed\>\`

Emitted when the spinner/slider is ungrabbed.

------------------------------------------------------------------------

**updown_pressed**()
:ref:\`🔗\<class_EditorSpinSlider_signal_updown_pressed\>\`

Emitted when the updown button is pressed.

------------------------------------------------------------------------

**value_focus_entered**()
:ref:\`🔗\<class_EditorSpinSlider_signal_value_focus_entered\>\`

Emitted when the value form gains focus.

------------------------------------------------------------------------

**value_focus_exited**()
:ref:\`🔗\<class_EditorSpinSlider_signal_value_focus_exited\>\`

Emitted when the value form loses focus.
:::

------------------------------------------------------------------------

::: {#enumerations .classref-descriptions-group .section}
## Enumerations

enum **ControlState**: :ref:\`🔗\<enum_EditorSpinSlider_ControlState\>\`

:ref:\`ControlState\<enum_EditorSpinSlider_ControlState\>\`
**CONTROL_STATE_DEFAULT** = `0`{.docutils .literal}

The type of control used will depend on the value of
:ref:\`editing_integer\<class_EditorSpinSlider_property_editing_integer\>\`.
Up-down arrows if `true`{.docutils .literal}, a slider if
`false`{.docutils .literal}.

:ref:\`ControlState\<enum_EditorSpinSlider_ControlState\>\`
**CONTROL_STATE_PREFER_SLIDER** = `1`{.docutils .literal}

A slider will always be used, even if
:ref:\`editing_integer\<class_EditorSpinSlider_property_editing_integer\>\`
is enabled.

:ref:\`ControlState\<enum_EditorSpinSlider_ControlState\>\`
**CONTROL_STATE_HIDE** = `2`{.docutils .literal}

Neither the up-down arrows nor the slider will be shown.
:::

------------------------------------------------------------------------

::: {#property-descriptions .classref-descriptions-group .section}
## Property Descriptions

:ref:\`ControlState\<enum_EditorSpinSlider_ControlState\>\`
**control_state** = `0`{.docutils .literal}
:ref:\`🔗\<class_EditorSpinSlider_property_control_state\>\`

- \|void\| **set_control_state**(value:
  :ref:\`ControlState\<enum_EditorSpinSlider_ControlState\>\`)
- :ref:\`ControlState\<enum_EditorSpinSlider_ControlState\>\`
  **get_control_state**()

The state in which the control used to manipulate the value will be.

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **editing_integer** = `false`{.docutils
.literal} :ref:\`🔗\<class_EditorSpinSlider_property_editing_integer\>\`

- \|void\| **set_editing_integer**(value: :ref:\`bool\<class_bool\>\`)
- :ref:\`bool\<class_bool\>\` **is_editing_integer**()

If `true`{.docutils .literal}, the **EditorSpinSlider** is considered to
be editing an integer value. If `false`{.docutils .literal}, the
**EditorSpinSlider** is considered to be editing a floating-point value.
This is used to determine whether a slider should be drawn by default.
The slider is only drawn for floats; integers use up-down arrows similar
to :ref:\`SpinBox\<class_SpinBox\>\` instead, unless
:ref:\`control_state\<class_EditorSpinSlider_property_control_state\>\`
is set to
:ref:\`CONTROL_STATE_PREFER_SLIDER\<class_EditorSpinSlider_constant_CONTROL_STATE_PREFER_SLIDER\>\`.
It will also use
:ref:\`EditorSettings.interface/inspector/integer_drag_speed\<class_EditorSettings_property_interface/inspector/integer_drag_speed\>\`
instead of
:ref:\`EditorSettings.interface/inspector/float_drag_speed\<class_EditorSettings_property_interface/inspector/float_drag_speed\>\`
if the slider is available.

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **flat** = `false`{.docutils .literal}
:ref:\`🔗\<class_EditorSpinSlider_property_flat\>\`

- \|void\| **set_flat**(value: :ref:\`bool\<class_bool\>\`)
- :ref:\`bool\<class_bool\>\` **is_flat**()

If `true`{.docutils .literal}, the slider will not draw background.

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **hide_slider** = `false`{.docutils
.literal} :ref:\`🔗\<class_EditorSpinSlider_property_hide_slider\>\`

- \|void\| **set_hide_slider**(value: :ref:\`bool\<class_bool\>\`)
- :ref:\`bool\<class_bool\>\` **is_hiding_slider**()

**Deprecated:** Use
:ref:\`control_state\<class_EditorSpinSlider_property_control_state\>\`
instead.

If `true`{.docutils .literal}, the slider and up/down arrows are hidden.

------------------------------------------------------------------------

:ref:\`String\<class_String\>\` **label** = `""`{.docutils .literal}
:ref:\`🔗\<class_EditorSpinSlider_property_label\>\`

- \|void\| **set_label**(value: :ref:\`String\<class_String\>\`)
- :ref:\`String\<class_String\>\` **get_label**()

The text that displays to the left of the value.

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **read_only** = `false`{.docutils .literal}
:ref:\`🔗\<class_EditorSpinSlider_property_read_only\>\`

- \|void\| **set_read_only**(value: :ref:\`bool\<class_bool\>\`)
- :ref:\`bool\<class_bool\>\` **is_read_only**()

If `true`{.docutils .literal}, the slider can\'t be interacted with.

------------------------------------------------------------------------

:ref:\`String\<class_String\>\` **suffix** = `""`{.docutils .literal}
:ref:\`🔗\<class_EditorSpinSlider_property_suffix\>\`

- \|void\| **set_suffix**(value: :ref:\`String\<class_String\>\`)
- :ref:\`String\<class_String\>\` **get_suffix**()

The suffix to display after the value (in a faded color). This should
generally be a plural word. You may have to use an abbreviation if the
suffix is too long to be displayed.
:::

------------------------------------------------------------------------

::: {#theme-property-descriptions .classref-descriptions-group .section}
## Theme Property Descriptions

:ref:\`Texture2D\<class_Texture2D\>\` **updown**
:ref:\`🔗\<class_EditorSpinSlider_theme_icon_updown\>\`

Single texture representing both the up and down buttons.

------------------------------------------------------------------------

:ref:\`Texture2D\<class_Texture2D\>\` **updown_disabled**
:ref:\`🔗\<class_EditorSpinSlider_theme_icon_updown_disabled\>\`

Single texture representing both the up and down buttons, when the
control is readonly or disabled.
:::
::::::::::
:::::::::::
