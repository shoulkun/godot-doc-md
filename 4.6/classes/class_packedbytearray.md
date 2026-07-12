:::::::::::: document
  ------------- ------
  github_url:   hide
  ------------- ------

::::::::::: {#packedbytearray .section}
[]{#class-packedbytearray}

# PackedByteArray

A packed array of bytes.

:::: {#description .classref-introduction-group .section}
## Description

An array specifically designed to hold bytes. Packs data tightly, so it
saves memory for large array sizes.

**PackedByteArray** also provides methods to encode/decode various types
to/from bytes. The way values are encoded is an implementation detail
and shouldn\'t be relied upon when interacting with external apps.

**Note:** Packed arrays are always passed by reference. To get a copy of
an array that can be modified independently of the original array, use
:ref:\`duplicate()\<class_PackedByteArray_method_duplicate\>\`. This is
*not* the case for built-in properties and methods. In these cases the
returned packed array is a copy, and changing it will *not* affect the
original value. To update a built-in property of this type, modify the
returned array and then assign it to the property again.

::: {.admonition .note}
Note

There are notable differences when using this API with C#. See
:ref:\`doc_c_sharp_differences\` for more information.
:::
::::

::: {#constructors .classref-reftable-group .section}
## Constructors

  --------------------------------------------------- ----------------------------------------------------------------------------------------------------------------------------------------
  :ref:\`PackedByteArray\<class_PackedByteArray\>\`   :ref:\`PackedByteArray\<class_PackedByteArray_constructor_PackedByteArray\>\`()
  :ref:\`PackedByteArray\<class_PackedByteArray\>\`   :ref:\`PackedByteArray\<class_PackedByteArray_constructor_PackedByteArray\>\`(from: :ref:\`PackedByteArray\<class_PackedByteArray\>\`)
  :ref:\`PackedByteArray\<class_PackedByteArray\>\`   :ref:\`PackedByteArray\<class_PackedByteArray_constructor_PackedByteArray\>\`(from: :ref:\`Array\<class_Array\>\`)
  --------------------------------------------------- ----------------------------------------------------------------------------------------------------------------------------------------
:::

::: {#methods .classref-reftable-group .section}
## Methods

  --------------------------------------------------------- ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------
  :ref:\`bool\<class_bool\>\`                               :ref:\`append\<class_PackedByteArray_method_append\>\`(value: :ref:\`int\<class_int\>\`)
  \|void\|                                                  :ref:\`append_array\<class_PackedByteArray_method_append_array\>\`(array: :ref:\`PackedByteArray\<class_PackedByteArray\>\`)
  :ref:\`int\<class_int\>\`                                 :ref:\`bsearch\<class_PackedByteArray_method_bsearch\>\`(value: :ref:\`int\<class_int\>\`, before: :ref:\`bool\<class_bool\>\` = true) \|const\|
  \|void\|                                                  :ref:\`bswap16\<class_PackedByteArray_method_bswap16\>\`(offset: :ref:\`int\<class_int\>\` = 0, count: :ref:\`int\<class_int\>\` = -1)
  \|void\|                                                  :ref:\`bswap32\<class_PackedByteArray_method_bswap32\>\`(offset: :ref:\`int\<class_int\>\` = 0, count: :ref:\`int\<class_int\>\` = -1)
  \|void\|                                                  :ref:\`bswap64\<class_PackedByteArray_method_bswap64\>\`(offset: :ref:\`int\<class_int\>\` = 0, count: :ref:\`int\<class_int\>\` = -1)
  \|void\|                                                  :ref:\`clear\<class_PackedByteArray_method_clear\>\`()
  :ref:\`PackedByteArray\<class_PackedByteArray\>\`         :ref:\`compress\<class_PackedByteArray_method_compress\>\`(compression_mode: :ref:\`int\<class_int\>\` = 0) \|const\|
  :ref:\`int\<class_int\>\`                                 :ref:\`count\<class_PackedByteArray_method_count\>\`(value: :ref:\`int\<class_int\>\`) \|const\|
  :ref:\`float\<class_float\>\`                             :ref:\`decode_double\<class_PackedByteArray_method_decode_double\>\`(byte_offset: :ref:\`int\<class_int\>\`) \|const\|
  :ref:\`float\<class_float\>\`                             :ref:\`decode_float\<class_PackedByteArray_method_decode_float\>\`(byte_offset: :ref:\`int\<class_int\>\`) \|const\|
  :ref:\`float\<class_float\>\`                             :ref:\`decode_half\<class_PackedByteArray_method_decode_half\>\`(byte_offset: :ref:\`int\<class_int\>\`) \|const\|
  :ref:\`int\<class_int\>\`                                 :ref:\`decode_s8\<class_PackedByteArray_method_decode_s8\>\`(byte_offset: :ref:\`int\<class_int\>\`) \|const\|
  :ref:\`int\<class_int\>\`                                 :ref:\`decode_s16\<class_PackedByteArray_method_decode_s16\>\`(byte_offset: :ref:\`int\<class_int\>\`) \|const\|
  :ref:\`int\<class_int\>\`                                 :ref:\`decode_s32\<class_PackedByteArray_method_decode_s32\>\`(byte_offset: :ref:\`int\<class_int\>\`) \|const\|
  :ref:\`int\<class_int\>\`                                 :ref:\`decode_s64\<class_PackedByteArray_method_decode_s64\>\`(byte_offset: :ref:\`int\<class_int\>\`) \|const\|
  :ref:\`int\<class_int\>\`                                 :ref:\`decode_u8\<class_PackedByteArray_method_decode_u8\>\`(byte_offset: :ref:\`int\<class_int\>\`) \|const\|
  :ref:\`int\<class_int\>\`                                 :ref:\`decode_u16\<class_PackedByteArray_method_decode_u16\>\`(byte_offset: :ref:\`int\<class_int\>\`) \|const\|
  :ref:\`int\<class_int\>\`                                 :ref:\`decode_u32\<class_PackedByteArray_method_decode_u32\>\`(byte_offset: :ref:\`int\<class_int\>\`) \|const\|
  :ref:\`int\<class_int\>\`                                 :ref:\`decode_u64\<class_PackedByteArray_method_decode_u64\>\`(byte_offset: :ref:\`int\<class_int\>\`) \|const\|
  :ref:\`Variant\<class_Variant\>\`                         :ref:\`decode_var\<class_PackedByteArray_method_decode_var\>\`(byte_offset: :ref:\`int\<class_int\>\`, allow_objects: :ref:\`bool\<class_bool\>\` = false) \|const\|
  :ref:\`int\<class_int\>\`                                 :ref:\`decode_var_size\<class_PackedByteArray_method_decode_var_size\>\`(byte_offset: :ref:\`int\<class_int\>\`, allow_objects: :ref:\`bool\<class_bool\>\` = false) \|const\|
  :ref:\`PackedByteArray\<class_PackedByteArray\>\`         :ref:\`decompress\<class_PackedByteArray_method_decompress\>\`(buffer_size: :ref:\`int\<class_int\>\`, compression_mode: :ref:\`int\<class_int\>\` = 0) \|const\|
  :ref:\`PackedByteArray\<class_PackedByteArray\>\`         :ref:\`decompress_dynamic\<class_PackedByteArray_method_decompress_dynamic\>\`(max_output_size: :ref:\`int\<class_int\>\`, compression_mode: :ref:\`int\<class_int\>\` = 0) \|const\|
  :ref:\`PackedByteArray\<class_PackedByteArray\>\`         :ref:\`duplicate\<class_PackedByteArray_method_duplicate\>\`() \|const\|
  \|void\|                                                  :ref:\`encode_double\<class_PackedByteArray_method_encode_double\>\`(byte_offset: :ref:\`int\<class_int\>\`, value: :ref:\`float\<class_float\>\`)
  \|void\|                                                  :ref:\`encode_float\<class_PackedByteArray_method_encode_float\>\`(byte_offset: :ref:\`int\<class_int\>\`, value: :ref:\`float\<class_float\>\`)
  \|void\|                                                  :ref:\`encode_half\<class_PackedByteArray_method_encode_half\>\`(byte_offset: :ref:\`int\<class_int\>\`, value: :ref:\`float\<class_float\>\`)
  \|void\|                                                  :ref:\`encode_s8\<class_PackedByteArray_method_encode_s8\>\`(byte_offset: :ref:\`int\<class_int\>\`, value: :ref:\`int\<class_int\>\`)
  \|void\|                                                  :ref:\`encode_s16\<class_PackedByteArray_method_encode_s16\>\`(byte_offset: :ref:\`int\<class_int\>\`, value: :ref:\`int\<class_int\>\`)
  \|void\|                                                  :ref:\`encode_s32\<class_PackedByteArray_method_encode_s32\>\`(byte_offset: :ref:\`int\<class_int\>\`, value: :ref:\`int\<class_int\>\`)
  \|void\|                                                  :ref:\`encode_s64\<class_PackedByteArray_method_encode_s64\>\`(byte_offset: :ref:\`int\<class_int\>\`, value: :ref:\`int\<class_int\>\`)
  \|void\|                                                  :ref:\`encode_u8\<class_PackedByteArray_method_encode_u8\>\`(byte_offset: :ref:\`int\<class_int\>\`, value: :ref:\`int\<class_int\>\`)
  \|void\|                                                  :ref:\`encode_u16\<class_PackedByteArray_method_encode_u16\>\`(byte_offset: :ref:\`int\<class_int\>\`, value: :ref:\`int\<class_int\>\`)
  \|void\|                                                  :ref:\`encode_u32\<class_PackedByteArray_method_encode_u32\>\`(byte_offset: :ref:\`int\<class_int\>\`, value: :ref:\`int\<class_int\>\`)
  \|void\|                                                  :ref:\`encode_u64\<class_PackedByteArray_method_encode_u64\>\`(byte_offset: :ref:\`int\<class_int\>\`, value: :ref:\`int\<class_int\>\`)
  :ref:\`int\<class_int\>\`                                 :ref:\`encode_var\<class_PackedByteArray_method_encode_var\>\`(byte_offset: :ref:\`int\<class_int\>\`, value: :ref:\`Variant\<class_Variant\>\`, allow_objects: :ref:\`bool\<class_bool\>\` = false)
  :ref:\`bool\<class_bool\>\`                               :ref:\`erase\<class_PackedByteArray_method_erase\>\`(value: :ref:\`int\<class_int\>\`)
  \|void\|                                                  :ref:\`fill\<class_PackedByteArray_method_fill\>\`(value: :ref:\`int\<class_int\>\`)
  :ref:\`int\<class_int\>\`                                 :ref:\`find\<class_PackedByteArray_method_find\>\`(value: :ref:\`int\<class_int\>\`, from: :ref:\`int\<class_int\>\` = 0) \|const\|
  :ref:\`int\<class_int\>\`                                 :ref:\`get\<class_PackedByteArray_method_get\>\`(index: :ref:\`int\<class_int\>\`) \|const\|
  :ref:\`String\<class_String\>\`                           :ref:\`get_string_from_ascii\<class_PackedByteArray_method_get_string_from_ascii\>\`() \|const\|
  :ref:\`String\<class_String\>\`                           :ref:\`get_string_from_multibyte_char\<class_PackedByteArray_method_get_string_from_multibyte_char\>\`(encoding: :ref:\`String\<class_String\>\` = \"\") \|const\|
  :ref:\`String\<class_String\>\`                           :ref:\`get_string_from_utf8\<class_PackedByteArray_method_get_string_from_utf8\>\`() \|const\|
  :ref:\`String\<class_String\>\`                           :ref:\`get_string_from_utf16\<class_PackedByteArray_method_get_string_from_utf16\>\`() \|const\|
  :ref:\`String\<class_String\>\`                           :ref:\`get_string_from_utf32\<class_PackedByteArray_method_get_string_from_utf32\>\`() \|const\|
  :ref:\`String\<class_String\>\`                           :ref:\`get_string_from_wchar\<class_PackedByteArray_method_get_string_from_wchar\>\`() \|const\|
  :ref:\`bool\<class_bool\>\`                               :ref:\`has\<class_PackedByteArray_method_has\>\`(value: :ref:\`int\<class_int\>\`) \|const\|
  :ref:\`bool\<class_bool\>\`                               :ref:\`has_encoded_var\<class_PackedByteArray_method_has_encoded_var\>\`(byte_offset: :ref:\`int\<class_int\>\`, allow_objects: :ref:\`bool\<class_bool\>\` = false) \|const\|
  :ref:\`String\<class_String\>\`                           :ref:\`hex_encode\<class_PackedByteArray_method_hex_encode\>\`() \|const\|
  :ref:\`int\<class_int\>\`                                 :ref:\`insert\<class_PackedByteArray_method_insert\>\`(at_index: :ref:\`int\<class_int\>\`, value: :ref:\`int\<class_int\>\`)
  :ref:\`bool\<class_bool\>\`                               :ref:\`is_empty\<class_PackedByteArray_method_is_empty\>\`() \|const\|
  :ref:\`bool\<class_bool\>\`                               :ref:\`push_back\<class_PackedByteArray_method_push_back\>\`(value: :ref:\`int\<class_int\>\`)
  \|void\|                                                  :ref:\`remove_at\<class_PackedByteArray_method_remove_at\>\`(index: :ref:\`int\<class_int\>\`)
  :ref:\`int\<class_int\>\`                                 :ref:\`resize\<class_PackedByteArray_method_resize\>\`(new_size: :ref:\`int\<class_int\>\`)
  \|void\|                                                  :ref:\`reverse\<class_PackedByteArray_method_reverse\>\`()
  :ref:\`int\<class_int\>\`                                 :ref:\`rfind\<class_PackedByteArray_method_rfind\>\`(value: :ref:\`int\<class_int\>\`, from: :ref:\`int\<class_int\>\` = -1) \|const\|
  \|void\|                                                  :ref:\`set\<class_PackedByteArray_method_set\>\`(index: :ref:\`int\<class_int\>\`, value: :ref:\`int\<class_int\>\`)
  :ref:\`int\<class_int\>\`                                 :ref:\`size\<class_PackedByteArray_method_size\>\`() \|const\|
  :ref:\`PackedByteArray\<class_PackedByteArray\>\`         :ref:\`slice\<class_PackedByteArray_method_slice\>\`(begin: :ref:\`int\<class_int\>\`, end: :ref:\`int\<class_int\>\` = 2147483647) \|const\|
  \|void\|                                                  :ref:\`sort\<class_PackedByteArray_method_sort\>\`()
  :ref:\`PackedColorArray\<class_PackedColorArray\>\`       :ref:\`to_color_array\<class_PackedByteArray_method_to_color_array\>\`() \|const\|
  :ref:\`PackedFloat32Array\<class_PackedFloat32Array\>\`   :ref:\`to_float32_array\<class_PackedByteArray_method_to_float32_array\>\`() \|const\|
  :ref:\`PackedFloat64Array\<class_PackedFloat64Array\>\`   :ref:\`to_float64_array\<class_PackedByteArray_method_to_float64_array\>\`() \|const\|
  :ref:\`PackedInt32Array\<class_PackedInt32Array\>\`       :ref:\`to_int32_array\<class_PackedByteArray_method_to_int32_array\>\`() \|const\|
  :ref:\`PackedInt64Array\<class_PackedInt64Array\>\`       :ref:\`to_int64_array\<class_PackedByteArray_method_to_int64_array\>\`() \|const\|
  :ref:\`PackedVector2Array\<class_PackedVector2Array\>\`   :ref:\`to_vector2_array\<class_PackedByteArray_method_to_vector2_array\>\`() \|const\|
  :ref:\`PackedVector3Array\<class_PackedVector3Array\>\`   :ref:\`to_vector3_array\<class_PackedByteArray_method_to_vector3_array\>\`() \|const\|
  :ref:\`PackedVector4Array\<class_PackedVector4Array\>\`   :ref:\`to_vector4_array\<class_PackedByteArray_method_to_vector4_array\>\`() \|const\|
  --------------------------------------------------------- ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------
:::

::: {#operators .classref-reftable-group .section}
## Operators

  --------------------------------------------------- --------------------------------------------------------------------------------------------------------------------------------------
  :ref:\`bool\<class_bool\>\`                         :ref:\`operator !=\<class_PackedByteArray_operator_neq_PackedByteArray\>\`(right: :ref:\`PackedByteArray\<class_PackedByteArray\>\`)
  :ref:\`PackedByteArray\<class_PackedByteArray\>\`   :ref:\`operator +\<class_PackedByteArray_operator_sum_PackedByteArray\>\`(right: :ref:\`PackedByteArray\<class_PackedByteArray\>\`)
  :ref:\`bool\<class_bool\>\`                         :ref:\`operator ==\<class_PackedByteArray_operator_eq_PackedByteArray\>\`(right: :ref:\`PackedByteArray\<class_PackedByteArray\>\`)
  :ref:\`int\<class_int\>\`                           :ref:\`operator \[\]\<class_PackedByteArray_operator_idx_int\>\`(index: :ref:\`int\<class_int\>\`)
  --------------------------------------------------- --------------------------------------------------------------------------------------------------------------------------------------
:::

------------------------------------------------------------------------

::: {#constructor-descriptions .classref-descriptions-group .section}
## Constructor Descriptions

:ref:\`PackedByteArray\<class_PackedByteArray\>\` **PackedByteArray**()
:ref:\`🔗\<class_PackedByteArray_constructor_PackedByteArray\>\`

Constructs an empty **PackedByteArray**.

------------------------------------------------------------------------

:ref:\`PackedByteArray\<class_PackedByteArray\>\`
**PackedByteArray**(from:
:ref:\`PackedByteArray\<class_PackedByteArray\>\`)

Constructs a **PackedByteArray** as a copy of the given
**PackedByteArray**.

------------------------------------------------------------------------

:ref:\`PackedByteArray\<class_PackedByteArray\>\`
**PackedByteArray**(from: :ref:\`Array\<class_Array\>\`)

Constructs a new **PackedByteArray**. Optionally, you can pass in a
generic :ref:\`Array\<class_Array\>\` that will be converted.
:::

------------------------------------------------------------------------

::: {#method-descriptions .classref-descriptions-group .section}
## Method Descriptions

:ref:\`bool\<class_bool\>\` **append**(value: :ref:\`int\<class_int\>\`)
:ref:\`🔗\<class_PackedByteArray_method_append\>\`

Appends an element at the end of the array (alias of
:ref:\`push_back()\<class_PackedByteArray_method_push_back\>\`).

------------------------------------------------------------------------

\|void\| **append_array**(array:
:ref:\`PackedByteArray\<class_PackedByteArray\>\`)
:ref:\`🔗\<class_PackedByteArray_method_append_array\>\`

Appends a **PackedByteArray** at the end of this array.

------------------------------------------------------------------------

:ref:\`int\<class_int\>\` **bsearch**(value: :ref:\`int\<class_int\>\`,
before: :ref:\`bool\<class_bool\>\` = true) \|const\|
:ref:\`🔗\<class_PackedByteArray_method_bsearch\>\`

Finds the index of an existing value (or the insertion index that
maintains sorting order, if the value is not yet present in the array)
using binary search. Optionally, a `before`{.docutils .literal}
specifier can be passed. If `false`{.docutils .literal}, the returned
index comes after all existing entries of the value in the array.

**Note:** Calling
:ref:\`bsearch()\<class_PackedByteArray_method_bsearch\>\` on an
unsorted array results in unexpected behavior.

------------------------------------------------------------------------

\|void\| **bswap16**(offset: :ref:\`int\<class_int\>\` = 0, count:
:ref:\`int\<class_int\>\` = -1)
:ref:\`🔗\<class_PackedByteArray_method_bswap16\>\`

Swaps the byte order of `count`{.docutils .literal} 16-bit segments of
the array starting at `offset`{.docutils .literal}. Swap is done
in-place. If `count`{.docutils .literal} is less than zero, all segments
to the end of array are processed, if processed data size is not a
multiple of 2, the byte after the last processed 16-bit segment is not
modified.

------------------------------------------------------------------------

\|void\| **bswap32**(offset: :ref:\`int\<class_int\>\` = 0, count:
:ref:\`int\<class_int\>\` = -1)
:ref:\`🔗\<class_PackedByteArray_method_bswap32\>\`

Swaps the byte order of `count`{.docutils .literal} 32-bit segments of
the array starting at `offset`{.docutils .literal}. Swap is done
in-place. If `count`{.docutils .literal} is less than zero, all segments
to the end of array are processed, if processed data size is not a
multiple of 4, bytes after the last processed 32-bit segment are not
modified.

------------------------------------------------------------------------

\|void\| **bswap64**(offset: :ref:\`int\<class_int\>\` = 0, count:
:ref:\`int\<class_int\>\` = -1)
:ref:\`🔗\<class_PackedByteArray_method_bswap64\>\`

Swaps the byte order of `count`{.docutils .literal} 64-bit segments of
the array starting at `offset`{.docutils .literal}. Swap is done
in-place. If `count`{.docutils .literal} is less than zero, all segments
to the end of array are processed, if processed data size is not a
multiple of 8, bytes after the last processed 64-bit segment are not
modified.

------------------------------------------------------------------------

\|void\| **clear**() :ref:\`🔗\<class_PackedByteArray_method_clear\>\`

Clears the array. This is equivalent to using
:ref:\`resize()\<class_PackedByteArray_method_resize\>\` with a size of
`0`{.docutils .literal}.

------------------------------------------------------------------------

:ref:\`PackedByteArray\<class_PackedByteArray\>\`
**compress**(compression_mode: :ref:\`int\<class_int\>\` = 0) \|const\|
:ref:\`🔗\<class_PackedByteArray_method_compress\>\`

Returns a new **PackedByteArray** with the data compressed. Set the
compression mode using one of
:ref:\`CompressionMode\<enum_FileAccess_CompressionMode\>\`\'s
constants.

------------------------------------------------------------------------

:ref:\`int\<class_int\>\` **count**(value: :ref:\`int\<class_int\>\`)
\|const\| :ref:\`🔗\<class_PackedByteArray_method_count\>\`

Returns the number of times an element is in the array.

------------------------------------------------------------------------

:ref:\`float\<class_float\>\` **decode_double**(byte_offset:
:ref:\`int\<class_int\>\`) \|const\|
:ref:\`🔗\<class_PackedByteArray_method_decode_double\>\`

Decodes a 64-bit floating-point number from the bytes starting at
`byte_offset`{.docutils .literal}. Fails if the byte count is
insufficient. Returns `0.0`{.docutils .literal} if a valid number can\'t
be decoded.

------------------------------------------------------------------------

:ref:\`float\<class_float\>\` **decode_float**(byte_offset:
:ref:\`int\<class_int\>\`) \|const\|
:ref:\`🔗\<class_PackedByteArray_method_decode_float\>\`

Decodes a 32-bit floating-point number from the bytes starting at
`byte_offset`{.docutils .literal}. Fails if the byte count is
insufficient. Returns `0.0`{.docutils .literal} if a valid number can\'t
be decoded.

------------------------------------------------------------------------

:ref:\`float\<class_float\>\` **decode_half**(byte_offset:
:ref:\`int\<class_int\>\`) \|const\|
:ref:\`🔗\<class_PackedByteArray_method_decode_half\>\`

Decodes a 16-bit floating-point number from the bytes starting at
`byte_offset`{.docutils .literal}. Fails if the byte count is
insufficient. Returns `0.0`{.docutils .literal} if a valid number can\'t
be decoded.

------------------------------------------------------------------------

:ref:\`int\<class_int\>\` **decode_s8**(byte_offset:
:ref:\`int\<class_int\>\`) \|const\|
:ref:\`🔗\<class_PackedByteArray_method_decode_s8\>\`

Decodes a 8-bit signed integer number from the bytes starting at
`byte_offset`{.docutils .literal}. Fails if the byte count is
insufficient. Returns `0`{.docutils .literal} if a valid number can\'t
be decoded.

------------------------------------------------------------------------

:ref:\`int\<class_int\>\` **decode_s16**(byte_offset:
:ref:\`int\<class_int\>\`) \|const\|
:ref:\`🔗\<class_PackedByteArray_method_decode_s16\>\`

Decodes a 16-bit signed integer number from the bytes starting at
`byte_offset`{.docutils .literal}. Fails if the byte count is
insufficient. Returns `0`{.docutils .literal} if a valid number can\'t
be decoded.

------------------------------------------------------------------------

:ref:\`int\<class_int\>\` **decode_s32**(byte_offset:
:ref:\`int\<class_int\>\`) \|const\|
:ref:\`🔗\<class_PackedByteArray_method_decode_s32\>\`

Decodes a 32-bit signed integer number from the bytes starting at
`byte_offset`{.docutils .literal}. Fails if the byte count is
insufficient. Returns `0`{.docutils .literal} if a valid number can\'t
be decoded.

------------------------------------------------------------------------

:ref:\`int\<class_int\>\` **decode_s64**(byte_offset:
:ref:\`int\<class_int\>\`) \|const\|
:ref:\`🔗\<class_PackedByteArray_method_decode_s64\>\`

Decodes a 64-bit signed integer number from the bytes starting at
`byte_offset`{.docutils .literal}. Fails if the byte count is
insufficient. Returns `0`{.docutils .literal} if a valid number can\'t
be decoded.

------------------------------------------------------------------------

:ref:\`int\<class_int\>\` **decode_u8**(byte_offset:
:ref:\`int\<class_int\>\`) \|const\|
:ref:\`🔗\<class_PackedByteArray_method_decode_u8\>\`

Decodes a 8-bit unsigned integer number from the bytes starting at
`byte_offset`{.docutils .literal}. Fails if the byte count is
insufficient. Returns `0`{.docutils .literal} if a valid number can\'t
be decoded.

------------------------------------------------------------------------

:ref:\`int\<class_int\>\` **decode_u16**(byte_offset:
:ref:\`int\<class_int\>\`) \|const\|
:ref:\`🔗\<class_PackedByteArray_method_decode_u16\>\`

Decodes a 16-bit unsigned integer number from the bytes starting at
`byte_offset`{.docutils .literal}. Fails if the byte count is
insufficient. Returns `0`{.docutils .literal} if a valid number can\'t
be decoded.

------------------------------------------------------------------------

:ref:\`int\<class_int\>\` **decode_u32**(byte_offset:
:ref:\`int\<class_int\>\`) \|const\|
:ref:\`🔗\<class_PackedByteArray_method_decode_u32\>\`

Decodes a 32-bit unsigned integer number from the bytes starting at
`byte_offset`{.docutils .literal}. Fails if the byte count is
insufficient. Returns `0`{.docutils .literal} if a valid number can\'t
be decoded.

------------------------------------------------------------------------

:ref:\`int\<class_int\>\` **decode_u64**(byte_offset:
:ref:\`int\<class_int\>\`) \|const\|
:ref:\`🔗\<class_PackedByteArray_method_decode_u64\>\`

Decodes a 64-bit unsigned integer number from the bytes starting at
`byte_offset`{.docutils .literal}. Fails if the byte count is
insufficient. Returns `0`{.docutils .literal} if a valid number can\'t
be decoded.

------------------------------------------------------------------------

:ref:\`Variant\<class_Variant\>\` **decode_var**(byte_offset:
:ref:\`int\<class_int\>\`, allow_objects: :ref:\`bool\<class_bool\>\` =
false) \|const\| :ref:\`🔗\<class_PackedByteArray_method_decode_var\>\`

Decodes a :ref:\`Variant\<class_Variant\>\` from the bytes starting at
`byte_offset`{.docutils .literal}. Returns `null`{.docutils .literal} if
a valid variant can\'t be decoded or the value is
:ref:\`Object\<class_Object\>\`-derived and `allow_objects`{.docutils
.literal} is `false`{.docutils .literal}.

------------------------------------------------------------------------

:ref:\`int\<class_int\>\` **decode_var_size**(byte_offset:
:ref:\`int\<class_int\>\`, allow_objects: :ref:\`bool\<class_bool\>\` =
false) \|const\|
:ref:\`🔗\<class_PackedByteArray_method_decode_var_size\>\`

Decodes a size of a :ref:\`Variant\<class_Variant\>\` from the bytes
starting at `byte_offset`{.docutils .literal}. Requires at least 4 bytes
of data starting at the offset, otherwise fails.

------------------------------------------------------------------------

:ref:\`PackedByteArray\<class_PackedByteArray\>\`
**decompress**(buffer_size: :ref:\`int\<class_int\>\`, compression_mode:
:ref:\`int\<class_int\>\` = 0) \|const\|
:ref:\`🔗\<class_PackedByteArray_method_decompress\>\`

Returns a new **PackedByteArray** with the data decompressed. Set
`buffer_size`{.docutils .literal} to the size of the uncompressed data.
Set the compression mode using one of
:ref:\`CompressionMode\<enum_FileAccess_CompressionMode\>\`\'s
constants.

**Note:** Decompression is not guaranteed to work with data not
compressed by Godot, for example if data compressed with the deflate
compression mode lacks a checksum or header.

------------------------------------------------------------------------

:ref:\`PackedByteArray\<class_PackedByteArray\>\`
**decompress_dynamic**(max_output_size: :ref:\`int\<class_int\>\`,
compression_mode: :ref:\`int\<class_int\>\` = 0) \|const\|
:ref:\`🔗\<class_PackedByteArray_method_decompress_dynamic\>\`

Returns a new **PackedByteArray** with the data decompressed. Set the
compression mode using one of
:ref:\`CompressionMode\<enum_FileAccess_CompressionMode\>\`\'s
constants. **This method only accepts brotli, gzip, and deflate
compression modes.**

This method is potentially slower than
:ref:\`decompress()\<class_PackedByteArray_method_decompress\>\`, as it
may have to re-allocate its output buffer multiple times while
decompressing, whereas
:ref:\`decompress()\<class_PackedByteArray_method_decompress\>\` knows
it\'s output buffer size from the beginning.

GZIP has a maximal compression ratio of 1032:1, meaning it\'s very
possible for a small compressed payload to decompress to a potentially
very large output. To guard against this, you may provide a maximum size
this function is allowed to allocate in bytes via
`max_output_size`{.docutils .literal}. Passing -1 will allow for
unbounded output. If any positive value is passed, and the decompression
exceeds that amount in bytes, then an error will be returned.

**Note:** Decompression is not guaranteed to work with data not
compressed by Godot, for example if data compressed with the deflate
compression mode lacks a checksum or header.

------------------------------------------------------------------------

:ref:\`PackedByteArray\<class_PackedByteArray\>\` **duplicate**()
\|const\| :ref:\`🔗\<class_PackedByteArray_method_duplicate\>\`

Creates a copy of the array, and returns it.

------------------------------------------------------------------------

\|void\| **encode_double**(byte_offset: :ref:\`int\<class_int\>\`,
value: :ref:\`float\<class_float\>\`)
:ref:\`🔗\<class_PackedByteArray_method_encode_double\>\`

Encodes a 64-bit floating-point number as bytes at the index of
`byte_offset`{.docutils .literal} bytes. The array must have at least 8
bytes of allocated space, starting at the offset.

------------------------------------------------------------------------

\|void\| **encode_float**(byte_offset: :ref:\`int\<class_int\>\`, value:
:ref:\`float\<class_float\>\`)
:ref:\`🔗\<class_PackedByteArray_method_encode_float\>\`

Encodes a 32-bit floating-point number as bytes at the index of
`byte_offset`{.docutils .literal} bytes. The array must have at least 4
bytes of space, starting at the offset.

------------------------------------------------------------------------

\|void\| **encode_half**(byte_offset: :ref:\`int\<class_int\>\`, value:
:ref:\`float\<class_float\>\`)
:ref:\`🔗\<class_PackedByteArray_method_encode_half\>\`

Encodes a 16-bit floating-point number as bytes at the index of
`byte_offset`{.docutils .literal} bytes. The array must have at least 2
bytes of space, starting at the offset.

------------------------------------------------------------------------

\|void\| **encode_s8**(byte_offset: :ref:\`int\<class_int\>\`, value:
:ref:\`int\<class_int\>\`)
:ref:\`🔗\<class_PackedByteArray_method_encode_s8\>\`

Encodes a 8-bit signed integer number (signed byte) at the index of
`byte_offset`{.docutils .literal} bytes. The array must have at least 1
byte of space, starting at the offset.

------------------------------------------------------------------------

\|void\| **encode_s16**(byte_offset: :ref:\`int\<class_int\>\`, value:
:ref:\`int\<class_int\>\`)
:ref:\`🔗\<class_PackedByteArray_method_encode_s16\>\`

Encodes a 16-bit signed integer number as bytes at the index of
`byte_offset`{.docutils .literal} bytes. The array must have at least 2
bytes of space, starting at the offset.

------------------------------------------------------------------------

\|void\| **encode_s32**(byte_offset: :ref:\`int\<class_int\>\`, value:
:ref:\`int\<class_int\>\`)
:ref:\`🔗\<class_PackedByteArray_method_encode_s32\>\`

Encodes a 32-bit signed integer number as bytes at the index of
`byte_offset`{.docutils .literal} bytes. The array must have at least 4
bytes of space, starting at the offset.

------------------------------------------------------------------------

\|void\| **encode_s64**(byte_offset: :ref:\`int\<class_int\>\`, value:
:ref:\`int\<class_int\>\`)
:ref:\`🔗\<class_PackedByteArray_method_encode_s64\>\`

Encodes a 64-bit signed integer number as bytes at the index of
`byte_offset`{.docutils .literal} bytes. The array must have at least 8
bytes of space, starting at the offset.

------------------------------------------------------------------------

\|void\| **encode_u8**(byte_offset: :ref:\`int\<class_int\>\`, value:
:ref:\`int\<class_int\>\`)
:ref:\`🔗\<class_PackedByteArray_method_encode_u8\>\`

Encodes a 8-bit unsigned integer number (byte) at the index of
`byte_offset`{.docutils .literal} bytes. The array must have at least 1
byte of space, starting at the offset.

------------------------------------------------------------------------

\|void\| **encode_u16**(byte_offset: :ref:\`int\<class_int\>\`, value:
:ref:\`int\<class_int\>\`)
:ref:\`🔗\<class_PackedByteArray_method_encode_u16\>\`

Encodes a 16-bit unsigned integer number as bytes at the index of
`byte_offset`{.docutils .literal} bytes. The array must have at least 2
bytes of space, starting at the offset.

------------------------------------------------------------------------

\|void\| **encode_u32**(byte_offset: :ref:\`int\<class_int\>\`, value:
:ref:\`int\<class_int\>\`)
:ref:\`🔗\<class_PackedByteArray_method_encode_u32\>\`

Encodes a 32-bit unsigned integer number as bytes at the index of
`byte_offset`{.docutils .literal} bytes. The array must have at least 4
bytes of space, starting at the offset.

------------------------------------------------------------------------

\|void\| **encode_u64**(byte_offset: :ref:\`int\<class_int\>\`, value:
:ref:\`int\<class_int\>\`)
:ref:\`🔗\<class_PackedByteArray_method_encode_u64\>\`

Encodes a 64-bit unsigned integer number as bytes at the index of
`byte_offset`{.docutils .literal} bytes. The array must have at least 8
bytes of space, starting at the offset.

------------------------------------------------------------------------

:ref:\`int\<class_int\>\` **encode_var**(byte_offset:
:ref:\`int\<class_int\>\`, value: :ref:\`Variant\<class_Variant\>\`,
allow_objects: :ref:\`bool\<class_bool\>\` = false)
:ref:\`🔗\<class_PackedByteArray_method_encode_var\>\`

Encodes a :ref:\`Variant\<class_Variant\>\` at the index of
`byte_offset`{.docutils .literal} bytes. A sufficient space must be
allocated, depending on the encoded variant\'s size. If
`allow_objects`{.docutils .literal} is `false`{.docutils .literal},
:ref:\`Object\<class_Object\>\`-derived values are not permitted and
will instead be serialized as ID-only.

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **erase**(value: :ref:\`int\<class_int\>\`)
:ref:\`🔗\<class_PackedByteArray_method_erase\>\`

Removes the first occurrence of a value from the array and returns
`true`{.docutils .literal}. If the value does not exist in the array,
nothing happens and `false`{.docutils .literal} is returned. To remove
an element by index, use
:ref:\`remove_at()\<class_PackedByteArray_method_remove_at\>\` instead.

------------------------------------------------------------------------

\|void\| **fill**(value: :ref:\`int\<class_int\>\`)
:ref:\`🔗\<class_PackedByteArray_method_fill\>\`

Assigns the given value to all elements in the array. This can typically
be used together with
:ref:\`resize()\<class_PackedByteArray_method_resize\>\` to create an
array with a given size and initialized elements.

------------------------------------------------------------------------

:ref:\`int\<class_int\>\` **find**(value: :ref:\`int\<class_int\>\`,
from: :ref:\`int\<class_int\>\` = 0) \|const\|
:ref:\`🔗\<class_PackedByteArray_method_find\>\`

Searches the array for a value and returns its index or [`-1`{.docutils
.literal}](.pre) if not found. Optionally, the initial search index can
be passed.

------------------------------------------------------------------------

:ref:\`int\<class_int\>\` **get**(index: :ref:\`int\<class_int\>\`)
\|const\| :ref:\`🔗\<class_PackedByteArray_method_get\>\`

Returns the byte at the given `index`{.docutils .literal} in the array.
If `index`{.docutils .literal} is out-of-bounds or negative, this method
fails and returns `0`{.docutils .literal}.

This method is similar (but not identical) to the `[]`{.docutils
.literal} operator. Most notably, when this method fails, it doesn\'t
pause project execution if run from the editor.

------------------------------------------------------------------------

:ref:\`String\<class_String\>\` **get_string_from_ascii**() \|const\|
:ref:\`🔗\<class_PackedByteArray_method_get_string_from_ascii\>\`

Converts ASCII/Latin-1 encoded array to :ref:\`String\<class_String\>\`.
Fast alternative to
:ref:\`get_string_from_utf8()\<class_PackedByteArray_method_get_string_from_utf8\>\`
if the content is ASCII/Latin-1 only. Unlike the UTF-8 function this
function maps every byte to a character in the array. Multibyte
sequences will not be interpreted correctly. For parsing user input
always use
:ref:\`get_string_from_utf8()\<class_PackedByteArray_method_get_string_from_utf8\>\`.
This is the inverse of
:ref:\`String.to_ascii_buffer()\<class_String_method_to_ascii_buffer\>\`.

------------------------------------------------------------------------

:ref:\`String\<class_String\>\`
**get_string_from_multibyte_char**(encoding:
:ref:\`String\<class_String\>\` = \"\") \|const\|
:ref:\`🔗\<class_PackedByteArray_method_get_string_from_multibyte_char\>\`

Converts system multibyte code page encoded array to
:ref:\`String\<class_String\>\`. If conversion fails, empty string is
returned. This is the inverse of
:ref:\`String.to_multibyte_char_buffer()\<class_String_method_to_multibyte_char_buffer\>\`.

The values permitted for `encoding`{.docutils .literal} are system
dependent. If `encoding`{.docutils .literal} is empty string, system
default encoding is used.

- For Windows, see [Code Page
  Identifiers](https://learn.microsoft.com/en-us/windows/win32/Intl/code-page-identifiers){.reference
  .external} .NET names.
- For macOS and Linux/BSD, see `libiconv`{.docutils .literal} library
  documentation and `iconv `{.docutils .literal}[`--list`{.docutils
  .literal}](.pre) for a list of supported encodings.

------------------------------------------------------------------------

:ref:\`String\<class_String\>\` **get_string_from_utf8**() \|const\|
:ref:\`🔗\<class_PackedByteArray_method_get_string_from_utf8\>\`

Converts UTF-8 encoded array to :ref:\`String\<class_String\>\`. Slower
than
:ref:\`get_string_from_ascii()\<class_PackedByteArray_method_get_string_from_ascii\>\`
but supports UTF-8 encoded data. Use this function if you are unsure
about the source of the data. For user input this function should always
be preferred. Returns empty string if source array is not valid UTF-8
string. This is the inverse of
:ref:\`String.to_utf8_buffer()\<class_String_method_to_utf8_buffer\>\`.

------------------------------------------------------------------------

:ref:\`String\<class_String\>\` **get_string_from_utf16**() \|const\|
:ref:\`🔗\<class_PackedByteArray_method_get_string_from_utf16\>\`

Converts UTF-16 encoded array to :ref:\`String\<class_String\>\`. If the
BOM is missing, little-endianness is assumed. Returns empty string if
source array is not valid UTF-16 string. This is the inverse of
:ref:\`String.to_utf16_buffer()\<class_String_method_to_utf16_buffer\>\`.

------------------------------------------------------------------------

:ref:\`String\<class_String\>\` **get_string_from_utf32**() \|const\|
:ref:\`🔗\<class_PackedByteArray_method_get_string_from_utf32\>\`

Converts UTF-32 encoded array to :ref:\`String\<class_String\>\`.
Returns empty string if source array is not valid UTF-32 string. This is
the inverse of
:ref:\`String.to_utf32_buffer()\<class_String_method_to_utf32_buffer\>\`.

------------------------------------------------------------------------

:ref:\`String\<class_String\>\` **get_string_from_wchar**() \|const\|
:ref:\`🔗\<class_PackedByteArray_method_get_string_from_wchar\>\`

Converts wide character (`wchar_t`{.docutils .literal}, UTF-16 on
Windows, UTF-32 on other platforms) encoded array to
:ref:\`String\<class_String\>\`. Returns empty string if source array is
not valid wide string. This is the inverse of
:ref:\`String.to_wchar_buffer()\<class_String_method_to_wchar_buffer\>\`.

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **has**(value: :ref:\`int\<class_int\>\`)
\|const\| :ref:\`🔗\<class_PackedByteArray_method_has\>\`

Returns `true`{.docutils .literal} if the array contains
`value`{.docutils .literal}.

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **has_encoded_var**(byte_offset:
:ref:\`int\<class_int\>\`, allow_objects: :ref:\`bool\<class_bool\>\` =
false) \|const\|
:ref:\`🔗\<class_PackedByteArray_method_has_encoded_var\>\`

Returns `true`{.docutils .literal} if a valid
:ref:\`Variant\<class_Variant\>\` value can be decoded at the
`byte_offset`{.docutils .literal}. Returns `false`{.docutils .literal}
otherwise or when the value is :ref:\`Object\<class_Object\>\`-derived
and `allow_objects`{.docutils .literal} is `false`{.docutils .literal}.

------------------------------------------------------------------------

:ref:\`String\<class_String\>\` **hex_encode**() \|const\|
:ref:\`🔗\<class_PackedByteArray_method_hex_encode\>\`

Returns a hexadecimal representation of this array as a
:ref:\`String\<class_String\>\`.

------------------------------------------------------------------------

:ref:\`int\<class_int\>\` **insert**(at_index:
:ref:\`int\<class_int\>\`, value: :ref:\`int\<class_int\>\`)
:ref:\`🔗\<class_PackedByteArray_method_insert\>\`

Inserts a new element at a given position in the array. The position
must be valid, or at the end of the array (`idx == size()`{.docutils
.literal}).

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **is_empty**() \|const\|
:ref:\`🔗\<class_PackedByteArray_method_is_empty\>\`

Returns `true`{.docutils .literal} if the array is empty.

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **push_back**(value:
:ref:\`int\<class_int\>\`)
:ref:\`🔗\<class_PackedByteArray_method_push_back\>\`

Appends an element at the end of the array.

------------------------------------------------------------------------

\|void\| **remove_at**(index: :ref:\`int\<class_int\>\`)
:ref:\`🔗\<class_PackedByteArray_method_remove_at\>\`

Removes an element from the array by index.

------------------------------------------------------------------------

:ref:\`int\<class_int\>\` **resize**(new_size:
:ref:\`int\<class_int\>\`)
:ref:\`🔗\<class_PackedByteArray_method_resize\>\`

Sets the size of the array. If the array is grown, reserves elements at
the end of the array. If the array is shrunk, truncates the array to the
new size. Calling
:ref:\`resize()\<class_PackedByteArray_method_resize\>\` once and
assigning the new values is faster than adding new elements one by one.

Returns :ref:\`@GlobalScope.OK\<class_@GlobalScope_constant_OK\>\` on
success, or one of the following
:ref:\`Error\<enum_@GlobalScope_Error\>\` constants if this method
fails:
:ref:\`@GlobalScope.ERR_INVALID_PARAMETER\<class_@GlobalScope_constant_ERR_INVALID_PARAMETER\>\`
if the size is negative, or
:ref:\`@GlobalScope.ERR_OUT_OF_MEMORY\<class_@GlobalScope_constant_ERR_OUT_OF_MEMORY\>\`
if allocations fail. Use
:ref:\`size()\<class_PackedByteArray_method_size\>\` to find the actual
size of the array after resize.

------------------------------------------------------------------------

\|void\| **reverse**()
:ref:\`🔗\<class_PackedByteArray_method_reverse\>\`

Reverses the order of the elements in the array.

------------------------------------------------------------------------

:ref:\`int\<class_int\>\` **rfind**(value: :ref:\`int\<class_int\>\`,
from: :ref:\`int\<class_int\>\` = -1) \|const\|
:ref:\`🔗\<class_PackedByteArray_method_rfind\>\`

Searches the array in reverse order. Optionally, a start search index
can be passed. If negative, the start index is considered relative to
the end of the array.

------------------------------------------------------------------------

\|void\| **set**(index: :ref:\`int\<class_int\>\`, value:
:ref:\`int\<class_int\>\`)
:ref:\`🔗\<class_PackedByteArray_method_set\>\`

Changes the byte at the given index.

------------------------------------------------------------------------

:ref:\`int\<class_int\>\` **size**() \|const\|
:ref:\`🔗\<class_PackedByteArray_method_size\>\`

Returns the number of elements in the array.

------------------------------------------------------------------------

:ref:\`PackedByteArray\<class_PackedByteArray\>\` **slice**(begin:
:ref:\`int\<class_int\>\`, end: :ref:\`int\<class_int\>\` = 2147483647)
\|const\| :ref:\`🔗\<class_PackedByteArray_method_slice\>\`

Returns the slice of the **PackedByteArray**, from `begin`{.docutils
.literal} (inclusive) to `end`{.docutils .literal} (exclusive), as a new
**PackedByteArray**.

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

\|void\| **sort**() :ref:\`🔗\<class_PackedByteArray_method_sort\>\`

Sorts the elements of the array in ascending order.

------------------------------------------------------------------------

:ref:\`PackedColorArray\<class_PackedColorArray\>\` **to_color_array**()
\|const\| :ref:\`🔗\<class_PackedByteArray_method_to_color_array\>\`

Returns a copy of the data converted to a
:ref:\`PackedColorArray\<class_PackedColorArray\>\`, where each block of
16 bytes has been converted to a :ref:\`Color\<class_Color\>\` variant.

**Note:** The size of the input array must be a multiple of 16 (size of
four 32-bit float variables). The size of the new array will be
`byte_array.size() / 16`{.docutils .literal}. If the original data
can\'t be converted to :ref:\`Color\<class_Color\>\` variants, the
resulting data is undefined.

------------------------------------------------------------------------

:ref:\`PackedFloat32Array\<class_PackedFloat32Array\>\`
**to_float32_array**() \|const\|
:ref:\`🔗\<class_PackedByteArray_method_to_float32_array\>\`

Returns a copy of the data converted to a
:ref:\`PackedFloat32Array\<class_PackedFloat32Array\>\`, where each
block of 4 bytes has been converted to a 32-bit float (C++
`float`{.docutils .literal}).

The size of the input array must be a multiple of 4 (size of 32-bit
float). The size of the new array will be
`byte_array.size() / 4`{.docutils .literal}.

If the original data can\'t be converted to 32-bit floats, the resulting
data is undefined.

------------------------------------------------------------------------

:ref:\`PackedFloat64Array\<class_PackedFloat64Array\>\`
**to_float64_array**() \|const\|
:ref:\`🔗\<class_PackedByteArray_method_to_float64_array\>\`

Returns a copy of the data converted to a
:ref:\`PackedFloat64Array\<class_PackedFloat64Array\>\`, where each
block of 8 bytes has been converted to a 64-bit float (C++
`double`{.docutils .literal}, Godot :ref:\`float\<class_float\>\`).

The size of the input array must be a multiple of 8 (size of 64-bit
double). The size of the new array will be
`byte_array.size() / 8`{.docutils .literal}.

If the original data can\'t be converted to 64-bit floats, the resulting
data is undefined.

------------------------------------------------------------------------

:ref:\`PackedInt32Array\<class_PackedInt32Array\>\` **to_int32_array**()
\|const\| :ref:\`🔗\<class_PackedByteArray_method_to_int32_array\>\`

Returns a copy of the data converted to a
:ref:\`PackedInt32Array\<class_PackedInt32Array\>\`, where each block of
4 bytes has been converted to a signed 32-bit integer (C++
`int32_t`{.docutils .literal}).

The size of the input array must be a multiple of 4 (size of 32-bit
integer). The size of the new array will be
`byte_array.size() / 4`{.docutils .literal}.

If the original data can\'t be converted to signed 32-bit integers, the
resulting data is undefined.

------------------------------------------------------------------------

:ref:\`PackedInt64Array\<class_PackedInt64Array\>\` **to_int64_array**()
\|const\| :ref:\`🔗\<class_PackedByteArray_method_to_int64_array\>\`

Returns a copy of the data converted to a
:ref:\`PackedInt64Array\<class_PackedInt64Array\>\`, where each block of
8 bytes has been converted to a signed 64-bit integer (C++
`int64_t`{.docutils .literal}, Godot :ref:\`int\<class_int\>\`).

The size of the input array must be a multiple of 8 (size of 64-bit
integer). The size of the new array will be
`byte_array.size() / 8`{.docutils .literal}.

If the original data can\'t be converted to signed 64-bit integers, the
resulting data is undefined.

------------------------------------------------------------------------

:ref:\`PackedVector2Array\<class_PackedVector2Array\>\`
**to_vector2_array**() \|const\|
:ref:\`🔗\<class_PackedByteArray_method_to_vector2_array\>\`

Returns a copy of the data converted to a
:ref:\`PackedVector2Array\<class_PackedVector2Array\>\`, where each
block of 8 bytes or 16 bytes (32-bit or 64-bit) has been converted to a
:ref:\`Vector2\<class_Vector2\>\` variant.

**Note:** The size of the input array must be a multiple of 8 or 16
(depending on the build settings, see :ref:\`Vector2\<class_Vector2\>\`
for more details). The size of the new array will be
`byte_array.size() / (8 or 16)`{.docutils .literal}. If the original
data can\'t be converted to :ref:\`Vector2\<class_Vector2\>\` variants,
the resulting data is undefined.

------------------------------------------------------------------------

:ref:\`PackedVector3Array\<class_PackedVector3Array\>\`
**to_vector3_array**() \|const\|
:ref:\`🔗\<class_PackedByteArray_method_to_vector3_array\>\`

Returns a copy of the data converted to a
:ref:\`PackedVector3Array\<class_PackedVector3Array\>\`, where each
block of 12 or 24 bytes (32-bit or 64-bit) has been converted to a
:ref:\`Vector3\<class_Vector3\>\` variant.

**Note:** The size of the input array must be a multiple of 12 or 24
(depending on the build settings, see :ref:\`Vector3\<class_Vector3\>\`
for more details). The size of the new array will be
`byte_array.size() / (12 or 24)`{.docutils .literal}. If the original
data can\'t be converted to :ref:\`Vector3\<class_Vector3\>\` variants,
the resulting data is undefined.

------------------------------------------------------------------------

:ref:\`PackedVector4Array\<class_PackedVector4Array\>\`
**to_vector4_array**() \|const\|
:ref:\`🔗\<class_PackedByteArray_method_to_vector4_array\>\`

Returns a copy of the data converted to a
:ref:\`PackedVector4Array\<class_PackedVector4Array\>\`, where each
block of 16 or 32 bytes (32-bit or 64-bit) has been converted to a
:ref:\`Vector4\<class_Vector4\>\` variant.

**Note:** The size of the input array must be a multiple of 16 or 32
(depending on the build settings, see :ref:\`Vector4\<class_Vector4\>\`
for more details). The size of the new array will be
`byte_array.size() / (16 or 32)`{.docutils .literal}. If the original
data can\'t be converted to :ref:\`Vector4\<class_Vector4\>\` variants,
the resulting data is undefined.
:::

------------------------------------------------------------------------

::: {#operator-descriptions .classref-descriptions-group .section}
## Operator Descriptions

:ref:\`bool\<class_bool\>\` **operator !=**(right:
:ref:\`PackedByteArray\<class_PackedByteArray\>\`)
:ref:\`🔗\<class_PackedByteArray_operator_neq_PackedByteArray\>\`

Returns `true`{.docutils .literal} if contents of the arrays differ.

------------------------------------------------------------------------

:ref:\`PackedByteArray\<class_PackedByteArray\>\` **operator +**(right:
:ref:\`PackedByteArray\<class_PackedByteArray\>\`)
:ref:\`🔗\<class_PackedByteArray_operator_sum_PackedByteArray\>\`

Returns a new **PackedByteArray** with contents of `right`{.docutils
.literal} added at the end of this array. For better performance,
consider using
:ref:\`append_array()\<class_PackedByteArray_method_append_array\>\`
instead.

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **operator ==**(right:
:ref:\`PackedByteArray\<class_PackedByteArray\>\`)
:ref:\`🔗\<class_PackedByteArray_operator_eq_PackedByteArray\>\`

Returns `true`{.docutils .literal} if contents of both arrays are the
same, i.e. they have all equal bytes at the corresponding indices.

------------------------------------------------------------------------

:ref:\`int\<class_int\>\` **operator \[\]**(index:
:ref:\`int\<class_int\>\`)
:ref:\`🔗\<class_PackedByteArray_operator_idx_int\>\`

Returns the byte at index `index`{.docutils .literal}. Negative indices
can be used to access the elements starting from the end. Using index
out of array\'s bounds will result in an error.

Note that the byte is returned as a 64-bit :ref:\`int\<class_int\>\`.
:::
:::::::::::
::::::::::::
