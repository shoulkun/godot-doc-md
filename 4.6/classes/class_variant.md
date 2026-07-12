::::::: document
  ------------- ------
  github_url:   hide
  ------------- ------

:::::: {#variant .section}
[]{#class-variant}

# Variant

The most important data type in Godot.

:::: {#description .classref-introduction-group .section}
## Description

In computer programming, a Variant class is a class that is designed to
store a variety of other types. Dynamic programming languages like PHP,
Lua, JavaScript and GDScript like to use them to store variables\' data
on the backend. With these Variants, properties are able to change value
types freely.

Godot tracks all scripting API variables within Variants. Without even
realizing it, you use Variants all the time. When a particular language
enforces its own rules for keeping data typed, then that language is
applying its own custom logic over the base Variant scripting API.

- GDScript automatically wrap values in them. It keeps all data in plain
  Variants by default and then optionally enforces custom static typing
  rules on variable types.
- C# is statically typed, but uses its own implementation of the Variant
  type in place of Godot\'s **Variant** class when it needs to represent
  a dynamic value. C# Variant can be assigned any compatible type
  implicitly but converting requires an explicit cast.

The global
:ref:\`@GlobalScope.typeof()\<class_@GlobalScope_method_typeof\>\`
function returns the enumerated value of the Variant type stored in the
current variable (see
:ref:\`Variant.Type\<enum_@GlobalScope_Variant.Type\>\`).

A Variant takes up only 20 bytes and can store almost any engine
datatype inside of it. Variants are rarely used to hold information for
long periods of time. Instead, they are used mainly for communication,
editing, serialization and moving data around.

Godot has specifically invested in making its Variant class as flexible
as possible; so much so that it is used for a multitude of operations to
facilitate communication between all of Godot\'s systems.

A Variant:

- Can store almost any datatype.
- Can perform operations between many variants. GDScript uses Variant as
  its atomic/native datatype.
- Can be hashed, so it can be compared quickly to other variants.
- Can be used to convert safely between datatypes.
- Can be used to abstract calling methods and their arguments. Godot
  exports all its functions through variants.
- Can be used to defer calls or move data between threads.
- Can be serialized as binary and stored to disk, or transferred via
  network.
- Can be serialized to text and use it for printing values and editable
  settings.
- Can work as an exported property, so the editor can edit it
  universally.
- Can be used for dictionaries, arrays, parsers, etc.

**Containers (Array and Dictionary):** Both are implemented using
variants. A :ref:\`Dictionary\<class_Dictionary\>\` can match any
datatype used as key to any other datatype. An
:ref:\`Array\<class_Array\>\` just holds an array of Variants. Of
course, a Variant can also hold a
:ref:\`Dictionary\<class_Dictionary\>\` and an
:ref:\`Array\<class_Array\>\` inside, making it even more flexible.

Modifications to a container will modify all references to it. A
:ref:\`Mutex\<class_Mutex\>\` should be created to lock it if
multi-threaded access is desired.

::: {.admonition .note}
Note

There are notable differences when using this API with C#. See
:ref:\`doc_c_sharp_differences\` for more information.
:::
::::

::: {#tutorials .classref-introduction-group .section}
## Tutorials

- :doc:\`Variant class introduction
  \<../engine_details/architecture/variant_class\>\`
:::
::::::
:::::::
