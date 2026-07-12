:::::::: document
  ------------- ------
  github_url:   hide
  ------------- ------

::::::: {#resourceimportercsvtranslation .section}
[]{#class-resourceimportercsvtranslation}

# ResourceImporterCSVTranslation

**Inherits:** :ref:\`ResourceImporter\<class_ResourceImporter\>\` **\<**
:ref:\`RefCounted\<class_RefCounted\>\` **\<**
:ref:\`Object\<class_Object\>\`

Imports comma-separated values as
:ref:\`Translation\<class_Translation\>\`s.

::: {#description .classref-introduction-group .section}
## Description

Comma-separated values are a plain text table storage format. The
format\'s simplicity makes it easy to edit in any text editor or
spreadsheet software. This makes it a common choice for game
localization.

In the CSV file used for translation, the first column contains string
identifiers, and the first row serves as the header. The first column\'s
header can be any value. The remaining headers indicate the locale for
that column. Columns whose headers begin with an underscore
(`_`{.docutils .literal}) will be ignored.

**Example CSV file:**

``` {.code .text .literal-block}

keys,en,es,ja
GREET,"Hello, friend!","Hola, amigo!",こんにちは
ASK,How are you?,Cómo está?,元気ですか
BYE,Goodbye,Adiós,さようなら
QUOTE,"""Hello"" said the man.","""Hola"" dijo el hombre.",「こんにちは」男は言いました
```

Although keys in the first column typically use uppercase string
identifiers, it is not uncommon to directly use strings appearing in the
game as keys. To avoid string ambiguity, you can use a special
[`?context`{.docutils .literal}](.pre) column to specify the context to
use with :ref:\`Object.tr()\<class_Object_method_tr\>\`.

``` {.code .text .literal-block}

en,?context,fr,ja,zh
Letter,Alphabet,Lettre,字母,字母
Letter,Message,Courrier,手紙,信件
```

To set the plural form of a string to use with
:ref:\`Object.tr_n()\<class_Object_method_tr_n\>\`, add a special
[`?plural`{.docutils .literal}](.pre) column. After setting the plural
form of the source string in this column, you can add additional rows to
provide translations for more plural forms. The first column and all
special columns in these plural form rows must be empty.

Godot includes built-in plural rules for some languages. You can also
customize them using a special [`?pluralrule`{.docutils .literal}](.pre)
row. See [GNU
gettext](https://www.gnu.org/software/gettext/manual/html_node/Plural-forms.html){.reference
.external} for examples and more info.

``` {.code .text .literal-block}

en,?plural,fr,ru,zh,_Comment
?pluralrule,,nplurals=2; plural=(n >= 2);,,,Customize the plural rule for French
There is %d apple,There are %d apples,Il y a %d pomme,Есть %d яблоко,那里有%d个苹果,
,,Il y a %d pommes,Есть %d яблока,,
,,,Есть %d яблок,,
```
:::

::: {#tutorials .classref-introduction-group .section}
## Tutorials

- :doc:\`Importing translations
  \<../tutorials/assets_pipeline/importing_translations\>\`
:::

::: {#properties .classref-reftable-group .section}
## Properties

  ----------------------------- ------------------------------------------------------------------------------------------------------- -----------------------------
  :ref:\`int\<class_int\>\`     :ref:\`compress\<class_ResourceImporterCSVTranslation_property_compress\>\`                             `1`{.docutils .literal}
  :ref:\`int\<class_int\>\`     :ref:\`delimiter\<class_ResourceImporterCSVTranslation_property_delimiter\>\`                           `0`{.docutils .literal}
  :ref:\`bool\<class_bool\>\`   :ref:\`unescape_keys\<class_ResourceImporterCSVTranslation_property_unescape_keys\>\`                   `false`{.docutils .literal}
  :ref:\`bool\<class_bool\>\`   :ref:\`unescape_translations\<class_ResourceImporterCSVTranslation_property_unescape_translations\>\`   `true`{.docutils .literal}
  ----------------------------- ------------------------------------------------------------------------------------------------------- -----------------------------
:::

------------------------------------------------------------------------

::: {#property-descriptions .classref-descriptions-group .section}
## Property Descriptions

:ref:\`int\<class_int\>\` **compress** = `1`{.docutils .literal}
:ref:\`🔗\<class_ResourceImporterCSVTranslation_property_compress\>\`

- **Disabled**: Creates a :ref:\`Translation\<class_Translation\>\`.
- **Auto**: Creates an
  :ref:\`OptimizedTranslation\<class_OptimizedTranslation\>\` when
  possible. This makes the resulting file smaller at the cost of a small
  CPU overhead. Falls back to :ref:\`Translation\<class_Translation\>\`
  for translations with context or plural forms.

------------------------------------------------------------------------

:ref:\`int\<class_int\>\` **delimiter** = `0`{.docutils .literal}
:ref:\`🔗\<class_ResourceImporterCSVTranslation_property_delimiter\>\`

The delimiter to use in the CSV file. The default value matches the
common CSV convention. Tab-separated values are sometimes called TSV
files.

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **unescape_keys** = `false`{.docutils
.literal}
:ref:\`🔗\<class_ResourceImporterCSVTranslation_property_unescape_keys\>\`

If `true`{.docutils .literal}, message keys in the CSV file are
unescaped using
:ref:\`String.c_unescape()\<class_String_method_c_unescape\>\` during
the import process.

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **unescape_translations** = `true`{.docutils
.literal}
:ref:\`🔗\<class_ResourceImporterCSVTranslation_property_unescape_translations\>\`

If `true`{.docutils .literal}, message translations in the CSV file are
unescaped using
:ref:\`String.c_unescape()\<class_String_method_c_unescape\>\` during
the import process.
:::
:::::::
::::::::
