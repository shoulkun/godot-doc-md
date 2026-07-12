:::::::: document
  ------------- ------
  github_url:   hide
  ------------- ------

::::::: {#xmlparser .section}
[]{#class-xmlparser}

# XMLParser

**Inherits:** :ref:\`RefCounted\<class_RefCounted\>\` **\<**
:ref:\`Object\<class_Object\>\`

Provides a low-level interface for creating parsers for XML files.

::: {#description .classref-introduction-group .section}
## Description

Provides a low-level interface for creating parsers for
[XML](https://en.wikipedia.org/wiki/XML){.reference .external} files.
This class can serve as base to make custom XML parsers.

To parse XML, you must open a file with the
:ref:\`open()\<class_XMLParser_method_open\>\` method or a buffer with
the :ref:\`open_buffer()\<class_XMLParser_method_open_buffer\>\` method.
Then, the :ref:\`read()\<class_XMLParser_method_read\>\` method must be
called to parse the next nodes. Most of the methods take into
consideration the currently parsed node.

Here is an example of using **XMLParser** to parse an SVG file (which is
based on XML), printing each element and its attributes as a dictionary:
:::

::: {#methods .classref-reftable-group .section}
## Methods

  ---------------------------------------------- ---------------------------------------------------------------------------------------------------------------------------------------------------
  :ref:\`int\<class_int\>\`                      :ref:\`get_attribute_count\<class_XMLParser_method_get_attribute_count\>\`() \|const\|
  :ref:\`String\<class_String\>\`                :ref:\`get_attribute_name\<class_XMLParser_method_get_attribute_name\>\`(idx: :ref:\`int\<class_int\>\`) \|const\|
  :ref:\`String\<class_String\>\`                :ref:\`get_attribute_value\<class_XMLParser_method_get_attribute_value\>\`(idx: :ref:\`int\<class_int\>\`) \|const\|
  :ref:\`int\<class_int\>\`                      :ref:\`get_current_line\<class_XMLParser_method_get_current_line\>\`() \|const\|
  :ref:\`String\<class_String\>\`                :ref:\`get_named_attribute_value\<class_XMLParser_method_get_named_attribute_value\>\`(name: :ref:\`String\<class_String\>\`) \|const\|
  :ref:\`String\<class_String\>\`                :ref:\`get_named_attribute_value_safe\<class_XMLParser_method_get_named_attribute_value_safe\>\`(name: :ref:\`String\<class_String\>\`) \|const\|
  :ref:\`String\<class_String\>\`                :ref:\`get_node_data\<class_XMLParser_method_get_node_data\>\`() \|const\|
  :ref:\`String\<class_String\>\`                :ref:\`get_node_name\<class_XMLParser_method_get_node_name\>\`() \|const\|
  :ref:\`int\<class_int\>\`                      :ref:\`get_node_offset\<class_XMLParser_method_get_node_offset\>\`() \|const\|
  :ref:\`NodeType\<enum_XMLParser_NodeType\>\`   :ref:\`get_node_type\<class_XMLParser_method_get_node_type\>\`()
  :ref:\`bool\<class_bool\>\`                    :ref:\`has_attribute\<class_XMLParser_method_has_attribute\>\`(name: :ref:\`String\<class_String\>\`) \|const\|
  :ref:\`bool\<class_bool\>\`                    :ref:\`is_empty\<class_XMLParser_method_is_empty\>\`() \|const\|
  :ref:\`Error\<enum_@GlobalScope_Error\>\`     :ref:\`open\<class_XMLParser_method_open\>\`(file: :ref:\`String\<class_String\>\`)
  :ref:\`Error\<enum_@GlobalScope_Error\>\`     :ref:\`open_buffer\<class_XMLParser_method_open_buffer\>\`(buffer: :ref:\`PackedByteArray\<class_PackedByteArray\>\`)
  :ref:\`Error\<enum_@GlobalScope_Error\>\`     :ref:\`read\<class_XMLParser_method_read\>\`()
  :ref:\`Error\<enum_@GlobalScope_Error\>\`     :ref:\`seek\<class_XMLParser_method_seek\>\`(position: :ref:\`int\<class_int\>\`)
  \|void\|                                       :ref:\`skip_section\<class_XMLParser_method_skip_section\>\`()
  ---------------------------------------------- ---------------------------------------------------------------------------------------------------------------------------------------------------
:::

------------------------------------------------------------------------

::: {#enumerations .classref-descriptions-group .section}
## Enumerations

enum **NodeType**: :ref:\`🔗\<enum_XMLParser_NodeType\>\`

:ref:\`NodeType\<enum_XMLParser_NodeType\>\` **NODE_NONE** =
`0`{.docutils .literal}

There\'s no node (no file or buffer opened).

:ref:\`NodeType\<enum_XMLParser_NodeType\>\` **NODE_ELEMENT** =
`1`{.docutils .literal}

An element node type, also known as a tag, e.g. `<title>`{.docutils
.literal}.

:ref:\`NodeType\<enum_XMLParser_NodeType\>\` **NODE_ELEMENT_END** =
`2`{.docutils .literal}

An end of element node type, e.g. `</title>`{.docutils .literal}.

:ref:\`NodeType\<enum_XMLParser_NodeType\>\` **NODE_TEXT** =
`3`{.docutils .literal}

A text node type, i.e. text that is not inside an element. This includes
whitespace.

:ref:\`NodeType\<enum_XMLParser_NodeType\>\` **NODE_COMMENT** =
`4`{.docutils .literal}

A comment node type, e.g. [`<!--A`{.docutils
.literal}](.pre)` `{.docutils .literal}[`comment-->`{.docutils
.literal}](.pre).

:ref:\`NodeType\<enum_XMLParser_NodeType\>\` **NODE_CDATA** =
`5`{.docutils .literal}

A node type for CDATA (Character Data) sections, e.g.
[`<![CDATA[CDATA`{.docutils .literal}](../classes/.pre)` `{.docutils
.literal}[`section]]>`{.docutils .literal}]{.pre}.

:ref:\`NodeType\<enum_XMLParser_NodeType\>\` **NODE_UNKNOWN** =
`6`{.docutils .literal}

An unknown node type.
:::

------------------------------------------------------------------------

::: {#method-descriptions .classref-descriptions-group .section}
## Method Descriptions

:ref:\`int\<class_int\>\` **get_attribute_count**() \|const\|
:ref:\`🔗\<class_XMLParser_method_get_attribute_count\>\`

Returns the number of attributes in the currently parsed element.

**Note:** If this method is used while the currently parsed node is not
:ref:\`NODE_ELEMENT\<class_XMLParser_constant_NODE_ELEMENT\>\` or
:ref:\`NODE_ELEMENT_END\<class_XMLParser_constant_NODE_ELEMENT_END\>\`,
this count will not be updated and will still reflect the last element.

------------------------------------------------------------------------

:ref:\`String\<class_String\>\` **get_attribute_name**(idx:
:ref:\`int\<class_int\>\`) \|const\|
:ref:\`🔗\<class_XMLParser_method_get_attribute_name\>\`

Returns the name of an attribute of the currently parsed element,
specified by the `idx`{.docutils .literal} index.

------------------------------------------------------------------------

:ref:\`String\<class_String\>\` **get_attribute_value**(idx:
:ref:\`int\<class_int\>\`) \|const\|
:ref:\`🔗\<class_XMLParser_method_get_attribute_value\>\`

Returns the value of an attribute of the currently parsed element,
specified by the `idx`{.docutils .literal} index.

------------------------------------------------------------------------

:ref:\`int\<class_int\>\` **get_current_line**() \|const\|
:ref:\`🔗\<class_XMLParser_method_get_current_line\>\`

Returns the current line in the parsed file, counting from 0.

------------------------------------------------------------------------

:ref:\`String\<class_String\>\` **get_named_attribute_value**(name:
:ref:\`String\<class_String\>\`) \|const\|
:ref:\`🔗\<class_XMLParser_method_get_named_attribute_value\>\`

Returns the value of an attribute of the currently parsed element,
specified by its `name`{.docutils .literal}. This method will raise an
error if the element has no such attribute.

------------------------------------------------------------------------

:ref:\`String\<class_String\>\` **get_named_attribute_value_safe**(name:
:ref:\`String\<class_String\>\`) \|const\|
:ref:\`🔗\<class_XMLParser_method_get_named_attribute_value_safe\>\`

Returns the value of an attribute of the currently parsed element,
specified by its `name`{.docutils .literal}. This method will return an
empty string if the element has no such attribute.

------------------------------------------------------------------------

:ref:\`String\<class_String\>\` **get_node_data**() \|const\|
:ref:\`🔗\<class_XMLParser_method_get_node_data\>\`

Returns the contents of a text node. This method will raise an error if
the current parsed node is of any other type.

------------------------------------------------------------------------

:ref:\`String\<class_String\>\` **get_node_name**() \|const\|
:ref:\`🔗\<class_XMLParser_method_get_node_name\>\`

Returns the name of a node. This method will raise an error if the
currently parsed node is a text node.

**Note:** The content of a
:ref:\`NODE_CDATA\<class_XMLParser_constant_NODE_CDATA\>\` node and the
comment string of a
:ref:\`NODE_COMMENT\<class_XMLParser_constant_NODE_COMMENT\>\` node are
also considered names.

------------------------------------------------------------------------

:ref:\`int\<class_int\>\` **get_node_offset**() \|const\|
:ref:\`🔗\<class_XMLParser_method_get_node_offset\>\`

Returns the byte offset of the currently parsed node since the beginning
of the file or buffer. This is usually equivalent to the number of
characters before the read position.

------------------------------------------------------------------------

:ref:\`NodeType\<enum_XMLParser_NodeType\>\` **get_node_type**()
:ref:\`🔗\<class_XMLParser_method_get_node_type\>\`

Returns the type of the current node. Compare with
:ref:\`NodeType\<enum_XMLParser_NodeType\>\` constants.

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **has_attribute**(name:
:ref:\`String\<class_String\>\`) \|const\|
:ref:\`🔗\<class_XMLParser_method_has_attribute\>\`

Returns `true`{.docutils .literal} if the currently parsed element has
an attribute with the `name`{.docutils .literal}.

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **is_empty**() \|const\|
:ref:\`🔗\<class_XMLParser_method_is_empty\>\`

Returns `true`{.docutils .literal} if the currently parsed element is
empty, e.g. `<element />`{.docutils .literal}.

------------------------------------------------------------------------

:ref:\`Error\<enum_@GlobalScope_Error\>\` **open**(file:
:ref:\`String\<class_String\>\`)
:ref:\`🔗\<class_XMLParser_method_open\>\`

Opens an XML `file`{.docutils .literal} for parsing. This method returns
an error code.

------------------------------------------------------------------------

:ref:\`Error\<enum_@GlobalScope_Error\>\` **open_buffer**(buffer:
:ref:\`PackedByteArray\<class_PackedByteArray\>\`)
:ref:\`🔗\<class_XMLParser_method_open_buffer\>\`

Opens an XML raw `buffer`{.docutils .literal} for parsing. This method
returns an error code.

------------------------------------------------------------------------

:ref:\`Error\<enum_@GlobalScope_Error\>\` **read**()
:ref:\`🔗\<class_XMLParser_method_read\>\`

Parses the next node in the file. This method returns an error code.

------------------------------------------------------------------------

:ref:\`Error\<enum_@GlobalScope_Error\>\` **seek**(position:
:ref:\`int\<class_int\>\`) :ref:\`🔗\<class_XMLParser_method_seek\>\`

Moves the buffer cursor to a certain offset (since the beginning) and
reads the next node there. This method returns an error code.

------------------------------------------------------------------------

\|void\| **skip_section**()
:ref:\`🔗\<class_XMLParser_method_skip_section\>\`

Skips the current section. If the currently parsed node contains more
inner nodes, they will be ignored and the cursor will go to the closing
of the current element.
:::
:::::::
::::::::
