::::::::::: document
  ------------- ------
  github_url:   hide
  ------------- ------

:::::::::: {#touchscreenbutton .section}
[]{#class-touchscreenbutton}

# TouchScreenButton

**Inherits:** :ref:\`Node2D\<class_Node2D\>\` **\<**
:ref:\`CanvasItem\<class_CanvasItem\>\` **\<**
:ref:\`Node\<class_Node\>\` **\<** :ref:\`Object\<class_Object\>\`

Button for touch screen devices for gameplay use.

::: {#description .classref-introduction-group .section}
## Description

TouchScreenButton allows you to create on-screen buttons for touch
devices. It\'s intended for gameplay use, such as a unit you have to
touch to move. Unlike :ref:\`Button\<class_Button\>\`, TouchScreenButton
supports multitouch out of the box. Several TouchScreenButtons can be
pressed at the same time with touch input.

This node inherits from :ref:\`Node2D\<class_Node2D\>\`. Unlike with
:ref:\`Control\<class_Control\>\` nodes, you cannot set anchors on it.
If you want to create menus or user interfaces, you may want to use
:ref:\`Button\<class_Button\>\` nodes instead. To make button nodes
react to touch events, you can enable
:ref:\`ProjectSettings.input_devices/pointing/emulate_mouse_from_touch\<class_ProjectSettings_property_input_devices/pointing/emulate_mouse_from_touch\>\`
in the Project Settings.

You can configure TouchScreenButton to be visible only on touch devices,
helping you develop your game both for desktop and mobile devices.
:::

::: {#properties .classref-reftable-group .section}
## Properties

  ------------------------------------------------------------------ ------------------------------------------------------------------------------ -----------------------------
  :ref:\`String\<class_String\>\`                                    :ref:\`action\<class_TouchScreenButton_property_action\>\`                     `""`{.docutils .literal}
  :ref:\`BitMap\<class_BitMap\>\`                                    :ref:\`bitmask\<class_TouchScreenButton_property_bitmask\>\`                    
  :ref:\`bool\<class_bool\>\`                                        :ref:\`passby_press\<class_TouchScreenButton_property_passby_press\>\`         `false`{.docutils .literal}
  :ref:\`Shape2D\<class_Shape2D\>\`                                  :ref:\`shape\<class_TouchScreenButton_property_shape\>\`                        
  :ref:\`bool\<class_bool\>\`                                        :ref:\`shape_centered\<class_TouchScreenButton_property_shape_centered\>\`     `true`{.docutils .literal}
  :ref:\`bool\<class_bool\>\`                                        :ref:\`shape_visible\<class_TouchScreenButton_property_shape_visible\>\`       `true`{.docutils .literal}
  :ref:\`Texture2D\<class_Texture2D\>\`                              :ref:\`texture_normal\<class_TouchScreenButton_property_texture_normal\>\`      
  :ref:\`Texture2D\<class_Texture2D\>\`                              :ref:\`texture_pressed\<class_TouchScreenButton_property_texture_pressed\>\`    
  :ref:\`VisibilityMode\<enum_TouchScreenButton_VisibilityMode\>\`   :ref:\`visibility_mode\<class_TouchScreenButton_property_visibility_mode\>\`   `0`{.docutils .literal}
  ------------------------------------------------------------------ ------------------------------------------------------------------------------ -----------------------------
:::

::: {#methods .classref-reftable-group .section}
## Methods

  ----------------------------- ------------------------------------------------------------------------------
  :ref:\`bool\<class_bool\>\`   :ref:\`is_pressed\<class_TouchScreenButton_method_is_pressed\>\`() \|const\|
  ----------------------------- ------------------------------------------------------------------------------
:::

------------------------------------------------------------------------

::: {#signals .classref-descriptions-group .section}
## Signals

**pressed**() :ref:\`🔗\<class_TouchScreenButton_signal_pressed\>\`

Emitted when the button is pressed (down).

------------------------------------------------------------------------

**released**() :ref:\`🔗\<class_TouchScreenButton_signal_released\>\`

Emitted when the button is released (up).
:::

------------------------------------------------------------------------

::: {#enumerations .classref-descriptions-group .section}
## Enumerations

enum **VisibilityMode**:
:ref:\`🔗\<enum_TouchScreenButton_VisibilityMode\>\`

:ref:\`VisibilityMode\<enum_TouchScreenButton_VisibilityMode\>\`
**VISIBILITY_ALWAYS** = `0`{.docutils .literal}

Always visible.

:ref:\`VisibilityMode\<enum_TouchScreenButton_VisibilityMode\>\`
**VISIBILITY_TOUCHSCREEN_ONLY** = `1`{.docutils .literal}

Visible on touch screens only.
:::

------------------------------------------------------------------------

::: {#property-descriptions .classref-descriptions-group .section}
## Property Descriptions

:ref:\`String\<class_String\>\` **action** = `""`{.docutils .literal}
:ref:\`🔗\<class_TouchScreenButton_property_action\>\`

- \|void\| **set_action**(value: :ref:\`String\<class_String\>\`)
- :ref:\`String\<class_String\>\` **get_action**()

The button\'s action. Actions can be handled with
:ref:\`InputEventAction\<class_InputEventAction\>\`.

------------------------------------------------------------------------

:ref:\`BitMap\<class_BitMap\>\` **bitmask**
:ref:\`🔗\<class_TouchScreenButton_property_bitmask\>\`

- \|void\| **set_bitmask**(value: :ref:\`BitMap\<class_BitMap\>\`)
- :ref:\`BitMap\<class_BitMap\>\` **get_bitmask**()

The button\'s bitmask.

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **passby_press** = `false`{.docutils
.literal} :ref:\`🔗\<class_TouchScreenButton_property_passby_press\>\`

- \|void\| **set_passby_press**(value: :ref:\`bool\<class_bool\>\`)
- :ref:\`bool\<class_bool\>\` **is_passby_press_enabled**()

If `true`{.docutils .literal}, the
:ref:\`pressed\<class_TouchScreenButton_signal_pressed\>\` and
:ref:\`released\<class_TouchScreenButton_signal_released\>\` signals are
emitted whenever a pressed finger goes in and out of the button, even if
the pressure started outside the active area of the button.

**Note:** This is a \"pass-by\" (not \"bypass\") press mode.

------------------------------------------------------------------------

:ref:\`Shape2D\<class_Shape2D\>\` **shape**
:ref:\`🔗\<class_TouchScreenButton_property_shape\>\`

- \|void\| **set_shape**(value: :ref:\`Shape2D\<class_Shape2D\>\`)
- :ref:\`Shape2D\<class_Shape2D\>\` **get_shape**()

The button\'s shape.

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **shape_centered** = `true`{.docutils
.literal} :ref:\`🔗\<class_TouchScreenButton_property_shape_centered\>\`

- \|void\| **set_shape_centered**(value: :ref:\`bool\<class_bool\>\`)
- :ref:\`bool\<class_bool\>\` **is_shape_centered**()

If `true`{.docutils .literal}, the button\'s shape is centered in the
provided texture. If no texture is used, this property has no effect.

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **shape_visible** = `true`{.docutils
.literal} :ref:\`🔗\<class_TouchScreenButton_property_shape_visible\>\`

- \|void\| **set_shape_visible**(value: :ref:\`bool\<class_bool\>\`)
- :ref:\`bool\<class_bool\>\` **is_shape_visible**()

If `true`{.docutils .literal}, the button\'s shape is visible in the
editor.

------------------------------------------------------------------------

:ref:\`Texture2D\<class_Texture2D\>\` **texture_normal**
:ref:\`🔗\<class_TouchScreenButton_property_texture_normal\>\`

- \|void\| **set_texture_normal**(value:
  :ref:\`Texture2D\<class_Texture2D\>\`)
- :ref:\`Texture2D\<class_Texture2D\>\` **get_texture_normal**()

The button\'s texture for the normal state.

------------------------------------------------------------------------

:ref:\`Texture2D\<class_Texture2D\>\` **texture_pressed**
:ref:\`🔗\<class_TouchScreenButton_property_texture_pressed\>\`

- \|void\| **set_texture_pressed**(value:
  :ref:\`Texture2D\<class_Texture2D\>\`)
- :ref:\`Texture2D\<class_Texture2D\>\` **get_texture_pressed**()

The button\'s texture for the pressed state.

------------------------------------------------------------------------

:ref:\`VisibilityMode\<enum_TouchScreenButton_VisibilityMode\>\`
**visibility_mode** = `0`{.docutils .literal}
:ref:\`🔗\<class_TouchScreenButton_property_visibility_mode\>\`

- \|void\| **set_visibility_mode**(value:
  :ref:\`VisibilityMode\<enum_TouchScreenButton_VisibilityMode\>\`)
- :ref:\`VisibilityMode\<enum_TouchScreenButton_VisibilityMode\>\`
  **get_visibility_mode**()

The button\'s visibility mode.
:::

------------------------------------------------------------------------

::: {#method-descriptions .classref-descriptions-group .section}
## Method Descriptions

:ref:\`bool\<class_bool\>\` **is_pressed**() \|const\|
:ref:\`🔗\<class_TouchScreenButton_method_is_pressed\>\`

Returns `true`{.docutils .literal} if this button is currently pressed.
:::
::::::::::
:::::::::::
