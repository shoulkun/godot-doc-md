::::::: document
  ------------- ------
  github_url:   hide
  ------------- ------

:::::: {#editorfilesystemimportformatsupportquery .section}
[]{#class-editorfilesystemimportformatsupportquery}

# EditorFileSystemImportFormatSupportQuery

**Inherits:** :ref:\`RefCounted\<class_RefCounted\>\` **\<**
:ref:\`Object\<class_Object\>\`

Used to query and configure import format support.

::: {#description .classref-introduction-group .section}
## Description

This class is used to query and configure a certain import format. It is
used in conjunction with asset format import plugins.
:::

::: {#methods .classref-reftable-group .section}
## Methods

  ------------------------------------------------------- -------------------------------------------------------------------------------------------------------------------------------------------------------------
  :ref:\`PackedStringArray\<class_PackedStringArray\>\`   :ref:\`_get_file_extensions\<class_EditorFileSystemImportFormatSupportQuery_private_method__get_file_extensions\>\`() \|virtual\| \|required\| \|const\|
  :ref:\`bool\<class_bool\>\`                             :ref:\`_is_active\<class_EditorFileSystemImportFormatSupportQuery_private_method__is_active\>\`() \|virtual\| \|required\| \|const\|
  :ref:\`bool\<class_bool\>\`                             :ref:\`_query\<class_EditorFileSystemImportFormatSupportQuery_private_method__query\>\`() \|virtual\| \|required\| \|const\|
  ------------------------------------------------------- -------------------------------------------------------------------------------------------------------------------------------------------------------------
:::

------------------------------------------------------------------------

::: {#method-descriptions .classref-descriptions-group .section}
## Method Descriptions

:ref:\`PackedStringArray\<class_PackedStringArray\>\`
**_get_file_extensions**() \|virtual\| \|required\| \|const\|
:ref:\`🔗\<class_EditorFileSystemImportFormatSupportQuery_private_method__get_file_extensions\>\`

Return the file extensions supported.

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **_is_active**() \|virtual\| \|required\|
\|const\|
:ref:\`🔗\<class_EditorFileSystemImportFormatSupportQuery_private_method__is_active\>\`

Return whether this importer is active.

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **_query**() \|virtual\| \|required\|
\|const\|
:ref:\`🔗\<class_EditorFileSystemImportFormatSupportQuery_private_method__query\>\`

Query support. Return `false`{.docutils .literal} if import must not
continue.
:::
::::::
:::::::
