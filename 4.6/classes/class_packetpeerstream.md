::::::::: document
  ------------- ------
  github_url:   hide
  ------------- ------

:::::::: {#packetpeerstream .section}
[]{#class-packetpeerstream}

# PacketPeerStream

**Inherits:** :ref:\`PacketPeer\<class_PacketPeer\>\` **\<**
:ref:\`RefCounted\<class_RefCounted\>\` **\<**
:ref:\`Object\<class_Object\>\`

Wrapper to use a PacketPeer over a StreamPeer.

::: {#description .classref-introduction-group .section}
## Description

PacketStreamPeer provides a wrapper for working using packets over a
stream. This allows for using packet based code with StreamPeers.
PacketPeerStream implements a custom protocol over the StreamPeer, so
the user should not read or write to the wrapped StreamPeer directly.

**Note:** When exporting to Android, make sure to enable the
`INTERNET`{.docutils .literal} permission in the Android export preset
before exporting the project or using one-click deploy. Otherwise,
network communication of any kind will be blocked by Android.
:::

::: {#properties .classref-reftable-group .section}
## Properties

  ----------------------------------------- ------------------------------------------------------------------------------------------- -----------------------------
  :ref:\`int\<class_int\>\`                 :ref:\`input_buffer_max_size\<class_PacketPeerStream_property_input_buffer_max_size\>\`     `65532`{.docutils .literal}
  :ref:\`int\<class_int\>\`                 :ref:\`output_buffer_max_size\<class_PacketPeerStream_property_output_buffer_max_size\>\`   `65532`{.docutils .literal}
  :ref:\`StreamPeer\<class_StreamPeer\>\`   :ref:\`stream_peer\<class_PacketPeerStream_property_stream_peer\>\`                          
  ----------------------------------------- ------------------------------------------------------------------------------------------- -----------------------------
:::

------------------------------------------------------------------------

::::: {#property-descriptions .classref-descriptions-group .section}
## Property Descriptions

:ref:\`int\<class_int\>\` **input_buffer_max_size** = `65532`{.docutils
.literal}
:ref:\`🔗\<class_PacketPeerStream_property_input_buffer_max_size\>\`

- \|void\| **set_input_buffer_max_size**(value:
  :ref:\`int\<class_int\>\`)
- :ref:\`int\<class_int\>\` **get_input_buffer_max_size**()

::: {.contribute .docutils .container}
There is currently no description for this property. Please help us by
[contributing
one](https://contributing.godotengine.org/en/latest/documentation/class_reference.html){.reference
.external}!
:::

------------------------------------------------------------------------

:ref:\`int\<class_int\>\` **output_buffer_max_size** = `65532`{.docutils
.literal}
:ref:\`🔗\<class_PacketPeerStream_property_output_buffer_max_size\>\`

- \|void\| **set_output_buffer_max_size**(value:
  :ref:\`int\<class_int\>\`)
- :ref:\`int\<class_int\>\` **get_output_buffer_max_size**()

::: {.contribute .docutils .container}
There is currently no description for this property. Please help us by
[contributing
one](https://contributing.godotengine.org/en/latest/documentation/class_reference.html){.reference
.external}!
:::

------------------------------------------------------------------------

:ref:\`StreamPeer\<class_StreamPeer\>\` **stream_peer**
:ref:\`🔗\<class_PacketPeerStream_property_stream_peer\>\`

- \|void\| **set_stream_peer**(value:
  :ref:\`StreamPeer\<class_StreamPeer\>\`)
- :ref:\`StreamPeer\<class_StreamPeer\>\` **get_stream_peer**()

The wrapped :ref:\`StreamPeer\<class_StreamPeer\>\` object.
:::::
::::::::
:::::::::
