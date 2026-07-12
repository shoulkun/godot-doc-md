::::::::: document
  ------------- ------
  github_url:   hide
  ------------- ------

:::::::: {#streampeerbuffer .section}
[]{#class-streampeerbuffer}

# StreamPeerBuffer

**Inherits:** :ref:\`StreamPeer\<class_StreamPeer\>\` **\<**
:ref:\`RefCounted\<class_RefCounted\>\` **\<**
:ref:\`Object\<class_Object\>\`

A stream peer used to handle binary data streams.

::: {#description .classref-introduction-group .section}
## Description

A data buffer stream peer that uses a byte array as the stream. This
object can be used to handle binary data from network sessions. To
handle binary data stored in files,
:ref:\`FileAccess\<class_FileAccess\>\` can be used directly.

A **StreamPeerBuffer** object keeps an internal cursor which is the
offset in bytes to the start of the buffer. Get and put operations are
performed at the cursor position and will move the cursor accordingly.
:::

::: {#properties .classref-reftable-group .section}
## Properties

  --------------------------------------------------- ------------------------------------------------------------------- -----------------------------------------
  :ref:\`PackedByteArray\<class_PackedByteArray\>\`   :ref:\`data_array\<class_StreamPeerBuffer_property_data_array\>\`   `PackedByteArray()`{.docutils .literal}
  --------------------------------------------------- ------------------------------------------------------------------- -----------------------------------------
:::

::: {#methods .classref-reftable-group .section}
## Methods

  ----------------------------------------------------- ------------------------------------------------------------------------------------------
  \|void\|                                              :ref:\`clear\<class_StreamPeerBuffer_method_clear\>\`()
  :ref:\`StreamPeerBuffer\<class_StreamPeerBuffer\>\`   :ref:\`duplicate\<class_StreamPeerBuffer_method_duplicate\>\`() \|const\|
  :ref:\`int\<class_int\>\`                             :ref:\`get_position\<class_StreamPeerBuffer_method_get_position\>\`() \|const\|
  :ref:\`int\<class_int\>\`                             :ref:\`get_size\<class_StreamPeerBuffer_method_get_size\>\`() \|const\|
  \|void\|                                              :ref:\`resize\<class_StreamPeerBuffer_method_resize\>\`(size: :ref:\`int\<class_int\>\`)
  \|void\|                                              :ref:\`seek\<class_StreamPeerBuffer_method_seek\>\`(position: :ref:\`int\<class_int\>\`)
  ----------------------------------------------------- ------------------------------------------------------------------------------------------
:::

------------------------------------------------------------------------

::: {#property-descriptions .classref-descriptions-group .section}
## Property Descriptions

:ref:\`PackedByteArray\<class_PackedByteArray\>\` **data_array** =
`PackedByteArray()`{.docutils .literal}
:ref:\`🔗\<class_StreamPeerBuffer_property_data_array\>\`

- \|void\| **set_data_array**(value:
  :ref:\`PackedByteArray\<class_PackedByteArray\>\`)
- :ref:\`PackedByteArray\<class_PackedByteArray\>\` **get_data_array**()

The underlying data buffer. Setting this value resets the cursor.

**Note:** The returned array is *copied* and any changes to it will not
update the original property value. See
:ref:\`PackedByteArray\<class_PackedByteArray\>\` for more details.
:::

------------------------------------------------------------------------

::: {#method-descriptions .classref-descriptions-group .section}
## Method Descriptions

\|void\| **clear**() :ref:\`🔗\<class_StreamPeerBuffer_method_clear\>\`

Clears the
:ref:\`data_array\<class_StreamPeerBuffer_property_data_array\>\` and
resets the cursor.

------------------------------------------------------------------------

:ref:\`StreamPeerBuffer\<class_StreamPeerBuffer\>\` **duplicate**()
\|const\| :ref:\`🔗\<class_StreamPeerBuffer_method_duplicate\>\`

Returns a new **StreamPeerBuffer** with the same
:ref:\`data_array\<class_StreamPeerBuffer_property_data_array\>\`
content.

------------------------------------------------------------------------

:ref:\`int\<class_int\>\` **get_position**() \|const\|
:ref:\`🔗\<class_StreamPeerBuffer_method_get_position\>\`

Returns the current cursor position.

------------------------------------------------------------------------

:ref:\`int\<class_int\>\` **get_size**() \|const\|
:ref:\`🔗\<class_StreamPeerBuffer_method_get_size\>\`

Returns the size of
:ref:\`data_array\<class_StreamPeerBuffer_property_data_array\>\`.

------------------------------------------------------------------------

\|void\| **resize**(size: :ref:\`int\<class_int\>\`)
:ref:\`🔗\<class_StreamPeerBuffer_method_resize\>\`

Resizes the
:ref:\`data_array\<class_StreamPeerBuffer_property_data_array\>\`. This
*doesn\'t* update the cursor.

------------------------------------------------------------------------

\|void\| **seek**(position: :ref:\`int\<class_int\>\`)
:ref:\`🔗\<class_StreamPeerBuffer_method_seek\>\`

Moves the cursor to the specified position. `position`{.docutils
.literal} must be a valid index of
:ref:\`data_array\<class_StreamPeerBuffer_property_data_array\>\`.
:::
::::::::
:::::::::
