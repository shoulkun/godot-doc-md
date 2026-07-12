::::::: document
  ------------- ------
  github_url:   hide
  ------------- ------

:::::: {#editorfilesystemdirectory .section}
[]{#class-editorfilesystemdirectory}

# EditorFileSystemDirectory

**Inherits:** :ref:\`Object\<class_Object\>\`

A directory for the resource filesystem.

::: {#description .classref-introduction-group .section}
## Description

A more generalized, low-level variation of the directory concept.
:::

::: {#methods .classref-reftable-group .section}
## Methods

  ----------------------------------------------------------------------- ----------------------------------------------------------------------------------------------------------------------------------------------------------
  :ref:\`int\<class_int\>\`                                               :ref:\`find_dir_index\<class_EditorFileSystemDirectory_method_find_dir_index\>\`(name: :ref:\`String\<class_String\>\`) \|const\|
  :ref:\`int\<class_int\>\`                                               :ref:\`find_file_index\<class_EditorFileSystemDirectory_method_find_file_index\>\`(name: :ref:\`String\<class_String\>\`) \|const\|
  :ref:\`String\<class_String\>\`                                         :ref:\`get_file\<class_EditorFileSystemDirectory_method_get_file\>\`(idx: :ref:\`int\<class_int\>\`) \|const\|
  :ref:\`int\<class_int\>\`                                               :ref:\`get_file_count\<class_EditorFileSystemDirectory_method_get_file_count\>\`() \|const\|
  :ref:\`bool\<class_bool\>\`                                             :ref:\`get_file_import_is_valid\<class_EditorFileSystemDirectory_method_get_file_import_is_valid\>\`(idx: :ref:\`int\<class_int\>\`) \|const\|
  :ref:\`String\<class_String\>\`                                         :ref:\`get_file_path\<class_EditorFileSystemDirectory_method_get_file_path\>\`(idx: :ref:\`int\<class_int\>\`) \|const\|
  :ref:\`String\<class_String\>\`                                         :ref:\`get_file_script_class_extends\<class_EditorFileSystemDirectory_method_get_file_script_class_extends\>\`(idx: :ref:\`int\<class_int\>\`) \|const\|
  :ref:\`String\<class_String\>\`                                         :ref:\`get_file_script_class_name\<class_EditorFileSystemDirectory_method_get_file_script_class_name\>\`(idx: :ref:\`int\<class_int\>\`) \|const\|
  :ref:\`StringName\<class_StringName\>\`                                 :ref:\`get_file_type\<class_EditorFileSystemDirectory_method_get_file_type\>\`(idx: :ref:\`int\<class_int\>\`) \|const\|
  :ref:\`String\<class_String\>\`                                         :ref:\`get_name\<class_EditorFileSystemDirectory_method_get_name\>\`()
  :ref:\`EditorFileSystemDirectory\<class_EditorFileSystemDirectory\>\`   :ref:\`get_parent\<class_EditorFileSystemDirectory_method_get_parent\>\`()
  :ref:\`String\<class_String\>\`                                         :ref:\`get_path\<class_EditorFileSystemDirectory_method_get_path\>\`() \|const\|
  :ref:\`EditorFileSystemDirectory\<class_EditorFileSystemDirectory\>\`   :ref:\`get_subdir\<class_EditorFileSystemDirectory_method_get_subdir\>\`(idx: :ref:\`int\<class_int\>\`)
  :ref:\`int\<class_int\>\`                                               :ref:\`get_subdir_count\<class_EditorFileSystemDirectory_method_get_subdir_count\>\`() \|const\|
  ----------------------------------------------------------------------- ----------------------------------------------------------------------------------------------------------------------------------------------------------
:::

------------------------------------------------------------------------

::: {#method-descriptions .classref-descriptions-group .section}
## Method Descriptions

:ref:\`int\<class_int\>\` **find_dir_index**(name:
:ref:\`String\<class_String\>\`) \|const\|
:ref:\`🔗\<class_EditorFileSystemDirectory_method_find_dir_index\>\`

Returns the index of the directory with name `name`{.docutils .literal}
or [`-1`{.docutils .literal}](.pre) if not found.

------------------------------------------------------------------------

:ref:\`int\<class_int\>\` **find_file_index**(name:
:ref:\`String\<class_String\>\`) \|const\|
:ref:\`🔗\<class_EditorFileSystemDirectory_method_find_file_index\>\`

Returns the index of the file with name `name`{.docutils .literal} or
[`-1`{.docutils .literal}](.pre) if not found.

------------------------------------------------------------------------

:ref:\`String\<class_String\>\` **get_file**(idx:
:ref:\`int\<class_int\>\`) \|const\|
:ref:\`🔗\<class_EditorFileSystemDirectory_method_get_file\>\`

Returns the name of the file at index `idx`{.docutils .literal}.

------------------------------------------------------------------------

:ref:\`int\<class_int\>\` **get_file_count**() \|const\|
:ref:\`🔗\<class_EditorFileSystemDirectory_method_get_file_count\>\`

Returns the number of files in this directory.

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **get_file_import_is_valid**(idx:
:ref:\`int\<class_int\>\`) \|const\|
:ref:\`🔗\<class_EditorFileSystemDirectory_method_get_file_import_is_valid\>\`

Returns `true`{.docutils .literal} if the file at index `idx`{.docutils
.literal} imported properly.

------------------------------------------------------------------------

:ref:\`String\<class_String\>\` **get_file_path**(idx:
:ref:\`int\<class_int\>\`) \|const\|
:ref:\`🔗\<class_EditorFileSystemDirectory_method_get_file_path\>\`

Returns the path to the file at index `idx`{.docutils .literal}.

------------------------------------------------------------------------

:ref:\`String\<class_String\>\` **get_file_script_class_extends**(idx:
:ref:\`int\<class_int\>\`) \|const\|
:ref:\`🔗\<class_EditorFileSystemDirectory_method_get_file_script_class_extends\>\`

Returns the base class of the script class defined in the file at index
`idx`{.docutils .literal}. If the file doesn\'t define a script class
using the `class_name`{.docutils .literal} syntax, this will return an
empty string.

------------------------------------------------------------------------

:ref:\`String\<class_String\>\` **get_file_script_class_name**(idx:
:ref:\`int\<class_int\>\`) \|const\|
:ref:\`🔗\<class_EditorFileSystemDirectory_method_get_file_script_class_name\>\`

Returns the name of the script class defined in the file at index
`idx`{.docutils .literal}. If the file doesn\'t define a script class
using the `class_name`{.docutils .literal} syntax, this will return an
empty string.

------------------------------------------------------------------------

:ref:\`StringName\<class_StringName\>\` **get_file_type**(idx:
:ref:\`int\<class_int\>\`) \|const\|
:ref:\`🔗\<class_EditorFileSystemDirectory_method_get_file_type\>\`

Returns the resource type of the file at index `idx`{.docutils
.literal}. This returns a string such as `"Resource"`{.docutils
.literal} or `"GDScript"`{.docutils .literal}, *not* a file extension
such as `".gd"`{.docutils .literal}.

------------------------------------------------------------------------

:ref:\`String\<class_String\>\` **get_name**()
:ref:\`🔗\<class_EditorFileSystemDirectory_method_get_name\>\`

Returns the name of this directory.

------------------------------------------------------------------------

:ref:\`EditorFileSystemDirectory\<class_EditorFileSystemDirectory\>\`
**get_parent**()
:ref:\`🔗\<class_EditorFileSystemDirectory_method_get_parent\>\`

Returns the parent directory for this directory or `null`{.docutils
.literal} if called on a directory at [`res://`{.docutils
.literal}](.pre) or [`user://`{.docutils .literal}](.pre).

------------------------------------------------------------------------

:ref:\`String\<class_String\>\` **get_path**() \|const\|
:ref:\`🔗\<class_EditorFileSystemDirectory_method_get_path\>\`

Returns the path to this directory.

------------------------------------------------------------------------

:ref:\`EditorFileSystemDirectory\<class_EditorFileSystemDirectory\>\`
**get_subdir**(idx: :ref:\`int\<class_int\>\`)
:ref:\`🔗\<class_EditorFileSystemDirectory_method_get_subdir\>\`

Returns the subdirectory at index `idx`{.docutils .literal}.

------------------------------------------------------------------------

:ref:\`int\<class_int\>\` **get_subdir_count**() \|const\|
:ref:\`🔗\<class_EditorFileSystemDirectory_method_get_subdir_count\>\`

Returns the number of subdirectories in this directory.
:::
::::::
:::::::
