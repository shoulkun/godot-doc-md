::::::: document
  ------------- ------
  github_url:   hide
  ------------- ------

:::::: {#pckpacker .section}
[]{#class-pckpacker}

# PCKPacker

**Inherits:** :ref:\`RefCounted\<class_RefCounted\>\` **\<**
:ref:\`Object\<class_Object\>\`

Creates packages that can be loaded into a running project.

::: {#description .classref-introduction-group .section}
## Description

The **PCKPacker** is used to create packages that can be loaded into a
running project using
:ref:\`ProjectSettings.load_resource_pack()\<class_ProjectSettings_method_load_resource_pack\>\`.

The above **PCKPacker** creates package `test.pck`{.docutils .literal},
then adds a file named `text.txt`{.docutils .literal} at the root of the
package.

**Note:** PCK is Godot\'s own pack file format. To create ZIP archives
that can be read by any program, use
:ref:\`ZIPPacker\<class_ZIPPacker\>\` instead.
:::

::: {#methods .classref-reftable-group .section}
## Methods

  -------------------------------------------- -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------
  :ref:\`Error\<enum_@GlobalScope_Error\>\`   :ref:\`add_file\<class_PCKPacker_method_add_file\>\`(target_path: :ref:\`String\<class_String\>\`, source_path: :ref:\`String\<class_String\>\`, encrypt: :ref:\`bool\<class_bool\>\` = false)
  :ref:\`Error\<enum_@GlobalScope_Error\>\`   :ref:\`add_file_removal\<class_PCKPacker_method_add_file_removal\>\`(target_path: :ref:\`String\<class_String\>\`)
  :ref:\`Error\<enum_@GlobalScope_Error\>\`   :ref:\`flush\<class_PCKPacker_method_flush\>\`(verbose: :ref:\`bool\<class_bool\>\` = false)
  :ref:\`Error\<enum_@GlobalScope_Error\>\`   :ref:\`pck_start\<class_PCKPacker_method_pck_start\>\`(pck_path: :ref:\`String\<class_String\>\`, alignment: :ref:\`int\<class_int\>\` = 32, key: :ref:\`String\<class_String\>\` = \"0000000000000000000000000000000000000000000000000000000000000000\", encrypt_directory: :ref:\`bool\<class_bool\>\` = false)
  -------------------------------------------- -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------
:::

------------------------------------------------------------------------

::: {#method-descriptions .classref-descriptions-group .section}
## Method Descriptions

:ref:\`Error\<enum_@GlobalScope_Error\>\` **add_file**(target_path:
:ref:\`String\<class_String\>\`, source_path:
:ref:\`String\<class_String\>\`, encrypt: :ref:\`bool\<class_bool\>\` =
false) :ref:\`🔗\<class_PCKPacker_method_add_file\>\`

Adds the `source_path`{.docutils .literal} file to the current PCK
package at the `target_path`{.docutils .literal} internal path. The
[`res://`{.docutils .literal}](.pre) prefix for `target_path`{.docutils
.literal} is optional and stripped internally. File content is
immediately written to the PCK.

------------------------------------------------------------------------

:ref:\`Error\<enum_@GlobalScope_Error\>\`
**add_file_removal**(target_path: :ref:\`String\<class_String\>\`)
:ref:\`🔗\<class_PCKPacker_method_add_file_removal\>\`

Registers a file removal of the `target_path`{.docutils .literal}
internal path to the PCK. This is mainly used for patches. If the file
at this path has been loaded from a previous PCK, it will be removed.
The [`res://`{.docutils .literal}](.pre) prefix for
`target_path`{.docutils .literal} is optional and stripped internally.

------------------------------------------------------------------------

:ref:\`Error\<enum_@GlobalScope_Error\>\` **flush**(verbose:
:ref:\`bool\<class_bool\>\` = false)
:ref:\`🔗\<class_PCKPacker_method_flush\>\`

Writes the file directory and closes the PCK. If `verbose`{.docutils
.literal} is `true`{.docutils .literal}, a list of files added will be
printed to the console for easier debugging.

**Note:** **PCKPacker** will automatically flush when it\'s freed, which
happens when it goes out of scope or when it gets assigned with
`null`{.docutils .literal}. In C# the reference must be disposed after
use, either with the `using`{.docutils .literal} statement or by calling
the `Dispose`{.docutils .literal} method directly.

------------------------------------------------------------------------

:ref:\`Error\<enum_@GlobalScope_Error\>\` **pck_start**(pck_path:
:ref:\`String\<class_String\>\`, alignment: :ref:\`int\<class_int\>\` =
32, key: :ref:\`String\<class_String\>\` =
\"0000000000000000000000000000000000000000000000000000000000000000\",
encrypt_directory: :ref:\`bool\<class_bool\>\` = false)
:ref:\`🔗\<class_PCKPacker_method_pck_start\>\`

Creates a new PCK file at the file path `pck_path`{.docutils .literal}.
The `.pck`{.docutils .literal} file extension isn\'t added
automatically, so it should be part of `pck_path`{.docutils .literal}
(even though it\'s not required).
:::
::::::
:::::::
