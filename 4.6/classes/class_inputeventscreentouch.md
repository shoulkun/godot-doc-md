:::::::: document
  ------------- ------
  github_url:   hide
  ------------- ------

::::::: {#inputeventscreentouch .section}
[]{#class-inputeventscreentouch}

# InputEventScreenTouch

**Inherits:**
:ref:\`InputEventFromWindow\<class_InputEventFromWindow\>\` **\<**
:ref:\`InputEvent\<class_InputEvent\>\` **\<**
:ref:\`Resource\<class_Resource\>\` **\<**
:ref:\`RefCounted\<class_RefCounted\>\` **\<**
:ref:\`Object\<class_Object\>\`

Represents a screen touch event.

::: {#description .classref-introduction-group .section}
## Description

Stores information about multi-touch press/release input events.
Supports touch press, touch release and
:ref:\`index\<class_InputEventScreenTouch_property_index\>\` for
multi-touch count and order.
:::

::: {#tutorials .classref-introduction-group .section}
## Tutorials

- :doc:\`Using InputEvent \<../tutorials/inputs/inputevent\>\`
:::

::: {#properties .classref-reftable-group .section}
## Properties

  ----------------------------------- ------------------------------------------------------------------------ -------------------------------------
  :ref:\`bool\<class_bool\>\`         :ref:\`canceled\<class_InputEventScreenTouch_property_canceled\>\`       `false`{.docutils .literal}
  :ref:\`bool\<class_bool\>\`         :ref:\`double_tap\<class_InputEventScreenTouch_property_double_tap\>\`   `false`{.docutils .literal}
  :ref:\`int\<class_int\>\`           :ref:\`index\<class_InputEventScreenTouch_property_index\>\`             `0`{.docutils .literal}
  :ref:\`Vector2\<class_Vector2\>\`   :ref:\`position\<class_InputEventScreenTouch_property_position\>\`       `Vector2(0, 0)`{.docutils .literal}
  :ref:\`bool\<class_bool\>\`         :ref:\`pressed\<class_InputEventScreenTouch_property_pressed\>\`         `false`{.docutils .literal}
  ----------------------------------- ------------------------------------------------------------------------ -------------------------------------
:::

------------------------------------------------------------------------

::: {#property-descriptions .classref-descriptions-group .section}
## Property Descriptions

:ref:\`bool\<class_bool\>\` **canceled** = `false`{.docutils .literal}
:ref:\`🔗\<class_InputEventScreenTouch_property_canceled\>\`

- \|void\| **set_canceled**(value: :ref:\`bool\<class_bool\>\`)
- :ref:\`bool\<class_bool\>\` **is_canceled**()

If `true`{.docutils .literal}, the touch event has been canceled.

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **double_tap** = `false`{.docutils .literal}
:ref:\`🔗\<class_InputEventScreenTouch_property_double_tap\>\`

- \|void\| **set_double_tap**(value: :ref:\`bool\<class_bool\>\`)
- :ref:\`bool\<class_bool\>\` **is_double_tap**()

If `true`{.docutils .literal}, the touch\'s state is a double tap.

------------------------------------------------------------------------

:ref:\`int\<class_int\>\` **index** = `0`{.docutils .literal}
:ref:\`🔗\<class_InputEventScreenTouch_property_index\>\`

- \|void\| **set_index**(value: :ref:\`int\<class_int\>\`)
- :ref:\`int\<class_int\>\` **get_index**()

The touch index in the case of a multi-touch event. One index = one
finger.

------------------------------------------------------------------------

:ref:\`Vector2\<class_Vector2\>\` **position** =
`Vector2(0, 0)`{.docutils .literal}
:ref:\`🔗\<class_InputEventScreenTouch_property_position\>\`

- \|void\| **set_position**(value: :ref:\`Vector2\<class_Vector2\>\`)
- :ref:\`Vector2\<class_Vector2\>\` **get_position**()

The touch position in the viewport the node is in, using the coordinate
system of this viewport.

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **pressed** = `false`{.docutils .literal}
:ref:\`🔗\<class_InputEventScreenTouch_property_pressed\>\`

- \|void\| **set_pressed**(value: :ref:\`bool\<class_bool\>\`)
- :ref:\`bool\<class_bool\>\` **is_pressed**()

If `true`{.docutils .literal}, the touch\'s state is pressed. If
`false`{.docutils .literal}, the touch\'s state is released.
:::
:::::::
::::::::
