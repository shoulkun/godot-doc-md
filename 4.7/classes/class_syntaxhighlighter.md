github_url
:   hide

# SyntaxHighlighter {#class_SyntaxHighlighter}

**Inherits:** [Resource](#class_Resource) **\<** [RefCounted](#class_RefCounted) **\<** [Object](#class_Object)

**Inherited By:** [CodeHighlighter](#class_CodeHighlighter), [EditorSyntaxHighlighter](#class_EditorSyntaxHighlighter)

Base class for syntax highlighters. Provides syntax highlighting data to a [TextEdit](#class_TextEdit).

## Description

Base class for syntax highlighters. Provides syntax highlighting data to a [TextEdit](#class_TextEdit). The associated [TextEdit](#class_TextEdit) will call into the **SyntaxHighlighter** on an as-needed basis.

\*\*Note:\*\* A **SyntaxHighlighter** instance should not be used across multiple [TextEdit](#class_TextEdit) nodes.

## Methods

------------------------------------------------------------------------

## Method Descriptions

::: {#class_SyntaxHighlighter_private_method__clear_highlighting_cache}
:::

void (No return value.) **\_clear_highlighting_cache**() virtual (This method should typically be overridden by the user to have any effect.) [🔗](#class_SyntaxHighlighter_private_method__clear_highlighting_cache)

Virtual method which can be overridden to clear any local caches.

------------------------------------------------------------------------

::: {#class_SyntaxHighlighter_private_method__get_line_syntax_highlighting}
:::

[Dictionary](#class_Dictionary) **\_get_line_syntax_highlighting**(line: [int](#class_int)) virtual (This method should typically be overridden by the user to have any effect.) const (This method has no side effects. It doesn\'t modify any of the instance\'s member variables.) [🔗](#class_SyntaxHighlighter_private_method__get_line_syntax_highlighting)

Virtual method which can be overridden to return syntax highlighting data.

See [get_line_syntax_highlighting()](#class_SyntaxHighlighter_method_get_line_syntax_highlighting) for more details.

------------------------------------------------------------------------

::: {#class_SyntaxHighlighter_private_method__update_cache}
:::

void (No return value.) **\_update_cache**() virtual (This method should typically be overridden by the user to have any effect.) [🔗](#class_SyntaxHighlighter_private_method__update_cache)

Virtual method which can be overridden to update any local caches.

------------------------------------------------------------------------

::: {#class_SyntaxHighlighter_method_clear_highlighting_cache}
:::

void (No return value.) **clear_highlighting_cache**() [🔗](#class_SyntaxHighlighter_method_clear_highlighting_cache)

Clears all cached syntax highlighting data.

Then calls overridable method [\_clear_highlighting_cache()](#class_SyntaxHighlighter_private_method__clear_highlighting_cache).

------------------------------------------------------------------------

::: {#class_SyntaxHighlighter_method_get_line_syntax_highlighting}
:::

[Dictionary](#class_Dictionary) **get_line_syntax_highlighting**(line: [int](#class_int)) [🔗](#class_SyntaxHighlighter_method_get_line_syntax_highlighting)

Returns the syntax highlighting data for the line at index `line`. If the line is not cached, calls [\_get_line_syntax_highlighting()](#class_SyntaxHighlighter_private_method__get_line_syntax_highlighting) first to calculate the data.

Each entry is a column number containing a nested [Dictionary](#class_Dictionary). The column number denotes the start of a region, the region will end if another region is found, or at the end of the line. The nested [Dictionary](#class_Dictionary) contains the data for that region. Currently only the key `"color"` is supported.

\*\*Example:\*\* Possible return value. This means columns `0` to `4` should be red, and columns `5` to the end of the line should be green:

    {
        0: {
            "color": Color(1, 0, 0)
        },
        5: {
            "color": Color(0, 1, 0)
        }
    }

------------------------------------------------------------------------

::: {#class_SyntaxHighlighter_method_get_text_edit}
:::

[TextEdit](#class_TextEdit) **get_text_edit**() const (This method has no side effects. It doesn\'t modify any of the instance\'s member variables.) [🔗](#class_SyntaxHighlighter_method_get_text_edit)

Returns the associated [TextEdit](#class_TextEdit) node.

------------------------------------------------------------------------

::: {#class_SyntaxHighlighter_method_update_cache}
:::

void (No return value.) **update_cache**() [🔗](#class_SyntaxHighlighter_method_update_cache)

Clears then updates the **SyntaxHighlighter** caches. Override [\_update_cache()](#class_SyntaxHighlighter_private_method__update_cache) for a callback.

\*\*Note:\*\* This is called automatically when the associated [TextEdit](#class_TextEdit) node, updates its own cache.
