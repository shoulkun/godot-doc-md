::::::::: document
  ------------- ------
  github_url:   hide
  ------------- ------

:::::::: {#openxrframesynthesisextension .section}
[]{#class-openxrframesynthesisextension}

# OpenXRFrameSynthesisExtension

**Inherits:**
:ref:\`OpenXRExtensionWrapper\<class_OpenXRExtensionWrapper\>\` **\<**
:ref:\`Object\<class_Object\>\`

The OpenXR Frame synthesis extension allows for advanced reprojection at
low(er) framerates.

::: {#description .classref-introduction-group .section}
## Description

This class implements the [OpenXR Frame synthesis
extension](https://registry.khronos.org/OpenXR/specs/1.1/html/xrspec.html#XR_EXT_frame_synthesis){.reference
.external}. When enabled in the project settings and supported by the XR
runtime in use, frame synthesis uses advanced reprojection techniques to
inject additional frames so that your XR experience hits the full frame
rate of the device.
:::

::: {#properties .classref-reftable-group .section}
## Properties

  ----------------------------- ---------------------------------------------------------------------------------------------------- -----------------------------
  :ref:\`bool\<class_bool\>\`   :ref:\`enabled\<class_OpenXRFrameSynthesisExtension_property_enabled\>\`                             `false`{.docutils .literal}
  :ref:\`bool\<class_bool\>\`   :ref:\`relax_frame_interval\<class_OpenXRFrameSynthesisExtension_property_relax_frame_interval\>\`   `false`{.docutils .literal}
  ----------------------------- ---------------------------------------------------------------------------------------------------- -----------------------------
:::

::: {#methods .classref-reftable-group .section}
## Methods

  ----------------------------- ----------------------------------------------------------------------------------------------
  :ref:\`bool\<class_bool\>\`   :ref:\`is_available\<class_OpenXRFrameSynthesisExtension_method_is_available\>\`() \|const\|
  \|void\|                      :ref:\`skip_next_frame\<class_OpenXRFrameSynthesisExtension_method_skip_next_frame\>\`()
  ----------------------------- ----------------------------------------------------------------------------------------------
:::

------------------------------------------------------------------------

::: {#property-descriptions .classref-descriptions-group .section}
## Property Descriptions

:ref:\`bool\<class_bool\>\` **enabled** = `false`{.docutils .literal}
:ref:\`🔗\<class_OpenXRFrameSynthesisExtension_property_enabled\>\`

- \|void\| **set_enabled**(value: :ref:\`bool\<class_bool\>\`)
- :ref:\`bool\<class_bool\>\` **is_enabled**()

Enable frame synthesis. When `true`{.docutils .literal} motion vector
and depth data is provided to the XR runtime.

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **relax_frame_interval** = `false`{.docutils
.literal}
:ref:\`🔗\<class_OpenXRFrameSynthesisExtension_property_relax_frame_interval\>\`

- \|void\| **set_relax_frame_interval**(value:
  :ref:\`bool\<class_bool\>\`)
- :ref:\`bool\<class_bool\>\` **get_relax_frame_interval**()

If `true`{.docutils .literal} this informs the XR runtime we will be
providing frames at a greatly reduced rate. Enable this when you expect
your application to run at low framerates and wish to inject multiple
reprojected frames.
:::

------------------------------------------------------------------------

::: {#method-descriptions .classref-descriptions-group .section}
## Method Descriptions

:ref:\`bool\<class_bool\>\` **is_available**() \|const\|
:ref:\`🔗\<class_OpenXRFrameSynthesisExtension_method_is_available\>\`

Returns `true`{.docutils .literal} if frame synthesis is enabled in the
project settings and the current XR runtime supports frame synthesis.
The value returned will only be valid once OpenXR has been initialized.

------------------------------------------------------------------------

\|void\| **skip_next_frame**()
:ref:\`🔗\<class_OpenXRFrameSynthesisExtension_method_skip_next_frame\>\`

Queues the next frame to be skipped when supplying motion vector and
depth data. Call this after teleporting your player or a similar action
has moved the player to prevent incorrect reprojection results due to
this movement.
:::
::::::::
:::::::::
