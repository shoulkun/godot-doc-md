::::::::::::: document
  ------------- ------
  github_url:   hide
  ------------- ------

:::::::::::: {#packedvector2array .section}
[]{#class-packedvector2array}

# PackedVector2Array

A packed array of :ref:\`Vector2\<class_Vector2\>\`s.

:::: {#description .classref-introduction-group .section}
## Description

An array specifically designed to hold
:ref:\`Vector2\<class_Vector2\>\`. Packs data tightly, so it saves
memory for large array sizes.

**Differences between packed arrays, typed arrays, and untyped arrays:**
Packed arrays are generally faster to iterate on and modify compared to
a typed array of the same type (e.g. **PackedVector2Array** versus
`Array[Vector2]`{.docutils .literal}). Also, packed arrays consume less
memory. As a downside, packed arrays are less flexible as they don\'t
offer as many convenience methods such as
:ref:\`Array.map()\<class_Array_method_map\>\`. Typed arrays are in turn
faster to iterate on and modify than untyped arrays.

**Note:** Packed arrays are always passed by reference. To get a copy of
an array that can be modified independently of the original array, use
:ref:\`duplicate()\<class_PackedVector2Array_method_duplicate\>\`. This
is *not* the case for built-in properties and methods. In these cases
the returned packed array is a copy, and changing it will *not* affect
the original value. To update a built-in property of this type, modify
the returned array and then assign it to the property again.

::: {.admonition .note}
Note

There are notable differences when using this API with C#. See
:ref:\`doc_c_sharp_differences\` for more information.
:::
::::

::: {#tutorials .classref-introduction-group .section}
## Tutorials

- [Grid-based Navigation with AStarGrid2D
  Demo](https://godotengine.org/asset-library/asset/2723){.reference
  .external}
:::

::: {#constructors .classref-reftable-group .section}
## Constructors

  --------------------------------------------------------- -------------------------------------------------------------------------------------------------------------------------------------------------------
  :ref:\`PackedVector2Array\<class_PackedVector2Array\>\`   :ref:\`PackedVector2Array\<class_PackedVector2Array_constructor_PackedVector2Array\>\`()
  :ref:\`PackedVector2Array\<class_PackedVector2Array\>\`   :ref:\`PackedVector2Array\<class_PackedVector2Array_constructor_PackedVector2Array\>\`(from: :ref:\`PackedVector2Array\<class_PackedVector2Array\>\`)
  :ref:\`PackedVector2Array\<class_PackedVector2Array\>\`   :ref:\`PackedVector2Array\<class_PackedVector2Array_constructor_PackedVector2Array\>\`(from: :ref:\`Array\<class_Array\>\`)
  --------------------------------------------------------- -------------------------------------------------------------------------------------------------------------------------------------------------------
:::

::: {#methods .classref-reftable-group .section}
## Methods

  --------------------------------------------------------- -------------------------------------------------------------------------------------------------------------------------------------------------------------
  :ref:\`bool\<class_bool\>\`                               :ref:\`append\<class_PackedVector2Array_method_append\>\`(value: :ref:\`Vector2\<class_Vector2\>\`)
  \|void\|                                                  :ref:\`append_array\<class_PackedVector2Array_method_append_array\>\`(array: :ref:\`PackedVector2Array\<class_PackedVector2Array\>\`)
  :ref:\`int\<class_int\>\`                                 :ref:\`bsearch\<class_PackedVector2Array_method_bsearch\>\`(value: :ref:\`Vector2\<class_Vector2\>\`, before: :ref:\`bool\<class_bool\>\` = true) \|const\|
  \|void\|                                                  :ref:\`clear\<class_PackedVector2Array_method_clear\>\`()
  :ref:\`int\<class_int\>\`                                 :ref:\`count\<class_PackedVector2Array_method_count\>\`(value: :ref:\`Vector2\<class_Vector2\>\`) \|const\|
  :ref:\`PackedVector2Array\<class_PackedVector2Array\>\`   :ref:\`duplicate\<class_PackedVector2Array_method_duplicate\>\`() \|const\|
  :ref:\`bool\<class_bool\>\`                               :ref:\`erase\<class_PackedVector2Array_method_erase\>\`(value: :ref:\`Vector2\<class_Vector2\>\`)
  \|void\|                                                  :ref:\`fill\<class_PackedVector2Array_method_fill\>\`(value: :ref:\`Vector2\<class_Vector2\>\`)
  :ref:\`int\<class_int\>\`                                 :ref:\`find\<class_PackedVector2Array_method_find\>\`(value: :ref:\`Vector2\<class_Vector2\>\`, from: :ref:\`int\<class_int\>\` = 0) \|const\|
  :ref:\`Vector2\<class_Vector2\>\`                         :ref:\`get\<class_PackedVector2Array_method_get\>\`(index: :ref:\`int\<class_int\>\`) \|const\|
  :ref:\`bool\<class_bool\>\`                               :ref:\`has\<class_PackedVector2Array_method_has\>\`(value: :ref:\`Vector2\<class_Vector2\>\`) \|const\|
  :ref:\`int\<class_int\>\`                                 :ref:\`insert\<class_PackedVector2Array_method_insert\>\`(at_index: :ref:\`int\<class_int\>\`, value: :ref:\`Vector2\<class_Vector2\>\`)
  :ref:\`bool\<class_bool\>\`                               :ref:\`is_empty\<class_PackedVector2Array_method_is_empty\>\`() \|const\|
  :ref:\`bool\<class_bool\>\`                               :ref:\`push_back\<class_PackedVector2Array_method_push_back\>\`(value: :ref:\`Vector2\<class_Vector2\>\`)
  \|void\|                                                  :ref:\`remove_at\<class_PackedVector2Array_method_remove_at\>\`(index: :ref:\`int\<class_int\>\`)
  :ref:\`int\<class_int\>\`                                 :ref:\`resize\<class_PackedVector2Array_method_resize\>\`(new_size: :ref:\`int\<class_int\>\`)
  \|void\|                                                  :ref:\`reverse\<class_PackedVector2Array_method_reverse\>\`()
  :ref:\`int\<class_int\>\`                                 :ref:\`rfind\<class_PackedVector2Array_method_rfind\>\`(value: :ref:\`Vector2\<class_Vector2\>\`, from: :ref:\`int\<class_int\>\` = -1) \|const\|
  \|void\|                                                  :ref:\`set\<class_PackedVector2Array_method_set\>\`(index: :ref:\`int\<class_int\>\`, value: :ref:\`Vector2\<class_Vector2\>\`)
  :ref:\`int\<class_int\>\`                                 :ref:\`size\<class_PackedVector2Array_method_size\>\`() \|const\|
  :ref:\`PackedVector2Array\<class_PackedVector2Array\>\`   :ref:\`slice\<class_PackedVector2Array_method_slice\>\`(begin: :ref:\`int\<class_int\>\`, end: :ref:\`int\<class_int\>\` = 2147483647) \|const\|
  \|void\|                                                  :ref:\`sort\<class_PackedVector2Array_method_sort\>\`()
  :ref:\`PackedByteArray\<class_PackedByteArray\>\`         :ref:\`to_byte_array\<class_PackedVector2Array_method_to_byte_array\>\`() \|const\|
  --------------------------------------------------------- -------------------------------------------------------------------------------------------------------------------------------------------------------------
:::

::: {#operators .classref-reftable-group .section}
## Operators

  --------------------------------------------------------- --------------------------------------------------------------------------------------------------------------------------------------------------
  :ref:\`bool\<class_bool\>\`                               :ref:\`operator !=\<class_PackedVector2Array_operator_neq_PackedVector2Array\>\`(right: :ref:\`PackedVector2Array\<class_PackedVector2Array\>\`)
  :ref:\`PackedVector2Array\<class_PackedVector2Array\>\`   :ref:\`operator \*\<class_PackedVector2Array_operator_mul_Transform2D\>\`(right: :ref:\`Transform2D\<class_Transform2D\>\`)
  :ref:\`PackedVector2Array\<class_PackedVector2Array\>\`   :ref:\`operator +\<class_PackedVector2Array_operator_sum_PackedVector2Array\>\`(right: :ref:\`PackedVector2Array\<class_PackedVector2Array\>\`)
  :ref:\`bool\<class_bool\>\`                               :ref:\`operator ==\<class_PackedVector2Array_operator_eq_PackedVector2Array\>\`(right: :ref:\`PackedVector2Array\<class_PackedVector2Array\>\`)
  :ref:\`Vector2\<class_Vector2\>\`                         :ref:\`operator \[\]\<class_PackedVector2Array_operator_idx_int\>\`(index: :ref:\`int\<class_int\>\`)
  --------------------------------------------------------- --------------------------------------------------------------------------------------------------------------------------------------------------
:::

------------------------------------------------------------------------

::: {#constructor-descriptions .classref-descriptions-group .section}
## Constructor Descriptions

:ref:\`PackedVector2Array\<class_PackedVector2Array\>\`
**PackedVector2Array**()
:ref:\`🔗\<class_PackedVector2Array_constructor_PackedVector2Array\>\`

Constructs an empty **PackedVector2Array**.

------------------------------------------------------------------------

:ref:\`PackedVector2Array\<class_PackedVector2Array\>\`
**PackedVector2Array**(from:
:ref:\`PackedVector2Array\<class_PackedVector2Array\>\`)

Constructs a **PackedVector2Array** as a copy of the given
**PackedVector2Array**.

------------------------------------------------------------------------

:ref:\`PackedVector2Array\<class_PackedVector2Array\>\`
**PackedVector2Array**(from: :ref:\`Array\<class_Array\>\`)

Constructs a new **PackedVector2Array**. Optionally, you can pass in a
generic :ref:\`Array\<class_Array\>\` that will be converted.

**Note:** When initializing a **PackedVector2Array** with elements, it
must be initialized with an :ref:\`Array\<class_Array\>\` of
:ref:\`Vector2\<class_Vector2\>\` values:

``` literal-block

var array = PackedVector2Array([Vector2(12, 34), Vector2(56, 78)])
```
:::

------------------------------------------------------------------------

::: {#method-descriptions .classref-descriptions-group .section}
## Method Descriptions

:ref:\`bool\<class_bool\>\` **append**(value:
:ref:\`Vector2\<class_Vector2\>\`)
:ref:\`🔗\<class_PackedVector2Array_method_append\>\`

Appends an element at the end of the array (alias of
:ref:\`push_back()\<class_PackedVector2Array_method_push_back\>\`).

------------------------------------------------------------------------

\|void\| **append_array**(array:
:ref:\`PackedVector2Array\<class_PackedVector2Array\>\`)
:ref:\`🔗\<class_PackedVector2Array_method_append_array\>\`

Appends a **PackedVector2Array** at the end of this array.

------------------------------------------------------------------------

:ref:\`int\<class_int\>\` **bsearch**(value:
:ref:\`Vector2\<class_Vector2\>\`, before: :ref:\`bool\<class_bool\>\` =
true) \|const\| :ref:\`🔗\<class_PackedVector2Array_method_bsearch\>\`

Finds the index of an existing value (or the insertion index that
maintains sorting order, if the value is not yet present in the array)
using binary search. Optionally, a `before`{.docutils .literal}
specifier can be passed. If `false`{.docutils .literal}, the returned
index comes after all existing entries of the value in the array.

**Note:** Calling
:ref:\`bsearch()\<class_PackedVector2Array_method_bsearch\>\` on an
unsorted array results in unexpected behavior.

**Note:** Vectors with
:ref:\`@GDScript.NAN\<class_@GDScript_constant_NAN\>\` elements don\'t
behave the same as other vectors. Therefore, the results from this
method may not be accurate if NaNs are included.

------------------------------------------------------------------------

\|void\| **clear**()
:ref:\`🔗\<class_PackedVector2Array_method_clear\>\`

Clears the array. This is equivalent to using
:ref:\`resize()\<class_PackedVector2Array_method_resize\>\` with a size
of `0`{.docutils .literal}.

------------------------------------------------------------------------

:ref:\`int\<class_int\>\` **count**(value:
:ref:\`Vector2\<class_Vector2\>\`) \|const\|
:ref:\`🔗\<class_PackedVector2Array_method_count\>\`

Returns the number of times an element is in the array.

**Note:** Vectors with
:ref:\`@GDScript.NAN\<class_@GDScript_constant_NAN\>\` elements don\'t
behave the same as other vectors. Therefore, the results from this
method may not be accurate if NaNs are included.

------------------------------------------------------------------------

:ref:\`PackedVector2Array\<class_PackedVector2Array\>\` **duplicate**()
\|const\| :ref:\`🔗\<class_PackedVector2Array_method_duplicate\>\`

Creates a copy of the array, and returns it.

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **erase**(value:
:ref:\`Vector2\<class_Vector2\>\`)
:ref:\`🔗\<class_PackedVector2Array_method_erase\>\`

Removes the first occurrence of a value from the array and returns
`true`{.docutils .literal}. If the value does not exist in the array,
nothing happens and `false`{.docutils .literal} is returned. To remove
an element by index, use
:ref:\`remove_at()\<class_PackedVector2Array_method_remove_at\>\`
instead.

**Note:** Vectors with
:ref:\`@GDScript.NAN\<class_@GDScript_constant_NAN\>\` elements don\'t
behave the same as other vectors. Therefore, the results from this
method may not be accurate if NaNs are included.

------------------------------------------------------------------------

\|void\| **fill**(value: :ref:\`Vector2\<class_Vector2\>\`)
:ref:\`🔗\<class_PackedVector2Array_method_fill\>\`

Assigns the given value to all elements in the array. This can typically
be used together with
:ref:\`resize()\<class_PackedVector2Array_method_resize\>\` to create an
array with a given size and initialized elements.

------------------------------------------------------------------------

:ref:\`int\<class_int\>\` **find**(value:
:ref:\`Vector2\<class_Vector2\>\`, from: :ref:\`int\<class_int\>\` = 0)
\|const\| :ref:\`🔗\<class_PackedVector2Array_method_find\>\`

Searches the array for a value and returns its index or [`-1`{.docutils
.literal}](.pre) if not found. Optionally, the initial search index can
be passed.

**Note:** Vectors with
:ref:\`@GDScript.NAN\<class_@GDScript_constant_NAN\>\` elements don\'t
behave the same as other vectors. Therefore, the results from this
method may not be accurate if NaNs are included.

------------------------------------------------------------------------

:ref:\`Vector2\<class_Vector2\>\` **get**(index:
:ref:\`int\<class_int\>\`) \|const\|
:ref:\`🔗\<class_PackedVector2Array_method_get\>\`

Returns the :ref:\`Vector2\<class_Vector2\>\` at the given
`index`{.docutils .literal} in the array. If `index`{.docutils .literal}
is out-of-bounds or negative, this method fails and returns
`Vector2(0, 0)`{.docutils .literal}.

This method is similar (but not identical) to the `[]`{.docutils
.literal} operator. Most notably, when this method fails, it doesn\'t
pause project execution if run from the editor.

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **has**(value:
:ref:\`Vector2\<class_Vector2\>\`) \|const\|
:ref:\`🔗\<class_PackedVector2Array_method_has\>\`

Returns `true`{.docutils .literal} if the array contains
`value`{.docutils .literal}.

**Note:** Vectors with
:ref:\`@GDScript.NAN\<class_@GDScript_constant_NAN\>\` elements don\'t
behave the same as other vectors. Therefore, the results from this
method may not be accurate if NaNs are included.

------------------------------------------------------------------------

:ref:\`int\<class_int\>\` **insert**(at_index:
:ref:\`int\<class_int\>\`, value: :ref:\`Vector2\<class_Vector2\>\`)
:ref:\`🔗\<class_PackedVector2Array_method_insert\>\`

Inserts a new element at a given position in the array. The position
must be valid, or at the end of the array (`idx == size()`{.docutils
.literal}).

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **is_empty**() \|const\|
:ref:\`🔗\<class_PackedVector2Array_method_is_empty\>\`

Returns `true`{.docutils .literal} if the array is empty.

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **push_back**(value:
:ref:\`Vector2\<class_Vector2\>\`)
:ref:\`🔗\<class_PackedVector2Array_method_push_back\>\`

Inserts a :ref:\`Vector2\<class_Vector2\>\` at the end.

------------------------------------------------------------------------

\|void\| **remove_at**(index: :ref:\`int\<class_int\>\`)
:ref:\`🔗\<class_PackedVector2Array_method_remove_at\>\`

Removes an element from the array by index.

------------------------------------------------------------------------

:ref:\`int\<class_int\>\` **resize**(new_size:
:ref:\`int\<class_int\>\`)
:ref:\`🔗\<class_PackedVector2Array_method_resize\>\`

Sets the size of the array. If the array is grown, reserves elements at
the end of the array. If the array is shrunk, truncates the array to the
new size. Calling
:ref:\`resize()\<class_PackedVector2Array_method_resize\>\` once and
assigning the new values is faster than adding new elements one by one.

Returns :ref:\`@GlobalScope.OK\<class_@GlobalScope_constant_OK\>\` on
success, or one of the following
:ref:\`Error\<enum_@GlobalScope_Error\>\` constants if this method
fails:
:ref:\`@GlobalScope.ERR_INVALID_PARAMETER\<class_@GlobalScope_constant_ERR_INVALID_PARAMETER\>\`
if the size is negative, or
:ref:\`@GlobalScope.ERR_OUT_OF_MEMORY\<class_@GlobalScope_constant_ERR_OUT_OF_MEMORY\>\`
if allocations fail. Use
:ref:\`size()\<class_PackedVector2Array_method_size\>\` to find the
actual size of the array after resize.

------------------------------------------------------------------------

\|void\| **reverse**()
:ref:\`🔗\<class_PackedVector2Array_method_reverse\>\`

Reverses the order of the elements in the array.

------------------------------------------------------------------------

:ref:\`int\<class_int\>\` **rfind**(value:
:ref:\`Vector2\<class_Vector2\>\`, from: :ref:\`int\<class_int\>\` = -1)
\|const\| :ref:\`🔗\<class_PackedVector2Array_method_rfind\>\`

Searches the array in reverse order. Optionally, a start search index
can be passed. If negative, the start index is considered relative to
the end of the array.

**Note:** Vectors with
:ref:\`@GDScript.NAN\<class_@GDScript_constant_NAN\>\` elements don\'t
behave the same as other vectors. Therefore, the results from this
method may not be accurate if NaNs are included.

------------------------------------------------------------------------

\|void\| **set**(index: :ref:\`int\<class_int\>\`, value:
:ref:\`Vector2\<class_Vector2\>\`)
:ref:\`🔗\<class_PackedVector2Array_method_set\>\`

Changes the :ref:\`Vector2\<class_Vector2\>\` at the given index.

------------------------------------------------------------------------

:ref:\`int\<class_int\>\` **size**() \|const\|
:ref:\`🔗\<class_PackedVector2Array_method_size\>\`

Returns the number of elements in the array.

------------------------------------------------------------------------

:ref:\`PackedVector2Array\<class_PackedVector2Array\>\` **slice**(begin:
:ref:\`int\<class_int\>\`, end: :ref:\`int\<class_int\>\` = 2147483647)
\|const\| :ref:\`🔗\<class_PackedVector2Array_method_slice\>\`

Returns the slice of the **PackedVector2Array**, from `begin`{.docutils
.literal} (inclusive) to `end`{.docutils .literal} (exclusive), as a new
**PackedVector2Array**.

The absolute value of `begin`{.docutils .literal} and `end`{.docutils
.literal} will be clamped to the array size, so the default value for
`end`{.docutils .literal} makes it slice to the size of the array by
default (i.e. `arr.slice(1)`{.docutils .literal} is a shorthand for
`arr.slice(1, `{.docutils .literal}[`arr.size())`{.docutils
.literal}](.pre)).

If either `begin`{.docutils .literal} or `end`{.docutils .literal} are
negative, they will be relative to the end of the array (i.e.
`arr.slice(0, `{.docutils .literal}[`-2)`{.docutils .literal}](.pre) is
a shorthand for `arr.slice(0, arr.size() - 2)`{.docutils .literal}).

------------------------------------------------------------------------

\|void\| **sort**() :ref:\`🔗\<class_PackedVector2Array_method_sort\>\`

Sorts the elements of the array in ascending order.

**Note:** Vectors with
:ref:\`@GDScript.NAN\<class_@GDScript_constant_NAN\>\` elements don\'t
behave the same as other vectors. Therefore, the results from this
method may not be accurate if NaNs are included.

------------------------------------------------------------------------

:ref:\`PackedByteArray\<class_PackedByteArray\>\` **to_byte_array**()
\|const\| :ref:\`🔗\<class_PackedVector2Array_method_to_byte_array\>\`

Returns a :ref:\`PackedByteArray\<class_PackedByteArray\>\` with each
vector encoded as bytes.
:::

------------------------------------------------------------------------

::: {#operator-descriptions .classref-descriptions-group .section}
## Operator Descriptions

:ref:\`bool\<class_bool\>\` **operator !=**(right:
:ref:\`PackedVector2Array\<class_PackedVector2Array\>\`)
:ref:\`🔗\<class_PackedVector2Array_operator_neq_PackedVector2Array\>\`

Returns `true`{.docutils .literal} if contents of the arrays differ.

------------------------------------------------------------------------

:ref:\`PackedVector2Array\<class_PackedVector2Array\>\` **operator
\***(right: :ref:\`Transform2D\<class_Transform2D\>\`)
:ref:\`🔗\<class_PackedVector2Array_operator_mul_Transform2D\>\`

Returns a new **PackedVector2Array** with all vectors in this array
inversely transformed (multiplied) by the given
:ref:\`Transform2D\<class_Transform2D\>\` transformation matrix, under
the assumption that the transformation basis is orthonormal (i.e.
rotation/reflection is fine, scaling/skew is not).

`array * transform`{.docutils .literal} is equivalent to
`transform.inverse() * array`{.docutils .literal}. See
:ref:\`Transform2D.inverse()\<class_Transform2D_method_inverse\>\`.

For transforming by inverse of an affine transformation (e.g. with
scaling) `transform.affine_inverse() * array`{.docutils .literal} can be
used instead. See
:ref:\`Transform2D.affine_inverse()\<class_Transform2D_method_affine_inverse\>\`.

------------------------------------------------------------------------

:ref:\`PackedVector2Array\<class_PackedVector2Array\>\` **operator
+**(right: :ref:\`PackedVector2Array\<class_PackedVector2Array\>\`)
:ref:\`🔗\<class_PackedVector2Array_operator_sum_PackedVector2Array\>\`

Returns a new **PackedVector2Array** with contents of `right`{.docutils
.literal} added at the end of this array. For better performance,
consider using
:ref:\`append_array()\<class_PackedVector2Array_method_append_array\>\`
instead.

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **operator ==**(right:
:ref:\`PackedVector2Array\<class_PackedVector2Array\>\`)
:ref:\`🔗\<class_PackedVector2Array_operator_eq_PackedVector2Array\>\`

Returns `true`{.docutils .literal} if contents of both arrays are the
same, i.e. they have all equal :ref:\`Vector2\<class_Vector2\>\`s at the
corresponding indices.

------------------------------------------------------------------------

:ref:\`Vector2\<class_Vector2\>\` **operator \[\]**(index:
:ref:\`int\<class_int\>\`)
:ref:\`🔗\<class_PackedVector2Array_operator_idx_int\>\`

Returns the :ref:\`Vector2\<class_Vector2\>\` at index `index`{.docutils
.literal}. Negative indices can be used to access the elements starting
from the end. Using index out of array\'s bounds will result in an
error.
:::
::::::::::::
:::::::::::::
