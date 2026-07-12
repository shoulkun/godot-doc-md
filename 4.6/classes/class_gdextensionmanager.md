:::::::::: document
  ------------- ------
  github_url:   hide
  ------------- ------

::::::::: {#gdextensionmanager .section}
[]{#class-gdextensionmanager}

# GDExtensionManager

**Inherits:** :ref:\`Object\<class_Object\>\`

Provides access to GDExtension functionality.

::: {#description .classref-introduction-group .section}
## Description

The GDExtensionManager loads, initializes, and keeps track of all
available :ref:\`GDExtension\<class_GDExtension\>\` libraries in the
project.

**Note:** Do not worry about GDExtension unless you know what you are
doing.
:::

::: {#tutorials .classref-introduction-group .section}
## Tutorials

- :doc:\`GDExtension overview
  \<../tutorials/scripting/gdextension/what_is_gdextension\>\`
- :doc:\`GDExtension example in C++
  \<../tutorials/scripting/cpp/gdextension_cpp_example\>\`
:::

::: {#methods .classref-reftable-group .section}
## Methods

  ----------------------------------------------------------- -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------
  :ref:\`GDExtension\<class_GDExtension\>\`                   :ref:\`get_extension\<class_GDExtensionManager_method_get_extension\>\`(path: :ref:\`String\<class_String\>\`)
  :ref:\`PackedStringArray\<class_PackedStringArray\>\`       :ref:\`get_loaded_extensions\<class_GDExtensionManager_method_get_loaded_extensions\>\`() \|const\|
  :ref:\`bool\<class_bool\>\`                                 :ref:\`is_extension_loaded\<class_GDExtensionManager_method_is_extension_loaded\>\`(path: :ref:\`String\<class_String\>\`) \|const\|
  :ref:\`LoadStatus\<enum_GDExtensionManager_LoadStatus\>\`   :ref:\`load_extension\<class_GDExtensionManager_method_load_extension\>\`(path: :ref:\`String\<class_String\>\`)
  :ref:\`LoadStatus\<enum_GDExtensionManager_LoadStatus\>\`   :ref:\`load_extension_from_function\<class_GDExtensionManager_method_load_extension_from_function\>\`(path: :ref:\`String\<class_String\>\`, init_func: `const GDExtensionInitializationFunction*`{.docutils .literal})
  :ref:\`LoadStatus\<enum_GDExtensionManager_LoadStatus\>\`   :ref:\`reload_extension\<class_GDExtensionManager_method_reload_extension\>\`(path: :ref:\`String\<class_String\>\`)
  :ref:\`LoadStatus\<enum_GDExtensionManager_LoadStatus\>\`   :ref:\`unload_extension\<class_GDExtensionManager_method_unload_extension\>\`(path: :ref:\`String\<class_String\>\`)
  ----------------------------------------------------------- -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------
:::

------------------------------------------------------------------------

::: {#signals .classref-descriptions-group .section}
## Signals

**extension_loaded**(extension:
:ref:\`GDExtension\<class_GDExtension\>\`)
:ref:\`🔗\<class_GDExtensionManager_signal_extension_loaded\>\`

Emitted after the editor has finished loading a new extension.

**Note:** This signal is only emitted in editor builds.

------------------------------------------------------------------------

**extension_unloading**(extension:
:ref:\`GDExtension\<class_GDExtension\>\`)
:ref:\`🔗\<class_GDExtensionManager_signal_extension_unloading\>\`

Emitted before the editor starts unloading an extension.

**Note:** This signal is only emitted in editor builds.

------------------------------------------------------------------------

**extensions_reloaded**()
:ref:\`🔗\<class_GDExtensionManager_signal_extensions_reloaded\>\`

Emitted after the editor has finished reloading one or more extensions.
:::

------------------------------------------------------------------------

::: {#enumerations .classref-descriptions-group .section}
## Enumerations

enum **LoadStatus**: :ref:\`🔗\<enum_GDExtensionManager_LoadStatus\>\`

:ref:\`LoadStatus\<enum_GDExtensionManager_LoadStatus\>\`
**LOAD_STATUS_OK** = `0`{.docutils .literal}

The extension has loaded successfully.

:ref:\`LoadStatus\<enum_GDExtensionManager_LoadStatus\>\`
**LOAD_STATUS_FAILED** = `1`{.docutils .literal}

The extension has failed to load, possibly because it does not exist or
has missing dependencies.

:ref:\`LoadStatus\<enum_GDExtensionManager_LoadStatus\>\`
**LOAD_STATUS_ALREADY_LOADED** = `2`{.docutils .literal}

The extension has already been loaded.

:ref:\`LoadStatus\<enum_GDExtensionManager_LoadStatus\>\`
**LOAD_STATUS_NOT_LOADED** = `3`{.docutils .literal}

The extension has not been loaded.

:ref:\`LoadStatus\<enum_GDExtensionManager_LoadStatus\>\`
**LOAD_STATUS_NEEDS_RESTART** = `4`{.docutils .literal}

The extension requires the application to restart to fully load.
:::

------------------------------------------------------------------------

::: {#method-descriptions .classref-descriptions-group .section}
## Method Descriptions

:ref:\`GDExtension\<class_GDExtension\>\` **get_extension**(path:
:ref:\`String\<class_String\>\`)
:ref:\`🔗\<class_GDExtensionManager_method_get_extension\>\`

Returns the :ref:\`GDExtension\<class_GDExtension\>\` at the given file
`path`{.docutils .literal}, or `null`{.docutils .literal} if it has not
been loaded or does not exist.

------------------------------------------------------------------------

:ref:\`PackedStringArray\<class_PackedStringArray\>\`
**get_loaded_extensions**() \|const\|
:ref:\`🔗\<class_GDExtensionManager_method_get_loaded_extensions\>\`

Returns the file paths of all currently loaded extensions.

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **is_extension_loaded**(path:
:ref:\`String\<class_String\>\`) \|const\|
:ref:\`🔗\<class_GDExtensionManager_method_is_extension_loaded\>\`

Returns `true`{.docutils .literal} if the extension at the given file
`path`{.docutils .literal} has already been loaded successfully. See
also
:ref:\`get_loaded_extensions()\<class_GDExtensionManager_method_get_loaded_extensions\>\`.

------------------------------------------------------------------------

:ref:\`LoadStatus\<enum_GDExtensionManager_LoadStatus\>\`
**load_extension**(path: :ref:\`String\<class_String\>\`)
:ref:\`🔗\<class_GDExtensionManager_method_load_extension\>\`

Loads an extension by absolute file path. The `path`{.docutils .literal}
needs to point to a valid :ref:\`GDExtension\<class_GDExtension\>\`.
Returns
:ref:\`LOAD_STATUS_OK\<class_GDExtensionManager_constant_LOAD_STATUS_OK\>\`
if successful.

------------------------------------------------------------------------

:ref:\`LoadStatus\<enum_GDExtensionManager_LoadStatus\>\`
**load_extension_from_function**(path: :ref:\`String\<class_String\>\`,
init_func: `const GDExtensionInitializationFunction*`{.docutils
.literal})
:ref:\`🔗\<class_GDExtensionManager_method_load_extension_from_function\>\`

Loads the extension already in address space via the given path and
initialization function. The `path`{.docutils .literal} needs to be
unique and start with [`"libgodot://"`{.docutils .literal}](.pre).
Returns
:ref:\`LOAD_STATUS_OK\<class_GDExtensionManager_constant_LOAD_STATUS_OK\>\`
if successful.

------------------------------------------------------------------------

:ref:\`LoadStatus\<enum_GDExtensionManager_LoadStatus\>\`
**reload_extension**(path: :ref:\`String\<class_String\>\`)
:ref:\`🔗\<class_GDExtensionManager_method_reload_extension\>\`

Reloads the extension at the given file path. The `path`{.docutils
.literal} needs to point to a valid
:ref:\`GDExtension\<class_GDExtension\>\`, otherwise this method may
return either
:ref:\`LOAD_STATUS_NOT_LOADED\<class_GDExtensionManager_constant_LOAD_STATUS_NOT_LOADED\>\`
or
:ref:\`LOAD_STATUS_FAILED\<class_GDExtensionManager_constant_LOAD_STATUS_FAILED\>\`.

**Note:** You can only reload extensions in the editor. In release
builds, this method always fails and returns
:ref:\`LOAD_STATUS_FAILED\<class_GDExtensionManager_constant_LOAD_STATUS_FAILED\>\`.

------------------------------------------------------------------------

:ref:\`LoadStatus\<enum_GDExtensionManager_LoadStatus\>\`
**unload_extension**(path: :ref:\`String\<class_String\>\`)
:ref:\`🔗\<class_GDExtensionManager_method_unload_extension\>\`

Unloads an extension by file path. The `path`{.docutils .literal} needs
to point to an already loaded :ref:\`GDExtension\<class_GDExtension\>\`,
otherwise this method returns
:ref:\`LOAD_STATUS_NOT_LOADED\<class_GDExtensionManager_constant_LOAD_STATUS_NOT_LOADED\>\`.
:::
:::::::::
::::::::::
