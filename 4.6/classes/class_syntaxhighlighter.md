::::::: document
  ------------- ------
  github_url:   hide
  ------------- ------

:::::: {#syntaxhighlighter .section}
[]{#class-syntaxhighlighter}

# SyntaxHighlighter

**Inherits:** :ref:\`Resource\<class_Resource\>\` **\<**
:ref:\`RefCounted\<class_RefCounted\>\` **\<**
:ref:\`Object\<class_Object\>\`

**Inherited By:** :ref:\`CodeHighlighter\<class_CodeHighlighter\>\`,
:ref:\`EditorSyntaxHighlighter\<class_EditorSyntaxHighlighter\>\`

Base class for syntax highlighters. Provides syntax highlighting data to
a :ref:\`TextEdit\<class_TextEdit\>\`.

::: {#description .classref-introduction-group .section}
## Description

Base class for syntax highlighters. Provides syntax highlighting data to
a :ref:\`TextEdit\<class_TextEdit\>\`. The associated
:ref:\`TextEdit\<class_TextEdit\>\` will call into the
**SyntaxHighlighter** on an as-needed basis.

**Note:** A **SyntaxHighlighter** instance should not be used across
multiple :ref:\`TextEdit\<class_TextEdit\>\` nodes.
:::

::: {#methods .classref-reftable-group .section}
## Methods

  ----------------------------------------- --------------------------------------------------------------------------------------------------------------------------------------------------------------------------
  \|void\|                                  :ref:\`_clear_highlighting_cache\<class_SyntaxHighlighter_private_method__clear_highlighting_cache\>\`() \|virtual\|
  :ref:\`Dictionary\<class_Dictionary\>\`   :ref:\`_get_line_syntax_highlighting\<class_SyntaxHighlighter_private_method__get_line_syntax_highlighting\>\`(line: :ref:\`int\<class_int\>\`) \|virtual\| \|const\|
  \|void\|                                  :ref:\`_update_cache\<class_SyntaxHighlighter_private_method__update_cache\>\`() \|virtual\|
  \|void\|                                  :ref:\`clear_highlighting_cache\<class_SyntaxHighlighter_method_clear_highlighting_cache\>\`()
  :ref:\`Dictionary\<class_Dictionary\>\`   :ref:\`get_line_syntax_highlighting\<class_SyntaxHighlighter_method_get_line_syntax_highlighting\>\`(line: :ref:\`int\<class_int\>\`)
  :ref:\`TextEdit\<class_TextEdit\>\`       :ref:\`get_text_edit\<class_SyntaxHighlighter_method_get_text_edit\>\`() \|const\|
  \|void\|                                  :ref:\`update_cache\<class_SyntaxHighlighter_method_update_cache\>\`()
  ----------------------------------------- --------------------------------------------------------------------------------------------------------------------------------------------------------------------------
:::

------------------------------------------------------------------------

::: {#method-descriptions .classref-descriptions-group .section}
## Method Descriptions

\|void\| **_clear_highlighting_cache**() \|virtual\|
:ref:\`🔗\<class_SyntaxHighlighter_private_method__clear_highlighting_cache\>\`

Virtual method which can be overridden to clear any local caches.

------------------------------------------------------------------------

:ref:\`Dictionary\<class_Dictionary\>\`
**_get_line_syntax_highlighting**(line: :ref:\`int\<class_int\>\`)
\|virtual\| \|const\|
:ref:\`🔗\<class_SyntaxHighlighter_private_method__get_line_syntax_highlighting\>\`

Virtual method which can be overridden to return syntax highlighting
data.

See
:ref:\`get_line_syntax_highlighting()\<class_SyntaxHighlighter_method_get_line_syntax_highlighting\>\`
for more details.

------------------------------------------------------------------------

\|void\| **_update_cache**() \|virtual\|
:ref:\`🔗\<class_SyntaxHighlighter_private_method__update_cache\>\`

Virtual method which can be overridden to update any local caches.

------------------------------------------------------------------------

\|void\| **clear_highlighting_cache**()
:ref:\`🔗\<class_SyntaxHighlighter_method_clear_highlighting_cache\>\`

Clears all cached syntax highlighting data.

Then calls overridable method
:ref:\`_clear_highlighting_cache()\<class_SyntaxHighlighter_private_method__clear_highlighting_cache\>\`.

------------------------------------------------------------------------

:ref:\`Dictionary\<class_Dictionary\>\`
**get_line_syntax_highlighting**(line: :ref:\`int\<class_int\>\`)
:ref:\`🔗\<class_SyntaxHighlighter_method_get_line_syntax_highlighting\>\`

Returns the syntax highlighting data for the line at index
`line`{.docutils .literal}. If the line is not cached, calls
:ref:\`_get_line_syntax_highlighting()\<class_SyntaxHighlighter_private_method__get_line_syntax_highlighting\>\`
first to calculate the data.

Each entry is a column number containing a nested
:ref:\`Dictionary\<class_Dictionary\>\`. The column number denotes the
start of a region, the region will end if another region is found, or at
the end of the line. The nested :ref:\`Dictionary\<class_Dictionary\>\`
contains the data for that region. Currently only the key
`"color"`{.docutils .literal} is supported.

**Example:** Possible return value. This means columns `0`{.docutils
.literal} to `4`{.docutils .literal} should be red, and columns
`5`{.docutils .literal} to the end of the line should be green:

``` literal-block

{
    0: {
        "color": Color(1, 0, 0)
    },
    5: {
        "color": Color(0, 1, 0)
    }
}
```

------------------------------------------------------------------------

:ref:\`TextEdit\<class_TextEdit\>\` **get_text_edit**() \|const\|
:ref:\`🔗\<class_SyntaxHighlighter_method_get_text_edit\>\`

Returns the associated :ref:\`TextEdit\<class_TextEdit\>\` node.

------------------------------------------------------------------------

\|void\| **update_cache**()
:ref:\`🔗\<class_SyntaxHighlighter_method_update_cache\>\`

Clears then updates the **SyntaxHighlighter** caches. Override
:ref:\`_update_cache()\<class_SyntaxHighlighter_private_method__update_cache\>\`
for a callback.

**Note:** This is called automatically when the associated
:ref:\`TextEdit\<class_TextEdit\>\` node, updates its own cache.
:::
::::::
:::::::
