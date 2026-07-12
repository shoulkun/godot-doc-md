:::::::::: document
  ------------- ------
  github_url:   hide
  ------------- ------

::::::::: {#resourceformatloader .section}
[]{#class-resourceformatloader}

# ResourceFormatLoader

**Inherits:** :ref:\`RefCounted\<class_RefCounted\>\` **\<**
:ref:\`Object\<class_Object\>\`

Loads a specific resource type from a file.

::: {#description .classref-introduction-group .section}
## Description

Godot loads resources in the editor or in exported games using
ResourceFormatLoaders. They are queried automatically via the
:ref:\`ResourceLoader\<class_ResourceLoader\>\` singleton, or when a
resource with internal dependencies is loaded. Each file type may load
as a different resource type, so multiple ResourceFormatLoaders are
registered in the engine.

Extending this class allows you to define your own loader. Be sure to
respect the documented return types and values. You should give it a
global class name with `class_name`{.docutils .literal} for it to be
registered. Like built-in ResourceFormatLoaders, it will be called
automatically when loading resources of its handled type(s). You may
also implement a
:ref:\`ResourceFormatSaver\<class_ResourceFormatSaver\>\`.

**Note:** You can also extend
:ref:\`EditorImportPlugin\<class_EditorImportPlugin\>\` if the resource
type you need exists but Godot is unable to load its format. Choosing
one way over another depends on if the format is suitable or not for the
final exported game. For example, it\'s better to import
`.png`{.docutils .literal} textures as `.ctex`{.docutils .literal}
(:ref:\`CompressedTexture2D\<class_CompressedTexture2D\>\`) first, so
they can be loaded with better efficiency on the graphics card.
:::

::: {#methods .classref-reftable-group .section}
## Methods

  ------------------------------------------------------- -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------
  :ref:\`bool\<class_bool\>\`                             :ref:\`_exists\<class_ResourceFormatLoader_private_method__exists\>\`(path: :ref:\`String\<class_String\>\`) \|virtual\| \|const\|
  :ref:\`PackedStringArray\<class_PackedStringArray\>\`   :ref:\`_get_classes_used\<class_ResourceFormatLoader_private_method__get_classes_used\>\`(path: :ref:\`String\<class_String\>\`) \|virtual\| \|const\|
  :ref:\`PackedStringArray\<class_PackedStringArray\>\`   :ref:\`_get_dependencies\<class_ResourceFormatLoader_private_method__get_dependencies\>\`(path: :ref:\`String\<class_String\>\`, add_types: :ref:\`bool\<class_bool\>\`) \|virtual\| \|const\|
  :ref:\`PackedStringArray\<class_PackedStringArray\>\`   :ref:\`_get_recognized_extensions\<class_ResourceFormatLoader_private_method__get_recognized_extensions\>\`() \|virtual\| \|const\|
  :ref:\`String\<class_String\>\`                         :ref:\`_get_resource_script_class\<class_ResourceFormatLoader_private_method__get_resource_script_class\>\`(path: :ref:\`String\<class_String\>\`) \|virtual\| \|const\|
  :ref:\`String\<class_String\>\`                         :ref:\`_get_resource_type\<class_ResourceFormatLoader_private_method__get_resource_type\>\`(path: :ref:\`String\<class_String\>\`) \|virtual\| \|const\|
  :ref:\`int\<class_int\>\`                               :ref:\`_get_resource_uid\<class_ResourceFormatLoader_private_method__get_resource_uid\>\`(path: :ref:\`String\<class_String\>\`) \|virtual\| \|const\|
  :ref:\`bool\<class_bool\>\`                             :ref:\`_handles_type\<class_ResourceFormatLoader_private_method__handles_type\>\`(type: :ref:\`StringName\<class_StringName\>\`) \|virtual\| \|const\|
  :ref:\`Variant\<class_Variant\>\`                       :ref:\`_load\<class_ResourceFormatLoader_private_method__load\>\`(path: :ref:\`String\<class_String\>\`, original_path: :ref:\`String\<class_String\>\`, use_sub_threads: :ref:\`bool\<class_bool\>\`, cache_mode: :ref:\`int\<class_int\>\`) \|virtual\| \|required\| \|const\|
  :ref:\`bool\<class_bool\>\`                             :ref:\`_recognize_path\<class_ResourceFormatLoader_private_method__recognize_path\>\`(path: :ref:\`String\<class_String\>\`, type: :ref:\`StringName\<class_StringName\>\`) \|virtual\| \|const\|
  :ref:\`Error\<enum_@GlobalScope_Error\>\`              :ref:\`_rename_dependencies\<class_ResourceFormatLoader_private_method__rename_dependencies\>\`(path: :ref:\`String\<class_String\>\`, renames: :ref:\`Dictionary\<class_Dictionary\>\`) \|virtual\| \|const\|
  ------------------------------------------------------- -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------
:::

------------------------------------------------------------------------

::: {#enumerations .classref-descriptions-group .section}
## Enumerations

enum **CacheMode**: :ref:\`🔗\<enum_ResourceFormatLoader_CacheMode\>\`

:ref:\`CacheMode\<enum_ResourceFormatLoader_CacheMode\>\`
**CACHE_MODE_IGNORE** = `0`{.docutils .literal}

Neither the main resource (the one requested to be loaded) nor any of
its subresources are retrieved from cache nor stored into it.
Dependencies (external resources) are loaded with
:ref:\`CACHE_MODE_REUSE\<class_ResourceFormatLoader_constant_CACHE_MODE_REUSE\>\`.

:ref:\`CacheMode\<enum_ResourceFormatLoader_CacheMode\>\`
**CACHE_MODE_REUSE** = `1`{.docutils .literal}

The main resource (the one requested to be loaded), its subresources,
and its dependencies (external resources) are retrieved from cache if
present, instead of loaded. Those not cached are loaded and then stored
into the cache. The same rules are propagated recursively down the tree
of dependencies (external resources).

:ref:\`CacheMode\<enum_ResourceFormatLoader_CacheMode\>\`
**CACHE_MODE_REPLACE** = `2`{.docutils .literal}

Like
:ref:\`CACHE_MODE_REUSE\<class_ResourceFormatLoader_constant_CACHE_MODE_REUSE\>\`,
but the cache is checked for the main resource (the one requested to be
loaded) as well as for each of its subresources. Those already in the
cache, as long as the loaded and cached types match, have their data
refreshed from storage into the already existing instances. Otherwise,
they are recreated as completely new objects.

:ref:\`CacheMode\<enum_ResourceFormatLoader_CacheMode\>\`
**CACHE_MODE_IGNORE_DEEP** = `3`{.docutils .literal}

Like
:ref:\`CACHE_MODE_IGNORE\<class_ResourceFormatLoader_constant_CACHE_MODE_IGNORE\>\`,
but propagated recursively down the tree of dependencies (external
resources).

:ref:\`CacheMode\<enum_ResourceFormatLoader_CacheMode\>\`
**CACHE_MODE_REPLACE_DEEP** = `4`{.docutils .literal}

Like
:ref:\`CACHE_MODE_REPLACE\<class_ResourceFormatLoader_constant_CACHE_MODE_REPLACE\>\`,
but propagated recursively down the tree of dependencies (external
resources).
:::

------------------------------------------------------------------------

::::: {#method-descriptions .classref-descriptions-group .section}
## Method Descriptions

:ref:\`bool\<class_bool\>\` **_exists**(path:
:ref:\`String\<class_String\>\`) \|virtual\| \|const\|
:ref:\`🔗\<class_ResourceFormatLoader_private_method__exists\>\`

::: {.contribute .docutils .container}
There is currently no description for this method. Please help us by
[contributing
one](https://contributing.godotengine.org/en/latest/documentation/class_reference.html){.reference
.external}!
:::

------------------------------------------------------------------------

:ref:\`PackedStringArray\<class_PackedStringArray\>\`
**_get_classes_used**(path: :ref:\`String\<class_String\>\`)
\|virtual\| \|const\|
:ref:\`🔗\<class_ResourceFormatLoader_private_method__get_classes_used\>\`

::: {.contribute .docutils .container}
There is currently no description for this method. Please help us by
[contributing
one](https://contributing.godotengine.org/en/latest/documentation/class_reference.html){.reference
.external}!
:::

------------------------------------------------------------------------

:ref:\`PackedStringArray\<class_PackedStringArray\>\`
**_get_dependencies**(path: :ref:\`String\<class_String\>\`, add_types:
:ref:\`bool\<class_bool\>\`) \|virtual\| \|const\|
:ref:\`🔗\<class_ResourceFormatLoader_private_method__get_dependencies\>\`

Should return the dependencies for the resource at the given
`path`{.docutils .literal}. Each dependency is a string composed of one
to three sections separated by `::`{.docutils .literal}, with trailing
empty sections omitted:

- The first section should contain the UID if the resource has one.
  Otherwise, it should contain the file path.
- The second section should contain the class name of the dependency if
  `add_types`{.docutils .literal} is `true`{.docutils .literal}.
  Otherwise, it should be empty.
- The third section should contain the fallback path if the resource has
  a UID. Otherwise, it should be empty.

``` literal-block

func _get_dependencies(path, add_types):
    return [
        "uid://fqgvuwrkuixh::Script::res://script.gd",
        "uid://fqgvuwrkuixh::::res://script.gd",
        "res://script.gd::Script",
        "res://script.gd",
    ]
```

**Note:** Custom resource types defined by scripts aren\'t known by the
:ref:\`ClassDB\<class_ClassDB\>\`, so `"Resource"`{.docutils .literal}
can be used for the class name.

------------------------------------------------------------------------

:ref:\`PackedStringArray\<class_PackedStringArray\>\`
**_get_recognized_extensions**() \|virtual\| \|const\|
:ref:\`🔗\<class_ResourceFormatLoader_private_method__get_recognized_extensions\>\`

Gets the list of extensions for files this loader is able to read.

------------------------------------------------------------------------

:ref:\`String\<class_String\>\` **_get_resource_script_class**(path:
:ref:\`String\<class_String\>\`) \|virtual\| \|const\|
:ref:\`🔗\<class_ResourceFormatLoader_private_method__get_resource_script_class\>\`

Returns the script class name associated with the
:ref:\`Resource\<class_Resource\>\` under the given `path`{.docutils
.literal}. If the resource has no script or the script isn\'t a named
class, it should return `""`{.docutils .literal}.

------------------------------------------------------------------------

:ref:\`String\<class_String\>\` **_get_resource_type**(path:
:ref:\`String\<class_String\>\`) \|virtual\| \|const\|
:ref:\`🔗\<class_ResourceFormatLoader_private_method__get_resource_type\>\`

Gets the class name of the resource associated with the given path. If
the loader cannot handle it, it should return `""`{.docutils .literal}.

**Note:** Custom resource types defined by scripts aren\'t known by the
:ref:\`ClassDB\<class_ClassDB\>\`, so you might just return
`"Resource"`{.docutils .literal} for them.

------------------------------------------------------------------------

:ref:\`int\<class_int\>\` **_get_resource_uid**(path:
:ref:\`String\<class_String\>\`) \|virtual\| \|const\|
:ref:\`🔗\<class_ResourceFormatLoader_private_method__get_resource_uid\>\`

Should return the unique ID for the resource associated with the given
path. If this method is not overridden, a `.uid`{.docutils .literal}
file is generated along with the resource file, containing the unique
ID.

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **_handles_type**(type:
:ref:\`StringName\<class_StringName\>\`) \|virtual\| \|const\|
:ref:\`🔗\<class_ResourceFormatLoader_private_method__handles_type\>\`

Tells which resource class this loader can load.

**Note:** Custom resource types defined by scripts aren\'t known by the
:ref:\`ClassDB\<class_ClassDB\>\`, so you might just handle
`"Resource"`{.docutils .literal} for them.

------------------------------------------------------------------------

:ref:\`Variant\<class_Variant\>\` **_load**(path:
:ref:\`String\<class_String\>\`, original_path:
:ref:\`String\<class_String\>\`, use_sub_threads:
:ref:\`bool\<class_bool\>\`, cache_mode: :ref:\`int\<class_int\>\`)
\|virtual\| \|required\| \|const\|
:ref:\`🔗\<class_ResourceFormatLoader_private_method__load\>\`

Loads a resource when the engine finds this loader to be compatible. If
the loaded resource is the result of an import,
`original_path`{.docutils .literal} will target the source file. Returns
a :ref:\`Resource\<class_Resource\>\` object on success, or an
:ref:\`Error\<enum_@GlobalScope_Error\>\` constant in case of failure.

The `cache_mode`{.docutils .literal} property defines whether and how
the cache should be used or updated when loading the resource. See
:ref:\`CacheMode\<enum_ResourceFormatLoader_CacheMode\>\` for details.

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **_recognize_path**(path:
:ref:\`String\<class_String\>\`, type:
:ref:\`StringName\<class_StringName\>\`) \|virtual\| \|const\|
:ref:\`🔗\<class_ResourceFormatLoader_private_method__recognize_path\>\`

Tells whether or not this loader should load a resource from its
resource path for a given type.

If it is not implemented, the default behavior returns whether the
path\'s extension is within the ones provided by
:ref:\`_get_recognized_extensions()\<class_ResourceFormatLoader_private_method__get_recognized_extensions\>\`,
and if the type is within the ones provided by
:ref:\`_get_resource_type()\<class_ResourceFormatLoader_private_method__get_resource_type\>\`.

------------------------------------------------------------------------

:ref:\`Error\<enum_@GlobalScope_Error\>\`
**_rename_dependencies**(path: :ref:\`String\<class_String\>\`,
renames: :ref:\`Dictionary\<class_Dictionary\>\`) \|virtual\| \|const\|
:ref:\`🔗\<class_ResourceFormatLoader_private_method__rename_dependencies\>\`

If implemented, renames dependencies within the given resource and saves
it. `renames`{.docutils .literal} is a dictionary
`{ String => String }`{.docutils .literal} mapping old dependency paths
to new paths.

Returns :ref:\`@GlobalScope.OK\<class_@GlobalScope_constant_OK\>\` on
success, or an :ref:\`Error\<enum_@GlobalScope_Error\>\` constant in
case of failure.
:::::
:::::::::
::::::::::
