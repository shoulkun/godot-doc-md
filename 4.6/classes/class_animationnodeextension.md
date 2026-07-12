::::::: document
  ------------- ------
  github_url:   hide
  ------------- ------

:::::: {#animationnodeextension .section}
[]{#class-animationnodeextension}

# AnimationNodeExtension

**Experimental:** This class may be changed or removed in future
versions.

**Inherits:** :ref:\`AnimationNode\<class_AnimationNode\>\` **\<**
:ref:\`Resource\<class_Resource\>\` **\<**
:ref:\`RefCounted\<class_RefCounted\>\` **\<**
:ref:\`Object\<class_Object\>\`

Base class for extending
:ref:\`AnimationRootNode\<class_AnimationRootNode\>\`s from GDScript,
C#, or C++.

::: {#description .classref-introduction-group .section}
## Description

**AnimationNodeExtension** exposes the APIs of
:ref:\`AnimationRootNode\<class_AnimationRootNode\>\` to allow users to
extend it from GDScript, C#, or C++. This class is not meant to be used
directly, but to be extended by other classes. It is used to create
custom nodes for the :ref:\`AnimationTree\<class_AnimationTree\>\`
system.
:::

::: {#methods .classref-reftable-group .section}
## Methods

  --------------------------------------------------------- -----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------
  :ref:\`PackedFloat32Array\<class_PackedFloat32Array\>\`   :ref:\`_process_animation_node\<class_AnimationNodeExtension_private_method__process_animation_node\>\`(playback_info: :ref:\`PackedFloat64Array\<class_PackedFloat64Array\>\`, test_only: :ref:\`bool\<class_bool\>\`) \|virtual\| \|required\|
  :ref:\`float\<class_float\>\`                             :ref:\`get_remaining_time\<class_AnimationNodeExtension_method_get_remaining_time\>\`(node_info: :ref:\`PackedFloat32Array\<class_PackedFloat32Array\>\`, break_loop: :ref:\`bool\<class_bool\>\`) \|static\|
  :ref:\`bool\<class_bool\>\`                               :ref:\`is_looping\<class_AnimationNodeExtension_method_is_looping\>\`(node_info: :ref:\`PackedFloat32Array\<class_PackedFloat32Array\>\`) \|static\|
  --------------------------------------------------------- -----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------
:::

------------------------------------------------------------------------

::: {#method-descriptions .classref-descriptions-group .section}
## Method Descriptions

:ref:\`PackedFloat32Array\<class_PackedFloat32Array\>\`
**_process_animation_node**(playback_info:
:ref:\`PackedFloat64Array\<class_PackedFloat64Array\>\`, test_only:
:ref:\`bool\<class_bool\>\`) \|virtual\| \|required\|
:ref:\`🔗\<class_AnimationNodeExtension_private_method__process_animation_node\>\`

A version of the
:ref:\`AnimationNode._process()\<class_AnimationNode_private_method__process\>\`
method that is meant to be overridden by custom nodes. It returns a
:ref:\`PackedFloat32Array\<class_PackedFloat32Array\>\` with the
processed animation data.

The :ref:\`PackedFloat64Array\<class_PackedFloat64Array\>\` parameter
contains the playback information, containing the following values
encoded as floating point numbers (in order): playback time and delta,
start and end times, whether a seek was requested (encoded as a float
greater than `0`{.docutils .literal}), whether the seek request was
externally requested (encoded as a float greater than `0`{.docutils
.literal}), the current :ref:\`LoopedFlag\<enum_Animation_LoopedFlag\>\`
(encoded as a float), and the current blend weight.

The function must return a
:ref:\`PackedFloat32Array\<class_PackedFloat32Array\>\` of the node\'s
time info, containing the following values (in order): animation length,
time position, delta, :ref:\`LoopMode\<enum_Animation_LoopMode\>\`
(encoded as a float), whether the animation is about to end (encoded as
a float greater than `0`{.docutils .literal}) and whether the animation
is infinite (encoded as a float greater than `0`{.docutils .literal}).
All values must be included in the returned array.

------------------------------------------------------------------------

:ref:\`float\<class_float\>\` **get_remaining_time**(node_info:
:ref:\`PackedFloat32Array\<class_PackedFloat32Array\>\`, break_loop:
:ref:\`bool\<class_bool\>\`) \|static\|
:ref:\`🔗\<class_AnimationNodeExtension_method_get_remaining_time\>\`

Returns the animation\'s remaining time for the given node info. For
looping animations, it will only return the remaining time if
`break_loop`{.docutils .literal} is `true`{.docutils .literal}, a large
integer value will be returned otherwise.

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **is_looping**(node_info:
:ref:\`PackedFloat32Array\<class_PackedFloat32Array\>\`) \|static\|
:ref:\`🔗\<class_AnimationNodeExtension_method_is_looping\>\`

Returns `true`{.docutils .literal} if the animation for the given
`node_info`{.docutils .literal} is looping.
:::
::::::
:::::::
