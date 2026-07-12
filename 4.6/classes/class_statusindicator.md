::::::::: document
  ------------- ------
  github_url:   hide
  ------------- ------

:::::::: {#statusindicator .section}
[]{#class-statusindicator}

# StatusIndicator

**Inherits:** :ref:\`Node\<class_Node\>\` **\<**
:ref:\`Object\<class_Object\>\`

Application status indicator (aka notification area icon).

**Note:** Status indicator is implemented on macOS and Windows.

::: {#properties .classref-reftable-group .section}
## Properties

  --------------------------------------- ------------------------------------------------------------ --------------------------------------------
  :ref:\`Texture2D\<class_Texture2D\>\`   :ref:\`icon\<class_StatusIndicator_property_icon\>\`          
  :ref:\`NodePath\<class_NodePath\>\`     :ref:\`menu\<class_StatusIndicator_property_menu\>\`         [`NodePath("")`{.docutils .literal}](.pre)
  :ref:\`String\<class_String\>\`         :ref:\`tooltip\<class_StatusIndicator_property_tooltip\>\`   `""`{.docutils .literal}
  :ref:\`bool\<class_bool\>\`             :ref:\`visible\<class_StatusIndicator_property_visible\>\`   `true`{.docutils .literal}
  --------------------------------------- ------------------------------------------------------------ --------------------------------------------
:::

::: {#methods .classref-reftable-group .section}
## Methods

  ------------------------------- ------------------------------------------------------------------------
  :ref:\`Rect2\<class_Rect2\>\`   :ref:\`get_rect\<class_StatusIndicator_method_get_rect\>\`() \|const\|
  ------------------------------- ------------------------------------------------------------------------
:::

------------------------------------------------------------------------

::: {#signals .classref-descriptions-group .section}
## Signals

**pressed**(mouse_button: :ref:\`int\<class_int\>\`, mouse_position:
:ref:\`Vector2i\<class_Vector2i\>\`)
:ref:\`🔗\<class_StatusIndicator_signal_pressed\>\`

Emitted when the status indicator is pressed.
:::

------------------------------------------------------------------------

::: {#property-descriptions .classref-descriptions-group .section}
## Property Descriptions

:ref:\`Texture2D\<class_Texture2D\>\` **icon**
:ref:\`🔗\<class_StatusIndicator_property_icon\>\`

- \|void\| **set_icon**(value: :ref:\`Texture2D\<class_Texture2D\>\`)
- :ref:\`Texture2D\<class_Texture2D\>\` **get_icon**()

Status indicator icon.

------------------------------------------------------------------------

:ref:\`NodePath\<class_NodePath\>\` **menu** = [`NodePath("")`{.docutils
.literal}](.pre) :ref:\`🔗\<class_StatusIndicator_property_menu\>\`

- \|void\| **set_menu**(value: :ref:\`NodePath\<class_NodePath\>\`)
- :ref:\`NodePath\<class_NodePath\>\` **get_menu**()

Status indicator native popup menu. If this is set, the
:ref:\`pressed\<class_StatusIndicator_signal_pressed\>\` signal is not
emitted.

**Note:** Native popup is only supported if
:ref:\`NativeMenu\<class_NativeMenu\>\` supports
:ref:\`NativeMenu.FEATURE_POPUP_MENU\<class_NativeMenu_constant_FEATURE_POPUP_MENU\>\`
feature.

------------------------------------------------------------------------

:ref:\`String\<class_String\>\` **tooltip** = `""`{.docutils .literal}
:ref:\`🔗\<class_StatusIndicator_property_tooltip\>\`

- \|void\| **set_tooltip**(value: :ref:\`String\<class_String\>\`)
- :ref:\`String\<class_String\>\` **get_tooltip**()

Status indicator tooltip.

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **visible** = `true`{.docutils .literal}
:ref:\`🔗\<class_StatusIndicator_property_visible\>\`

- \|void\| **set_visible**(value: :ref:\`bool\<class_bool\>\`)
- :ref:\`bool\<class_bool\>\` **is_visible**()

If `true`{.docutils .literal}, the status indicator is visible.
:::

------------------------------------------------------------------------

::: {#method-descriptions .classref-descriptions-group .section}
## Method Descriptions

:ref:\`Rect2\<class_Rect2\>\` **get_rect**() \|const\|
:ref:\`🔗\<class_StatusIndicator_method_get_rect\>\`

Returns the status indicator rectangle in screen coordinates. If this
status indicator is not visible, returns an empty
:ref:\`Rect2\<class_Rect2\>\`.
:::
::::::::
:::::::::
