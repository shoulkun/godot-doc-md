::::::::: document
  ------------- ------
  github_url:   hide
  ------------- ------

:::::::: {#streampeer .section}
[]{#class-streampeer}

# StreamPeer

**Inherits:** :ref:\`RefCounted\<class_RefCounted\>\` **\<**
:ref:\`Object\<class_Object\>\`

**Inherited By:** :ref:\`StreamPeerBuffer\<class_StreamPeerBuffer\>\`,
:ref:\`StreamPeerExtension\<class_StreamPeerExtension\>\`,
:ref:\`StreamPeerGZIP\<class_StreamPeerGZIP\>\`,
:ref:\`StreamPeerSocket\<class_StreamPeerSocket\>\`,
:ref:\`StreamPeerTLS\<class_StreamPeerTLS\>\`

Abstract base class for interacting with streams.

::: {#description .classref-introduction-group .section}
## Description

StreamPeer is an abstract base class mostly used for stream-based
protocols (such as TCP). It provides an API for sending and receiving
data through streams as raw data or strings.

**Note:** When exporting to Android, make sure to enable the
`INTERNET`{.docutils .literal} permission in the Android export preset
before exporting the project or using one-click deploy. Otherwise,
network communication of any kind will be blocked by Android.
:::

::: {#properties .classref-reftable-group .section}
## Properties

  ----------------------------- ------------------------------------------------------------- -----------------------------
  :ref:\`bool\<class_bool\>\`   :ref:\`big_endian\<class_StreamPeer_property_big_endian\>\`   `false`{.docutils .literal}
  ----------------------------- ------------------------------------------------------------- -----------------------------
:::

::: {#methods .classref-reftable-group .section}
## Methods

  -------------------------------------------- --------------------------------------------------------------------------------------------------------------------------------------------------
  :ref:\`int\<class_int\>\`                    :ref:\`get_8\<class_StreamPeer_method_get_8\>\`()
  :ref:\`int\<class_int\>\`                    :ref:\`get_16\<class_StreamPeer_method_get_16\>\`()
  :ref:\`int\<class_int\>\`                    :ref:\`get_32\<class_StreamPeer_method_get_32\>\`()
  :ref:\`int\<class_int\>\`                    :ref:\`get_64\<class_StreamPeer_method_get_64\>\`()
  :ref:\`int\<class_int\>\`                    :ref:\`get_available_bytes\<class_StreamPeer_method_get_available_bytes\>\`() \|const\|
  :ref:\`Array\<class_Array\>\`                :ref:\`get_data\<class_StreamPeer_method_get_data\>\`(bytes: :ref:\`int\<class_int\>\`)
  :ref:\`float\<class_float\>\`                :ref:\`get_double\<class_StreamPeer_method_get_double\>\`()
  :ref:\`float\<class_float\>\`                :ref:\`get_float\<class_StreamPeer_method_get_float\>\`()
  :ref:\`float\<class_float\>\`                :ref:\`get_half\<class_StreamPeer_method_get_half\>\`()
  :ref:\`Array\<class_Array\>\`                :ref:\`get_partial_data\<class_StreamPeer_method_get_partial_data\>\`(bytes: :ref:\`int\<class_int\>\`)
  :ref:\`String\<class_String\>\`              :ref:\`get_string\<class_StreamPeer_method_get_string\>\`(bytes: :ref:\`int\<class_int\>\` = -1)
  :ref:\`int\<class_int\>\`                    :ref:\`get_u8\<class_StreamPeer_method_get_u8\>\`()
  :ref:\`int\<class_int\>\`                    :ref:\`get_u16\<class_StreamPeer_method_get_u16\>\`()
  :ref:\`int\<class_int\>\`                    :ref:\`get_u32\<class_StreamPeer_method_get_u32\>\`()
  :ref:\`int\<class_int\>\`                    :ref:\`get_u64\<class_StreamPeer_method_get_u64\>\`()
  :ref:\`String\<class_String\>\`              :ref:\`get_utf8_string\<class_StreamPeer_method_get_utf8_string\>\`(bytes: :ref:\`int\<class_int\>\` = -1)
  :ref:\`Variant\<class_Variant\>\`            :ref:\`get_var\<class_StreamPeer_method_get_var\>\`(allow_objects: :ref:\`bool\<class_bool\>\` = false)
  \|void\|                                     :ref:\`put_8\<class_StreamPeer_method_put_8\>\`(value: :ref:\`int\<class_int\>\`)
  \|void\|                                     :ref:\`put_16\<class_StreamPeer_method_put_16\>\`(value: :ref:\`int\<class_int\>\`)
  \|void\|                                     :ref:\`put_32\<class_StreamPeer_method_put_32\>\`(value: :ref:\`int\<class_int\>\`)
  \|void\|                                     :ref:\`put_64\<class_StreamPeer_method_put_64\>\`(value: :ref:\`int\<class_int\>\`)
  :ref:\`Error\<enum_@GlobalScope_Error\>\`   :ref:\`put_data\<class_StreamPeer_method_put_data\>\`(data: :ref:\`PackedByteArray\<class_PackedByteArray\>\`)
  \|void\|                                     :ref:\`put_double\<class_StreamPeer_method_put_double\>\`(value: :ref:\`float\<class_float\>\`)
  \|void\|                                     :ref:\`put_float\<class_StreamPeer_method_put_float\>\`(value: :ref:\`float\<class_float\>\`)
  \|void\|                                     :ref:\`put_half\<class_StreamPeer_method_put_half\>\`(value: :ref:\`float\<class_float\>\`)
  :ref:\`Array\<class_Array\>\`                :ref:\`put_partial_data\<class_StreamPeer_method_put_partial_data\>\`(data: :ref:\`PackedByteArray\<class_PackedByteArray\>\`)
  \|void\|                                     :ref:\`put_string\<class_StreamPeer_method_put_string\>\`(value: :ref:\`String\<class_String\>\`)
  \|void\|                                     :ref:\`put_u8\<class_StreamPeer_method_put_u8\>\`(value: :ref:\`int\<class_int\>\`)
  \|void\|                                     :ref:\`put_u16\<class_StreamPeer_method_put_u16\>\`(value: :ref:\`int\<class_int\>\`)
  \|void\|                                     :ref:\`put_u32\<class_StreamPeer_method_put_u32\>\`(value: :ref:\`int\<class_int\>\`)
  \|void\|                                     :ref:\`put_u64\<class_StreamPeer_method_put_u64\>\`(value: :ref:\`int\<class_int\>\`)
  \|void\|                                     :ref:\`put_utf8_string\<class_StreamPeer_method_put_utf8_string\>\`(value: :ref:\`String\<class_String\>\`)
  \|void\|                                     :ref:\`put_var\<class_StreamPeer_method_put_var\>\`(value: :ref:\`Variant\<class_Variant\>\`, full_objects: :ref:\`bool\<class_bool\>\` = false)
  -------------------------------------------- --------------------------------------------------------------------------------------------------------------------------------------------------
:::

------------------------------------------------------------------------

::: {#property-descriptions .classref-descriptions-group .section}
## Property Descriptions

:ref:\`bool\<class_bool\>\` **big_endian** = `false`{.docutils .literal}
:ref:\`🔗\<class_StreamPeer_property_big_endian\>\`

- \|void\| **set_big_endian**(value: :ref:\`bool\<class_bool\>\`)
- :ref:\`bool\<class_bool\>\` **is_big_endian_enabled**()

If `true`{.docutils .literal}, this **StreamPeer** will using big-endian
format for encoding and decoding.
:::

------------------------------------------------------------------------

::: {#method-descriptions .classref-descriptions-group .section}
## Method Descriptions

:ref:\`int\<class_int\>\` **get_8**()
:ref:\`🔗\<class_StreamPeer_method_get_8\>\`

Gets a signed byte from the stream.

------------------------------------------------------------------------

:ref:\`int\<class_int\>\` **get_16**()
:ref:\`🔗\<class_StreamPeer_method_get_16\>\`

Gets a signed 16-bit value from the stream.

------------------------------------------------------------------------

:ref:\`int\<class_int\>\` **get_32**()
:ref:\`🔗\<class_StreamPeer_method_get_32\>\`

Gets a signed 32-bit value from the stream.

------------------------------------------------------------------------

:ref:\`int\<class_int\>\` **get_64**()
:ref:\`🔗\<class_StreamPeer_method_get_64\>\`

Gets a signed 64-bit value from the stream.

------------------------------------------------------------------------

:ref:\`int\<class_int\>\` **get_available_bytes**() \|const\|
:ref:\`🔗\<class_StreamPeer_method_get_available_bytes\>\`

Returns the number of bytes this **StreamPeer** has available.

------------------------------------------------------------------------

:ref:\`Array\<class_Array\>\` **get_data**(bytes:
:ref:\`int\<class_int\>\`)
:ref:\`🔗\<class_StreamPeer_method_get_data\>\`

Returns a chunk data with the received bytes, as an
:ref:\`Array\<class_Array\>\` containing two elements: an
:ref:\`Error\<enum_@GlobalScope_Error\>\` constant and a
:ref:\`PackedByteArray\<class_PackedByteArray\>\`. `bytes`{.docutils
.literal} is the number of bytes to be received. If not enough bytes are
available, the function will block until the desired amount is received.

------------------------------------------------------------------------

:ref:\`float\<class_float\>\` **get_double**()
:ref:\`🔗\<class_StreamPeer_method_get_double\>\`

Gets a double-precision float from the stream.

------------------------------------------------------------------------

:ref:\`float\<class_float\>\` **get_float**()
:ref:\`🔗\<class_StreamPeer_method_get_float\>\`

Gets a single-precision float from the stream.

------------------------------------------------------------------------

:ref:\`float\<class_float\>\` **get_half**()
:ref:\`🔗\<class_StreamPeer_method_get_half\>\`

Gets a half-precision float from the stream.

------------------------------------------------------------------------

:ref:\`Array\<class_Array\>\` **get_partial_data**(bytes:
:ref:\`int\<class_int\>\`)
:ref:\`🔗\<class_StreamPeer_method_get_partial_data\>\`

Returns a chunk data with the received bytes, as an
:ref:\`Array\<class_Array\>\` containing two elements: an
:ref:\`Error\<enum_@GlobalScope_Error\>\` constant and a
:ref:\`PackedByteArray\<class_PackedByteArray\>\`. `bytes`{.docutils
.literal} is the number of bytes to be received. If not enough bytes are
available, the function will return how many were actually received.

------------------------------------------------------------------------

:ref:\`String\<class_String\>\` **get_string**(bytes:
:ref:\`int\<class_int\>\` = -1)
:ref:\`🔗\<class_StreamPeer_method_get_string\>\`

Gets an ASCII string with byte-length `bytes`{.docutils .literal} from
the stream. If `bytes`{.docutils .literal} is negative (default) the
length will be read from the stream using the reverse process of
:ref:\`put_string()\<class_StreamPeer_method_put_string\>\`.

------------------------------------------------------------------------

:ref:\`int\<class_int\>\` **get_u8**()
:ref:\`🔗\<class_StreamPeer_method_get_u8\>\`

Gets an unsigned byte from the stream.

------------------------------------------------------------------------

:ref:\`int\<class_int\>\` **get_u16**()
:ref:\`🔗\<class_StreamPeer_method_get_u16\>\`

Gets an unsigned 16-bit value from the stream.

------------------------------------------------------------------------

:ref:\`int\<class_int\>\` **get_u32**()
:ref:\`🔗\<class_StreamPeer_method_get_u32\>\`

Gets an unsigned 32-bit value from the stream.

------------------------------------------------------------------------

:ref:\`int\<class_int\>\` **get_u64**()
:ref:\`🔗\<class_StreamPeer_method_get_u64\>\`

Gets an unsigned 64-bit value from the stream.

------------------------------------------------------------------------

:ref:\`String\<class_String\>\` **get_utf8_string**(bytes:
:ref:\`int\<class_int\>\` = -1)
:ref:\`🔗\<class_StreamPeer_method_get_utf8_string\>\`

Gets a UTF-8 string with byte-length `bytes`{.docutils .literal} from
the stream (this decodes the string sent as UTF-8). If `bytes`{.docutils
.literal} is negative (default) the length will be read from the stream
using the reverse process of
:ref:\`put_utf8_string()\<class_StreamPeer_method_put_utf8_string\>\`.

------------------------------------------------------------------------

:ref:\`Variant\<class_Variant\>\` **get_var**(allow_objects:
:ref:\`bool\<class_bool\>\` = false)
:ref:\`🔗\<class_StreamPeer_method_get_var\>\`

Gets a Variant from the stream. If `allow_objects`{.docutils .literal}
is `true`{.docutils .literal}, decoding objects is allowed.

Internally, this uses the same decoding mechanism as the
:ref:\`@GlobalScope.bytes_to_var()\<class_@GlobalScope_method_bytes_to_var\>\`
method.

**Warning:** Deserialized objects can contain code which gets executed.
Do not use this option if the serialized object comes from untrusted
sources to avoid potential security threats such as remote code
execution.

------------------------------------------------------------------------

\|void\| **put_8**(value: :ref:\`int\<class_int\>\`)
:ref:\`🔗\<class_StreamPeer_method_put_8\>\`

Puts a signed byte into the stream.

------------------------------------------------------------------------

\|void\| **put_16**(value: :ref:\`int\<class_int\>\`)
:ref:\`🔗\<class_StreamPeer_method_put_16\>\`

Puts a signed 16-bit value into the stream.

------------------------------------------------------------------------

\|void\| **put_32**(value: :ref:\`int\<class_int\>\`)
:ref:\`🔗\<class_StreamPeer_method_put_32\>\`

Puts a signed 32-bit value into the stream.

------------------------------------------------------------------------

\|void\| **put_64**(value: :ref:\`int\<class_int\>\`)
:ref:\`🔗\<class_StreamPeer_method_put_64\>\`

Puts a signed 64-bit value into the stream.

------------------------------------------------------------------------

:ref:\`Error\<enum_@GlobalScope_Error\>\` **put_data**(data:
:ref:\`PackedByteArray\<class_PackedByteArray\>\`)
:ref:\`🔗\<class_StreamPeer_method_put_data\>\`

Sends a chunk of data through the connection, blocking if necessary
until the data is done sending. This function returns an
:ref:\`Error\<enum_@GlobalScope_Error\>\` code.

------------------------------------------------------------------------

\|void\| **put_double**(value: :ref:\`float\<class_float\>\`)
:ref:\`🔗\<class_StreamPeer_method_put_double\>\`

Puts a double-precision float into the stream.

------------------------------------------------------------------------

\|void\| **put_float**(value: :ref:\`float\<class_float\>\`)
:ref:\`🔗\<class_StreamPeer_method_put_float\>\`

Puts a single-precision float into the stream.

------------------------------------------------------------------------

\|void\| **put_half**(value: :ref:\`float\<class_float\>\`)
:ref:\`🔗\<class_StreamPeer_method_put_half\>\`

Puts a half-precision float into the stream.

------------------------------------------------------------------------

:ref:\`Array\<class_Array\>\` **put_partial_data**(data:
:ref:\`PackedByteArray\<class_PackedByteArray\>\`)
:ref:\`🔗\<class_StreamPeer_method_put_partial_data\>\`

Sends a chunk of data through the connection. If all the data could not
be sent at once, only part of it will. This function returns two values,
an :ref:\`Error\<enum_@GlobalScope_Error\>\` code and an integer,
describing how much data was actually sent.

------------------------------------------------------------------------

\|void\| **put_string**(value: :ref:\`String\<class_String\>\`)
:ref:\`🔗\<class_StreamPeer_method_put_string\>\`

Puts a zero-terminated ASCII string into the stream prepended by a
32-bit unsigned integer representing its size.

**Note:** To put an ASCII string without prepending its size, you can
use :ref:\`put_data()\<class_StreamPeer_method_put_data\>\`:

------------------------------------------------------------------------

\|void\| **put_u8**(value: :ref:\`int\<class_int\>\`)
:ref:\`🔗\<class_StreamPeer_method_put_u8\>\`

Puts an unsigned byte into the stream.

------------------------------------------------------------------------

\|void\| **put_u16**(value: :ref:\`int\<class_int\>\`)
:ref:\`🔗\<class_StreamPeer_method_put_u16\>\`

Puts an unsigned 16-bit value into the stream.

------------------------------------------------------------------------

\|void\| **put_u32**(value: :ref:\`int\<class_int\>\`)
:ref:\`🔗\<class_StreamPeer_method_put_u32\>\`

Puts an unsigned 32-bit value into the stream.

------------------------------------------------------------------------

\|void\| **put_u64**(value: :ref:\`int\<class_int\>\`)
:ref:\`🔗\<class_StreamPeer_method_put_u64\>\`

Puts an unsigned 64-bit value into the stream.

------------------------------------------------------------------------

\|void\| **put_utf8_string**(value: :ref:\`String\<class_String\>\`)
:ref:\`🔗\<class_StreamPeer_method_put_utf8_string\>\`

Puts a zero-terminated UTF-8 string into the stream prepended by a 32
bits unsigned integer representing its size.

**Note:** To put a UTF-8 string without prepending its size, you can use
:ref:\`put_data()\<class_StreamPeer_method_put_data\>\`:

------------------------------------------------------------------------

\|void\| **put_var**(value: :ref:\`Variant\<class_Variant\>\`,
full_objects: :ref:\`bool\<class_bool\>\` = false)
:ref:\`🔗\<class_StreamPeer_method_put_var\>\`

Puts a Variant into the stream. If `full_objects`{.docutils .literal} is
`true`{.docutils .literal} encoding objects is allowed (and can
potentially include code).

Internally, this uses the same encoding mechanism as the
:ref:\`@GlobalScope.var_to_bytes()\<class_@GlobalScope_method_var_to_bytes\>\`
method.
:::
::::::::
:::::::::
