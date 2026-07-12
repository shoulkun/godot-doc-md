:::::::: document
  ------------- ------
  github_url:   hide
  ------------- ------

::::::: {#inputeventmousemotion .section}
[]{#class-inputeventmousemotion}

# InputEventMouseMotion

**Inherits:** :ref:\`InputEventMouse\<class_InputEventMouse\>\` **\<**
:ref:\`InputEventWithModifiers\<class_InputEventWithModifiers\>\` **\<**
:ref:\`InputEventFromWindow\<class_InputEventFromWindow\>\` **\<**
:ref:\`InputEvent\<class_InputEvent\>\` **\<**
:ref:\`Resource\<class_Resource\>\` **\<**
:ref:\`RefCounted\<class_RefCounted\>\` **\<**
:ref:\`Object\<class_Object\>\`

Represents a mouse or a pen movement.

::: {#description .classref-introduction-group .section}
## Description

Stores information about a mouse or a pen motion. This includes relative
position, absolute position, and velocity. See
:ref:\`Node._input()\<class_Node_private_method__input\>\`.

**Note:** By default, this event is only emitted once per frame rendered
at most. If you need more precise input reporting, set
:ref:\`Input.use_accumulated_input\<class_Input_property_use_accumulated_input\>\`
to `false`{.docutils .literal} to make events emitted as often as
possible. If you use InputEventMouseMotion to draw lines, consider using
:ref:\`Geometry2D.bresenham_line()\<class_Geometry2D_method_bresenham_line\>\`
as well to avoid visible gaps in lines if the user is moving the mouse
quickly.

**Note:** This event may be emitted even when the mouse hasn\'t moved,
either by the operating system or by Godot itself. If you really need to
know if the mouse has moved (e.g. to suppress displaying a tooltip), you
should check that `relative.is_zero_approx()`{.docutils .literal} is
`false`{.docutils .literal}.
:::

::: {#tutorials .classref-introduction-group .section}
## Tutorials

- :doc:\`Using InputEvent \<../tutorials/inputs/inputevent\>\`
- :doc:\`Mouse and input coordinates
  \<../tutorials/inputs/mouse_and_input_coordinates\>\`
- [3D Voxel
  Demo](https://godotengine.org/asset-library/asset/2755){.reference
  .external}
:::

::: {#properties .classref-reftable-group .section}
## Properties

  ----------------------------------- ---------------------------------------------------------------------------------- -------------------------------------
  :ref:\`bool\<class_bool\>\`         :ref:\`pen_inverted\<class_InputEventMouseMotion_property_pen_inverted\>\`         `false`{.docutils .literal}
  :ref:\`float\<class_float\>\`       :ref:\`pressure\<class_InputEventMouseMotion_property_pressure\>\`                 `0.0`{.docutils .literal}
  :ref:\`Vector2\<class_Vector2\>\`   :ref:\`relative\<class_InputEventMouseMotion_property_relative\>\`                 `Vector2(0, 0)`{.docutils .literal}
  :ref:\`Vector2\<class_Vector2\>\`   :ref:\`screen_relative\<class_InputEventMouseMotion_property_screen_relative\>\`   `Vector2(0, 0)`{.docutils .literal}
  :ref:\`Vector2\<class_Vector2\>\`   :ref:\`screen_velocity\<class_InputEventMouseMotion_property_screen_velocity\>\`   `Vector2(0, 0)`{.docutils .literal}
  :ref:\`Vector2\<class_Vector2\>\`   :ref:\`tilt\<class_InputEventMouseMotion_property_tilt\>\`                         `Vector2(0, 0)`{.docutils .literal}
  :ref:\`Vector2\<class_Vector2\>\`   :ref:\`velocity\<class_InputEventMouseMotion_property_velocity\>\`                 `Vector2(0, 0)`{.docutils .literal}
  ----------------------------------- ---------------------------------------------------------------------------------- -------------------------------------
:::

------------------------------------------------------------------------

::: {#property-descriptions .classref-descriptions-group .section}
## Property Descriptions

:ref:\`bool\<class_bool\>\` **pen_inverted** = `false`{.docutils
.literal}
:ref:\`🔗\<class_InputEventMouseMotion_property_pen_inverted\>\`

- \|void\| **set_pen_inverted**(value: :ref:\`bool\<class_bool\>\`)
- :ref:\`bool\<class_bool\>\` **get_pen_inverted**()

Returns `true`{.docutils .literal} when using the eraser end of a stylus
pen.

**Note:** This property is implemented on Linux, macOS and Windows.

------------------------------------------------------------------------

:ref:\`float\<class_float\>\` **pressure** = `0.0`{.docutils .literal}
:ref:\`🔗\<class_InputEventMouseMotion_property_pressure\>\`

- \|void\| **set_pressure**(value: :ref:\`float\<class_float\>\`)
- :ref:\`float\<class_float\>\` **get_pressure**()

Represents the pressure the user puts on the pen. Ranges from
`0.0`{.docutils .literal} to `1.0`{.docutils .literal}.

------------------------------------------------------------------------

:ref:\`Vector2\<class_Vector2\>\` **relative** =
`Vector2(0, 0)`{.docutils .literal}
:ref:\`🔗\<class_InputEventMouseMotion_property_relative\>\`

- \|void\| **set_relative**(value: :ref:\`Vector2\<class_Vector2\>\`)
- :ref:\`Vector2\<class_Vector2\>\` **get_relative**()

The mouse position relative to the previous position (position at the
last frame).

**Note:** Since **InputEventMouseMotion** may only be emitted when the
mouse moves, it is not possible to reliably detect when the mouse has
stopped moving by checking this property. A separate, short timer may be
necessary.

**Note:**
:ref:\`relative\<class_InputEventMouseMotion_property_relative\>\` is
automatically scaled according to the content scale factor, which is
defined by the project\'s stretch mode settings. This means mouse
sensitivity will appear different depending on resolution when using
:ref:\`relative\<class_InputEventMouseMotion_property_relative\>\` in a
script that handles mouse aiming with the
:ref:\`Input.MOUSE_MODE_CAPTURED\<class_Input_constant_MOUSE_MODE_CAPTURED\>\`
mouse mode. To avoid this, use
:ref:\`screen_relative\<class_InputEventMouseMotion_property_screen_relative\>\`
instead.

------------------------------------------------------------------------

:ref:\`Vector2\<class_Vector2\>\` **screen_relative** =
`Vector2(0, 0)`{.docutils .literal}
:ref:\`🔗\<class_InputEventMouseMotion_property_screen_relative\>\`

- \|void\| **set_screen_relative**(value:
  :ref:\`Vector2\<class_Vector2\>\`)
- :ref:\`Vector2\<class_Vector2\>\` **get_screen_relative**()

The unscaled mouse position relative to the previous position in the
coordinate system of the screen (position at the last frame).

**Note:** Since **InputEventMouseMotion** may only be emitted when the
mouse moves, it is not possible to reliably detect when the mouse has
stopped moving by checking this property. A separate, short timer may be
necessary.

**Note:** This coordinate is *not* scaled according to the content scale
factor or calls to
:ref:\`InputEvent.xformed_by()\<class_InputEvent_method_xformed_by\>\`.
This should be preferred over
:ref:\`relative\<class_InputEventMouseMotion_property_relative\>\` for
mouse aiming when using the
:ref:\`Input.MOUSE_MODE_CAPTURED\<class_Input_constant_MOUSE_MODE_CAPTURED\>\`
mouse mode, regardless of the project\'s stretch mode.

------------------------------------------------------------------------

:ref:\`Vector2\<class_Vector2\>\` **screen_velocity** =
`Vector2(0, 0)`{.docutils .literal}
:ref:\`🔗\<class_InputEventMouseMotion_property_screen_velocity\>\`

- \|void\| **set_screen_velocity**(value:
  :ref:\`Vector2\<class_Vector2\>\`)
- :ref:\`Vector2\<class_Vector2\>\` **get_screen_velocity**()

The unscaled mouse velocity in pixels per second in screen coordinates.
This velocity is *not* scaled according to the content scale factor or
calls to
:ref:\`InputEvent.xformed_by()\<class_InputEvent_method_xformed_by\>\`.

**Note:** Use
:ref:\`screen_relative\<class_InputEventMouseMotion_property_screen_relative\>\`
for mouse aiming using the
:ref:\`Input.MOUSE_MODE_CAPTURED\<class_Input_constant_MOUSE_MODE_CAPTURED\>\`
mouse mode.

------------------------------------------------------------------------

:ref:\`Vector2\<class_Vector2\>\` **tilt** = `Vector2(0, 0)`{.docutils
.literal} :ref:\`🔗\<class_InputEventMouseMotion_property_tilt\>\`

- \|void\| **set_tilt**(value: :ref:\`Vector2\<class_Vector2\>\`)
- :ref:\`Vector2\<class_Vector2\>\` **get_tilt**()

Represents the angles of tilt of the pen. Positive X-coordinate value
indicates a tilt to the right. Positive Y-coordinate value indicates a
tilt toward the user. Ranges from [`-1.0`{.docutils .literal}](.pre) to
`1.0`{.docutils .literal} for both axes.

------------------------------------------------------------------------

:ref:\`Vector2\<class_Vector2\>\` **velocity** =
`Vector2(0, 0)`{.docutils .literal}
:ref:\`🔗\<class_InputEventMouseMotion_property_velocity\>\`

- \|void\| **set_velocity**(value: :ref:\`Vector2\<class_Vector2\>\`)
- :ref:\`Vector2\<class_Vector2\>\` **get_velocity**()

The mouse velocity in pixels per second.

**Note:**
:ref:\`velocity\<class_InputEventMouseMotion_property_velocity\>\` is
automatically scaled according to the content scale factor, which is
defined by the project\'s stretch mode settings. That means mouse
sensitivity may appear different depending on resolution.

**Note:** Use
:ref:\`screen_relative\<class_InputEventMouseMotion_property_screen_relative\>\`
for mouse aiming using the
:ref:\`Input.MOUSE_MODE_CAPTURED\<class_Input_constant_MOUSE_MODE_CAPTURED\>\`
mouse mode.
:::
:::::::
::::::::
