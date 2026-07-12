github_url
:   hide

# EditorFileSystemImportFormatSupportQuery {#class_EditorFileSystemImportFormatSupportQuery}

**Inherits:** [RefCounted](#class_RefCounted) **\<** [Object](#class_Object)

Used to query and configure import format support.

## Description

This class is used to query and configure a certain import format. It is used in conjunction with asset format import plugins.

## Methods

------------------------------------------------------------------------

## Method Descriptions

::: {#class_EditorFileSystemImportFormatSupportQuery_private_method__get_file_extensions}
:::

[PackedStringArray](#class_PackedStringArray) **\_get_file_extensions**() virtual (This method should typically be overridden by the user to have any effect.) required (This method is required to be overridden when extending its base class.) const (This method has no side effects. It doesn\'t modify any of the instance\'s member variables.) [🔗](#class_EditorFileSystemImportFormatSupportQuery_private_method__get_file_extensions)

Return the file extensions supported.

------------------------------------------------------------------------

::: {#class_EditorFileSystemImportFormatSupportQuery_private_method__is_active}
:::

[bool](#class_bool) **\_is_active**() virtual (This method should typically be overridden by the user to have any effect.) required (This method is required to be overridden when extending its base class.) const (This method has no side effects. It doesn\'t modify any of the instance\'s member variables.) [🔗](#class_EditorFileSystemImportFormatSupportQuery_private_method__is_active)

Return whether this importer is active.

------------------------------------------------------------------------

::: {#class_EditorFileSystemImportFormatSupportQuery_private_method__query}
:::

[bool](#class_bool) **\_query**() virtual (This method should typically be overridden by the user to have any effect.) required (This method is required to be overridden when extending its base class.) const (This method has no side effects. It doesn\'t modify any of the instance\'s member variables.) [🔗](#class_EditorFileSystemImportFormatSupportQuery_private_method__query)

Query support. Return `false` if import must not continue.
