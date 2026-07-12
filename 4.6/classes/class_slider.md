::::::::::: document
  ------------- ------
  github_url:   hide
  ------------- ------

:::::::::: {#slider .section}
[]{#class-slider}

# Slider

**Inherits:** :ref:\`Range\<class_Range\>\` **\<**
:ref:\`Control\<class_Control\>\` **\<**
:ref:\`CanvasItem\<class_CanvasItem\>\` **\<**
:ref:\`Node\<class_Node\>\` **\<** :ref:\`Object\<class_Object\>\`

**Inherited By:** :ref:\`HSlider\<class_HSlider\>\`,
:ref:\`VSlider\<class_VSlider\>\`

Abstract base class for sliders.

::: {#description .classref-introduction-group .section}
## Description

Abstract base class for sliders, used to adjust a value by moving a
grabber along a horizontal or vertical axis. Sliders are
:ref:\`Range\<class_Range\>\`-based controls.
:::

::: {#properties .classref-reftable-group .section}
## Properties

  --------------------------------------------------- --------------------------------------------------------------------- -------------------------------------------------------------------------------------------
  :ref:\`bool\<class_bool\>\`                         :ref:\`editable\<class_Slider_property_editable\>\`                   `true`{.docutils .literal}
  :ref:\`FocusMode\<enum_Control_FocusMode\>\`        focus_mode                                                            `2`{.docutils .literal} (overrides :ref:\`Control\<class_Control_property_focus_mode\>\`)
  :ref:\`bool\<class_bool\>\`                         :ref:\`scrollable\<class_Slider_property_scrollable\>\`               `true`{.docutils .literal}
  :ref:\`float\<class_float\>\`                       step                                                                  `1.0`{.docutils .literal} (overrides :ref:\`Range\<class_Range_property_step\>\`)
  :ref:\`int\<class_int\>\`                           :ref:\`tick_count\<class_Slider_property_tick_count\>\`               `0`{.docutils .literal}
  :ref:\`bool\<class_bool\>\`                         :ref:\`ticks_on_borders\<class_Slider_property_ticks_on_borders\>\`   `false`{.docutils .literal}
  :ref:\`TickPosition\<enum_Slider_TickPosition\>\`   :ref:\`ticks_position\<class_Slider_property_ticks_position\>\`       `0`{.docutils .literal}
  --------------------------------------------------- --------------------------------------------------------------------- -------------------------------------------------------------------------------------------
:::

::: {#theme-properties .classref-reftable-group .section}
## Theme Properties

  --------------------------------------- ------------------------------------------------------------------------------------ -------------------------
  :ref:\`int\<class_int\>\`               :ref:\`center_grabber\<class_Slider_theme_constant_center_grabber\>\`                `0`{.docutils .literal}
  :ref:\`int\<class_int\>\`               :ref:\`grabber_offset\<class_Slider_theme_constant_grabber_offset\>\`                `0`{.docutils .literal}
  :ref:\`int\<class_int\>\`               :ref:\`tick_offset\<class_Slider_theme_constant_tick_offset\>\`                      `0`{.docutils .literal}
  :ref:\`Texture2D\<class_Texture2D\>\`   :ref:\`grabber\<class_Slider_theme_icon_grabber\>\`                                   
  :ref:\`Texture2D\<class_Texture2D\>\`   :ref:\`grabber_disabled\<class_Slider_theme_icon_grabber_disabled\>\`                 
  :ref:\`Texture2D\<class_Texture2D\>\`   :ref:\`grabber_highlight\<class_Slider_theme_icon_grabber_highlight\>\`               
  :ref:\`Texture2D\<class_Texture2D\>\`   :ref:\`tick\<class_Slider_theme_icon_tick\>\`                                         
  :ref:\`StyleBox\<class_StyleBox\>\`     :ref:\`grabber_area\<class_Slider_theme_style_grabber_area\>\`                        
  :ref:\`StyleBox\<class_StyleBox\>\`     :ref:\`grabber_area_highlight\<class_Slider_theme_style_grabber_area_highlight\>\`    
  :ref:\`StyleBox\<class_StyleBox\>\`     :ref:\`slider\<class_Slider_theme_style_slider\>\`                                    
  --------------------------------------- ------------------------------------------------------------------------------------ -------------------------
:::

------------------------------------------------------------------------

::: {#signals .classref-descriptions-group .section}
## Signals

**drag_ended**(value_changed: :ref:\`bool\<class_bool\>\`)
:ref:\`🔗\<class_Slider_signal_drag_ended\>\`

Emitted when the grabber stops being dragged. If
`value_changed`{.docutils .literal} is `true`{.docutils .literal},
:ref:\`Range.value\<class_Range_property_value\>\` is different from the
value when the dragging was started.

------------------------------------------------------------------------

**drag_started**() :ref:\`🔗\<class_Slider_signal_drag_started\>\`

Emitted when the grabber starts being dragged. This is emitted before
the corresponding
:ref:\`Range.value_changed\<class_Range_signal_value_changed\>\` signal.
:::

------------------------------------------------------------------------

::: {#enumerations .classref-descriptions-group .section}
## Enumerations

enum **TickPosition**: :ref:\`🔗\<enum_Slider_TickPosition\>\`

:ref:\`TickPosition\<enum_Slider_TickPosition\>\`
**TICK_POSITION_BOTTOM_RIGHT** = `0`{.docutils .literal}

Places the ticks at the bottom of the :ref:\`HSlider\<class_HSlider\>\`,
or right of the :ref:\`VSlider\<class_VSlider\>\`.

:ref:\`TickPosition\<enum_Slider_TickPosition\>\`
**TICK_POSITION_TOP_LEFT** = `1`{.docutils .literal}

Places the ticks at the top of the :ref:\`HSlider\<class_HSlider\>\`, or
left of the :ref:\`VSlider\<class_VSlider\>\`.

:ref:\`TickPosition\<enum_Slider_TickPosition\>\` **TICK_POSITION_BOTH**
= `2`{.docutils .literal}

Places the ticks at the both sides of the slider.

:ref:\`TickPosition\<enum_Slider_TickPosition\>\`
**TICK_POSITION_CENTER** = `3`{.docutils .literal}

Places the ticks at the center of the slider.
:::

------------------------------------------------------------------------

::: {#property-descriptions .classref-descriptions-group .section}
## Property Descriptions

:ref:\`bool\<class_bool\>\` **editable** = `true`{.docutils .literal}
:ref:\`🔗\<class_Slider_property_editable\>\`

- \|void\| **set_editable**(value: :ref:\`bool\<class_bool\>\`)
- :ref:\`bool\<class_bool\>\` **is_editable**()

If `true`{.docutils .literal}, the slider can be interacted with. If
`false`{.docutils .literal}, the value can be changed only by code.

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **scrollable** = `true`{.docutils .literal}
:ref:\`🔗\<class_Slider_property_scrollable\>\`

- \|void\| **set_scrollable**(value: :ref:\`bool\<class_bool\>\`)
- :ref:\`bool\<class_bool\>\` **is_scrollable**()

If `true`{.docutils .literal}, the value can be changed using the mouse
wheel.

------------------------------------------------------------------------

:ref:\`int\<class_int\>\` **tick_count** = `0`{.docutils .literal}
:ref:\`🔗\<class_Slider_property_tick_count\>\`

- \|void\| **set_ticks**(value: :ref:\`int\<class_int\>\`)
- :ref:\`int\<class_int\>\` **get_ticks**()

Number of ticks displayed on the slider, including border ticks. Ticks
are uniformly-distributed value markers.

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **ticks_on_borders** = `false`{.docutils
.literal} :ref:\`🔗\<class_Slider_property_ticks_on_borders\>\`

- \|void\| **set_ticks_on_borders**(value: :ref:\`bool\<class_bool\>\`)
- :ref:\`bool\<class_bool\>\` **get_ticks_on_borders**()

If `true`{.docutils .literal}, the slider will display ticks for minimum
and maximum values.

------------------------------------------------------------------------

:ref:\`TickPosition\<enum_Slider_TickPosition\>\` **ticks_position** =
`0`{.docutils .literal}
:ref:\`🔗\<class_Slider_property_ticks_position\>\`

- \|void\| **set_ticks_position**(value:
  :ref:\`TickPosition\<enum_Slider_TickPosition\>\`)
- :ref:\`TickPosition\<enum_Slider_TickPosition\>\`
  **get_ticks_position**()

Sets the position of the ticks. See
:ref:\`TickPosition\<enum_Slider_TickPosition\>\` for details.
:::

------------------------------------------------------------------------

::: {#theme-property-descriptions .classref-descriptions-group .section}
## Theme Property Descriptions

:ref:\`int\<class_int\>\` **center_grabber** = `0`{.docutils .literal}
:ref:\`🔗\<class_Slider_theme_constant_center_grabber\>\`

Boolean constant. If `1`{.docutils .literal}, the grabber texture size
will be ignored and it will fit within slider\'s bounds based only on
its center position.

------------------------------------------------------------------------

:ref:\`int\<class_int\>\` **grabber_offset** = `0`{.docutils .literal}
:ref:\`🔗\<class_Slider_theme_constant_grabber_offset\>\`

Vertical or horizontal offset of the grabber.

------------------------------------------------------------------------

:ref:\`int\<class_int\>\` **tick_offset** = `0`{.docutils .literal}
:ref:\`🔗\<class_Slider_theme_constant_tick_offset\>\`

Vertical or horizontal offset of the ticks. The offset is reversed for
top or left ticks.

------------------------------------------------------------------------

:ref:\`Texture2D\<class_Texture2D\>\` **grabber**
:ref:\`🔗\<class_Slider_theme_icon_grabber\>\`

The texture for the grabber (the draggable element).

------------------------------------------------------------------------

:ref:\`Texture2D\<class_Texture2D\>\` **grabber_disabled**
:ref:\`🔗\<class_Slider_theme_icon_grabber_disabled\>\`

The texture for the grabber when it\'s disabled.

------------------------------------------------------------------------

:ref:\`Texture2D\<class_Texture2D\>\` **grabber_highlight**
:ref:\`🔗\<class_Slider_theme_icon_grabber_highlight\>\`

The texture for the grabber when it\'s focused.

------------------------------------------------------------------------

:ref:\`Texture2D\<class_Texture2D\>\` **tick**
:ref:\`🔗\<class_Slider_theme_icon_tick\>\`

The texture for the ticks, visible when
:ref:\`tick_count\<class_Slider_property_tick_count\>\` is greater than
0.

------------------------------------------------------------------------

:ref:\`StyleBox\<class_StyleBox\>\` **grabber_area**
:ref:\`🔗\<class_Slider_theme_style_grabber_area\>\`

The background of the area to the left or bottom of the grabber.

------------------------------------------------------------------------

:ref:\`StyleBox\<class_StyleBox\>\` **grabber_area_highlight**
:ref:\`🔗\<class_Slider_theme_style_grabber_area_highlight\>\`

The background of the area to the left or bottom of the grabber that
displays when it\'s being hovered or focused.

------------------------------------------------------------------------

:ref:\`StyleBox\<class_StyleBox\>\` **slider**
:ref:\`🔗\<class_Slider_theme_style_slider\>\`

The background for the whole slider. Affects the height or width of the
:ref:\`grabber_area\<class_Slider_theme_style_grabber_area\>\`.
:::
::::::::::
:::::::::::
