::::::::: document
  ------------- ------
  github_url:   hide
  ------------- ------

:::::::: {#bool .section}
[]{#class-bool}

# bool

A built-in boolean type.

::: {#description .classref-introduction-group .section}
## Description

The **bool** is a built-in :ref:\`Variant\<class_Variant\>\` type that
may only store one of two values: `true`{.docutils .literal} or
`false`{.docutils .literal}. You can imagine it as a switch that can be
either turned on or off, or as a binary digit that can either be 1 or 0.

Booleans can be directly used in `if`{.docutils .literal}, and other
conditional statements:

All comparison operators return booleans (`==`{.docutils .literal},
`>`{.docutils .literal}, `<=`{.docutils .literal}, etc.). As such, it is
not necessary to compare booleans themselves. You do not need to add
`== true`{.docutils .literal} or `== false`{.docutils .literal}.

Booleans can be combined with the logical operators `and`{.docutils
.literal}, `or`{.docutils .literal}, `not`{.docutils .literal} to create
complex conditions:

**Note:** In modern programming languages, logical operators are
evaluated in order. All remaining conditions are skipped if their result
would have no effect on the final value. This concept is known as
[short-circuit
evaluation](https://en.wikipedia.org/wiki/Short-circuit_evaluation){.reference
.external} and can be useful to avoid evaluating expensive conditions in
some performance-critical cases.

**Note:** By convention, built-in methods and properties that return
booleans are usually defined as yes-no questions, single adjectives, or
similar (:ref:\`String.is_empty()\<class_String_method_is_empty\>\`,
:ref:\`Node.can_process()\<class_Node_method_can_process\>\`,
:ref:\`Camera2D.enabled\<class_Camera2D_property_enabled\>\`, etc.).
:::

::: {#constructors .classref-reftable-group .section}
## Constructors

  ----------------------------- -----------------------------------------------------------------------------------
  :ref:\`bool\<class_bool\>\`   :ref:\`bool\<class_bool_constructor_bool\>\`()
  :ref:\`bool\<class_bool\>\`   :ref:\`bool\<class_bool_constructor_bool\>\`(from: :ref:\`bool\<class_bool\>\`)
  :ref:\`bool\<class_bool\>\`   :ref:\`bool\<class_bool_constructor_bool\>\`(from: :ref:\`float\<class_float\>\`)
  :ref:\`bool\<class_bool\>\`   :ref:\`bool\<class_bool_constructor_bool\>\`(from: :ref:\`int\<class_int\>\`)
  ----------------------------- -----------------------------------------------------------------------------------
:::

::: {#operators .classref-reftable-group .section}
## Operators

  ----------------------------- -------------------------------------------------------------------------------------------
  :ref:\`bool\<class_bool\>\`   :ref:\`operator !=\<class_bool_operator_neq_bool\>\`(right: :ref:\`bool\<class_bool\>\`)
  :ref:\`bool\<class_bool\>\`   :ref:\`operator \\\<\<class_bool_operator_lt_bool\>\`(right: :ref:\`bool\<class_bool\>\`)
  :ref:\`bool\<class_bool\>\`   :ref:\`operator ==\<class_bool_operator_eq_bool\>\`(right: :ref:\`bool\<class_bool\>\`)
  :ref:\`bool\<class_bool\>\`   :ref:\`operator \>\<class_bool_operator_gt_bool\>\`(right: :ref:\`bool\<class_bool\>\`)
  ----------------------------- -------------------------------------------------------------------------------------------
:::

------------------------------------------------------------------------

::: {#constructor-descriptions .classref-descriptions-group .section}
## Constructor Descriptions

:ref:\`bool\<class_bool\>\` **bool**()
:ref:\`🔗\<class_bool_constructor_bool\>\`

Constructs a **bool** set to `false`{.docutils .literal}.

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **bool**(from: :ref:\`bool\<class_bool\>\`)

Constructs a **bool** as a copy of the given **bool**.

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **bool**(from:
:ref:\`float\<class_float\>\`)

Cast a :ref:\`float\<class_float\>\` value to a boolean value. Returns
`false`{.docutils .literal} if `from`{.docutils .literal} is equal to
`0.0`{.docutils .literal} (including [`-0.0`{.docutils
.literal}](.pre)), and `true`{.docutils .literal} for all other values
(including :ref:\`@GDScript.INF\<class_@GDScript_constant_INF\>\` and
:ref:\`@GDScript.NAN\<class_@GDScript_constant_NAN\>\`).

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **bool**(from: :ref:\`int\<class_int\>\`)

Cast an :ref:\`int\<class_int\>\` value to a boolean value. Returns
`false`{.docutils .literal} if `from`{.docutils .literal} is equal to
`0`{.docutils .literal}, and `true`{.docutils .literal} for all other
values.
:::

------------------------------------------------------------------------

::: {#operator-descriptions .classref-descriptions-group .section}
## Operator Descriptions

:ref:\`bool\<class_bool\>\` **operator !=**(right:
:ref:\`bool\<class_bool\>\`) :ref:\`🔗\<class_bool_operator_neq_bool\>\`

Returns `true`{.docutils .literal} if the two booleans are not equal.
That is, one is `true`{.docutils .literal} and the other is
`false`{.docutils .literal}. This operation can be seen as a logical
XOR.

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **operator \<**(right:
:ref:\`bool\<class_bool\>\`) :ref:\`🔗\<class_bool_operator_lt_bool\>\`

Returns `true`{.docutils .literal} if the left operand is
`false`{.docutils .literal} and the right operand is `true`{.docutils
.literal}.

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **operator ==**(right:
:ref:\`bool\<class_bool\>\`) :ref:\`🔗\<class_bool_operator_eq_bool\>\`

Returns `true`{.docutils .literal} if the two booleans are equal. That
is, both are `true`{.docutils .literal} or both are `false`{.docutils
.literal}. This operation can be seen as a logical EQ or XNOR.

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **operator \>**(right:
:ref:\`bool\<class_bool\>\`) :ref:\`🔗\<class_bool_operator_gt_bool\>\`

Returns `true`{.docutils .literal} if the left operand is
`true`{.docutils .literal} and the right operand is `false`{.docutils
.literal}.
:::
::::::::
:::::::::
