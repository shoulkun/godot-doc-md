::::::: document
  ------------- ------
  github_url:   hide
  ------------- ------

:::::: {#physicsserver2dmanager .section}
[]{#class-physicsserver2dmanager}

# PhysicsServer2DManager

**Inherits:** :ref:\`Object\<class_Object\>\`

A singleton for managing
:ref:\`PhysicsServer2D\<class_PhysicsServer2D\>\` implementations.

::: {#description .classref-introduction-group .section}
## Description

**PhysicsServer2DManager** is the API for registering
:ref:\`PhysicsServer2D\<class_PhysicsServer2D\>\` implementations and
for setting the default implementation.

**Note:** It is not possible to switch physics servers at runtime. This
class is only used on startup at the server initialization level, by
Godot itself and possibly by GDExtensions.
:::

::: {#methods .classref-reftable-group .section}
## Methods

  ---------- ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------
  \|void\|   :ref:\`register_server\<class_PhysicsServer2DManager_method_register_server\>\`(name: :ref:\`String\<class_String\>\`, create_callback: :ref:\`Callable\<class_Callable\>\`)
  \|void\|   :ref:\`set_default_server\<class_PhysicsServer2DManager_method_set_default_server\>\`(name: :ref:\`String\<class_String\>\`, priority: :ref:\`int\<class_int\>\`)
  ---------- ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------
:::

------------------------------------------------------------------------

::: {#method-descriptions .classref-descriptions-group .section}
## Method Descriptions

\|void\| **register_server**(name: :ref:\`String\<class_String\>\`,
create_callback: :ref:\`Callable\<class_Callable\>\`)
:ref:\`🔗\<class_PhysicsServer2DManager_method_register_server\>\`

Register a :ref:\`PhysicsServer2D\<class_PhysicsServer2D\>\`
implementation by passing a `name`{.docutils .literal} and a
:ref:\`Callable\<class_Callable\>\` that returns a
:ref:\`PhysicsServer2D\<class_PhysicsServer2D\>\` object.

------------------------------------------------------------------------

\|void\| **set_default_server**(name: :ref:\`String\<class_String\>\`,
priority: :ref:\`int\<class_int\>\`)
:ref:\`🔗\<class_PhysicsServer2DManager_method_set_default_server\>\`

Set the default :ref:\`PhysicsServer2D\<class_PhysicsServer2D\>\`
implementation to the one identified by `name`{.docutils .literal}, if
`priority`{.docutils .literal} is greater than the priority of the
current default implementation.
:::
::::::
:::::::
