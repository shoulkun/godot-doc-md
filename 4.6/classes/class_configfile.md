::::::: document
  ------------- ------
  github_url:   hide
  ------------- ------

:::::: {#configfile .section}
[]{#class-configfile}

# ConfigFile

**Inherits:** :ref:\`RefCounted\<class_RefCounted\>\` **\<**
:ref:\`Object\<class_Object\>\`

Helper class to handle INI-style files.

::: {#description .classref-introduction-group .section}
## Description

This helper class can be used to store :ref:\`Variant\<class_Variant\>\`
values on the filesystem using INI-style formatting. The stored values
are identified by a section and a key:

``` {.code .text .literal-block}

[section]
some_key=42
string_example="Hello World3D!"
a_vector=Vector3(1, 0, 2)
```

The stored data can be saved to or parsed from a file, though ConfigFile
objects can also be used directly without accessing the filesystem.

The following example shows how to create a simple **ConfigFile** and
save it on disc:

This example shows how the above file could be loaded:

Any operation that mutates the ConfigFile such as
:ref:\`set_value()\<class_ConfigFile_method_set_value\>\`,
:ref:\`clear()\<class_ConfigFile_method_clear\>\`, or
:ref:\`erase_section()\<class_ConfigFile_method_erase_section\>\`, only
changes what is loaded in memory. If you want to write the change to a
file, you have to save the changes with
:ref:\`save()\<class_ConfigFile_method_save\>\`,
:ref:\`save_encrypted()\<class_ConfigFile_method_save_encrypted\>\`, or
:ref:\`save_encrypted_pass()\<class_ConfigFile_method_save_encrypted_pass\>\`.

Keep in mind that section and property names can\'t contain spaces.
Anything after a space will be ignored on save and on load.

ConfigFiles can also contain manually written comment lines starting
with a semicolon (`;`{.docutils .literal}). Those lines will be ignored
when parsing the file. Note that comments will be lost when saving the
ConfigFile. This can still be useful for dedicated server configuration
files, which are typically never overwritten without explicit user
action.

**Note:** The file extension given to a ConfigFile does not have any
impact on its formatting or behavior. By convention, the
`.cfg`{.docutils .literal} extension is used here, but any other
extension such as `.ini`{.docutils .literal} is also valid. Since
neither `.cfg`{.docutils .literal} nor `.ini`{.docutils .literal} are
standardized, Godot\'s ConfigFile formatting may differ from files
written by other programs.
:::

::: {#methods .classref-reftable-group .section}
## Methods

  ------------------------------------------------------- ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------
  \|void\|                                                :ref:\`clear\<class_ConfigFile_method_clear\>\`()
  :ref:\`String\<class_String\>\`                         :ref:\`encode_to_text\<class_ConfigFile_method_encode_to_text\>\`() \|const\|
  \|void\|                                                :ref:\`erase_section\<class_ConfigFile_method_erase_section\>\`(section: :ref:\`String\<class_String\>\`)
  \|void\|                                                :ref:\`erase_section_key\<class_ConfigFile_method_erase_section_key\>\`(section: :ref:\`String\<class_String\>\`, key: :ref:\`String\<class_String\>\`)
  :ref:\`PackedStringArray\<class_PackedStringArray\>\`   :ref:\`get_section_keys\<class_ConfigFile_method_get_section_keys\>\`(section: :ref:\`String\<class_String\>\`) \|const\|
  :ref:\`PackedStringArray\<class_PackedStringArray\>\`   :ref:\`get_sections\<class_ConfigFile_method_get_sections\>\`() \|const\|
  :ref:\`Variant\<class_Variant\>\`                       :ref:\`get_value\<class_ConfigFile_method_get_value\>\`(section: :ref:\`String\<class_String\>\`, key: :ref:\`String\<class_String\>\`, default: :ref:\`Variant\<class_Variant\>\` = null) \|const\|
  :ref:\`bool\<class_bool\>\`                             :ref:\`has_section\<class_ConfigFile_method_has_section\>\`(section: :ref:\`String\<class_String\>\`) \|const\|
  :ref:\`bool\<class_bool\>\`                             :ref:\`has_section_key\<class_ConfigFile_method_has_section_key\>\`(section: :ref:\`String\<class_String\>\`, key: :ref:\`String\<class_String\>\`) \|const\|
  :ref:\`Error\<enum_@GlobalScope_Error\>\`              :ref:\`load\<class_ConfigFile_method_load\>\`(path: :ref:\`String\<class_String\>\`)
  :ref:\`Error\<enum_@GlobalScope_Error\>\`              :ref:\`load_encrypted\<class_ConfigFile_method_load_encrypted\>\`(path: :ref:\`String\<class_String\>\`, key: :ref:\`PackedByteArray\<class_PackedByteArray\>\`)
  :ref:\`Error\<enum_@GlobalScope_Error\>\`              :ref:\`load_encrypted_pass\<class_ConfigFile_method_load_encrypted_pass\>\`(path: :ref:\`String\<class_String\>\`, password: :ref:\`String\<class_String\>\`)
  :ref:\`Error\<enum_@GlobalScope_Error\>\`              :ref:\`parse\<class_ConfigFile_method_parse\>\`(data: :ref:\`String\<class_String\>\`)
  :ref:\`Error\<enum_@GlobalScope_Error\>\`              :ref:\`save\<class_ConfigFile_method_save\>\`(path: :ref:\`String\<class_String\>\`)
  :ref:\`Error\<enum_@GlobalScope_Error\>\`              :ref:\`save_encrypted\<class_ConfigFile_method_save_encrypted\>\`(path: :ref:\`String\<class_String\>\`, key: :ref:\`PackedByteArray\<class_PackedByteArray\>\`)
  :ref:\`Error\<enum_@GlobalScope_Error\>\`              :ref:\`save_encrypted_pass\<class_ConfigFile_method_save_encrypted_pass\>\`(path: :ref:\`String\<class_String\>\`, password: :ref:\`String\<class_String\>\`)
  \|void\|                                                :ref:\`set_value\<class_ConfigFile_method_set_value\>\`(section: :ref:\`String\<class_String\>\`, key: :ref:\`String\<class_String\>\`, value: :ref:\`Variant\<class_Variant\>\`)
  ------------------------------------------------------- ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------
:::

------------------------------------------------------------------------

::: {#method-descriptions .classref-descriptions-group .section}
## Method Descriptions

\|void\| **clear**() :ref:\`🔗\<class_ConfigFile_method_clear\>\`

Removes the entire contents of the config.

------------------------------------------------------------------------

:ref:\`String\<class_String\>\` **encode_to_text**() \|const\|
:ref:\`🔗\<class_ConfigFile_method_encode_to_text\>\`

Obtain the text version of this config file (the same text that would be
written to a file).

------------------------------------------------------------------------

\|void\| **erase_section**(section: :ref:\`String\<class_String\>\`)
:ref:\`🔗\<class_ConfigFile_method_erase_section\>\`

Deletes the specified section along with all the key-value pairs inside.
Raises an error if the section does not exist.

------------------------------------------------------------------------

\|void\| **erase_section_key**(section: :ref:\`String\<class_String\>\`,
key: :ref:\`String\<class_String\>\`)
:ref:\`🔗\<class_ConfigFile_method_erase_section_key\>\`

Deletes the specified key in a section. Raises an error if either the
section or the key do not exist.

------------------------------------------------------------------------

:ref:\`PackedStringArray\<class_PackedStringArray\>\`
**get_section_keys**(section: :ref:\`String\<class_String\>\`) \|const\|
:ref:\`🔗\<class_ConfigFile_method_get_section_keys\>\`

Returns an array of all defined key identifiers in the specified
section. Raises an error and returns an empty array if the section does
not exist.

------------------------------------------------------------------------

:ref:\`PackedStringArray\<class_PackedStringArray\>\` **get_sections**()
\|const\| :ref:\`🔗\<class_ConfigFile_method_get_sections\>\`

Returns an array of all defined section identifiers.

------------------------------------------------------------------------

:ref:\`Variant\<class_Variant\>\` **get_value**(section:
:ref:\`String\<class_String\>\`, key: :ref:\`String\<class_String\>\`,
default: :ref:\`Variant\<class_Variant\>\` = null) \|const\|
:ref:\`🔗\<class_ConfigFile_method_get_value\>\`

Returns the current value for the specified section and key. If either
the section or the key do not exist, the method returns the fallback
`default`{.docutils .literal} value. If `default`{.docutils .literal} is
not specified or set to `null`{.docutils .literal}, an error is also
raised.

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **has_section**(section:
:ref:\`String\<class_String\>\`) \|const\|
:ref:\`🔗\<class_ConfigFile_method_has_section\>\`

Returns `true`{.docutils .literal} if the specified section exists.

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **has_section_key**(section:
:ref:\`String\<class_String\>\`, key: :ref:\`String\<class_String\>\`)
\|const\| :ref:\`🔗\<class_ConfigFile_method_has_section_key\>\`

Returns `true`{.docutils .literal} if the specified section-key pair
exists.

------------------------------------------------------------------------

:ref:\`Error\<enum_@GlobalScope_Error\>\` **load**(path:
:ref:\`String\<class_String\>\`)
:ref:\`🔗\<class_ConfigFile_method_load\>\`

Loads the config file specified as a parameter. The file\'s contents are
parsed and loaded in the **ConfigFile** object which the method was
called on.

Returns :ref:\`@GlobalScope.OK\<class_@GlobalScope_constant_OK\>\` on
success, or one of the other :ref:\`Error\<enum_@GlobalScope_Error\>\`
values if the operation failed.

------------------------------------------------------------------------

:ref:\`Error\<enum_@GlobalScope_Error\>\` **load_encrypted**(path:
:ref:\`String\<class_String\>\`, key:
:ref:\`PackedByteArray\<class_PackedByteArray\>\`)
:ref:\`🔗\<class_ConfigFile_method_load_encrypted\>\`

Loads the encrypted config file specified as a parameter, using the
provided `key`{.docutils .literal} to decrypt it. The file\'s contents
are parsed and loaded in the **ConfigFile** object which the method was
called on.

Returns :ref:\`@GlobalScope.OK\<class_@GlobalScope_constant_OK\>\` on
success, or one of the other :ref:\`Error\<enum_@GlobalScope_Error\>\`
values if the operation failed.

------------------------------------------------------------------------

:ref:\`Error\<enum_@GlobalScope_Error\>\` **load_encrypted_pass**(path:
:ref:\`String\<class_String\>\`, password:
:ref:\`String\<class_String\>\`)
:ref:\`🔗\<class_ConfigFile_method_load_encrypted_pass\>\`

Loads the encrypted config file specified as a parameter, using the
provided `password`{.docutils .literal} to decrypt it. The file\'s
contents are parsed and loaded in the **ConfigFile** object which the
method was called on.

Returns :ref:\`@GlobalScope.OK\<class_@GlobalScope_constant_OK\>\` on
success, or one of the other :ref:\`Error\<enum_@GlobalScope_Error\>\`
values if the operation failed.

------------------------------------------------------------------------

:ref:\`Error\<enum_@GlobalScope_Error\>\` **parse**(data:
:ref:\`String\<class_String\>\`)
:ref:\`🔗\<class_ConfigFile_method_parse\>\`

Parses the passed string as the contents of a config file. The string is
parsed and loaded in the ConfigFile object which the method was called
on.

Returns :ref:\`@GlobalScope.OK\<class_@GlobalScope_constant_OK\>\` on
success, or one of the other :ref:\`Error\<enum_@GlobalScope_Error\>\`
values if the operation failed.

------------------------------------------------------------------------

:ref:\`Error\<enum_@GlobalScope_Error\>\` **save**(path:
:ref:\`String\<class_String\>\`)
:ref:\`🔗\<class_ConfigFile_method_save\>\`

Saves the contents of the **ConfigFile** object to the file specified as
a parameter. The output file uses an INI-style structure.

Returns :ref:\`@GlobalScope.OK\<class_@GlobalScope_constant_OK\>\` on
success, or one of the other :ref:\`Error\<enum_@GlobalScope_Error\>\`
values if the operation failed.

------------------------------------------------------------------------

:ref:\`Error\<enum_@GlobalScope_Error\>\` **save_encrypted**(path:
:ref:\`String\<class_String\>\`, key:
:ref:\`PackedByteArray\<class_PackedByteArray\>\`)
:ref:\`🔗\<class_ConfigFile_method_save_encrypted\>\`

Saves the contents of the **ConfigFile** object to the AES-256 encrypted
file specified as a parameter, using the provided `key`{.docutils
.literal} to encrypt it. The output file uses an INI-style structure.

Returns :ref:\`@GlobalScope.OK\<class_@GlobalScope_constant_OK\>\` on
success, or one of the other :ref:\`Error\<enum_@GlobalScope_Error\>\`
values if the operation failed.

------------------------------------------------------------------------

:ref:\`Error\<enum_@GlobalScope_Error\>\` **save_encrypted_pass**(path:
:ref:\`String\<class_String\>\`, password:
:ref:\`String\<class_String\>\`)
:ref:\`🔗\<class_ConfigFile_method_save_encrypted_pass\>\`

Saves the contents of the **ConfigFile** object to the AES-256 encrypted
file specified as a parameter, using the provided `password`{.docutils
.literal} to encrypt it. The output file uses an INI-style structure.

Returns :ref:\`@GlobalScope.OK\<class_@GlobalScope_constant_OK\>\` on
success, or one of the other :ref:\`Error\<enum_@GlobalScope_Error\>\`
values if the operation failed.

------------------------------------------------------------------------

\|void\| **set_value**(section: :ref:\`String\<class_String\>\`, key:
:ref:\`String\<class_String\>\`, value:
:ref:\`Variant\<class_Variant\>\`)
:ref:\`🔗\<class_ConfigFile_method_set_value\>\`

Assigns a value to the specified key of the specified section. If either
the section or the key do not exist, they are created. Passing a
`null`{.docutils .literal} value deletes the specified key if it exists,
and deletes the section if it ends up empty once the key has been
removed.
:::
::::::
:::::::
