::::::: document
  ------------- ------
  github_url:   hide
  ------------- ------

:::::: {#mobilevrinterface .section}
[]{#class-mobilevrinterface}

# MobileVRInterface

**Inherits:** :ref:\`XRInterface\<class_XRInterface\>\` **\<**
:ref:\`RefCounted\<class_RefCounted\>\` **\<**
:ref:\`Object\<class_Object\>\`

Generic mobile VR implementation.

::: {#description .classref-introduction-group .section}
## Description

This is a generic mobile VR implementation where you need to provide
details about the phone and HMD used. It does not rely on any existing
framework. This is the most basic interface we have. For the best
effect, you need a mobile phone with a gyroscope and accelerometer.

Note that even though there is no positional tracking, the camera will
assume the headset is at a height of 1.85 meters. You can change this by
setting
:ref:\`eye_height\<class_MobileVRInterface_property_eye_height\>\`.

You can initialize this interface as follows:

``` literal-block

var interface = XRServer.find_interface("Native mobile")
if interface and interface.initialize():
    get_viewport().use_xr = true
```

**Note:** For Android,
:ref:\`ProjectSettings.input_devices/sensors/enable_accelerometer\<class_ProjectSettings_property_input_devices/sensors/enable_accelerometer\>\`,
:ref:\`ProjectSettings.input_devices/sensors/enable_gravity\<class_ProjectSettings_property_input_devices/sensors/enable_gravity\>\`,
:ref:\`ProjectSettings.input_devices/sensors/enable_gyroscope\<class_ProjectSettings_property_input_devices/sensors/enable_gyroscope\>\`
and
:ref:\`ProjectSettings.input_devices/sensors/enable_magnetometer\<class_ProjectSettings_property_input_devices/sensors/enable_magnetometer\>\`
must be enabled.
:::

::: {#properties .classref-reftable-group .section}
## Properties

  -------------------------------------------------------- ------------------------------------------------------------------------------ ----------------------------------------------------------------------------------------------------------
  :ref:\`float\<class_float\>\`                            :ref:\`display_to_lens\<class_MobileVRInterface_property_display_to_lens\>\`   `4.0`{.docutils .literal}
  :ref:\`float\<class_float\>\`                            :ref:\`display_width\<class_MobileVRInterface_property_display_width\>\`       `14.5`{.docutils .literal}
  :ref:\`float\<class_float\>\`                            :ref:\`eye_height\<class_MobileVRInterface_property_eye_height\>\`             `1.85`{.docutils .literal}
  :ref:\`float\<class_float\>\`                            :ref:\`iod\<class_MobileVRInterface_property_iod\>\`                           `6.0`{.docutils .literal}
  :ref:\`float\<class_float\>\`                            :ref:\`k1\<class_MobileVRInterface_property_k1\>\`                             `0.215`{.docutils .literal}
  :ref:\`float\<class_float\>\`                            :ref:\`k2\<class_MobileVRInterface_property_k2\>\`                             `0.215`{.docutils .literal}
  :ref:\`Rect2\<class_Rect2\>\`                            :ref:\`offset_rect\<class_MobileVRInterface_property_offset_rect\>\`           `Rect2(0, 0, 1, 1)`{.docutils .literal}
  :ref:\`float\<class_float\>\`                            :ref:\`oversample\<class_MobileVRInterface_property_oversample\>\`             `1.5`{.docutils .literal}
  :ref:\`float\<class_float\>\`                            :ref:\`vrs_min_radius\<class_MobileVRInterface_property_vrs_min_radius\>\`     `20.0`{.docutils .literal}
  :ref:\`float\<class_float\>\`                            :ref:\`vrs_strength\<class_MobileVRInterface_property_vrs_strength\>\`         `1.0`{.docutils .literal}
  :ref:\`PlayAreaMode\<enum_XRInterface_PlayAreaMode\>\`   xr_play_area_mode                                                              `1`{.docutils .literal} (overrides :ref:\`XRInterface\<class_XRInterface_property_xr_play_area_mode\>\`)
  -------------------------------------------------------- ------------------------------------------------------------------------------ ----------------------------------------------------------------------------------------------------------
:::

------------------------------------------------------------------------

::: {#property-descriptions .classref-descriptions-group .section}
## Property Descriptions

:ref:\`float\<class_float\>\` **display_to_lens** = `4.0`{.docutils
.literal}
:ref:\`🔗\<class_MobileVRInterface_property_display_to_lens\>\`

- \|void\| **set_display_to_lens**(value: :ref:\`float\<class_float\>\`)
- :ref:\`float\<class_float\>\` **get_display_to_lens**()

The distance between the display and the lenses inside of the device in
centimeters.

------------------------------------------------------------------------

:ref:\`float\<class_float\>\` **display_width** = `14.5`{.docutils
.literal} :ref:\`🔗\<class_MobileVRInterface_property_display_width\>\`

- \|void\| **set_display_width**(value: :ref:\`float\<class_float\>\`)
- :ref:\`float\<class_float\>\` **get_display_width**()

The width of the display in centimeters.

------------------------------------------------------------------------

:ref:\`float\<class_float\>\` **eye_height** = `1.85`{.docutils
.literal} :ref:\`🔗\<class_MobileVRInterface_property_eye_height\>\`

- \|void\| **set_eye_height**(value: :ref:\`float\<class_float\>\`)
- :ref:\`float\<class_float\>\` **get_eye_height**()

The height at which the camera is placed in relation to the ground (i.e.
:ref:\`XROrigin3D\<class_XROrigin3D\>\` node).

------------------------------------------------------------------------

:ref:\`float\<class_float\>\` **iod** = `6.0`{.docutils .literal}
:ref:\`🔗\<class_MobileVRInterface_property_iod\>\`

- \|void\| **set_iod**(value: :ref:\`float\<class_float\>\`)
- :ref:\`float\<class_float\>\` **get_iod**()

The interocular distance, also known as the interpupillary distance. The
distance between the pupils of the left and right eye.

------------------------------------------------------------------------

:ref:\`float\<class_float\>\` **k1** = `0.215`{.docutils .literal}
:ref:\`🔗\<class_MobileVRInterface_property_k1\>\`

- \|void\| **set_k1**(value: :ref:\`float\<class_float\>\`)
- :ref:\`float\<class_float\>\` **get_k1**()

The k1 lens factor is one of the two constants that define the strength
of the lens used and directly influences the lens distortion effect.

------------------------------------------------------------------------

:ref:\`float\<class_float\>\` **k2** = `0.215`{.docutils .literal}
:ref:\`🔗\<class_MobileVRInterface_property_k2\>\`

- \|void\| **set_k2**(value: :ref:\`float\<class_float\>\`)
- :ref:\`float\<class_float\>\` **get_k2**()

The k2 lens factor, see k1.

------------------------------------------------------------------------

:ref:\`Rect2\<class_Rect2\>\` **offset_rect** =
`Rect2(0, 0, 1, 1)`{.docutils .literal}
:ref:\`🔗\<class_MobileVRInterface_property_offset_rect\>\`

- \|void\| **set_offset_rect**(value: :ref:\`Rect2\<class_Rect2\>\`)
- :ref:\`Rect2\<class_Rect2\>\` **get_offset_rect**()

Set the offset rect relative to the area being rendered. A length of 1
represents the whole rendering area on that axis.

------------------------------------------------------------------------

:ref:\`float\<class_float\>\` **oversample** = `1.5`{.docutils .literal}
:ref:\`🔗\<class_MobileVRInterface_property_oversample\>\`

- \|void\| **set_oversample**(value: :ref:\`float\<class_float\>\`)
- :ref:\`float\<class_float\>\` **get_oversample**()

The oversample setting. Because of the lens distortion we have to render
our buffers at a higher resolution then the screen can natively handle.
A value between 1.5 and 2.0 often provides good results but at the cost
of performance.

------------------------------------------------------------------------

:ref:\`float\<class_float\>\` **vrs_min_radius** = `20.0`{.docutils
.literal} :ref:\`🔗\<class_MobileVRInterface_property_vrs_min_radius\>\`

- \|void\| **set_vrs_min_radius**(value: :ref:\`float\<class_float\>\`)
- :ref:\`float\<class_float\>\` **get_vrs_min_radius**()

The minimum radius around the focal point where full quality is
guaranteed if VRS is used as a percentage of screen size.

**Note:** Mobile and Forward+ renderers only. Requires
:ref:\`Viewport.vrs_mode\<class_Viewport_property_vrs_mode\>\` to be set
to :ref:\`Viewport.VRS_XR\<class_Viewport_constant_VRS_XR\>\`.

------------------------------------------------------------------------

:ref:\`float\<class_float\>\` **vrs_strength** = `1.0`{.docutils
.literal} :ref:\`🔗\<class_MobileVRInterface_property_vrs_strength\>\`

- \|void\| **set_vrs_strength**(value: :ref:\`float\<class_float\>\`)
- :ref:\`float\<class_float\>\` **get_vrs_strength**()

The strength used to calculate the VRS density map. The greater this
value, the more noticeable VRS is. This improves performance at the cost
of quality.

**Note:** Mobile and Forward+ renderers only. Requires
:ref:\`Viewport.vrs_mode\<class_Viewport_property_vrs_mode\>\` to be set
to :ref:\`Viewport.VRS_XR\<class_Viewport_constant_VRS_XR\>\`.
:::
::::::
:::::::
