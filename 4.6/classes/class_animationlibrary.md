::::::::: document
  ------------- ------
  github_url:   hide
  ------------- ------

:::::::: {#animationlibrary .section}
[]{#class-animationlibrary}

# AnimationLibrary

**Inherits:** :ref:\`Resource\<class_Resource\>\` **\<**
:ref:\`RefCounted\<class_RefCounted\>\` **\<**
:ref:\`Object\<class_Object\>\`

Container for :ref:\`Animation\<class_Animation\>\` resources.

::: {#description .classref-introduction-group .section}
## Description

An animation library stores a set of animations accessible through
:ref:\`StringName\<class_StringName\>\` keys, for use with
:ref:\`AnimationPlayer\<class_AnimationPlayer\>\` nodes.
:::

::: {#tutorials .classref-introduction-group .section}
## Tutorials

- :doc:\`Animation tutorial index \<../tutorials/animation/index\>\`
:::

::: {#methods .classref-reftable-group .section}
## Methods

  -------------------------------------------------------------------------- ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------
  :ref:\`Error\<enum_@GlobalScope_Error\>\`                                 :ref:\`add_animation\<class_AnimationLibrary_method_add_animation\>\`(name: :ref:\`StringName\<class_StringName\>\`, animation: :ref:\`Animation\<class_Animation\>\`)
  :ref:\`Animation\<class_Animation\>\`                                      :ref:\`get_animation\<class_AnimationLibrary_method_get_animation\>\`(name: :ref:\`StringName\<class_StringName\>\`) \|const\|
  :ref:\`Array\<class_Array\>\`\[:ref:\`StringName\<class_StringName\>\`\]   :ref:\`get_animation_list\<class_AnimationLibrary_method_get_animation_list\>\`() \|const\|
  :ref:\`int\<class_int\>\`                                                  :ref:\`get_animation_list_size\<class_AnimationLibrary_method_get_animation_list_size\>\`() \|const\|
  :ref:\`bool\<class_bool\>\`                                                :ref:\`has_animation\<class_AnimationLibrary_method_has_animation\>\`(name: :ref:\`StringName\<class_StringName\>\`) \|const\|
  \|void\|                                                                   :ref:\`remove_animation\<class_AnimationLibrary_method_remove_animation\>\`(name: :ref:\`StringName\<class_StringName\>\`)
  \|void\|                                                                   :ref:\`rename_animation\<class_AnimationLibrary_method_rename_animation\>\`(name: :ref:\`StringName\<class_StringName\>\`, newname: :ref:\`StringName\<class_StringName\>\`)
  -------------------------------------------------------------------------- ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------
:::

------------------------------------------------------------------------

::: {#signals .classref-descriptions-group .section}
## Signals

**animation_added**(name: :ref:\`StringName\<class_StringName\>\`)
:ref:\`🔗\<class_AnimationLibrary_signal_animation_added\>\`

Emitted when an :ref:\`Animation\<class_Animation\>\` is added, under
the key `name`{.docutils .literal}.

------------------------------------------------------------------------

**animation_changed**(name: :ref:\`StringName\<class_StringName\>\`)
:ref:\`🔗\<class_AnimationLibrary_signal_animation_changed\>\`

Emitted when there\'s a change in one of the animations, e.g. tracks are
added, moved or have changed paths. `name`{.docutils .literal} is the
key of the animation that was changed.

See also :ref:\`Resource.changed\<class_Resource_signal_changed\>\`,
which this acts as a relay for.

------------------------------------------------------------------------

**animation_removed**(name: :ref:\`StringName\<class_StringName\>\`)
:ref:\`🔗\<class_AnimationLibrary_signal_animation_removed\>\`

Emitted when an :ref:\`Animation\<class_Animation\>\` stored with the
key `name`{.docutils .literal} is removed.

------------------------------------------------------------------------

**animation_renamed**(name: :ref:\`StringName\<class_StringName\>\`,
to_name: :ref:\`StringName\<class_StringName\>\`)
:ref:\`🔗\<class_AnimationLibrary_signal_animation_renamed\>\`

Emitted when the key for an :ref:\`Animation\<class_Animation\>\` is
changed, from `name`{.docutils .literal} to `to_name`{.docutils
.literal}.
:::

------------------------------------------------------------------------

::: {#method-descriptions .classref-descriptions-group .section}
## Method Descriptions

:ref:\`Error\<enum_@GlobalScope_Error\>\` **add_animation**(name:
:ref:\`StringName\<class_StringName\>\`, animation:
:ref:\`Animation\<class_Animation\>\`)
:ref:\`🔗\<class_AnimationLibrary_method_add_animation\>\`

Adds the `animation`{.docutils .literal} to the library, accessible by
the key `name`{.docutils .literal}.

------------------------------------------------------------------------

:ref:\`Animation\<class_Animation\>\` **get_animation**(name:
:ref:\`StringName\<class_StringName\>\`) \|const\|
:ref:\`🔗\<class_AnimationLibrary_method_get_animation\>\`

Returns the :ref:\`Animation\<class_Animation\>\` with the key
`name`{.docutils .literal}. If the animation does not exist,
`null`{.docutils .literal} is returned and an error is logged.

------------------------------------------------------------------------

:ref:\`Array\<class_Array\>\`\[:ref:\`StringName\<class_StringName\>\`\]
**get_animation_list**() \|const\|
:ref:\`🔗\<class_AnimationLibrary_method_get_animation_list\>\`

Returns the keys for the :ref:\`Animation\<class_Animation\>\`s stored
in the library.

------------------------------------------------------------------------

:ref:\`int\<class_int\>\` **get_animation_list_size**() \|const\|
:ref:\`🔗\<class_AnimationLibrary_method_get_animation_list_size\>\`

Returns the key count for the :ref:\`Animation\<class_Animation\>\`s
stored in the library.

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **has_animation**(name:
:ref:\`StringName\<class_StringName\>\`) \|const\|
:ref:\`🔗\<class_AnimationLibrary_method_has_animation\>\`

Returns `true`{.docutils .literal} if the library stores an
:ref:\`Animation\<class_Animation\>\` with `name`{.docutils .literal} as
the key.

------------------------------------------------------------------------

\|void\| **remove_animation**(name:
:ref:\`StringName\<class_StringName\>\`)
:ref:\`🔗\<class_AnimationLibrary_method_remove_animation\>\`

Removes the :ref:\`Animation\<class_Animation\>\` with the key
`name`{.docutils .literal}.

------------------------------------------------------------------------

\|void\| **rename_animation**(name:
:ref:\`StringName\<class_StringName\>\`, newname:
:ref:\`StringName\<class_StringName\>\`)
:ref:\`🔗\<class_AnimationLibrary_method_rename_animation\>\`

Changes the key of the :ref:\`Animation\<class_Animation\>\` associated
with the key `name`{.docutils .literal} to `newname`{.docutils
.literal}.
:::
::::::::
:::::::::
