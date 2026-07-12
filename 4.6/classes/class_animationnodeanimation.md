::::::::: document
  ------------- ------
  github_url:   hide
  ------------- ------

:::::::: {#animationnodeanimation .section}
[]{#class-animationnodeanimation}

# AnimationNodeAnimation

**Inherits:** :ref:\`AnimationRootNode\<class_AnimationRootNode\>\`
**\<** :ref:\`AnimationNode\<class_AnimationNode\>\` **\<**
:ref:\`Resource\<class_Resource\>\` **\<**
:ref:\`RefCounted\<class_RefCounted\>\` **\<**
:ref:\`Object\<class_Object\>\`

An input animation for an
:ref:\`AnimationNodeBlendTree\<class_AnimationNodeBlendTree\>\`.

::: {#description .classref-introduction-group .section}
## Description

A resource to add to an
:ref:\`AnimationNodeBlendTree\<class_AnimationNodeBlendTree\>\`. Only
has one output port using the
:ref:\`animation\<class_AnimationNodeAnimation_property_animation\>\`
property. Used as an input for
:ref:\`AnimationNode\<class_AnimationNode\>\`s that blend animations
together.
:::

::: {#tutorials .classref-introduction-group .section}
## Tutorials

- :doc:\`Using AnimationTree \<../tutorials/animation/animation_tree\>\`
- [3D Platformer
  Demo](https://godotengine.org/asset-library/asset/2748){.reference
  .external}
- [Third Person Shooter (TPS)
  Demo](https://godotengine.org/asset-library/asset/2710){.reference
  .external}
:::

::: {#properties .classref-reftable-group .section}
## Properties

  ----------------------------------------------------------- ------------------------------------------------------------------------------------------- -----------------------------
  :ref:\`bool\<class_bool\>\`                                 :ref:\`advance_on_start\<class_AnimationNodeAnimation_property_advance_on_start\>\`         `false`{.docutils .literal}
  :ref:\`StringName\<class_StringName\>\`                     :ref:\`animation\<class_AnimationNodeAnimation_property_animation\>\`                       `&""`{.docutils .literal}
  :ref:\`LoopMode\<enum_Animation_LoopMode\>\`                :ref:\`loop_mode\<class_AnimationNodeAnimation_property_loop_mode\>\`                        
  :ref:\`PlayMode\<enum_AnimationNodeAnimation_PlayMode\>\`   :ref:\`play_mode\<class_AnimationNodeAnimation_property_play_mode\>\`                       `0`{.docutils .literal}
  :ref:\`float\<class_float\>\`                               :ref:\`start_offset\<class_AnimationNodeAnimation_property_start_offset\>\`                  
  :ref:\`bool\<class_bool\>\`                                 :ref:\`stretch_time_scale\<class_AnimationNodeAnimation_property_stretch_time_scale\>\`      
  :ref:\`float\<class_float\>\`                               :ref:\`timeline_length\<class_AnimationNodeAnimation_property_timeline_length\>\`            
  :ref:\`bool\<class_bool\>\`                                 :ref:\`use_custom_timeline\<class_AnimationNodeAnimation_property_use_custom_timeline\>\`   `false`{.docutils .literal}
  ----------------------------------------------------------- ------------------------------------------------------------------------------------------- -----------------------------
:::

------------------------------------------------------------------------

::: {#enumerations .classref-descriptions-group .section}
## Enumerations

enum **PlayMode**: :ref:\`🔗\<enum_AnimationNodeAnimation_PlayMode\>\`

:ref:\`PlayMode\<enum_AnimationNodeAnimation_PlayMode\>\`
**PLAY_MODE_FORWARD** = `0`{.docutils .literal}

Plays animation in forward direction.

:ref:\`PlayMode\<enum_AnimationNodeAnimation_PlayMode\>\`
**PLAY_MODE_BACKWARD** = `1`{.docutils .literal}

Plays animation in backward direction.
:::

------------------------------------------------------------------------

::: {#property-descriptions .classref-descriptions-group .section}
## Property Descriptions

:ref:\`bool\<class_bool\>\` **advance_on_start** = `false`{.docutils
.literal}
:ref:\`🔗\<class_AnimationNodeAnimation_property_advance_on_start\>\`

- \|void\| **set_advance_on_start**(value: :ref:\`bool\<class_bool\>\`)
- :ref:\`bool\<class_bool\>\` **is_advance_on_start**()

If `true`{.docutils .literal}, on receiving a request to play an
animation from the start, the first frame is not drawn, but only
processed, and playback starts from the next frame.

See also the notes of
:ref:\`AnimationPlayer.play()\<class_AnimationPlayer_method_play\>\`.

------------------------------------------------------------------------

:ref:\`StringName\<class_StringName\>\` **animation** = `&""`{.docutils
.literal} :ref:\`🔗\<class_AnimationNodeAnimation_property_animation\>\`

- \|void\| **set_animation**(value:
  :ref:\`StringName\<class_StringName\>\`)
- :ref:\`StringName\<class_StringName\>\` **get_animation**()

Animation to use as an output. It is one of the animations provided by
:ref:\`AnimationTree.anim_player\<class_AnimationTree_property_anim_player\>\`.

------------------------------------------------------------------------

:ref:\`LoopMode\<enum_Animation_LoopMode\>\` **loop_mode**
:ref:\`🔗\<class_AnimationNodeAnimation_property_loop_mode\>\`

- \|void\| **set_loop_mode**(value:
  :ref:\`LoopMode\<enum_Animation_LoopMode\>\`)
- :ref:\`LoopMode\<enum_Animation_LoopMode\>\` **get_loop_mode**()

If
:ref:\`use_custom_timeline\<class_AnimationNodeAnimation_property_use_custom_timeline\>\`
is `true`{.docutils .literal}, override the loop settings of the
original :ref:\`Animation\<class_Animation\>\` resource with the value.

**Note:** If the
:ref:\`Animation.loop_mode\<class_Animation_property_loop_mode\>\`
isn\'t set to looping, the
:ref:\`Animation.track_set_interpolation_loop_wrap()\<class_Animation_method_track_set_interpolation_loop_wrap\>\`
option will not be respected. If you cannot get the expected behavior,
consider duplicating the :ref:\`Animation\<class_Animation\>\` resource
and changing the loop settings.

------------------------------------------------------------------------

:ref:\`PlayMode\<enum_AnimationNodeAnimation_PlayMode\>\` **play_mode**
= `0`{.docutils .literal}
:ref:\`🔗\<class_AnimationNodeAnimation_property_play_mode\>\`

- \|void\| **set_play_mode**(value:
  :ref:\`PlayMode\<enum_AnimationNodeAnimation_PlayMode\>\`)
- :ref:\`PlayMode\<enum_AnimationNodeAnimation_PlayMode\>\`
  **get_play_mode**()

Determines the playback direction of the animation.

------------------------------------------------------------------------

:ref:\`float\<class_float\>\` **start_offset**
:ref:\`🔗\<class_AnimationNodeAnimation_property_start_offset\>\`

- \|void\| **set_start_offset**(value: :ref:\`float\<class_float\>\`)
- :ref:\`float\<class_float\>\` **get_start_offset**()

If
:ref:\`use_custom_timeline\<class_AnimationNodeAnimation_property_use_custom_timeline\>\`
is `true`{.docutils .literal}, offset the start position of the
animation.

This is useful for adjusting which foot steps first in 3D walking
animations.

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **stretch_time_scale**
:ref:\`🔗\<class_AnimationNodeAnimation_property_stretch_time_scale\>\`

- \|void\| **set_stretch_time_scale**(value:
  :ref:\`bool\<class_bool\>\`)
- :ref:\`bool\<class_bool\>\` **is_stretching_time_scale**()

If `true`{.docutils .literal}, scales the time so that the length
specified in
:ref:\`timeline_length\<class_AnimationNodeAnimation_property_timeline_length\>\`
is one cycle.

This is useful for matching the periods of walking and running
animations.

If `false`{.docutils .literal}, the original animation length is
respected. If you set the loop to
:ref:\`loop_mode\<class_AnimationNodeAnimation_property_loop_mode\>\`,
the animation will loop in
:ref:\`timeline_length\<class_AnimationNodeAnimation_property_timeline_length\>\`.

------------------------------------------------------------------------

:ref:\`float\<class_float\>\` **timeline_length**
:ref:\`🔗\<class_AnimationNodeAnimation_property_timeline_length\>\`

- \|void\| **set_timeline_length**(value: :ref:\`float\<class_float\>\`)
- :ref:\`float\<class_float\>\` **get_timeline_length**()

The length of the custom timeline.

If
:ref:\`stretch_time_scale\<class_AnimationNodeAnimation_property_stretch_time_scale\>\`
is `true`{.docutils .literal}, scales the animation to this length.

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **use_custom_timeline** = `false`{.docutils
.literal}
:ref:\`🔗\<class_AnimationNodeAnimation_property_use_custom_timeline\>\`

- \|void\| **set_use_custom_timeline**(value:
  :ref:\`bool\<class_bool\>\`)
- :ref:\`bool\<class_bool\>\` **is_using_custom_timeline**()

If `true`{.docutils .literal},
:ref:\`AnimationNode\<class_AnimationNode\>\` provides an animation
based on the :ref:\`Animation\<class_Animation\>\` resource with some
parameters adjusted.
:::
::::::::
:::::::::
