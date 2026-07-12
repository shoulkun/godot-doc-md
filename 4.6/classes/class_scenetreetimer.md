:::::::: document
  ------------- ------
  github_url:   hide
  ------------- ------

::::::: {#scenetreetimer .section}
[]{#class-scenetreetimer}

# SceneTreeTimer

**Inherits:** :ref:\`RefCounted\<class_RefCounted\>\` **\<**
:ref:\`Object\<class_Object\>\`

One-shot timer.

::: {#description .classref-introduction-group .section}
## Description

A one-shot timer managed by the scene tree, which emits
:ref:\`timeout\<class_SceneTreeTimer_signal_timeout\>\` on completion.
See also
:ref:\`SceneTree.create_timer()\<class_SceneTree_method_create_timer\>\`.

As opposed to :ref:\`Timer\<class_Timer\>\`, it does not require the
instantiation of a node. Commonly used to create a one-shot delay timer
as in the following example:

The timer will be dereferenced after its time elapses. To preserve the
timer, you can keep a reference to it. See
:ref:\`RefCounted\<class_RefCounted\>\`.

**Note:** The timer is processed after all of the nodes in the current
frame, i.e. node\'s
:ref:\`Node._process()\<class_Node_private_method__process\>\` method
would be called before the timer (or
:ref:\`Node._physics_process()\<class_Node_private_method__physics_process\>\`
if `process_in_physics`{.docutils .literal} in
:ref:\`SceneTree.create_timer()\<class_SceneTree_method_create_timer\>\`
has been set to `true`{.docutils .literal}).
:::

::: {#properties .classref-reftable-group .section}
## Properties

  ------------------------------- ---------------------------------------------------------------
  :ref:\`float\<class_float\>\`   :ref:\`time_left\<class_SceneTreeTimer_property_time_left\>\`
  ------------------------------- ---------------------------------------------------------------
:::

------------------------------------------------------------------------

::: {#signals .classref-descriptions-group .section}
## Signals

**timeout**() :ref:\`🔗\<class_SceneTreeTimer_signal_timeout\>\`

Emitted when the timer reaches 0.
:::

------------------------------------------------------------------------

::: {#property-descriptions .classref-descriptions-group .section}
## Property Descriptions

:ref:\`float\<class_float\>\` **time_left**
:ref:\`🔗\<class_SceneTreeTimer_property_time_left\>\`

- \|void\| **set_time_left**(value: :ref:\`float\<class_float\>\`)
- :ref:\`float\<class_float\>\` **get_time_left**()

The time remaining (in seconds).
:::
:::::::
::::::::
