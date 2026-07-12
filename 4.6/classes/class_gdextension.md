::::::::: document
  ------------- ------
  github_url:   hide
  ------------- ------

:::::::: {#gdextension .section}
[]{#class-gdextension}

# GDExtension

**Inherits:** :ref:\`Resource\<class_Resource\>\` **\<**
:ref:\`RefCounted\<class_RefCounted\>\` **\<**
:ref:\`Object\<class_Object\>\`

A native library for GDExtension.

::: {#description .classref-introduction-group .section}
## Description

The **GDExtension** resource type represents a [shared
library](https://en.wikipedia.org/wiki/Shared_library){.reference
.external} which can expand the functionality of the engine. The
:ref:\`GDExtensionManager\<class_GDExtensionManager\>\` singleton is
responsible for loading, reloading, and unloading **GDExtension**
resources.

**Note:** GDExtension itself is not a scripting language and has no
relation to :ref:\`GDScript\<class_GDScript\>\` resources.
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

  ---------------------------------------------------------------------- ------------------------------------------------------------------------------------------------------------------------------------
  :ref:\`InitializationLevel\<enum_GDExtension_InitializationLevel\>\`   :ref:\`get_minimum_library_initialization_level\<class_GDExtension_method_get_minimum_library_initialization_level\>\`() \|const\|
  :ref:\`bool\<class_bool\>\`                                            :ref:\`is_library_open\<class_GDExtension_method_is_library_open\>\`() \|const\|
  ---------------------------------------------------------------------- ------------------------------------------------------------------------------------------------------------------------------------
:::

------------------------------------------------------------------------

::: {#enumerations .classref-descriptions-group .section}
## Enumerations

enum **InitializationLevel**:
:ref:\`🔗\<enum_GDExtension_InitializationLevel\>\`

:ref:\`InitializationLevel\<enum_GDExtension_InitializationLevel\>\`
**INITIALIZATION_LEVEL_CORE** = `0`{.docutils .literal}

The library is initialized at the same time as the core features of the
engine.

:ref:\`InitializationLevel\<enum_GDExtension_InitializationLevel\>\`
**INITIALIZATION_LEVEL_SERVERS** = `1`{.docutils .literal}

The library is initialized at the same time as the engine\'s servers
(such as :ref:\`RenderingServer\<class_RenderingServer\>\` or
:ref:\`PhysicsServer3D\<class_PhysicsServer3D\>\`).

:ref:\`InitializationLevel\<enum_GDExtension_InitializationLevel\>\`
**INITIALIZATION_LEVEL_SCENE** = `2`{.docutils .literal}

The library is initialized at the same time as the engine\'s
scene-related classes.

:ref:\`InitializationLevel\<enum_GDExtension_InitializationLevel\>\`
**INITIALIZATION_LEVEL_EDITOR** = `3`{.docutils .literal}

The library is initialized at the same time as the engine\'s editor
classes. Only happens when loading the GDExtension in the editor.
:::

------------------------------------------------------------------------

::: {#method-descriptions .classref-descriptions-group .section}
## Method Descriptions

:ref:\`InitializationLevel\<enum_GDExtension_InitializationLevel\>\`
**get_minimum_library_initialization_level**() \|const\|
:ref:\`🔗\<class_GDExtension_method_get_minimum_library_initialization_level\>\`

Returns the lowest level required for this extension to be properly
initialized (see the
:ref:\`InitializationLevel\<enum_GDExtension_InitializationLevel\>\`
enum).

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **is_library_open**() \|const\|
:ref:\`🔗\<class_GDExtension_method_is_library_open\>\`

Returns `true`{.docutils .literal} if this extension\'s library has been
opened.
:::
::::::::
:::::::::
