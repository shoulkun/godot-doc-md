::::::: document
  ------------- ------
  github_url:   hide
  ------------- ------

:::::: {#streampeergzip .section}
[]{#class-streampeergzip}

# StreamPeerGZIP

**Experimental:** This class may be changed or removed in future
versions.

**Inherits:** :ref:\`StreamPeer\<class_StreamPeer\>\` **\<**
:ref:\`RefCounted\<class_RefCounted\>\` **\<**
:ref:\`Object\<class_Object\>\`

A stream peer that handles GZIP and deflate compression/decompression.

::: {#description .classref-introduction-group .section}
## Description

This class allows to compress or decompress data using GZIP/deflate in a
streaming fashion. This is particularly useful when compressing or
decompressing files that have to be sent through the network without
needing to allocate them all in memory.

After starting the stream via
:ref:\`start_compression()\<class_StreamPeerGZIP_method_start_compression\>\`
(or
:ref:\`start_decompression()\<class_StreamPeerGZIP_method_start_decompression\>\`),
calling
:ref:\`StreamPeer.put_partial_data()\<class_StreamPeer_method_put_partial_data\>\`
on this stream will compress (or decompress) the data, writing it to the
internal buffer. Calling
:ref:\`StreamPeer.get_available_bytes()\<class_StreamPeer_method_get_available_bytes\>\`
will return the pending bytes in the internal buffer, and
:ref:\`StreamPeer.get_partial_data()\<class_StreamPeer_method_get_partial_data\>\`
will retrieve the compressed (or decompressed) bytes from it. When the
stream is over, you must call
:ref:\`finish()\<class_StreamPeerGZIP_method_finish\>\` to ensure the
internal buffer is properly flushed (make sure to call
:ref:\`StreamPeer.get_available_bytes()\<class_StreamPeer_method_get_available_bytes\>\`
on last time to check if more data needs to be read after that).
:::

::: {#methods .classref-reftable-group .section}
## Methods

  -------------------------------------------- -----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------
  \|void\|                                     :ref:\`clear\<class_StreamPeerGZIP_method_clear\>\`()
  :ref:\`Error\<enum_@GlobalScope_Error\>\`   :ref:\`finish\<class_StreamPeerGZIP_method_finish\>\`()
  :ref:\`Error\<enum_@GlobalScope_Error\>\`   :ref:\`start_compression\<class_StreamPeerGZIP_method_start_compression\>\`(use_deflate: :ref:\`bool\<class_bool\>\` = false, buffer_size: :ref:\`int\<class_int\>\` = 65535)
  :ref:\`Error\<enum_@GlobalScope_Error\>\`   :ref:\`start_decompression\<class_StreamPeerGZIP_method_start_decompression\>\`(use_deflate: :ref:\`bool\<class_bool\>\` = false, buffer_size: :ref:\`int\<class_int\>\` = 65535)
  -------------------------------------------- -----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------
:::

------------------------------------------------------------------------

::: {#method-descriptions .classref-descriptions-group .section}
## Method Descriptions

\|void\| **clear**() :ref:\`🔗\<class_StreamPeerGZIP_method_clear\>\`

Clears this stream, resetting the internal state.

------------------------------------------------------------------------

:ref:\`Error\<enum_@GlobalScope_Error\>\` **finish**()
:ref:\`🔗\<class_StreamPeerGZIP_method_finish\>\`

Finalizes the stream, compressing any buffered chunk left.

You must call it only when you are compressing.

------------------------------------------------------------------------

:ref:\`Error\<enum_@GlobalScope_Error\>\`
**start_compression**(use_deflate: :ref:\`bool\<class_bool\>\` = false,
buffer_size: :ref:\`int\<class_int\>\` = 65535)
:ref:\`🔗\<class_StreamPeerGZIP_method_start_compression\>\`

Start the stream in compression mode with the given
`buffer_size`{.docutils .literal}, if `use_deflate`{.docutils .literal}
is `true`{.docutils .literal} uses deflate instead of GZIP.

------------------------------------------------------------------------

:ref:\`Error\<enum_@GlobalScope_Error\>\`
**start_decompression**(use_deflate: :ref:\`bool\<class_bool\>\` =
false, buffer_size: :ref:\`int\<class_int\>\` = 65535)
:ref:\`🔗\<class_StreamPeerGZIP_method_start_decompression\>\`

Start the stream in decompression mode with the given
`buffer_size`{.docutils .literal}, if `use_deflate`{.docutils .literal}
is `true`{.docutils .literal} uses deflate instead of GZIP.
:::
::::::
:::::::
