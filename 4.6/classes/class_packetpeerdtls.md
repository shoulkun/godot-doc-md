:::::::: document
  ------------- ------
  github_url:   hide
  ------------- ------

::::::: {#packetpeerdtls .section}
[]{#class-packetpeerdtls}

# PacketPeerDTLS

**Inherits:** :ref:\`PacketPeer\<class_PacketPeer\>\` **\<**
:ref:\`RefCounted\<class_RefCounted\>\` **\<**
:ref:\`Object\<class_Object\>\`

DTLS packet peer.

::: {#description .classref-introduction-group .section}
## Description

This class represents a DTLS peer connection. It can be used to connect
to a DTLS server, and is returned by
:ref:\`DTLSServer.take_connection()\<class_DTLSServer_method_take_connection\>\`.

**Note:** When exporting to Android, make sure to enable the
`INTERNET`{.docutils .literal} permission in the Android export preset
before exporting the project or using one-click deploy. Otherwise,
network communication of any kind will be blocked by Android.

**Warning:** TLS certificate revocation and certificate pinning are
currently not supported. Revoked certificates are accepted as long as
they are otherwise valid. If this is a concern, you may want to use
automatically managed certificates with a short validity period.
:::

::: {#methods .classref-reftable-group .section}
## Methods

  ----------------------------------------------- ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------
  :ref:\`Error\<enum_@GlobalScope_Error\>\`      :ref:\`connect_to_peer\<class_PacketPeerDTLS_method_connect_to_peer\>\`(packet_peer: :ref:\`PacketPeerUDP\<class_PacketPeerUDP\>\`, hostname: :ref:\`String\<class_String\>\`, client_options: :ref:\`TLSOptions\<class_TLSOptions\>\` = null)
  \|void\|                                        :ref:\`disconnect_from_peer\<class_PacketPeerDTLS_method_disconnect_from_peer\>\`()
  :ref:\`Status\<enum_PacketPeerDTLS_Status\>\`   :ref:\`get_status\<class_PacketPeerDTLS_method_get_status\>\`() \|const\|
  \|void\|                                        :ref:\`poll\<class_PacketPeerDTLS_method_poll\>\`()
  ----------------------------------------------- ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------
:::

------------------------------------------------------------------------

::: {#enumerations .classref-descriptions-group .section}
## Enumerations

enum **Status**: :ref:\`🔗\<enum_PacketPeerDTLS_Status\>\`

:ref:\`Status\<enum_PacketPeerDTLS_Status\>\` **STATUS_DISCONNECTED** =
`0`{.docutils .literal}

A status representing a **PacketPeerDTLS** that is disconnected.

:ref:\`Status\<enum_PacketPeerDTLS_Status\>\` **STATUS_HANDSHAKING** =
`1`{.docutils .literal}

A status representing a **PacketPeerDTLS** that is currently performing
the handshake with a remote peer.

:ref:\`Status\<enum_PacketPeerDTLS_Status\>\` **STATUS_CONNECTED** =
`2`{.docutils .literal}

A status representing a **PacketPeerDTLS** that is connected to a remote
peer.

:ref:\`Status\<enum_PacketPeerDTLS_Status\>\` **STATUS_ERROR** =
`3`{.docutils .literal}

A status representing a **PacketPeerDTLS** in a generic error state.

:ref:\`Status\<enum_PacketPeerDTLS_Status\>\`
**STATUS_ERROR_HOSTNAME_MISMATCH** = `4`{.docutils .literal}

An error status that shows a mismatch in the DTLS certificate domain
presented by the host and the domain requested for validation.
:::

------------------------------------------------------------------------

::: {#method-descriptions .classref-descriptions-group .section}
## Method Descriptions

:ref:\`Error\<enum_@GlobalScope_Error\>\`
**connect_to_peer**(packet_peer:
:ref:\`PacketPeerUDP\<class_PacketPeerUDP\>\`, hostname:
:ref:\`String\<class_String\>\`, client_options:
:ref:\`TLSOptions\<class_TLSOptions\>\` = null)
:ref:\`🔗\<class_PacketPeerDTLS_method_connect_to_peer\>\`

Connects a `packet_peer`{.docutils .literal} beginning the DTLS
handshake using the underlying
:ref:\`PacketPeerUDP\<class_PacketPeerUDP\>\` which must be connected
(see
:ref:\`PacketPeerUDP.connect_to_host()\<class_PacketPeerUDP_method_connect_to_host\>\`).
You can optionally specify the `client_options`{.docutils .literal} to
be used while verifying the TLS connections. See
:ref:\`TLSOptions.client()\<class_TLSOptions_method_client\>\` and
:ref:\`TLSOptions.client_unsafe()\<class_TLSOptions_method_client_unsafe\>\`.

------------------------------------------------------------------------

\|void\| **disconnect_from_peer**()
:ref:\`🔗\<class_PacketPeerDTLS_method_disconnect_from_peer\>\`

Disconnects this peer, terminating the DTLS session.

------------------------------------------------------------------------

:ref:\`Status\<enum_PacketPeerDTLS_Status\>\` **get_status**() \|const\|
:ref:\`🔗\<class_PacketPeerDTLS_method_get_status\>\`

Returns the status of the connection.

------------------------------------------------------------------------

\|void\| **poll**() :ref:\`🔗\<class_PacketPeerDTLS_method_poll\>\`

Poll the connection to check for incoming packets. Call this frequently
to update the status and keep the connection working.
:::
:::::::
::::::::
