::::::::::::: document
  ------------- ------
  github_url:   hide
  ------------- ------

:::::::::::: {#signal .section}
[]{#class-signal}

# Signal

A built-in type representing a signal of an
:ref:\`Object\<class_Object\>\`.

:::: {#description .classref-introduction-group .section}
## Description

**Signal** is a built-in :ref:\`Variant\<class_Variant\>\` type that
represents a signal of an :ref:\`Object\<class_Object\>\` instance. Like
all :ref:\`Variant\<class_Variant\>\` types, it can be stored in
variables and passed to functions. Signals allow all connected
:ref:\`Callable\<class_Callable\>\`s (and by extension their respective
objects) to listen and react to events, without directly referencing one
another. This keeps the code flexible and easier to manage. You can
check whether an :ref:\`Object\<class_Object\>\` has a given signal name
using :ref:\`Object.has_signal()\<class_Object_method_has_signal\>\`.

In GDScript, signals can be declared with the `signal`{.docutils
.literal} keyword. In C#, you may use the `[Signal]`{.docutils .literal}
attribute on a delegate.

Connecting signals is one of the most common operations in Godot and the
API gives many options to do so, which are described further down. The
code block below shows the recommended approach.

**\`\`Object.connect()\`\` or \`\`Signal.connect()\`\`?**

As seen above, the recommended method to connect signals is not
:ref:\`Object.connect()\<class_Object_method_connect\>\`. The code block
below shows the four options for connecting signals, using either this
legacy method or the recommended
:ref:\`connect()\<class_Signal_method_connect\>\`, and using either an
implicit :ref:\`Callable\<class_Callable\>\` or a manually defined one.

While all options have the same outcome (`button`{.docutils .literal}\'s
:ref:\`BaseButton.button_down\<class_BaseButton_signal_button_down\>\`
signal will be connected to `_on_button_down`{.docutils .literal}),
**option 3** offers the best validation: it will print a compile-time
error if either the `button_down`{.docutils .literal} **Signal** or the
`_on_button_down`{.docutils .literal}
:ref:\`Callable\<class_Callable\>\` are not defined. On the other hand,
**option 2** only relies on string names and will only be able to
validate either names at runtime: it will generate an error at runtime
if `"button_down"`{.docutils .literal} is not a signal, or if
`"_on_button_down"`{.docutils .literal} is not a method in the object
`self`{.docutils .literal}. The main reason for using options 1, 2, or 4
would be if you actually need to use strings (e.g. to connect signals
programmatically based on strings read from a configuration file).
Otherwise, option 3 is the recommended (and fastest) method.

**Binding and passing parameters:**

The syntax to bind parameters is through
:ref:\`Callable.bind()\<class_Callable_method_bind\>\`, which returns a
copy of the :ref:\`Callable\<class_Callable\>\` with its parameters
bound.

When calling :ref:\`emit()\<class_Signal_method_emit\>\` or
:ref:\`Object.emit_signal()\<class_Object_method_emit_signal\>\`, the
signal parameters can be also passed. The examples below show the
relationship between these signal parameters and bound parameters.

::: {.admonition .note}
Note

There are notable differences when using this API with C#. See
:ref:\`doc_c_sharp_differences\` for more information.
:::
::::

::: {#tutorials .classref-introduction-group .section}
## Tutorials

- :doc:\`Using Signals \<../getting_started/step_by_step/signals\>\`
- [GDScript
  Basics](../tutorials/scripting/gdscript/gdscript_basics.html#signals){.reference
  .external}
:::

::: {#constructors .classref-reftable-group .section}
## Constructors

  --------------------------------- ----------------------------------------------------------------------------------------------------------------------------------------------
  :ref:\`Signal\<class_Signal\>\`   :ref:\`Signal\<class_Signal_constructor_Signal\>\`()
  :ref:\`Signal\<class_Signal\>\`   :ref:\`Signal\<class_Signal_constructor_Signal\>\`(from: :ref:\`Signal\<class_Signal\>\`)
  :ref:\`Signal\<class_Signal\>\`   :ref:\`Signal\<class_Signal_constructor_Signal\>\`(object: :ref:\`Object\<class_Object\>\`, signal: :ref:\`StringName\<class_StringName\>\`)
  --------------------------------- ----------------------------------------------------------------------------------------------------------------------------------------------
:::

::: {#methods .classref-reftable-group .section}
## Methods

  ----------------------------------------- --------------------------------------------------------------------------------------------------------------------------------------
  :ref:\`int\<class_int\>\`                 :ref:\`connect\<class_Signal_method_connect\>\`(callable: :ref:\`Callable\<class_Callable\>\`, flags: :ref:\`int\<class_int\>\` = 0)
  \|void\|                                  :ref:\`disconnect\<class_Signal_method_disconnect\>\`(callable: :ref:\`Callable\<class_Callable\>\`)
  \|void\|                                  :ref:\`emit\<class_Signal_method_emit\>\`(\...) \|vararg\| \|const\|
  :ref:\`Array\<class_Array\>\`             :ref:\`get_connections\<class_Signal_method_get_connections\>\`() \|const\|
  :ref:\`StringName\<class_StringName\>\`   :ref:\`get_name\<class_Signal_method_get_name\>\`() \|const\|
  :ref:\`Object\<class_Object\>\`           :ref:\`get_object\<class_Signal_method_get_object\>\`() \|const\|
  :ref:\`int\<class_int\>\`                 :ref:\`get_object_id\<class_Signal_method_get_object_id\>\`() \|const\|
  :ref:\`bool\<class_bool\>\`               :ref:\`has_connections\<class_Signal_method_has_connections\>\`() \|const\|
  :ref:\`bool\<class_bool\>\`               :ref:\`is_connected\<class_Signal_method_is_connected\>\`(callable: :ref:\`Callable\<class_Callable\>\`) \|const\|
  :ref:\`bool\<class_bool\>\`               :ref:\`is_null\<class_Signal_method_is_null\>\`() \|const\|
  ----------------------------------------- --------------------------------------------------------------------------------------------------------------------------------------
:::

::: {#operators .classref-reftable-group .section}
## Operators

  ----------------------------- --------------------------------------------------------------------------------------------------
  :ref:\`bool\<class_bool\>\`   :ref:\`operator !=\<class_Signal_operator_neq_Signal\>\`(right: :ref:\`Signal\<class_Signal\>\`)
  :ref:\`bool\<class_bool\>\`   :ref:\`operator ==\<class_Signal_operator_eq_Signal\>\`(right: :ref:\`Signal\<class_Signal\>\`)
  ----------------------------- --------------------------------------------------------------------------------------------------
:::

------------------------------------------------------------------------

::: {#constructor-descriptions .classref-descriptions-group .section}
## Constructor Descriptions

:ref:\`Signal\<class_Signal\>\` **Signal**()
:ref:\`🔗\<class_Signal_constructor_Signal\>\`

Constructs an empty **Signal** with no object nor signal name bound.

------------------------------------------------------------------------

:ref:\`Signal\<class_Signal\>\` **Signal**(from:
:ref:\`Signal\<class_Signal\>\`)

Constructs a **Signal** as a copy of the given **Signal**.

------------------------------------------------------------------------

:ref:\`Signal\<class_Signal\>\` **Signal**(object:
:ref:\`Object\<class_Object\>\`, signal:
:ref:\`StringName\<class_StringName\>\`)

Creates a **Signal** object referencing a signal named
`signal`{.docutils .literal} in the specified `object`{.docutils
.literal}.
:::

------------------------------------------------------------------------

::: {#method-descriptions .classref-descriptions-group .section}
## Method Descriptions

:ref:\`int\<class_int\>\` **connect**(callable:
:ref:\`Callable\<class_Callable\>\`, flags: :ref:\`int\<class_int\>\` =
0) :ref:\`🔗\<class_Signal_method_connect\>\`

Connects this signal to the specified `callable`{.docutils .literal}.
Optional `flags`{.docutils .literal} can be also added to configure the
connection\'s behavior (see
:ref:\`ConnectFlags\<enum_Object_ConnectFlags\>\` constants). You can
provide additional arguments to the connected `callable`{.docutils
.literal} by using
:ref:\`Callable.bind()\<class_Callable_method_bind\>\`.

A signal can only be connected once to the same
:ref:\`Callable\<class_Callable\>\`. If the signal is already connected,
this method returns
:ref:\`@GlobalScope.ERR_INVALID_PARAMETER\<class_@GlobalScope_constant_ERR_INVALID_PARAMETER\>\`
and generates an error, unless the signal is connected with
:ref:\`Object.CONNECT_REFERENCE_COUNTED\<class_Object_constant_CONNECT_REFERENCE_COUNTED\>\`.
To prevent this, use
:ref:\`is_connected()\<class_Signal_method_is_connected\>\` first to
check for existing connections.

``` literal-block

for button in $Buttons.get_children():
    button.pressed.connect(_on_pressed.bind(button))

func _on_pressed(button):
    print(button.name, " was pressed")
```

**Note:** If the `callable`{.docutils .literal}\'s object is freed, the
connection will be lost.

------------------------------------------------------------------------

\|void\| **disconnect**(callable: :ref:\`Callable\<class_Callable\>\`)
:ref:\`🔗\<class_Signal_method_disconnect\>\`

Disconnects this signal from the specified
:ref:\`Callable\<class_Callable\>\`. If the connection does not exist,
generates an error. Use
:ref:\`is_connected()\<class_Signal_method_is_connected\>\` to make sure
that the connection exists.

------------------------------------------------------------------------

\|void\| **emit**(\...) \|vararg\| \|const\|
:ref:\`🔗\<class_Signal_method_emit\>\`

Emits this signal. All :ref:\`Callable\<class_Callable\>\`s connected to
this signal will be triggered. This method supports a variable number of
arguments, so parameters can be passed as a comma separated list.

------------------------------------------------------------------------

:ref:\`Array\<class_Array\>\` **get_connections**() \|const\|
:ref:\`🔗\<class_Signal_method_get_connections\>\`

Returns an :ref:\`Array\<class_Array\>\` of connections for this signal.
Each connection is represented as a
:ref:\`Dictionary\<class_Dictionary\>\` that contains three entries:

- `signal`{.docutils .literal} is a reference to this signal;
- `callable`{.docutils .literal} is a reference to the connected
  :ref:\`Callable\<class_Callable\>\`;
- `flags`{.docutils .literal} is a combination of
  :ref:\`ConnectFlags\<enum_Object_ConnectFlags\>\`.

------------------------------------------------------------------------

:ref:\`StringName\<class_StringName\>\` **get_name**() \|const\|
:ref:\`🔗\<class_Signal_method_get_name\>\`

Returns the name of this signal.

------------------------------------------------------------------------

:ref:\`Object\<class_Object\>\` **get_object**() \|const\|
:ref:\`🔗\<class_Signal_method_get_object\>\`

Returns the object emitting this signal.

------------------------------------------------------------------------

:ref:\`int\<class_int\>\` **get_object_id**() \|const\|
:ref:\`🔗\<class_Signal_method_get_object_id\>\`

Returns the ID of the object emitting this signal (see
:ref:\`Object.get_instance_id()\<class_Object_method_get_instance_id\>\`).

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **has_connections**() \|const\|
:ref:\`🔗\<class_Signal_method_has_connections\>\`

Returns `true`{.docutils .literal} if any
:ref:\`Callable\<class_Callable\>\` is connected to this signal.

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **is_connected**(callable:
:ref:\`Callable\<class_Callable\>\`) \|const\|
:ref:\`🔗\<class_Signal_method_is_connected\>\`

Returns `true`{.docutils .literal} if the specified
:ref:\`Callable\<class_Callable\>\` is connected to this signal.

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **is_null**() \|const\|
:ref:\`🔗\<class_Signal_method_is_null\>\`

Returns `true`{.docutils .literal} if this **Signal** has no object and
the signal name is empty. Equivalent to `signal == Signal()`{.docutils
.literal}.
:::

------------------------------------------------------------------------

::: {#operator-descriptions .classref-descriptions-group .section}
## Operator Descriptions

:ref:\`bool\<class_bool\>\` **operator !=**(right:
:ref:\`Signal\<class_Signal\>\`)
:ref:\`🔗\<class_Signal_operator_neq_Signal\>\`

Returns `true`{.docutils .literal} if the signals do not share the same
object and name.

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **operator ==**(right:
:ref:\`Signal\<class_Signal\>\`)
:ref:\`🔗\<class_Signal_operator_eq_Signal\>\`

Returns `true`{.docutils .literal} if both signals share the same object
and name.
:::
::::::::::::
:::::::::::::
