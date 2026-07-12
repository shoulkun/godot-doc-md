::::::::: document
  ------------- ------
  github_url:   hide
  ------------- ------

:::::::: {#codehighlighter .section}
[]{#class-codehighlighter}

# CodeHighlighter

**Inherits:** :ref:\`SyntaxHighlighter\<class_SyntaxHighlighter\>\`
**\<** :ref:\`Resource\<class_Resource\>\` **\<**
:ref:\`RefCounted\<class_RefCounted\>\` **\<**
:ref:\`Object\<class_Object\>\`

A syntax highlighter intended for code.

::: {#description .classref-introduction-group .section}
## Description

By adjusting various properties of this resource, you can change the
colors of strings, comments, numbers, and other text patterns inside a
:ref:\`TextEdit\<class_TextEdit\>\` control.
:::

::: {#properties .classref-reftable-group .section}
## Properties

  ----------------------------------------- ---------------------------------------------------------------------------------------- -----------------------------------------
  :ref:\`Dictionary\<class_Dictionary\>\`   :ref:\`color_regions\<class_CodeHighlighter_property_color_regions\>\`                   `{}`{.docutils .literal}
  :ref:\`Color\<class_Color\>\`             :ref:\`function_color\<class_CodeHighlighter_property_function_color\>\`                 `Color(0, 0, 0, 1)`{.docutils .literal}
  :ref:\`Dictionary\<class_Dictionary\>\`   :ref:\`keyword_colors\<class_CodeHighlighter_property_keyword_colors\>\`                 `{}`{.docutils .literal}
  :ref:\`Dictionary\<class_Dictionary\>\`   :ref:\`member_keyword_colors\<class_CodeHighlighter_property_member_keyword_colors\>\`   `{}`{.docutils .literal}
  :ref:\`Color\<class_Color\>\`             :ref:\`member_variable_color\<class_CodeHighlighter_property_member_variable_color\>\`   `Color(0, 0, 0, 1)`{.docutils .literal}
  :ref:\`Color\<class_Color\>\`             :ref:\`number_color\<class_CodeHighlighter_property_number_color\>\`                     `Color(0, 0, 0, 1)`{.docutils .literal}
  :ref:\`Color\<class_Color\>\`             :ref:\`symbol_color\<class_CodeHighlighter_property_symbol_color\>\`                     `Color(0, 0, 0, 1)`{.docutils .literal}
  ----------------------------------------- ---------------------------------------------------------------------------------------- -----------------------------------------
:::

::: {#methods .classref-reftable-group .section}
## Methods

  ------------------------------- --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------
  \|void\|                        :ref:\`add_color_region\<class_CodeHighlighter_method_add_color_region\>\`(start_key: :ref:\`String\<class_String\>\`, end_key: :ref:\`String\<class_String\>\`, color: :ref:\`Color\<class_Color\>\`, line_only: :ref:\`bool\<class_bool\>\` = false)
  \|void\|                        :ref:\`add_keyword_color\<class_CodeHighlighter_method_add_keyword_color\>\`(keyword: :ref:\`String\<class_String\>\`, color: :ref:\`Color\<class_Color\>\`)
  \|void\|                        :ref:\`add_member_keyword_color\<class_CodeHighlighter_method_add_member_keyword_color\>\`(member_keyword: :ref:\`String\<class_String\>\`, color: :ref:\`Color\<class_Color\>\`)
  \|void\|                        :ref:\`clear_color_regions\<class_CodeHighlighter_method_clear_color_regions\>\`()
  \|void\|                        :ref:\`clear_keyword_colors\<class_CodeHighlighter_method_clear_keyword_colors\>\`()
  \|void\|                        :ref:\`clear_member_keyword_colors\<class_CodeHighlighter_method_clear_member_keyword_colors\>\`()
  :ref:\`Color\<class_Color\>\`   :ref:\`get_keyword_color\<class_CodeHighlighter_method_get_keyword_color\>\`(keyword: :ref:\`String\<class_String\>\`) \|const\|
  :ref:\`Color\<class_Color\>\`   :ref:\`get_member_keyword_color\<class_CodeHighlighter_method_get_member_keyword_color\>\`(member_keyword: :ref:\`String\<class_String\>\`) \|const\|
  :ref:\`bool\<class_bool\>\`     :ref:\`has_color_region\<class_CodeHighlighter_method_has_color_region\>\`(start_key: :ref:\`String\<class_String\>\`) \|const\|
  :ref:\`bool\<class_bool\>\`     :ref:\`has_keyword_color\<class_CodeHighlighter_method_has_keyword_color\>\`(keyword: :ref:\`String\<class_String\>\`) \|const\|
  :ref:\`bool\<class_bool\>\`     :ref:\`has_member_keyword_color\<class_CodeHighlighter_method_has_member_keyword_color\>\`(member_keyword: :ref:\`String\<class_String\>\`) \|const\|
  \|void\|                        :ref:\`remove_color_region\<class_CodeHighlighter_method_remove_color_region\>\`(start_key: :ref:\`String\<class_String\>\`)
  \|void\|                        :ref:\`remove_keyword_color\<class_CodeHighlighter_method_remove_keyword_color\>\`(keyword: :ref:\`String\<class_String\>\`)
  \|void\|                        :ref:\`remove_member_keyword_color\<class_CodeHighlighter_method_remove_member_keyword_color\>\`(member_keyword: :ref:\`String\<class_String\>\`)
  ------------------------------- --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------
:::

------------------------------------------------------------------------

::: {#property-descriptions .classref-descriptions-group .section}
## Property Descriptions

:ref:\`Dictionary\<class_Dictionary\>\` **color_regions** =
`{}`{.docutils .literal}
:ref:\`🔗\<class_CodeHighlighter_property_color_regions\>\`

- \|void\| **set_color_regions**(value:
  :ref:\`Dictionary\<class_Dictionary\>\`)
- :ref:\`Dictionary\<class_Dictionary\>\` **get_color_regions**()

Sets the color regions. All existing regions will be removed. The
:ref:\`Dictionary\<class_Dictionary\>\` key is the region start and end
key, separated by a space. The value is the region color.

------------------------------------------------------------------------

:ref:\`Color\<class_Color\>\` **function_color** =
`Color(0, 0, 0, 1)`{.docutils .literal}
:ref:\`🔗\<class_CodeHighlighter_property_function_color\>\`

- \|void\| **set_function_color**(value: :ref:\`Color\<class_Color\>\`)
- :ref:\`Color\<class_Color\>\` **get_function_color**()

Sets color for functions. A function is a non-keyword string followed by
a \'(\'.

------------------------------------------------------------------------

:ref:\`Dictionary\<class_Dictionary\>\` **keyword_colors** =
`{}`{.docutils .literal}
:ref:\`🔗\<class_CodeHighlighter_property_keyword_colors\>\`

- \|void\| **set_keyword_colors**(value:
  :ref:\`Dictionary\<class_Dictionary\>\`)
- :ref:\`Dictionary\<class_Dictionary\>\` **get_keyword_colors**()

Sets the keyword colors. All existing keywords will be removed. The
:ref:\`Dictionary\<class_Dictionary\>\` key is the keyword. The value is
the keyword color.

------------------------------------------------------------------------

:ref:\`Dictionary\<class_Dictionary\>\` **member_keyword_colors** =
`{}`{.docutils .literal}
:ref:\`🔗\<class_CodeHighlighter_property_member_keyword_colors\>\`

- \|void\| **set_member_keyword_colors**(value:
  :ref:\`Dictionary\<class_Dictionary\>\`)
- :ref:\`Dictionary\<class_Dictionary\>\`
  **get_member_keyword_colors**()

Sets the member keyword colors. All existing member keyword will be
removed. The :ref:\`Dictionary\<class_Dictionary\>\` key is the member
keyword. The value is the member keyword color.

------------------------------------------------------------------------

:ref:\`Color\<class_Color\>\` **member_variable_color** =
`Color(0, 0, 0, 1)`{.docutils .literal}
:ref:\`🔗\<class_CodeHighlighter_property_member_variable_color\>\`

- \|void\| **set_member_variable_color**(value:
  :ref:\`Color\<class_Color\>\`)
- :ref:\`Color\<class_Color\>\` **get_member_variable_color**()

Sets color for member variables. A member variable is non-keyword,
non-function string proceeded with a \'.\'.

------------------------------------------------------------------------

:ref:\`Color\<class_Color\>\` **number_color** =
`Color(0, 0, 0, 1)`{.docutils .literal}
:ref:\`🔗\<class_CodeHighlighter_property_number_color\>\`

- \|void\| **set_number_color**(value: :ref:\`Color\<class_Color\>\`)
- :ref:\`Color\<class_Color\>\` **get_number_color**()

Sets the color for numbers.

------------------------------------------------------------------------

:ref:\`Color\<class_Color\>\` **symbol_color** =
`Color(0, 0, 0, 1)`{.docutils .literal}
:ref:\`🔗\<class_CodeHighlighter_property_symbol_color\>\`

- \|void\| **set_symbol_color**(value: :ref:\`Color\<class_Color\>\`)
- :ref:\`Color\<class_Color\>\` **get_symbol_color**()

Sets the color for symbols.
:::

------------------------------------------------------------------------

::: {#method-descriptions .classref-descriptions-group .section}
## Method Descriptions

\|void\| **add_color_region**(start_key:
:ref:\`String\<class_String\>\`, end_key:
:ref:\`String\<class_String\>\`, color: :ref:\`Color\<class_Color\>\`,
line_only: :ref:\`bool\<class_bool\>\` = false)
:ref:\`🔗\<class_CodeHighlighter_method_add_color_region\>\`

Adds a color region (such as for comments or strings) from
`start_key`{.docutils .literal} to `end_key`{.docutils .literal}. Both
keys should be symbols, and `start_key`{.docutils .literal} must not be
shared with other delimiters.

If `line_only`{.docutils .literal} is `true`{.docutils .literal} or
`end_key`{.docutils .literal} is an empty
:ref:\`String\<class_String\>\`, the region does not carry over to the
next line.

------------------------------------------------------------------------

\|void\| **add_keyword_color**(keyword: :ref:\`String\<class_String\>\`,
color: :ref:\`Color\<class_Color\>\`)
:ref:\`🔗\<class_CodeHighlighter_method_add_keyword_color\>\`

Sets the color for a keyword.

The keyword cannot contain any symbols except \'_\'.

------------------------------------------------------------------------

\|void\| **add_member_keyword_color**(member_keyword:
:ref:\`String\<class_String\>\`, color: :ref:\`Color\<class_Color\>\`)
:ref:\`🔗\<class_CodeHighlighter_method_add_member_keyword_color\>\`

Sets the color for a member keyword.

The member keyword cannot contain any symbols except \'_\'.

It will not be highlighted if preceded by a \'.\'.

------------------------------------------------------------------------

\|void\| **clear_color_regions**()
:ref:\`🔗\<class_CodeHighlighter_method_clear_color_regions\>\`

Removes all color regions.

------------------------------------------------------------------------

\|void\| **clear_keyword_colors**()
:ref:\`🔗\<class_CodeHighlighter_method_clear_keyword_colors\>\`

Removes all keywords.

------------------------------------------------------------------------

\|void\| **clear_member_keyword_colors**()
:ref:\`🔗\<class_CodeHighlighter_method_clear_member_keyword_colors\>\`

Removes all member keywords.

------------------------------------------------------------------------

:ref:\`Color\<class_Color\>\` **get_keyword_color**(keyword:
:ref:\`String\<class_String\>\`) \|const\|
:ref:\`🔗\<class_CodeHighlighter_method_get_keyword_color\>\`

Returns the color for a keyword.

------------------------------------------------------------------------

:ref:\`Color\<class_Color\>\`
**get_member_keyword_color**(member_keyword:
:ref:\`String\<class_String\>\`) \|const\|
:ref:\`🔗\<class_CodeHighlighter_method_get_member_keyword_color\>\`

Returns the color for a member keyword.

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **has_color_region**(start_key:
:ref:\`String\<class_String\>\`) \|const\|
:ref:\`🔗\<class_CodeHighlighter_method_has_color_region\>\`

Returns `true`{.docutils .literal} if the start key exists, else
`false`{.docutils .literal}.

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **has_keyword_color**(keyword:
:ref:\`String\<class_String\>\`) \|const\|
:ref:\`🔗\<class_CodeHighlighter_method_has_keyword_color\>\`

Returns `true`{.docutils .literal} if the keyword exists, else
`false`{.docutils .literal}.

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **has_member_keyword_color**(member_keyword:
:ref:\`String\<class_String\>\`) \|const\|
:ref:\`🔗\<class_CodeHighlighter_method_has_member_keyword_color\>\`

Returns `true`{.docutils .literal} if the member keyword exists, else
`false`{.docutils .literal}.

------------------------------------------------------------------------

\|void\| **remove_color_region**(start_key:
:ref:\`String\<class_String\>\`)
:ref:\`🔗\<class_CodeHighlighter_method_remove_color_region\>\`

Removes the color region that uses that start key.

------------------------------------------------------------------------

\|void\| **remove_keyword_color**(keyword:
:ref:\`String\<class_String\>\`)
:ref:\`🔗\<class_CodeHighlighter_method_remove_keyword_color\>\`

Removes the keyword.

------------------------------------------------------------------------

\|void\| **remove_member_keyword_color**(member_keyword:
:ref:\`String\<class_String\>\`)
:ref:\`🔗\<class_CodeHighlighter_method_remove_member_keyword_color\>\`

Removes the member keyword.
:::
::::::::
:::::::::
