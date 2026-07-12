::::::: document
  ------------- ------
  github_url:   hide
  ------------- ------

:::::: {#godotinstance .section}
[]{#class-godotinstance}

# GodotInstance

**Inherits:** :ref:\`Object\<class_Object\>\`

Provides access to an embedded Godot instance.

::: {#description .classref-introduction-group .section}
## Description

GodotInstance represents a running Godot instance that is controlled
from an outside codebase, without a perpetual main loop. It is created
by the C API `libgodot_create_godot_instance`{.docutils .literal}. Only
one may be created per process.
:::

::: {#methods .classref-reftable-group .section}
## Methods

  ----------------------------- ----------------------------------------------------------------
  \|void\|                      :ref:\`focus_in\<class_GodotInstance_method_focus_in\>\`()
  \|void\|                      :ref:\`focus_out\<class_GodotInstance_method_focus_out\>\`()
  :ref:\`bool\<class_bool\>\`   :ref:\`is_started\<class_GodotInstance_method_is_started\>\`()
  :ref:\`bool\<class_bool\>\`   :ref:\`iteration\<class_GodotInstance_method_iteration\>\`()
  \|void\|                      :ref:\`pause\<class_GodotInstance_method_pause\>\`()
  \|void\|                      :ref:\`resume\<class_GodotInstance_method_resume\>\`()
  :ref:\`bool\<class_bool\>\`   :ref:\`start\<class_GodotInstance_method_start\>\`()
  ----------------------------- ----------------------------------------------------------------
:::

------------------------------------------------------------------------

::: {#method-descriptions .classref-descriptions-group .section}
## Method Descriptions

\|void\| **focus_in**()
:ref:\`🔗\<class_GodotInstance_method_focus_in\>\`

Notifies the instance that it is now in focus.

------------------------------------------------------------------------

\|void\| **focus_out**()
:ref:\`🔗\<class_GodotInstance_method_focus_out\>\`

Notifies the instance that it is now not in focus.

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **is_started**()
:ref:\`🔗\<class_GodotInstance_method_is_started\>\`

Returns `true`{.docutils .literal} if this instance has been fully
started.

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **iteration**()
:ref:\`🔗\<class_GodotInstance_method_iteration\>\`

Runs a single iteration of the main loop. Returns `true`{.docutils
.literal} if the engine is attempting to quit.

------------------------------------------------------------------------

\|void\| **pause**() :ref:\`🔗\<class_GodotInstance_method_pause\>\`

Notifies the instance that it is going to be paused.

------------------------------------------------------------------------

\|void\| **resume**() :ref:\`🔗\<class_GodotInstance_method_resume\>\`

Notifies the instance that it is being resumed.

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **start**()
:ref:\`🔗\<class_GodotInstance_method_start\>\`

Finishes this instance\'s startup sequence. Returns `true`{.docutils
.literal} on success.
:::
::::::
:::::::
