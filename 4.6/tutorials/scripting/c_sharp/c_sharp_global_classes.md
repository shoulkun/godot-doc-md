::::: {#c-global-classes .document}
[]{#doc-c-sharp-global-classes}

# C# global classes {#c-global-classes .title}

Global classes (also known as named scripts) are types registered in
Godot\'s editor so they can be used more conveniently. :ref:\`In
GDScript \<doc_gdscript_basics_class_name\>\`, this is achieved using
the `class_name`{.docutils .literal} keyword at the top of a script.
This page describes how to achieve the same effect in C#.

- Global classes show up in the *Add Node* and *Create Resource*
  dialogs.
- If an :ref:\`exported property \<doc_c_sharp_exports\>\` is a global
  class, the inspector restricts assignment, allowing only instances of
  that global class or any derived classes.

Global classes are registered with the `[GlobalClass]`{.docutils
.literal} attribute.

``` {.code .csharp .literal-block}

using Godot;

[GlobalClass]
public partial class MyNode : Node
{
}
```

::: {.admonition .warning}
Warning

The file name must match the class name in **case-sensitive** fashion.
For example, a global class named \"MyNode\" must have a file name of
`MyNode.cs`{.docutils .literal}, not `myNode.cs`{.docutils .literal}.
:::

The `MyNode`{.docutils .literal} type will be registered as a global
class with the same name as the type\'s name.

![](../tutorials/img/globalclasses_addnode.webp)

The *Select a Node* window for the `MyNode`{.docutils .literal} exported
property filters the list of nodes in the scene to match the assignment
restriction.

``` {.code .csharp .literal-block}

public partial class Main : Node
{
    [Export]
    public MyNode MyNode { get; set; }
}
```

![](../tutorials/img/globalclasses_exportednode.webp)

If a custom type isn\'t registered as a global class, the assignment is
restricted to the Godot type the custom type is based on. For example,
inspector assignments to an export of the type
`MySimpleSprite2D`{.docutils .literal} are restricted to
`Sprite2D`{.docutils .literal} and derived types.

``` {.code .csharp .literal-block}

public partial class MySimpleSprite2D : Sprite2D
{
}
```

When combined with the `[GlobalClass]`{.docutils .literal} attribute,
the `[Icon]`{.docutils .literal} attribute allows providing a path to an
icon to show when the class is displayed in the editor.

``` {.code .csharp .literal-block}

using Godot;

[GlobalClass, Icon("res://Stats/StatsIcon.svg")]
public partial class Stats : Resource
{
    [Export]
    public int Strength { get; set; }

    [Export]
    public int Defense { get; set; }

    [Export]
    public int Speed { get; set; }
}
```

![](../tutorials/img/globalclasses_createresource.webp)

The `Stats`{.docutils .literal} class is a custom resource registered as
a global class. :ref:\`Exporting properties \<doc_c_sharp_exports\>\` of
the type `Stats`{.docutils .literal} will only allow instances of this
resource type to be assigned, and the inspector will let you create and
load instances of this type easily.

![](../tutorials/img/globalclasses_exportedproperty1.webp)
![](../tutorials/img/globalclasses_exportedproperty2.webp)

::: {.admonition .warning}
Warning

The Godot editor will hide these custom classes with names that begin
with the prefix \"Editor\" in the \"Create New Node\" or \"Create New
Scene\" dialog windows. The classes are available for instantiation at
runtime via their class names, but are automatically hidden by the
editor windows along with the built-in editor nodes used by the Godot
editor.
:::
:::::
