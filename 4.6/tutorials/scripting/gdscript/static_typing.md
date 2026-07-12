:::::::::::::::::::::::::::::: {#static-typing-in-gdscript .document}
[]{#doc-gdscript-static-typing}

# Static typing in GDScript {#static-typing-in-gdscript .title}

In this guide, you will learn:

- how to use static typing in GDScript;
- that static types can help you avoid bugs;
- that static typing improves your experience with the editor.

Where and how you use this language feature is entirely up to you: you
can use it only in some sensitive GDScript files, use it everywhere, or
don\'t use it at all.

Static types can be used on variables, constants, functions, parameters,
and return types.

:::::: {#a-brief-look-at-static-typing .section}
# A brief look at static typing

With static typing, GDScript can detect more errors without even running
the code. Also type hints give you and your teammates more information
as you\'re working, as the arguments\' types show up when you call a
method. Static typing improves editor autocompletion and
:ref:\`documentation \<doc_gdscript_documentation_comments\>\` of your
scripts.

Imagine you\'re programming an inventory system. You code an
`Item`{.docutils .literal} class, then an `Inventory`{.docutils
.literal}. To add items to the inventory, the people who work with your
code should always pass an `Item`{.docutils .literal} to the
`Inventory.add()`{.docutils .literal} method. With types, you can
enforce this:

``` literal-block

class_name Inventory


func add(reference: Item, amount: int = 1):
    var item := find_item(reference)
    if not item:
        item = _instance_item_from_db(reference)
    item.amount += amount
```

Static types also give you better code completion options. Below, you
can see the difference between a dynamic and a static typed completion
options.

You\'ve probably encountered a lack of autocomplete suggestions after a
dot:

::: figure
![Completion options for dynamic typed
code.](../tutorials/img/typed_gdscript_code_completion_dynamic.webp)
:::

This is due to dynamic code. Godot cannot know what value type you\'re
passing to the function. If you write the type explicitly however, you
will get all methods, properties, constants, etc. from the value:

::: figure
![Completion options for static typed
code.](../tutorials/img/typed_gdscript_code_completion_typed.webp)
:::

::: {.admonition .tip}
Tip

If you prefer static typing, we recommend enabling the **Text Editor \>
Completion \> Add Type Hints** editor setting. Also consider enabling
[some warnings](#warning-system){.reference .internal} that are disabled
by default.
:::

Also, typed GDScript improves performance by using optimized opcodes
when operand/argument types are known at compile time. More GDScript
optimizations are planned in the future, such as JIT/AOT compilation.

Overall, typed programming gives you a more structured experience. It
helps prevent errors and improves the self-documenting aspect of your
scripts. This is especially helpful when you\'re working in a team or on
a long-term project: studies have shown that developers spend most of
their time reading other people\'s code, or scripts they wrote in the
past and forgot about. The clearer and the more structured the code, the
faster it is to understand, the faster you can move forward.
::::::

:::::::::::::::: {#how-to-use-static-typing .section}
# How to use static typing

To define the type of a variable, parameter, or constant, write a colon
after the name, followed by its type. E.g. `var health: int`{.docutils
.literal}. This forces the variable\'s type to always stay the same:

``` literal-block

var damage: float = 10.5
const MOVE_SPEED: float = 50.0
func sum(a: float = 0.0, b: float = 0.0) -> float:
    return a + b
```

Godot will try to infer types if you write a colon, but you omit the
type:

``` literal-block

var damage := 10.5
const MOVE_SPEED := 50.0
func sum(a := 0.0, b := 0.0) -> float:
    return a + b
```

::: {.admonition .note}
Note

1.  There is no difference between `=`{.docutils .literal} and
    `:=`{.docutils .literal} for constants.
2.  You don\'t need to write type hints for constants, as Godot sets it
    automatically from the assigned value. But you can still do so to
    make the intent of your code clearer. Also, this is useful for typed
    arrays (like `const A: Array[int] = [1, 2, 3]`{.docutils .literal}),
    since untyped arrays are used by default.
:::

::: {#what-can-be-a-type-hint .section}
## What can be a type hint

Here is a complete list of what can be used as a type hint:

1.  `Variant`{.docutils .literal}. Any type. In most cases this is not
    much different from an untyped declaration, but increases
    readability. As a return type, forces the function to explicitly
    return some value.
2.  *(Only return type)* `void`{.docutils .literal}. Indicates that the
    function does not return any value.
3.  :ref:\`Built-in types \<doc_gdscript_builtin_types\>\`.
4.  Native classes (`Object`{.docutils .literal}, `Node`{.docutils
    .literal}, `Area2D`{.docutils .literal}, `Camera2D`{.docutils
    .literal}, etc.).
5.  :ref:\`Global classes \<doc_gdscript_basics_class_name\>\`.
6.  :ref:\`Inner classes \<doc_gdscript_basics_inner_classes\>\`.
7.  Global, native and custom named enums. Note that an enum type is
    just an `int`{.docutils .literal}, there is no guarantee that the
    value belongs to the set of enum values.
8.  Constants (including local ones) if they contain a preloaded class
    or enum.

You can use any class, including your custom classes, as types. There
are two ways to use them in scripts. The first method is to preload the
script you want to use as a type in a constant:

``` literal-block

const Rifle = preload("res://player/weapons/rifle.gd")
var my_rifle: Rifle
```

The second method is to use the `class_name`{.docutils .literal} keyword
when you create the script. For the example above, your
`rifle.gd`{.docutils .literal} would look like this:

``` literal-block

class_name Rifle
extends Node2D
```

If you use `class_name`{.docutils .literal}, Godot registers the
`Rifle`{.docutils .literal} type globally in the editor, and you can use
it anywhere, without having to preload it into a constant:

``` literal-block

var my_rifle: Rifle
```
:::

::: {#specify-the-return-type-of-a-function-with-the-arrow .section}
## Specify the return type of a function with the arrow [`->`{.docutils .literal}](.pre)

To define the return type of a function, write a dash and a right angle
bracket [`->`{.docutils .literal}](.pre) after its declaration, followed
by the return type:

``` literal-block

func _process(delta: float) -> void:
    pass
```

The type `void`{.docutils .literal} means the function does not return
anything. You can use any type, as with variables:

``` literal-block

func hit(damage: float) -> bool:
    health_points -= damage
    return health_points <= 0
```

You can also use your own classes as return types:

``` literal-block

# Adds an item to the inventory and returns it.
func add(reference: Item, amount: int) -> Item:
    var item: Item = find_item(reference)
    if not item:
        item = ItemDatabase.get_instance(reference)

    item.amount += amount
    return item
```
:::

::: {#covariance-and-contravariance .section}
## Covariance and contravariance

When inheriting base class methods, you should follow the [Liskov
substitution
principle](https://en.wikipedia.org/wiki/Liskov_substitution_principle){.reference
.external}.

**Covariance:** When you inherit a method, you can specify a return type
that is more specific (**subtype**) than the parent method.

**Contravariance:** When you inherit a method, you can specify a
parameter type that is less specific (**supertype**) than the parent
method.

Example:

``` literal-block

class_name Parent


func get_property(param: Label) -> Node:
    # ...
```

``` literal-block

class_name Child extends Parent


# `Control` is a supertype of `Label`.
# `Node2D` is a subtype of `Node`.
func get_property(param: Control) -> Node2D:
    # ...
```
:::

::: {#specify-the-element-type-of-an-array .section}
## Specify the element type of an `Array`{.docutils .literal}

To define the type of an `Array`{.docutils .literal}, enclose the type
name in `[]`{.docutils .literal}.

An array\'s type applies to `for`{.docutils .literal} loop variables, as
well as some operators like `[]`{.docutils .literal}, [`[...]`{.docutils
.literal}]{.pre}` =`{.docutils .literal} (assignment), and `+`{.docutils
.literal}. Array methods (such as `push_back`{.docutils .literal}) and
other operators (such as `==`{.docutils .literal}) are still untyped.
Built-in types, native and custom classes, and enums may be used as
element types. Nested array types (like `Array[Array[int]]`{.docutils
.literal}) are not supported.

``` literal-block

var scores: Array[int] = [10, 20, 30]
var vehicles: Array[Node] = [$Car, $Plane]
var items: Array[Item] = [Item.new()]
var array_of_arrays: Array[Array] = [[], []]
# var arrays: Array[Array[int]] -- disallowed

for score in scores:
    # score has type `int`

# The following would be errors:
scores += vehicles
var s: String = scores[0]
scores[0] = "lots"
```

Since Godot 4.2, you can also specify a type for the loop variable in a
`for`{.docutils .literal} loop. For instance, you can write:

``` literal-block

var names = ["John", "Marta", "Samantha", "Jimmy"]
for name: String in names:
    pass
```

The array will remain untyped, but the `name`{.docutils .literal}
variable within the `for`{.docutils .literal} loop will always be of
`String`{.docutils .literal} type.
:::

::: {#specify-the-element-type-of-a-dictionary .section}
## Specify the element type of a `Dictionary`{.docutils .literal}

To define the type of a `Dictionary`{.docutils .literal}\'s keys and
values, enclose the type name in `[]`{.docutils .literal} and separate
the key and value type with a comma.

A dictionary\'s value type applies to `for`{.docutils .literal} loop
variables, as well as some operators like `[]`{.docutils .literal} and
[`[...]`{.docutils .literal}]{.pre}` =`{.docutils .literal}
(assignment). Dictionary methods that return values and other operators
(such as `==`{.docutils .literal}) are still untyped. Built-in types,
native and custom classes, and enums may be used as element types.
Nested typed collections (like
`Dictionary[String, Dictionary[String, int]]`{.docutils .literal}) are
not supported.

``` literal-block

var fruit_costs: Dictionary[String, int] = { "apple": 5, "orange": 10 }
var vehicles: Dictionary[String, Node] = { "car": $Car, "plane": $Plane }
var item_tiles: Dictionary[Vector2i, Item] = { Vector2i(0, 0): Item.new(), Vector2i(0, 1): Item.new() }
var dictionary_of_dictionaries: Dictionary[String, Dictionary] = { { } }
# var dicts: Dictionary[String, Dictionary[String, int]] -- disallowed

for cost in fruit_costs:
    # cost has type `int`

# The following would be errors:
fruit_costs["pear"] += vehicles
var s: String = fruit_costs["apple"]
fruit_costs["orange"] = "lots"
```
:::

::::::::: {#type-casting .section}
## Type casting

Type casting is an important concept in typed languages. Casting is the
conversion of a value from one type to another.

Imagine an `Enemy`{.docutils .literal} in your game, that
`extends Area2D`{.docutils .literal}. You want it to collide with the
`Player`{.docutils .literal}, a `CharacterBody2D`{.docutils .literal}
with a script called `PlayerController`{.docutils .literal} attached to
it. You use the `body_entered`{.docutils .literal} signal to detect the
collision. With typed code, the body you detect is going to be a generic
`PhysicsBody2D`{.docutils .literal}, and not your
`PlayerController`{.docutils .literal} on the
`_on_body_entered`{.docutils .literal} callback.

You can check if this `PhysicsBody2D`{.docutils .literal} is your
`Player`{.docutils .literal} with the `as`{.docutils .literal} keyword,
and using the colon `:`{.docutils .literal} again to force the variable
to use this type. This forces the variable to stick to the
`PlayerController`{.docutils .literal} type:

``` literal-block

func _on_body_entered(body: PhysicsBody2D) -> void:
    var player := body as PlayerController
    if not player:
        return

    player.damage()
```

As we\'re dealing with a custom type, if the `body`{.docutils .literal}
doesn\'t extend `PlayerController`{.docutils .literal}, the
`player`{.docutils .literal} variable will be set to `null`{.docutils
.literal}. We can use this to check if the body is the player or not. We
will also get full autocompletion on the player variable thanks to that
cast.

::: {.admonition .note}
Note

The `as`{.docutils .literal} keyword silently casts the variable to
`null`{.docutils .literal} in case of a type mismatch at runtime,
without an error/warning. While this may be convenient in some cases, it
can also lead to bugs. Use the `as`{.docutils .literal} keyword only if
this behavior is intended. A safer alternative is to use the
`is`{.docutils .literal} keyword:

``` literal-block

if not (body is PlayerController):
    push_error("Bug: body is not PlayerController.")

var player: PlayerController = body
if not player:
    return

player.damage()
```

You can also simplify the code by using the `is not`{.docutils .literal}
operator:

``` literal-block

if body is not PlayerController:
    push_error("Bug: body is not PlayerController")
```

Alternatively, you can use the `assert()`{.docutils .literal} statement:

``` {.last .literal-block}

assert(body is PlayerController, "Bug: body is not PlayerController.")

var player: PlayerController = body
if not player:
    return

player.damage()
```
:::

::: {.admonition .note}
Note

If you try to cast with a built-in type and it fails, Godot will throw
an error.
:::

:::::: {#safe-lines .section}
[]{#doc-gdscript-static-typing-safe-lines}

### Safe lines

You can also use casting to ensure safe lines. Safe lines are a tool to
tell you when ambiguous lines of code are type-safe. As you can mix and
match typed and dynamic code, at times, Godot doesn\'t have enough
information to know if an instruction will trigger an error or not at
runtime.

This happens when you get a child node. Let\'s take a timer for example:
with dynamic code, you can get the node with `$Timer`{.docutils
.literal}. GDScript supports
[duck-typing](https://stackoverflow.com/a/4205163/8125343){.reference
.external}, so even if your timer is of type `Timer`{.docutils
.literal}, it is also a `Node`{.docutils .literal} and an
`Object`{.docutils .literal}, two classes it extends. With dynamic
GDScript, you also don\'t care about the node\'s type as long as it has
the methods you need to call.

You can use casting to tell Godot the type you expect when you get a
node: `($Timer as Timer)`{.docutils .literal},
`($Player as CharacterBody2D)`{.docutils .literal}, etc. Godot will
ensure the type works and if so, the line number will turn green at the
left of the script editor.

::: figure
![Unsafe vs Safe Line](../tutorials/img/typed_gdscript_safe_unsafe_line.webp)

Unsafe line (line 7) vs Safe Lines (line 6 and 8)
:::

::: {.admonition .note}
Note

Safe lines do not always mean better or more reliable code. See the note
above about the `as`{.docutils .literal} keyword. For example:

``` literal-block

@onready var node_1 := $Node1 as Type1 # Safe line.
@onready var node_2: Type2 = $Node2 # Unsafe line.
```

Even though `node_2`{.docutils .literal} declaration is marked as an
unsafe line, it is more reliable than `node_1`{.docutils .literal}
declaration. Because if you change the node type in the scene and
accidentally forget to change it in the script, the error will be
detected immediately when the scene is loaded. Unlike `node_1`{.docutils
.literal}, which will be silently cast to `null`{.docutils .literal} and
the error will be detected later.
:::

::: {.admonition .note}
Note

You can turn off safe lines or change their color in the editor
settings.
:::
::::::
:::::::::
::::::::::::::::

::: {#typed-or-dynamic-stick-to-one-style .section}
# Typed or dynamic: stick to one style

Typed GDScript and dynamic GDScript can coexist in the same project. But
it\'s recommended to stick to either style for consistency in your
codebase, and for your peers. It\'s easier for everyone to work together
if you follow the same guidelines, and faster to read and understand
other people\'s code.

Typed code takes a little more writing, but you get the benefits we
discussed above. Here\'s an example of the same, empty script, in a
dynamic style:

``` literal-block

extends Node


func _ready():
    pass


func _process(delta):
    pass
```

And with static typing:

``` literal-block

extends Node


func _ready() -> void:
    pass


func _process(delta: float) -> void:
    pass
```

As you can see, you can also use types with the engine\'s virtual
methods. Signal callbacks, like any methods, can also use types. Here\'s
a `body_entered`{.docutils .literal} signal in a dynamic style:

``` literal-block

func _on_area_2d_body_entered(body):
    pass
```

And the same callback, with type hints:

``` literal-block

func _on_area_2d_body_entered(body: PhysicsBody2D) -> void:
    pass
```
:::

:::: {#warning-system .section}
# Warning system

::: {.admonition .note}
Note

Detailed documentation about the GDScript warning system has been moved
to :ref:\`doc_gdscript_warning_system\`.
:::

Godot gives you warnings about your code as you write it. The engine
identifies sections of your code that may lead to issues at runtime, but
lets you decide whether or not you want to leave the code as it is.

We have a number of warnings aimed specifically at users of typed
GDScript. By default, these warnings are disabled, you can enable them
in Project Settings (**Debug \> GDScript**, make sure **Advanced
Settings** is enabled).

You can enable the `UNTYPED_DECLARATION`{.docutils .literal} warning if
you want to always use static types. Additionally, you can enable the
`INFERRED_DECLARATION`{.docutils .literal} warning if you prefer a more
readable and reliable, but more verbose syntax.

`UNSAFE_*`{.docutils .literal} warnings make unsafe operations more
noticeable, than unsafe lines. Currently, `UNSAFE_*`{.docutils .literal}
warnings do not cover all cases that unsafe lines cover.
::::

:::::: {#common-unsafe-operations-and-their-safe-counterparts .section}
# Common unsafe operations and their safe counterparts

::: {#global-scope-methods .section}
## Global scope methods

The following global scope methods are not statically typed, but they
have typed counterparts available. These methods return statically typed
values:

+--------------------------------------------------+-------------------------------------------------+
| Method                                           | Statically typed equivalents                    |
+==================================================+=================================================+
| :ref:\`abs()\<class_@GlobalScope_method_abs\>\` | ::::::: {.first .last .line-block}              |
|                                                  | ::: line                                        |
|                                                  | :ref:\`absf()                                   |
|                                                  | \<class_@GlobalScope_method_absf\>\`,          |
|                                                  | :ref:\`absi()                                   |
|                                                  | \<class_@GlobalScope_method_absi\>\`           |
|                                                  | :::                                             |
|                                                  |                                                 |
|                                                  | ::: line                                        |
|                                                  | :ref:\`Vector2.abs()                            |
|                                                  | \<class_Vector2_method_abs\>\`,                 |
|                                                  | :ref:\`Vector2i.abs()                           |
|                                                  | \<class_Vector2i_method_abs\>\`                 |
|                                                  | :::                                             |
|                                                  |                                                 |
|                                                  | ::: line                                        |
|                                                  | :ref:\`Vector3.abs()                            |
|                                                  | \<class_Vector3_method_abs\>\`,                 |
|                                                  | :ref:\`Vector3i.abs()                           |
|                                                  | \<class_Vector3i_method_abs\>\`                 |
|                                                  | :::                                             |
|                                                  |                                                 |
|                                                  | ::: line                                        |
|                                                  | :ref:\`Vector4.abs()                            |
|                                                  | \<class_Vector4_method_abs\>\`,                 |
|                                                  | :ref:\`Vector4i.abs()                           |
|                                                  | \<class_Vector4i_method_abs\>\`                 |
|                                                  | :::                                             |
|                                                  | :::::::                                         |
+--------------------------------------------------+-------------------------------------------------+
| :ref:\`ceil()                                    | ::::::: {.first .last .line-block}              |
| \<class_@GlobalScope_method_ceil\>\`            | ::: line                                        |
|                                                  | :ref:\`ceilf()                                  |
|                                                  | \<class_@GlobalScope_method_ceilf\>\`,         |
|                                                  | :ref:\`ceili()                                  |
|                                                  | \<class_@GlobalScope_method_ceili\>\`          |
|                                                  | :::                                             |
|                                                  |                                                 |
|                                                  | ::: line                                        |
|                                                  | :ref:\`Vector2.ceil()                           |
|                                                  | \<class_Vector2_method_ceil\>\`                 |
|                                                  | :::                                             |
|                                                  |                                                 |
|                                                  | ::: line                                        |
|                                                  | :ref:\`Vector3.ceil()                           |
|                                                  | \<class_Vector3_method_ceil\>\`                 |
|                                                  | :::                                             |
|                                                  |                                                 |
|                                                  | ::: line                                        |
|                                                  | :ref:\`Vector4.ceil()                           |
|                                                  | \<class_Vector4_method_ceil\>\`                 |
|                                                  | :::                                             |
|                                                  | :::::::                                         |
+--------------------------------------------------+-------------------------------------------------+
| :ref:\`clamp()                                   | ::::::::: {.first .last .line-block}            |
| \<class_@GlobalScope_method_clamp\>\`           | ::: line                                        |
|                                                  | :ref:\`clampf()                                 |
|                                                  | \<class_@GlobalScope_method_clampf\>\`,        |
|                                                  | :ref:\`clampi()                                 |
|                                                  | \<class_@GlobalScope_method_clampi\>\`         |
|                                                  | :::                                             |
|                                                  |                                                 |
|                                                  | ::: line                                        |
|                                                  | :ref:\`Vector2.clamp()                          |
|                                                  | \<class_Vector2_method_clamp\>\`,               |
|                                                  | :ref:\`Vector2i.clamp()                         |
|                                                  | \<class_Vector2i_method_clamp\>\`               |
|                                                  | :::                                             |
|                                                  |                                                 |
|                                                  | ::: line                                        |
|                                                  | :ref:\`Vector3.clamp()                          |
|                                                  | \<class_Vector3_method_clamp\>\`,               |
|                                                  | :ref:\`Vector3i.clamp()                         |
|                                                  | \<class_Vector3i_method_clamp\>\`               |
|                                                  | :::                                             |
|                                                  |                                                 |
|                                                  | ::: line                                        |
|                                                  | :ref:\`Vector4.clamp()                          |
|                                                  | \<class_Vector4_method_clamp\>\`,               |
|                                                  | :ref:\`Vector4i.clamp()                         |
|                                                  | \<class_Vector4i_method_clamp\>\`               |
|                                                  | :::                                             |
|                                                  |                                                 |
|                                                  | ::: line                                        |
|                                                  | :ref:\`Color.clamp()                            |
|                                                  | \<class_Color_method_clamp\>\`                  |
|                                                  | :::                                             |
|                                                  |                                                 |
|                                                  | ::: line                                        |
|                                                  | (untyped `clamp()`{.docutils .literal} does not |
|                                                  | work on Color)                                  |
|                                                  | :::                                             |
|                                                  | :::::::::                                       |
+--------------------------------------------------+-------------------------------------------------+
| :ref:\`floor()                                   | ::::::: {.first .last .line-block}              |
| \<class_@GlobalScope_method_floor\>\`           | ::: line                                        |
|                                                  | :ref:\`floorf()                                 |
|                                                  | \<class_@GlobalScope_method_floorf\>\`,        |
|                                                  | :ref:\`floori()                                 |
|                                                  | \<class_@GlobalScope_method_floori\>\`         |
|                                                  | :::                                             |
|                                                  |                                                 |
|                                                  | ::: line                                        |
|                                                  | :ref:\`Vector2.floor()                          |
|                                                  | \<class_Vector2_method_floor\>\`                |
|                                                  | :::                                             |
|                                                  |                                                 |
|                                                  | ::: line                                        |
|                                                  | :ref:\`Vector3.floor()                          |
|                                                  | \<class_Vector3_method_floor\>\`                |
|                                                  | :::                                             |
|                                                  |                                                 |
|                                                  | ::: line                                        |
|                                                  | :ref:\`Vector4.floor()                          |
|                                                  | \<class_Vector4_method_floor\>\`                |
|                                                  | :::                                             |
|                                                  | :::::::                                         |
+--------------------------------------------------+-------------------------------------------------+
| :ref:\`lerp()                                    | :::::::::::: {.first .last .line-block}         |
| \<class_@GlobalScope_method_lerp\>\`            | ::: line                                        |
|                                                  | :ref:\`lerpf()                                  |
|                                                  | \<class_@GlobalScope_method_lerpf\>\`          |
|                                                  | :::                                             |
|                                                  |                                                 |
|                                                  | ::: line                                        |
|                                                  | :ref:\`Vector2.lerp()                           |
|                                                  | \<class_Vector2_method_lerp\>\`                 |
|                                                  | :::                                             |
|                                                  |                                                 |
|                                                  | ::: line                                        |
|                                                  | :ref:\`Vector3.lerp()                           |
|                                                  | \<class_Vector3_method_lerp\>\`                 |
|                                                  | :::                                             |
|                                                  |                                                 |
|                                                  | ::: line                                        |
|                                                  | :ref:\`Vector4.lerp()                           |
|                                                  | \<class_Vector4_method_lerp\>\`                 |
|                                                  | :::                                             |
|                                                  |                                                 |
|                                                  | ::: line                                        |
|                                                  | :ref:\`Color.lerp()                             |
|                                                  | \<class_Color_method_lerp\>\`                   |
|                                                  | :::                                             |
|                                                  |                                                 |
|                                                  | ::: line                                        |
|                                                  | :ref:\`Quaternion.slerp()                       |
|                                                  | \<class_Quaternion_method_slerp\>\`             |
|                                                  | :::                                             |
|                                                  |                                                 |
|                                                  | ::: line                                        |
|                                                  | :ref:\`Basis.slerp()                            |
|                                                  | \<class_Basis_method_slerp\>\`                  |
|                                                  | :::                                             |
|                                                  |                                                 |
|                                                  | ::: line                                        |
|                                                  | :ref:\`Transform2D.interpolate_with()           |
|                                                  | \<class_Transform2D_method_interpolate_with\>\` |
|                                                  | :::                                             |
|                                                  |                                                 |
|                                                  | ::: line                                        |
|                                                  | :ref:\`Transform3D.interpolate_with()           |
|                                                  | \<class_Transform3D_method_interpolate_with\>\` |
|                                                  | :::                                             |
|                                                  | ::::::::::::                                    |
+--------------------------------------------------+-------------------------------------------------+
| :ref:\`round()                                   | ::::::: {.first .last .line-block}              |
| \<class_@GlobalScope_method_round\>\`           | ::: line                                        |
|                                                  | :ref:\`roundf()                                 |
|                                                  | \<class_@GlobalScope_method_roundf\>\`,        |
|                                                  | :ref:\`roundi()                                 |
|                                                  | \<class_@GlobalScope_method_roundi\>\`         |
|                                                  | :::                                             |
|                                                  |                                                 |
|                                                  | ::: line                                        |
|                                                  | :ref:\`Vector2.round()                          |
|                                                  | \<class_Vector2_method_round\>\`                |
|                                                  | :::                                             |
|                                                  |                                                 |
|                                                  | ::: line                                        |
|                                                  | :ref:\`Vector3.round()                          |
|                                                  | \<class_Vector3_method_round\>\`                |
|                                                  | :::                                             |
|                                                  |                                                 |
|                                                  | ::: line                                        |
|                                                  | :ref:\`Vector4.round()                          |
|                                                  | \<class_Vector4_method_round\>\`                |
|                                                  | :::                                             |
|                                                  | :::::::                                         |
+--------------------------------------------------+-------------------------------------------------+
| :ref:\`sign()                                    | :::::::: {.first .last .line-block}             |
| \<class_@GlobalScope_method_sign\>\`            | ::: line                                        |
|                                                  | :ref:\`signf()                                  |
|                                                  | \<class_@GlobalScope_method_signf\>\`          |
|                                                  | :::                                             |
|                                                  |                                                 |
|                                                  | ::: line                                        |
|                                                  | :ref:\`signi()                                  |
|                                                  | \<class_@GlobalScope_method_signi\>\`          |
|                                                  | :::                                             |
|                                                  |                                                 |
|                                                  | ::: line                                        |
|                                                  | :ref:\`Vector2.sign()                           |
|                                                  | \<class_Vector2_method_sign\>\`,                |
|                                                  | :ref:\`Vector2i.sign()                          |
|                                                  | \<class_Vector2i_method_sign\>\`                |
|                                                  | :::                                             |
|                                                  |                                                 |
|                                                  | ::: line                                        |
|                                                  | :ref:\`Vector3.sign()                           |
|                                                  | \<class_Vector3_method_sign\>\`,                |
|                                                  | :ref:\`Vector3i.sign()                          |
|                                                  | \<class_Vector3i_method_sign\>\`                |
|                                                  | :::                                             |
|                                                  |                                                 |
|                                                  | ::: line                                        |
|                                                  | :ref:\`Vector4.sign()                           |
|                                                  | \<class_Vector4_method_sign\>\`,                |
|                                                  | :ref:\`Vector4i.sign()                          |
|                                                  | \<class_Vector4i_method_sign\>\`                |
|                                                  | :::                                             |
|                                                  | ::::::::                                        |
+--------------------------------------------------+-------------------------------------------------+
| :ref:\`snapped()                                 | :::::::: {.first .last .line-block}             |
| \<class_@GlobalScope_method_snapped\>\`         | ::: line                                        |
|                                                  | :ref:\`snappedf()                               |
|                                                  | \<class_@GlobalScope_method_snappedf\>\`       |
|                                                  | :::                                             |
|                                                  |                                                 |
|                                                  | ::: line                                        |
|                                                  | :ref:\`snappedi()                               |
|                                                  | \<class_@GlobalScope_method_snappedi\>\`       |
|                                                  | :::                                             |
|                                                  |                                                 |
|                                                  | ::: line                                        |
|                                                  | :ref:\`Vector2.snapped()                        |
|                                                  | \<class_Vector2_method_snapped\>\`,             |
|                                                  | :ref:\`Vector2i.snapped()                       |
|                                                  | \<class_Vector2i_method_snapped\>\`             |
|                                                  | :::                                             |
|                                                  |                                                 |
|                                                  | ::: line                                        |
|                                                  | :ref:\`Vector3.snapped()                        |
|                                                  | \<class_Vector3_method_snapped\>\`,             |
|                                                  | :ref:\`Vector3i.snapped()                       |
|                                                  | \<class_Vector3i_method_snapped\>\`             |
|                                                  | :::                                             |
|                                                  |                                                 |
|                                                  | ::: line                                        |
|                                                  | :ref:\`Vector4.snapped()                        |
|                                                  | \<class_Vector4_method_snapped\>\`,             |
|                                                  | :ref:\`Vector4i.snapped()                       |
|                                                  | \<class_Vector4i_method_snapped\>\`             |
|                                                  | :::                                             |
|                                                  | ::::::::                                        |
+--------------------------------------------------+-------------------------------------------------+

When using static typing, use the typed global scope methods whenever
possible. This ensures you have safe lines and benefit from typed
instructions for better performance.
:::

::: {#unsafe-property-access-and-unsafe-method-access-warnings .section}
## `UNSAFE_PROPERTY_ACCESS`{.docutils .literal} and `UNSAFE_METHOD_ACCESS`{.docutils .literal} warnings

In this example, we aim to set a property and call a method on an object
that has a script attached with `class_name MyScript`{.docutils
.literal} and that `extends Node2D`{.docutils .literal}. If we have a
reference to the object as a `Node2D`{.docutils .literal} (for instance,
as it was passed to us by the physics system), we can first check if the
property and method exist and then set and call them if they do:

``` literal-block

if "some_property" in node_2d:
    node_2d.some_property = 20  # Produces UNSAFE_PROPERTY_ACCESS warning.

if node_2d.has_method("some_function"):
    node_2d.some_function()  # Produces UNSAFE_METHOD_ACCESS warning.
```

However, this code will produce `UNSAFE_PROPERTY_ACCESS`{.docutils
.literal} and `UNSAFE_METHOD_ACCESS`{.docutils .literal} warnings as the
property and method are not present in the referenced type - in this
case a `Node2D`{.docutils .literal}. To make these operations safe, you
can first check if the object is of type `MyScript`{.docutils .literal}
using the `is`{.docutils .literal} keyword and then declare a variable
with the type `MyScript`{.docutils .literal} on which you can set its
properties and call its methods:

``` literal-block

if node_2d is MyScript:
    var my_script: MyScript = node_2d
    my_script.some_property = 20
    my_script.some_function()
```

Alternatively, you can declare a variable and use the `as`{.docutils
.literal} operator to try to cast the object. You\'ll then want to check
whether the cast was successful by confirming that the variable was
assigned:

``` literal-block

var my_script := node_2d as MyScript
if my_script != null:
    my_script.some_property = 20
    my_script.some_function()
```
:::

::: {#unsafe-cast-warning .section}
## `UNSAFE_CAST`{.docutils .literal} warning

In this example, we would like the label connected to an object entering
our collision area to show the area\'s name. Once the object enters the
collision area, the physics system sends a signal with a
`Node2D`{.docutils .literal} object, and the most straightforward (but
not statically typed) solution to do what we want could be achieved like
this:

``` literal-block

func _on_body_entered(body: Node2D) -> void:
    body.label.text = name  # Produces UNSAFE_PROPERTY_ACCESS warning.
```

This piece of code produces an `UNSAFE_PROPERTY_ACCESS`{.docutils
.literal} warning because `label`{.docutils .literal} is not defined in
`Node2D`{.docutils .literal}. To solve this, we could first check if the
`label`{.docutils .literal} property exist and cast it to type
`Label`{.docutils .literal} before settings its text property like so:

``` literal-block

func _on_body_entered(body: Node2D) -> void:
    if "label" in body:
        (body.label as Label).text = name  # Produces UNSAFE_CAST warning.
```

However, this produces an `UNSAFE_CAST`{.docutils .literal} warning
because `body.label`{.docutils .literal} is of a `Variant`{.docutils
.literal} type. To safely get the property in the type you want, you can
use the `Object.get()`{.docutils .literal} method which returns the
object as a `Variant`{.docutils .literal} value or returns
`null`{.docutils .literal} if the property doesn\'t exist. You can then
determine whether the property contains an object of the right type
using the `is`{.docutils .literal} keyword, and finally declare a
statically typed variable with the object:

``` literal-block

func _on_body_entered(body: Node2D) -> void:
    var label_variant: Variant = body.get("label")
    if label_variant is Label:
        var label: Label = label_variant
        label.text = name
```
:::
::::::

::: {#cases-where-you-can-t-specify-types .section}
# Cases where you can\'t specify types

To wrap up this introduction, let\'s mention cases where you can\'t use
type hints. This will trigger a **syntax error**.

1.  You can\'t specify the type of individual elements in an array or a
    dictionary:

``` literal-block

var enemies: Array = [$Goblin: Enemy, $Zombie: Enemy]
var character: Dictionary = {
    name: String = "Richard",
    money: int = 1000,
    inventory: Inventory = $Inventory,
}
```

2.  Nested types are not currently supported:

``` literal-block

var teams: Array[Array[Character]] = []
```
:::

::: {#summary .section}
# Summary

Typed GDScript is a powerful tool. It helps you write more structured
code, avoid common errors, and create scalable and reliable systems.
Static types improve GDScript performance and more optimizations are
planned for the future.
:::
::::::::::::::::::::::::::::::
