::::::::: document
  ------------- ------
  github_url:   hide
  ------------- ------

:::::::: {#int .section}
[]{#class-int}

# int

A built-in type for integers.

::: {#description .classref-introduction-group .section}
## Description

Signed 64-bit integer type. This means that it can take values from
[`-2^63`{.docutils .literal}](.pre) to `2^63 - 1`{.docutils .literal},
i.e. from [`-9223372036854775808`{.docutils .literal}](.pre) to
`9223372036854775807`{.docutils .literal}. When it exceeds these bounds,
it will wrap around.

**int**s can be automatically converted to
:ref:\`float\<class_float\>\`s when necessary, for example when passing
them as arguments in functions. The :ref:\`float\<class_float\>\` will
be as close to the original integer as possible.

Likewise, :ref:\`float\<class_float\>\`s can be automatically converted
into **int**s. This will truncate the :ref:\`float\<class_float\>\`,
discarding anything after the floating-point.

**Note:** In a boolean context, an **int** will evaluate to
`false`{.docutils .literal} if it equals `0`{.docutils .literal}, and to
`true`{.docutils .literal} otherwise.

You can use the `0b`{.docutils .literal} literal for binary
representation, the `0x`{.docutils .literal} literal for hexadecimal
representation, and the `_`{.docutils .literal} symbol to separate long
numbers and improve readability.
:::

::: {#constructors .classref-reftable-group .section}
## Constructors

  --------------------------- ----------------------------------------------------------------------------------
  :ref:\`int\<class_int\>\`   :ref:\`int\<class_int_constructor_int\>\`()
  :ref:\`int\<class_int\>\`   :ref:\`int\<class_int_constructor_int\>\`(from: :ref:\`int\<class_int\>\`)
  :ref:\`int\<class_int\>\`   :ref:\`int\<class_int_constructor_int\>\`(from: :ref:\`String\<class_String\>\`)
  :ref:\`int\<class_int\>\`   :ref:\`int\<class_int_constructor_int\>\`(from: :ref:\`bool\<class_bool\>\`)
  :ref:\`int\<class_int\>\`   :ref:\`int\<class_int_constructor_int\>\`(from: :ref:\`float\<class_float\>\`)
  --------------------------- ----------------------------------------------------------------------------------
:::

::: {#operators .classref-reftable-group .section}
## Operators

  ----------------------------------------- -----------------------------------------------------------------------------------------------------------
  :ref:\`bool\<class_bool\>\`               :ref:\`operator !=\<class_int_operator_neq_float\>\`(right: :ref:\`float\<class_float\>\`)
  :ref:\`bool\<class_bool\>\`               :ref:\`operator !=\<class_int_operator_neq_int\>\`(right: :ref:\`int\<class_int\>\`)
  :ref:\`int\<class_int\>\`                 :ref:\`operator %\<class_int_operator_mod_int\>\`(right: :ref:\`int\<class_int\>\`)
  :ref:\`int\<class_int\>\`                 :ref:\`operator &\<class_int_operator_bwand_int\>\`(right: :ref:\`int\<class_int\>\`)
  :ref:\`Color\<class_Color\>\`             :ref:\`operator \*\<class_int_operator_mul_Color\>\`(right: :ref:\`Color\<class_Color\>\`)
  :ref:\`Quaternion\<class_Quaternion\>\`   :ref:\`operator \*\<class_int_operator_mul_Quaternion\>\`(right: :ref:\`Quaternion\<class_Quaternion\>\`)
  :ref:\`Vector2\<class_Vector2\>\`         :ref:\`operator \*\<class_int_operator_mul_Vector2\>\`(right: :ref:\`Vector2\<class_Vector2\>\`)
  :ref:\`Vector2i\<class_Vector2i\>\`       :ref:\`operator \*\<class_int_operator_mul_Vector2i\>\`(right: :ref:\`Vector2i\<class_Vector2i\>\`)
  :ref:\`Vector3\<class_Vector3\>\`         :ref:\`operator \*\<class_int_operator_mul_Vector3\>\`(right: :ref:\`Vector3\<class_Vector3\>\`)
  :ref:\`Vector3i\<class_Vector3i\>\`       :ref:\`operator \*\<class_int_operator_mul_Vector3i\>\`(right: :ref:\`Vector3i\<class_Vector3i\>\`)
  :ref:\`Vector4\<class_Vector4\>\`         :ref:\`operator \*\<class_int_operator_mul_Vector4\>\`(right: :ref:\`Vector4\<class_Vector4\>\`)
  :ref:\`Vector4i\<class_Vector4i\>\`       :ref:\`operator \*\<class_int_operator_mul_Vector4i\>\`(right: :ref:\`Vector4i\<class_Vector4i\>\`)
  :ref:\`float\<class_float\>\`             :ref:\`operator \*\<class_int_operator_mul_float\>\`(right: :ref:\`float\<class_float\>\`)
  :ref:\`int\<class_int\>\`                 :ref:\`operator \*\<class_int_operator_mul_int\>\`(right: :ref:\`int\<class_int\>\`)
  :ref:\`float\<class_float\>\`             :ref:\`operator \*\*\<class_int_operator_pow_float\>\`(right: :ref:\`float\<class_float\>\`)
  :ref:\`int\<class_int\>\`                 :ref:\`operator \*\*\<class_int_operator_pow_int\>\`(right: :ref:\`int\<class_int\>\`)
  :ref:\`float\<class_float\>\`             :ref:\`operator +\<class_int_operator_sum_float\>\`(right: :ref:\`float\<class_float\>\`)
  :ref:\`int\<class_int\>\`                 :ref:\`operator +\<class_int_operator_sum_int\>\`(right: :ref:\`int\<class_int\>\`)
  :ref:\`float\<class_float\>\`             :ref:\`operator -\<class_int_operator_dif_float\>\`(right: :ref:\`float\<class_float\>\`)
  :ref:\`int\<class_int\>\`                 :ref:\`operator -\<class_int_operator_dif_int\>\`(right: :ref:\`int\<class_int\>\`)
  :ref:\`float\<class_float\>\`             :ref:\`operator /\<class_int_operator_div_float\>\`(right: :ref:\`float\<class_float\>\`)
  :ref:\`int\<class_int\>\`                 :ref:\`operator /\<class_int_operator_div_int\>\`(right: :ref:\`int\<class_int\>\`)
  :ref:\`bool\<class_bool\>\`               :ref:\`operator \\\<\<class_int_operator_lt_float\>\`(right: :ref:\`float\<class_float\>\`)
  :ref:\`bool\<class_bool\>\`               :ref:\`operator \\\<\<class_int_operator_lt_int\>\`(right: :ref:\`int\<class_int\>\`)
  :ref:\`int\<class_int\>\`                 :ref:\`operator \\\<\\\<\<class_int_operator_bwsl_int\>\`(right: :ref:\`int\<class_int\>\`)
  :ref:\`bool\<class_bool\>\`               :ref:\`operator \\\<=\<class_int_operator_lte_float\>\`(right: :ref:\`float\<class_float\>\`)
  :ref:\`bool\<class_bool\>\`               :ref:\`operator \\\<=\<class_int_operator_lte_int\>\`(right: :ref:\`int\<class_int\>\`)
  :ref:\`bool\<class_bool\>\`               :ref:\`operator ==\<class_int_operator_eq_float\>\`(right: :ref:\`float\<class_float\>\`)
  :ref:\`bool\<class_bool\>\`               :ref:\`operator ==\<class_int_operator_eq_int\>\`(right: :ref:\`int\<class_int\>\`)
  :ref:\`bool\<class_bool\>\`               :ref:\`operator \>\<class_int_operator_gt_float\>\`(right: :ref:\`float\<class_float\>\`)
  :ref:\`bool\<class_bool\>\`               :ref:\`operator \>\<class_int_operator_gt_int\>\`(right: :ref:\`int\<class_int\>\`)
  :ref:\`bool\<class_bool\>\`               :ref:\`operator \>=\<class_int_operator_gte_float\>\`(right: :ref:\`float\<class_float\>\`)
  :ref:\`bool\<class_bool\>\`               :ref:\`operator \>=\<class_int_operator_gte_int\>\`(right: :ref:\`int\<class_int\>\`)
  :ref:\`int\<class_int\>\`                 :ref:\`operator \>\>\<class_int_operator_bwsr_int\>\`(right: :ref:\`int\<class_int\>\`)
  :ref:\`int\<class_int\>\`                 :ref:\`operator \^\<class_int_operator_bwxor_int\>\`(right: :ref:\`int\<class_int\>\`)
  :ref:\`int\<class_int\>\`                 :ref:\`operator unary+\<class_int_operator_unplus\>\`()
  :ref:\`int\<class_int\>\`                 :ref:\`operator unary-\<class_int_operator_unminus\>\`()
  :ref:\`int\<class_int\>\`                 :ref:\`operator \|\<class_int_operator_bwor_int\>\`(right: :ref:\`int\<class_int\>\`)
  :ref:\`int\<class_int\>\`                 :ref:\`operator \~\<class_int_operator_bwnot\>\`()
  ----------------------------------------- -----------------------------------------------------------------------------------------------------------
:::

------------------------------------------------------------------------

::: {#constructor-descriptions .classref-descriptions-group .section}
## Constructor Descriptions

:ref:\`int\<class_int\>\` **int**()
:ref:\`🔗\<class_int_constructor_int\>\`

Constructs an **int** set to `0`{.docutils .literal}.

------------------------------------------------------------------------

:ref:\`int\<class_int\>\` **int**(from: :ref:\`int\<class_int\>\`)

Constructs an **int** as a copy of the given **int**.

------------------------------------------------------------------------

:ref:\`int\<class_int\>\` **int**(from: :ref:\`String\<class_String\>\`)

Constructs a new **int** from a :ref:\`String\<class_String\>\`,
following the same rules as
:ref:\`String.to_int()\<class_String_method_to_int\>\`.

------------------------------------------------------------------------

:ref:\`int\<class_int\>\` **int**(from: :ref:\`bool\<class_bool\>\`)

Constructs a new **int** from a :ref:\`bool\<class_bool\>\`.
`true`{.docutils .literal} is converted to `1`{.docutils .literal} and
`false`{.docutils .literal} is converted to `0`{.docutils .literal}.

------------------------------------------------------------------------

:ref:\`int\<class_int\>\` **int**(from: :ref:\`float\<class_float\>\`)

Constructs a new **int** from a :ref:\`float\<class_float\>\`. This will
truncate the :ref:\`float\<class_float\>\`, discarding anything after
the floating point.
:::

------------------------------------------------------------------------

::: {#operator-descriptions .classref-descriptions-group .section}
## Operator Descriptions

:ref:\`bool\<class_bool\>\` **operator !=**(right:
:ref:\`float\<class_float\>\`)
:ref:\`🔗\<class_int_operator_neq_float\>\`

Returns `true`{.docutils .literal} if the **int** is not equivalent to
the :ref:\`float\<class_float\>\`.

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **operator !=**(right:
:ref:\`int\<class_int\>\`) :ref:\`🔗\<class_int_operator_neq_int\>\`

Returns `true`{.docutils .literal} if the **int**s are not equal.

------------------------------------------------------------------------

:ref:\`int\<class_int\>\` **operator %**(right:
:ref:\`int\<class_int\>\`) :ref:\`🔗\<class_int_operator_mod_int\>\`

Returns the remainder after dividing two **int**s. Uses truncated
division, which returns a negative number if the dividend is negative.
If this is not desired, consider using
:ref:\`@GlobalScope.posmod()\<class_@GlobalScope_method_posmod\>\`.

``` literal-block

print(6 % 2) # Prints 0
print(11 % 4) # Prints 3
print(-5 % 3) # Prints -2
```

------------------------------------------------------------------------

:ref:\`int\<class_int\>\` **operator &**(right:
:ref:\`int\<class_int\>\`) :ref:\`🔗\<class_int_operator_bwand_int\>\`

Performs the bitwise `AND`{.docutils .literal} operation.

``` literal-block

print(0b1100 & 0b1010) # Prints 8 (binary 1000)
```

This is useful for retrieving binary flags from a variable.

``` literal-block

var flags = 0b101
# Check if the first or second bit are enabled.
if flags & 0b011:
    do_stuff() # This line will run.
```

------------------------------------------------------------------------

:ref:\`Color\<class_Color\>\` **operator \***(right:
:ref:\`Color\<class_Color\>\`)
:ref:\`🔗\<class_int_operator_mul_Color\>\`

Multiplies each component of the :ref:\`Color\<class_Color\>\` by the
**int**.

------------------------------------------------------------------------

:ref:\`Quaternion\<class_Quaternion\>\` **operator \***(right:
:ref:\`Quaternion\<class_Quaternion\>\`)
:ref:\`🔗\<class_int_operator_mul_Quaternion\>\`

Multiplies each component of the :ref:\`Quaternion\<class_Quaternion\>\`
by the **int**. This operation is not meaningful on its own, but it can
be used as a part of a larger expression.

------------------------------------------------------------------------

:ref:\`Vector2\<class_Vector2\>\` **operator \***(right:
:ref:\`Vector2\<class_Vector2\>\`)
:ref:\`🔗\<class_int_operator_mul_Vector2\>\`

Multiplies each component of the :ref:\`Vector2\<class_Vector2\>\` by
the **int**.

``` literal-block

print(2 * Vector2(1, 4)) # Prints (2, 8)
```

------------------------------------------------------------------------

:ref:\`Vector2i\<class_Vector2i\>\` **operator \***(right:
:ref:\`Vector2i\<class_Vector2i\>\`)
:ref:\`🔗\<class_int_operator_mul_Vector2i\>\`

Multiplies each component of the :ref:\`Vector2i\<class_Vector2i\>\` by
the **int**.

------------------------------------------------------------------------

:ref:\`Vector3\<class_Vector3\>\` **operator \***(right:
:ref:\`Vector3\<class_Vector3\>\`)
:ref:\`🔗\<class_int_operator_mul_Vector3\>\`

Multiplies each component of the :ref:\`Vector3\<class_Vector3\>\` by
the **int**.

------------------------------------------------------------------------

:ref:\`Vector3i\<class_Vector3i\>\` **operator \***(right:
:ref:\`Vector3i\<class_Vector3i\>\`)
:ref:\`🔗\<class_int_operator_mul_Vector3i\>\`

Multiplies each component of the :ref:\`Vector3i\<class_Vector3i\>\` by
the **int**.

------------------------------------------------------------------------

:ref:\`Vector4\<class_Vector4\>\` **operator \***(right:
:ref:\`Vector4\<class_Vector4\>\`)
:ref:\`🔗\<class_int_operator_mul_Vector4\>\`

Multiplies each component of the :ref:\`Vector4\<class_Vector4\>\` by
the **int**.

------------------------------------------------------------------------

:ref:\`Vector4i\<class_Vector4i\>\` **operator \***(right:
:ref:\`Vector4i\<class_Vector4i\>\`)
:ref:\`🔗\<class_int_operator_mul_Vector4i\>\`

Multiplies each component of the :ref:\`Vector4i\<class_Vector4i\>\` by
the **int**.

------------------------------------------------------------------------

:ref:\`float\<class_float\>\` **operator \***(right:
:ref:\`float\<class_float\>\`)
:ref:\`🔗\<class_int_operator_mul_float\>\`

Multiplies the :ref:\`float\<class_float\>\` by the **int**. The result
is a :ref:\`float\<class_float\>\`.

------------------------------------------------------------------------

:ref:\`int\<class_int\>\` **operator \***(right:
:ref:\`int\<class_int\>\`) :ref:\`🔗\<class_int_operator_mul_int\>\`

Multiplies the two **int**s.

------------------------------------------------------------------------

:ref:\`float\<class_float\>\` **operator \*\***(right:
:ref:\`float\<class_float\>\`)
:ref:\`🔗\<class_int_operator_pow_float\>\`

Raises an **int** to a power of a :ref:\`float\<class_float\>\`. The
result is a :ref:\`float\<class_float\>\`.

``` literal-block

print(2 ** 0.5) # Prints 1.4142135623731
```

------------------------------------------------------------------------

:ref:\`int\<class_int\>\` **operator \*\***(right:
:ref:\`int\<class_int\>\`) :ref:\`🔗\<class_int_operator_pow_int\>\`

Raises the left **int** to a power of the right **int**.

``` literal-block

print(3 ** 4) # Prints 81
```

------------------------------------------------------------------------

:ref:\`float\<class_float\>\` **operator +**(right:
:ref:\`float\<class_float\>\`)
:ref:\`🔗\<class_int_operator_sum_float\>\`

Adds the **int** and the :ref:\`float\<class_float\>\`. The result is a
:ref:\`float\<class_float\>\`.

------------------------------------------------------------------------

:ref:\`int\<class_int\>\` **operator +**(right:
:ref:\`int\<class_int\>\`) :ref:\`🔗\<class_int_operator_sum_int\>\`

Adds the two **int**s.

------------------------------------------------------------------------

:ref:\`float\<class_float\>\` **operator -**(right:
:ref:\`float\<class_float\>\`)
:ref:\`🔗\<class_int_operator_dif_float\>\`

Subtracts the :ref:\`float\<class_float\>\` from the **int**. The result
is a :ref:\`float\<class_float\>\`.

------------------------------------------------------------------------

:ref:\`int\<class_int\>\` **operator -**(right:
:ref:\`int\<class_int\>\`) :ref:\`🔗\<class_int_operator_dif_int\>\`

Subtracts the two **int**s.

------------------------------------------------------------------------

:ref:\`float\<class_float\>\` **operator /**(right:
:ref:\`float\<class_float\>\`)
:ref:\`🔗\<class_int_operator_div_float\>\`

Divides the **int** by the :ref:\`float\<class_float\>\`. The result is
a :ref:\`float\<class_float\>\`.

``` literal-block

print(10 / 3.0) # Prints 3.33333333333333
```

------------------------------------------------------------------------

:ref:\`int\<class_int\>\` **operator /**(right:
:ref:\`int\<class_int\>\`) :ref:\`🔗\<class_int_operator_div_int\>\`

Divides the two **int**s. The result is an **int**. This will truncate
the :ref:\`float\<class_float\>\`, discarding anything after the
floating point.

``` literal-block

print(6 / 2) # Prints 3
print(5 / 3) # Prints 1
```

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **operator \<**(right:
:ref:\`float\<class_float\>\`)
:ref:\`🔗\<class_int_operator_lt_float\>\`

Returns `true`{.docutils .literal} if the **int** is less than the
:ref:\`float\<class_float\>\`.

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **operator \<**(right:
:ref:\`int\<class_int\>\`) :ref:\`🔗\<class_int_operator_lt_int\>\`

Returns `true`{.docutils .literal} if the left **int** is less than the
right **int**.

------------------------------------------------------------------------

:ref:\`int\<class_int\>\` **operator \<\<**(right:
:ref:\`int\<class_int\>\`) :ref:\`🔗\<class_int_operator_bwsl_int\>\`

Performs the bitwise shift left operation. Effectively the same as
multiplying by a power of 2.

``` literal-block

print(0b1010 << 1) # Prints 20 (binary 10100)
print(0b1010 << 3) # Prints 80 (binary 1010000)
```

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **operator \<=**(right:
:ref:\`float\<class_float\>\`)
:ref:\`🔗\<class_int_operator_lte_float\>\`

Returns `true`{.docutils .literal} if the **int** is less than or equal
to the :ref:\`float\<class_float\>\`.

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **operator \<=**(right:
:ref:\`int\<class_int\>\`) :ref:\`🔗\<class_int_operator_lte_int\>\`

Returns `true`{.docutils .literal} if the left **int** is less than or
equal to the right **int**.

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **operator ==**(right:
:ref:\`float\<class_float\>\`)
:ref:\`🔗\<class_int_operator_eq_float\>\`

Returns `true`{.docutils .literal} if the **int** is equal to the
:ref:\`float\<class_float\>\`.

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **operator ==**(right:
:ref:\`int\<class_int\>\`) :ref:\`🔗\<class_int_operator_eq_int\>\`

Returns `true`{.docutils .literal} if the two **int**s are equal.

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **operator \>**(right:
:ref:\`float\<class_float\>\`)
:ref:\`🔗\<class_int_operator_gt_float\>\`

Returns `true`{.docutils .literal} if the **int** is greater than the
:ref:\`float\<class_float\>\`.

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **operator \>**(right:
:ref:\`int\<class_int\>\`) :ref:\`🔗\<class_int_operator_gt_int\>\`

Returns `true`{.docutils .literal} if the left **int** is greater than
the right **int**.

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **operator \>=**(right:
:ref:\`float\<class_float\>\`)
:ref:\`🔗\<class_int_operator_gte_float\>\`

Returns `true`{.docutils .literal} if the **int** is greater than or
equal to the :ref:\`float\<class_float\>\`.

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **operator \>=**(right:
:ref:\`int\<class_int\>\`) :ref:\`🔗\<class_int_operator_gte_int\>\`

Returns `true`{.docutils .literal} if the left **int** is greater than
or equal to the right **int**.

------------------------------------------------------------------------

:ref:\`int\<class_int\>\` **operator \>\>**(right:
:ref:\`int\<class_int\>\`) :ref:\`🔗\<class_int_operator_bwsr_int\>\`

Performs the bitwise shift right operation. Effectively the same as
dividing by a power of 2.

``` literal-block

print(0b1010 >> 1) # Prints 5 (binary 101)
print(0b1010 >> 2) # Prints 2 (binary 10)
```

------------------------------------------------------------------------

:ref:\`int\<class_int\>\` **operator \^**(right:
:ref:\`int\<class_int\>\`) :ref:\`🔗\<class_int_operator_bwxor_int\>\`

Performs the bitwise `XOR`{.docutils .literal} operation.

``` literal-block

print(0b1100 ^ 0b1010) # Prints 6 (binary 110)
```

------------------------------------------------------------------------

:ref:\`int\<class_int\>\` **operator unary+**()
:ref:\`🔗\<class_int_operator_unplus\>\`

Returns the same value as if the `+`{.docutils .literal} was not there.
Unary `+`{.docutils .literal} does nothing, but sometimes it can make
your code more readable.

------------------------------------------------------------------------

:ref:\`int\<class_int\>\` **operator unary-**()
:ref:\`🔗\<class_int_operator_unminus\>\`

Returns the negated value of the **int**. If positive, turns the number
negative. If negative, turns the number positive. If zero, does nothing.

------------------------------------------------------------------------

:ref:\`int\<class_int\>\` **operator \|**(right:
:ref:\`int\<class_int\>\`) :ref:\`🔗\<class_int_operator_bwor_int\>\`

Performs the bitwise `OR`{.docutils .literal} operation.

``` literal-block

print(0b1100 | 0b1010) # Prints 14 (binary 1110)
```

This is useful for storing binary flags in a variable.

``` literal-block

var flags = 0
flags |= 0b101 # Turn the first and third bits on.
```

------------------------------------------------------------------------

:ref:\`int\<class_int\>\` **operator \~**()
:ref:\`🔗\<class_int_operator_bwnot\>\`

Performs the bitwise `NOT`{.docutils .literal} operation on the **int**.
Due to [2\'s
complement](https://en.wikipedia.org/wiki/Two%27s_complement){.reference
.external}, it\'s effectively equal to [`-(int`{.docutils
.literal}](.pre)` + 1)`{.docutils .literal}.

``` literal-block

print(~4) # Prints -5
print(~(-7)) # Prints 6
```
:::
::::::::
:::::::::
