::::::::::::::::::::::::::::::::::::::::: {#bbcode-in-richtextlabel .document}
[]{#doc-bbcode-in-richtextlabel}

# BBCode in RichTextLabel {#bbcode-in-richtextlabel .title}

::: {#introduction .section}
# Introduction

:ref:\`class_Label\` nodes are great for displaying basic text, but they
have limitations. If you want to change the color of the text, or its
alignment, you can only do that to the entire label. You can\'t make a
part of the text have another color, or have a part of the text
centered. To get around these limitations, you would use a
:ref:\`class_RichTextLabel\`.

:ref:\`class_RichTextLabel\` allows for complex formatting of text using
a markup syntax or the built-in API. It uses BBCodes for the markup
syntax, a system of tags that designate formatting rules for a part of
the text. You may be familiar with them if you ever used forums (also
known as bulletin boards, hence the \"BB\" in \"BBCode\").

Unlike Label, RichTextLabel also comes with its own vertical scrollbar.
This scrollbar is automatically displayed if the text does not fit
within the control\'s size. The scrollbar can be disabled by unchecking
the **Scroll Active** property in the RichTextLabel inspector.

Note that the BBCode tags can also be used to some extent for other use
cases:

- BBCode can be used to :ref:\`format comments in the XML source of the
  class reference \<doc_class_reference_bbcode\>\`.
- BBCode can be used in :ref:\`GDScript documentation comments
  \<doc_gdscript_documentation_comments_bbcode_and_class_reference\>\`.
- BBCode can be used when :ref:\`printing rich text to the Output bottom
  panel \<doc_output_panel_printing_rich_text\>\`.
:::

:::: {#using-bbcode .section}
# Using BBCode

By default, :ref:\`class_RichTextLabel\` functions like a normal
:ref:\`class_Label\`. It has the :ref:\`property_text
\<class_RichTextLabel_property_text\>\` property, which you can edit to
have uniformly formatted text. To be able to use BBCode for rich text
formatting, you need to turn on the BBCode mode by setting
:ref:\`bbcode_enabled \<class_RichTextLabel_property_bbcode_enabled\>\`.
After that, you can edit the :ref:\`text
\<class_RichTextLabel_property_text\>\` property using available tags.
Both properties are located at the top of the inspector after selecting
a RichTextLabel node.

![](../tutorials/img/bbcode_in_richtextlabel_inspector.webp)

For example, `BBCode `{.docutils
.literal}[`[color=green]test[/color]`{.docutils .literal}]{.pre} would
render the word \"test\" with a green color.

![](../tutorials/img/bbcode_in_richtextlabel_basic_example.webp)

Most BBCodes consist of 3 parts: the opening tag, the content and the
closing tag. The opening tag delimits the start of the formatted part,
and can also carry some configuration options. Some opening tags, like
the `color`{.docutils .literal} one shown above, also require a value to
work. Other opening tags may accept multiple options (separated by
spaces within the opening tag). The closing tag delimits the end of the
formatted part. In some cases, both the closing tag and the content can
be omitted.

Unlike BBCode in HTML, leading/trailing whitespace is not removed by a
RichTextLabel upon display. Duplicate spaces are also displayed as-is in
the final output. This means that when displaying a code block in a
RichTextLabel, you don\'t need to use a preformatted text tag.

``` {.code .none .literal-block}

[tag]content[/tag]
[tag=value]content[/tag]
[tag option1=value1 option2=value2]content[/tag]
[tag][/tag]
[tag]
```

::: {.admonition .note}
Note

RichTextLabel doesn\'t support entangled BBCode tags. For example,
instead of using:

``` literal-block

[b]bold[i]bold italic[/b]italic[/i]
```

Use:

``` {.last .literal-block}

[b]bold[i]bold italic[/i][/b][i]italic[/i]
```
:::
::::

:::: {#handling-user-input-safely .section}
[]{#doc-bbcode-in-richtextlabel-handling-user-input-safely}

# Handling user input safely

In a scenario where users may freely input text (such as chat in a
multiplayer game), you should make sure users cannot use arbitrary
BBCode tags that will be parsed by RichTextLabel. This is to avoid
inappropriate use of formatting, which can be problematic if
`[url]`{.docutils .literal} tags are handled by your RichTextLabel (as
players may be able to create clickable links to phishing sites or
similar).

Using RichTextLabel\'s `[lb]`{.docutils .literal} and/or
`[rb]`{.docutils .literal} tags, we can replace the opening and/or
closing brackets of any BBCode tag in a message with those escaped tags.
This prevents users from using BBCode that will be parsed as tags
-- instead, the BBCode will be displayed as text.

::: {.figure .align-center}
![Example of unescaped user input resulting in BBCode injection (2nd
line) and escaped user input (3rd
line)](../tutorials/img/bbcode_in_richtextlabel_escaping_user_input.webp)

Example of unescaped user input resulting in BBCode injection (2nd line)
and escaped user input (3rd line)
:::

The above image was created using the following script:

``` literal-block

extends RichTextLabel

func _ready():
    append_chat_line("Player 1", "Hello world!")
    append_chat_line("Player 2", "Hello [color=red]BBCode injection[/color] (no escaping)!")
    append_chat_line_escaped("Player 2", "Hello [color=red]BBCode injection[/color] (with escaping)!")


# Returns escaped BBCode that won't be parsed by RichTextLabel as tags.
func escape_bbcode(bbcode_text):
    # We only need to replace opening brackets to prevent tags from being parsed.
    return bbcode_text.replace("[", "[lb]")


# Appends the user's message as-is, without escaping. This is dangerous!
func append_chat_line(username, message):
    append_text("%s: [color=green]%s[/color]\n" % [username, message])


# Appends the user's message with escaping.
# Remember to escape both the player name and message contents.
func append_chat_line_escaped(username, message):
    append_text("%s: [color=green]%s[/color]\n" % [escape_bbcode(username), escape_bbcode(message)])
```
::::

:::: {#stripping-bbcode-tags .section}
# Stripping BBCode tags

For certain use cases, it can be desired to remove BBCode tags from the
string. This is useful when displaying the RichTextLabel\'s text in
another Control that does not support BBCode (such as a tooltip):

``` {.code .literal-block}

extends RichTextLabel

func _ready():
    var regex = RegEx.new()
    regex.compile("\\[.*?\\]")
    var text_without_tags = regex.sub(text, "", true)
    # `text_without_tags` contains the text with all BBCode tags removed.
```

::: {.admonition .note}
Note

Removing BBCode tags entirely isn\'t advised for user input, as it can
modify the displayed text without users understanding why part of their
message was removed. :ref:\`Escaping user input
\<doc_bbcode_in_richtextlabel_handling_user_input_safely\>\` should be
preferred instead.
:::
::::

::: {#performance .section}
# Performance

In most cases, you can use BBCode directly as-is since text formatting
is rarely a heavy task. However, with particularly large RichTextLabels
(such as console logs spanning thousands of lines), you may encounter
stuttering during gameplay when the RichTextLabel\'s text is updated.

There are several ways to alleviate this:

- Use the `append_text()`{.docutils .literal} function instead of
  appending to the `text`{.docutils .literal} property. This function
  will only parse BBCode for the added text, rather than parsing BBCode
  from the entire `text`{.docutils .literal} property.
- Use [`push_[tag]()`{.docutils .literal}]{.pre} and `pop()`{.docutils
  .literal} functions to add tags to RichTextLabel instead of using
  BBCode.
- Enable the **Threading \> Threaded** property in RichTextLabel. This
  won\'t speed up processing, but it will prevent the main thread from
  blocking, which avoids stuttering during gameplay. Only enable
  threading if it\'s actually needed in your project, as threading has
  some overhead.
:::

:::: {#using-push-tag-and-pop-functions-instead-of-bbcode .section}
[]{#doc-bbcode-in-richtextlabel-use-functions}

# Using push_\[tag\]() and pop() functions instead of BBCode

If you don\'t want to use BBCode for performance reasons, you can use
functions provided by RichTextLabel to create formatting tags without
writing BBCode in the text.

Every BBCode tag (including effects) has a [`push_[tag]()`{.docutils
.literal}]{.pre} function (where `[tag]`{.docutils .literal} is the
tag\'s name). There are also a few convenience functions available, such
as `push_bold_italics()`{.docutils .literal} that combines both
`push_bold()`{.docutils .literal} and `push_italics()`{.docutils
.literal} into a single tag. See the :ref:\`RichTextLabel class
reference \<class_RichTextLabel\>\` for a complete list of
[`push_[tag]()`{.docutils .literal}]{.pre} functions.

The `pop()`{.docutils .literal} function is used to end *any* tag. Since
BBCode is a tag *stack*, using `pop()`{.docutils .literal} will close
the most recently started tags first.

The following script will result in the same visual output as using
`BBCode [color=green]test `{.docutils
.literal}[`[i]example[/i][/color]`{.docutils .literal}]{.pre}:

``` literal-block

extends RichTextLabel

func _ready():
    append_text("BBCode ")  # Trailing space separates words from each other.
    push_color(Color.GREEN)
    append_text("test ")  # Trailing space separates words from each other.
    push_italics()
    append_text("example")
    pop()  # Ends the tag opened by `push_italics()`.
    pop()  # Ends the tag opened by `push_color()`.
```

::: {.admonition .warning}
Warning

Do **not** set the `text`{.docutils .literal} property directly when
using formatting functions. Appending to the `text`{.docutils .literal}
property will erase all modifications made to the RichTextLabel using
the `append_text()`{.docutils .literal}, [`push_[tag]()`{.docutils
.literal}]{.pre} and `pop()`{.docutils .literal} functions.
:::
::::

:::::::::::::::: {#reference .section}
# Reference

+--------------------------------------------------------------------+------------------------------------------------------------------------------+
| Tag                                                                | Example                                                                      |
+--------------------------------------------------------------------+------------------------------------------------------------------------------+
| ::::: {.first .last .line-block}                                   | [`[b](text)[/b]`{.docutils .literal}]{.pre}                                  |
| ::: line                                                           |                                                                              |
| **b**                                                              |                                                                              |
| :::                                                                |                                                                              |
|                                                                    |                                                                              |
| ::: line                                                           |                                                                              |
| Makes `{text}`{.docutils .literal} use the bold (or bold italics)  |                                                                              |
| font of `RichTextLabel`{.docutils .literal}.                       |                                                                              |
| :::                                                                |                                                                              |
| :::::                                                              |                                                                              |
+--------------------------------------------------------------------+------------------------------------------------------------------------------+
| ::::: {.first .last .line-block}                                   | [`[i](text)[/i]`{.docutils .literal}]{.pre}                                  |
| ::: line                                                           |                                                                              |
| **i**                                                              |                                                                              |
| :::                                                                |                                                                              |
|                                                                    |                                                                              |
| ::: line                                                           |                                                                              |
| Makes `{text}`{.docutils .literal} use the italics (or bold        |                                                                              |
| italics) font of `RichTextLabel`{.docutils .literal}.              |                                                                              |
| :::                                                                |                                                                              |
| :::::                                                              |                                                                              |
+--------------------------------------------------------------------+------------------------------------------------------------------------------+
| ::::: {.first .last .line-block}                                   | [`[u](text)[/u]`{.docutils .literal}]{.pre} `[u `{.docutils                  |
| ::: line                                                           | .literal}[`color={color}](text)[/u]`{.docutils .literal}]{.pre}              |
| **u**                                                              |                                                                              |
| :::                                                                |                                                                              |
|                                                                    |                                                                              |
| ::: line                                                           |                                                                              |
| Makes `{text}`{.docutils .literal} underlined.                     |                                                                              |
| :::                                                                |                                                                              |
| :::::                                                              |                                                                              |
+--------------------------------------------------------------------+------------------------------------------------------------------------------+
| ::::: {.first .last .line-block}                                   | [`[s](text)[/s]`{.docutils .literal}]{.pre} `[s `{.docutils                  |
| ::: line                                                           | .literal}[`color={color}](text)[/s]`{.docutils .literal}]{.pre}              |
| **s**                                                              |                                                                              |
| :::                                                                |                                                                              |
|                                                                    |                                                                              |
| ::: line                                                           |                                                                              |
| Makes `{text}`{.docutils .literal} strikethrough.                  |                                                                              |
| :::                                                                |                                                                              |
| :::::                                                              |                                                                              |
+--------------------------------------------------------------------+------------------------------------------------------------------------------+
| ::::: {.first .last .line-block}                                   | [`[code](text)[/code]`{.docutils .literal}]{.pre}                            |
| ::: line                                                           |                                                                              |
| **code**                                                           |                                                                              |
| :::                                                                |                                                                              |
|                                                                    |                                                                              |
| ::: line                                                           |                                                                              |
| Makes `{text}`{.docutils .literal} use the mono font of            |                                                                              |
| `RichTextLabel`{.docutils .literal}.                               |                                                                              |
| :::                                                                |                                                                              |
| :::::                                                              |                                                                              |
+--------------------------------------------------------------------+------------------------------------------------------------------------------+
| ::::: {.first .last .line-block}                                   | [`[char={codepoint}]`{.docutils .literal}]{.pre}                             |
| ::: line                                                           |                                                                              |
| **char**                                                           |                                                                              |
| :::                                                                |                                                                              |
|                                                                    |                                                                              |
| ::: line                                                           |                                                                              |
| Adds Unicode character with hexadecimal UTF-32                     |                                                                              |
| `{codepoint}`{.docutils .literal}.                                 |                                                                              |
| :::                                                                |                                                                              |
| :::::                                                              |                                                                              |
+--------------------------------------------------------------------+------------------------------------------------------------------------------+
| ::::: {.first .last .line-block}                                   | ::::: {.first .last .line-block}                                             |
| ::: line                                                           | ::: line                                                                     |
| **p**                                                              | [`[p](text)[/p]`{.docutils .literal}]{.pre}                                  |
| :::                                                                | :::                                                                          |
|                                                                    |                                                                              |
| ::: line                                                           | ::: line                                                                     |
| Adds new paragraph with `{text}`{.docutils .literal}. Supports     | `[p `{.docutils .literal}[`{options}](text)[/p]`{.docutils .literal}]{.pre}  |
| configuration options, see                                         | :::                                                                          |
| :ref:\`doc_bbcode_in_richtextlabel_paragraph_options\`.            | :::::                                                                        |
| :::                                                                |                                                                              |
| :::::                                                              |                                                                              |
+--------------------------------------------------------------------+------------------------------------------------------------------------------+
| ::::: {.first .last .line-block}                                   | `[br]`{.docutils .literal}                                                   |
| ::: line                                                           |                                                                              |
| **br**                                                             |                                                                              |
| :::                                                                |                                                                              |
|                                                                    |                                                                              |
| ::: line                                                           |                                                                              |
| Adds line break in a text, without adding a new paragraph. If used |                                                                              |
| within a list, this won\'t create a new list item, but will add a  |                                                                              |
| line break within the current item instead.                        |                                                                              |
| :::                                                                |                                                                              |
| :::::                                                              |                                                                              |
+--------------------------------------------------------------------+------------------------------------------------------------------------------+
| ::::: {.first .last .line-block}                                   | ::::: {.first .last .line-block}                                             |
| ::: line                                                           | ::: line                                                                     |
| **hr**                                                             | `[hr]`{.docutils .literal}                                                   |
| :::                                                                | :::                                                                          |
|                                                                    |                                                                              |
| ::: line                                                           | ::: line                                                                     |
| Adds new a horizontal rule to separate content. Supports           | `[hr {options}]`{.docutils .literal}                                         |
| configuration options, see                                         | :::                                                                          |
| :ref:\`doc_bbcode_in_richtextlabel_hr_options\`.                   | :::::                                                                        |
| :::                                                                |                                                                              |
| :::::                                                              |                                                                              |
+--------------------------------------------------------------------+------------------------------------------------------------------------------+
| :::::: {.first .last .line-block}                                  | [`[center](text)[/center]`{.docutils .literal}]{.pre}                        |
| ::: line                                                           |                                                                              |
| **center**                                                         |                                                                              |
| :::                                                                |                                                                              |
|                                                                    |                                                                              |
| ::: line                                                           |                                                                              |
| Makes `{text}`{.docutils .literal} horizontally centered.          |                                                                              |
| :::                                                                |                                                                              |
|                                                                    |                                                                              |
| ::: line                                                           |                                                                              |
| Same as `[p align=center]`{.docutils .literal}.                    |                                                                              |
| :::                                                                |                                                                              |
| ::::::                                                             |                                                                              |
+--------------------------------------------------------------------+------------------------------------------------------------------------------+
| :::::: {.first .last .line-block}                                  | [`[left](text)[/left]`{.docutils .literal}]{.pre}                            |
| ::: line                                                           |                                                                              |
| **left**                                                           |                                                                              |
| :::                                                                |                                                                              |
|                                                                    |                                                                              |
| ::: line                                                           |                                                                              |
| Makes `{text}`{.docutils .literal} horizontally left-aligned.      |                                                                              |
| :::                                                                |                                                                              |
|                                                                    |                                                                              |
| ::: line                                                           |                                                                              |
| Same as `[p align=left]`{.docutils .literal}.                      |                                                                              |
| :::                                                                |                                                                              |
| ::::::                                                             |                                                                              |
+--------------------------------------------------------------------+------------------------------------------------------------------------------+
| :::::: {.first .last .line-block}                                  | [`[right](text)[/right]`{.docutils .literal}]{.pre}                          |
| ::: line                                                           |                                                                              |
| **right**                                                          |                                                                              |
| :::                                                                |                                                                              |
|                                                                    |                                                                              |
| ::: line                                                           |                                                                              |
| Makes `{text}`{.docutils .literal} horizontally right-aligned.     |                                                                              |
| :::                                                                |                                                                              |
|                                                                    |                                                                              |
| ::: line                                                           |                                                                              |
| Same as `[p align=right]`{.docutils .literal}.                     |                                                                              |
| :::                                                                |                                                                              |
| ::::::                                                             |                                                                              |
+--------------------------------------------------------------------+------------------------------------------------------------------------------+
| :::::: {.first .last .line-block}                                  | [`[fill](text)[/fill]`{.docutils .literal}]{.pre}                            |
| ::: line                                                           |                                                                              |
| **fill**                                                           |                                                                              |
| :::                                                                |                                                                              |
|                                                                    |                                                                              |
| ::: line                                                           |                                                                              |
| Makes `{text}`{.docutils .literal} fill the full width of          |                                                                              |
| `RichTextLabel`{.docutils .literal}.                               |                                                                              |
| :::                                                                |                                                                              |
|                                                                    |                                                                              |
| ::: line                                                           |                                                                              |
| Same as `[p align=fill]`{.docutils .literal}.                      |                                                                              |
| :::                                                                |                                                                              |
| ::::::                                                             |                                                                              |
+--------------------------------------------------------------------+------------------------------------------------------------------------------+
| ::::: {.first .last .line-block}                                   | [`[indent](text)[/indent]`{.docutils .literal}]{.pre}                        |
| ::: line                                                           |                                                                              |
| **indent**                                                         |                                                                              |
| :::                                                                |                                                                              |
|                                                                    |                                                                              |
| ::: line                                                           |                                                                              |
| Indents `{text}`{.docutils .literal} once. The indentation width   |                                                                              |
| is the same as with `[ul]`{.docutils .literal} or `[ol]`{.docutils |                                                                              |
| .literal}, but without a bullet point.                             |                                                                              |
| :::                                                                |                                                                              |
| :::::                                                              |                                                                              |
+--------------------------------------------------------------------+------------------------------------------------------------------------------+
| :::::: {.first .last .line-block}                                  | :::::: {.first .last .line-block}                                            |
| ::: line                                                           | ::: line                                                                     |
| **url**                                                            | [`[url](link)[/url]`{.docutils .literal}]{.pre}                              |
| :::                                                                | :::                                                                          |
|                                                                    |                                                                              |
| ::: line                                                           | ::: line                                                                     |
| Creates a hyperlink (underlined and clickable text). Can contain   | [`[url={link}](text)[/url]`{.docutils .literal}]{.pre}                       |
| optional `{text}`{.docutils .literal} or display                   | :::                                                                          |
| `{link}`{.docutils .literal} as is. Supports configuration         |                                                                              |
| options, see :ref:\`doc_bbcode_in_richtextlabel_url_options\`.     | ::: line                                                                     |
| :::                                                                | `[url `{.docutils .literal}[`{options}](text)[/url]`{.docutils               |
|                                                                    | .literal}]{.pre}                                                             |
| ::: line                                                           | :::                                                                          |
| **Must be handled with the \"meta_clicked\" signal to have an      | ::::::                                                                       |
| effect,** see                                                      |                                                                              |
| :ref:\`doc_bbcode_in_richtextlabel_handling_url_tag_clicks\`.      |                                                                              |
| :::                                                                |                                                                              |
| ::::::                                                             |                                                                              |
+--------------------------------------------------------------------+------------------------------------------------------------------------------+
| ::::: {.first .last .line-block}                                   | :::: {.first .last .line-block}                                              |
| ::: line                                                           | ::: line                                                                     |
| **hint**                                                           | [`[hint="{tooltip`{.docutils .literal}](.pre)` text displayed on `{.docutils |
| :::                                                                | .literal}[`hover}"](text)[/hint]`{.docutils .literal}]{.pre}                 |
|                                                                    | :::                                                                          |
| ::: line                                                           | ::::                                                                         |
| Creates a tooltip hint that is displayed when hovering the text    |                                                                              |
| with the mouse. While not required, it\'s recommended to put       |                                                                              |
| tooltip text between double or single quotes. Note that it is not  |                                                                              |
| possible to escape quotes using `\"`{.docutils .literal} or        |                                                                              |
| `\'`{.docutils .literal}. To use single quotes for apostrophes in  |                                                                              |
| the hint string, you must use double quotes to surround the        |                                                                              |
| string.                                                            |                                                                              |
| :::                                                                |                                                                              |
| :::::                                                              |                                                                              |
+--------------------------------------------------------------------+------------------------------------------------------------------------------+
| :::::::::: {.first .last .line-block}                              | :::::::: {.first .last .line-block}                                          |
| ::: line                                                           | ::: line                                                                     |
| **img**                                                            | [`[img](path)[/img]`{.docutils .literal}]{.pre}                              |
| :::                                                                | :::                                                                          |
|                                                                    |                                                                              |
| ::: line                                                           | ::: line                                                                     |
| Inserts an image from the `{path}`{.docutils .literal} (can be any | [`[img={width}](path)[/img]`{.docutils .literal}]{.pre}                      |
| valid :ref:\`class_Texture2D\` resource).                          | :::                                                                          |
| :::                                                                |                                                                              |
|                                                                    | ::: line                                                                     |
| ::: line                                                           | [`[img={width}x{height}](path)[/img]`{.docutils .literal}]{.pre}             |
| If `{width}`{.docutils .literal} is provided, the image will try   | :::                                                                          |
| to fit that width maintaining the aspect ratio.                    |                                                                              |
| :::                                                                | ::: line                                                                     |
|                                                                    | [`[img={valign}](path)[/img]`{.docutils .literal}]{.pre}                     |
| ::: line                                                           | :::                                                                          |
| If both `{width}`{.docutils .literal} and `{height}`{.docutils     |                                                                              |
| .literal} are provided, the image will be scaled to that size.     | ::: line                                                                     |
| :::                                                                | `[img `{.docutils .literal}[`{options}](path)[/img]`{.docutils               |
|                                                                    | .literal}]{.pre}                                                             |
| ::: line                                                           | :::                                                                          |
| Add `%`{.docutils .literal} to the end of `{width}`{.docutils      | ::::::::                                                                     |
| .literal} or `{height}`{.docutils .literal} value to specify it as |                                                                              |
| percentages of the control width instead of pixels.                |                                                                              |
| :::                                                                |                                                                              |
|                                                                    |                                                                              |
| ::: line                                                           |                                                                              |
| If `{valign}`{.docutils .literal} configuration is provided, the   |                                                                              |
| image will try to align to the surrounding text, see               |                                                                              |
| :ref:\`doc_bbcode_in_richtextlabel_image_and_table_alignment\`.    |                                                                              |
| :::                                                                |                                                                              |
|                                                                    |                                                                              |
| ::: line                                                           |                                                                              |
| Supports configuration options, see                                |                                                                              |
| :ref:\`doc_bbcode_in_richtextlabel_image_options\`.                |                                                                              |
| :::                                                                |                                                                              |
| ::::::::::                                                         |                                                                              |
+--------------------------------------------------------------------+------------------------------------------------------------------------------+
| :::::: {.first .last .line-block}                                  | ::::: {.first .last .line-block}                                             |
| ::: line                                                           | ::: line                                                                     |
| **font**                                                           | [`[font={path}](text)[/font]`{.docutils .literal}]{.pre}                     |
| :::                                                                | :::                                                                          |
|                                                                    |                                                                              |
| ::: line                                                           | ::: line                                                                     |
| Makes `{text}`{.docutils .literal} use a font resource from the    | `[font `{.docutils .literal}[`{options}](text)[/font]`{.docutils             |
| `{path}`{.docutils .literal}.                                      | .literal}]{.pre}                                                             |
| :::                                                                | :::                                                                          |
|                                                                    | :::::                                                                        |
| ::: line                                                           |                                                                              |
| Supports configuration options, see                                |                                                                              |
| :ref:\`doc_bbcode_in_richtextlabel_font_options\`.                 |                                                                              |
| :::                                                                |                                                                              |
| ::::::                                                             |                                                                              |
+--------------------------------------------------------------------+------------------------------------------------------------------------------+
| ::::: {.first .last .line-block}                                   | [`[font_size={size}](text)[/font_size]`{.docutils .literal}]{.pre}           |
| ::: line                                                           |                                                                              |
| **font_size**                                                      |                                                                              |
| :::                                                                |                                                                              |
|                                                                    |                                                                              |
| ::: line                                                           |                                                                              |
| Use custom font size for `{text}`{.docutils .literal}.             |                                                                              |
| :::                                                                |                                                                              |
| :::::                                                              |                                                                              |
+--------------------------------------------------------------------+------------------------------------------------------------------------------+
| :::::: {.first .last .line-block}                                  | `[dropcap `{.docutils .literal}[`font={font}`{.docutils                      |
| ::: line                                                           | .literal}](.pre)` `{.docutils .literal}[`font_size={size}`{.docutils         |
| **dropcap**                                                        | .literal}](.pre)` `{.docutils .literal}[`color={color}`{.docutils            |
| :::                                                                | .literal}](.pre)` `{.docutils .literal}[`outline_size={size}`{.docutils      |
|                                                                    | .literal}](.pre)` `{.docutils .literal}[`outline_color={color}`{.docutils    |
| ::: line                                                           | .literal}](.pre)` `{.docutils                                                |
| Use a different font size and color for `{text}`{.docutils         | .literal}[`margins={left},{top},{right},{bottom}](text)[/dropcap]`{.docutils |
| .literal}, while making the tag\'s contents span multiple lines if | .literal}]{.pre}                                                             |
| it\'s large enough.                                                |                                                                              |
| :::                                                                |                                                                              |
|                                                                    |                                                                              |
| ::: line                                                           |                                                                              |
| A [drop                                                            |                                                                              |
| cap](https://www.computerhope.com/jargon/d/dropcap.htm){.reference |                                                                              |
| .external} is typically one uppercase character, but               |                                                                              |
| `[dropcap]`{.docutils .literal} supports containing multiple       |                                                                              |
| characters. `margins`{.docutils .literal} values are               |                                                                              |
| comma-separated and can be positive, zero or negative. Values must |                                                                              |
| **not** be separated by spaces; otherwise, the values won\'t be    |                                                                              |
| parsed correctly. Negative top and bottom margins are particularly |                                                                              |
| useful to allow the rest of the paragraph to display below the     |                                                                              |
| dropcap.                                                           |                                                                              |
| :::                                                                |                                                                              |
| ::::::                                                             |                                                                              |
+--------------------------------------------------------------------+------------------------------------------------------------------------------+
| ::::: {.first .last .line-block}                                   | :::::: {.first .last .line-block}                                            |
| ::: line                                                           | ::: line                                                                     |
| **opentype_features**                                              | [`[opentype_features={list}]`{.docutils .literal}]{.pre}                     |
| :::                                                                | :::                                                                          |
|                                                                    |                                                                              |
| ::: line                                                           | ::: line                                                                     |
| Enables custom OpenType font features for `{text}`{.docutils       | `{text}`{.docutils .literal}                                                 |
| .literal}. Features must be provided as a comma-separated          | :::                                                                          |
| `{list}`{.docutils .literal}. Values must **not** be separated by  |                                                                              |
| spaces; otherwise, the list won\'t be parsed correctly.            | ::: line                                                                     |
| :::                                                                | `[/opentype_features]`{.docutils .literal}                                   |
| :::::                                                              | :::                                                                          |
|                                                                    | ::::::                                                                       |
+--------------------------------------------------------------------+------------------------------------------------------------------------------+
| ::::: {.first .last .line-block}                                   | [`[lang={code}](text)[/lang]`{.docutils .literal}]{.pre}                     |
| ::: line                                                           |                                                                              |
| **lang**                                                           |                                                                              |
| :::                                                                |                                                                              |
|                                                                    |                                                                              |
| ::: line                                                           |                                                                              |
| Overrides the language for `{text}`{.docutils .literal} that is    |                                                                              |
| set by the **BiDi \> Language** property in                        |                                                                              |
| :ref:\`class_RichTextLabel\`. `{code}`{.docutils .literal} must be |                                                                              |
| an ISO :ref:\`language code \<doc_locales\>\`. This can be used to |                                                                              |
| enforce the use of a specific script for a language without        |                                                                              |
| starting a new paragraph. Some font files may contain              |                                                                              |
| script-specific substitutes, in which case they will be used.      |                                                                              |
| :::                                                                |                                                                              |
| :::::                                                              |                                                                              |
+--------------------------------------------------------------------+------------------------------------------------------------------------------+
| ::::: {.first .last .line-block}                                   | [`[color={code/name}](text)[/color]`{.docutils .literal}]{.pre}              |
| ::: line                                                           |                                                                              |
| **color**                                                          |                                                                              |
| :::                                                                |                                                                              |
|                                                                    |                                                                              |
| ::: line                                                           |                                                                              |
| Changes the color of `{text}`{.docutils .literal}. Color must be   |                                                                              |
| provided by a common name (see                                     |                                                                              |
| :ref:\`doc_bbcode_in_richtextlabel_named_colors\`) or using the    |                                                                              |
| HEX format (e.g. `#ff00ff`{.docutils .literal}, see                |                                                                              |
| :ref:\`doc_bbcode_in_richtextlabel_hex_colors\`).                  |                                                                              |
| :::                                                                |                                                                              |
| :::::                                                              |                                                                              |
+--------------------------------------------------------------------+------------------------------------------------------------------------------+
| ::::: {.first .last .line-block}                                   | [`[bgcolor={code/name}](text)[/bgcolor]`{.docutils .literal}]{.pre}          |
| ::: line                                                           |                                                                              |
| **bgcolor**                                                        |                                                                              |
| :::                                                                |                                                                              |
|                                                                    |                                                                              |
| ::: line                                                           |                                                                              |
| Draws the color behind `{text}`{.docutils .literal}. This can be   |                                                                              |
| used to highlight text. Accepts same values as the                 |                                                                              |
| `color`{.docutils .literal} tag. By default, there is a slight     |                                                                              |
| padding which is controlled by the                                 |                                                                              |
| `text_highlight_h_padding`{.docutils .literal} and                 |                                                                              |
| `text_highlight_v_padding`{.docutils .literal} theme items in the  |                                                                              |
| RichTextLabel node. Set padding to `0`{.docutils .literal} to      |                                                                              |
| avoid potential overlapping issues when there are background       |                                                                              |
| colors on neighboring lines/columns.                               |                                                                              |
| :::                                                                |                                                                              |
| :::::                                                              |                                                                              |
+--------------------------------------------------------------------+------------------------------------------------------------------------------+
| ::::: {.first .last .line-block}                                   | [`[fgcolor={code/name}](text)[/fgcolor]`{.docutils .literal}]{.pre}          |
| ::: line                                                           |                                                                              |
| **fgcolor**                                                        |                                                                              |
| :::                                                                |                                                                              |
|                                                                    |                                                                              |
| ::: line                                                           |                                                                              |
| Draws the color in front of `{text}`{.docutils .literal}. This can |                                                                              |
| be used to \"redact\" text by using an opaque foreground color.    |                                                                              |
| Accepts same values as the `color`{.docutils .literal} tag. By     |                                                                              |
| default, there is a slight padding which is controlled by the      |                                                                              |
| `text_highlight_h_padding`{.docutils .literal} and                 |                                                                              |
| `text_highlight_v_padding`{.docutils .literal} theme items in the  |                                                                              |
| RichTextLabel node. Set padding to `0`{.docutils .literal} to      |                                                                              |
| avoid potential overlapping issues when there are foreground       |                                                                              |
| colors on neighboring lines/columns.                               |                                                                              |
| :::                                                                |                                                                              |
| :::::                                                              |                                                                              |
+--------------------------------------------------------------------+------------------------------------------------------------------------------+
| ::::: {.first .last .line-block}                                   | :::::: {.first .last .line-block}                                            |
| ::: line                                                           | ::: line                                                                     |
| **outline_size**                                                   | [`[outline_size={size}]`{.docutils .literal}]{.pre}                          |
| :::                                                                | :::                                                                          |
|                                                                    |                                                                              |
| ::: line                                                           | ::: line                                                                     |
| Use custom font outline size for `{text}`{.docutils .literal}.     | `{text}`{.docutils .literal}                                                 |
| :::                                                                | :::                                                                          |
| :::::                                                              |                                                                              |
|                                                                    | ::: line                                                                     |
|                                                                    | `[/outline_size]`{.docutils .literal}                                        |
|                                                                    | :::                                                                          |
|                                                                    | ::::::                                                                       |
+--------------------------------------------------------------------+------------------------------------------------------------------------------+
| ::::: {.first .last .line-block}                                   | :::::: {.first .last .line-block}                                            |
| ::: line                                                           | ::: line                                                                     |
| **outline_color**                                                  | [`[outline_color={code/name}]`{.docutils .literal}]{.pre}                    |
| :::                                                                | :::                                                                          |
|                                                                    |                                                                              |
| ::: line                                                           | ::: line                                                                     |
| Use custom outline color for `{text}`{.docutils .literal}. Accepts | `{text}`{.docutils .literal}                                                 |
| same values as the `color`{.docutils .literal} tag.                | :::                                                                          |
| :::                                                                |                                                                              |
| :::::                                                              | ::: line                                                                     |
|                                                                    | `[/outline_color]`{.docutils .literal}                                       |
|                                                                    | :::                                                                          |
|                                                                    | ::::::                                                                       |
+--------------------------------------------------------------------+------------------------------------------------------------------------------+
| :::::::: {.first .last .line-block}                                | ::::::: {.first .last .line-block}                                           |
| ::: line                                                           | ::: line                                                                     |
| **table**                                                          | [`[table={number}](cells)[/table]`{.docutils .literal}]{.pre}                |
| :::                                                                | :::                                                                          |
|                                                                    |                                                                              |
| ::: line                                                           | ::: line                                                                     |
| Creates a table with the `{number}`{.docutils .literal} of         | [`[table={number},{valign}](cells)[/table]`{.docutils .literal}]{.pre}       |
| columns. Use the `cell`{.docutils .literal} tag to define table    | :::                                                                          |
| cells.                                                             |                                                                              |
| :::                                                                | ::: line                                                                     |
|                                                                    | [`[table={number},{valign},{alignment_row}](cells)[/table]`{.docutils        |
| ::: line                                                           | .literal}]{.pre}                                                             |
| If `{valign}`{.docutils .literal} configuration is provided, the   | :::                                                                          |
| table will try to align to the surrounding text, see               |                                                                              |
| :ref:\`doc_bbcode_in_richtextlabel_image_and_table_alignment\`.    | ::: line                                                                     |
| :::                                                                | [`[table={number},{valign},{alignment_row}`{.docutils                        |
|                                                                    | .literal}](.pre)` `{.docutils                                                |
| ::: line                                                           | .literal}[`name={name}](cells)[/table]`{.docutils .literal}]{.pre}           |
| If baseline alignment is used, the table is aligned to the         | :::                                                                          |
| baseline of the row with index `{alignment_row}`{.docutils         | :::::::                                                                      |
| .literal} (zero-based).                                            |                                                                              |
| :::                                                                |                                                                              |
|                                                                    |                                                                              |
| ::: line                                                           |                                                                              |
| `{name}`{.docutils .literal} is a table name for assistive apps    |                                                                              |
| (screen reader).                                                   |                                                                              |
| :::                                                                |                                                                              |
| ::::::::                                                           |                                                                              |
+--------------------------------------------------------------------+------------------------------------------------------------------------------+
| ::::::: {.first .last .line-block}                                 | :::::: {.first .last .line-block}                                            |
| ::: line                                                           | ::: line                                                                     |
| **cell**                                                           | [`[cell](text)[/cell]`{.docutils .literal}]{.pre}                            |
| :::                                                                | :::                                                                          |
|                                                                    |                                                                              |
| ::: line                                                           | ::: line                                                                     |
| Adds a cell with `{text}`{.docutils .literal} to the table.        | [`[cell={ratio}](text)[/cell]`{.docutils .literal}]{.pre}                    |
| :::                                                                | :::                                                                          |
|                                                                    |                                                                              |
| ::: line                                                           | ::: line                                                                     |
| If `{ratio}`{.docutils .literal} is provided, the cell will try to | `[cell `{.docutils .literal}[`{options}](text)[/cell]`{.docutils             |
| expand to that value proportionally to other cells and their ratio | .literal}]{.pre}                                                             |
| values.                                                            | :::                                                                          |
| :::                                                                | ::::::                                                                       |
|                                                                    |                                                                              |
| ::: line                                                           |                                                                              |
| Supports configuration options, see                                |                                                                              |
| :ref:\`doc_bbcode_in_richtextlabel_cell_options\`.                 |                                                                              |
| :::                                                                |                                                                              |
| :::::::                                                            |                                                                              |
+--------------------------------------------------------------------+------------------------------------------------------------------------------+
| :::::: {.first .last .line-block}                                  | ::::: {.first .last .line-block}                                             |
| ::: line                                                           | ::: line                                                                     |
| **ul**                                                             | [`[ul](items)[/ul]`{.docutils .literal}]{.pre}                               |
| :::                                                                | :::                                                                          |
|                                                                    |                                                                              |
| ::: line                                                           | ::: line                                                                     |
| Adds an unordered list. List `{items}`{.docutils .literal} must be | `[ul `{.docutils .literal}[`bullet={bullet}](items)[/ul]`{.docutils          |
| provided by putting one item per line of text.                     | .literal}]{.pre}                                                             |
| :::                                                                | :::                                                                          |
|                                                                    | :::::                                                                        |
| ::: line                                                           |                                                                              |
| The bullet point can be customized using the `{bullet}`{.docutils  |                                                                              |
| .literal} parameter, see                                           |                                                                              |
| :ref:\`doc_bbcode_in_richtextlabel_unordered_list_bullet\`.        |                                                                              |
| :::                                                                |                                                                              |
| ::::::                                                             |                                                                              |
+--------------------------------------------------------------------+------------------------------------------------------------------------------+
| ::::: {.first .last .line-block}                                   | `[ol `{.docutils .literal}[`type={type}](items)[/ol]`{.docutils              |
| ::: line                                                           | .literal}]{.pre}                                                             |
| **ol**                                                             |                                                                              |
| :::                                                                |                                                                              |
|                                                                    |                                                                              |
| ::: line                                                           |                                                                              |
| Adds an ordered (numbered) list of the given `{type}`{.docutils    |                                                                              |
| .literal} (see :ref:\`doc_bbcode_in_richtextlabel_list_types\`).   |                                                                              |
| List `{items}`{.docutils .literal} must be provided by putting one |                                                                              |
| item per line of text.                                             |                                                                              |
| :::                                                                |                                                                              |
| :::::                                                              |                                                                              |
+--------------------------------------------------------------------+------------------------------------------------------------------------------+
| :::::: {.first .last .line-block}                                  | :::: {.first .last .line-block}                                              |
| ::: line                                                           | ::: line                                                                     |
| **lb**, **rb**                                                     | [`[lb]b[rb]text[lb]/b[rb]`{.docutils .literal}]{.pre} will display as        |
| :::                                                                | [`[b]text[/b]`{.docutils .literal}]{.pre}.                                   |
|                                                                    | :::                                                                          |
| ::: line                                                           | ::::                                                                         |
| Adds `[`{.docutils .literal} and `]`{.docutils .literal}           |                                                                              |
| respectively. Allows escaping BBCode markup.                       |                                                                              |
| :::                                                                |                                                                              |
|                                                                    |                                                                              |
| ::: line                                                           |                                                                              |
| These are self-closing tags, which means you do not need to close  |                                                                              |
| them (and there is no `[/lb]`{.docutils .literal} or               |                                                                              |
| `[/rb]`{.docutils .literal} closing tag).                          |                                                                              |
| :::                                                                |                                                                              |
| ::::::                                                             |                                                                              |
+--------------------------------------------------------------------+------------------------------------------------------------------------------+
| :::::: {.first .last .line-block}                                  | ::::::::: {.first .last .line-block}                                         |
| ::: line                                                           | ::: line                                                                     |
| Several Unicode control characters can be added using their own    | `[lrm]`{.docutils .literal} (left-to-right mark), `[rlm]`{.docutils          |
| self-closing tags.                                                 | .literal} (right-to-left mark), `[lre]`{.docutils .literal} (left-to-right   |
| :::                                                                | embedding),                                                                  |
|                                                                    | :::                                                                          |
| ::: line                                                           |                                                                              |
| This can result in easier maintenance compared to pasting those    | ::: line                                                                     |
| :::                                                                | `[rle]`{.docutils .literal} (right-to-left embedding), `[lro]`{.docutils     |
|                                                                    | .literal} (left-to-right override), `[rlo]`{.docutils .literal}              |
| ::: line                                                           | (right-to-left override),                                                    |
| control characters directly in the text.                           | :::                                                                          |
| :::                                                                |                                                                              |
| ::::::                                                             | ::: line                                                                     |
|                                                                    | `[pdf]`{.docutils .literal} (pop directional formatting), `[alm]`{.docutils  |
|                                                                    | .literal} (Arabic letter mark), `[lri]`{.docutils .literal} (left-to-right   |
|                                                                    | isolate),                                                                    |
|                                                                    | :::                                                                          |
|                                                                    |                                                                              |
|                                                                    | ::: line                                                                     |
|                                                                    | `[rli]`{.docutils .literal} (right-to-left isolate), `[fsi]`{.docutils       |
|                                                                    | .literal} (first strong isolate), `[pdi]`{.docutils .literal} (pop           |
|                                                                    | directional isolate),                                                        |
|                                                                    | :::                                                                          |
|                                                                    |                                                                              |
|                                                                    | ::: line                                                                     |
|                                                                    | `[zwj]`{.docutils .literal} (zero-width joiner), `[zwnj]`{.docutils          |
|                                                                    | .literal} (zero-width non-joiner), `[wj]`{.docutils .literal} (word joiner), |
|                                                                    | :::                                                                          |
|                                                                    |                                                                              |
|                                                                    | ::: line                                                                     |
|                                                                    | `[shy]`{.docutils .literal} (soft hyphen)                                    |
|                                                                    | :::                                                                          |
|                                                                    | :::::::::                                                                    |
+--------------------------------------------------------------------+------------------------------------------------------------------------------+

::: {.admonition .note}
Note

Tags for bold (`[b]`{.docutils .literal}) and italics (`[i]`{.docutils
.literal}) formatting work best if the appropriate custom fonts are set
up in the RichTextLabelNode\'s theme overrides. If no custom bold or
italic fonts are defined, [faux bold and italic
fonts](https://fonts.google.com/knowledge/glossary/faux_fake_pseudo_synthesized){.reference
.external} will be generated by Godot. These fonts rarely look good in
comparison to hand-made bold/italic font variants.

The monospaced (`[code]`{.docutils .literal}) tag **only** works if a
custom font is set up in the RichTextLabel node\'s theme overrides.
Otherwise, monospaced text will use the regular font.

There are no BBCode tags to control vertical centering of text yet.

Options can be skipped for all tags.
:::

::: {#paragraph-options .section}
[]{#doc-bbcode-in-richtextlabel-paragraph-options}

## Paragraph options

- **align**

    --------- ---------------------------------------------------------------
    Values    `left`{.docutils .literal} (or `l`{.docutils .literal}),
              `center`{.docutils .literal} (or `c`{.docutils .literal}),
              `right`{.docutils .literal} (or `r`{.docutils .literal}),
              `fill`{.docutils .literal} (or `f`{.docutils .literal})

    Default   `left`{.docutils .literal}
    --------- ---------------------------------------------------------------

  Text horizontal alignment.

- **bidi_override**, **st**

    --------- ----------------------------------------------------------------
    Values    `default`{.docutils .literal} (of `d`{.docutils .literal}),
              `uri`{.docutils .literal} (or `u`{.docutils .literal}),
              `file`{.docutils .literal} (or `f`{.docutils .literal}),
              `email`{.docutils .literal} (or `e`{.docutils .literal}),
              `list`{.docutils .literal} (or `l`{.docutils .literal}),
              `none`{.docutils .literal} (or `n`{.docutils .literal}),
              `custom`{.docutils .literal} (or `c`{.docutils .literal})

    Default   `default`{.docutils .literal}
    --------- ----------------------------------------------------------------

  Structured text override.

- **justification_flags**, **jst**

    --------- ---------------------------------------------------------------
    Values    Comma-separated list of the following values (no space after
              each comma): `kashida`{.docutils .literal} (or `k`{.docutils
              .literal}), `word`{.docutils .literal} (or `w`{.docutils
              .literal}), `trim`{.docutils .literal} (or `tr`{.docutils
              .literal}), `after_last_tab`{.docutils .literal} (or
              `lt`{.docutils .literal}), `skip_last`{.docutils .literal} (or
              `sl`{.docutils .literal}), `skip_last_with_chars`{.docutils
              .literal} (or `sv`{.docutils .literal}),
              `do_not_skip_single`{.docutils .literal} (or `ns`{.docutils
              .literal}).

    Default   `word,kashida,skip_last,do_not_skip_single`{.docutils .literal}
    --------- ---------------------------------------------------------------

  Justification (fill alignment) option. See :ref:\`class_TextServer\`
  for more details.

- **direction**, **dir**

    --------- -------------------------------------------------------------
    Values    `ltr`{.docutils .literal} (or `l`{.docutils .literal}),
              `rtl`{.docutils .literal} (or `r`{.docutils .literal}),
              `auto`{.docutils .literal} (or `a`{.docutils .literal})

    Default   Inherit
    --------- -------------------------------------------------------------

  Base BiDi direction.

- **language**, **lang**

    -------------- --------------------------------------------------------
    Values         ISO language codes. See :ref:\`doc_locales\`

    Default        Inherit
    -------------- --------------------------------------------------------

  Locale override. Some font files may contain script-specific
  substitutes, in which case they will be used.

- **tab_stops**

    ------------ ----------------------------------------------------------
    Values       List of floating-point numbers, e.g. `10.0,30.0`{.docutils
                 .literal}

    Default      Width of the space character in the font
    ------------ ----------------------------------------------------------

  Overrides the horizontal offsets for each tab character. When the end
  of the list is reached, the tab stops will loop over. For example, if
  you set `tab_stops`{.docutils .literal} to `10.0,30.0`{.docutils
  .literal}, the first tab will be at `10`{.docutils .literal} pixels,
  the second tab will be at `10 + 30 = 40`{.docutils .literal} pixels,
  and the third tab will be at `10 + 30 + 10 = 50`{.docutils .literal}
  pixels from the origin of the RichTextLabel.
:::

::: {#handling-url-tag-clicks .section}
[]{#doc-bbcode-in-richtextlabel-handling-url-tag-clicks}

## Handling `[url]`{.docutils .literal} tag clicks

By default, `[url]`{.docutils .literal} tags do nothing when clicked.
This is to allow flexible use of `[url]`{.docutils .literal} tags rather
than limiting them to opening URLs in a web browser.

To handle clicked `[url]`{.docutils .literal} tags, connect the
`RichTextLabel`{.docutils .literal} node\'s :ref:\`meta_clicked
\<class_RichTextLabel_signal_meta_clicked\>\` signal to a script
function.

For example, the following method can be connected to
`meta_clicked`{.docutils .literal} to open clicked URLs using the
user\'s default web browser:

``` literal-block

# This assumes RichTextLabel's `meta_clicked` signal was connected to
# the function below using the signal connection dialog.
func _richtextlabel_on_meta_clicked(meta):
    # `meta` is not guaranteed to be a String, so convert it to a String
    # to avoid script errors at runtime.
    OS.shell_open(str(meta))
```

For more advanced use cases, it\'s also possible to store JSON in a
`[url]`{.docutils .literal} tag\'s option and parse it in the function
that handles the `meta_clicked`{.docutils .literal} signal. For example:

``` {.code .none .literal-block}

[url={"example": "value"}]JSON[/url]
```
:::

::: {#horizontal-rule-options .section}
[]{#doc-bbcode-in-richtextlabel-hr-options}

## Horizontal rule options

- **color**

    -------------- --------------------------------------------------------
    Values         Color name or color in HEX format

    Default        `Color(1, 1, 1, 1)`{.docutils .literal}
    -------------- --------------------------------------------------------

  Color tint of the rule (modulation).

- **height**

    -------------- --------------------------------------------------------
    Values         Integer number

    Default        `2`{.docutils .literal}
    -------------- --------------------------------------------------------

  Target height of the rule in pixels, add `%`{.docutils .literal} to
  the end of value to specify it as percentages of the control width
  instead of pixels.

- **width**

    -------------- --------------------------------------------------------
    Values         Integer number

    Default        `90%`{.docutils .literal}
    -------------- --------------------------------------------------------

  Target width of the rule in pixels, add `%`{.docutils .literal} to the
  end of value to specify it as percentages of the control width instead
  of pixels.

- **align**

    --------- ---------------------------------------------------------------
    Values    `left`{.docutils .literal} (or `l`{.docutils .literal}),
              `center`{.docutils .literal} (or `c`{.docutils .literal}),
              `right`{.docutils .literal} (or `r`{.docutils .literal})

    Default   `left`{.docutils .literal}
    --------- ---------------------------------------------------------------

  Horizontal alignment.
:::

::: {#url-options .section}
[]{#doc-bbcode-in-richtextlabel-url-options}

## URL options

- **underline**

    -------------- --------------------------------------------------------
    Values         `always`{.docutils .literal}, `never`{.docutils
                   .literal}, `hover`{.docutils .literal}

    Default        `always`{.docutils .literal}
    -------------- --------------------------------------------------------

  URL underlining mode.

- **tooltip**

    -------------- --------------------------------------------------------
    Values         String.

    Default         
    -------------- --------------------------------------------------------

  URL tooltip.

- **href**

    -------------- --------------------------------------------------------
    Values         String.

    Default         
    -------------- --------------------------------------------------------

  URL target address.
:::

::: {#image-options .section}
[]{#doc-bbcode-in-richtextlabel-image-options}

## Image options

- **color**

    -------------- --------------------------------------------------------
    Values         Color name or color in HEX format

    Default        Inherit
    -------------- --------------------------------------------------------

  Color tint of the image (modulation).

- **height**

    -------------- --------------------------------------------------------
    Values         Integer number

    Default        Inherit
    -------------- --------------------------------------------------------

  Target height of the image in pixels, add `%`{.docutils .literal} to
  the end of value to specify it as percentages of the control width
  instead of pixels.

- **width**

    -------------- --------------------------------------------------------
    Values         Integer number

    Default        Inherit
    -------------- --------------------------------------------------------

  Target width of the image in pixels, add `%`{.docutils .literal} to
  the end of value to specify it as percentages of the control width
  instead of pixels.

- **region**

    -------------- --------------------------------------------------------
    Values         x,y,width,height in pixels

    Default        Inherit
    -------------- --------------------------------------------------------

  Region rect of the image. This can be used to display a single image
  from a spritesheet.

- **pad**

    -------------- --------------------------------------------------------
    Values         `false`{.docutils .literal}, `true`{.docutils .literal}

    Default        `false`{.docutils .literal}
    -------------- --------------------------------------------------------

  If set to `true`{.docutils .literal}, and the image is smaller than
  the size specified by `width`{.docutils .literal} and
  `height`{.docutils .literal}, the image padding is added to match the
  size instead of upscaling.

- **tooltip**

    -------------- --------------------------------------------------------
    Values         String

    Default         
    -------------- --------------------------------------------------------

  Image tooltip.

- **alt**

    --------- ----------------------------------------------------------------
    Values    see
              :ref:\`doc_bbcode_in_richtextlabel_image_and_table_alignment\`

    Default   `center,center`{.docutils .literal}
    --------- ----------------------------------------------------------------

  Image alignment to the surrounding text.

- **alt**

    -------------- --------------------------------------------------------
    Values         String

    Default         
    -------------- --------------------------------------------------------

  Image description for assistive apps (screen reader).
:::

::: {#image-and-table-vertical-alignment .section}
[]{#doc-bbcode-in-richtextlabel-image-and-table-alignment}

## Image and table vertical alignment

When a vertical alignment value is provided with the `[img]`{.docutils
.literal} or `[table]`{.docutils .literal} tag the image/table will try
to align itself against the surrounding text. Alignment is performed
using a vertical point of the image and a vertical point of the text.
There are 3 possible points on the image (`top`{.docutils .literal},
`center`{.docutils .literal}, and `bottom`{.docutils .literal}) and 4
possible points on the text and table (`top`{.docutils .literal},
`center`{.docutils .literal}, `baseline`{.docutils .literal}, and
`bottom`{.docutils .literal}), which can be used in any combination.

To specify both points, use their full or short names as a value of the
image/table tag:

``` {.code .none .literal-block}

text [img=top,bottom]...[/img] text
text [img=center,center]...[/img] text
```

![](../tutorials/img/bbcode_in_richtextlabel_image_align.webp)

``` {.code .none .literal-block}

text [table=3,center]...[/table] text  # Center to center.
text [table=3,top,bottom]...[/table] text # Top of the table to the bottom of text.
text [table=3,baseline,baseline,1]...[/table] text # Baseline of the second row (rows use zero-based indexing) to the baseline of text.
```

![](../tutorials/img/bbcode_in_richtextlabel_table_align.webp)

You can also specify just one value (`top`{.docutils .literal},
`center`{.docutils .literal}, or `bottom`{.docutils .literal}) to make
use of a corresponding preset ([`top-top`{.docutils .literal}](.pre),
[`center-center`{.docutils .literal}](.pre), and
[`bottom-bottom`{.docutils .literal}](.pre) respectively).

Short names for the values are `t`{.docutils .literal} (`top`{.docutils
.literal}), `c`{.docutils .literal} (`center`{.docutils .literal}),
`l`{.docutils .literal} (`baseline`{.docutils .literal}), and
`b`{.docutils .literal} (`bottom`{.docutils .literal}).
:::

::: {#font-options .section}
[]{#doc-bbcode-in-richtextlabel-font-options}

## Font options

- **name**, **n**

    -------------- --------------------------------------------------------
    Values         A valid Font resource path.

    Default        Inherit
    -------------- --------------------------------------------------------

  Font resource path.

- **size**, **s**

    -------------- --------------------------------------------------------
    Values         Number in pixels.

    Default        Inherit
    -------------- --------------------------------------------------------

  Custom font size.

- **glyph_spacing**, **gl**

    -------------- --------------------------------------------------------
    Values         Number in pixels.

    Default        Inherit
    -------------- --------------------------------------------------------

  Extra spacing for each glyph.

- **space_spacing**, **sp**

    -------------- --------------------------------------------------------
    Values         Number in pixels.

    Default        Inherit
    -------------- --------------------------------------------------------

  Extra spacing for the space character.

- **top_spacing**, **top**

    -------------- --------------------------------------------------------
    Values         Number in pixels.

    Default        Inherit
    -------------- --------------------------------------------------------

  Extra spacing at the top of the line.

- **bottom_spacing**, **bt**

    -------------- --------------------------------------------------------
    Values         Number in pixels.

    Default        Inherit
    -------------- --------------------------------------------------------

  Extra spacing at the bottom of the line.

- **embolden**, **emb**

    -------------- --------------------------------------------------------
    Values         Floating-point number.

    Default        `0.0`{.docutils .literal}
    -------------- --------------------------------------------------------

  Font embolden strength, if it is not equal to zero, emboldens the font
  outlines. Negative values reduce the outline thickness.

- **face_index**, **fi**

    -------------- --------------------------------------------------------
    Values         Integer number.

    Default        `0`{.docutils .literal}
    -------------- --------------------------------------------------------

  An active face index in the TrueType / OpenType collection.

- **slant**, **sln**

    -------------- --------------------------------------------------------
    Values         Floating-point number.

    Default        `0.0`{.docutils .literal}
    -------------- --------------------------------------------------------

  Font slant strength, positive values slant glyphs to the right.
  Negative values to the left.

- **opentype_variation**, **otv**

    --------- --------------------------------------------------------------
    Values    Comma-separated list of the OpenType variation tags (no space
              after each comma).

    Default    
    --------- --------------------------------------------------------------

  Font OpenType variation coordinates. See [OpenType variation
  tags](https://docs.microsoft.com/en-us/typography/opentype/spec/dvaraxisreg){.reference
  .external}.

  Note: The value should be enclosed in `"`{.docutils .literal} to allow
  using `=`{.docutils .literal} inside it:

``` {.code .none .literal-block}

[font otv="wght=200,wdth=400"] # Sets variable font weight and width.
```

- **opentype_features**, **otf**

    --------- --------------------------------------------------------------
    Values    Comma-separated list of the OpenType feature tags (no space
              after each comma).

    Default    
    --------- --------------------------------------------------------------

  Font OpenType features. See [OpenType features
  tags](https://docs.microsoft.com/en-us/typography/opentype/spec/featuretags){.reference
  .external}.

  Note: The value should be enclosed in `"`{.docutils .literal} to allow
  using `=`{.docutils .literal} inside it:

``` {.code .none .literal-block}

[font otf="calt=0,zero=1"] # Disable contextual alternates, enable slashed zero.
```
:::

::: {#named-colors .section}
[]{#doc-bbcode-in-richtextlabel-named-colors}

## Named colors

For tags that allow specifying a color by name, you can use names of the
constants from the built-in :ref:\`class_Color\` class. Named classes
can be specified in a number of styles using different casings:
`DARK_RED`{.docutils .literal}, `DarkRed`{.docutils .literal}, and
`darkred`{.docutils .literal} will give the same exact result.

See this image for a list of color constants:

![](/img/color_constants.png)

[View at full
size](https://raw.githubusercontent.com/godotengine/godot-docs/master/img/color_constants.png){.reference
.external}
:::

::: {#hexadecimal-color-codes .section}
[]{#doc-bbcode-in-richtextlabel-hex-colors}

## Hexadecimal color codes

For opaque RGB colors, any valid 6-digit hexadecimal code is supported,
e.g. [`[color=#ffffff]white[/color]`{.docutils .literal}]{.pre}.
Shorthand RGB color codes such as `#6f2`{.docutils .literal} (equivalent
to `#66ff22`{.docutils .literal}) are also supported.

For transparent RGB colors, any RGBA 8-digit hexadecimal code can be
used, e.g. [`[color=#ffffff88]translucent`{.docutils
.literal}]{.pre}` `{.docutils .literal}[`white[/color]`{.docutils
.literal}]{.pre}. Note that the alpha channel is the **last** component
of the color code, not the first one. Short RGBA color codes such as
`#6f28`{.docutils .literal} (equivalent to `#66ff2288`{.docutils
.literal}) are supported as well.
:::

::: {#cell-options .section}
[]{#doc-bbcode-in-richtextlabel-cell-options}

## Cell options

- **shrink**

    -------------- --------------------------------------------------------
    Values         `false`{.docutils .literal}, `true`{.docutils .literal}

    Default        `true`{.docutils .literal}
    -------------- --------------------------------------------------------

  If `true`{.docutils .literal}, cell can shrink to its contents.

- **expand**

    -------------- --------------------------------------------------------
    Values         Integer number

    Default        1
    -------------- --------------------------------------------------------

  Cell expansion ratio. This defines which cells will try to expand to
  proportionally to other cells and their expansion ratios.

- **border**

    -------------- --------------------------------------------------------
    Values         Color name or color in HEX format

    Default        Inherit
    -------------- --------------------------------------------------------

  Cell border color.

- **bg**

    -------------- --------------------------------------------------------
    Values         Color name or color in HEX format

    Default        Inherit
    -------------- --------------------------------------------------------

  Cell background color. For alternating odd/even row backgrounds, you
  can use `bg=odd_color,even_color`{.docutils .literal}.

- **padding**

    --------- -------------------------------------------------------------
    Values    4 comma-separated floating-point numbers (no space after each
              comma)

    Default   `0,0,0,0`{.docutils .literal}
    --------- -------------------------------------------------------------

  Left, top, right, and bottom cell padding.
:::

::: {#unordered-list-bullet .section}
[]{#doc-bbcode-in-richtextlabel-unordered-list-bullet}

## Unordered list bullet

By default, the `[ul]`{.docutils .literal} tag uses the
`U+2022`{.docutils .literal} \"Bullet\" Unicode glyph as the bullet
character. This behavior is similar to web browsers. The bullet
character can be customized using `[ul `{.docutils
.literal}[`bullet={bullet}]`{.docutils .literal}]{.pre}. If provided,
this `{bullet}`{.docutils .literal} parameter must be a string with no
enclosing quotes (for example, [`[bullet=*]`{.docutils
.literal}]{.pre}). You can add trailing spaces after the bullet
character to increase the spacing between the bullet and the list item
text.

See [Bullet (typography) on
Wikipedia](https://en.wikipedia.org/wiki/Bullet_(typography)){.reference
.external} for a list of common bullet characters that you can paste
directly in the `bullet`{.docutils .literal} parameter.
:::

::: {#ordered-list-types .section}
[]{#doc-bbcode-in-richtextlabel-list-types}

## Ordered list types

Ordered lists can be used to automatically mark items with numbers or
letters in ascending order. This tag supports the following type
options:

- `1`{.docutils .literal} - Numbers, using language specific numbering
  system if possible.
- `a`{.docutils .literal}, `A`{.docutils .literal} - Lower and upper
  case Latin letters.
- `i`{.docutils .literal}, `I`{.docutils .literal} - Lower and upper
  case Roman numerals.
:::
::::::::::::::::

:::::::::: {#text-effects .section}
# Text effects

BBCode can also be used to create different text effects that can
optionally be animated. Several customizable effects are provided out of
the box, and you can easily create your own. By default, animated
effects will pause :ref:\`when the SceneTree is paused
\<doc_pausing_games\>\`. You can change this behavior by adjusting the
RichTextLabel\'s **Process \> Mode** property.

All examples below mention the default values for options in the listed
tag format.

::: {.admonition .note}
Note

Text effects that move characters\' positions may result in characters
being clipped by the RichTextLabel node bounds.

You can resolve this by disabling **Control \> Layout \> Clip Contents**
in the inspector after selecting the RichTextLabel node, or ensuring
there is enough margin added around the text by using line breaks above
and below the line using the effect.
:::

::: {#pulse .section}
## Pulse

![](../tutorials/img/bbcode_in_richtextlabel_effect_pulse.webp)

Pulse creates an animated pulsing effect that multiplies each
character\'s opacity and color. It can be used to bring attention to
specific text. Its tag format is `[pulse freq=1.0 `{.docutils
.literal}[`color=#ffffff40`{.docutils .literal}](.pre)` `{.docutils
.literal}[`ease=-2.0](text)[/pulse]`{.docutils .literal}]{.pre}.

`freq`{.docutils .literal} controls the frequency of the half-pulsing
cycle (higher is faster). A full pulsing cycle takes
`2 * (1.0 / freq)`{.docutils .literal} seconds. `color`{.docutils
.literal} is the target color multiplier for blinking. The default
mostly fades out text, but not entirely. `ease`{.docutils .literal} is
the easing function exponent to use. Negative values provide in-out
easing, which is why the default is [`-2.0`{.docutils .literal}](.pre).
:::

::: {#wave .section}
## Wave

![](../tutorials/img/bbcode_in_richtextlabel_effect_wave.webp)

Wave makes the text go up and down. Its tag format is
`[wave amp=50.0 freq=5.0 `{.docutils
.literal}[`connected=1](text)[/wave]`{.docutils .literal}]{.pre}.

`amp`{.docutils .literal} controls how high and low the effect goes, and
`freq`{.docutils .literal} controls how fast the text goes up and down.
A `freq`{.docutils .literal} value of `0`{.docutils .literal} will
result in no visible waves, and negative `freq`{.docutils .literal}
values won\'t display any waves either. If `connected`{.docutils
.literal} is `1`{.docutils .literal} (default), glyphs with ligatures
will be moved together. If `connected`{.docutils .literal} is
`0`{.docutils .literal}, each glyph is moved individually even if they
are joined by ligatures. This can work around certain rendering issues
with font ligatures.
:::

::: {#tornado .section}
## Tornado

![](../tutorials/img/bbcode_in_richtextlabel_effect_tornado.webp)

Tornado makes the text move around in a circle. Its tag format is
`[tornado radius=10.0 freq=1.0 `{.docutils
.literal}[`connected=1](text)[/tornado]`{.docutils .literal}]{.pre}.

`radius`{.docutils .literal} is the radius of the circle that controls
the offset, `freq`{.docutils .literal} is how fast the text moves in a
circle. A `freq`{.docutils .literal} value of `0`{.docutils .literal}
will pause the animation, while negative `freq`{.docutils .literal} will
play the animation backwards. If `connected`{.docutils .literal} is
`1`{.docutils .literal} (default), glyphs with ligatures will be moved
together. If `connected`{.docutils .literal} is `0`{.docutils .literal},
each glyph is moved individually even if they are joined by ligatures.
This can work around certain rendering issues with font ligatures.
:::

::: {#shake .section}
## Shake

![](../tutorials/img/bbcode_in_richtextlabel_effect_shake.webp)

Shake makes the text shake. Its tag format is
`[shake rate=20.0 level=5 `{.docutils
.literal}[`connected=1](text)[/shake]`{.docutils .literal}]{.pre}.

`rate`{.docutils .literal} controls how fast the text shakes,
`level`{.docutils .literal} controls how far the text is offset from the
origin. If `connected`{.docutils .literal} is `1`{.docutils .literal}
(default), glyphs with ligatures will be moved together. If
`connected`{.docutils .literal} is `0`{.docutils .literal}, each glyph
is moved individually even if they are joined by ligatures. This can
work around certain rendering issues with font ligatures.
:::

::: {#fade .section}
## Fade

![](../tutorials/img/bbcode_in_richtextlabel_effect_fade.webp)

Fade creates a static fade effect that multiplies each character\'s
opacity. Its tag format is `[fade start=4 `{.docutils
.literal}[`length=14](text)[/fade]`{.docutils .literal}]{.pre}.

`start`{.docutils .literal} controls the starting position of the
falloff relative to where the fade command is inserted,
`length`{.docutils .literal} controls over how many characters should
the fade out take place.
:::

::: {#rainbow .section}
## Rainbow

![](../tutorials/img/bbcode_in_richtextlabel_effect_rainbow.webp)

Rainbow gives the text a rainbow color that changes over time. Its tag
format is `[rainbow freq=1.0 sat=0.8 val=0.8 `{.docutils
.literal}[`speed=1.0](text)[/rainbow]`{.docutils .literal}]{.pre}.

`freq`{.docutils .literal} determines how many letters the rainbow
extends over before it repeats itself, `sat`{.docutils .literal} is the
saturation of the rainbow, `val`{.docutils .literal} is the value of the
rainbow. `speed`{.docutils .literal} is the number of full rainbow
cycles per second. A positive `speed`{.docutils .literal} value will
play the animation forwards, a value of `0`{.docutils .literal} will
pause the animation, and a negative `speed`{.docutils .literal} value
will play the animation backwards.

Font outlines are *not* affected by the rainbow effect (they keep their
original color). Existing font colors are overridden by the rainbow
effect. However, CanvasItem\'s **Modulate** and **Self Modulate**
properties will affect how the rainbow effect looks, as modulation
multiplies its final colors.
:::
::::::::::

:::::::: {#custom-bbcode-tags-and-text-effects .section}
# Custom BBCode tags and text effects

You can extend the :ref:\`class_RichTextEffect\` resource type to create
your own custom BBCode tags. Create a new script file that extends the
:ref:\`class_RichTextEffect\` resource type and give the script a
`class_name`{.docutils .literal} so that the effect can be selected in
the inspector. Add the `@tool`{.docutils .literal} annotation to your
GDScript file if you wish to have these custom effects run within the
editor itself. The RichTextLabel does not need to have a script
attached, nor does it need to be running in `tool`{.docutils .literal}
mode. The new effect can be registered in the Inspector by adding it to
the **Markup \> Custom Effects** array, or in code with the
:ref:\`install_effect() \<class_RichTextLabel_method_install_effect\>\`
method:

::: {.figure .align-center}
![Selecting a custom RichTextEffect after saving a script that extends
RichTextEffect with a
\`\`class_name\`\`](../tutorials/img/bbcode_in_richtextlabel_selecting_custom_richtexteffect.webp)

Selecting a custom RichTextEffect after saving a script that extends
RichTextEffect with a `class_name`{.docutils .literal}
:::

::: {.admonition .warning}
Warning

If the custom effect is not registered within the RichTextLabel\'s
**Markup \> Custom Effects** property, no effect will be visible and the
original tag will be left as-is.
:::

There is only one function that you need to extend:
`_process_custom_fx(char_fx)`{.docutils .literal}. Optionally, you can
also provide a custom BBCode identifier by adding a member name
`bbcode`{.docutils .literal}. The code will check the `bbcode`{.docutils
.literal} property automatically or will use the name of the file to
determine what the BBCode tag should be.

::: {#process-custom-fx .section}
## `_process_custom_fx`{.docutils .literal}

This is where the logic of each effect takes place and is called once
per glyph during the draw phase of text rendering. This passes in a
:ref:\`class_CharFXTransform\` object, which holds a few variables to
control how the associated glyph is rendered:

- `outline`{.docutils .literal} is `true`{.docutils .literal} if effect
  is called for drawing text outline.
- `range`{.docutils .literal} tells you how far into a given custom
  effect block you are in as an index.
- `elapsed_time`{.docutils .literal} is the total amount of time the
  text effect has been running.
- `visible`{.docutils .literal} will tell you whether the glyph is
  visible or not and will also allow you to hide a given portion of
  text.
- `offset`{.docutils .literal} is an offset position relative to where
  the given glyph should render under normal circumstances.
- `color`{.docutils .literal} is the color of a given glyph.
- `glyph_index`{.docutils .literal} and `font`{.docutils .literal} is
  glyph being drawn and font data resource used to draw it.
- Finally, `env`{.docutils .literal} is a :ref:\`class_Dictionary\` of
  parameters assigned to a given custom effect. You can use :ref:\`get()
  \<class_Dictionary_method_get\>\` with an optional default value to
  retrieve each parameter, if specified by the user. For example
  `[custom_fx spread=0.5 `{.docutils
  .literal}[`color=#FFFF00]test[/custom_fx]`{.docutils .literal}]{.pre}
  would have a float `spread`{.docutils .literal} and Color
  `color`{.docutils .literal} parameters in its `env`{.docutils
  .literal} Dictionary. See below for more usage examples.

The last thing to note about this function is that it is necessary to
return a boolean `true`{.docutils .literal} value to verify that the
effect processed correctly. This way, if there\'s a problem with
rendering a given glyph, it will back out of rendering custom effects
entirely until the user fixes whatever error cropped up in their custom
effect logic.

Here are some examples of custom effects:
:::

::: {#ghost .section}
## Ghost

``` literal-block

@tool
extends RichTextEffect
class_name RichTextGhost

# Syntax: [ghost freq=5.0 span=10.0][/ghost]

# Define the tag name.
var bbcode = "ghost"

func _process_custom_fx(char_fx):
    # Get parameters, or use the provided default value if missing.
    var speed = char_fx.env.get("freq", 5.0)
    var span = char_fx.env.get("span", 10.0)

    var alpha = sin(char_fx.elapsed_time * speed + (char_fx.range.x / span)) * 0.5 + 0.5
    char_fx.color.a = alpha
    return true
```
:::

::: {#matrix .section}
## Matrix

``` literal-block

@tool
extends RichTextEffect
class_name RichTextMatrix

# Syntax: [matrix clean=2.0 dirty=1.0 span=50][/matrix]

# Define the tag name.
var bbcode = "matrix"

# Gets TextServer for retrieving font information.
func get_text_server():
    return TextServerManager.get_primary_interface()

func _process_custom_fx(char_fx):
    # Get parameters, or use the provided default value if missing.
    var clear_time = char_fx.env.get("clean", 2.0)
    var dirty_time = char_fx.env.get("dirty", 1.0)
    var text_span = char_fx.env.get("span", 50)

    var value = get_text_server().font_get_char_from_glyph_index(char_fx.font, 1, char_fx.glyph_index)

    var matrix_time = fmod(char_fx.elapsed_time + (char_fx.range.x / float(text_span)), \
                           clear_time + dirty_time)

    matrix_time = 0.0 if matrix_time < clear_time else \
                  (matrix_time - clear_time) / dirty_time

    if matrix_time > 0.0:
        value = int(1 * matrix_time * (126 - 65))
        value %= (126 - 65)
        value += 65
    char_fx.glyph_index = get_text_server().font_get_glyph_index(char_fx.font, 1, value, 0)
    return true
```

This will add a few new BBCode commands, which can be used like so:

``` {.code .none .literal-block}

[center][ghost]This is a custom [matrix]effect[/matrix][/ghost] made in
[pulse freq=5.0 height=2.0][pulse color=#00FFAA freq=2.0]GDScript[/pulse][/pulse].[/center]
```
:::
::::::::
:::::::::::::::::::::::::::::::::::::::::
