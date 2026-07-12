::::::::: document
  ------------- ------
  github_url:   hide
  ------------- ------

:::::::: {#streampeertls .section}
[]{#class-streampeertls}

# StreamPeerTLS

**Inherits:** :ref:\`StreamPeer\<class_StreamPeer\>\` **\<**
:ref:\`RefCounted\<class_RefCounted\>\` **\<**
:ref:\`Object\<class_Object\>\`

A stream peer that handles TLS connections.

::: {#description .classref-introduction-group .section}
## Description

A stream peer that handles TLS connections. This object can be used to
connect to a TLS server or accept a single TLS client connection.

**Note:** When exporting to Android, make sure to enable the
`INTERNET`{.docutils .literal} permission in the Android export preset
before exporting the project or using one-click deploy. Otherwise,
network communication of any kind will be blocked by Android.
:::

::: {#tutorials .classref-introduction-group .section}
## Tutorials

- :doc:\`TLS certificates \<../tutorials/networking/ssl_certificates\>\`
:::

::: {#methods .classref-reftable-group .section}
## Methods

  ---------------------------------------------- -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------
  :ref:\`Error\<enum_@GlobalScope_Error\>\`     :ref:\`accept_stream\<class_StreamPeerTLS_method_accept_stream\>\`(stream: :ref:\`StreamPeer\<class_StreamPeer\>\`, server_options: :ref:\`TLSOptions\<class_TLSOptions\>\`)
  :ref:\`Error\<enum_@GlobalScope_Error\>\`     :ref:\`connect_to_stream\<class_StreamPeerTLS_method_connect_to_stream\>\`(stream: :ref:\`StreamPeer\<class_StreamPeer\>\`, common_name: :ref:\`String\<class_String\>\`, client_options: :ref:\`TLSOptions\<class_TLSOptions\>\` = null)
  \|void\|                                       :ref:\`disconnect_from_stream\<class_StreamPeerTLS_method_disconnect_from_stream\>\`()
  :ref:\`Status\<enum_StreamPeerTLS_Status\>\`   :ref:\`get_status\<class_StreamPeerTLS_method_get_status\>\`() \|const\|
  :ref:\`StreamPeer\<class_StreamPeer\>\`        :ref:\`get_stream\<class_StreamPeerTLS_method_get_stream\>\`() \|const\|
  \|void\|                                       :ref:\`poll\<class_StreamPeerTLS_method_poll\>\`()
  ---------------------------------------------- -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------
:::

------------------------------------------------------------------------

::: {#enumerations .classref-descriptions-group .section}
## Enumerations

enum **Status**: :ref:\`🔗\<enum_StreamPeerTLS_Status\>\`

:ref:\`Status\<enum_StreamPeerTLS_Status\>\` **STATUS_DISCONNECTED** =
`0`{.docutils .literal}

A status representing a **StreamPeerTLS** that is disconnected.

:ref:\`Status\<enum_StreamPeerTLS_Status\>\` **STATUS_HANDSHAKING** =
`1`{.docutils .literal}

A status representing a **StreamPeerTLS** during handshaking.

:ref:\`Status\<enum_StreamPeerTLS_Status\>\` **STATUS_CONNECTED** =
`2`{.docutils .literal}

A status representing a **StreamPeerTLS** that is connected to a host.

:ref:\`Status\<enum_StreamPeerTLS_Status\>\` **STATUS_ERROR** =
`3`{.docutils .literal}

A status representing a **StreamPeerTLS** in error state.

:ref:\`Status\<enum_StreamPeerTLS_Status\>\`
**STATUS_ERROR_HOSTNAME_MISMATCH** = `4`{.docutils .literal}

An error status that shows a mismatch in the TLS certificate domain
presented by the host and the domain requested for validation.
:::

------------------------------------------------------------------------

::: {#method-descriptions .classref-descriptions-group .section}
## Method Descriptions

:ref:\`Error\<enum_@GlobalScope_Error\>\` **accept_stream**(stream:
:ref:\`StreamPeer\<class_StreamPeer\>\`, server_options:
:ref:\`TLSOptions\<class_TLSOptions\>\`)
:ref:\`🔗\<class_StreamPeerTLS_method_accept_stream\>\`

Accepts a peer connection as a server using the given
`server_options`{.docutils .literal}. See
:ref:\`TLSOptions.server()\<class_TLSOptions_method_server\>\`.

------------------------------------------------------------------------

:ref:\`Error\<enum_@GlobalScope_Error\>\` **connect_to_stream**(stream:
:ref:\`StreamPeer\<class_StreamPeer\>\`, common_name:
:ref:\`String\<class_String\>\`, client_options:
:ref:\`TLSOptions\<class_TLSOptions\>\` = null)
:ref:\`🔗\<class_StreamPeerTLS_method_connect_to_stream\>\`

Connects to a peer using an underlying
:ref:\`StreamPeer\<class_StreamPeer\>\` `stream`{.docutils .literal} and
verifying the remote certificate is correctly signed for the given
`common_name`{.docutils .literal}. You can pass the optional
`client_options`{.docutils .literal} parameter to customize the trusted
certification authorities, or disable the common name verification. See
:ref:\`TLSOptions.client()\<class_TLSOptions_method_client\>\` and
:ref:\`TLSOptions.client_unsafe()\<class_TLSOptions_method_client_unsafe\>\`.

------------------------------------------------------------------------

\|void\| **disconnect_from_stream**()
:ref:\`🔗\<class_StreamPeerTLS_method_disconnect_from_stream\>\`

Disconnects from host.

------------------------------------------------------------------------

:ref:\`Status\<enum_StreamPeerTLS_Status\>\` **get_status**() \|const\|
:ref:\`🔗\<class_StreamPeerTLS_method_get_status\>\`

Returns the status of the connection.

------------------------------------------------------------------------

:ref:\`StreamPeer\<class_StreamPeer\>\` **get_stream**() \|const\|
:ref:\`🔗\<class_StreamPeerTLS_method_get_stream\>\`

Returns the underlying :ref:\`StreamPeer\<class_StreamPeer\>\`
connection, used in
:ref:\`accept_stream()\<class_StreamPeerTLS_method_accept_stream\>\` or
:ref:\`connect_to_stream()\<class_StreamPeerTLS_method_connect_to_stream\>\`.

------------------------------------------------------------------------

\|void\| **poll**() :ref:\`🔗\<class_StreamPeerTLS_method_poll\>\`

Poll the connection to check for incoming bytes. Call this right before
:ref:\`StreamPeer.get_available_bytes()\<class_StreamPeer_method_get_available_bytes\>\`
for it to work properly.
:::
::::::::
:::::::::
