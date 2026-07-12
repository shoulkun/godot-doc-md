github_url
:   hide

# GodotInstance {#class_GodotInstance}

**Inherits:** [Object](#class_Object)

Provides access to an embedded Godot instance.

## Description

GodotInstance represents a running Godot instance that is controlled from an outside codebase, without a perpetual main loop. It is created by the C API `libgodot_create_godot_instance`. Only one may be created per process.

## Methods

------------------------------------------------------------------------

## Method Descriptions

::: {#class_GodotInstance_method_focus_in}
:::

void (No return value.) **focus_in**() [🔗](#class_GodotInstance_method_focus_in)

Notifies the instance that it is now in focus.

------------------------------------------------------------------------

::: {#class_GodotInstance_method_focus_out}
:::

void (No return value.) **focus_out**() [🔗](#class_GodotInstance_method_focus_out)

Notifies the instance that it is now not in focus.

------------------------------------------------------------------------

::: {#class_GodotInstance_method_is_started}
:::

[bool](#class_bool) **is_started**() [🔗](#class_GodotInstance_method_is_started)

Returns `true` if this instance has been fully started.

------------------------------------------------------------------------

::: {#class_GodotInstance_method_iteration}
:::

[bool](#class_bool) **iteration**() [🔗](#class_GodotInstance_method_iteration)

Runs a single iteration of the main loop. Returns `true` if the engine is attempting to quit.

------------------------------------------------------------------------

::: {#class_GodotInstance_method_pause}
:::

void (No return value.) **pause**() [🔗](#class_GodotInstance_method_pause)

Notifies the instance that it is going to be paused.

------------------------------------------------------------------------

::: {#class_GodotInstance_method_resume}
:::

void (No return value.) **resume**() [🔗](#class_GodotInstance_method_resume)

Notifies the instance that it is being resumed.

------------------------------------------------------------------------

::: {#class_GodotInstance_method_start}
:::

[bool](#class_bool) **start**() [🔗](#class_GodotInstance_method_start)

Finishes this instance\'s startup sequence. Returns `true` on success.
