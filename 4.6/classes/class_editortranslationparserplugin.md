::::::: document
  ------------- ------
  github_url:   hide
  ------------- ------

:::::: {#editortranslationparserplugin .section}
[]{#class-editortranslationparserplugin}

# EditorTranslationParserPlugin

**Inherits:** :ref:\`RefCounted\<class_RefCounted\>\` **\<**
:ref:\`Object\<class_Object\>\`

Plugin for adding custom parsers to extract strings that are to be
translated from custom files (.csv, .json etc.).

::: {#description .classref-introduction-group .section}
## Description

**EditorTranslationParserPlugin** is invoked when a file is being parsed
to extract strings that require translation. To define the parsing and
string extraction logic, override the
:ref:\`_parse_file()\<class_EditorTranslationParserPlugin_private_method__parse_file\>\`
method in script.

The return value should be an :ref:\`Array\<class_Array\>\` of
:ref:\`PackedStringArray\<class_PackedStringArray\>\`s, one for each
extracted translatable string. Each entry should contain
`[msgid, msgctxt, msgid_plural, comment, source_line]`{.docutils
.literal}, where all except `msgid`{.docutils .literal} are optional.
Empty strings will be ignored.

The extracted strings will be written into a translation template file
selected by user under \"Template Generation\" in \"Localization\" tab
in \"Project Settings\" menu.

Below shows an example of a custom parser that extracts strings from a
CSV file to write into a template.

To add a translatable string associated with a context, plural, comment,
or source line:

**Note:** If you override parsing logic for standard script types
(GDScript, C#, etc.), it would be better to load the `path`{.docutils
.literal} argument using
:ref:\`ResourceLoader.load()\<class_ResourceLoader_method_load\>\`. This
is because built-in scripts are loaded as
:ref:\`Resource\<class_Resource\>\` type, not
:ref:\`FileAccess\<class_FileAccess\>\` type. For example:

To use **EditorTranslationParserPlugin**, register it using the
:ref:\`EditorPlugin.add_translation_parser_plugin()\<class_EditorPlugin_method_add_translation_parser_plugin\>\`
method first.
:::

::: {#methods .classref-reftable-group .section}
## Methods

  ---------------------------------------------------------------------------------------- -------------------------------------------------------------------------------------------------------------------------------------------------
  :ref:\`PackedStringArray\<class_PackedStringArray\>\`                                    :ref:\`_get_recognized_extensions\<class_EditorTranslationParserPlugin_private_method__get_recognized_extensions\>\`() \|virtual\| \|const\|
  :ref:\`Array\<class_Array\>\`\[:ref:\`PackedStringArray\<class_PackedStringArray\>\`\]   :ref:\`_parse_file\<class_EditorTranslationParserPlugin_private_method__parse_file\>\`(path: :ref:\`String\<class_String\>\`) \|virtual\|
  ---------------------------------------------------------------------------------------- -------------------------------------------------------------------------------------------------------------------------------------------------
:::

------------------------------------------------------------------------

::: {#method-descriptions .classref-descriptions-group .section}
## Method Descriptions

:ref:\`PackedStringArray\<class_PackedStringArray\>\`
**_get_recognized_extensions**() \|virtual\| \|const\|
:ref:\`🔗\<class_EditorTranslationParserPlugin_private_method__get_recognized_extensions\>\`

Gets the list of file extensions to associate with this parser, e.g.
`["csv"]`{.docutils .literal}.

------------------------------------------------------------------------

:ref:\`Array\<class_Array\>\`\[:ref:\`PackedStringArray\<class_PackedStringArray\>\`\]
**_parse_file**(path: :ref:\`String\<class_String\>\`) \|virtual\|
:ref:\`🔗\<class_EditorTranslationParserPlugin_private_method__parse_file\>\`

Override this method to define a custom parsing logic to extract the
translatable strings.
:::
::::::
:::::::
