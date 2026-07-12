::::::::: document
  ------------- ------
  github_url:   hide
  ------------- ------

:::::::: {#animationnodeoneshot .section}
[]{#class-animationnodeoneshot}

# AnimationNodeOneShot

**Inherits:** :ref:\`AnimationNodeSync\<class_AnimationNodeSync\>\`
**\<** :ref:\`AnimationNode\<class_AnimationNode\>\` **\<**
:ref:\`Resource\<class_Resource\>\` **\<**
:ref:\`RefCounted\<class_RefCounted\>\` **\<**
:ref:\`Object\<class_Object\>\`

Plays an animation once in an
:ref:\`AnimationNodeBlendTree\<class_AnimationNodeBlendTree\>\`.

::: {#description .classref-introduction-group .section}
## Description

A resource to add to an
:ref:\`AnimationNodeBlendTree\<class_AnimationNodeBlendTree\>\`. This
animation node will execute a sub-animation and return once it finishes.
Blend times for fading in and out can be customized, as well as filters.

After setting the request and changing the animation playback, the
one-shot node automatically clears the request on the next process frame
by setting its `request`{.docutils .literal} value to
:ref:\`ONE_SHOT_REQUEST_NONE\<class_AnimationNodeOneShot_constant_ONE_SHOT_REQUEST_NONE\>\`.
:::

::: {#tutorials .classref-introduction-group .section}
## Tutorials

- :doc:\`Using AnimationTree \<../tutorials/animation/animation_tree\>\`
- [Third Person Shooter (TPS)
  Demo](https://godotengine.org/asset-library/asset/2710){.reference
  .external}
:::

::: {#properties .classref-reftable-group .section}
## Properties

  ------------------------------------------------------- --------------------------------------------------------------------------------------------------- -----------------------------
  :ref:\`bool\<class_bool\>\`                             :ref:\`abort_on_reset\<class_AnimationNodeOneShot_property_abort_on_reset\>\`                       `false`{.docutils .literal}
  :ref:\`bool\<class_bool\>\`                             :ref:\`autorestart\<class_AnimationNodeOneShot_property_autorestart\>\`                             `false`{.docutils .literal}
  :ref:\`float\<class_float\>\`                           :ref:\`autorestart_delay\<class_AnimationNodeOneShot_property_autorestart_delay\>\`                 `1.0`{.docutils .literal}
  :ref:\`float\<class_float\>\`                           :ref:\`autorestart_random_delay\<class_AnimationNodeOneShot_property_autorestart_random_delay\>\`   `0.0`{.docutils .literal}
  :ref:\`bool\<class_bool\>\`                             :ref:\`break_loop_at_end\<class_AnimationNodeOneShot_property_break_loop_at_end\>\`                 `false`{.docutils .literal}
  :ref:\`Curve\<class_Curve\>\`                           :ref:\`fadein_curve\<class_AnimationNodeOneShot_property_fadein_curve\>\`                            
  :ref:\`float\<class_float\>\`                           :ref:\`fadein_time\<class_AnimationNodeOneShot_property_fadein_time\>\`                             `0.0`{.docutils .literal}
  :ref:\`Curve\<class_Curve\>\`                           :ref:\`fadeout_curve\<class_AnimationNodeOneShot_property_fadeout_curve\>\`                          
  :ref:\`float\<class_float\>\`                           :ref:\`fadeout_time\<class_AnimationNodeOneShot_property_fadeout_time\>\`                           `0.0`{.docutils .literal}
  :ref:\`MixMode\<enum_AnimationNodeOneShot_MixMode\>\`   :ref:\`mix_mode\<class_AnimationNodeOneShot_property_mix_mode\>\`                                   `0`{.docutils .literal}
  ------------------------------------------------------- --------------------------------------------------------------------------------------------------- -----------------------------
:::

------------------------------------------------------------------------

::: {#enumerations .classref-descriptions-group .section}
## Enumerations

enum **OneShotRequest**:
:ref:\`🔗\<enum_AnimationNodeOneShot_OneShotRequest\>\`

:ref:\`OneShotRequest\<enum_AnimationNodeOneShot_OneShotRequest\>\`
**ONE_SHOT_REQUEST_NONE** = `0`{.docutils .literal}

The default state of the request. Nothing is done.

:ref:\`OneShotRequest\<enum_AnimationNodeOneShot_OneShotRequest\>\`
**ONE_SHOT_REQUEST_FIRE** = `1`{.docutils .literal}

The request to play the animation connected to \"shot\" port.

:ref:\`OneShotRequest\<enum_AnimationNodeOneShot_OneShotRequest\>\`
**ONE_SHOT_REQUEST_ABORT** = `2`{.docutils .literal}

The request to stop the animation connected to \"shot\" port.

:ref:\`OneShotRequest\<enum_AnimationNodeOneShot_OneShotRequest\>\`
**ONE_SHOT_REQUEST_FADE_OUT** = `3`{.docutils .literal}

The request to fade out the animation connected to \"shot\" port.

------------------------------------------------------------------------

enum **MixMode**: :ref:\`🔗\<enum_AnimationNodeOneShot_MixMode\>\`

:ref:\`MixMode\<enum_AnimationNodeOneShot_MixMode\>\` **MIX_MODE_BLEND**
= `0`{.docutils .literal}

Blends two animations. See also
:ref:\`AnimationNodeBlend2\<class_AnimationNodeBlend2\>\`.

:ref:\`MixMode\<enum_AnimationNodeOneShot_MixMode\>\` **MIX_MODE_ADD** =
`1`{.docutils .literal}

Blends two animations additively. See also
:ref:\`AnimationNodeAdd2\<class_AnimationNodeAdd2\>\`.
:::

------------------------------------------------------------------------

::: {#property-descriptions .classref-descriptions-group .section}
## Property Descriptions

:ref:\`bool\<class_bool\>\` **abort_on_reset** = `false`{.docutils
.literal}
:ref:\`🔗\<class_AnimationNodeOneShot_property_abort_on_reset\>\`

- \|void\| **set_abort_on_reset**(value: :ref:\`bool\<class_bool\>\`)
- :ref:\`bool\<class_bool\>\` **is_aborted_on_reset**()

If `true`{.docutils .literal}, the sub-animation will abort if resumed
with a reset after a prior interruption.

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **autorestart** = `false`{.docutils
.literal} :ref:\`🔗\<class_AnimationNodeOneShot_property_autorestart\>\`

- \|void\| **set_autorestart**(value: :ref:\`bool\<class_bool\>\`)
- :ref:\`bool\<class_bool\>\` **has_autorestart**()

If `true`{.docutils .literal}, the sub-animation will restart
automatically after finishing.

In other words, to start auto restarting, the animation must be played
once with the
:ref:\`ONE_SHOT_REQUEST_FIRE\<class_AnimationNodeOneShot_constant_ONE_SHOT_REQUEST_FIRE\>\`
request. The
:ref:\`ONE_SHOT_REQUEST_ABORT\<class_AnimationNodeOneShot_constant_ONE_SHOT_REQUEST_ABORT\>\`
request stops the auto restarting, but it does not disable the
:ref:\`autorestart\<class_AnimationNodeOneShot_property_autorestart\>\`
itself. So, the
:ref:\`ONE_SHOT_REQUEST_FIRE\<class_AnimationNodeOneShot_constant_ONE_SHOT_REQUEST_FIRE\>\`
request will start auto restarting again.

------------------------------------------------------------------------

:ref:\`float\<class_float\>\` **autorestart_delay** = `1.0`{.docutils
.literal}
:ref:\`🔗\<class_AnimationNodeOneShot_property_autorestart_delay\>\`

- \|void\| **set_autorestart_delay**(value:
  :ref:\`float\<class_float\>\`)
- :ref:\`float\<class_float\>\` **get_autorestart_delay**()

The delay after which the automatic restart is triggered, in seconds.

------------------------------------------------------------------------

:ref:\`float\<class_float\>\` **autorestart_random_delay** =
`0.0`{.docutils .literal}
:ref:\`🔗\<class_AnimationNodeOneShot_property_autorestart_random_delay\>\`

- \|void\| **set_autorestart_random_delay**(value:
  :ref:\`float\<class_float\>\`)
- :ref:\`float\<class_float\>\` **get_autorestart_random_delay**()

If
:ref:\`autorestart\<class_AnimationNodeOneShot_property_autorestart\>\`
is `true`{.docutils .literal}, a random additional delay (in seconds)
between 0 and this value will be added to
:ref:\`autorestart_delay\<class_AnimationNodeOneShot_property_autorestart_delay\>\`.

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **break_loop_at_end** = `false`{.docutils
.literal}
:ref:\`🔗\<class_AnimationNodeOneShot_property_break_loop_at_end\>\`

- \|void\| **set_break_loop_at_end**(value: :ref:\`bool\<class_bool\>\`)
- :ref:\`bool\<class_bool\>\` **is_loop_broken_at_end**()

If `true`{.docutils .literal}, breaks the loop at the end of the loop
cycle for transition, even if the animation is looping.

------------------------------------------------------------------------

:ref:\`Curve\<class_Curve\>\` **fadein_curve**
:ref:\`🔗\<class_AnimationNodeOneShot_property_fadein_curve\>\`

- \|void\| **set_fadein_curve**(value: :ref:\`Curve\<class_Curve\>\`)
- :ref:\`Curve\<class_Curve\>\` **get_fadein_curve**()

Determines how cross-fading between animations is eased. If empty, the
transition will be linear. Should be a unit
:ref:\`Curve\<class_Curve\>\`.

------------------------------------------------------------------------

:ref:\`float\<class_float\>\` **fadein_time** = `0.0`{.docutils
.literal} :ref:\`🔗\<class_AnimationNodeOneShot_property_fadein_time\>\`

- \|void\| **set_fadein_time**(value: :ref:\`float\<class_float\>\`)
- :ref:\`float\<class_float\>\` **get_fadein_time**()

The fade-in duration. For example, setting this to `1.0`{.docutils
.literal} for a 5 second length animation will produce a cross-fade that
starts at 0 second and ends at 1 second during the animation.

**Note:** **AnimationNodeOneShot** transitions the current state after
the fading has finished.

------------------------------------------------------------------------

:ref:\`Curve\<class_Curve\>\` **fadeout_curve**
:ref:\`🔗\<class_AnimationNodeOneShot_property_fadeout_curve\>\`

- \|void\| **set_fadeout_curve**(value: :ref:\`Curve\<class_Curve\>\`)
- :ref:\`Curve\<class_Curve\>\` **get_fadeout_curve**()

Determines how cross-fading between animations is eased. If empty, the
transition will be linear. Should be a unit
:ref:\`Curve\<class_Curve\>\`.

------------------------------------------------------------------------

:ref:\`float\<class_float\>\` **fadeout_time** = `0.0`{.docutils
.literal}
:ref:\`🔗\<class_AnimationNodeOneShot_property_fadeout_time\>\`

- \|void\| **set_fadeout_time**(value: :ref:\`float\<class_float\>\`)
- :ref:\`float\<class_float\>\` **get_fadeout_time**()

The fade-out duration. For example, setting this to `1.0`{.docutils
.literal} for a 5 second length animation will produce a cross-fade that
starts at 4 second and ends at 5 second during the animation.

**Note:** **AnimationNodeOneShot** transitions the current state after
the fading has finished.

------------------------------------------------------------------------

:ref:\`MixMode\<enum_AnimationNodeOneShot_MixMode\>\` **mix_mode** =
`0`{.docutils .literal}
:ref:\`🔗\<class_AnimationNodeOneShot_property_mix_mode\>\`

- \|void\| **set_mix_mode**(value:
  :ref:\`MixMode\<enum_AnimationNodeOneShot_MixMode\>\`)
- :ref:\`MixMode\<enum_AnimationNodeOneShot_MixMode\>\`
  **get_mix_mode**()

The blend type.
:::
::::::::
:::::::::
