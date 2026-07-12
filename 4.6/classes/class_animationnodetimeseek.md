:::::::: document
  ------------- ------
  github_url:   hide
  ------------- ------

::::::: {#animationnodetimeseek .section}
[]{#class-animationnodetimeseek}

# AnimationNodeTimeSeek

**Inherits:** :ref:\`AnimationNode\<class_AnimationNode\>\` **\<**
:ref:\`Resource\<class_Resource\>\` **\<**
:ref:\`RefCounted\<class_RefCounted\>\` **\<**
:ref:\`Object\<class_Object\>\`

A time-seeking animation node used in
:ref:\`AnimationTree\<class_AnimationTree\>\`.

::: {#description .classref-introduction-group .section}
## Description

This animation node can be used to cause a seek command to happen to any
sub-children of the animation graph. Use to play an
:ref:\`Animation\<class_Animation\>\` from the start or a certain
playback position inside the
:ref:\`AnimationNodeBlendTree\<class_AnimationNodeBlendTree\>\`.

After setting the time and changing the animation playback, the time
seek node automatically goes into sleep mode on the next process frame
by setting its `seek_request`{.docutils .literal} value to
[`-1.0`{.docutils .literal}](.pre).
:::

::: {#tutorials .classref-introduction-group .section}
## Tutorials

- :doc:\`Using AnimationTree \<../tutorials/animation/animation_tree\>\`
:::

::: {#properties .classref-reftable-group .section}
## Properties

  ----------------------------- ---------------------------------------------------------------------------------- ----------------------------
  :ref:\`bool\<class_bool\>\`   :ref:\`explicit_elapse\<class_AnimationNodeTimeSeek_property_explicit_elapse\>\`   `true`{.docutils .literal}
  ----------------------------- ---------------------------------------------------------------------------------- ----------------------------
:::

------------------------------------------------------------------------

::: {#property-descriptions .classref-descriptions-group .section}
## Property Descriptions

:ref:\`bool\<class_bool\>\` **explicit_elapse** = `true`{.docutils
.literal}
:ref:\`🔗\<class_AnimationNodeTimeSeek_property_explicit_elapse\>\`

- \|void\| **set_explicit_elapse**(value: :ref:\`bool\<class_bool\>\`)
- :ref:\`bool\<class_bool\>\` **is_explicit_elapse**()

If `true`{.docutils .literal}, some processes are executed to handle
keys between seeks, such as calculating root motion and finding the
nearest discrete key.
:::
:::::::
::::::::
