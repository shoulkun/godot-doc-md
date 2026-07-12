:::::::::: document
  ------------- ------
  github_url:   hide
  ------------- ------

::::::::: {#audiolistener3d .section}
[]{#class-audiolistener3d}

# AudioListener3D

**Inherits:** :ref:\`Node3D\<class_Node3D\>\` **\<**
:ref:\`Node\<class_Node\>\` **\<** :ref:\`Object\<class_Object\>\`

Overrides the location sounds are heard from.

::: {#description .classref-introduction-group .section}
## Description

Once added to the scene tree and enabled using
:ref:\`make_current()\<class_AudioListener3D_method_make_current\>\`,
this node will override the location sounds are heard from. This can be
used to listen from a location different from the
:ref:\`Camera3D\<class_Camera3D\>\`.
:::

::: {#properties .classref-reftable-group .section}
## Properties

  ------------------------------------------------------------------ ------------------------------------------------------------------------------ -------------------------
  :ref:\`DopplerTracking\<enum_AudioListener3D_DopplerTracking\>\`   :ref:\`doppler_tracking\<class_AudioListener3D_property_doppler_tracking\>\`   `0`{.docutils .literal}
  ------------------------------------------------------------------ ------------------------------------------------------------------------------ -------------------------
:::

::: {#methods .classref-reftable-group .section}
## Methods

  ------------------------------------------- ----------------------------------------------------------------------------------------------------
  \|void\|                                    :ref:\`clear_current\<class_AudioListener3D_method_clear_current\>\`()
  :ref:\`Transform3D\<class_Transform3D\>\`   :ref:\`get_listener_transform\<class_AudioListener3D_method_get_listener_transform\>\`() \|const\|
  :ref:\`bool\<class_bool\>\`                 :ref:\`is_current\<class_AudioListener3D_method_is_current\>\`() \|const\|
  \|void\|                                    :ref:\`make_current\<class_AudioListener3D_method_make_current\>\`()
  ------------------------------------------- ----------------------------------------------------------------------------------------------------
:::

------------------------------------------------------------------------

::: {#enumerations .classref-descriptions-group .section}
## Enumerations

enum **DopplerTracking**:
:ref:\`🔗\<enum_AudioListener3D_DopplerTracking\>\`

:ref:\`DopplerTracking\<enum_AudioListener3D_DopplerTracking\>\`
**DOPPLER_TRACKING_DISABLED** = `0`{.docutils .literal}

Disables [Doppler
effect](https://en.wikipedia.org/wiki/Doppler_effect){.reference
.external} simulation (default).

:ref:\`DopplerTracking\<enum_AudioListener3D_DopplerTracking\>\`
**DOPPLER_TRACKING_IDLE_STEP** = `1`{.docutils .literal}

Simulate [Doppler
effect](https://en.wikipedia.org/wiki/Doppler_effect){.reference
.external} by tracking positions of objects that are changed in
`_process`{.docutils .literal}. Changes in the relative velocity of this
listener compared to those objects affect how audio is perceived
(changing the audio\'s
:ref:\`AudioStreamPlayer3D.pitch_scale\<class_AudioStreamPlayer3D_property_pitch_scale\>\`).

:ref:\`DopplerTracking\<enum_AudioListener3D_DopplerTracking\>\`
**DOPPLER_TRACKING_PHYSICS_STEP** = `2`{.docutils .literal}

Simulate [Doppler
effect](https://en.wikipedia.org/wiki/Doppler_effect){.reference
.external} by tracking positions of objects that are changed in
`_physics_process`{.docutils .literal}. Changes in the relative velocity
of this listener compared to those objects affect how audio is perceived
(changing the audio\'s
:ref:\`AudioStreamPlayer3D.pitch_scale\<class_AudioStreamPlayer3D_property_pitch_scale\>\`).
:::

------------------------------------------------------------------------

::: {#property-descriptions .classref-descriptions-group .section}
## Property Descriptions

:ref:\`DopplerTracking\<enum_AudioListener3D_DopplerTracking\>\`
**doppler_tracking** = `0`{.docutils .literal}
:ref:\`🔗\<class_AudioListener3D_property_doppler_tracking\>\`

- \|void\| **set_doppler_tracking**(value:
  :ref:\`DopplerTracking\<enum_AudioListener3D_DopplerTracking\>\`)
- :ref:\`DopplerTracking\<enum_AudioListener3D_DopplerTracking\>\`
  **get_doppler_tracking**()

If not
:ref:\`DOPPLER_TRACKING_DISABLED\<class_AudioListener3D_constant_DOPPLER_TRACKING_DISABLED\>\`,
this listener will simulate the [Doppler
effect](https://en.wikipedia.org/wiki/Doppler_effect){.reference
.external} for objects changed in particular `_process`{.docutils
.literal} methods.

**Note:** The Doppler effect will only be heard on
:ref:\`AudioStreamPlayer3D\<class_AudioStreamPlayer3D\>\`s if
:ref:\`AudioStreamPlayer3D.doppler_tracking\<class_AudioStreamPlayer3D_property_doppler_tracking\>\`
is not set to
:ref:\`AudioStreamPlayer3D.DOPPLER_TRACKING_DISABLED\<class_AudioStreamPlayer3D_constant_DOPPLER_TRACKING_DISABLED\>\`.
:::

------------------------------------------------------------------------

::: {#method-descriptions .classref-descriptions-group .section}
## Method Descriptions

\|void\| **clear_current**()
:ref:\`🔗\<class_AudioListener3D_method_clear_current\>\`

Disables the listener to use the current camera\'s listener instead.

------------------------------------------------------------------------

:ref:\`Transform3D\<class_Transform3D\>\` **get_listener_transform**()
\|const\|
:ref:\`🔗\<class_AudioListener3D_method_get_listener_transform\>\`

Returns the listener\'s global orthonormalized
:ref:\`Transform3D\<class_Transform3D\>\`.

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **is_current**() \|const\|
:ref:\`🔗\<class_AudioListener3D_method_is_current\>\`

Returns `true`{.docutils .literal} if the listener was made current
using
:ref:\`make_current()\<class_AudioListener3D_method_make_current\>\`,
`false`{.docutils .literal} otherwise.

**Note:** There may be more than one AudioListener3D marked as
\"current\" in the scene tree, but only the one that was made current
last will be used.

------------------------------------------------------------------------

\|void\| **make_current**()
:ref:\`🔗\<class_AudioListener3D_method_make_current\>\`

Enables the listener. This will override the current camera\'s listener.
:::
:::::::::
::::::::::
