::::::::: document
  ------------- ------
  github_url:   hide
  ------------- ------

:::::::: {#regexmatch .section}
[]{#class-regexmatch}

# RegExMatch

**Inherits:** :ref:\`RefCounted\<class_RefCounted\>\` **\<**
:ref:\`Object\<class_Object\>\`

Contains the results of a :ref:\`RegEx\<class_RegEx\>\` search.

::: {#description .classref-introduction-group .section}
## Description

Contains the results of a single :ref:\`RegEx\<class_RegEx\>\` match
returned by :ref:\`RegEx.search()\<class_RegEx_method_search\>\` and
:ref:\`RegEx.search_all()\<class_RegEx_method_search_all\>\`. It can be
used to find the position and range of the match and its capturing
groups, and it can extract its substring for you.
:::

::: {#properties .classref-reftable-group .section}
## Properties

  ------------------------------------------------------- ------------------------------------------------------- -------------------------------------------
  :ref:\`Dictionary\<class_Dictionary\>\`                 :ref:\`names\<class_RegExMatch_property_names\>\`       `{}`{.docutils .literal}
  :ref:\`PackedStringArray\<class_PackedStringArray\>\`   :ref:\`strings\<class_RegExMatch_property_strings\>\`   `PackedStringArray()`{.docutils .literal}
  :ref:\`String\<class_String\>\`                         :ref:\`subject\<class_RegExMatch_property_subject\>\`   `""`{.docutils .literal}
  ------------------------------------------------------- ------------------------------------------------------- -------------------------------------------
:::

::: {#methods .classref-reftable-group .section}
## Methods

  --------------------------------- ------------------------------------------------------------------------------------------------------------------
  :ref:\`int\<class_int\>\`         :ref:\`get_end\<class_RegExMatch_method_get_end\>\`(name: :ref:\`Variant\<class_Variant\>\` = 0) \|const\|
  :ref:\`int\<class_int\>\`         :ref:\`get_group_count\<class_RegExMatch_method_get_group_count\>\`() \|const\|
  :ref:\`int\<class_int\>\`         :ref:\`get_start\<class_RegExMatch_method_get_start\>\`(name: :ref:\`Variant\<class_Variant\>\` = 0) \|const\|
  :ref:\`String\<class_String\>\`   :ref:\`get_string\<class_RegExMatch_method_get_string\>\`(name: :ref:\`Variant\<class_Variant\>\` = 0) \|const\|
  --------------------------------- ------------------------------------------------------------------------------------------------------------------
:::

------------------------------------------------------------------------

::: {#property-descriptions .classref-descriptions-group .section}
## Property Descriptions

:ref:\`Dictionary\<class_Dictionary\>\` **names** = `{}`{.docutils
.literal} :ref:\`🔗\<class_RegExMatch_property_names\>\`

- :ref:\`Dictionary\<class_Dictionary\>\` **get_names**()

A dictionary of named groups and its corresponding group number. Only
groups that were matched are included. If multiple groups have the same
name, that name would refer to the first matching one.

------------------------------------------------------------------------

:ref:\`PackedStringArray\<class_PackedStringArray\>\` **strings** =
`PackedStringArray()`{.docutils .literal}
:ref:\`🔗\<class_RegExMatch_property_strings\>\`

- :ref:\`PackedStringArray\<class_PackedStringArray\>\`
  **get_strings**()

An :ref:\`Array\<class_Array\>\` of the match and its capturing groups.

**Note:** The returned array is *copied* and any changes to it will not
update the original property value. See
:ref:\`PackedStringArray\<class_PackedStringArray\>\` for more details.

------------------------------------------------------------------------

:ref:\`String\<class_String\>\` **subject** = `""`{.docutils .literal}
:ref:\`🔗\<class_RegExMatch_property_subject\>\`

- :ref:\`String\<class_String\>\` **get_subject**()

The source string used with the search pattern to find this matching
result.
:::

------------------------------------------------------------------------

::: {#method-descriptions .classref-descriptions-group .section}
## Method Descriptions

:ref:\`int\<class_int\>\` **get_end**(name:
:ref:\`Variant\<class_Variant\>\` = 0) \|const\|
:ref:\`🔗\<class_RegExMatch_method_get_end\>\`

Returns the end position of the match within the source string. The end
position of capturing groups can be retrieved by providing its group
number as an integer or its string name (if it\'s a named group). The
default value of 0 refers to the whole pattern.

Returns -1 if the group did not match or doesn\'t exist.

------------------------------------------------------------------------

:ref:\`int\<class_int\>\` **get_group_count**() \|const\|
:ref:\`🔗\<class_RegExMatch_method_get_group_count\>\`

Returns the number of capturing groups.

------------------------------------------------------------------------

:ref:\`int\<class_int\>\` **get_start**(name:
:ref:\`Variant\<class_Variant\>\` = 0) \|const\|
:ref:\`🔗\<class_RegExMatch_method_get_start\>\`

Returns the starting position of the match within the source string. The
starting position of capturing groups can be retrieved by providing its
group number as an integer or its string name (if it\'s a named group).
The default value of 0 refers to the whole pattern.

Returns -1 if the group did not match or doesn\'t exist.

------------------------------------------------------------------------

:ref:\`String\<class_String\>\` **get_string**(name:
:ref:\`Variant\<class_Variant\>\` = 0) \|const\|
:ref:\`🔗\<class_RegExMatch_method_get_string\>\`

Returns the substring of the match from the source string. Capturing
groups can be retrieved by providing its group number as an integer or
its string name (if it\'s a named group). The default value of 0 refers
to the whole pattern.

Returns an empty string if the group did not match or doesn\'t exist.
:::
::::::::
:::::::::
