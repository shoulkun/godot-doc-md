::::::::::::::::::::::::: {#c-exported-properties .document}
[]{#doc-c-sharp-exports}

# C# exported properties {#c-exported-properties .title}

In Godot, class members can be exported. This means their value gets
saved along with the resource (such as the :ref:\`scene
\<class_PackedScene\>\`) they\'re attached to. They will also be
available for editing in the property editor. Exporting is done by using
the `[Export]`{.docutils .literal} attribute.

``` {.code .csharp .literal-block}

using Godot;

public partial class ExportExample : Node3D
{
    [Export]
    public int Number { get; set; } = 5;
}
```

In that example the value `5`{.docutils .literal} will be saved, and
after building the current project it will be visible in the property
editor.

One of the fundamental benefits of exporting member variables is to have
them visible and editable in the editor. This way, artists and game
designers can modify values that later influence how the program runs.
For this, a special export syntax is provided.

Exporting can only be done with
:ref:\`c_sharp_variant_compatible_types\`.

::: {.admonition .note}
Note

Exporting properties can also be done in GDScript, for information on
that see :ref:\`doc_gdscript_exports\`.
:::

:::: {#basic-use .section}
# Basic use

Exporting works with fields and properties. They can have any access
modifier.

``` {.code .csharp .literal-block}

[Export]
private int _number;

[Export]
public int Number { get; set; }
```

Exported members can specify a default value; otherwise, the [default
value of the
type](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/builtin-types/default-values){.reference
.external} is used instead.

An `int`{.docutils .literal} like `Number`{.docutils .literal} defaults
to `0`{.docutils .literal}. `Text`{.docutils .literal} defaults to null
because `string`{.docutils .literal} is a reference type.

``` {.code .csharp .literal-block}

[Export]
public int Number { get; set; }

[Export]
public string Text { get; set; }
```

Default values can be specified for fields and properties.

``` {.code .csharp .literal-block}

[Export]
private string _greeting = "Hello World";

[Export]
public string Greeting { get; set; } = "Hello World";
```

Properties with a backing field use the default value of the backing
field.

``` {.code .csharp .literal-block}

private int _number = 2;

[Export]
public int NumberWithBackingField
{
    get => _number;
    set => _number = value;
}
```

::: {.admonition .note}
Note

A property\'s `get`{.docutils .literal} is not actually executed to
determine the default value. Instead, Godot analyzes the C# source code.
This works fine for most cases, such as the examples on this page.
However, some properties are too complex for the analyzer to understand.

For example, the following property attempts to use math to display the
default value as `5`{.docutils .literal} in the property editor, but it
doesn\'t work:

``` {.code .csharp .literal-block}

[Export]
public int NumberWithBackingField
{
    get => _number + 3;
    set => _number = value - 3;
}

private int _number = 2;
```

The analyzer doesn\'t understand this code and falls back to the default
value for `int`{.docutils .literal}, `0`{.docutils .literal}. However,
when running the scene or inspecting a node with an attached tool
script, `_number`{.docutils .literal} will be `2`{.docutils .literal},
and `NumberWithBackingField`{.docutils .literal} will return
`5`{.docutils .literal}. This difference may cause confusing behavior.
To avoid this, don\'t use complex properties. Alternatively, if the
default value can be explicitly specified, it can be overridden with the
:ref:\`_PropertyCanRevert()
\<class_Object_private_method__property_can_revert\>\` and
:ref:\`_PropertyGetRevert()
\<class_Object_private_method__property_get_revert\>\` methods.
:::

Any type of `Resource`{.docutils .literal} or `Node`{.docutils .literal}
can be exported. The property editor shows a user-friendly assignment
dialog for these types. This can be used instead of `GD.Load`{.docutils
.literal} and `GetNode`{.docutils .literal}. See :ref:\`Nodes and
Resources \<doc_c_sharp_exports_nodes\>\`.

``` {.code .csharp .literal-block}

[Export]
public PackedScene PackedScene { get; set; }

[Export]
public RigidBody2D RigidBody2D { get; set; }
```
::::

:::: {#grouping-exports .section}
# Grouping exports

It is possible to group your exported properties inside the Inspector
with the `[ExportGroup]`{.docutils .literal} attribute. Every exported
property after this attribute will be added to the group. Start a new
group or use [`[ExportGroup("")]`{.docutils .literal}]{.pre} to break
out.

``` {.code .csharp .literal-block}

[ExportGroup("My Properties")]
[Export]
public int Number { get; set; } = 3;
```

The second argument of the attribute can be used to only group
properties with the specified prefix.

Groups cannot be nested, use `[ExportSubgroup]`{.docutils .literal} to
create subgroups within a group.

``` {.code .csharp .literal-block}

[ExportSubgroup("Extra Properties")]
[Export]
public string Text { get; set; } = "";
[Export]
public bool Flag { get; set; } = false;
```

You can also change the name of your main category, or create additional
categories in the property list with the `[ExportCategory]`{.docutils
.literal} attribute.

``` {.code .csharp .literal-block}

[ExportCategory("Main Category")]
[Export]
public int Number { get; set; } = 3;
[Export]
public string Text { get; set; } = "";

[ExportCategory("Extra Category")]
[Export]
public bool Flag { get; set; } = false;
```

::: {.admonition .note}
Note

The list of properties is organized based on the class inheritance, and
new categories break that expectation. Use them carefully, especially
when creating projects for public use.
:::
::::

::: {#strings-as-paths .section}
# Strings as paths

Property hints can be used to export strings as paths

String as a path to a file.

``` {.code .csharp .literal-block}

[Export(PropertyHint.File)]
public string GameFile { get; set; }
```

String as a path to a directory.

``` {.code .csharp .literal-block}

[Export(PropertyHint.Dir)]
public string GameDirectory { get; set; }
```

String as a path to a file, custom filter provided as hint.

``` {.code .csharp .literal-block}

[Export(PropertyHint.File, "*.txt,")]
public string GameFile { get; set; }
```

Using paths in the global filesystem is also possible, but only in
scripts in tool mode.

String as a path to a PNG file in the global filesystem.

``` {.code .csharp .literal-block}

[Export(PropertyHint.GlobalFile, "*.png")]
public string ToolImage { get; set; }
```

String as a path to a directory in the global filesystem.

``` {.code .csharp .literal-block}

[Export(PropertyHint.GlobalDir)]
public string ToolDir { get; set; }
```

The multiline annotation tells the editor to show a large input field
for editing over multiple lines.

``` {.code .csharp .literal-block}

[Export(PropertyHint.MultilineText)]
public string Text { get; set; }
```
:::

::: {#limiting-editor-input-ranges .section}
# Limiting editor input ranges

Using the range property hint allows you to limit what can be input as a
value using the editor.

Allow integer values from 0 to 20.

``` {.code .csharp .literal-block}

[Export(PropertyHint.Range, "0,20,")]
public int Number { get; set; }
```

Allow integer values from -10 to 20.

``` {.code .csharp .literal-block}

[Export(PropertyHint.Range, "-10,20,")]
public int Number { get; set; }
```

Allow floats from -10 to 20 and snap the value to multiples of 0.2.

``` {.code .csharp .literal-block}

[Export(PropertyHint.Range, "-10,20,0.2")]
public float Number { get; set; }
```

If you add the hints \"or_greater\" and/or \"or_less\" you can go above
or below the limits when adjusting the value by typing it instead of
using the slider.

``` {.code .csharp .literal-block}

[Export(PropertyHint.Range, "0,100,1,or_greater,or_less")]
public int Number { get; set; }
```
:::

::: {#floats-with-easing-hint .section}
# Floats with easing hint

Display a visual representation of the
:ref:\`ease\<class_@GlobalScope_method_ease\>\` function when editing.

``` {.code .csharp .literal-block}

[Export(PropertyHint.ExpEasing)]
public float TransitionSpeed { get; set; }
```
:::

::: {#export-with-suffix-hint .section}
# Export with suffix hint

Display a unit hint suffix for exported variables. Works with numeric
types, such as floats or vectors:

``` {.code .csharp .literal-block}

[Export(PropertyHint.None, "suffix:m/s\u00b2")]
public float Gravity { get; set; } = 9.8f;
[Export(PropertyHint.None, "suffix:m/s")]
public Vector3 Velocity { get; set; }
```

In the above example, `\u00b2`{.docutils .literal} is used to write the
\"squared\" character (`²`{.docutils .literal}).
:::

::: {#colors .section}
# Colors

Regular color given as red-green-blue-alpha value.

``` {.code .csharp .literal-block}

[Export]
public Color Color { get; set; }
```

Color given as red-green-blue value (alpha will always be 1).

``` {.code .csharp .literal-block}

[Export(PropertyHint.ColorNoAlpha)]
public Color Color { get; set; }
```
:::

::: {#nodes .section}
[]{#doc-c-sharp-exports-nodes}

# Nodes

Nodes can also be directly exported without having to use NodePaths.

``` {.code .csharp .literal-block}

[Export]
public Node Node { get; set; }
```

A specific type of node can also be directly exported. The list of nodes
shown after pressing \"Assign\" in the inspector is filtered to the
specified type, and only a correct node can be assigned.

``` {.code .csharp .literal-block}

[Export]
public Sprite2D Sprite2D { get; set; }
```

Custom node classes can also be exported directly. The filtering
behavior depends on whether the custom class is a :ref:\`global class
\<doc_c_sharp_global_classes\>\`.

Exporting NodePaths like in Godot 3.x is still possible, in case you
need it:

``` {.code .csharp .literal-block}

[Export]
public NodePath NodePath { get; set; }

public override void _Ready()
{
    var node = GetNode(NodePath);
}
```
:::

::: {#resources .section}
# Resources

``` {.code .csharp .literal-block}

[Export]
public Resource Resource { get; set; }
```

In the Inspector, you can then drag and drop a resource file from the
FileSystem dock into the variable slot.

Opening the inspector dropdown may result in an extremely long list of
possible classes to create, however. Therefore, if you specify a type
derived from Resource such as:

``` {.code .csharp .literal-block}

[Export]
public AnimationNode AnimationNode { get; set; }
```

The drop-down menu will be limited to AnimationNode and all its derived
classes. Custom resource classes can also be used, see
:ref:\`doc_c_sharp_global_classes\`.

It must be noted that even if the script is not being run while in the
editor, the exported properties are still editable. This can be used in
conjunction with a :ref:\`script in \"tool\" mode
\<doc_gdscript_tool_mode\>\`.
:::

::: {#exporting-bit-flags .section}
# Exporting bit flags

Members whose type is an enum with the `[Flags]`{.docutils .literal}
attribute can be exported and their values are limited to the members of
the enum type. The editor will create a widget in the Inspector,
allowing to select none, one, or multiple of the enum members. The value
will be stored as an integer.

A flags enum uses powers of 2 for the values of the enum members.
Members that combine multiple flags using logical OR (`|`{.docutils
.literal}) are also possible.

``` {.code .csharp .literal-block}

[Flags]
public enum SpellElements
{
    Fire = 1 << 1,
    Water = 1 << 2,
    Earth = 1 << 3,
    Wind = 1 << 4,

    FireAndWater = Fire | Water,
}

[Export]
public SpellElements MySpellElements { get; set; }
```

Integers used as bit flags can store multiple `true`{.docutils
.literal}/`false`{.docutils .literal} (boolean) values in one property.
By using the `Flags`{.docutils .literal} property hint, any of the given
flags can be set from the editor.

``` {.code .csharp .literal-block}

[Export(PropertyHint.Flags, "Fire,Water,Earth,Wind")]
public int SpellElements { get; set; } = 0;
```

You must provide a string description for each flag. In this example,
`Fire`{.docutils .literal} has value 1, `Water`{.docutils .literal} has
value 2, `Earth`{.docutils .literal} has value 4 and `Wind`{.docutils
.literal} corresponds to value 8. Usually, constants should be defined
accordingly (e.g. `private const int ElementWind = 8`{.docutils
.literal} and so on).

You can add explicit values using a colon:

``` {.code .csharp .literal-block}

[Export(PropertyHint.Flags, "Self:4,Allies:8,Foes:16")]
public int SpellTargets { get; set; } = 0;
```

Only power of 2 values are valid as bit flags options. The lowest
allowed value is 1, as 0 means that nothing is selected. You can also
add options that are a combination of other flags:

``` {.code .csharp .literal-block}

[Export(PropertyHint.Flags, "Self:4,Allies:8,Self and Allies:12,Foes:16")]
public int SpellTargets { get; set; } = 0;
```

Export annotations are also provided for the physics and render layers
defined in the project settings.

``` {.code .csharp .literal-block}

[Export(PropertyHint.Layers2DPhysics)]
public uint Layers2DPhysics { get; set; }
[Export(PropertyHint.Layers2DRender)]
public uint Layers2DRender { get; set; }
[Export(PropertyHint.Layers3DPhysics)]
public uint Layers3DPhysics { get; set; }
[Export(PropertyHint.Layers3DRender)]
public uint Layers3DRender { get; set; }
```

Using bit flags requires some understanding of bitwise operations. If in
doubt, use boolean variables instead.
:::

::: {#exporting-enums .section}
# Exporting enums

Members whose type is an enum can be exported and their values are
limited to the members of the enum type. The editor will create a widget
in the Inspector, enumerating the following as \"Thing 1\", \"Thing 2\",
\"Another Thing\". The value will be stored as an integer.

``` {.code .csharp .literal-block}

public enum MyEnum
{
    Thing1,
    Thing2,
    AnotherThing = -1,
}

[Export]
public MyEnum MyEnumCurrent { get; set; }
```

Integer and string members can also be limited to a specific list of
values using the `[Export]`{.docutils .literal} annotation with the
`PropertyHint.Enum`{.docutils .literal} hint. The editor will create a
widget in the Inspector, enumerating the following as Warrior, Magician,
Thief. The value will be stored as an integer, corresponding to the
index of the selected option (i.e. `0`{.docutils .literal},
`1`{.docutils .literal}, or `2`{.docutils .literal}).

``` {.code .csharp .literal-block}

[Export(PropertyHint.Enum, "Warrior,Magician,Thief")]
public int CharacterClass { get; set; }
```

You can add explicit values using a colon:

``` {.code .csharp .literal-block}

[Export(PropertyHint.Enum, "Slow:30,Average:60,Very Fast:200")]
public int CharacterSpeed { get; set; }
```

If the type is `string`{.docutils .literal}, the value will be stored as
a string.

``` {.code .csharp .literal-block}

[Export(PropertyHint.Enum, "Rebecca,Mary,Leah")]
public string CharacterName { get; set; }
```

If you want to set an initial value, you must specify it explicitly:

``` {.code .csharp .literal-block}

[Export(PropertyHint.Enum, "Rebecca,Mary,Leah")]
public string CharacterName { get; set; } = "Rebecca";
```
:::

::: {#exporting-inspector-buttons-with-exporttoolbutton .section}
# Exporting inspector buttons with `[ExportToolButton]`{.docutils .literal}

If you want to create a clickable button in the inspector, you can use
the `[ExportToolButton]`{.docutils .literal} attribute. This exports a
Callable property or field as a clickable button. Since this runs in the
editor, usage of the :ref:\`\[Tool\]
\<doc_running_code_in_the_editor\>\` attribute is required. When the
button is pressed, the callable is called:

``` {.code .csharp .literal-block}

[Tool]
public partial class MyNode : Node
{
    [ExportToolButton("Click me!")]
    public Callable ClickMeButton => Callable.From(ClickMe);

    public void ClickMe()
    {
        GD.Print("Hello world!");
    }
}
```

You can also set an icon for the button with a second argument. If
specified, an icon will be fetched via :ref:\`GetThemeIcon()
\<class_Control_method_get_theme_icon\>\`, from the
`"EditorIcons"`{.docutils .literal} theme type.

``` {.code .csharp .literal-block}

[ExportToolButton("Click me!", Icon = "CharacterBody2D")]
public Callable ClickMeButton => Callable.From(ClickMe);
```
:::

:::::: {#exporting-collections .section}
# Exporting collections

As explained in the :ref:\`C# Variant \<doc_c_sharp_variant\>\`
documentation, only certain C# arrays and the collection types defined
in the `Godot.Collections`{.docutils .literal} namespace are
Variant-compatible, therefore, only those types can be exported.

::: {#exporting-godot-arrays .section}
## Exporting Godot arrays

``` {.code .csharp .literal-block}

[Export]
public Godot.Collections.Array Array { get; set; }
```

Using the generic `Godot.Collections.Array<T>`{.docutils .literal}
allows specifying the type of the array elements, which will be used as
a hint for the editor. The Inspector will restrict the elements to the
specified type.

``` {.code .csharp .literal-block}

[Export]
public Godot.Collections.Array<string> Array { get; set; }
```

The default value of Godot arrays is null. A different default can be
specified:

``` {.code .csharp .literal-block}

[Export]
public Godot.Collections.Array<string> CharacterNames { get; set; } =
[
    "Rebecca",
    "Mary",
    "Leah",
];
```

Arrays with specified types which inherit from resource can be set by
drag-and-dropping multiple files from the FileSystem dock.

``` {.code .csharp .literal-block}

[Export]
public Godot.Collections.Array<Texture> Textures { get; set; }

[Export]
public Godot.Collections.Array<PackedScene> Scenes { get; set; }
```
:::

::: {#exporting-godot-dictionaries .section}
## Exporting Godot dictionaries

``` {.code .csharp .literal-block}

[Export]
public Godot.Collections.Dictionary Dictionary { get; set; }
```

Using the generic `Godot.Collections.Dictionary<TKey, TValue>`{.docutils
.literal} allows specifying the types of the key and value elements of
the dictionary.

``` {.code .csharp .literal-block}

[Export]
public Godot.Collections.Dictionary<string, int> Dictionary { get; set; }
```

The default value of Godot dictionaries is null. A different default can
be specified:

``` {.code .csharp .literal-block}

[Export]
public Godot.Collections.Dictionary<string, int> CharacterLives { get; set; } = new Godot.Collections.Dictionary<string, int>
{
    ["Rebecca"] = 10,
    ["Mary"] = 42,
    ["Leah"] = 0,
};
```
:::

::: {#exporting-c-arrays .section}
## Exporting C# arrays

C# arrays can exported as long as the element type is a
:ref:\`Variant-compatible type \<c_sharp_variant_compatible_types\>\`.

``` {.code .csharp .literal-block}

[Export]
public Vector3[] Vectors { get; set; }

[Export]
public NodePath[] NodePaths { get; set; }
```

The default value of C# arrays is null. A different default can be
specified:

``` {.code .csharp .literal-block}

[Export]
public Vector3[] Vectors { get; set; } =
[
    new Vector3(1, 2, 3),
    new Vector3(3, 2, 1),
];
```
:::
::::::

::: {#setting-exported-variables-from-a-tool-script .section}
# Setting exported variables from a tool script

When changing an exported variable\'s value from a script in
:ref:\`doc_gdscript_tool_mode\`, the value in the inspector won\'t be
updated automatically. To update it, call
:ref:\`NotifyPropertyListChanged()
\<class_Object_method_notify_property_list_changed\>\` after setting the
exported variable\'s value.
:::

:::: {#advanced-exports .section}
# Advanced exports

Not every type of export can be provided on the level of the language
itself to avoid unnecessary design complexity. The following describes
some more or less common exporting features which can be implemented
with a low-level API.

Before reading further, you should get familiar with the way properties
are handled and how they can be customized with :ref:\`_Set()
\<class_Object_private_method__set\>\`, :ref:\`_Get()
\<class_Object_private_method__get\>\`, and :ref:\`_GetPropertyList()
\<class_Object_private_method__get_property_list\>\` methods as
described in :ref:\`doc_accessing_data_or_logic_from_object\`.

::: {.admonition .warning}
Warning

The script must operate in the `tool`{.docutils .literal} mode so the
above methods can work from within the editor.
:::
::::
:::::::::::::::::::::::::
