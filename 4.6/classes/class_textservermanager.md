:::::::: document
  ------------- ------
  github_url:   hide
  ------------- ------

::::::: {#textservermanager .section}
[]{#class-textservermanager}

# TextServerManager

**Inherits:** :ref:\`Object\<class_Object\>\`

A singleton for managing :ref:\`TextServer\<class_TextServer\>\`
implementations.

::: {#description .classref-introduction-group .section}
## Description

**TextServerManager** is the API backend for loading, enumerating, and
switching :ref:\`TextServer\<class_TextServer\>\`s.

**Note:** Switching text server at runtime is possible, but will
invalidate all fonts and text buffers. Make sure to unload all controls,
fonts, and themes before doing so.
:::

::: {#methods .classref-reftable-group .section}
## Methods

  -------------------------------------------------------------------------- ----------------------------------------------------------------------------------------------------------------------------------------
  \|void\|                                                                   :ref:\`add_interface\<class_TextServerManager_method_add_interface\>\`(interface: :ref:\`TextServer\<class_TextServer\>\`)
  :ref:\`TextServer\<class_TextServer\>\`                                    :ref:\`find_interface\<class_TextServerManager_method_find_interface\>\`(name: :ref:\`String\<class_String\>\`) \|const\|
  :ref:\`TextServer\<class_TextServer\>\`                                    :ref:\`get_interface\<class_TextServerManager_method_get_interface\>\`(idx: :ref:\`int\<class_int\>\`) \|const\|
  :ref:\`int\<class_int\>\`                                                  :ref:\`get_interface_count\<class_TextServerManager_method_get_interface_count\>\`() \|const\|
  :ref:\`Array\<class_Array\>\`\[:ref:\`Dictionary\<class_Dictionary\>\`\]   :ref:\`get_interfaces\<class_TextServerManager_method_get_interfaces\>\`() \|const\|
  :ref:\`TextServer\<class_TextServer\>\`                                    :ref:\`get_primary_interface\<class_TextServerManager_method_get_primary_interface\>\`() \|const\|
  \|void\|                                                                   :ref:\`remove_interface\<class_TextServerManager_method_remove_interface\>\`(interface: :ref:\`TextServer\<class_TextServer\>\`)
  \|void\|                                                                   :ref:\`set_primary_interface\<class_TextServerManager_method_set_primary_interface\>\`(index: :ref:\`TextServer\<class_TextServer\>\`)
  -------------------------------------------------------------------------- ----------------------------------------------------------------------------------------------------------------------------------------
:::

------------------------------------------------------------------------

::: {#signals .classref-descriptions-group .section}
## Signals

**interface_added**(interface_name:
:ref:\`StringName\<class_StringName\>\`)
:ref:\`🔗\<class_TextServerManager_signal_interface_added\>\`

Emitted when a new interface has been added.

------------------------------------------------------------------------

**interface_removed**(interface_name:
:ref:\`StringName\<class_StringName\>\`)
:ref:\`🔗\<class_TextServerManager_signal_interface_removed\>\`

Emitted when an interface is removed.
:::

------------------------------------------------------------------------

::: {#method-descriptions .classref-descriptions-group .section}
## Method Descriptions

\|void\| **add_interface**(interface:
:ref:\`TextServer\<class_TextServer\>\`)
:ref:\`🔗\<class_TextServerManager_method_add_interface\>\`

Registers a :ref:\`TextServer\<class_TextServer\>\` interface.

------------------------------------------------------------------------

:ref:\`TextServer\<class_TextServer\>\` **find_interface**(name:
:ref:\`String\<class_String\>\`) \|const\|
:ref:\`🔗\<class_TextServerManager_method_find_interface\>\`

Finds an interface by its `name`{.docutils .literal}.

------------------------------------------------------------------------

:ref:\`TextServer\<class_TextServer\>\` **get_interface**(idx:
:ref:\`int\<class_int\>\`) \|const\|
:ref:\`🔗\<class_TextServerManager_method_get_interface\>\`

Returns the interface registered at a given index.

------------------------------------------------------------------------

:ref:\`int\<class_int\>\` **get_interface_count**() \|const\|
:ref:\`🔗\<class_TextServerManager_method_get_interface_count\>\`

Returns the number of interfaces currently registered.

------------------------------------------------------------------------

:ref:\`Array\<class_Array\>\`\[:ref:\`Dictionary\<class_Dictionary\>\`\]
**get_interfaces**() \|const\|
:ref:\`🔗\<class_TextServerManager_method_get_interfaces\>\`

Returns a list of available interfaces, with the index and name of each
interface.

------------------------------------------------------------------------

:ref:\`TextServer\<class_TextServer\>\` **get_primary_interface**()
\|const\|
:ref:\`🔗\<class_TextServerManager_method_get_primary_interface\>\`

Returns the primary :ref:\`TextServer\<class_TextServer\>\` interface
currently in use.

------------------------------------------------------------------------

\|void\| **remove_interface**(interface:
:ref:\`TextServer\<class_TextServer\>\`)
:ref:\`🔗\<class_TextServerManager_method_remove_interface\>\`

Removes an interface. All fonts and shaped text caches should be freed
before removing an interface.

------------------------------------------------------------------------

\|void\| **set_primary_interface**(index:
:ref:\`TextServer\<class_TextServer\>\`)
:ref:\`🔗\<class_TextServerManager_method_set_primary_interface\>\`

Sets the primary :ref:\`TextServer\<class_TextServer\>\` interface.
:::
:::::::
::::::::
