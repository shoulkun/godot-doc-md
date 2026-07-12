:::::::::::: document
  ------------- ------
  github_url:   hide
  ------------- ------

::::::::::: {#callable .section}
[]{#class-callable}

# Callable

A built-in type representing a method or a standalone function.

:::: {#description .classref-introduction-group .section}
## Description

**Callable** is a built-in :ref:\`Variant\<class_Variant\>\` type that
represents a function. It can either be a method within an
:ref:\`Object\<class_Object\>\` instance, or a custom callable used for
different purposes (see
:ref:\`is_custom()\<class_Callable_method_is_custom\>\`). Like all
:ref:\`Variant\<class_Variant\>\` types, it can be stored in variables
and passed to other functions. It is most commonly used for signal
callbacks.

In GDScript, it\'s possible to create lambda functions within a method.
Lambda functions are custom callables that are not associated with an
:ref:\`Object\<class_Object\>\` instance. Optionally, lambda functions
can also be named. The name will be displayed in the debugger, or when
calling :ref:\`get_method()\<class_Callable_method_get_method\>\`.

``` literal-block

func _init():
    var my_lambda = func (message):
        print(message)

    # Prints "Hello everyone!"
    my_lambda.call("Hello everyone!")

    # Prints "Attack!", when the button_pressed signal is emitted.
    button_pressed.connect(func(): print("Attack!"))
```

In GDScript, you can access methods and global functions as
**Callable**s:

``` literal-block

tween.tween_callback(node.queue_free)  # Object methods.
tween.tween_callback(array.clear)  # Methods of built-in types.
tween.tween_callback(print.bind("Test"))  # Global functions.
```

**Note:** :ref:\`Dictionary\<class_Dictionary\>\` does not support the
above due to ambiguity with keys.

``` literal-block

var dictionary = { "hello": "world" }

# This will not work, `clear` is treated as a key.
tween.tween_callback(dictionary.clear)

# This will work.
tween.tween_callback(Callable.create(dictionary, "clear"))
```

::: {.admonition .note}
Note

There are notable differences when using this API with C#. See
:ref:\`doc_c_sharp_differences\` for more information.
:::
::::

::: {#constructors .classref-reftable-group .section}
## Constructors

  ------------------------------------- ----------------------------------------------------------------------------------------------------------------------------------------------------
  :ref:\`Callable\<class_Callable\>\`   :ref:\`Callable\<class_Callable_constructor_Callable\>\`()
  :ref:\`Callable\<class_Callable\>\`   :ref:\`Callable\<class_Callable_constructor_Callable\>\`(from: :ref:\`Callable\<class_Callable\>\`)
  :ref:\`Callable\<class_Callable\>\`   :ref:\`Callable\<class_Callable_constructor_Callable\>\`(object: :ref:\`Object\<class_Object\>\`, method: :ref:\`StringName\<class_StringName\>\`)
  ------------------------------------- ----------------------------------------------------------------------------------------------------------------------------------------------------
:::

::: {#methods .classref-reftable-group .section}
## Methods

  ----------------------------------------- ---------------------------------------------------------------------------------------------------------------------------------------------------------
  :ref:\`Callable\<class_Callable\>\`       :ref:\`bind\<class_Callable_method_bind\>\`(\...) \|vararg\| \|const\|
  :ref:\`Callable\<class_Callable\>\`       :ref:\`bindv\<class_Callable_method_bindv\>\`(arguments: :ref:\`Array\<class_Array\>\`)
  :ref:\`Variant\<class_Variant\>\`         :ref:\`call\<class_Callable_method_call\>\`(\...) \|vararg\| \|const\|
  \|void\|                                  :ref:\`call_deferred\<class_Callable_method_call_deferred\>\`(\...) \|vararg\| \|const\|
  :ref:\`Variant\<class_Variant\>\`         :ref:\`callv\<class_Callable_method_callv\>\`(arguments: :ref:\`Array\<class_Array\>\`) \|const\|
  :ref:\`Callable\<class_Callable\>\`       :ref:\`create\<class_Callable_method_create\>\`(variant: :ref:\`Variant\<class_Variant\>\`, method: :ref:\`StringName\<class_StringName\>\`) \|static\|
  :ref:\`int\<class_int\>\`                 :ref:\`get_argument_count\<class_Callable_method_get_argument_count\>\`() \|const\|
  :ref:\`Array\<class_Array\>\`             :ref:\`get_bound_arguments\<class_Callable_method_get_bound_arguments\>\`() \|const\|
  :ref:\`int\<class_int\>\`                 :ref:\`get_bound_arguments_count\<class_Callable_method_get_bound_arguments_count\>\`() \|const\|
  :ref:\`StringName\<class_StringName\>\`   :ref:\`get_method\<class_Callable_method_get_method\>\`() \|const\|
  :ref:\`Object\<class_Object\>\`           :ref:\`get_object\<class_Callable_method_get_object\>\`() \|const\|
  :ref:\`int\<class_int\>\`                 :ref:\`get_object_id\<class_Callable_method_get_object_id\>\`() \|const\|
  :ref:\`int\<class_int\>\`                 :ref:\`get_unbound_arguments_count\<class_Callable_method_get_unbound_arguments_count\>\`() \|const\|
  :ref:\`int\<class_int\>\`                 :ref:\`hash\<class_Callable_method_hash\>\`() \|const\|
  :ref:\`bool\<class_bool\>\`               :ref:\`is_custom\<class_Callable_method_is_custom\>\`() \|const\|
  :ref:\`bool\<class_bool\>\`               :ref:\`is_null\<class_Callable_method_is_null\>\`() \|const\|
  :ref:\`bool\<class_bool\>\`               :ref:\`is_standard\<class_Callable_method_is_standard\>\`() \|const\|
  :ref:\`bool\<class_bool\>\`               :ref:\`is_valid\<class_Callable_method_is_valid\>\`() \|const\|
  \|void\|                                  :ref:\`rpc\<class_Callable_method_rpc\>\`(\...) \|vararg\| \|const\|
  \|void\|                                  :ref:\`rpc_id\<class_Callable_method_rpc_id\>\`(peer_id: :ref:\`int\<class_int\>\`, \...) \|vararg\| \|const\|
  :ref:\`Callable\<class_Callable\>\`       :ref:\`unbind\<class_Callable_method_unbind\>\`(argcount: :ref:\`int\<class_int\>\`) \|const\|
  ----------------------------------------- ---------------------------------------------------------------------------------------------------------------------------------------------------------
:::

::: {#operators .classref-reftable-group .section}
## Operators

  ----------------------------- ----------------------------------------------------------------------------------------------------------
  :ref:\`bool\<class_bool\>\`   :ref:\`operator !=\<class_Callable_operator_neq_Callable\>\`(right: :ref:\`Callable\<class_Callable\>\`)
  :ref:\`bool\<class_bool\>\`   :ref:\`operator ==\<class_Callable_operator_eq_Callable\>\`(right: :ref:\`Callable\<class_Callable\>\`)
  ----------------------------- ----------------------------------------------------------------------------------------------------------
:::

------------------------------------------------------------------------

::: {#constructor-descriptions .classref-descriptions-group .section}
## Constructor Descriptions

:ref:\`Callable\<class_Callable\>\` **Callable**()
:ref:\`🔗\<class_Callable_constructor_Callable\>\`

Constructs an empty **Callable**, with no object nor method bound.

------------------------------------------------------------------------

:ref:\`Callable\<class_Callable\>\` **Callable**(from:
:ref:\`Callable\<class_Callable\>\`)

Constructs a **Callable** as a copy of the given **Callable**.

------------------------------------------------------------------------

:ref:\`Callable\<class_Callable\>\` **Callable**(object:
:ref:\`Object\<class_Object\>\`, method:
:ref:\`StringName\<class_StringName\>\`)

Creates a new **Callable** for the method named `method`{.docutils
.literal} in the specified `object`{.docutils .literal}.

**Note:** For methods of built-in :ref:\`Variant\<class_Variant\>\`
types, use :ref:\`create()\<class_Callable_method_create\>\` instead.
:::

------------------------------------------------------------------------

::: {#method-descriptions .classref-descriptions-group .section}
## Method Descriptions

:ref:\`Callable\<class_Callable\>\` **bind**(\...) \|vararg\| \|const\|
:ref:\`🔗\<class_Callable_method_bind\>\`

Returns a copy of this **Callable** with one or more arguments bound.
When called, the bound arguments are passed *after* the arguments
supplied by :ref:\`call()\<class_Callable_method_call\>\`. See also
:ref:\`unbind()\<class_Callable_method_unbind\>\`.

**Note:** When this method is chained with other similar methods, the
order in which the argument list is modified is read from right to left.

------------------------------------------------------------------------

:ref:\`Callable\<class_Callable\>\` **bindv**(arguments:
:ref:\`Array\<class_Array\>\`)
:ref:\`🔗\<class_Callable_method_bindv\>\`

Returns a copy of this **Callable** with one or more arguments bound,
reading them from an array. When called, the bound arguments are passed
*after* the arguments supplied by
:ref:\`call()\<class_Callable_method_call\>\`. See also
:ref:\`unbind()\<class_Callable_method_unbind\>\`.

**Note:** When this method is chained with other similar methods, the
order in which the argument list is modified is read from right to left.

------------------------------------------------------------------------

:ref:\`Variant\<class_Variant\>\` **call**(\...) \|vararg\| \|const\|
:ref:\`🔗\<class_Callable_method_call\>\`

Calls the method represented by this **Callable**. Arguments can be
passed and should match the method\'s signature.

------------------------------------------------------------------------

\|void\| **call_deferred**(\...) \|vararg\| \|const\|
:ref:\`🔗\<class_Callable_method_call_deferred\>\`

Calls the method represented by this **Callable** in deferred mode, i.e.
at the end of the current frame. Arguments can be passed and should
match the method\'s signature.

**Note:** Deferred calls are processed at idle time. Idle time happens
mainly at the end of process and physics frames. In it, deferred calls
will be run until there are none left, which means you can defer calls
from other deferred calls and they\'ll still be run in the current idle
time cycle. This means you should not call a method deferred from itself
(or from a method called by it), as this causes infinite recursion the
same way as if you had called the method directly.

See also
:ref:\`Object.call_deferred()\<class_Object_method_call_deferred\>\`.

------------------------------------------------------------------------

:ref:\`Variant\<class_Variant\>\` **callv**(arguments:
:ref:\`Array\<class_Array\>\`) \|const\|
:ref:\`🔗\<class_Callable_method_callv\>\`

Calls the method represented by this **Callable**. Unlike
:ref:\`call()\<class_Callable_method_call\>\`, this method expects all
arguments to be contained inside the `arguments`{.docutils .literal}
:ref:\`Array\<class_Array\>\`.

------------------------------------------------------------------------

:ref:\`Callable\<class_Callable\>\` **create**(variant:
:ref:\`Variant\<class_Variant\>\`, method:
:ref:\`StringName\<class_StringName\>\`) \|static\|
:ref:\`🔗\<class_Callable_method_create\>\`

Creates a new **Callable** for the method named `method`{.docutils
.literal} in the specified `variant`{.docutils .literal}. To represent a
method of a built-in :ref:\`Variant\<class_Variant\>\` type, a custom
callable is used (see
:ref:\`is_custom()\<class_Callable_method_is_custom\>\`). If
`variant`{.docutils .literal} is :ref:\`Object\<class_Object\>\`, then a
standard callable will be created instead.

**Note:** This method is always necessary for the
:ref:\`Dictionary\<class_Dictionary\>\` type, as property syntax is used
to access its entries. You may also use this method when
`variant`{.docutils .literal}\'s type is not known in advance (for
polymorphism).

------------------------------------------------------------------------

:ref:\`int\<class_int\>\` **get_argument_count**() \|const\|
:ref:\`🔗\<class_Callable_method_get_argument_count\>\`

Returns the total number of arguments this **Callable** should take,
including optional arguments. This means that any arguments bound with
:ref:\`bind()\<class_Callable_method_bind\>\` are *subtracted* from the
result, and any arguments unbound with
:ref:\`unbind()\<class_Callable_method_unbind\>\` are *added* to the
result.

------------------------------------------------------------------------

:ref:\`Array\<class_Array\>\` **get_bound_arguments**() \|const\|
:ref:\`🔗\<class_Callable_method_get_bound_arguments\>\`

Returns the array of arguments bound via successive
:ref:\`bind()\<class_Callable_method_bind\>\` or
:ref:\`unbind()\<class_Callable_method_unbind\>\` calls. These arguments
will be added *after* the arguments passed to the call, from which
:ref:\`get_unbound_arguments_count()\<class_Callable_method_get_unbound_arguments_count\>\`
arguments on the right have been previously excluded.

``` literal-block

func get_effective_arguments(callable, call_args):
    assert(call_args.size() - callable.get_unbound_arguments_count() >= 0)
    var result = call_args.slice(0, call_args.size() - callable.get_unbound_arguments_count())
    result.append_array(callable.get_bound_arguments())
    return result
```

------------------------------------------------------------------------

:ref:\`int\<class_int\>\` **get_bound_arguments_count**() \|const\|
:ref:\`🔗\<class_Callable_method_get_bound_arguments_count\>\`

Returns the total amount of arguments bound via successive
:ref:\`bind()\<class_Callable_method_bind\>\` or
:ref:\`unbind()\<class_Callable_method_unbind\>\` calls. This is the
same as the size of the array returned by
:ref:\`get_bound_arguments()\<class_Callable_method_get_bound_arguments\>\`.
See
:ref:\`get_bound_arguments()\<class_Callable_method_get_bound_arguments\>\`
for details.

**Note:** The
:ref:\`get_bound_arguments_count()\<class_Callable_method_get_bound_arguments_count\>\`
and
:ref:\`get_unbound_arguments_count()\<class_Callable_method_get_unbound_arguments_count\>\`
methods can both return positive values.

------------------------------------------------------------------------

:ref:\`StringName\<class_StringName\>\` **get_method**() \|const\|
:ref:\`🔗\<class_Callable_method_get_method\>\`

Returns the name of the method represented by this **Callable**. If the
callable is a GDScript lambda function, returns the function\'s name or
`"<anonymous lambda>"`{.docutils .literal}.

------------------------------------------------------------------------

:ref:\`Object\<class_Object\>\` **get_object**() \|const\|
:ref:\`🔗\<class_Callable_method_get_object\>\`

Returns the object on which this **Callable** is called.

------------------------------------------------------------------------

:ref:\`int\<class_int\>\` **get_object_id**() \|const\|
:ref:\`🔗\<class_Callable_method_get_object_id\>\`

Returns the ID of this **Callable**\'s object (see
:ref:\`Object.get_instance_id()\<class_Object_method_get_instance_id\>\`).

------------------------------------------------------------------------

:ref:\`int\<class_int\>\` **get_unbound_arguments_count**() \|const\|
:ref:\`🔗\<class_Callable_method_get_unbound_arguments_count\>\`

Returns the total amount of arguments unbound via successive
:ref:\`bind()\<class_Callable_method_bind\>\` or
:ref:\`unbind()\<class_Callable_method_unbind\>\` calls. See
:ref:\`get_bound_arguments()\<class_Callable_method_get_bound_arguments\>\`
for details.

**Note:** The
:ref:\`get_bound_arguments_count()\<class_Callable_method_get_bound_arguments_count\>\`
and
:ref:\`get_unbound_arguments_count()\<class_Callable_method_get_unbound_arguments_count\>\`
methods can both return positive values.

------------------------------------------------------------------------

:ref:\`int\<class_int\>\` **hash**() \|const\|
:ref:\`🔗\<class_Callable_method_hash\>\`

Returns the 32-bit hash value of this **Callable**\'s object.

**Note:** **Callable**s with equal content will always produce identical
hash values. However, the reverse is not true. Returning identical hash
values does *not* imply the callables are equal, because different
callables can have identical hash values due to hash collisions. The
engine uses a 32-bit hash algorithm for
:ref:\`hash()\<class_Callable_method_hash\>\`.

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **is_custom**() \|const\|
:ref:\`🔗\<class_Callable_method_is_custom\>\`

Returns `true`{.docutils .literal} if this **Callable** is a custom
callable. Custom callables are used:

- for binding/unbinding arguments (see
  :ref:\`bind()\<class_Callable_method_bind\>\` and
  :ref:\`unbind()\<class_Callable_method_unbind\>\`);
- for representing methods of built-in :ref:\`Variant\<class_Variant\>\`
  types (see :ref:\`create()\<class_Callable_method_create\>\`);
- for representing global, lambda, and RPC functions in GDScript;
- for other purposes in the core, GDExtension, and C#.

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **is_null**() \|const\|
:ref:\`🔗\<class_Callable_method_is_null\>\`

Returns `true`{.docutils .literal} if this **Callable** has no target to
call the method on. Equivalent to `callable == Callable()`{.docutils
.literal}.

**Note:** This is *not* the same as `not is_valid()`{.docutils .literal}
and using `not is_null()`{.docutils .literal} will *not* guarantee that
this callable can be called. Use
:ref:\`is_valid()\<class_Callable_method_is_valid\>\` instead.

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **is_standard**() \|const\|
:ref:\`🔗\<class_Callable_method_is_standard\>\`

Returns `true`{.docutils .literal} if this **Callable** is a standard
callable. This method is the opposite of
:ref:\`is_custom()\<class_Callable_method_is_custom\>\`. Returns
`false`{.docutils .literal} if this callable is a lambda function.

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **is_valid**() \|const\|
:ref:\`🔗\<class_Callable_method_is_valid\>\`

Returns `true`{.docutils .literal} if the callable\'s object exists and
has a valid method name assigned, or is a custom callable.

------------------------------------------------------------------------

\|void\| **rpc**(\...) \|vararg\| \|const\|
:ref:\`🔗\<class_Callable_method_rpc\>\`

Perform an RPC (Remote Procedure Call) on all connected peers. This is
used for multiplayer and is normally not available, unless the function
being called has been marked as *RPC* (using
:ref:\`@GDScript.@rpc\<class_@GDScript_annotation_@rpc\>\` or
:ref:\`Node.rpc_config()\<class_Node_method_rpc_config\>\`). Calling
this method on unsupported functions will result in an error. See
:ref:\`Node.rpc()\<class_Node_method_rpc\>\`.

------------------------------------------------------------------------

\|void\| **rpc_id**(peer_id: :ref:\`int\<class_int\>\`, \...) \|vararg\|
\|const\| :ref:\`🔗\<class_Callable_method_rpc_id\>\`

Perform an RPC (Remote Procedure Call) on a specific peer ID (see
multiplayer documentation for reference). This is used for multiplayer
and is normally not available unless the function being called has been
marked as *RPC* (using
:ref:\`@GDScript.@rpc\<class_@GDScript_annotation_@rpc\>\` or
:ref:\`Node.rpc_config()\<class_Node_method_rpc_config\>\`). Calling
this method on unsupported functions will result in an error. See
:ref:\`Node.rpc_id()\<class_Node_method_rpc_id\>\`.

------------------------------------------------------------------------

:ref:\`Callable\<class_Callable\>\` **unbind**(argcount:
:ref:\`int\<class_int\>\`) \|const\|
:ref:\`🔗\<class_Callable_method_unbind\>\`

Returns a copy of this **Callable** with a number of arguments unbound.
In other words, when the new callable is called the last few arguments
supplied by the user are ignored, according to `argcount`{.docutils
.literal}. The remaining arguments are passed to the callable. This
allows to use the original callable in a context that attempts to pass
more arguments than this callable can handle, e.g. a signal with a fixed
number of arguments. See also
:ref:\`bind()\<class_Callable_method_bind\>\`.

**Note:** When this method is chained with other similar methods, the
order in which the argument list is modified is read from right to left.

``` literal-block

func _ready():
    foo.unbind(1).call(1, 2) # Calls foo(1).
    foo.bind(3, 4).unbind(1).call(1, 2) # Calls foo(1, 3, 4), note that it does not change the arguments from bind.
```
:::

------------------------------------------------------------------------

::: {#operator-descriptions .classref-descriptions-group .section}
## Operator Descriptions

:ref:\`bool\<class_bool\>\` **operator !=**(right:
:ref:\`Callable\<class_Callable\>\`)
:ref:\`🔗\<class_Callable_operator_neq_Callable\>\`

Returns `true`{.docutils .literal} if both **Callable**s invoke
different targets.

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **operator ==**(right:
:ref:\`Callable\<class_Callable\>\`)
:ref:\`🔗\<class_Callable_operator_eq_Callable\>\`

Returns `true`{.docutils .literal} if both **Callable**s invoke the same
custom target.
:::
:::::::::::
::::::::::::
