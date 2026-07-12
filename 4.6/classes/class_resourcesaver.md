:::::::: document
  ------------- ------
  github_url:   hide
  ------------- ------

::::::: {#resourcesaver .section}
[]{#class-resourcesaver}

# ResourceSaver

**Inherits:** :ref:\`Object\<class_Object\>\`

A singleton for saving :ref:\`Resource\<class_Resource\>\`s to the
filesystem.

::: {#description .classref-introduction-group .section}
## Description

A singleton for saving resource types to the filesystem.

It uses the many
:ref:\`ResourceFormatSaver\<class_ResourceFormatSaver\>\` classes
registered in the engine (either built-in or from a plugin) to save
resource data to text-based (e.g. `.tres`{.docutils .literal} or
`.tscn`{.docutils .literal}) or binary files (e.g. `.res`{.docutils
.literal} or `.scn`{.docutils .literal}).
:::

::: {#methods .classref-reftable-group .section}
## Methods

  ------------------------------------------------------- --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------
  \|void\|                                                :ref:\`add_resource_format_saver\<class_ResourceSaver_method_add_resource_format_saver\>\`(format_saver: :ref:\`ResourceFormatSaver\<class_ResourceFormatSaver\>\`, at_front: :ref:\`bool\<class_bool\>\` = false)
  :ref:\`PackedStringArray\<class_PackedStringArray\>\`   :ref:\`get_recognized_extensions\<class_ResourceSaver_method_get_recognized_extensions\>\`(type: :ref:\`Resource\<class_Resource\>\`)
  :ref:\`int\<class_int\>\`                               :ref:\`get_resource_id_for_path\<class_ResourceSaver_method_get_resource_id_for_path\>\`(path: :ref:\`String\<class_String\>\`, generate: :ref:\`bool\<class_bool\>\` = false)
  \|void\|                                                :ref:\`remove_resource_format_saver\<class_ResourceSaver_method_remove_resource_format_saver\>\`(format_saver: :ref:\`ResourceFormatSaver\<class_ResourceFormatSaver\>\`)
  :ref:\`Error\<enum_@GlobalScope_Error\>\`              :ref:\`save\<class_ResourceSaver_method_save\>\`(resource: :ref:\`Resource\<class_Resource\>\`, path: :ref:\`String\<class_String\>\` = \"\", flags: \|bitfield\|\[:ref:\`SaverFlags\<enum_ResourceSaver_SaverFlags\>\`\] = 0)
  :ref:\`Error\<enum_@GlobalScope_Error\>\`              :ref:\`set_uid\<class_ResourceSaver_method_set_uid\>\`(resource: :ref:\`String\<class_String\>\`, uid: :ref:\`int\<class_int\>\`)
  ------------------------------------------------------- --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------
:::

------------------------------------------------------------------------

::: {#enumerations .classref-descriptions-group .section}
## Enumerations

flags **SaverFlags**: :ref:\`🔗\<enum_ResourceSaver_SaverFlags\>\`

:ref:\`SaverFlags\<enum_ResourceSaver_SaverFlags\>\` **FLAG_NONE** =
`0`{.docutils .literal}

No resource saving option.

:ref:\`SaverFlags\<enum_ResourceSaver_SaverFlags\>\`
**FLAG_RELATIVE_PATHS** = `1`{.docutils .literal}

Save the resource with a path relative to the scene which uses it.

:ref:\`SaverFlags\<enum_ResourceSaver_SaverFlags\>\`
**FLAG_BUNDLE_RESOURCES** = `2`{.docutils .literal}

Bundles external resources.

:ref:\`SaverFlags\<enum_ResourceSaver_SaverFlags\>\`
**FLAG_CHANGE_PATH** = `4`{.docutils .literal}

Changes the
:ref:\`Resource.resource_path\<class_Resource_property_resource_path\>\`
of the saved resource to match its new location.

:ref:\`SaverFlags\<enum_ResourceSaver_SaverFlags\>\`
**FLAG_OMIT_EDITOR_PROPERTIES** = `8`{.docutils .literal}

Do not save editor-specific metadata (identified by their
`__editor`{.docutils .literal} prefix).

:ref:\`SaverFlags\<enum_ResourceSaver_SaverFlags\>\`
**FLAG_SAVE_BIG_ENDIAN** = `16`{.docutils .literal}

Save as big endian (see
:ref:\`FileAccess.big_endian\<class_FileAccess_property_big_endian\>\`).

:ref:\`SaverFlags\<enum_ResourceSaver_SaverFlags\>\` **FLAG_COMPRESS** =
`32`{.docutils .literal}

Compress the resource on save using
:ref:\`FileAccess.COMPRESSION_ZSTD\<class_FileAccess_constant_COMPRESSION_ZSTD\>\`.
Only available for binary resource types.

:ref:\`SaverFlags\<enum_ResourceSaver_SaverFlags\>\`
**FLAG_REPLACE_SUBRESOURCE_PATHS** = `64`{.docutils .literal}

Take over the paths of the saved subresources (see
:ref:\`Resource.take_over_path()\<class_Resource_method_take_over_path\>\`).
:::

------------------------------------------------------------------------

::: {#method-descriptions .classref-descriptions-group .section}
## Method Descriptions

\|void\| **add_resource_format_saver**(format_saver:
:ref:\`ResourceFormatSaver\<class_ResourceFormatSaver\>\`, at_front:
:ref:\`bool\<class_bool\>\` = false)
:ref:\`🔗\<class_ResourceSaver_method_add_resource_format_saver\>\`

Registers a new
:ref:\`ResourceFormatSaver\<class_ResourceFormatSaver\>\`. The
ResourceSaver will use the ResourceFormatSaver as described in
:ref:\`save()\<class_ResourceSaver_method_save\>\`.

This method is performed implicitly for ResourceFormatSavers written in
GDScript (see :ref:\`ResourceFormatSaver\<class_ResourceFormatSaver\>\`
for more information).

------------------------------------------------------------------------

:ref:\`PackedStringArray\<class_PackedStringArray\>\`
**get_recognized_extensions**(type: :ref:\`Resource\<class_Resource\>\`)
:ref:\`🔗\<class_ResourceSaver_method_get_recognized_extensions\>\`

Returns the list of extensions available for saving a resource of a
given type.

------------------------------------------------------------------------

:ref:\`int\<class_int\>\` **get_resource_id_for_path**(path:
:ref:\`String\<class_String\>\`, generate: :ref:\`bool\<class_bool\>\` =
false)
:ref:\`🔗\<class_ResourceSaver_method_get_resource_id_for_path\>\`

Returns the resource ID for the given path. If `generate`{.docutils
.literal} is `true`{.docutils .literal}, a new resource ID will be
generated if one for the path is not found. If `generate`{.docutils
.literal} is `false`{.docutils .literal} and the path is not found,
:ref:\`ResourceUID.INVALID_ID\<class_ResourceUID_constant_INVALID_ID\>\`
is returned.

------------------------------------------------------------------------

\|void\| **remove_resource_format_saver**(format_saver:
:ref:\`ResourceFormatSaver\<class_ResourceFormatSaver\>\`)
:ref:\`🔗\<class_ResourceSaver_method_remove_resource_format_saver\>\`

Unregisters the given
:ref:\`ResourceFormatSaver\<class_ResourceFormatSaver\>\`.

------------------------------------------------------------------------

:ref:\`Error\<enum_@GlobalScope_Error\>\` **save**(resource:
:ref:\`Resource\<class_Resource\>\`, path:
:ref:\`String\<class_String\>\` = \"\", flags:
\|bitfield\|\[:ref:\`SaverFlags\<enum_ResourceSaver_SaverFlags\>\`\] =
0) :ref:\`🔗\<class_ResourceSaver_method_save\>\`

Saves a resource to disk to the given path, using a
:ref:\`ResourceFormatSaver\<class_ResourceFormatSaver\>\` that
recognizes the resource object. If `path`{.docutils .literal} is empty,
**ResourceSaver** will try to use
:ref:\`Resource.resource_path\<class_Resource_property_resource_path\>\`.

The `flags`{.docutils .literal} bitmask can be specified to customize
the save behavior.

Returns :ref:\`@GlobalScope.OK\<class_@GlobalScope_constant_OK\>\` on
success.

**Note:** When the project is running, any generated UID associated with
the resource will not be saved as the required code is only executed in
editor mode.

------------------------------------------------------------------------

:ref:\`Error\<enum_@GlobalScope_Error\>\` **set_uid**(resource:
:ref:\`String\<class_String\>\`, uid: :ref:\`int\<class_int\>\`)
:ref:\`🔗\<class_ResourceSaver_method_set_uid\>\`

Sets the UID of the given `resource`{.docutils .literal} path to
`uid`{.docutils .literal}. You can generate a new UID using
:ref:\`ResourceUID.create_id()\<class_ResourceUID_method_create_id\>\`.

Since resources will normally get a UID automatically, this method is
only useful in very specific cases.
:::
:::::::
::::::::
