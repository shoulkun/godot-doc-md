::::::: document
  ------------- ------
  github_url:   hide
  ------------- ------

:::::: {#dtlsserver .section}
[]{#class-dtlsserver}

# DTLSServer

**Inherits:** :ref:\`RefCounted\<class_RefCounted\>\` **\<**
:ref:\`Object\<class_Object\>\`

Helper class to implement a DTLS server.

::: {#description .classref-introduction-group .section}
## Description

This class is used to store the state of a DTLS server. Upon
:ref:\`setup()\<class_DTLSServer_method_setup\>\` it converts connected
:ref:\`PacketPeerUDP\<class_PacketPeerUDP\>\` to
:ref:\`PacketPeerDTLS\<class_PacketPeerDTLS\>\` accepting them via
:ref:\`take_connection()\<class_DTLSServer_method_take_connection\>\` as
DTLS clients. Under the hood, this class is used to store the DTLS state
and cookies of the server. The reason of why the state and cookies are
needed is outside of the scope of this documentation.

Below a small example of how to use it:
:::

::: {#methods .classref-reftable-group .section}
## Methods

  ------------------------------------------------- ------------------------------------------------------------------------------------------------------------------------------
  :ref:\`Error\<enum_@GlobalScope_Error\>\`        :ref:\`setup\<class_DTLSServer_method_setup\>\`(server_options: :ref:\`TLSOptions\<class_TLSOptions\>\`)
  :ref:\`PacketPeerDTLS\<class_PacketPeerDTLS\>\`   :ref:\`take_connection\<class_DTLSServer_method_take_connection\>\`(udp_peer: :ref:\`PacketPeerUDP\<class_PacketPeerUDP\>\`)
  ------------------------------------------------- ------------------------------------------------------------------------------------------------------------------------------
:::

------------------------------------------------------------------------

::: {#method-descriptions .classref-descriptions-group .section}
## Method Descriptions

:ref:\`Error\<enum_@GlobalScope_Error\>\` **setup**(server_options:
:ref:\`TLSOptions\<class_TLSOptions\>\`)
:ref:\`🔗\<class_DTLSServer_method_setup\>\`

Setup the DTLS server to use the given `server_options`{.docutils
.literal}. See
:ref:\`TLSOptions.server()\<class_TLSOptions_method_server\>\`.

------------------------------------------------------------------------

:ref:\`PacketPeerDTLS\<class_PacketPeerDTLS\>\`
**take_connection**(udp_peer:
:ref:\`PacketPeerUDP\<class_PacketPeerUDP\>\`)
:ref:\`🔗\<class_DTLSServer_method_take_connection\>\`

Try to initiate the DTLS handshake with the given `udp_peer`{.docutils
.literal} which must be already connected (see
:ref:\`PacketPeerUDP.connect_to_host()\<class_PacketPeerUDP_method_connect_to_host\>\`).

**Note:** You must check that the state of the return PacketPeerUDP is
:ref:\`PacketPeerDTLS.STATUS_HANDSHAKING\<class_PacketPeerDTLS_constant_STATUS_HANDSHAKING\>\`,
as it is normal that 50% of the new connections will be invalid due to
cookie exchange.
:::
::::::
:::::::
