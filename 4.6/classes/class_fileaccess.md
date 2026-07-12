::::::::::: document
  ------------- ------
  github_url:   hide
  ------------- ------

:::::::::: {#fileaccess .section}
[]{#class-fileaccess}

# FileAccess

**Inherits:** :ref:\`RefCounted\<class_RefCounted\>\` **\<**
:ref:\`Object\<class_Object\>\`

Provides methods for file reading and writing operations.

::: {#description .classref-introduction-group .section}
## Description

This class can be used to permanently store data in the user device\'s
file system and to read from it. This is useful for storing game save
data or player configuration files.

**Example:** How to write and read from a file. The file named
`"save_game.dat"`{.docutils .literal} will be stored in the user data
folder, as specified in the :doc:\`Data paths
\<../tutorials/io/data_paths\>\` documentation:

A **FileAccess** instance has its own file cursor, which is the position
in bytes in the file where the next read/write operation will occur.
Functions such as :ref:\`get_8()\<class_FileAccess_method_get_8\>\`,
:ref:\`get_16()\<class_FileAccess_method_get_16\>\`,
:ref:\`store_8()\<class_FileAccess_method_store_8\>\`, and
:ref:\`store_16()\<class_FileAccess_method_store_16\>\` will move the
file cursor forward by the number of bytes read/written. The file cursor
can be moved to a specific position using
:ref:\`seek()\<class_FileAccess_method_seek\>\` or
:ref:\`seek_end()\<class_FileAccess_method_seek_end\>\`, and its
position can be retrieved using
:ref:\`get_position()\<class_FileAccess_method_get_position\>\`.

A **FileAccess** instance will close its file when the instance is
freed. Since it inherits :ref:\`RefCounted\<class_RefCounted\>\`, this
happens automatically when it is no longer in use.
:ref:\`close()\<class_FileAccess_method_close\>\` can be called to close
it earlier. In C#, the reference must be disposed manually, which can be
done with the `using`{.docutils .literal} statement or by calling the
`Dispose`{.docutils .literal} method directly.

**Note:** To access project resources once exported, it is recommended
to use :ref:\`ResourceLoader\<class_ResourceLoader\>\` instead of
**FileAccess**, as some files are converted to engine-specific formats
and their original source files might not be present in the exported PCK
package. If using **FileAccess**, make sure the file is included in the
export by changing its import mode to **Keep File (exported as is)** in
the Import dock, or, for files where this option is not available,
change the non-resource export filter in the Export dialog to include
the file\'s extension (e.g. `*.txt`{.docutils .literal}).

**Note:** Files are automatically closed only if the process exits
\"normally\" (such as by clicking the window manager\'s close button or
pressing :kbd:\`Alt + F4\`). If you stop the project execution by
pressing :kbd:\`F8\` while the project is running, the file won\'t be
closed as the game process will be killed. You can work around this by
calling :ref:\`flush()\<class_FileAccess_method_flush\>\` at regular
intervals.
:::

::: {#tutorials .classref-introduction-group .section}
## Tutorials

- :doc:\`File system \<../tutorials/scripting/filesystem\>\`
- :doc:\`Runtime file loading and saving
  \<../tutorials/io/runtime_file_loading_and_saving\>\`
- :doc:\`Binary serialization API
  \<../tutorials/io/binary_serialization_api\>\`
- [3D Voxel
  Demo](https://godotengine.org/asset-library/asset/2755){.reference
  .external}
:::

::: {#properties .classref-reftable-group .section}
## Properties

  ----------------------------- -------------------------------------------------------------
  :ref:\`bool\<class_bool\>\`   :ref:\`big_endian\<class_FileAccess_property_big_endian\>\`
  ----------------------------- -------------------------------------------------------------
:::

::: {#methods .classref-reftable-group .section}
## Methods

  ------------------------------------------------------------------------------------- ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------
  \|void\|                                                                              :ref:\`close\<class_FileAccess_method_close\>\`()
  :ref:\`FileAccess\<class_FileAccess\>\`                                               :ref:\`create_temp\<class_FileAccess_method_create_temp\>\`(mode_flags: :ref:\`ModeFlags\<enum_FileAccess_ModeFlags\>\`, prefix: :ref:\`String\<class_String\>\` = \"\", extension: :ref:\`String\<class_String\>\` = \"\", keep: :ref:\`bool\<class_bool\>\` = false) \|static\|
  :ref:\`bool\<class_bool\>\`                                                           :ref:\`eof_reached\<class_FileAccess_method_eof_reached\>\`() \|const\|
  :ref:\`bool\<class_bool\>\`                                                           :ref:\`file_exists\<class_FileAccess_method_file_exists\>\`(path: :ref:\`String\<class_String\>\`) \|static\|
  \|void\|                                                                              :ref:\`flush\<class_FileAccess_method_flush\>\`()
  :ref:\`int\<class_int\>\`                                                             :ref:\`get_8\<class_FileAccess_method_get_8\>\`() \|const\|
  :ref:\`int\<class_int\>\`                                                             :ref:\`get_16\<class_FileAccess_method_get_16\>\`() \|const\|
  :ref:\`int\<class_int\>\`                                                             :ref:\`get_32\<class_FileAccess_method_get_32\>\`() \|const\|
  :ref:\`int\<class_int\>\`                                                             :ref:\`get_64\<class_FileAccess_method_get_64\>\`() \|const\|
  :ref:\`int\<class_int\>\`                                                             :ref:\`get_access_time\<class_FileAccess_method_get_access_time\>\`(file: :ref:\`String\<class_String\>\`) \|static\|
  :ref:\`String\<class_String\>\`                                                       :ref:\`get_as_text\<class_FileAccess_method_get_as_text\>\`() \|const\|
  :ref:\`PackedByteArray\<class_PackedByteArray\>\`                                     :ref:\`get_buffer\<class_FileAccess_method_get_buffer\>\`(length: :ref:\`int\<class_int\>\`) \|const\|
  :ref:\`PackedStringArray\<class_PackedStringArray\>\`                                 :ref:\`get_csv_line\<class_FileAccess_method_get_csv_line\>\`(delim: :ref:\`String\<class_String\>\` = \",\") \|const\|
  :ref:\`float\<class_float\>\`                                                         :ref:\`get_double\<class_FileAccess_method_get_double\>\`() \|const\|
  :ref:\`Error\<enum_@GlobalScope_Error\>\`                                            :ref:\`get_error\<class_FileAccess_method_get_error\>\`() \|const\|
  :ref:\`PackedByteArray\<class_PackedByteArray\>\`                                     :ref:\`get_extended_attribute\<class_FileAccess_method_get_extended_attribute\>\`(file: :ref:\`String\<class_String\>\`, attribute_name: :ref:\`String\<class_String\>\`) \|static\|
  :ref:\`String\<class_String\>\`                                                       :ref:\`get_extended_attribute_string\<class_FileAccess_method_get_extended_attribute_string\>\`(file: :ref:\`String\<class_String\>\`, attribute_name: :ref:\`String\<class_String\>\`) \|static\|
  :ref:\`PackedStringArray\<class_PackedStringArray\>\`                                 :ref:\`get_extended_attributes_list\<class_FileAccess_method_get_extended_attributes_list\>\`(file: :ref:\`String\<class_String\>\`) \|static\|
  :ref:\`PackedByteArray\<class_PackedByteArray\>\`                                     :ref:\`get_file_as_bytes\<class_FileAccess_method_get_file_as_bytes\>\`(path: :ref:\`String\<class_String\>\`) \|static\|
  :ref:\`String\<class_String\>\`                                                       :ref:\`get_file_as_string\<class_FileAccess_method_get_file_as_string\>\`(path: :ref:\`String\<class_String\>\`) \|static\|
  :ref:\`float\<class_float\>\`                                                         :ref:\`get_float\<class_FileAccess_method_get_float\>\`() \|const\|
  :ref:\`float\<class_float\>\`                                                         :ref:\`get_half\<class_FileAccess_method_get_half\>\`() \|const\|
  :ref:\`bool\<class_bool\>\`                                                           :ref:\`get_hidden_attribute\<class_FileAccess_method_get_hidden_attribute\>\`(file: :ref:\`String\<class_String\>\`) \|static\|
  :ref:\`int\<class_int\>\`                                                             :ref:\`get_length\<class_FileAccess_method_get_length\>\`() \|const\|
  :ref:\`String\<class_String\>\`                                                       :ref:\`get_line\<class_FileAccess_method_get_line\>\`() \|const\|
  :ref:\`String\<class_String\>\`                                                       :ref:\`get_md5\<class_FileAccess_method_get_md5\>\`(path: :ref:\`String\<class_String\>\`) \|static\|
  :ref:\`int\<class_int\>\`                                                             :ref:\`get_modified_time\<class_FileAccess_method_get_modified_time\>\`(file: :ref:\`String\<class_String\>\`) \|static\|
  :ref:\`Error\<enum_@GlobalScope_Error\>\`                                            :ref:\`get_open_error\<class_FileAccess_method_get_open_error\>\`() \|static\|
  :ref:\`String\<class_String\>\`                                                       :ref:\`get_pascal_string\<class_FileAccess_method_get_pascal_string\>\`()
  :ref:\`String\<class_String\>\`                                                       :ref:\`get_path\<class_FileAccess_method_get_path\>\`() \|const\|
  :ref:\`String\<class_String\>\`                                                       :ref:\`get_path_absolute\<class_FileAccess_method_get_path_absolute\>\`() \|const\|
  :ref:\`int\<class_int\>\`                                                             :ref:\`get_position\<class_FileAccess_method_get_position\>\`() \|const\|
  :ref:\`bool\<class_bool\>\`                                                           :ref:\`get_read_only_attribute\<class_FileAccess_method_get_read_only_attribute\>\`(file: :ref:\`String\<class_String\>\`) \|static\|
  :ref:\`float\<class_float\>\`                                                         :ref:\`get_real\<class_FileAccess_method_get_real\>\`() \|const\|
  :ref:\`String\<class_String\>\`                                                       :ref:\`get_sha256\<class_FileAccess_method_get_sha256\>\`(path: :ref:\`String\<class_String\>\`) \|static\|
  :ref:\`int\<class_int\>\`                                                             :ref:\`get_size\<class_FileAccess_method_get_size\>\`(file: :ref:\`String\<class_String\>\`) \|static\|
  \|bitfield\|\[:ref:\`UnixPermissionFlags\<enum_FileAccess_UnixPermissionFlags\>\`\]   :ref:\`get_unix_permissions\<class_FileAccess_method_get_unix_permissions\>\`(file: :ref:\`String\<class_String\>\`) \|static\|
  :ref:\`Variant\<class_Variant\>\`                                                     :ref:\`get_var\<class_FileAccess_method_get_var\>\`(allow_objects: :ref:\`bool\<class_bool\>\` = false) \|const\|
  :ref:\`bool\<class_bool\>\`                                                           :ref:\`is_open\<class_FileAccess_method_is_open\>\`() \|const\|
  :ref:\`FileAccess\<class_FileAccess\>\`                                               :ref:\`open\<class_FileAccess_method_open\>\`(path: :ref:\`String\<class_String\>\`, flags: :ref:\`ModeFlags\<enum_FileAccess_ModeFlags\>\`) \|static\|
  :ref:\`FileAccess\<class_FileAccess\>\`                                               :ref:\`open_compressed\<class_FileAccess_method_open_compressed\>\`(path: :ref:\`String\<class_String\>\`, mode_flags: :ref:\`ModeFlags\<enum_FileAccess_ModeFlags\>\`, compression_mode: :ref:\`CompressionMode\<enum_FileAccess_CompressionMode\>\` = 0) \|static\|
  :ref:\`FileAccess\<class_FileAccess\>\`                                               :ref:\`open_encrypted\<class_FileAccess_method_open_encrypted\>\`(path: :ref:\`String\<class_String\>\`, mode_flags: :ref:\`ModeFlags\<enum_FileAccess_ModeFlags\>\`, key: :ref:\`PackedByteArray\<class_PackedByteArray\>\`, iv: :ref:\`PackedByteArray\<class_PackedByteArray\>\` = PackedByteArray()) \|static\|
  :ref:\`FileAccess\<class_FileAccess\>\`                                               :ref:\`open_encrypted_with_pass\<class_FileAccess_method_open_encrypted_with_pass\>\`(path: :ref:\`String\<class_String\>\`, mode_flags: :ref:\`ModeFlags\<enum_FileAccess_ModeFlags\>\`, pass: :ref:\`String\<class_String\>\`) \|static\|
  :ref:\`Error\<enum_@GlobalScope_Error\>\`                                            :ref:\`remove_extended_attribute\<class_FileAccess_method_remove_extended_attribute\>\`(file: :ref:\`String\<class_String\>\`, attribute_name: :ref:\`String\<class_String\>\`) \|static\|
  :ref:\`Error\<enum_@GlobalScope_Error\>\`                                            :ref:\`resize\<class_FileAccess_method_resize\>\`(length: :ref:\`int\<class_int\>\`)
  \|void\|                                                                              :ref:\`seek\<class_FileAccess_method_seek\>\`(position: :ref:\`int\<class_int\>\`)
  \|void\|                                                                              :ref:\`seek_end\<class_FileAccess_method_seek_end\>\`(position: :ref:\`int\<class_int\>\` = 0)
  :ref:\`Error\<enum_@GlobalScope_Error\>\`                                            :ref:\`set_extended_attribute\<class_FileAccess_method_set_extended_attribute\>\`(file: :ref:\`String\<class_String\>\`, attribute_name: :ref:\`String\<class_String\>\`, data: :ref:\`PackedByteArray\<class_PackedByteArray\>\`) \|static\|
  :ref:\`Error\<enum_@GlobalScope_Error\>\`                                            :ref:\`set_extended_attribute_string\<class_FileAccess_method_set_extended_attribute_string\>\`(file: :ref:\`String\<class_String\>\`, attribute_name: :ref:\`String\<class_String\>\`, data: :ref:\`String\<class_String\>\`) \|static\|
  :ref:\`Error\<enum_@GlobalScope_Error\>\`                                            :ref:\`set_hidden_attribute\<class_FileAccess_method_set_hidden_attribute\>\`(file: :ref:\`String\<class_String\>\`, hidden: :ref:\`bool\<class_bool\>\`) \|static\|
  :ref:\`Error\<enum_@GlobalScope_Error\>\`                                            :ref:\`set_read_only_attribute\<class_FileAccess_method_set_read_only_attribute\>\`(file: :ref:\`String\<class_String\>\`, ro: :ref:\`bool\<class_bool\>\`) \|static\|
  :ref:\`Error\<enum_@GlobalScope_Error\>\`                                            :ref:\`set_unix_permissions\<class_FileAccess_method_set_unix_permissions\>\`(file: :ref:\`String\<class_String\>\`, permissions: \|bitfield\|\[:ref:\`UnixPermissionFlags\<enum_FileAccess_UnixPermissionFlags\>\`\]) \|static\|
  :ref:\`bool\<class_bool\>\`                                                           :ref:\`store_8\<class_FileAccess_method_store_8\>\`(value: :ref:\`int\<class_int\>\`)
  :ref:\`bool\<class_bool\>\`                                                           :ref:\`store_16\<class_FileAccess_method_store_16\>\`(value: :ref:\`int\<class_int\>\`)
  :ref:\`bool\<class_bool\>\`                                                           :ref:\`store_32\<class_FileAccess_method_store_32\>\`(value: :ref:\`int\<class_int\>\`)
  :ref:\`bool\<class_bool\>\`                                                           :ref:\`store_64\<class_FileAccess_method_store_64\>\`(value: :ref:\`int\<class_int\>\`)
  :ref:\`bool\<class_bool\>\`                                                           :ref:\`store_buffer\<class_FileAccess_method_store_buffer\>\`(buffer: :ref:\`PackedByteArray\<class_PackedByteArray\>\`)
  :ref:\`bool\<class_bool\>\`                                                           :ref:\`store_csv_line\<class_FileAccess_method_store_csv_line\>\`(values: :ref:\`PackedStringArray\<class_PackedStringArray\>\`, delim: :ref:\`String\<class_String\>\` = \",\")
  :ref:\`bool\<class_bool\>\`                                                           :ref:\`store_double\<class_FileAccess_method_store_double\>\`(value: :ref:\`float\<class_float\>\`)
  :ref:\`bool\<class_bool\>\`                                                           :ref:\`store_float\<class_FileAccess_method_store_float\>\`(value: :ref:\`float\<class_float\>\`)
  :ref:\`bool\<class_bool\>\`                                                           :ref:\`store_half\<class_FileAccess_method_store_half\>\`(value: :ref:\`float\<class_float\>\`)
  :ref:\`bool\<class_bool\>\`                                                           :ref:\`store_line\<class_FileAccess_method_store_line\>\`(line: :ref:\`String\<class_String\>\`)
  :ref:\`bool\<class_bool\>\`                                                           :ref:\`store_pascal_string\<class_FileAccess_method_store_pascal_string\>\`(string: :ref:\`String\<class_String\>\`)
  :ref:\`bool\<class_bool\>\`                                                           :ref:\`store_real\<class_FileAccess_method_store_real\>\`(value: :ref:\`float\<class_float\>\`)
  :ref:\`bool\<class_bool\>\`                                                           :ref:\`store_string\<class_FileAccess_method_store_string\>\`(string: :ref:\`String\<class_String\>\`)
  :ref:\`bool\<class_bool\>\`                                                           :ref:\`store_var\<class_FileAccess_method_store_var\>\`(value: :ref:\`Variant\<class_Variant\>\`, full_objects: :ref:\`bool\<class_bool\>\` = false)
  ------------------------------------------------------------------------------------- ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------
:::

------------------------------------------------------------------------

::: {#enumerations .classref-descriptions-group .section}
## Enumerations

enum **ModeFlags**: :ref:\`🔗\<enum_FileAccess_ModeFlags\>\`

:ref:\`ModeFlags\<enum_FileAccess_ModeFlags\>\` **READ** = `1`{.docutils
.literal}

Opens the file for read operations. The file cursor is positioned at the
beginning of the file.

:ref:\`ModeFlags\<enum_FileAccess_ModeFlags\>\` **WRITE** =
`2`{.docutils .literal}

Opens the file for write operations. If the file exists, it is truncated
to zero length and its contents are cleared. Otherwise, it is created.

**Note:** When creating a file it must be in an already existing
directory. To recursively create directories for a file path, see
:ref:\`DirAccess.make_dir_recursive()\<class_DirAccess_method_make_dir_recursive\>\`.

:ref:\`ModeFlags\<enum_FileAccess_ModeFlags\>\` **READ_WRITE** =
`3`{.docutils .literal}

Opens the file for read and write operations. Does not truncate the
file. The file cursor is positioned at the beginning of the file.

:ref:\`ModeFlags\<enum_FileAccess_ModeFlags\>\` **WRITE_READ** =
`7`{.docutils .literal}

Opens the file for read and write operations. If the file exists, it is
truncated to zero length and its contents are cleared. Otherwise, it is
created. The file cursor is positioned at the beginning of the file.

**Note:** When creating a file it must be in an already existing
directory. To recursively create directories for a file path, see
:ref:\`DirAccess.make_dir_recursive()\<class_DirAccess_method_make_dir_recursive\>\`.

------------------------------------------------------------------------

enum **CompressionMode**: :ref:\`🔗\<enum_FileAccess_CompressionMode\>\`

:ref:\`CompressionMode\<enum_FileAccess_CompressionMode\>\`
**COMPRESSION_FASTLZ** = `0`{.docutils .literal}

Uses the [FastLZ](https://fastlz.org/){.reference .external} compression
method.

:ref:\`CompressionMode\<enum_FileAccess_CompressionMode\>\`
**COMPRESSION_DEFLATE** = `1`{.docutils .literal}

Uses the [DEFLATE](https://en.wikipedia.org/wiki/DEFLATE){.reference
.external} compression method.

:ref:\`CompressionMode\<enum_FileAccess_CompressionMode\>\`
**COMPRESSION_ZSTD** = `2`{.docutils .literal}

Uses the [Zstandard](https://facebook.github.io/zstd/){.reference
.external} compression method.

:ref:\`CompressionMode\<enum_FileAccess_CompressionMode\>\`
**COMPRESSION_GZIP** = `3`{.docutils .literal}

Uses the [gzip](https://www.gzip.org/){.reference .external} compression
method.

:ref:\`CompressionMode\<enum_FileAccess_CompressionMode\>\`
**COMPRESSION_BROTLI** = `4`{.docutils .literal}

Uses the [brotli](https://github.com/google/brotli){.reference
.external} compression method (only decompression is supported).

------------------------------------------------------------------------

flags **UnixPermissionFlags**:
:ref:\`🔗\<enum_FileAccess_UnixPermissionFlags\>\`

:ref:\`UnixPermissionFlags\<enum_FileAccess_UnixPermissionFlags\>\`
**UNIX_READ_OWNER** = `256`{.docutils .literal}

Read for owner bit.

:ref:\`UnixPermissionFlags\<enum_FileAccess_UnixPermissionFlags\>\`
**UNIX_WRITE_OWNER** = `128`{.docutils .literal}

Write for owner bit.

:ref:\`UnixPermissionFlags\<enum_FileAccess_UnixPermissionFlags\>\`
**UNIX_EXECUTE_OWNER** = `64`{.docutils .literal}

Execute for owner bit.

:ref:\`UnixPermissionFlags\<enum_FileAccess_UnixPermissionFlags\>\`
**UNIX_READ_GROUP** = `32`{.docutils .literal}

Read for group bit.

:ref:\`UnixPermissionFlags\<enum_FileAccess_UnixPermissionFlags\>\`
**UNIX_WRITE_GROUP** = `16`{.docutils .literal}

Write for group bit.

:ref:\`UnixPermissionFlags\<enum_FileAccess_UnixPermissionFlags\>\`
**UNIX_EXECUTE_GROUP** = `8`{.docutils .literal}

Execute for group bit.

:ref:\`UnixPermissionFlags\<enum_FileAccess_UnixPermissionFlags\>\`
**UNIX_READ_OTHER** = `4`{.docutils .literal}

Read for other bit.

:ref:\`UnixPermissionFlags\<enum_FileAccess_UnixPermissionFlags\>\`
**UNIX_WRITE_OTHER** = `2`{.docutils .literal}

Write for other bit.

:ref:\`UnixPermissionFlags\<enum_FileAccess_UnixPermissionFlags\>\`
**UNIX_EXECUTE_OTHER** = `1`{.docutils .literal}

Execute for other bit.

:ref:\`UnixPermissionFlags\<enum_FileAccess_UnixPermissionFlags\>\`
**UNIX_SET_USER_ID** = `2048`{.docutils .literal}

Set user id on execution bit.

:ref:\`UnixPermissionFlags\<enum_FileAccess_UnixPermissionFlags\>\`
**UNIX_SET_GROUP_ID** = `1024`{.docutils .literal}

Set group id on execution bit.

:ref:\`UnixPermissionFlags\<enum_FileAccess_UnixPermissionFlags\>\`
**UNIX_RESTRICTED_DELETE** = `512`{.docutils .literal}

Restricted deletion (sticky) bit.
:::

------------------------------------------------------------------------

::: {#property-descriptions .classref-descriptions-group .section}
## Property Descriptions

:ref:\`bool\<class_bool\>\` **big_endian**
:ref:\`🔗\<class_FileAccess_property_big_endian\>\`

- \|void\| **set_big_endian**(value: :ref:\`bool\<class_bool\>\`)
- :ref:\`bool\<class_bool\>\` **is_big_endian**()

If `true`{.docutils .literal}, the file is read with big-endian
[endianness](https://en.wikipedia.org/wiki/Endianness){.reference
.external}. If `false`{.docutils .literal}, the file is read with
little-endian endianness. If in doubt, leave this to `false`{.docutils
.literal} as most files are written with little-endian endianness.

**Note:** This is always reset to system endianness, which is
little-endian on all supported platforms, whenever you open the file.
Therefore, you must set
:ref:\`big_endian\<class_FileAccess_property_big_endian\>\` *after*
opening the file, not before.
:::

------------------------------------------------------------------------

::: {#method-descriptions .classref-descriptions-group .section}
## Method Descriptions

\|void\| **close**() :ref:\`🔗\<class_FileAccess_method_close\>\`

Closes the currently opened file and prevents subsequent read/write
operations. Use :ref:\`flush()\<class_FileAccess_method_flush\>\` to
persist the data to disk without closing the file.

**Note:** **FileAccess** will automatically close when it\'s freed,
which happens when it goes out of scope or when it gets assigned with
`null`{.docutils .literal}. In C# the reference must be disposed after
we are done using it, this can be done with the `using`{.docutils
.literal} statement or calling the `Dispose`{.docutils .literal} method
directly.

------------------------------------------------------------------------

:ref:\`FileAccess\<class_FileAccess\>\` **create_temp**(mode_flags:
:ref:\`ModeFlags\<enum_FileAccess_ModeFlags\>\`, prefix:
:ref:\`String\<class_String\>\` = \"\", extension:
:ref:\`String\<class_String\>\` = \"\", keep:
:ref:\`bool\<class_bool\>\` = false) \|static\|
:ref:\`🔗\<class_FileAccess_method_create_temp\>\`

Creates a temporary file. This file will be freed when the returned
**FileAccess** is freed.

If `prefix`{.docutils .literal} is not empty, it will be prefixed to the
file name, separated by a `-`{.docutils .literal}.

If `extension`{.docutils .literal} is not empty, it will be appended to
the temporary file name.

If `keep`{.docutils .literal} is `true`{.docutils .literal}, the file is
not deleted when the returned **FileAccess** is freed.

Returns `null`{.docutils .literal} if opening the file failed. You can
use :ref:\`get_open_error()\<class_FileAccess_method_get_open_error\>\`
to check the error that occurred.

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **eof_reached**() \|const\|
:ref:\`🔗\<class_FileAccess_method_eof_reached\>\`

Returns `true`{.docutils .literal} if the file cursor has already read
past the end of the file.

**Note:** `eof_reached() == false`{.docutils .literal} cannot be used to
check whether there is more data available. To loop while there is more
data available, use:

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **file_exists**(path:
:ref:\`String\<class_String\>\`) \|static\|
:ref:\`🔗\<class_FileAccess_method_file_exists\>\`

Returns `true`{.docutils .literal} if the file exists in the given path.

**Note:** Many resources types are imported (e.g. textures or sound
files), and their source asset will not be included in the exported
game, as only the imported version is used. See
:ref:\`ResourceLoader.exists()\<class_ResourceLoader_method_exists\>\`
for an alternative approach that takes resource remapping into account.

For a non-static, relative equivalent, use
:ref:\`DirAccess.file_exists()\<class_DirAccess_method_file_exists\>\`.

------------------------------------------------------------------------

\|void\| **flush**() :ref:\`🔗\<class_FileAccess_method_flush\>\`

Writes the file\'s buffer to disk. Flushing is automatically performed
when the file is closed. This means you don\'t need to call
:ref:\`flush()\<class_FileAccess_method_flush\>\` manually before
closing a file. Still, calling
:ref:\`flush()\<class_FileAccess_method_flush\>\` can be used to ensure
the data is safe even if the project crashes instead of being closed
gracefully.

**Note:** Only call :ref:\`flush()\<class_FileAccess_method_flush\>\`
when you actually need it. Otherwise, it will decrease performance due
to constant disk writes.

------------------------------------------------------------------------

:ref:\`int\<class_int\>\` **get_8**() \|const\|
:ref:\`🔗\<class_FileAccess_method_get_8\>\`

Returns the next 8 bits from the file as an integer. This advances the
file cursor by 1 byte. See
:ref:\`store_8()\<class_FileAccess_method_store_8\>\` for details on
what values can be stored and retrieved this way.

------------------------------------------------------------------------

:ref:\`int\<class_int\>\` **get_16**() \|const\|
:ref:\`🔗\<class_FileAccess_method_get_16\>\`

Returns the next 16 bits from the file as an integer. This advances the
file cursor by 2 bytes. See
:ref:\`store_16()\<class_FileAccess_method_store_16\>\` for details on
what values can be stored and retrieved this way.

------------------------------------------------------------------------

:ref:\`int\<class_int\>\` **get_32**() \|const\|
:ref:\`🔗\<class_FileAccess_method_get_32\>\`

Returns the next 32 bits from the file as an integer. This advances the
file cursor by 4 bytes. See
:ref:\`store_32()\<class_FileAccess_method_store_32\>\` for details on
what values can be stored and retrieved this way.

------------------------------------------------------------------------

:ref:\`int\<class_int\>\` **get_64**() \|const\|
:ref:\`🔗\<class_FileAccess_method_get_64\>\`

Returns the next 64 bits from the file as an integer. This advances the
file cursor by 8 bytes. See
:ref:\`store_64()\<class_FileAccess_method_store_64\>\` for details on
what values can be stored and retrieved this way.

------------------------------------------------------------------------

:ref:\`int\<class_int\>\` **get_access_time**(file:
:ref:\`String\<class_String\>\`) \|static\|
:ref:\`🔗\<class_FileAccess_method_get_access_time\>\`

Returns the last time the `file`{.docutils .literal} was accessed in
Unix timestamp format, or `0`{.docutils .literal} on error. This Unix
timestamp can be converted to another format using the
:ref:\`Time\<class_Time\>\` singleton.

------------------------------------------------------------------------

:ref:\`String\<class_String\>\` **get_as_text**() \|const\|
:ref:\`🔗\<class_FileAccess_method_get_as_text\>\`

Returns the whole file as a :ref:\`String\<class_String\>\`. Text is
interpreted as being UTF-8 encoded. This ignores the file cursor and
does not affect it.

------------------------------------------------------------------------

:ref:\`PackedByteArray\<class_PackedByteArray\>\` **get_buffer**(length:
:ref:\`int\<class_int\>\`) \|const\|
:ref:\`🔗\<class_FileAccess_method_get_buffer\>\`

Returns next `length`{.docutils .literal} bytes of the file as a
:ref:\`PackedByteArray\<class_PackedByteArray\>\`. This advances the
file cursor by `length`{.docutils .literal} bytes.

------------------------------------------------------------------------

:ref:\`PackedStringArray\<class_PackedStringArray\>\`
**get_csv_line**(delim: :ref:\`String\<class_String\>\` = \",\")
\|const\| :ref:\`🔗\<class_FileAccess_method_get_csv_line\>\`

Returns the next value of the file in CSV (Comma-Separated Values)
format. You can pass a different delimiter `delim`{.docutils .literal}
to use other than the default `","`{.docutils .literal} (comma). This
delimiter must be one-character long, and cannot be a double quotation
mark.

Text is interpreted as being UTF-8 encoded. Text values must be enclosed
in double quotes if they include the delimiter character. Double quotes
within a text value can be escaped by doubling their occurrence. This
advances the file cursor to after the newline character at the end of
the line.

For example, the following CSV lines are valid and will be properly
parsed as two strings each:

``` {.code .text .literal-block}

Alice,"Hello, Bob!"
Bob,Alice! What a surprise!
Alice,"I thought you'd reply with ""Hello, world""."
```

Note how the second line can omit the enclosing quotes as it does not
include the delimiter. However it *could* very well use quotes, it was
only written without for demonstration purposes. The third line must use
`""`{.docutils .literal} for each quotation mark that needs to be
interpreted as such instead of the end of a text value.

------------------------------------------------------------------------

:ref:\`float\<class_float\>\` **get_double**() \|const\|
:ref:\`🔗\<class_FileAccess_method_get_double\>\`

Returns the next 64 bits from the file as a floating-point number. This
advances the file cursor by 8 bytes.

------------------------------------------------------------------------

:ref:\`Error\<enum_@GlobalScope_Error\>\` **get_error**() \|const\|
:ref:\`🔗\<class_FileAccess_method_get_error\>\`

Returns the last error that happened when trying to perform operations.
Compare with the `ERR_FILE_*`{.docutils .literal} constants from
:ref:\`Error\<enum_@GlobalScope_Error\>\`.

------------------------------------------------------------------------

:ref:\`PackedByteArray\<class_PackedByteArray\>\`
**get_extended_attribute**(file: :ref:\`String\<class_String\>\`,
attribute_name: :ref:\`String\<class_String\>\`) \|static\|
:ref:\`🔗\<class_FileAccess_method_get_extended_attribute\>\`

Reads the file extended attribute with name `attribute_name`{.docutils
.literal} as a byte array.

**Note:** This method is implemented on Linux, macOS, and Windows.

**Note:** Extended attributes support depends on the file system.
Attributes will be lost when the file is moved between incompatible file
systems.

**Note:** On Linux, only \"user\" namespace attributes are accessible,
namespace prefix should not be included.

**Note:** On Windows, alternate data streams are used to store extended
attributes.

------------------------------------------------------------------------

:ref:\`String\<class_String\>\` **get_extended_attribute_string**(file:
:ref:\`String\<class_String\>\`, attribute_name:
:ref:\`String\<class_String\>\`) \|static\|
:ref:\`🔗\<class_FileAccess_method_get_extended_attribute_string\>\`

Reads the file extended attribute with name `attribute_name`{.docutils
.literal} as a UTF-8 encoded string.

**Note:** This method is implemented on Linux, macOS, and Windows.

**Note:** Extended attributes support depends on the file system.
Attributes will be lost when the file is moved between incompatible file
systems.

**Note:** On Linux, only \"user\" namespace attributes are accessible,
namespace prefix should not be included.

**Note:** On Windows, alternate data streams are used to store extended
attributes.

------------------------------------------------------------------------

:ref:\`PackedStringArray\<class_PackedStringArray\>\`
**get_extended_attributes_list**(file: :ref:\`String\<class_String\>\`)
\|static\|
:ref:\`🔗\<class_FileAccess_method_get_extended_attributes_list\>\`

Returns a list of file extended attributes.

**Note:** This method is implemented on Linux, macOS, and Windows.

**Note:** Extended attributes support depends on the file system.
Attributes will be lost when the file is moved between incompatible file
systems.

**Note:** On Linux, only \"user\" namespace attributes are accessible,
namespace prefix should not be included.

**Note:** On Windows, alternate data streams are used to store extended
attributes.

------------------------------------------------------------------------

:ref:\`PackedByteArray\<class_PackedByteArray\>\`
**get_file_as_bytes**(path: :ref:\`String\<class_String\>\`) \|static\|
:ref:\`🔗\<class_FileAccess_method_get_file_as_bytes\>\`

Returns the whole `path`{.docutils .literal} file contents as a
:ref:\`PackedByteArray\<class_PackedByteArray\>\` without any decoding.

Returns an empty :ref:\`PackedByteArray\<class_PackedByteArray\>\` if an
error occurred while opening the file. You can use
:ref:\`get_open_error()\<class_FileAccess_method_get_open_error\>\` to
check the error that occurred.

------------------------------------------------------------------------

:ref:\`String\<class_String\>\` **get_file_as_string**(path:
:ref:\`String\<class_String\>\`) \|static\|
:ref:\`🔗\<class_FileAccess_method_get_file_as_string\>\`

Returns the whole `path`{.docutils .literal} file contents as a
:ref:\`String\<class_String\>\`. Text is interpreted as being UTF-8
encoded.

Returns an empty :ref:\`String\<class_String\>\` if an error occurred
while opening the file. You can use
:ref:\`get_open_error()\<class_FileAccess_method_get_open_error\>\` to
check the error that occurred.

------------------------------------------------------------------------

:ref:\`float\<class_float\>\` **get_float**() \|const\|
:ref:\`🔗\<class_FileAccess_method_get_float\>\`

Returns the next 32 bits from the file as a floating-point number. This
advances the file cursor by 4 bytes.

------------------------------------------------------------------------

:ref:\`float\<class_float\>\` **get_half**() \|const\|
:ref:\`🔗\<class_FileAccess_method_get_half\>\`

Returns the next 16 bits from the file as a half-precision
floating-point number. This advances the file cursor by 2 bytes.

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **get_hidden_attribute**(file:
:ref:\`String\<class_String\>\`) \|static\|
:ref:\`🔗\<class_FileAccess_method_get_hidden_attribute\>\`

Returns `true`{.docutils .literal} if the **hidden** attribute is set on
the file at the given path.

**Note:** This method is implemented on iOS, BSD, macOS, and Windows.

------------------------------------------------------------------------

:ref:\`int\<class_int\>\` **get_length**() \|const\|
:ref:\`🔗\<class_FileAccess_method_get_length\>\`

Returns the size of the file in bytes. For a pipe, returns the number of
bytes available for reading from the pipe.

------------------------------------------------------------------------

:ref:\`String\<class_String\>\` **get_line**() \|const\|
:ref:\`🔗\<class_FileAccess_method_get_line\>\`

Returns the next line of the file as a :ref:\`String\<class_String\>\`.
The returned string doesn\'t include newline (`\n`{.docutils .literal})
or carriage return (`\r`{.docutils .literal}) characters, but does
include any other leading or trailing whitespace. This advances the file
cursor to after the newline character at the end of the line.

Text is interpreted as being UTF-8 encoded.

------------------------------------------------------------------------

:ref:\`String\<class_String\>\` **get_md5**(path:
:ref:\`String\<class_String\>\`) \|static\|
:ref:\`🔗\<class_FileAccess_method_get_md5\>\`

Returns an MD5 String representing the file at the given path or an
empty :ref:\`String\<class_String\>\` on failure.

------------------------------------------------------------------------

:ref:\`int\<class_int\>\` **get_modified_time**(file:
:ref:\`String\<class_String\>\`) \|static\|
:ref:\`🔗\<class_FileAccess_method_get_modified_time\>\`

Returns the last time the `file`{.docutils .literal} was modified in
Unix timestamp format, or `0`{.docutils .literal} on error. This Unix
timestamp can be converted to another format using the
:ref:\`Time\<class_Time\>\` singleton.

------------------------------------------------------------------------

:ref:\`Error\<enum_@GlobalScope_Error\>\` **get_open_error**()
\|static\| :ref:\`🔗\<class_FileAccess_method_get_open_error\>\`

Returns the result of the last
:ref:\`open()\<class_FileAccess_method_open\>\` call in the current
thread.

------------------------------------------------------------------------

:ref:\`String\<class_String\>\` **get_pascal_string**()
:ref:\`🔗\<class_FileAccess_method_get_pascal_string\>\`

Returns a :ref:\`String\<class_String\>\` saved in Pascal format from
the file, meaning that the length of the string is explicitly stored at
the start. See
:ref:\`store_pascal_string()\<class_FileAccess_method_store_pascal_string\>\`.
This may include newline characters. The file cursor is advanced after
the bytes read.

Text is interpreted as being UTF-8 encoded.

------------------------------------------------------------------------

:ref:\`String\<class_String\>\` **get_path**() \|const\|
:ref:\`🔗\<class_FileAccess_method_get_path\>\`

Returns the path as a :ref:\`String\<class_String\>\` for the current
open file.

------------------------------------------------------------------------

:ref:\`String\<class_String\>\` **get_path_absolute**() \|const\|
:ref:\`🔗\<class_FileAccess_method_get_path_absolute\>\`

Returns the absolute path as a :ref:\`String\<class_String\>\` for the
current open file.

------------------------------------------------------------------------

:ref:\`int\<class_int\>\` **get_position**() \|const\|
:ref:\`🔗\<class_FileAccess_method_get_position\>\`

Returns the file cursor\'s position in bytes from the beginning of the
file. This is the file reading/writing cursor set by
:ref:\`seek()\<class_FileAccess_method_seek\>\` or
:ref:\`seek_end()\<class_FileAccess_method_seek_end\>\` and advanced by
read/write operations.

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **get_read_only_attribute**(file:
:ref:\`String\<class_String\>\`) \|static\|
:ref:\`🔗\<class_FileAccess_method_get_read_only_attribute\>\`

Returns `true`{.docutils .literal} if the **read only** attribute is set
on the file at the given path.

**Note:** This method is implemented on iOS, BSD, macOS, and Windows.

------------------------------------------------------------------------

:ref:\`float\<class_float\>\` **get_real**() \|const\|
:ref:\`🔗\<class_FileAccess_method_get_real\>\`

Returns the next bits from the file as a floating-point number. This
advances the file cursor by either 4 or 8 bytes, depending on the
precision used by the Godot build that saved the file.

If the file was saved by a Godot build compiled with the
`precision=single`{.docutils .literal} option (the default), the number
of read bits for that file is 32. Otherwise, if compiled with the
`precision=double`{.docutils .literal} option, the number of read bits
is 64.

------------------------------------------------------------------------

:ref:\`String\<class_String\>\` **get_sha256**(path:
:ref:\`String\<class_String\>\`) \|static\|
:ref:\`🔗\<class_FileAccess_method_get_sha256\>\`

Returns an SHA-256 :ref:\`String\<class_String\>\` representing the file
at the given path or an empty :ref:\`String\<class_String\>\` on
failure.

------------------------------------------------------------------------

:ref:\`int\<class_int\>\` **get_size**(file:
:ref:\`String\<class_String\>\`) \|static\|
:ref:\`🔗\<class_FileAccess_method_get_size\>\`

Returns the size of the file at the given path, in bytes, or
[`-1`{.docutils .literal}](.pre) on error.

------------------------------------------------------------------------

\|bitfield\|\[:ref:\`UnixPermissionFlags\<enum_FileAccess_UnixPermissionFlags\>\`\]
**get_unix_permissions**(file: :ref:\`String\<class_String\>\`)
\|static\| :ref:\`🔗\<class_FileAccess_method_get_unix_permissions\>\`

Returns the UNIX permissions of the file at the given path.

**Note:** This method is implemented on iOS, Linux/BSD, and macOS.

------------------------------------------------------------------------

:ref:\`Variant\<class_Variant\>\` **get_var**(allow_objects:
:ref:\`bool\<class_bool\>\` = false) \|const\|
:ref:\`🔗\<class_FileAccess_method_get_var\>\`

Returns the next :ref:\`Variant\<class_Variant\>\` value from the file.
If `allow_objects`{.docutils .literal} is `true`{.docutils .literal},
decoding objects is allowed. This advances the file cursor by the number
of bytes read.

Internally, this uses the same decoding mechanism as the
:ref:\`@GlobalScope.bytes_to_var()\<class_@GlobalScope_method_bytes_to_var\>\`
method, as described in the :doc:\`Binary serialization API
\<../tutorials/io/binary_serialization_api\>\` documentation.

**Warning:** Deserialized objects can contain code which gets executed.
Do not use this option if the serialized object comes from untrusted
sources to avoid potential security threats such as remote code
execution.

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **is_open**() \|const\|
:ref:\`🔗\<class_FileAccess_method_is_open\>\`

Returns `true`{.docutils .literal} if the file is currently opened.

------------------------------------------------------------------------

:ref:\`FileAccess\<class_FileAccess\>\` **open**(path:
:ref:\`String\<class_String\>\`, flags:
:ref:\`ModeFlags\<enum_FileAccess_ModeFlags\>\`) \|static\|
:ref:\`🔗\<class_FileAccess_method_open\>\`

Creates a new **FileAccess** object and opens the file for writing or
reading, depending on the flags.

Returns `null`{.docutils .literal} if opening the file failed. You can
use :ref:\`get_open_error()\<class_FileAccess_method_get_open_error\>\`
to check the error that occurred.

------------------------------------------------------------------------

:ref:\`FileAccess\<class_FileAccess\>\` **open_compressed**(path:
:ref:\`String\<class_String\>\`, mode_flags:
:ref:\`ModeFlags\<enum_FileAccess_ModeFlags\>\`, compression_mode:
:ref:\`CompressionMode\<enum_FileAccess_CompressionMode\>\` = 0)
\|static\| :ref:\`🔗\<class_FileAccess_method_open_compressed\>\`

Creates a new **FileAccess** object and opens a compressed file for
reading or writing.

**Note:**
:ref:\`open_compressed()\<class_FileAccess_method_open_compressed\>\`
can only read files that were saved by Godot, not third-party
compression formats. See [GitHub issue
#28999](https://github.com/godotengine/godot/issues/28999){.reference
.external} for a workaround.

Returns `null`{.docutils .literal} if opening the file failed. You can
use :ref:\`get_open_error()\<class_FileAccess_method_get_open_error\>\`
to check the error that occurred.

------------------------------------------------------------------------

:ref:\`FileAccess\<class_FileAccess\>\` **open_encrypted**(path:
:ref:\`String\<class_String\>\`, mode_flags:
:ref:\`ModeFlags\<enum_FileAccess_ModeFlags\>\`, key:
:ref:\`PackedByteArray\<class_PackedByteArray\>\`, iv:
:ref:\`PackedByteArray\<class_PackedByteArray\>\` = PackedByteArray())
\|static\| :ref:\`🔗\<class_FileAccess_method_open_encrypted\>\`

Creates a new **FileAccess** object and opens an encrypted file in write
or read mode. You need to pass a binary key to encrypt/decrypt it.

**Note:** The provided key must be 32 bytes long.

Returns `null`{.docutils .literal} if opening the file failed. You can
use :ref:\`get_open_error()\<class_FileAccess_method_get_open_error\>\`
to check the error that occurred.

------------------------------------------------------------------------

:ref:\`FileAccess\<class_FileAccess\>\`
**open_encrypted_with_pass**(path: :ref:\`String\<class_String\>\`,
mode_flags: :ref:\`ModeFlags\<enum_FileAccess_ModeFlags\>\`, pass:
:ref:\`String\<class_String\>\`) \|static\|
:ref:\`🔗\<class_FileAccess_method_open_encrypted_with_pass\>\`

Creates a new **FileAccess** object and opens an encrypted file in write
or read mode. You need to pass a password to encrypt/decrypt it.

Returns `null`{.docutils .literal} if opening the file failed. You can
use :ref:\`get_open_error()\<class_FileAccess_method_get_open_error\>\`
to check the error that occurred.

------------------------------------------------------------------------

:ref:\`Error\<enum_@GlobalScope_Error\>\`
**remove_extended_attribute**(file: :ref:\`String\<class_String\>\`,
attribute_name: :ref:\`String\<class_String\>\`) \|static\|
:ref:\`🔗\<class_FileAccess_method_remove_extended_attribute\>\`

Removes file extended attribute with name `attribute_name`{.docutils
.literal}.

**Note:** This method is implemented on Linux, macOS, and Windows.

**Note:** Extended attributes support depends on the file system.
Attributes will be lost when the file is moved between incompatible file
systems.

**Note:** On Linux, only \"user\" namespace attributes are accessible,
namespace prefix should not be included.

**Note:** On Windows, alternate data streams are used to store extended
attributes.

------------------------------------------------------------------------

:ref:\`Error\<enum_@GlobalScope_Error\>\` **resize**(length:
:ref:\`int\<class_int\>\`) :ref:\`🔗\<class_FileAccess_method_resize\>\`

Resizes the file to a specified length. The file must be open in a mode
that permits writing. If the file is extended, NUL characters are
appended. If the file is truncated, all data from the end file to the
original length of the file is lost.

------------------------------------------------------------------------

\|void\| **seek**(position: :ref:\`int\<class_int\>\`)
:ref:\`🔗\<class_FileAccess_method_seek\>\`

Sets the file cursor to the specified position in bytes, from the
beginning of the file. This changes the value returned by
:ref:\`get_position()\<class_FileAccess_method_get_position\>\`.

------------------------------------------------------------------------

\|void\| **seek_end**(position: :ref:\`int\<class_int\>\` = 0)
:ref:\`🔗\<class_FileAccess_method_seek_end\>\`

Sets the file cursor to the specified position in bytes, from the end of
the file. This changes the value returned by
:ref:\`get_position()\<class_FileAccess_method_get_position\>\`.

**Note:** This is an offset, so you should use negative numbers
otherwise the file cursor will be at the end of the file.

------------------------------------------------------------------------

:ref:\`Error\<enum_@GlobalScope_Error\>\`
**set_extended_attribute**(file: :ref:\`String\<class_String\>\`,
attribute_name: :ref:\`String\<class_String\>\`, data:
:ref:\`PackedByteArray\<class_PackedByteArray\>\`) \|static\|
:ref:\`🔗\<class_FileAccess_method_set_extended_attribute\>\`

Writes file extended attribute with name `attribute_name`{.docutils
.literal} as a byte array.

**Note:** This method is implemented on Linux, macOS, and Windows.

**Note:** Extended attributes support depends on the file system.
Attributes will be lost when the file is moved between incompatible file
systems.

**Note:** On Linux, only \"user\" namespace attributes are accessible,
namespace prefix should not be included.

**Note:** On Windows, alternate data streams are used to store extended
attributes.

------------------------------------------------------------------------

:ref:\`Error\<enum_@GlobalScope_Error\>\`
**set_extended_attribute_string**(file: :ref:\`String\<class_String\>\`,
attribute_name: :ref:\`String\<class_String\>\`, data:
:ref:\`String\<class_String\>\`) \|static\|
:ref:\`🔗\<class_FileAccess_method_set_extended_attribute_string\>\`

Writes file extended attribute with name `attribute_name`{.docutils
.literal} as a UTF-8 encoded string.

**Note:** This method is implemented on Linux, macOS, and Windows.

**Note:** Extended attributes support depends on the file system.
Attributes will be lost when the file is moved between incompatible file
systems.

**Note:** On Linux, only \"user\" namespace attributes are accessible,
namespace prefix should not be included.

**Note:** On Windows, alternate data streams are used to store extended
attributes.

------------------------------------------------------------------------

:ref:\`Error\<enum_@GlobalScope_Error\>\`
**set_hidden_attribute**(file: :ref:\`String\<class_String\>\`, hidden:
:ref:\`bool\<class_bool\>\`) \|static\|
:ref:\`🔗\<class_FileAccess_method_set_hidden_attribute\>\`

Sets file **hidden** attribute.

**Note:** This method is implemented on iOS, BSD, macOS, and Windows.

------------------------------------------------------------------------

:ref:\`Error\<enum_@GlobalScope_Error\>\`
**set_read_only_attribute**(file: :ref:\`String\<class_String\>\`, ro:
:ref:\`bool\<class_bool\>\`) \|static\|
:ref:\`🔗\<class_FileAccess_method_set_read_only_attribute\>\`

Sets file **read only** attribute.

**Note:** This method is implemented on iOS, BSD, macOS, and Windows.

------------------------------------------------------------------------

:ref:\`Error\<enum_@GlobalScope_Error\>\`
**set_unix_permissions**(file: :ref:\`String\<class_String\>\`,
permissions:
\|bitfield\|\[:ref:\`UnixPermissionFlags\<enum_FileAccess_UnixPermissionFlags\>\`\])
\|static\| :ref:\`🔗\<class_FileAccess_method_set_unix_permissions\>\`

Sets file UNIX permissions.

**Note:** This method is implemented on iOS, Linux/BSD, and macOS.

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **store_8**(value:
:ref:\`int\<class_int\>\`)
:ref:\`🔗\<class_FileAccess_method_store_8\>\`

Stores an integer as 8 bits in the file. This advances the file cursor
by 1 byte. Returns `true`{.docutils .literal} if the operation is
successful.

**Note:** The `value`{.docutils .literal} should lie in the interval
`[0, 255]`{.docutils .literal}. Any other value will overflow and wrap
around.

**Note:** If an error occurs, the resulting value of the file position
indicator is indeterminate.

To store a signed integer, use
:ref:\`store_64()\<class_FileAccess_method_store_64\>\`, or convert it
manually (see :ref:\`store_16()\<class_FileAccess_method_store_16\>\`
for an example).

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **store_16**(value:
:ref:\`int\<class_int\>\`)
:ref:\`🔗\<class_FileAccess_method_store_16\>\`

Stores an integer as 16 bits in the file. This advances the file cursor
by 2 bytes. Returns `true`{.docutils .literal} if the operation is
successful.

**Note:** The `value`{.docutils .literal} should lie in the interval
`[0, 2^16 - 1]`{.docutils .literal}. Any other value will overflow and
wrap around.

**Note:** If an error occurs, the resulting value of the file position
indicator is indeterminate.

To store a signed integer, use
:ref:\`store_64()\<class_FileAccess_method_store_64\>\` or store a
signed integer from the interval [`[-2^15,`{.docutils
.literal}](.pre)` 2^15 - 1]`{.docutils .literal} (i.e. keeping one bit
for the signedness) and compute its sign manually when reading. For
example:

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **store_32**(value:
:ref:\`int\<class_int\>\`)
:ref:\`🔗\<class_FileAccess_method_store_32\>\`

Stores an integer as 32 bits in the file. This advances the file cursor
by 4 bytes. Returns `true`{.docutils .literal} if the operation is
successful.

**Note:** The `value`{.docutils .literal} should lie in the interval
`[0, 2^32 - 1]`{.docutils .literal}. Any other value will overflow and
wrap around.

**Note:** If an error occurs, the resulting value of the file position
indicator is indeterminate.

To store a signed integer, use
:ref:\`store_64()\<class_FileAccess_method_store_64\>\`, or convert it
manually (see :ref:\`store_16()\<class_FileAccess_method_store_16\>\`
for an example).

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **store_64**(value:
:ref:\`int\<class_int\>\`)
:ref:\`🔗\<class_FileAccess_method_store_64\>\`

Stores an integer as 64 bits in the file. This advances the file cursor
by 8 bytes. Returns `true`{.docutils .literal} if the operation is
successful.

**Note:** The `value`{.docutils .literal} must lie in the interval
[`[-2^63,`{.docutils .literal}](.pre)` 2^63 - 1]`{.docutils .literal}
(i.e. be a valid :ref:\`int\<class_int\>\` value).

**Note:** If an error occurs, the resulting value of the file position
indicator is indeterminate.

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **store_buffer**(buffer:
:ref:\`PackedByteArray\<class_PackedByteArray\>\`)
:ref:\`🔗\<class_FileAccess_method_store_buffer\>\`

Stores the given array of bytes in the file. This advances the file
cursor by the number of bytes written. Returns `true`{.docutils
.literal} if the operation is successful.

**Note:** If an error occurs, the resulting value of the file position
indicator is indeterminate.

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **store_csv_line**(values:
:ref:\`PackedStringArray\<class_PackedStringArray\>\`, delim:
:ref:\`String\<class_String\>\` = \",\")
:ref:\`🔗\<class_FileAccess_method_store_csv_line\>\`

Stores the given :ref:\`PackedStringArray\<class_PackedStringArray\>\`
in the file as a line formatted in the CSV (Comma-Separated Values)
format. You can pass a different delimiter `delim`{.docutils .literal}
to use other than the default `","`{.docutils .literal} (comma). This
delimiter must be one-character long.

Text will be encoded as UTF-8. Returns `true`{.docutils .literal} if the
operation is successful.

**Note:** If an error occurs, the resulting value of the file position
indicator is indeterminate.

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **store_double**(value:
:ref:\`float\<class_float\>\`)
:ref:\`🔗\<class_FileAccess_method_store_double\>\`

Stores a floating-point number as 64 bits in the file. This advances the
file cursor by 8 bytes. Returns `true`{.docutils .literal} if the
operation is successful.

**Note:** If an error occurs, the resulting value of the file position
indicator is indeterminate.

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **store_float**(value:
:ref:\`float\<class_float\>\`)
:ref:\`🔗\<class_FileAccess_method_store_float\>\`

Stores a floating-point number as 32 bits in the file. This advances the
file cursor by 4 bytes. Returns `true`{.docutils .literal} if the
operation is successful.

**Note:** If an error occurs, the resulting value of the file position
indicator is indeterminate.

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **store_half**(value:
:ref:\`float\<class_float\>\`)
:ref:\`🔗\<class_FileAccess_method_store_half\>\`

Stores a half-precision floating-point number as 16 bits in the file.
This advances the file cursor by 2 bytes. Returns `true`{.docutils
.literal} if the operation is successful.

**Note:** If an error occurs, the resulting value of the file position
indicator is indeterminate.

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **store_line**(line:
:ref:\`String\<class_String\>\`)
:ref:\`🔗\<class_FileAccess_method_store_line\>\`

Stores `line`{.docutils .literal} in the file followed by a newline
character (`\n`{.docutils .literal}), encoding the text as UTF-8. This
advances the file cursor by the length of the line, after the newline
character. The amount of bytes written depends on the UTF-8 encoded
bytes, which may be different from
:ref:\`String.length()\<class_String_method_length\>\` which counts the
number of UTF-32 codepoints. Returns `true`{.docutils .literal} if the
operation is successful.

**Note:** If an error occurs, the resulting value of the file position
indicator is indeterminate.

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **store_pascal_string**(string:
:ref:\`String\<class_String\>\`)
:ref:\`🔗\<class_FileAccess_method_store_pascal_string\>\`

Stores the given :ref:\`String\<class_String\>\` as a line in the file
in Pascal format (i.e. also store the length of the string). Text will
be encoded as UTF-8. This advances the file cursor by the number of
bytes written depending on the UTF-8 encoded bytes, which may be
different from :ref:\`String.length()\<class_String_method_length\>\`
which counts the number of UTF-32 codepoints. Returns `true`{.docutils
.literal} if the operation is successful.

**Note:** If an error occurs, the resulting value of the file position
indicator is indeterminate.

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **store_real**(value:
:ref:\`float\<class_float\>\`)
:ref:\`🔗\<class_FileAccess_method_store_real\>\`

Stores a floating-point number in the file. This advances the file
cursor by either 4 or 8 bytes, depending on the precision used by the
current Godot build.

If using a Godot build compiled with the `precision=single`{.docutils
.literal} option (the default), this method will save a 32-bit float.
Otherwise, if compiled with the `precision=double`{.docutils .literal}
option, this will save a 64-bit float. Returns `true`{.docutils
.literal} if the operation is successful.

**Note:** If an error occurs, the resulting value of the file position
indicator is indeterminate.

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **store_string**(string:
:ref:\`String\<class_String\>\`)
:ref:\`🔗\<class_FileAccess_method_store_string\>\`

Stores `string`{.docutils .literal} in the file without a newline
character (`\n`{.docutils .literal}), encoding the text as UTF-8. This
advances the file cursor by the length of the string in UTF-8 encoded
bytes, which may be different from
:ref:\`String.length()\<class_String_method_length\>\` which counts the
number of UTF-32 codepoints. Returns `true`{.docutils .literal} if the
operation is successful.

**Note:** This method is intended to be used to write text files. The
string is stored as a UTF-8 encoded buffer without string length or
terminating zero, which means that it can\'t be loaded back easily. If
you want to store a retrievable string in a binary file, consider using
:ref:\`store_pascal_string()\<class_FileAccess_method_store_pascal_string\>\`
instead. For retrieving strings from a text file, you can use
[`get_buffer(length).get_string_from_utf8()`{.docutils .literal}](.pre)
(if you know the length) or
:ref:\`get_as_text()\<class_FileAccess_method_get_as_text\>\`.

**Note:** If an error occurs, the resulting value of the file position
indicator is indeterminate.

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **store_var**(value:
:ref:\`Variant\<class_Variant\>\`, full_objects:
:ref:\`bool\<class_bool\>\` = false)
:ref:\`🔗\<class_FileAccess_method_store_var\>\`

Stores any Variant value in the file. If `full_objects`{.docutils
.literal} is `true`{.docutils .literal}, encoding objects is allowed
(and can potentially include code). This advances the file cursor by the
number of bytes written. Returns `true`{.docutils .literal} if the
operation is successful.

Internally, this uses the same encoding mechanism as the
:ref:\`@GlobalScope.var_to_bytes()\<class_@GlobalScope_method_var_to_bytes\>\`
method, as described in the :doc:\`Binary serialization API
\<../tutorials/io/binary_serialization_api\>\` documentation.

**Note:** Not all properties are included. Only properties that are
configured with the
:ref:\`@GlobalScope.PROPERTY_USAGE_STORAGE\<class_@GlobalScope_constant_PROPERTY_USAGE_STORAGE\>\`
flag set will be serialized. You can add a new usage flag to a property
by overriding the
:ref:\`Object._get_property_list()\<class_Object_private_method__get_property_list\>\`
method in your class. You can also check how property usage is
configured by calling
:ref:\`Object._get_property_list()\<class_Object_private_method__get_property_list\>\`.
See :ref:\`PropertyUsageFlags\<enum_@GlobalScope_PropertyUsageFlags\>\`
for the possible usage flags.

**Note:** If an error occurs, the resulting value of the file position
indicator is indeterminate.
:::
::::::::::
:::::::::::
