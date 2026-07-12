::::::: document
  ------------- ------
  github_url:   hide
  ------------- ------

:::::: {#navigationserver2dmanager .section}
[]{#class-navigationserver2dmanager}

# NavigationServer2DManager

**Inherits:** :ref:\`Object\<class_Object\>\`

A singleton for managing
:ref:\`NavigationServer2D\<class_NavigationServer2D\>\` implementations.

::: {#description .classref-introduction-group .section}
## Description

**NavigationServer2DManager** is the API for registering
:ref:\`NavigationServer2D\<class_NavigationServer2D\>\` implementations
and setting the default implementation.

**Note:** It is not possible to switch servers at runtime. This class is
only used on startup at the server initialization level.
:::

::: {#methods .classref-reftable-group .section}
## Methods

  ---------- ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------
  \|void\|   :ref:\`register_server\<class_NavigationServer2DManager_method_register_server\>\`(name: :ref:\`String\<class_String\>\`, create_callback: :ref:\`Callable\<class_Callable\>\`)
  \|void\|   :ref:\`set_default_server\<class_NavigationServer2DManager_method_set_default_server\>\`(name: :ref:\`String\<class_String\>\`, priority: :ref:\`int\<class_int\>\`)
  ---------- ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------
:::

------------------------------------------------------------------------

::: {#method-descriptions .classref-descriptions-group .section}
## Method Descriptions

\|void\| **register_server**(name: :ref:\`String\<class_String\>\`,
create_callback: :ref:\`Callable\<class_Callable\>\`)
:ref:\`🔗\<class_NavigationServer2DManager_method_register_server\>\`

Registers a :ref:\`NavigationServer2D\<class_NavigationServer2D\>\`
implementation by passing a `name`{.docutils .literal} and a
:ref:\`Callable\<class_Callable\>\` that returns a
:ref:\`NavigationServer2D\<class_NavigationServer2D\>\` object.

------------------------------------------------------------------------

\|void\| **set_default_server**(name: :ref:\`String\<class_String\>\`,
priority: :ref:\`int\<class_int\>\`)
:ref:\`🔗\<class_NavigationServer2DManager_method_set_default_server\>\`

Sets the default :ref:\`NavigationServer2D\<class_NavigationServer2D\>\`
implementation to the one identified by `name`{.docutils .literal}, if
`priority`{.docutils .literal} is greater than the priority of the
current default implementation.
:::
::::::
:::::::
