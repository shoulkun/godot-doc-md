::::::::: document
  ------------- ------
  github_url:   hide
  ------------- ------

:::::::: {#resourceloader .section}
[]{#class-resourceloader}

# ResourceLoader

**Inherits:** :ref:\`Object\<class_Object\>\`

A singleton for loading resource files.

::: {#description .classref-introduction-group .section}
## Description

A singleton used to load resource files from the filesystem.

It uses the many
:ref:\`ResourceFormatLoader\<class_ResourceFormatLoader\>\` classes
registered in the engine (either built-in or from a plugin) to load
files into memory and convert them to a format that can be used by the
engine.

**Note:** You have to import the files into the engine first to load
them using :ref:\`load()\<class_ResourceLoader_method_load\>\`. If you
want to load :ref:\`Image\<class_Image\>\`s at run-time, you may use
:ref:\`Image.load()\<class_Image_method_load\>\`. If you want to import
audio files, you can use the snippet described in
:ref:\`AudioStreamMP3.data\<class_AudioStreamMP3_property_data\>\`.

**Note:** Non-resource files such as plain text files cannot be read
using **ResourceLoader**. Use :ref:\`FileAccess\<class_FileAccess\>\`
for those files instead, and be aware that non-resource files are not
exported by default (see notes in the
:ref:\`FileAccess\<class_FileAccess\>\` class description for
instructions on exporting them).
:::

::: {#tutorials .classref-introduction-group .section}
## Tutorials

- [Threaded Loading
  Demo](https://godotengine.org/asset-library/asset/2778){.reference
  .external}
- [Operating System Testing
  Demo](https://godotengine.org/asset-library/asset/2789){.reference
  .external}
:::

::: {#methods .classref-reftable-group .section}
## Methods

  ------------------------------------------------------------------- ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------
  \|void\|                                                            :ref:\`add_resource_format_loader\<class_ResourceLoader_method_add_resource_format_loader\>\`(format_loader: :ref:\`ResourceFormatLoader\<class_ResourceFormatLoader\>\`, at_front: :ref:\`bool\<class_bool\>\` = false)
  :ref:\`bool\<class_bool\>\`                                         :ref:\`exists\<class_ResourceLoader_method_exists\>\`(path: :ref:\`String\<class_String\>\`, type_hint: :ref:\`String\<class_String\>\` = \"\")
  :ref:\`Resource\<class_Resource\>\`                                 :ref:\`get_cached_ref\<class_ResourceLoader_method_get_cached_ref\>\`(path: :ref:\`String\<class_String\>\`)
  :ref:\`PackedStringArray\<class_PackedStringArray\>\`               :ref:\`get_dependencies\<class_ResourceLoader_method_get_dependencies\>\`(path: :ref:\`String\<class_String\>\`)
  :ref:\`PackedStringArray\<class_PackedStringArray\>\`               :ref:\`get_recognized_extensions_for_type\<class_ResourceLoader_method_get_recognized_extensions_for_type\>\`(type: :ref:\`String\<class_String\>\`)
  :ref:\`int\<class_int\>\`                                           :ref:\`get_resource_uid\<class_ResourceLoader_method_get_resource_uid\>\`(path: :ref:\`String\<class_String\>\`)
  :ref:\`bool\<class_bool\>\`                                         :ref:\`has_cached\<class_ResourceLoader_method_has_cached\>\`(path: :ref:\`String\<class_String\>\`)
  :ref:\`PackedStringArray\<class_PackedStringArray\>\`               :ref:\`list_directory\<class_ResourceLoader_method_list_directory\>\`(directory_path: :ref:\`String\<class_String\>\`)
  :ref:\`Resource\<class_Resource\>\`                                 :ref:\`load\<class_ResourceLoader_method_load\>\`(path: :ref:\`String\<class_String\>\`, type_hint: :ref:\`String\<class_String\>\` = \"\", cache_mode: :ref:\`CacheMode\<enum_ResourceLoader_CacheMode\>\` = 1)
  :ref:\`Resource\<class_Resource\>\`                                 :ref:\`load_threaded_get\<class_ResourceLoader_method_load_threaded_get\>\`(path: :ref:\`String\<class_String\>\`)
  :ref:\`ThreadLoadStatus\<enum_ResourceLoader_ThreadLoadStatus\>\`   :ref:\`load_threaded_get_status\<class_ResourceLoader_method_load_threaded_get_status\>\`(path: :ref:\`String\<class_String\>\`, progress: :ref:\`Array\<class_Array\>\` = \[\])
  :ref:\`Error\<enum_@GlobalScope_Error\>\`                          :ref:\`load_threaded_request\<class_ResourceLoader_method_load_threaded_request\>\`(path: :ref:\`String\<class_String\>\`, type_hint: :ref:\`String\<class_String\>\` = \"\", use_sub_threads: :ref:\`bool\<class_bool\>\` = false, cache_mode: :ref:\`CacheMode\<enum_ResourceLoader_CacheMode\>\` = 1)
  \|void\|                                                            :ref:\`remove_resource_format_loader\<class_ResourceLoader_method_remove_resource_format_loader\>\`(format_loader: :ref:\`ResourceFormatLoader\<class_ResourceFormatLoader\>\`)
  \|void\|                                                            :ref:\`set_abort_on_missing_resources\<class_ResourceLoader_method_set_abort_on_missing_resources\>\`(abort: :ref:\`bool\<class_bool\>\`)
  ------------------------------------------------------------------- ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------
:::

------------------------------------------------------------------------

::: {#enumerations .classref-descriptions-group .section}
## Enumerations

enum **ThreadLoadStatus**:
:ref:\`🔗\<enum_ResourceLoader_ThreadLoadStatus\>\`

:ref:\`ThreadLoadStatus\<enum_ResourceLoader_ThreadLoadStatus\>\`
**THREAD_LOAD_INVALID_RESOURCE** = `0`{.docutils .literal}

The resource is invalid, or has not been loaded with
:ref:\`load_threaded_request()\<class_ResourceLoader_method_load_threaded_request\>\`.

:ref:\`ThreadLoadStatus\<enum_ResourceLoader_ThreadLoadStatus\>\`
**THREAD_LOAD_IN_PROGRESS** = `1`{.docutils .literal}

The resource is still being loaded.

:ref:\`ThreadLoadStatus\<enum_ResourceLoader_ThreadLoadStatus\>\`
**THREAD_LOAD_FAILED** = `2`{.docutils .literal}

Some error occurred during loading and it failed.

:ref:\`ThreadLoadStatus\<enum_ResourceLoader_ThreadLoadStatus\>\`
**THREAD_LOAD_LOADED** = `3`{.docutils .literal}

The resource was loaded successfully and can be accessed via
:ref:\`load_threaded_get()\<class_ResourceLoader_method_load_threaded_get\>\`.

------------------------------------------------------------------------

enum **CacheMode**: :ref:\`🔗\<enum_ResourceLoader_CacheMode\>\`

:ref:\`CacheMode\<enum_ResourceLoader_CacheMode\>\`
**CACHE_MODE_IGNORE** = `0`{.docutils .literal}

Neither the main resource (the one requested to be loaded) nor any of
its subresources are retrieved from cache nor stored into it.
Dependencies (external resources) are loaded with
:ref:\`CACHE_MODE_REUSE\<class_ResourceLoader_constant_CACHE_MODE_REUSE\>\`.

:ref:\`CacheMode\<enum_ResourceLoader_CacheMode\>\` **CACHE_MODE_REUSE**
= `1`{.docutils .literal}

The main resource (the one requested to be loaded), its subresources,
and its dependencies (external resources) are retrieved from cache if
present, instead of loaded. Those not cached are loaded and then stored
into the cache. The same rules are propagated recursively down the tree
of dependencies (external resources).

:ref:\`CacheMode\<enum_ResourceLoader_CacheMode\>\`
**CACHE_MODE_REPLACE** = `2`{.docutils .literal}

Like
:ref:\`CACHE_MODE_REUSE\<class_ResourceLoader_constant_CACHE_MODE_REUSE\>\`,
but the cache is checked for the main resource (the one requested to be
loaded) as well as for each of its subresources. Those already in the
cache, as long as the loaded and cached types match, have their data
refreshed from storage into the already existing instances. Otherwise,
they are recreated as completely new objects.

:ref:\`CacheMode\<enum_ResourceLoader_CacheMode\>\`
**CACHE_MODE_IGNORE_DEEP** = `3`{.docutils .literal}

Like
:ref:\`CACHE_MODE_IGNORE\<class_ResourceLoader_constant_CACHE_MODE_IGNORE\>\`,
but propagated recursively down the tree of dependencies (external
resources).

:ref:\`CacheMode\<enum_ResourceLoader_CacheMode\>\`
**CACHE_MODE_REPLACE_DEEP** = `4`{.docutils .literal}

Like
:ref:\`CACHE_MODE_REPLACE\<class_ResourceLoader_constant_CACHE_MODE_REPLACE\>\`,
but propagated recursively down the tree of dependencies (external
resources).
:::

------------------------------------------------------------------------

::: {#method-descriptions .classref-descriptions-group .section}
## Method Descriptions

\|void\| **add_resource_format_loader**(format_loader:
:ref:\`ResourceFormatLoader\<class_ResourceFormatLoader\>\`, at_front:
:ref:\`bool\<class_bool\>\` = false)
:ref:\`🔗\<class_ResourceLoader_method_add_resource_format_loader\>\`

Registers a new
:ref:\`ResourceFormatLoader\<class_ResourceFormatLoader\>\`. The
ResourceLoader will use the ResourceFormatLoader as described in
:ref:\`load()\<class_ResourceLoader_method_load\>\`.

This method is performed implicitly for ResourceFormatLoaders written in
GDScript (see
:ref:\`ResourceFormatLoader\<class_ResourceFormatLoader\>\` for more
information).

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **exists**(path:
:ref:\`String\<class_String\>\`, type_hint:
:ref:\`String\<class_String\>\` = \"\")
:ref:\`🔗\<class_ResourceLoader_method_exists\>\`

Returns whether a recognized resource exists for the given
`path`{.docutils .literal}.

An optional `type_hint`{.docutils .literal} can be used to further
specify the :ref:\`Resource\<class_Resource\>\` type that should be
handled by the
:ref:\`ResourceFormatLoader\<class_ResourceFormatLoader\>\`. Anything
that inherits from :ref:\`Resource\<class_Resource\>\` can be used as a
type hint, for example :ref:\`Image\<class_Image\>\`.

**Note:** If you use
:ref:\`Resource.take_over_path()\<class_Resource_method_take_over_path\>\`,
this method will return `true`{.docutils .literal} for the taken path
even if the resource wasn\'t saved (i.e. exists only in resource cache).

------------------------------------------------------------------------

:ref:\`Resource\<class_Resource\>\` **get_cached_ref**(path:
:ref:\`String\<class_String\>\`)
:ref:\`🔗\<class_ResourceLoader_method_get_cached_ref\>\`

Returns the cached resource reference for the given `path`{.docutils
.literal}.

**Note:** If the resource is not cached, the returned
:ref:\`Resource\<class_Resource\>\` will be invalid.

------------------------------------------------------------------------

:ref:\`PackedStringArray\<class_PackedStringArray\>\`
**get_dependencies**(path: :ref:\`String\<class_String\>\`)
:ref:\`🔗\<class_ResourceLoader_method_get_dependencies\>\`

Returns the dependencies for the resource at the given `path`{.docutils
.literal}.

Each dependency is a string that can be divided into sections by
`::`{.docutils .literal}. There can be either one section or three
sections, with the second section always being empty. When there is one
section, it contains the file path. When there are three sections, the
first section contains the UID and the third section contains the
fallback path.

``` literal-block

for dependency in ResourceLoader.get_dependencies(path):
    if dependency.contains("::"):
        print(dependency.get_slice("::", 0)) # Prints the UID.
        print(dependency.get_slice("::", 2)) # Prints the fallback path.
    else:
        print(dependency) # Prints the path.
```

------------------------------------------------------------------------

:ref:\`PackedStringArray\<class_PackedStringArray\>\`
**get_recognized_extensions_for_type**(type:
:ref:\`String\<class_String\>\`)
:ref:\`🔗\<class_ResourceLoader_method_get_recognized_extensions_for_type\>\`

Returns the list of recognized extensions for a resource type.

------------------------------------------------------------------------

:ref:\`int\<class_int\>\` **get_resource_uid**(path:
:ref:\`String\<class_String\>\`)
:ref:\`🔗\<class_ResourceLoader_method_get_resource_uid\>\`

Returns the ID associated with a given resource path, or [`-1`{.docutils
.literal}](.pre) when no such ID exists.

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **has_cached**(path:
:ref:\`String\<class_String\>\`)
:ref:\`🔗\<class_ResourceLoader_method_has_cached\>\`

Returns whether a cached resource is available for the given
`path`{.docutils .literal}.

Once a resource has been loaded by the engine, it is cached in memory
for faster access, and future calls to the
:ref:\`load()\<class_ResourceLoader_method_load\>\` method will use the
cached version. The cached resource can be overridden by using
:ref:\`Resource.take_over_path()\<class_Resource_method_take_over_path\>\`
on a new resource for that same path.

------------------------------------------------------------------------

:ref:\`PackedStringArray\<class_PackedStringArray\>\`
**list_directory**(directory_path: :ref:\`String\<class_String\>\`)
:ref:\`🔗\<class_ResourceLoader_method_list_directory\>\`

Lists a directory, returning all resources and subdirectories contained
within. The resource files have the original file names as visible in
the editor before exporting. The directories have `"/"`{.docutils
.literal} appended.

``` literal-block

# Prints ["extra_data/", "model.gltf", "model.tscn", "model_slime.png"]
print(ResourceLoader.list_directory("res://assets/enemies/slime"))
```

**Note:** The order of files and directories returned by this method is
not deterministic, and can vary between operating systems.

**Note:** To normally traverse the filesystem, see
:ref:\`DirAccess\<class_DirAccess\>\`.

------------------------------------------------------------------------

:ref:\`Resource\<class_Resource\>\` **load**(path:
:ref:\`String\<class_String\>\`, type_hint:
:ref:\`String\<class_String\>\` = \"\", cache_mode:
:ref:\`CacheMode\<enum_ResourceLoader_CacheMode\>\` = 1)
:ref:\`🔗\<class_ResourceLoader_method_load\>\`

Loads a resource at the given `path`{.docutils .literal}, caching the
result for further access.

The registered
:ref:\`ResourceFormatLoader\<class_ResourceFormatLoader\>\`s are queried
sequentially to find the first one which can handle the file\'s
extension, and then attempt loading. If loading fails, the remaining
ResourceFormatLoaders are also attempted.

An optional `type_hint`{.docutils .literal} can be used to further
specify the :ref:\`Resource\<class_Resource\>\` type that should be
handled by the
:ref:\`ResourceFormatLoader\<class_ResourceFormatLoader\>\`. Anything
that inherits from :ref:\`Resource\<class_Resource\>\` can be used as a
type hint, for example :ref:\`Image\<class_Image\>\`.

The `cache_mode`{.docutils .literal} property defines whether and how
the cache should be used or updated when loading the resource.

Returns an empty resource if no
:ref:\`ResourceFormatLoader\<class_ResourceFormatLoader\>\` could handle
the file, and prints an error if no file is found at the specified path.

GDScript has a simplified
:ref:\`@GDScript.load()\<class_@GDScript_method_load\>\` built-in
method which can be used in most situations, leaving the use of
**ResourceLoader** for more advanced scenarios.

**Note:** If
:ref:\`ProjectSettings.editor/export/convert_text_resources_to_binary\<class_ProjectSettings_property_editor/export/convert_text_resources_to_binary\>\`
is `true`{.docutils .literal},
:ref:\`@GDScript.load()\<class_@GDScript_method_load\>\` will not be
able to read converted files in an exported project. If you rely on
run-time loading of files present within the PCK, set
:ref:\`ProjectSettings.editor/export/convert_text_resources_to_binary\<class_ProjectSettings_property_editor/export/convert_text_resources_to_binary\>\`
to `false`{.docutils .literal}.

**Note:** Relative paths will be prefixed with [`"res://"`{.docutils
.literal}](.pre) before loading, to avoid unexpected results make sure
your paths are absolute.

------------------------------------------------------------------------

:ref:\`Resource\<class_Resource\>\` **load_threaded_get**(path:
:ref:\`String\<class_String\>\`)
:ref:\`🔗\<class_ResourceLoader_method_load_threaded_get\>\`

Returns the resource loaded by
:ref:\`load_threaded_request()\<class_ResourceLoader_method_load_threaded_request\>\`.

If this is called before the loading thread is done (i.e.
:ref:\`load_threaded_get_status()\<class_ResourceLoader_method_load_threaded_get_status\>\`
is not
:ref:\`THREAD_LOAD_LOADED\<class_ResourceLoader_constant_THREAD_LOAD_LOADED\>\`),
the calling thread will be blocked until the resource has finished
loading. However, it\'s recommended to use
:ref:\`load_threaded_get_status()\<class_ResourceLoader_method_load_threaded_get_status\>\`
to known when the load has actually completed.

------------------------------------------------------------------------

:ref:\`ThreadLoadStatus\<enum_ResourceLoader_ThreadLoadStatus\>\`
**load_threaded_get_status**(path: :ref:\`String\<class_String\>\`,
progress: :ref:\`Array\<class_Array\>\` = \[\])
:ref:\`🔗\<class_ResourceLoader_method_load_threaded_get_status\>\`

Returns the status of a threaded loading operation started with
:ref:\`load_threaded_request()\<class_ResourceLoader_method_load_threaded_request\>\`
for the resource at `path`{.docutils .literal}.

An array variable can optionally be passed via `progress`{.docutils
.literal}, and will return a one-element array containing the ratio of
completion of the threaded loading (between `0.0`{.docutils .literal}
and `1.0`{.docutils .literal}).

**Note:** The recommended way of using this method is to call it during
different frames (e.g., in
:ref:\`Node._process()\<class_Node_private_method__process\>\`,
instead of a loop).

------------------------------------------------------------------------

:ref:\`Error\<enum_@GlobalScope_Error\>\`
**load_threaded_request**(path: :ref:\`String\<class_String\>\`,
type_hint: :ref:\`String\<class_String\>\` = \"\", use_sub_threads:
:ref:\`bool\<class_bool\>\` = false, cache_mode:
:ref:\`CacheMode\<enum_ResourceLoader_CacheMode\>\` = 1)
:ref:\`🔗\<class_ResourceLoader_method_load_threaded_request\>\`

Loads the resource using threads. If `use_sub_threads`{.docutils
.literal} is `true`{.docutils .literal}, multiple threads will be used
to load the resource, which makes loading faster, but may affect the
main thread (and thus cause game slowdowns).

The `cache_mode`{.docutils .literal} parameter defines whether and how
the cache should be used or updated when loading the resource.

------------------------------------------------------------------------

\|void\| **remove_resource_format_loader**(format_loader:
:ref:\`ResourceFormatLoader\<class_ResourceFormatLoader\>\`)
:ref:\`🔗\<class_ResourceLoader_method_remove_resource_format_loader\>\`

Unregisters the given
:ref:\`ResourceFormatLoader\<class_ResourceFormatLoader\>\`.

------------------------------------------------------------------------

\|void\| **set_abort_on_missing_resources**(abort:
:ref:\`bool\<class_bool\>\`)
:ref:\`🔗\<class_ResourceLoader_method_set_abort_on_missing_resources\>\`

Changes the behavior on missing sub-resources. The default behavior is
to abort loading.
:::
::::::::
:::::::::
