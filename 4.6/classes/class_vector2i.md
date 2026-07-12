:::::::::::::::: document
  ------------- ------
  github_url:   hide
  ------------- ------

::::::::::::::: {#vector2i .section}
[]{#class-vector2i}

# Vector2i

A 2D vector using integer coordinates.

::: {#description .classref-introduction-group .section}
## Description

A 2-element structure that can be used to represent 2D grid coordinates
or any other pair of integers.

It uses integer coordinates and is therefore preferable to
:ref:\`Vector2\<class_Vector2\>\` when exact precision is required. Note
that the values are limited to 32 bits, and unlike
:ref:\`Vector2\<class_Vector2\>\` this cannot be configured with an
engine build option. Use :ref:\`int\<class_int\>\` or
:ref:\`PackedInt64Array\<class_PackedInt64Array\>\` if 64-bit values are
needed.

**Note:** In a boolean context, a Vector2i will evaluate to
`false`{.docutils .literal} if it\'s equal to `Vector2i(0, 0)`{.docutils
.literal}. Otherwise, a Vector2i will always evaluate to
`true`{.docutils .literal}.
:::

::: {#tutorials .classref-introduction-group .section}
## Tutorials

- :doc:\`Math documentation index \<../tutorials/math/index\>\`
- :doc:\`Vector math \<../tutorials/math/vector_math\>\`
- [3Blue1Brown Essence of Linear
  Algebra](https://www.youtube.com/playlist?list=PLZHQObOWTQDPD3MizzM2xVFitgF8hE_ab){.reference
  .external}
:::

::: {#properties .classref-reftable-group .section}
## Properties

  --------------------------- ----------------------------------------- -------------------------
  :ref:\`int\<class_int\>\`   :ref:\`x\<class_Vector2i_property_x\>\`   `0`{.docutils .literal}
  :ref:\`int\<class_int\>\`   :ref:\`y\<class_Vector2i_property_y\>\`   `0`{.docutils .literal}
  --------------------------- ----------------------------------------- -------------------------
:::

::: {#constructors .classref-reftable-group .section}
## Constructors

  ------------------------------------- ----------------------------------------------------------------------------------------------------------------------
  :ref:\`Vector2i\<class_Vector2i\>\`   :ref:\`Vector2i\<class_Vector2i_constructor_Vector2i\>\`()
  :ref:\`Vector2i\<class_Vector2i\>\`   :ref:\`Vector2i\<class_Vector2i_constructor_Vector2i\>\`(from: :ref:\`Vector2i\<class_Vector2i\>\`)
  :ref:\`Vector2i\<class_Vector2i\>\`   :ref:\`Vector2i\<class_Vector2i_constructor_Vector2i\>\`(from: :ref:\`Vector2\<class_Vector2\>\`)
  :ref:\`Vector2i\<class_Vector2i\>\`   :ref:\`Vector2i\<class_Vector2i_constructor_Vector2i\>\`(x: :ref:\`int\<class_int\>\`, y: :ref:\`int\<class_int\>\`)
  ------------------------------------- ----------------------------------------------------------------------------------------------------------------------
:::

::: {#methods .classref-reftable-group .section}
## Methods

  ------------------------------------- ---------------------------------------------------------------------------------------------------------------------------------------------
  :ref:\`Vector2i\<class_Vector2i\>\`   :ref:\`abs\<class_Vector2i_method_abs\>\`() \|const\|
  :ref:\`float\<class_float\>\`         :ref:\`aspect\<class_Vector2i_method_aspect\>\`() \|const\|
  :ref:\`Vector2i\<class_Vector2i\>\`   :ref:\`clamp\<class_Vector2i_method_clamp\>\`(min: :ref:\`Vector2i\<class_Vector2i\>\`, max: :ref:\`Vector2i\<class_Vector2i\>\`) \|const\|
  :ref:\`Vector2i\<class_Vector2i\>\`   :ref:\`clampi\<class_Vector2i_method_clampi\>\`(min: :ref:\`int\<class_int\>\`, max: :ref:\`int\<class_int\>\`) \|const\|
  :ref:\`int\<class_int\>\`             :ref:\`distance_squared_to\<class_Vector2i_method_distance_squared_to\>\`(to: :ref:\`Vector2i\<class_Vector2i\>\`) \|const\|
  :ref:\`float\<class_float\>\`         :ref:\`distance_to\<class_Vector2i_method_distance_to\>\`(to: :ref:\`Vector2i\<class_Vector2i\>\`) \|const\|
  :ref:\`float\<class_float\>\`         :ref:\`length\<class_Vector2i_method_length\>\`() \|const\|
  :ref:\`int\<class_int\>\`             :ref:\`length_squared\<class_Vector2i_method_length_squared\>\`() \|const\|
  :ref:\`Vector2i\<class_Vector2i\>\`   :ref:\`max\<class_Vector2i_method_max\>\`(with: :ref:\`Vector2i\<class_Vector2i\>\`) \|const\|
  :ref:\`int\<class_int\>\`             :ref:\`max_axis_index\<class_Vector2i_method_max_axis_index\>\`() \|const\|
  :ref:\`Vector2i\<class_Vector2i\>\`   :ref:\`maxi\<class_Vector2i_method_maxi\>\`(with: :ref:\`int\<class_int\>\`) \|const\|
  :ref:\`Vector2i\<class_Vector2i\>\`   :ref:\`min\<class_Vector2i_method_min\>\`(with: :ref:\`Vector2i\<class_Vector2i\>\`) \|const\|
  :ref:\`int\<class_int\>\`             :ref:\`min_axis_index\<class_Vector2i_method_min_axis_index\>\`() \|const\|
  :ref:\`Vector2i\<class_Vector2i\>\`   :ref:\`mini\<class_Vector2i_method_mini\>\`(with: :ref:\`int\<class_int\>\`) \|const\|
  :ref:\`Vector2i\<class_Vector2i\>\`   :ref:\`sign\<class_Vector2i_method_sign\>\`() \|const\|
  :ref:\`Vector2i\<class_Vector2i\>\`   :ref:\`snapped\<class_Vector2i_method_snapped\>\`(step: :ref:\`Vector2i\<class_Vector2i\>\`) \|const\|
  :ref:\`Vector2i\<class_Vector2i\>\`   :ref:\`snappedi\<class_Vector2i_method_snappedi\>\`(step: :ref:\`int\<class_int\>\`) \|const\|
  ------------------------------------- ---------------------------------------------------------------------------------------------------------------------------------------------
:::

::: {#operators .classref-reftable-group .section}
## Operators

  ------------------------------------- -------------------------------------------------------------------------------------------------------------
  :ref:\`bool\<class_bool\>\`           :ref:\`operator !=\<class_Vector2i_operator_neq_Vector2i\>\`(right: :ref:\`Vector2i\<class_Vector2i\>\`)
  :ref:\`Vector2i\<class_Vector2i\>\`   :ref:\`operator %\<class_Vector2i_operator_mod_Vector2i\>\`(right: :ref:\`Vector2i\<class_Vector2i\>\`)
  :ref:\`Vector2i\<class_Vector2i\>\`   :ref:\`operator %\<class_Vector2i_operator_mod_int\>\`(right: :ref:\`int\<class_int\>\`)
  :ref:\`Vector2i\<class_Vector2i\>\`   :ref:\`operator \*\<class_Vector2i_operator_mul_Vector2i\>\`(right: :ref:\`Vector2i\<class_Vector2i\>\`)
  :ref:\`Vector2\<class_Vector2\>\`     :ref:\`operator \*\<class_Vector2i_operator_mul_float\>\`(right: :ref:\`float\<class_float\>\`)
  :ref:\`Vector2i\<class_Vector2i\>\`   :ref:\`operator \*\<class_Vector2i_operator_mul_int\>\`(right: :ref:\`int\<class_int\>\`)
  :ref:\`Vector2i\<class_Vector2i\>\`   :ref:\`operator +\<class_Vector2i_operator_sum_Vector2i\>\`(right: :ref:\`Vector2i\<class_Vector2i\>\`)
  :ref:\`Vector2i\<class_Vector2i\>\`   :ref:\`operator -\<class_Vector2i_operator_dif_Vector2i\>\`(right: :ref:\`Vector2i\<class_Vector2i\>\`)
  :ref:\`Vector2i\<class_Vector2i\>\`   :ref:\`operator /\<class_Vector2i_operator_div_Vector2i\>\`(right: :ref:\`Vector2i\<class_Vector2i\>\`)
  :ref:\`Vector2\<class_Vector2\>\`     :ref:\`operator /\<class_Vector2i_operator_div_float\>\`(right: :ref:\`float\<class_float\>\`)
  :ref:\`Vector2i\<class_Vector2i\>\`   :ref:\`operator /\<class_Vector2i_operator_div_int\>\`(right: :ref:\`int\<class_int\>\`)
  :ref:\`bool\<class_bool\>\`           :ref:\`operator \\\<\<class_Vector2i_operator_lt_Vector2i\>\`(right: :ref:\`Vector2i\<class_Vector2i\>\`)
  :ref:\`bool\<class_bool\>\`           :ref:\`operator \\\<=\<class_Vector2i_operator_lte_Vector2i\>\`(right: :ref:\`Vector2i\<class_Vector2i\>\`)
  :ref:\`bool\<class_bool\>\`           :ref:\`operator ==\<class_Vector2i_operator_eq_Vector2i\>\`(right: :ref:\`Vector2i\<class_Vector2i\>\`)
  :ref:\`bool\<class_bool\>\`           :ref:\`operator \>\<class_Vector2i_operator_gt_Vector2i\>\`(right: :ref:\`Vector2i\<class_Vector2i\>\`)
  :ref:\`bool\<class_bool\>\`           :ref:\`operator \>=\<class_Vector2i_operator_gte_Vector2i\>\`(right: :ref:\`Vector2i\<class_Vector2i\>\`)
  :ref:\`int\<class_int\>\`             :ref:\`operator \[\]\<class_Vector2i_operator_idx_int\>\`(index: :ref:\`int\<class_int\>\`)
  :ref:\`Vector2i\<class_Vector2i\>\`   :ref:\`operator unary+\<class_Vector2i_operator_unplus\>\`()
  :ref:\`Vector2i\<class_Vector2i\>\`   :ref:\`operator unary-\<class_Vector2i_operator_unminus\>\`()
  ------------------------------------- -------------------------------------------------------------------------------------------------------------
:::

------------------------------------------------------------------------

::: {#enumerations .classref-descriptions-group .section}
## Enumerations

enum **Axis**: :ref:\`🔗\<enum_Vector2i_Axis\>\`

:ref:\`Axis\<enum_Vector2i_Axis\>\` **AXIS_X** = `0`{.docutils .literal}

Enumerated value for the X axis. Returned by
:ref:\`max_axis_index()\<class_Vector2i_method_max_axis_index\>\` and
:ref:\`min_axis_index()\<class_Vector2i_method_min_axis_index\>\`.

:ref:\`Axis\<enum_Vector2i_Axis\>\` **AXIS_Y** = `1`{.docutils .literal}

Enumerated value for the Y axis. Returned by
:ref:\`max_axis_index()\<class_Vector2i_method_max_axis_index\>\` and
:ref:\`min_axis_index()\<class_Vector2i_method_min_axis_index\>\`.
:::

------------------------------------------------------------------------

::: {#constants .classref-descriptions-group .section}
## Constants

**ZERO** = `Vector2i(0, 0)`{.docutils .literal}
:ref:\`🔗\<class_Vector2i_constant_ZERO\>\`

Zero vector, a vector with all components set to `0`{.docutils
.literal}.

**ONE** = `Vector2i(1, 1)`{.docutils .literal}
:ref:\`🔗\<class_Vector2i_constant_ONE\>\`

One vector, a vector with all components set to `1`{.docutils .literal}.

**MIN** = [`Vector2i(-2147483648,`{.docutils
.literal}](.pre)` `{.docutils .literal}[`-2147483648)`{.docutils
.literal}](.pre) :ref:\`🔗\<class_Vector2i_constant_MIN\>\`

Min vector, a vector with all components equal to `INT32_MIN`{.docutils
.literal}. Can be used as a negative integer equivalent of
:ref:\`Vector2.INF\<class_Vector2_constant_INF\>\`.

**MAX** = `Vector2i(2147483647, 2147483647)`{.docutils .literal}
:ref:\`🔗\<class_Vector2i_constant_MAX\>\`

Max vector, a vector with all components equal to `INT32_MAX`{.docutils
.literal}. Can be used as an integer equivalent of
:ref:\`Vector2.INF\<class_Vector2_constant_INF\>\`.

**LEFT** = [`Vector2i(-1,`{.docutils .literal}](.pre)` 0)`{.docutils
.literal} :ref:\`🔗\<class_Vector2i_constant_LEFT\>\`

Left unit vector. Represents the direction of left.

**RIGHT** = `Vector2i(1, 0)`{.docutils .literal}
:ref:\`🔗\<class_Vector2i_constant_RIGHT\>\`

Right unit vector. Represents the direction of right.

**UP** = `Vector2i(0, `{.docutils .literal}[`-1)`{.docutils
.literal}](.pre) :ref:\`🔗\<class_Vector2i_constant_UP\>\`

Up unit vector. Y is down in 2D, so this vector points -Y.

**DOWN** = `Vector2i(0, 1)`{.docutils .literal}
:ref:\`🔗\<class_Vector2i_constant_DOWN\>\`

Down unit vector. Y is down in 2D, so this vector points +Y.
:::

------------------------------------------------------------------------

::: {#property-descriptions .classref-descriptions-group .section}
## Property Descriptions

:ref:\`int\<class_int\>\` **x** = `0`{.docutils .literal}
:ref:\`🔗\<class_Vector2i_property_x\>\`

The vector\'s X component. Also accessible by using the index position
`[0]`{.docutils .literal}.

------------------------------------------------------------------------

:ref:\`int\<class_int\>\` **y** = `0`{.docutils .literal}
:ref:\`🔗\<class_Vector2i_property_y\>\`

The vector\'s Y component. Also accessible by using the index position
`[1]`{.docutils .literal}.
:::

------------------------------------------------------------------------

::: {#constructor-descriptions .classref-descriptions-group .section}
## Constructor Descriptions

:ref:\`Vector2i\<class_Vector2i\>\` **Vector2i**()
:ref:\`🔗\<class_Vector2i_constructor_Vector2i\>\`

Constructs a default-initialized **Vector2i** with all components set to
`0`{.docutils .literal}.

------------------------------------------------------------------------

:ref:\`Vector2i\<class_Vector2i\>\` **Vector2i**(from:
:ref:\`Vector2i\<class_Vector2i\>\`)

Constructs a **Vector2i** as a copy of the given **Vector2i**.

------------------------------------------------------------------------

:ref:\`Vector2i\<class_Vector2i\>\` **Vector2i**(from:
:ref:\`Vector2\<class_Vector2\>\`)

Constructs a new **Vector2i** from the given
:ref:\`Vector2\<class_Vector2\>\` by truncating components\' fractional
parts (rounding towards zero). For a different behavior consider passing
the result of :ref:\`Vector2.ceil()\<class_Vector2_method_ceil\>\`,
:ref:\`Vector2.floor()\<class_Vector2_method_floor\>\` or
:ref:\`Vector2.round()\<class_Vector2_method_round\>\` to this
constructor instead.

------------------------------------------------------------------------

:ref:\`Vector2i\<class_Vector2i\>\` **Vector2i**(x:
:ref:\`int\<class_int\>\`, y: :ref:\`int\<class_int\>\`)

Constructs a new **Vector2i** from the given `x`{.docutils .literal} and
`y`{.docutils .literal}.
:::

------------------------------------------------------------------------

::: {#method-descriptions .classref-descriptions-group .section}
## Method Descriptions

:ref:\`Vector2i\<class_Vector2i\>\` **abs**() \|const\|
:ref:\`🔗\<class_Vector2i_method_abs\>\`

Returns a new vector with all components in absolute values (i.e.
positive).

------------------------------------------------------------------------

:ref:\`float\<class_float\>\` **aspect**() \|const\|
:ref:\`🔗\<class_Vector2i_method_aspect\>\`

Returns the aspect ratio of this vector, the ratio of
:ref:\`x\<class_Vector2i_property_x\>\` to
:ref:\`y\<class_Vector2i_property_y\>\`.

------------------------------------------------------------------------

:ref:\`Vector2i\<class_Vector2i\>\` **clamp**(min:
:ref:\`Vector2i\<class_Vector2i\>\`, max:
:ref:\`Vector2i\<class_Vector2i\>\`) \|const\|
:ref:\`🔗\<class_Vector2i_method_clamp\>\`

Returns a new vector with all components clamped between the components
of `min`{.docutils .literal} and `max`{.docutils .literal}, by running
:ref:\`@GlobalScope.clamp()\<class_@GlobalScope_method_clamp\>\` on
each component.

------------------------------------------------------------------------

:ref:\`Vector2i\<class_Vector2i\>\` **clampi**(min:
:ref:\`int\<class_int\>\`, max: :ref:\`int\<class_int\>\`) \|const\|
:ref:\`🔗\<class_Vector2i_method_clampi\>\`

Returns a new vector with all components clamped between `min`{.docutils
.literal} and `max`{.docutils .literal}, by running
:ref:\`@GlobalScope.clamp()\<class_@GlobalScope_method_clamp\>\` on
each component.

------------------------------------------------------------------------

:ref:\`int\<class_int\>\` **distance_squared_to**(to:
:ref:\`Vector2i\<class_Vector2i\>\`) \|const\|
:ref:\`🔗\<class_Vector2i_method_distance_squared_to\>\`

Returns the squared distance between this vector and `to`{.docutils
.literal}.

This method runs faster than
:ref:\`distance_to()\<class_Vector2i_method_distance_to\>\`, so prefer
it if you need to compare vectors or need the squared distance for some
formula.

------------------------------------------------------------------------

:ref:\`float\<class_float\>\` **distance_to**(to:
:ref:\`Vector2i\<class_Vector2i\>\`) \|const\|
:ref:\`🔗\<class_Vector2i_method_distance_to\>\`

Returns the distance between this vector and `to`{.docutils .literal}.

------------------------------------------------------------------------

:ref:\`float\<class_float\>\` **length**() \|const\|
:ref:\`🔗\<class_Vector2i_method_length\>\`

Returns the length (magnitude) of this vector.

------------------------------------------------------------------------

:ref:\`int\<class_int\>\` **length_squared**() \|const\|
:ref:\`🔗\<class_Vector2i_method_length_squared\>\`

Returns the squared length (squared magnitude) of this vector.

This method runs faster than
:ref:\`length()\<class_Vector2i_method_length\>\`, so prefer it if you
need to compare vectors or need the squared distance for some formula.

------------------------------------------------------------------------

:ref:\`Vector2i\<class_Vector2i\>\` **max**(with:
:ref:\`Vector2i\<class_Vector2i\>\`) \|const\|
:ref:\`🔗\<class_Vector2i_method_max\>\`

Returns the component-wise maximum of this and `with`{.docutils
.literal}, equivalent to
`Vector2i(maxi(x, with.x), maxi(y, with.y))`{.docutils .literal}.

------------------------------------------------------------------------

:ref:\`int\<class_int\>\` **max_axis_index**() \|const\|
:ref:\`🔗\<class_Vector2i_method_max_axis_index\>\`

Returns the axis of the vector\'s highest value. See `AXIS_*`{.docutils
.literal} constants. If all components are equal, this method returns
:ref:\`AXIS_X\<class_Vector2i_constant_AXIS_X\>\`.

------------------------------------------------------------------------

:ref:\`Vector2i\<class_Vector2i\>\` **maxi**(with:
:ref:\`int\<class_int\>\`) \|const\|
:ref:\`🔗\<class_Vector2i_method_maxi\>\`

Returns the component-wise maximum of this and `with`{.docutils
.literal}, equivalent to
`Vector2i(maxi(x, with), maxi(y, with))`{.docutils .literal}.

------------------------------------------------------------------------

:ref:\`Vector2i\<class_Vector2i\>\` **min**(with:
:ref:\`Vector2i\<class_Vector2i\>\`) \|const\|
:ref:\`🔗\<class_Vector2i_method_min\>\`

Returns the component-wise minimum of this and `with`{.docutils
.literal}, equivalent to
`Vector2i(mini(x, with.x), mini(y, with.y))`{.docutils .literal}.

------------------------------------------------------------------------

:ref:\`int\<class_int\>\` **min_axis_index**() \|const\|
:ref:\`🔗\<class_Vector2i_method_min_axis_index\>\`

Returns the axis of the vector\'s lowest value. See `AXIS_*`{.docutils
.literal} constants. If all components are equal, this method returns
:ref:\`AXIS_Y\<class_Vector2i_constant_AXIS_Y\>\`.

------------------------------------------------------------------------

:ref:\`Vector2i\<class_Vector2i\>\` **mini**(with:
:ref:\`int\<class_int\>\`) \|const\|
:ref:\`🔗\<class_Vector2i_method_mini\>\`

Returns the component-wise minimum of this and `with`{.docutils
.literal}, equivalent to
`Vector2i(mini(x, with), mini(y, with))`{.docutils .literal}.

------------------------------------------------------------------------

:ref:\`Vector2i\<class_Vector2i\>\` **sign**() \|const\|
:ref:\`🔗\<class_Vector2i_method_sign\>\`

Returns a new vector with each component set to `1`{.docutils .literal}
if it\'s positive, [`-1`{.docutils .literal}](.pre) if it\'s negative,
and `0`{.docutils .literal} if it\'s zero. The result is identical to
calling :ref:\`@GlobalScope.sign()\<class_@GlobalScope_method_sign\>\`
on each component.

------------------------------------------------------------------------

:ref:\`Vector2i\<class_Vector2i\>\` **snapped**(step:
:ref:\`Vector2i\<class_Vector2i\>\`) \|const\|
:ref:\`🔗\<class_Vector2i_method_snapped\>\`

Returns a new vector with each component snapped to the closest multiple
of the corresponding component in `step`{.docutils .literal}.

------------------------------------------------------------------------

:ref:\`Vector2i\<class_Vector2i\>\` **snappedi**(step:
:ref:\`int\<class_int\>\`) \|const\|
:ref:\`🔗\<class_Vector2i_method_snappedi\>\`

Returns a new vector with each component snapped to the closest multiple
of `step`{.docutils .literal}.
:::

------------------------------------------------------------------------

::: {#operator-descriptions .classref-descriptions-group .section}
## Operator Descriptions

:ref:\`bool\<class_bool\>\` **operator !=**(right:
:ref:\`Vector2i\<class_Vector2i\>\`)
:ref:\`🔗\<class_Vector2i_operator_neq_Vector2i\>\`

Returns `true`{.docutils .literal} if the vectors are not equal.

------------------------------------------------------------------------

:ref:\`Vector2i\<class_Vector2i\>\` **operator %**(right:
:ref:\`Vector2i\<class_Vector2i\>\`)
:ref:\`🔗\<class_Vector2i_operator_mod_Vector2i\>\`

Gets the remainder of each component of the **Vector2i** with the
components of the given **Vector2i**. This operation uses truncated
division, which is often not desired as it does not work well with
negative numbers. Consider using
:ref:\`@GlobalScope.posmod()\<class_@GlobalScope_method_posmod\>\`
instead if you want to handle negative numbers.

``` literal-block

print(Vector2i(10, -20) % Vector2i(7, 8)) # Prints (3, -4)
```

------------------------------------------------------------------------

:ref:\`Vector2i\<class_Vector2i\>\` **operator %**(right:
:ref:\`int\<class_int\>\`)
:ref:\`🔗\<class_Vector2i_operator_mod_int\>\`

Gets the remainder of each component of the **Vector2i** with the given
:ref:\`int\<class_int\>\`. This operation uses truncated division, which
is often not desired as it does not work well with negative numbers.
Consider using
:ref:\`@GlobalScope.posmod()\<class_@GlobalScope_method_posmod\>\`
instead if you want to handle negative numbers.

``` literal-block

print(Vector2i(10, -20) % 7) # Prints (3, -6)
```

------------------------------------------------------------------------

:ref:\`Vector2i\<class_Vector2i\>\` **operator \***(right:
:ref:\`Vector2i\<class_Vector2i\>\`)
:ref:\`🔗\<class_Vector2i_operator_mul_Vector2i\>\`

Multiplies each component of the **Vector2i** by the components of the
given **Vector2i**.

``` literal-block

print(Vector2i(10, 20) * Vector2i(3, 4)) # Prints (30, 80)
```

------------------------------------------------------------------------

:ref:\`Vector2\<class_Vector2\>\` **operator \***(right:
:ref:\`float\<class_float\>\`)
:ref:\`🔗\<class_Vector2i_operator_mul_float\>\`

Multiplies each component of the **Vector2i** by the given
:ref:\`float\<class_float\>\`. Returns a
:ref:\`Vector2\<class_Vector2\>\`.

``` literal-block

print(Vector2i(10, 15) * 0.9) # Prints (9.0, 13.5)
```

------------------------------------------------------------------------

:ref:\`Vector2i\<class_Vector2i\>\` **operator \***(right:
:ref:\`int\<class_int\>\`)
:ref:\`🔗\<class_Vector2i_operator_mul_int\>\`

Multiplies each component of the **Vector2i** by the given
:ref:\`int\<class_int\>\`.

------------------------------------------------------------------------

:ref:\`Vector2i\<class_Vector2i\>\` **operator +**(right:
:ref:\`Vector2i\<class_Vector2i\>\`)
:ref:\`🔗\<class_Vector2i_operator_sum_Vector2i\>\`

Adds each component of the **Vector2i** by the components of the given
**Vector2i**.

``` literal-block

print(Vector2i(10, 20) + Vector2i(3, 4)) # Prints (13, 24)
```

------------------------------------------------------------------------

:ref:\`Vector2i\<class_Vector2i\>\` **operator -**(right:
:ref:\`Vector2i\<class_Vector2i\>\`)
:ref:\`🔗\<class_Vector2i_operator_dif_Vector2i\>\`

Subtracts each component of the **Vector2i** by the components of the
given **Vector2i**.

``` literal-block

print(Vector2i(10, 20) - Vector2i(3, 4)) # Prints (7, 16)
```

------------------------------------------------------------------------

:ref:\`Vector2i\<class_Vector2i\>\` **operator /**(right:
:ref:\`Vector2i\<class_Vector2i\>\`)
:ref:\`🔗\<class_Vector2i_operator_div_Vector2i\>\`

Divides each component of the **Vector2i** by the components of the
given **Vector2i**.

``` literal-block

print(Vector2i(10, 20) / Vector2i(2, 5)) # Prints (5, 4)
```

------------------------------------------------------------------------

:ref:\`Vector2\<class_Vector2\>\` **operator /**(right:
:ref:\`float\<class_float\>\`)
:ref:\`🔗\<class_Vector2i_operator_div_float\>\`

Divides each component of the **Vector2i** by the given
:ref:\`float\<class_float\>\`. Returns a
:ref:\`Vector2\<class_Vector2\>\`.

``` literal-block

print(Vector2i(1, 2) / 2.5) # Prints (0.4, 0.8)
```

------------------------------------------------------------------------

:ref:\`Vector2i\<class_Vector2i\>\` **operator /**(right:
:ref:\`int\<class_int\>\`)
:ref:\`🔗\<class_Vector2i_operator_div_int\>\`

Divides each component of the **Vector2i** by the given
:ref:\`int\<class_int\>\`.

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **operator \<**(right:
:ref:\`Vector2i\<class_Vector2i\>\`)
:ref:\`🔗\<class_Vector2i_operator_lt_Vector2i\>\`

Compares two **Vector2i** vectors by first checking if the X value of
the left vector is less than the X value of the `right`{.docutils
.literal} vector. If the X values are exactly equal, then it repeats
this check with the Y values of the two vectors. This operator is useful
for sorting vectors.

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **operator \<=**(right:
:ref:\`Vector2i\<class_Vector2i\>\`)
:ref:\`🔗\<class_Vector2i_operator_lte_Vector2i\>\`

Compares two **Vector2i** vectors by first checking if the X value of
the left vector is less than or equal to the X value of the
`right`{.docutils .literal} vector. If the X values are exactly equal,
then it repeats this check with the Y values of the two vectors. This
operator is useful for sorting vectors.

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **operator ==**(right:
:ref:\`Vector2i\<class_Vector2i\>\`)
:ref:\`🔗\<class_Vector2i_operator_eq_Vector2i\>\`

Returns `true`{.docutils .literal} if the vectors are equal.

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **operator \>**(right:
:ref:\`Vector2i\<class_Vector2i\>\`)
:ref:\`🔗\<class_Vector2i_operator_gt_Vector2i\>\`

Compares two **Vector2i** vectors by first checking if the X value of
the left vector is greater than the X value of the `right`{.docutils
.literal} vector. If the X values are exactly equal, then it repeats
this check with the Y values of the two vectors. This operator is useful
for sorting vectors.

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **operator \>=**(right:
:ref:\`Vector2i\<class_Vector2i\>\`)
:ref:\`🔗\<class_Vector2i_operator_gte_Vector2i\>\`

Compares two **Vector2i** vectors by first checking if the X value of
the left vector is greater than or equal to the X value of the
`right`{.docutils .literal} vector. If the X values are exactly equal,
then it repeats this check with the Y values of the two vectors. This
operator is useful for sorting vectors.

------------------------------------------------------------------------

:ref:\`int\<class_int\>\` **operator \[\]**(index:
:ref:\`int\<class_int\>\`)
:ref:\`🔗\<class_Vector2i_operator_idx_int\>\`

Access vector components using their `index`{.docutils .literal}.
`v[0]`{.docutils .literal} is equivalent to `v.x`{.docutils .literal},
and `v[1]`{.docutils .literal} is equivalent to `v.y`{.docutils
.literal}.

------------------------------------------------------------------------

:ref:\`Vector2i\<class_Vector2i\>\` **operator unary+**()
:ref:\`🔗\<class_Vector2i_operator_unplus\>\`

Returns the same value as if the `+`{.docutils .literal} was not there.
Unary `+`{.docutils .literal} does nothing, but sometimes it can make
your code more readable.

------------------------------------------------------------------------

:ref:\`Vector2i\<class_Vector2i\>\` **operator unary-**()
:ref:\`🔗\<class_Vector2i_operator_unminus\>\`

Returns the negative value of the **Vector2i**. This is the same as
writing [`Vector2i(-v.x,`{.docutils .literal}](.pre)` `{.docutils
.literal}[`-v.y)`{.docutils .literal}](.pre). This operation flips the
direction of the vector while keeping the same magnitude.
:::
:::::::::::::::
::::::::::::::::
