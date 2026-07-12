::::::::::::::: document
  ------------- ------
  github_url:   hide
  ------------- ------

:::::::::::::: {#vector4i .section}
[]{#class-vector4i}

# Vector4i

A 4D vector using integer coordinates.

::: {#description .classref-introduction-group .section}
## Description

A 4-element structure that can be used to represent 4D grid coordinates
or any other quadruplet of integers.

It uses integer coordinates and is therefore preferable to
:ref:\`Vector4\<class_Vector4\>\` when exact precision is required. Note
that the values are limited to 32 bits, and unlike
:ref:\`Vector4\<class_Vector4\>\` this cannot be configured with an
engine build option. Use :ref:\`int\<class_int\>\` or
:ref:\`PackedInt64Array\<class_PackedInt64Array\>\` if 64-bit values are
needed.

**Note:** In a boolean context, a Vector4i will evaluate to
`false`{.docutils .literal} if it\'s equal to
`Vector4i(0, 0, 0, 0)`{.docutils .literal}. Otherwise, a Vector4i will
always evaluate to `true`{.docutils .literal}.
:::

::: {#properties .classref-reftable-group .section}
## Properties

  --------------------------- ----------------------------------------- -------------------------
  :ref:\`int\<class_int\>\`   :ref:\`w\<class_Vector4i_property_w\>\`   `0`{.docutils .literal}
  :ref:\`int\<class_int\>\`   :ref:\`x\<class_Vector4i_property_x\>\`   `0`{.docutils .literal}
  :ref:\`int\<class_int\>\`   :ref:\`y\<class_Vector4i_property_y\>\`   `0`{.docutils .literal}
  :ref:\`int\<class_int\>\`   :ref:\`z\<class_Vector4i_property_z\>\`   `0`{.docutils .literal}
  --------------------------- ----------------------------------------- -------------------------
:::

::: {#constructors .classref-reftable-group .section}
## Constructors

  ------------------------------------- ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------
  :ref:\`Vector4i\<class_Vector4i\>\`   :ref:\`Vector4i\<class_Vector4i_constructor_Vector4i\>\`()
  :ref:\`Vector4i\<class_Vector4i\>\`   :ref:\`Vector4i\<class_Vector4i_constructor_Vector4i\>\`(from: :ref:\`Vector4i\<class_Vector4i\>\`)
  :ref:\`Vector4i\<class_Vector4i\>\`   :ref:\`Vector4i\<class_Vector4i_constructor_Vector4i\>\`(from: :ref:\`Vector4\<class_Vector4\>\`)
  :ref:\`Vector4i\<class_Vector4i\>\`   :ref:\`Vector4i\<class_Vector4i_constructor_Vector4i\>\`(x: :ref:\`int\<class_int\>\`, y: :ref:\`int\<class_int\>\`, z: :ref:\`int\<class_int\>\`, w: :ref:\`int\<class_int\>\`)
  ------------------------------------- ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------
:::

::: {#methods .classref-reftable-group .section}
## Methods

  ------------------------------------- ---------------------------------------------------------------------------------------------------------------------------------------------
  :ref:\`Vector4i\<class_Vector4i\>\`   :ref:\`abs\<class_Vector4i_method_abs\>\`() \|const\|
  :ref:\`Vector4i\<class_Vector4i\>\`   :ref:\`clamp\<class_Vector4i_method_clamp\>\`(min: :ref:\`Vector4i\<class_Vector4i\>\`, max: :ref:\`Vector4i\<class_Vector4i\>\`) \|const\|
  :ref:\`Vector4i\<class_Vector4i\>\`   :ref:\`clampi\<class_Vector4i_method_clampi\>\`(min: :ref:\`int\<class_int\>\`, max: :ref:\`int\<class_int\>\`) \|const\|
  :ref:\`int\<class_int\>\`             :ref:\`distance_squared_to\<class_Vector4i_method_distance_squared_to\>\`(to: :ref:\`Vector4i\<class_Vector4i\>\`) \|const\|
  :ref:\`float\<class_float\>\`         :ref:\`distance_to\<class_Vector4i_method_distance_to\>\`(to: :ref:\`Vector4i\<class_Vector4i\>\`) \|const\|
  :ref:\`float\<class_float\>\`         :ref:\`length\<class_Vector4i_method_length\>\`() \|const\|
  :ref:\`int\<class_int\>\`             :ref:\`length_squared\<class_Vector4i_method_length_squared\>\`() \|const\|
  :ref:\`Vector4i\<class_Vector4i\>\`   :ref:\`max\<class_Vector4i_method_max\>\`(with: :ref:\`Vector4i\<class_Vector4i\>\`) \|const\|
  :ref:\`int\<class_int\>\`             :ref:\`max_axis_index\<class_Vector4i_method_max_axis_index\>\`() \|const\|
  :ref:\`Vector4i\<class_Vector4i\>\`   :ref:\`maxi\<class_Vector4i_method_maxi\>\`(with: :ref:\`int\<class_int\>\`) \|const\|
  :ref:\`Vector4i\<class_Vector4i\>\`   :ref:\`min\<class_Vector4i_method_min\>\`(with: :ref:\`Vector4i\<class_Vector4i\>\`) \|const\|
  :ref:\`int\<class_int\>\`             :ref:\`min_axis_index\<class_Vector4i_method_min_axis_index\>\`() \|const\|
  :ref:\`Vector4i\<class_Vector4i\>\`   :ref:\`mini\<class_Vector4i_method_mini\>\`(with: :ref:\`int\<class_int\>\`) \|const\|
  :ref:\`Vector4i\<class_Vector4i\>\`   :ref:\`sign\<class_Vector4i_method_sign\>\`() \|const\|
  :ref:\`Vector4i\<class_Vector4i\>\`   :ref:\`snapped\<class_Vector4i_method_snapped\>\`(step: :ref:\`Vector4i\<class_Vector4i\>\`) \|const\|
  :ref:\`Vector4i\<class_Vector4i\>\`   :ref:\`snappedi\<class_Vector4i_method_snappedi\>\`(step: :ref:\`int\<class_int\>\`) \|const\|
  ------------------------------------- ---------------------------------------------------------------------------------------------------------------------------------------------
:::

::: {#operators .classref-reftable-group .section}
## Operators

  ------------------------------------- -------------------------------------------------------------------------------------------------------------
  :ref:\`bool\<class_bool\>\`           :ref:\`operator !=\<class_Vector4i_operator_neq_Vector4i\>\`(right: :ref:\`Vector4i\<class_Vector4i\>\`)
  :ref:\`Vector4i\<class_Vector4i\>\`   :ref:\`operator %\<class_Vector4i_operator_mod_Vector4i\>\`(right: :ref:\`Vector4i\<class_Vector4i\>\`)
  :ref:\`Vector4i\<class_Vector4i\>\`   :ref:\`operator %\<class_Vector4i_operator_mod_int\>\`(right: :ref:\`int\<class_int\>\`)
  :ref:\`Vector4i\<class_Vector4i\>\`   :ref:\`operator \*\<class_Vector4i_operator_mul_Vector4i\>\`(right: :ref:\`Vector4i\<class_Vector4i\>\`)
  :ref:\`Vector4\<class_Vector4\>\`     :ref:\`operator \*\<class_Vector4i_operator_mul_float\>\`(right: :ref:\`float\<class_float\>\`)
  :ref:\`Vector4i\<class_Vector4i\>\`   :ref:\`operator \*\<class_Vector4i_operator_mul_int\>\`(right: :ref:\`int\<class_int\>\`)
  :ref:\`Vector4i\<class_Vector4i\>\`   :ref:\`operator +\<class_Vector4i_operator_sum_Vector4i\>\`(right: :ref:\`Vector4i\<class_Vector4i\>\`)
  :ref:\`Vector4i\<class_Vector4i\>\`   :ref:\`operator -\<class_Vector4i_operator_dif_Vector4i\>\`(right: :ref:\`Vector4i\<class_Vector4i\>\`)
  :ref:\`Vector4i\<class_Vector4i\>\`   :ref:\`operator /\<class_Vector4i_operator_div_Vector4i\>\`(right: :ref:\`Vector4i\<class_Vector4i\>\`)
  :ref:\`Vector4\<class_Vector4\>\`     :ref:\`operator /\<class_Vector4i_operator_div_float\>\`(right: :ref:\`float\<class_float\>\`)
  :ref:\`Vector4i\<class_Vector4i\>\`   :ref:\`operator /\<class_Vector4i_operator_div_int\>\`(right: :ref:\`int\<class_int\>\`)
  :ref:\`bool\<class_bool\>\`           :ref:\`operator \\\<\<class_Vector4i_operator_lt_Vector4i\>\`(right: :ref:\`Vector4i\<class_Vector4i\>\`)
  :ref:\`bool\<class_bool\>\`           :ref:\`operator \\\<=\<class_Vector4i_operator_lte_Vector4i\>\`(right: :ref:\`Vector4i\<class_Vector4i\>\`)
  :ref:\`bool\<class_bool\>\`           :ref:\`operator ==\<class_Vector4i_operator_eq_Vector4i\>\`(right: :ref:\`Vector4i\<class_Vector4i\>\`)
  :ref:\`bool\<class_bool\>\`           :ref:\`operator \>\<class_Vector4i_operator_gt_Vector4i\>\`(right: :ref:\`Vector4i\<class_Vector4i\>\`)
  :ref:\`bool\<class_bool\>\`           :ref:\`operator \>=\<class_Vector4i_operator_gte_Vector4i\>\`(right: :ref:\`Vector4i\<class_Vector4i\>\`)
  :ref:\`int\<class_int\>\`             :ref:\`operator \[\]\<class_Vector4i_operator_idx_int\>\`(index: :ref:\`int\<class_int\>\`)
  :ref:\`Vector4i\<class_Vector4i\>\`   :ref:\`operator unary+\<class_Vector4i_operator_unplus\>\`()
  :ref:\`Vector4i\<class_Vector4i\>\`   :ref:\`operator unary-\<class_Vector4i_operator_unminus\>\`()
  ------------------------------------- -------------------------------------------------------------------------------------------------------------
:::

------------------------------------------------------------------------

::: {#enumerations .classref-descriptions-group .section}
## Enumerations

enum **Axis**: :ref:\`🔗\<enum_Vector4i_Axis\>\`

:ref:\`Axis\<enum_Vector4i_Axis\>\` **AXIS_X** = `0`{.docutils .literal}

Enumerated value for the X axis. Returned by
:ref:\`max_axis_index()\<class_Vector4i_method_max_axis_index\>\` and
:ref:\`min_axis_index()\<class_Vector4i_method_min_axis_index\>\`.

:ref:\`Axis\<enum_Vector4i_Axis\>\` **AXIS_Y** = `1`{.docutils .literal}

Enumerated value for the Y axis. Returned by
:ref:\`max_axis_index()\<class_Vector4i_method_max_axis_index\>\` and
:ref:\`min_axis_index()\<class_Vector4i_method_min_axis_index\>\`.

:ref:\`Axis\<enum_Vector4i_Axis\>\` **AXIS_Z** = `2`{.docutils .literal}

Enumerated value for the Z axis. Returned by
:ref:\`max_axis_index()\<class_Vector4i_method_max_axis_index\>\` and
:ref:\`min_axis_index()\<class_Vector4i_method_min_axis_index\>\`.

:ref:\`Axis\<enum_Vector4i_Axis\>\` **AXIS_W** = `3`{.docutils .literal}

Enumerated value for the W axis. Returned by
:ref:\`max_axis_index()\<class_Vector4i_method_max_axis_index\>\` and
:ref:\`min_axis_index()\<class_Vector4i_method_min_axis_index\>\`.
:::

------------------------------------------------------------------------

::: {#constants .classref-descriptions-group .section}
## Constants

**ZERO** = `Vector4i(0, 0, 0, 0)`{.docutils .literal}
:ref:\`🔗\<class_Vector4i_constant_ZERO\>\`

Zero vector, a vector with all components set to `0`{.docutils
.literal}.

**ONE** = `Vector4i(1, 1, 1, 1)`{.docutils .literal}
:ref:\`🔗\<class_Vector4i_constant_ONE\>\`

One vector, a vector with all components set to `1`{.docutils .literal}.

**MIN** = [`Vector4i(-2147483648,`{.docutils
.literal}](.pre)` `{.docutils .literal}[`-2147483648,`{.docutils
.literal}](.pre)` `{.docutils .literal}[`-2147483648,`{.docutils
.literal}](.pre)` `{.docutils .literal}[`-2147483648)`{.docutils
.literal}](.pre) :ref:\`🔗\<class_Vector4i_constant_MIN\>\`

Min vector, a vector with all components equal to `INT32_MIN`{.docutils
.literal}. Can be used as a negative integer equivalent of
:ref:\`Vector4.INF\<class_Vector4_constant_INF\>\`.

**MAX** =
`Vector4i(2147483647, 2147483647, 2147483647, 2147483647)`{.docutils
.literal} :ref:\`🔗\<class_Vector4i_constant_MAX\>\`

Max vector, a vector with all components equal to `INT32_MAX`{.docutils
.literal}. Can be used as an integer equivalent of
:ref:\`Vector4.INF\<class_Vector4_constant_INF\>\`.
:::

------------------------------------------------------------------------

::: {#property-descriptions .classref-descriptions-group .section}
## Property Descriptions

:ref:\`int\<class_int\>\` **w** = `0`{.docutils .literal}
:ref:\`🔗\<class_Vector4i_property_w\>\`

The vector\'s W component. Also accessible by using the index position
`[3]`{.docutils .literal}.

------------------------------------------------------------------------

:ref:\`int\<class_int\>\` **x** = `0`{.docutils .literal}
:ref:\`🔗\<class_Vector4i_property_x\>\`

The vector\'s X component. Also accessible by using the index position
`[0]`{.docutils .literal}.

------------------------------------------------------------------------

:ref:\`int\<class_int\>\` **y** = `0`{.docutils .literal}
:ref:\`🔗\<class_Vector4i_property_y\>\`

The vector\'s Y component. Also accessible by using the index position
`[1]`{.docutils .literal}.

------------------------------------------------------------------------

:ref:\`int\<class_int\>\` **z** = `0`{.docutils .literal}
:ref:\`🔗\<class_Vector4i_property_z\>\`

The vector\'s Z component. Also accessible by using the index position
`[2]`{.docutils .literal}.
:::

------------------------------------------------------------------------

::: {#constructor-descriptions .classref-descriptions-group .section}
## Constructor Descriptions

:ref:\`Vector4i\<class_Vector4i\>\` **Vector4i**()
:ref:\`🔗\<class_Vector4i_constructor_Vector4i\>\`

Constructs a default-initialized **Vector4i** with all components set to
`0`{.docutils .literal}.

------------------------------------------------------------------------

:ref:\`Vector4i\<class_Vector4i\>\` **Vector4i**(from:
:ref:\`Vector4i\<class_Vector4i\>\`)

Constructs a **Vector4i** as a copy of the given **Vector4i**.

------------------------------------------------------------------------

:ref:\`Vector4i\<class_Vector4i\>\` **Vector4i**(from:
:ref:\`Vector4\<class_Vector4\>\`)

Constructs a new **Vector4i** from the given
:ref:\`Vector4\<class_Vector4\>\` by truncating components\' fractional
parts (rounding towards zero). For a different behavior consider passing
the result of :ref:\`Vector4.ceil()\<class_Vector4_method_ceil\>\`,
:ref:\`Vector4.floor()\<class_Vector4_method_floor\>\` or
:ref:\`Vector4.round()\<class_Vector4_method_round\>\` to this
constructor instead.

------------------------------------------------------------------------

:ref:\`Vector4i\<class_Vector4i\>\` **Vector4i**(x:
:ref:\`int\<class_int\>\`, y: :ref:\`int\<class_int\>\`, z:
:ref:\`int\<class_int\>\`, w: :ref:\`int\<class_int\>\`)

Returns a **Vector4i** with the given components.
:::

------------------------------------------------------------------------

::: {#method-descriptions .classref-descriptions-group .section}
## Method Descriptions

:ref:\`Vector4i\<class_Vector4i\>\` **abs**() \|const\|
:ref:\`🔗\<class_Vector4i_method_abs\>\`

Returns a new vector with all components in absolute values (i.e.
positive).

------------------------------------------------------------------------

:ref:\`Vector4i\<class_Vector4i\>\` **clamp**(min:
:ref:\`Vector4i\<class_Vector4i\>\`, max:
:ref:\`Vector4i\<class_Vector4i\>\`) \|const\|
:ref:\`🔗\<class_Vector4i_method_clamp\>\`

Returns a new vector with all components clamped between the components
of `min`{.docutils .literal} and `max`{.docutils .literal}, by running
:ref:\`@GlobalScope.clamp()\<class_@GlobalScope_method_clamp\>\` on
each component.

------------------------------------------------------------------------

:ref:\`Vector4i\<class_Vector4i\>\` **clampi**(min:
:ref:\`int\<class_int\>\`, max: :ref:\`int\<class_int\>\`) \|const\|
:ref:\`🔗\<class_Vector4i_method_clampi\>\`

Returns a new vector with all components clamped between `min`{.docutils
.literal} and `max`{.docutils .literal}, by running
:ref:\`@GlobalScope.clamp()\<class_@GlobalScope_method_clamp\>\` on
each component.

------------------------------------------------------------------------

:ref:\`int\<class_int\>\` **distance_squared_to**(to:
:ref:\`Vector4i\<class_Vector4i\>\`) \|const\|
:ref:\`🔗\<class_Vector4i_method_distance_squared_to\>\`

Returns the squared distance between this vector and `to`{.docutils
.literal}.

This method runs faster than
:ref:\`distance_to()\<class_Vector4i_method_distance_to\>\`, so prefer
it if you need to compare vectors or need the squared distance for some
formula.

------------------------------------------------------------------------

:ref:\`float\<class_float\>\` **distance_to**(to:
:ref:\`Vector4i\<class_Vector4i\>\`) \|const\|
:ref:\`🔗\<class_Vector4i_method_distance_to\>\`

Returns the distance between this vector and `to`{.docutils .literal}.

------------------------------------------------------------------------

:ref:\`float\<class_float\>\` **length**() \|const\|
:ref:\`🔗\<class_Vector4i_method_length\>\`

Returns the length (magnitude) of this vector.

------------------------------------------------------------------------

:ref:\`int\<class_int\>\` **length_squared**() \|const\|
:ref:\`🔗\<class_Vector4i_method_length_squared\>\`

Returns the squared length (squared magnitude) of this vector.

This method runs faster than
:ref:\`length()\<class_Vector4i_method_length\>\`, so prefer it if you
need to compare vectors or need the squared distance for some formula.

------------------------------------------------------------------------

:ref:\`Vector4i\<class_Vector4i\>\` **max**(with:
:ref:\`Vector4i\<class_Vector4i\>\`) \|const\|
:ref:\`🔗\<class_Vector4i_method_max\>\`

Returns the component-wise maximum of this and `with`{.docutils
.literal}, equivalent to
`Vector4i(maxi(x, with.x), maxi(y, with.y), maxi(z, with.z), maxi(w, with.w))`{.docutils
.literal}.

------------------------------------------------------------------------

:ref:\`int\<class_int\>\` **max_axis_index**() \|const\|
:ref:\`🔗\<class_Vector4i_method_max_axis_index\>\`

Returns the axis of the vector\'s highest value. See `AXIS_*`{.docutils
.literal} constants. If all components are equal, this method returns
:ref:\`AXIS_X\<class_Vector4i_constant_AXIS_X\>\`.

------------------------------------------------------------------------

:ref:\`Vector4i\<class_Vector4i\>\` **maxi**(with:
:ref:\`int\<class_int\>\`) \|const\|
:ref:\`🔗\<class_Vector4i_method_maxi\>\`

Returns the component-wise maximum of this and `with`{.docutils
.literal}, equivalent to
`Vector4i(maxi(x, with), maxi(y, with), maxi(z, with), maxi(w, with))`{.docutils
.literal}.

------------------------------------------------------------------------

:ref:\`Vector4i\<class_Vector4i\>\` **min**(with:
:ref:\`Vector4i\<class_Vector4i\>\`) \|const\|
:ref:\`🔗\<class_Vector4i_method_min\>\`

Returns the component-wise minimum of this and `with`{.docutils
.literal}, equivalent to
`Vector4i(mini(x, with.x), mini(y, with.y), mini(z, with.z), mini(w, with.w))`{.docutils
.literal}.

------------------------------------------------------------------------

:ref:\`int\<class_int\>\` **min_axis_index**() \|const\|
:ref:\`🔗\<class_Vector4i_method_min_axis_index\>\`

Returns the axis of the vector\'s lowest value. See `AXIS_*`{.docutils
.literal} constants. If all components are equal, this method returns
:ref:\`AXIS_W\<class_Vector4i_constant_AXIS_W\>\`.

------------------------------------------------------------------------

:ref:\`Vector4i\<class_Vector4i\>\` **mini**(with:
:ref:\`int\<class_int\>\`) \|const\|
:ref:\`🔗\<class_Vector4i_method_mini\>\`

Returns the component-wise minimum of this and `with`{.docutils
.literal}, equivalent to
`Vector4i(mini(x, with), mini(y, with), mini(z, with), mini(w, with))`{.docutils
.literal}.

------------------------------------------------------------------------

:ref:\`Vector4i\<class_Vector4i\>\` **sign**() \|const\|
:ref:\`🔗\<class_Vector4i_method_sign\>\`

Returns a new vector with each component set to `1`{.docutils .literal}
if it\'s positive, [`-1`{.docutils .literal}](.pre) if it\'s negative,
and `0`{.docutils .literal} if it\'s zero. The result is identical to
calling :ref:\`@GlobalScope.sign()\<class_@GlobalScope_method_sign\>\`
on each component.

------------------------------------------------------------------------

:ref:\`Vector4i\<class_Vector4i\>\` **snapped**(step:
:ref:\`Vector4i\<class_Vector4i\>\`) \|const\|
:ref:\`🔗\<class_Vector4i_method_snapped\>\`

Returns a new vector with each component snapped to the closest multiple
of the corresponding component in `step`{.docutils .literal}.

------------------------------------------------------------------------

:ref:\`Vector4i\<class_Vector4i\>\` **snappedi**(step:
:ref:\`int\<class_int\>\`) \|const\|
:ref:\`🔗\<class_Vector4i_method_snappedi\>\`

Returns a new vector with each component snapped to the closest multiple
of `step`{.docutils .literal}.
:::

------------------------------------------------------------------------

::: {#operator-descriptions .classref-descriptions-group .section}
## Operator Descriptions

:ref:\`bool\<class_bool\>\` **operator !=**(right:
:ref:\`Vector4i\<class_Vector4i\>\`)
:ref:\`🔗\<class_Vector4i_operator_neq_Vector4i\>\`

Returns `true`{.docutils .literal} if the vectors are not equal.

------------------------------------------------------------------------

:ref:\`Vector4i\<class_Vector4i\>\` **operator %**(right:
:ref:\`Vector4i\<class_Vector4i\>\`)
:ref:\`🔗\<class_Vector4i_operator_mod_Vector4i\>\`

Gets the remainder of each component of the **Vector4i** with the
components of the given **Vector4i**. This operation uses truncated
division, which is often not desired as it does not work well with
negative numbers. Consider using
:ref:\`@GlobalScope.posmod()\<class_@GlobalScope_method_posmod\>\`
instead if you want to handle negative numbers.

``` literal-block

print(Vector4i(10, -20, 30, -40) % Vector4i(7, 8, 9, 10)) # Prints (3, -4, 3, 0)
```

------------------------------------------------------------------------

:ref:\`Vector4i\<class_Vector4i\>\` **operator %**(right:
:ref:\`int\<class_int\>\`)
:ref:\`🔗\<class_Vector4i_operator_mod_int\>\`

Gets the remainder of each component of the **Vector4i** with the given
:ref:\`int\<class_int\>\`. This operation uses truncated division, which
is often not desired as it does not work well with negative numbers.
Consider using
:ref:\`@GlobalScope.posmod()\<class_@GlobalScope_method_posmod\>\`
instead if you want to handle negative numbers.

``` literal-block

print(Vector4i(10, -20, 30, -40) % 7) # Prints (3, -6, 2, -5)
```

------------------------------------------------------------------------

:ref:\`Vector4i\<class_Vector4i\>\` **operator \***(right:
:ref:\`Vector4i\<class_Vector4i\>\`)
:ref:\`🔗\<class_Vector4i_operator_mul_Vector4i\>\`

Multiplies each component of the **Vector4i** by the components of the
given **Vector4i**.

``` literal-block

print(Vector4i(10, 20, 30, 40) * Vector4i(3, 4, 5, 6)) # Prints (30, 80, 150, 240)
```

------------------------------------------------------------------------

:ref:\`Vector4\<class_Vector4\>\` **operator \***(right:
:ref:\`float\<class_float\>\`)
:ref:\`🔗\<class_Vector4i_operator_mul_float\>\`

Multiplies each component of the **Vector4i** by the given
:ref:\`float\<class_float\>\`.

Returns a Vector4 value due to floating-point operations.

``` literal-block

print(Vector4i(10, 20, 30, 40) * 2) # Prints (20.0, 40.0, 60.0, 80.0)
```

------------------------------------------------------------------------

:ref:\`Vector4i\<class_Vector4i\>\` **operator \***(right:
:ref:\`int\<class_int\>\`)
:ref:\`🔗\<class_Vector4i_operator_mul_int\>\`

Multiplies each component of the **Vector4i** by the given
:ref:\`int\<class_int\>\`.

------------------------------------------------------------------------

:ref:\`Vector4i\<class_Vector4i\>\` **operator +**(right:
:ref:\`Vector4i\<class_Vector4i\>\`)
:ref:\`🔗\<class_Vector4i_operator_sum_Vector4i\>\`

Adds each component of the **Vector4i** by the components of the given
**Vector4i**.

``` literal-block

print(Vector4i(10, 20, 30, 40) + Vector4i(3, 4, 5, 6)) # Prints (13, 24, 35, 46)
```

------------------------------------------------------------------------

:ref:\`Vector4i\<class_Vector4i\>\` **operator -**(right:
:ref:\`Vector4i\<class_Vector4i\>\`)
:ref:\`🔗\<class_Vector4i_operator_dif_Vector4i\>\`

Subtracts each component of the **Vector4i** by the components of the
given **Vector4i**.

``` literal-block

print(Vector4i(10, 20, 30, 40) - Vector4i(3, 4, 5, 6)) # Prints (7, 16, 25, 34)
```

------------------------------------------------------------------------

:ref:\`Vector4i\<class_Vector4i\>\` **operator /**(right:
:ref:\`Vector4i\<class_Vector4i\>\`)
:ref:\`🔗\<class_Vector4i_operator_div_Vector4i\>\`

Divides each component of the **Vector4i** by the components of the
given **Vector4i**.

``` literal-block

print(Vector4i(10, 20, 30, 40) / Vector4i(2, 5, 3, 4)) # Prints (5, 4, 10, 10)
```

------------------------------------------------------------------------

:ref:\`Vector4\<class_Vector4\>\` **operator /**(right:
:ref:\`float\<class_float\>\`)
:ref:\`🔗\<class_Vector4i_operator_div_float\>\`

Divides each component of the **Vector4i** by the given
:ref:\`float\<class_float\>\`.

Returns a Vector4 value due to floating-point operations.

``` literal-block

print(Vector4i(1, 2, 3, 4) / 2.5) # Prints (0.4, 0.8, 1.2, 1.6)
```

------------------------------------------------------------------------

:ref:\`Vector4i\<class_Vector4i\>\` **operator /**(right:
:ref:\`int\<class_int\>\`)
:ref:\`🔗\<class_Vector4i_operator_div_int\>\`

Divides each component of the **Vector4i** by the given
:ref:\`int\<class_int\>\`.

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **operator \<**(right:
:ref:\`Vector4i\<class_Vector4i\>\`)
:ref:\`🔗\<class_Vector4i_operator_lt_Vector4i\>\`

Compares two **Vector4i** vectors by first checking if the X value of
the left vector is less than the X value of the `right`{.docutils
.literal} vector. If the X values are exactly equal, then it repeats
this check with the Y values of the two vectors, Z values of the two
vectors, and then with the W values. This operator is useful for sorting
vectors.

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **operator \<=**(right:
:ref:\`Vector4i\<class_Vector4i\>\`)
:ref:\`🔗\<class_Vector4i_operator_lte_Vector4i\>\`

Compares two **Vector4i** vectors by first checking if the X value of
the left vector is less than or equal to the X value of the
`right`{.docutils .literal} vector. If the X values are exactly equal,
then it repeats this check with the Y values of the two vectors, Z
values of the two vectors, and then with the W values. This operator is
useful for sorting vectors.

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **operator ==**(right:
:ref:\`Vector4i\<class_Vector4i\>\`)
:ref:\`🔗\<class_Vector4i_operator_eq_Vector4i\>\`

Returns `true`{.docutils .literal} if the vectors are exactly equal.

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **operator \>**(right:
:ref:\`Vector4i\<class_Vector4i\>\`)
:ref:\`🔗\<class_Vector4i_operator_gt_Vector4i\>\`

Compares two **Vector4i** vectors by first checking if the X value of
the left vector is greater than the X value of the `right`{.docutils
.literal} vector. If the X values are exactly equal, then it repeats
this check with the Y values of the two vectors, Z values of the two
vectors, and then with the W values. This operator is useful for sorting
vectors.

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **operator \>=**(right:
:ref:\`Vector4i\<class_Vector4i\>\`)
:ref:\`🔗\<class_Vector4i_operator_gte_Vector4i\>\`

Compares two **Vector4i** vectors by first checking if the X value of
the left vector is greater than or equal to the X value of the
`right`{.docutils .literal} vector. If the X values are exactly equal,
then it repeats this check with the Y values of the two vectors, Z
values of the two vectors, and then with the W values. This operator is
useful for sorting vectors.

------------------------------------------------------------------------

:ref:\`int\<class_int\>\` **operator \[\]**(index:
:ref:\`int\<class_int\>\`)
:ref:\`🔗\<class_Vector4i_operator_idx_int\>\`

Access vector components using their `index`{.docutils .literal}.
`v[0]`{.docutils .literal} is equivalent to `v.x`{.docutils .literal},
`v[1]`{.docutils .literal} is equivalent to `v.y`{.docutils .literal},
`v[2]`{.docutils .literal} is equivalent to `v.z`{.docutils .literal},
and `v[3]`{.docutils .literal} is equivalent to `v.w`{.docutils
.literal}.

------------------------------------------------------------------------

:ref:\`Vector4i\<class_Vector4i\>\` **operator unary+**()
:ref:\`🔗\<class_Vector4i_operator_unplus\>\`

Returns the same value as if the `+`{.docutils .literal} was not there.
Unary `+`{.docutils .literal} does nothing, but sometimes it can make
your code more readable.

------------------------------------------------------------------------

:ref:\`Vector4i\<class_Vector4i\>\` **operator unary-**()
:ref:\`🔗\<class_Vector4i_operator_unminus\>\`

Returns the negative value of the **Vector4i**. This is the same as
writing [`Vector4i(-v.x,`{.docutils .literal}](.pre)` `{.docutils
.literal}[`-v.y,`{.docutils .literal}](.pre)` `{.docutils
.literal}[`-v.z,`{.docutils .literal}](.pre)` `{.docutils
.literal}[`-v.w)`{.docutils .literal}](.pre). This operation flips the
direction of the vector while keeping the same magnitude.
:::
::::::::::::::
:::::::::::::::
