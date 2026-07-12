::::::::::::::: {#gdscript-documentation-comments .document}
[]{#doc-gdscript-documentation-comments}

# GDScript documentation comments {#gdscript-documentation-comments .title}

In GDScript, comments can be used to document your code and add
descriptions to the members of a script. There are two differences
between a normal comment and a documentation comment. Firstly, a
documentation comment should start with double hash symbols
`##`{.docutils .literal}. Secondly, it must immediately precede a script
member, or for script descriptions, be placed at the top of the script.
If an exported variable is documented, its description is used as a
tooltip in the editor. This documentation can be generated as XML files
by the editor.

:::::: {#documenting-a-script .section}
# Documenting a script

Comments documenting a script must come before any member documentation.
A suggested format for script documentation can be divided into three
parts.

- A brief description of the script.
- Detailed description.
- Tutorials and deprecated/experimental marks.

To separate these from each other, the documentation comments use
special tags. The tag must be at the beginning of a line (ignoring
preceding white space) and must have the format `@`{.docutils .literal},
followed by the keyword.

::::: {#tags .section}
## Tags

+-----------------+------------------------------------------------------+
| Brief           | No tag. Lives at the very beginning of the           |
| description     | documentation section.                               |
+-----------------+------------------------------------------------------+
| Description     | No tag. Use one blank line to separate the           |
|                 | description from the brief.                          |
+-----------------+------------------------------------------------------+
| Tutorial        | ::::: {.first .last .line-block}                     |
|                 | ::: line                                             |
|                 | `@tutorial: `{.docutils                              |
|                 | .literal}[`https://example.com`{.docutils            |
|                 | .literal}](.pre)                                     |
|                 | :::                                                  |
|                 |                                                      |
|                 | ::: line                                             |
|                 | `@tutorial(The Title Here): `{.docutils              |
|                 | .literal}[`https://example.com`{.docutils            |
|                 | .literal}](.pre)                                     |
|                 | :::                                                  |
|                 | :::::                                                |
+-----------------+------------------------------------------------------+
| Deprecated      | ::::: {.first .last .line-block}                     |
|                 | ::: line                                             |
|                 | `@deprecated`{.docutils .literal}                    |
|                 | :::                                                  |
|                 |                                                      |
|                 | ::: line                                             |
|                 | `@deprecated: Use [AnotherClass] instead.`{.docutils |
|                 | .literal}                                            |
|                 | :::                                                  |
|                 | :::::                                                |
+-----------------+------------------------------------------------------+
| Experimental    | ::::: {.first .last .line-block}                     |
|                 | ::: line                                             |
|                 | `@experimental`{.docutils .literal}                  |
|                 | :::                                                  |
|                 |                                                      |
|                 | ::: line                                             |
|                 | `@experimental: This class is unstable.`{.docutils   |
|                 | .literal}                                            |
|                 | :::                                                  |
|                 | :::::                                                |
+-----------------+------------------------------------------------------+

For example:

``` literal-block

extends Node2D
## A brief description of the class's role and functionality.
##
## The description of the script, what it can do,
## and any further detail.
##
## @tutorial:             https://example.com/tutorial_1
## @tutorial(Tutorial 2): https://example.com/tutorial_2
## @experimental
```

::: {.admonition .warning}
Warning

If there is any space in between the tag name and colon, for example
`@tutorial  :`{.docutils .literal}, it won\'t be treated as a valid tag
and will be ignored.
:::

::: {.admonition .note}
Note

When the description spans multiple lines, the preceding and trailing
white spaces will be stripped and joined with a single space. To
preserve the line break use `[br]`{.docutils .literal}. See also [BBCode
and class reference](#bbcode-and-class-reference){.reference .internal}
below.
:::
:::::
::::::

:::: {#documenting-script-members .section}
# Documenting script members

Members that are applicable for documentation:

- Signal
- Enum
- Enum value
- Constant
- Variable
- Function
- Inner class

Documentation of a script member must immediately precede the member or
its annotations if it has any. The description can have more than one
line but every line must start with the double hash symbol
`##`{.docutils .literal} to be considered as part of the documentation.

::: {#tags-1 .section}
## Tags

+--------------+--------------------------------------------------------+
| Description  | No tag.                                                |
+--------------+--------------------------------------------------------+
| Deprecated   | ::::: {.first .last .line-block}                       |
|              | ::: line                                               |
|              | `@deprecated`{.docutils .literal}                      |
|              | :::                                                    |
|              |                                                        |
|              | ::: line                                               |
|              | `@deprecated: Use [member another] instead.`{.docutils |
|              | .literal}                                              |
|              | :::                                                    |
|              | :::::                                                  |
+--------------+--------------------------------------------------------+
| Experimental | ::::: {.first .last .line-block}                       |
|              | ::: line                                               |
|              | `@experimental`{.docutils .literal}                    |
|              | :::                                                    |
|              |                                                        |
|              | ::: line                                               |
|              | `@experimental: This method is incomplete.`{.docutils  |
|              | .literal}                                              |
|              | :::                                                    |
|              | :::::                                                  |
+--------------+--------------------------------------------------------+

For example:

``` literal-block

## The description of the variable.
## @deprecated: Use [member other_var] instead.
var my_var
```

Alternatively, you can use inline documentation comments:

``` literal-block

signal my_signal ## My signal.

enum MyEnum { ## My enum.
    VALUE_A = 0, ## Value A.
    VALUE_B = 1, ## Value B.
}

const MY_CONST = 1 ## My constant.

var my_var ## My variable.


func my_func(): ## My func.
    pass


class MyClass: ## My class.
    pass
```

The script documentation will update in the editor help window every
time the script is updated. If any member variable or function name
starts with an underscore, it will be treated as private. It will not
appear in the documentation and will be ignored in the help window.
:::
::::

::: {#complete-script-example .section}
# Complete script example

``` literal-block

extends Node2D
## A brief description of the class's role and functionality.
##
## The description of the script, what it can do,
## and any further detail.
##
## @tutorial:             https://example.com/tutorial_1
## @tutorial(Tutorial 2): https://example.com/tutorial_2
## @experimental

## The description of a signal.
signal my_signal

## This is a description of the below enum.
enum Direction {
    ## Direction up.
    UP = 0,
    ## Direction down.
    DOWN = 1,
    ## Direction left.
    LEFT = 2,
    ## Direction right.
    RIGHT = 3,
}

## The description of a constant.
const GRAVITY = 9.8

## The description of the variable v1.
var v1

## This is a multiline description of the variable v2.[br]
## The type information below will be extracted for the documentation.
var v2: int

## If the member has any annotation, the annotation should
## immediately precede it.
@export
var v3 := some_func()


## As the following function is documented, even though its name starts with
## an underscore, it will appear in the help window.
func _fn(p1: int, p2: String) -> int:
    return 0


# The below function isn't documented and its name starts with an underscore
# so it will treated as private and will not be shown in the help window.
func _internal() -> void:
    pass


## Documenting an inner class.
##
## The same rules apply here. The documentation must
## immediately precede the class definition.
##
## @tutorial: https://example.com/tutorial
## @experimental
class Inner:

    ## Inner class variable v4.
    var v4


    ## Inner class function fn.
    func fn(): pass
```
:::

:::: {#deprecated-and-experimental-tags .section}
# `@deprecated`{.docutils .literal} and `@experimental`{.docutils .literal} tags

You can mark a class or any of its members as deprecated or
experimental. This will add the corresponding indicator in the built-in
documentation viewer. Optionally, you can provide a short message
explaining why the API is not recommended. This can be especially useful
for plugin and library creators.

![](../tutorials/img/deprecated_and_experimental_tags.webp)

- **Deprecated** marks a non-recommended API that is subject to removal
  or incompatible change in a future major release. Usually the API is
  kept for backwards compatibility.
- **Experimental** marks a new unstable API that may be changed or
  removed in the current major branch. Using this API is not recommended
  in production code.

::: {.admonition .note}
Note

While technically you can use both `@deprecated`{.docutils .literal} and
`@experimental`{.docutils .literal} tags on the same class/member, this
is not recommended as it is against common conventions.
:::
::::

::::: {#bbcode-and-class-reference .section}
[]{#doc-gdscript-documentation-comments-bbcode-and-class-reference}

# BBCode and class reference

Godot\'s class reference supports BBCode-like tags. They add nice
formatting to the text which could also be used in the documentation.
See also :ref:\`class reference bbcode \<doc_class_reference_bbcode\>\`.
Note that this is slightly different from the `RichTextLabel`{.docutils
.literal} :ref:\`BBCode \<doc_bbcode_in_richtextlabel\>\`.

Whenever you link to a member of another class, you need to specify the
class name. For links to the same class, the class name is optional and
can be omitted.

Here\'s the list of available tags:

+--------------------------------------+-----------------------------------------------------+-------------------------------------------------------+
| Tag and Description                  | Example                                             | Result                                                |
+======================================+=====================================================+=======================================================+
| ::::: {.first .last .line-block}     | `Move the [Sprite2D].`{.docutils .literal}          | Move the :ref:\`class_Sprite2D\`.                     |
| ::: line                             |                                                     |                                                       |
| `[Class]`{.docutils .literal}        |                                                     |                                                       |
| :::                                  |                                                     |                                                       |
|                                      |                                                     |                                                       |
| ::: line                             |                                                     |                                                       |
| Link to class                        |                                                     |                                                       |
| :::                                  |                                                     |                                                       |
| :::::                                |                                                     |                                                       |
+--------------------------------------+-----------------------------------------------------+-------------------------------------------------------+
| ::::: {.first .last .line-block}     | `See [annotation `{.docutils                        | See :ref:\`@GDScript.@rpc                             |
| ::: line                             | .literal}[`@GDScript.@rpc].`{.docutils              | \<class_@GDScript_annotation_@rpc\>\`.              |
| `[annotation Class.name]`{.docutils  | .literal}]{.pre}                                    |                                                       |
| .literal}                            |                                                     |                                                       |
| :::                                  |                                                     |                                                       |
|                                      |                                                     |                                                       |
| ::: line                             |                                                     |                                                       |
| Link to annotation                   |                                                     |                                                       |
| :::                                  |                                                     |                                                       |
| :::::                                |                                                     |                                                       |
+--------------------------------------+-----------------------------------------------------+-------------------------------------------------------+
| ::::: {.first .last .line-block}     | `See [constant Color.RED].`{.docutils .literal}     | See :ref:\`Color.RED \<class_Color_constant_RED\>\`.  |
| ::: line                             |                                                     |                                                       |
| `[constant Class.name]`{.docutils    |                                                     |                                                       |
| .literal}                            |                                                     |                                                       |
| :::                                  |                                                     |                                                       |
|                                      |                                                     |                                                       |
| ::: line                             |                                                     |                                                       |
| Link to constant                     |                                                     |                                                       |
| :::                                  |                                                     |                                                       |
| :::::                                |                                                     |                                                       |
+--------------------------------------+-----------------------------------------------------+-------------------------------------------------------+
| ::::: {.first .last .line-block}     | `See [enum Mesh.ArrayType].`{.docutils .literal}    | See :ref:\`Mesh.ArrayType \<enum_Mesh_ArrayType\>\`.  |
| ::: line                             |                                                     |                                                       |
| `[enum Class.name]`{.docutils        |                                                     |                                                       |
| .literal}                            |                                                     |                                                       |
| :::                                  |                                                     |                                                       |
|                                      |                                                     |                                                       |
| ::: line                             |                                                     |                                                       |
| Link to enum                         |                                                     |                                                       |
| :::                                  |                                                     |                                                       |
| :::::                                |                                                     |                                                       |
+--------------------------------------+-----------------------------------------------------+-------------------------------------------------------+
| ::::: {.first .last .line-block}     | `Get [member Node2D.scale].`{.docutils .literal}    | Get :ref:\`Node2D.scale                               |
| ::: line                             |                                                     | \<class_Node2D_property_scale\>\`.                    |
| `[member Class.name]`{.docutils      |                                                     |                                                       |
| .literal}                            |                                                     |                                                       |
| :::                                  |                                                     |                                                       |
|                                      |                                                     |                                                       |
| ::: line                             |                                                     |                                                       |
| Link to member (property)            |                                                     |                                                       |
| :::                                  |                                                     |                                                       |
| :::::                                |                                                     |                                                       |
+--------------------------------------+-----------------------------------------------------+-------------------------------------------------------+
| ::::: {.first .last .line-block}     | `Call [method Node3D.hide].`{.docutils .literal}    | Call :ref:\`Node3D.hide()                             |
| ::: line                             |                                                     | \<class_Node3D_method_hide\>\`.                       |
| `[method Class.name]`{.docutils      |                                                     |                                                       |
| .literal}                            |                                                     |                                                       |
| :::                                  |                                                     |                                                       |
|                                      |                                                     |                                                       |
| ::: line                             |                                                     |                                                       |
| Link to method                       |                                                     |                                                       |
| :::                                  |                                                     |                                                       |
| :::::                                |                                                     |                                                       |
+--------------------------------------+-----------------------------------------------------+-------------------------------------------------------+
| ::::: {.first .last .line-block}     | `Use [constructor Color.Color].`{.docutils          | Use :ref:\`Color.Color                                |
| ::: line                             | .literal}                                           | \<class_Color_constructor_Color\>\`.                  |
| `[constructor Class.name]`{.docutils |                                                     |                                                       |
| .literal}                            |                                                     |                                                       |
| :::                                  |                                                     |                                                       |
|                                      |                                                     |                                                       |
| ::: line                             |                                                     |                                                       |
| Link to built-in constructor         |                                                     |                                                       |
| :::                                  |                                                     |                                                       |
| :::::                                |                                                     |                                                       |
+--------------------------------------+-----------------------------------------------------+-------------------------------------------------------+
| ::::: {.first .last .line-block}     | `Use [operator Color.operator *].`{.docutils        | Use :ref:\`Color.operator \*                          |
| ::: line                             | .literal}                                           | \<class_Color_operator_mul_int\>\`.                   |
| `[operator Class.name]`{.docutils    |                                                     |                                                       |
| .literal}                            |                                                     |                                                       |
| :::                                  |                                                     |                                                       |
|                                      |                                                     |                                                       |
| ::: line                             |                                                     |                                                       |
| Link to built-in operator            |                                                     |                                                       |
| :::                                  |                                                     |                                                       |
| :::::                                |                                                     |                                                       |
+--------------------------------------+-----------------------------------------------------+-------------------------------------------------------+
| ::::: {.first .last .line-block}     | `Emit [signal Node.renamed].`{.docutils .literal}   | Emit :ref:\`Node.renamed                              |
| ::: line                             |                                                     | \<class_Node_signal_renamed\>\`.                      |
| `[signal Class.name]`{.docutils      |                                                     |                                                       |
| .literal}                            |                                                     |                                                       |
| :::                                  |                                                     |                                                       |
|                                      |                                                     |                                                       |
| ::: line                             |                                                     |                                                       |
| Link to signal                       |                                                     |                                                       |
| :::                                  |                                                     |                                                       |
| :::::                                |                                                     |                                                       |
+--------------------------------------+-----------------------------------------------------+-------------------------------------------------------+
| ::::: {.first .last .line-block}     | `See [theme_item Label.font].`{.docutils .literal}  | See :ref:\`Label.font                                 |
| ::: line                             |                                                     | \<class_Label_theme_font_font\>\`.                    |
| `[theme_item Class.name]`{.docutils  |                                                     |                                                       |
| .literal}                            |                                                     |                                                       |
| :::                                  |                                                     |                                                       |
|                                      |                                                     |                                                       |
| ::: line                             |                                                     |                                                       |
| Link to theme item                   |                                                     |                                                       |
| :::                                  |                                                     |                                                       |
| :::::                                |                                                     |                                                       |
+--------------------------------------+-----------------------------------------------------+-------------------------------------------------------+
| ::::: {.first .last .line-block}     | `Takes [param size] for the size.`{.docutils        | Takes `size`{.docutils .literal} for the size.        |
| ::: line                             | .literal}                                           |                                                       |
| `[param name]`{.docutils .literal}   |                                                     |                                                       |
| :::                                  |                                                     |                                                       |
|                                      |                                                     |                                                       |
| ::: line                             |                                                     |                                                       |
| Parameter name (as code)             |                                                     |                                                       |
| :::                                  |                                                     |                                                       |
| :::::                                |                                                     |                                                       |
+--------------------------------------+-----------------------------------------------------+-------------------------------------------------------+
| ::::: {.first .last .line-block}     | ::::: {.first .last .line-block}                    | ::::: {.first .last .line-block}                      |
| ::: line                             | ::: line                                            | ::: line                                              |
| `[br]`{.docutils .literal}           | `Line `{.docutils .literal}[`1.[br]`{.docutils      | Line 1.                                               |
| :::                                  | .literal}]{.pre}                                    | :::                                                   |
|                                      | :::                                                 |                                                       |
| ::: line                             |                                                     | ::: line                                              |
| Line break                           | ::: line                                            | Line 2.                                               |
| :::                                  | `Line 2.`{.docutils .literal}                       | :::                                                   |
| :::::                                | :::                                                 | :::::                                                 |
|                                      | :::::                                               |                                                       |
+--------------------------------------+-----------------------------------------------------+-------------------------------------------------------+
| ::::: {.first .last .line-block}     | [`[lb]b[rb]text[lb]/b[rb]`{.docutils                | \[b\]text\[/b\]                                       |
| ::: line                             | .literal}]{.pre}                                    |                                                       |
| `[lb]`{.docutils .literal}           |                                                     |                                                       |
| `[rb]`{.docutils .literal}           |                                                     |                                                       |
| :::                                  |                                                     |                                                       |
|                                      |                                                     |                                                       |
| ::: line                             |                                                     |                                                       |
| `[`{.docutils .literal} and          |                                                     |                                                       |
| `]`{.docutils .literal} respectively |                                                     |                                                       |
| :::                                  |                                                     |                                                       |
| :::::                                |                                                     |                                                       |
+--------------------------------------+-----------------------------------------------------+-------------------------------------------------------+
| ::::: {.first .last .line-block}     | `Do `{.docutils .literal}[`[b]not[/b]`{.docutils    | Do **not** call this method.                          |
| ::: line                             | .literal}]{.pre}` call this method.`{.docutils      |                                                       |
| `[b]`{.docutils .literal}            | .literal}                                           |                                                       |
| `[/b]`{.docutils .literal}           |                                                     |                                                       |
| :::                                  |                                                     |                                                       |
|                                      |                                                     |                                                       |
| ::: line                             |                                                     |                                                       |
| Bold                                 |                                                     |                                                       |
| :::                                  |                                                     |                                                       |
| :::::                                |                                                     |                                                       |
+--------------------------------------+-----------------------------------------------------+-------------------------------------------------------+
| ::::: {.first .last .line-block}     | `Returns the `{.docutils                            | Returns the *global* position.                        |
| ::: line                             | .literal}[`[i]global[/i]`{.docutils                 |                                                       |
| `[i]`{.docutils .literal}            | .literal}]{.pre}` position.`{.docutils .literal}    |                                                       |
| `[/i]`{.docutils .literal}           |                                                     |                                                       |
| :::                                  |                                                     |                                                       |
|                                      |                                                     |                                                       |
| ::: line                             |                                                     |                                                       |
| Italic                               |                                                     |                                                       |
| :::                                  |                                                     |                                                       |
| :::::                                |                                                     |                                                       |
+--------------------------------------+-----------------------------------------------------+-------------------------------------------------------+
| ::::: {.first .last .line-block}     | [`[u]Always[/u]`{.docutils                          | ::: {.first .last}                                    |
| ::: line                             | .literal}]{.pre}` use this method.`{.docutils       | [Always](.underline) use this method.                 |
| `[u]`{.docutils .literal}            | .literal}                                           | :::                                                   |
| `[/u]`{.docutils .literal}           |                                                     |                                                       |
| :::                                  |                                                     |                                                       |
|                                      |                                                     |                                                       |
| ::: line                             |                                                     |                                                       |
| Underline                            |                                                     |                                                       |
| :::                                  |                                                     |                                                       |
| :::::                                |                                                     |                                                       |
+--------------------------------------+-----------------------------------------------------+-------------------------------------------------------+
| ::::: {.first .last .line-block}     | `[s]Outdated `{.docutils                            | ::: {.first .last}                                    |
| ::: line                             | .literal}[`information.[/s]`{.docutils              | ~~Outdated information.~~                             |
| `[s]`{.docutils .literal}            | .literal}]{.pre}                                    | :::                                                   |
| `[/s]`{.docutils .literal}           |                                                     |                                                       |
| :::                                  |                                                     |                                                       |
|                                      |                                                     |                                                       |
| ::: line                             |                                                     |                                                       |
| Strikethrough                        |                                                     |                                                       |
| :::                                  |                                                     |                                                       |
| :::::                                |                                                     |                                                       |
+--------------------------------------+-----------------------------------------------------+-------------------------------------------------------+
| ::::: {.first .last .line-block}     | [`[color=red]Error![/color]`{.docutils              | ::: {.first .last}                                    |
| ::: line                             | .literal}]{.pre}                                    | [Error!](style="color:red;")                          |
| `[color]`{.docutils .literal}        |                                                     | :::                                                   |
| `[/color]`{.docutils .literal}       |                                                     |                                                       |
| :::                                  |                                                     |                                                       |
|                                      |                                                     |                                                       |
| ::: line                             |                                                     |                                                       |
| Color                                |                                                     |                                                       |
| :::                                  |                                                     |                                                       |
| :::::                                |                                                     |                                                       |
+--------------------------------------+-----------------------------------------------------+-------------------------------------------------------+
| ::::: {.first .last .line-block}     | [`[font=res://mono.ttf]LICENSE[/font]`{.docutils    | ::: {.first .last}                                    |
| ::: line                             | .literal}]{.pre}                                    | [LICENSE](style="font-family:monospace;")             |
| `[font]`{.docutils .literal}         |                                                     | :::                                                   |
| `[/font]`{.docutils .literal}        |                                                     |                                                       |
| :::                                  |                                                     |                                                       |
|                                      |                                                     |                                                       |
| ::: line                             |                                                     |                                                       |
| Font                                 |                                                     |                                                       |
| :::                                  |                                                     |                                                       |
| :::::                                |                                                     |                                                       |
+--------------------------------------+-----------------------------------------------------+-------------------------------------------------------+
| ::::: {.first .last .line-block}     | `[img `{.docutils                                   | img/icon.svg                                          |
| ::: line                             | .literal}[`width=32]res://icon.svg[/img]`{.docutils |                                                       |
| `[img]`{.docutils .literal}          | .literal}]{.pre}                                    |                                                       |
| `[/img]`{.docutils .literal}         |                                                     |                                                       |
| :::                                  |                                                     |                                                       |
|                                      |                                                     |                                                       |
| ::: line                             |                                                     |                                                       |
| Image                                |                                                     |                                                       |
| :::                                  |                                                     |                                                       |
| :::::                                |                                                     |                                                       |
+--------------------------------------+-----------------------------------------------------+-------------------------------------------------------+
| ::::: {.first .last .line-block}     | ::::: {.first .last .line-block}                    | ::::: {.first .last .line-block}                      |
| ::: line                             | ::: line                                            | ::: line                                              |
| `[url]`{.docutils .literal}          | [`[url]https://example.com[/url]`{.docutils         | [https://example.com](https://example.com){.reference |
| `[/url]`{.docutils .literal}         | .literal}]{.pre}                                    | .external}                                            |
| :::                                  | :::                                                 | :::                                                   |
|                                      |                                                     |                                                       |
| ::: line                             | ::: line                                            | ::: line                                              |
| Hyperlink                            | [`[url=https://example.com]Website[/url]`{.docutils | [Website](https://example.com){.reference .external}  |
| :::                                  | .literal}]{.pre}                                    | :::                                                   |
| :::::                                | :::                                                 | :::::                                                 |
|                                      | :::::                                               |                                                       |
+--------------------------------------+-----------------------------------------------------+-------------------------------------------------------+
| ::::: {.first .last .line-block}     | `[center]2 + 2 = `{.docutils                        | ::: {.first .last}                                    |
| ::: line                             | .literal}[`4[/center]`{.docutils .literal}]{.pre}   | 2 + 2 = 4                                             |
| `[center]`{.docutils .literal}       |                                                     | :::                                                   |
| `[/center]`{.docutils .literal}      |                                                     |                                                       |
| :::                                  |                                                     |                                                       |
|                                      |                                                     |                                                       |
| ::: line                             |                                                     |                                                       |
| Horizontal centering                 |                                                     |                                                       |
| :::                                  |                                                     |                                                       |
| :::::                                |                                                     |                                                       |
+--------------------------------------+-----------------------------------------------------+-------------------------------------------------------+
| ::::: {.first .last .line-block}     | `Press [kbd]Ctrl + `{.docutils                      | Press :kbd:\`Ctrl + C\`.                              |
| ::: line                             | .literal}[`C[/kbd].`{.docutils .literal}]{.pre}     |                                                       |
| `[kbd]`{.docutils .literal}          |                                                     |                                                       |
| `[/kbd]`{.docutils .literal}         |                                                     |                                                       |
| :::                                  |                                                     |                                                       |
|                                      |                                                     |                                                       |
| ::: line                             |                                                     |                                                       |
| Keyboard/mouse shortcut              |                                                     |                                                       |
| :::                                  |                                                     |                                                       |
| :::::                                |                                                     |                                                       |
+--------------------------------------+-----------------------------------------------------+-------------------------------------------------------+
| ::::: {.first .last .line-block}     | `Returns `{.docutils                                | Returns `true`{.docutils .literal}.                   |
| ::: line                             | .literal}[`[code]true[/code].`{.docutils            |                                                       |
| `[code]`{.docutils .literal}         | .literal}]{.pre}                                    |                                                       |
| `[/code]`{.docutils .literal}        |                                                     |                                                       |
| :::                                  |                                                     |                                                       |
|                                      |                                                     |                                                       |
| ::: line                             |                                                     |                                                       |
| Inline code fragment                 |                                                     |                                                       |
| :::                                  |                                                     |                                                       |
| :::::                                |                                                     |                                                       |
+--------------------------------------+-----------------------------------------------------+-------------------------------------------------------+
| :::::: {.first .last .line-block}    | *See below.*                                        | *See below.*                                          |
| ::: line                             |                                                     |                                                       |
| `[codeblock]`{.docutils .literal}    |                                                     |                                                       |
| :::                                  |                                                     |                                                       |
|                                      |                                                     |                                                       |
| ::: line                             |                                                     |                                                       |
| `[/codeblock]`{.docutils .literal}   |                                                     |                                                       |
| :::                                  |                                                     |                                                       |
|                                      |                                                     |                                                       |
| ::: line                             |                                                     |                                                       |
| Multiline code block                 |                                                     |                                                       |
| :::                                  |                                                     |                                                       |
| ::::::                               |                                                     |                                                       |
+--------------------------------------+-----------------------------------------------------+-------------------------------------------------------+

::: {.admonition .note}
Note

1.  Currently only :ref:\`class_@GDScript\` has annotations.
2.  `[kbd]`{.docutils .literal} disables BBCode until the parser
    encounters `[/kbd]`{.docutils .literal}.
3.  `[code]`{.docutils .literal} disables BBCode until the parser
    encounters `[/code]`{.docutils .literal}.
4.  `[codeblock]`{.docutils .literal} disables BBCode until the parser
    encounters `[/codeblock]`{.docutils .literal}.
:::

::: {.admonition .warning}
Warning

Use `[codeblock]`{.docutils .literal} for pre-formatted code blocks.
Inside `[codeblock]`{.docutils .literal}, always use **four spaces** for
indentation (the parser will delete tabs).
:::

``` literal-block

## Do something for this plugin. Before using the method
## you first have to [method initialize] [MyPlugin].[br]
## [color=yellow]Warning:[/color] Always [method clean] after use.[br]
## Usage:
## [codeblock]
## func _ready():
##     the_plugin.initialize()
##     the_plugin.do_something()
##     the_plugin.clean()
## [/codeblock]
func do_something():
    pass
```

By default, `[codeblock]`{.docutils .literal} highlights GDScript
syntax. You can change it using the `lang`{.docutils .literal}
attribute. Currently supported options are:

- `[codeblock lang=text]`{.docutils .literal} disables syntax
  highlighting;
- `[codeblock lang=gdscript]`{.docutils .literal} highlights GDScript
  syntax;
- `[codeblock lang=csharp]`{.docutils .literal} highlights C# syntax
  (only in .NET version).
:::::
:::::::::::::::
