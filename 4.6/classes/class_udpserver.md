::::::::: document
  ------------- ------
  github_url:   hide
  ------------- ------

:::::::: {#udpserver .section}
[]{#class-udpserver}

# UDPServer

**Inherits:** :ref:\`RefCounted\<class_RefCounted\>\` **\<**
:ref:\`Object\<class_Object\>\`

Helper class to implement a UDP server.

::: {#description .classref-introduction-group .section}
## Description

A simple server that opens a UDP socket and returns connected
:ref:\`PacketPeerUDP\<class_PacketPeerUDP\>\` upon receiving new
packets. See also
:ref:\`PacketPeerUDP.connect_to_host()\<class_PacketPeerUDP_method_connect_to_host\>\`.

After starting the server
(:ref:\`listen()\<class_UDPServer_method_listen\>\`), you will need to
:ref:\`poll()\<class_UDPServer_method_poll\>\` it at regular intervals
(e.g. inside
:ref:\`Node._process()\<class_Node_private_method__process\>\`) for
it to process new packets, delivering them to the appropriate
:ref:\`PacketPeerUDP\<class_PacketPeerUDP\>\`, and taking new
connections.

Below a small example of how it can be used:
:::

::: {#properties .classref-reftable-group .section}
## Properties

  --------------------------- -------------------------------------------------------------------------------------- --------------------------
  :ref:\`int\<class_int\>\`   :ref:\`max_pending_connections\<class_UDPServer_property_max_pending_connections\>\`   `16`{.docutils .literal}
  --------------------------- -------------------------------------------------------------------------------------- --------------------------
:::

::: {#methods .classref-reftable-group .section}
## Methods

  ----------------------------------------------- -------------------------------------------------------------------------------------------------------------------------------------------
  :ref:\`int\<class_int\>\`                       :ref:\`get_local_port\<class_UDPServer_method_get_local_port\>\`() \|const\|
  :ref:\`bool\<class_bool\>\`                     :ref:\`is_connection_available\<class_UDPServer_method_is_connection_available\>\`() \|const\|
  :ref:\`bool\<class_bool\>\`                     :ref:\`is_listening\<class_UDPServer_method_is_listening\>\`() \|const\|
  :ref:\`Error\<enum_@GlobalScope_Error\>\`      :ref:\`listen\<class_UDPServer_method_listen\>\`(port: :ref:\`int\<class_int\>\`, bind_address: :ref:\`String\<class_String\>\` = \"\*\")
  :ref:\`Error\<enum_@GlobalScope_Error\>\`      :ref:\`poll\<class_UDPServer_method_poll\>\`()
  \|void\|                                        :ref:\`stop\<class_UDPServer_method_stop\>\`()
  :ref:\`PacketPeerUDP\<class_PacketPeerUDP\>\`   :ref:\`take_connection\<class_UDPServer_method_take_connection\>\`()
  ----------------------------------------------- -------------------------------------------------------------------------------------------------------------------------------------------
:::

------------------------------------------------------------------------

::: {#property-descriptions .classref-descriptions-group .section}
## Property Descriptions

:ref:\`int\<class_int\>\` **max_pending_connections** = `16`{.docutils
.literal}
:ref:\`🔗\<class_UDPServer_property_max_pending_connections\>\`

- \|void\| **set_max_pending_connections**(value:
  :ref:\`int\<class_int\>\`)
- :ref:\`int\<class_int\>\` **get_max_pending_connections**()

Define the maximum number of pending connections, during
:ref:\`poll()\<class_UDPServer_method_poll\>\`, any new pending
connection exceeding that value will be automatically dropped. Setting
this value to `0`{.docutils .literal} effectively prevents any new
pending connection to be accepted (e.g. when all your players have
connected).
:::

------------------------------------------------------------------------

::: {#method-descriptions .classref-descriptions-group .section}
## Method Descriptions

:ref:\`int\<class_int\>\` **get_local_port**() \|const\|
:ref:\`🔗\<class_UDPServer_method_get_local_port\>\`

Returns the local port this server is listening to.

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **is_connection_available**() \|const\|
:ref:\`🔗\<class_UDPServer_method_is_connection_available\>\`

Returns `true`{.docutils .literal} if a packet with a new address/port
combination was received on the socket.

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **is_listening**() \|const\|
:ref:\`🔗\<class_UDPServer_method_is_listening\>\`

Returns `true`{.docutils .literal} if the socket is open and listening
on a port.

------------------------------------------------------------------------

:ref:\`Error\<enum_@GlobalScope_Error\>\` **listen**(port:
:ref:\`int\<class_int\>\`, bind_address: :ref:\`String\<class_String\>\`
= \"\*\") :ref:\`🔗\<class_UDPServer_method_listen\>\`

Starts the server by opening a UDP socket listening on the given
`port`{.docutils .literal}. You can optionally specify a
`bind_address`{.docutils .literal} to only listen for packets sent to
that address. See also
:ref:\`PacketPeerUDP.bind()\<class_PacketPeerUDP_method_bind\>\`.

------------------------------------------------------------------------

:ref:\`Error\<enum_@GlobalScope_Error\>\` **poll**()
:ref:\`🔗\<class_UDPServer_method_poll\>\`

Call this method at regular intervals (e.g. inside
:ref:\`Node._process()\<class_Node_private_method__process\>\`) to
process new packets. Any packet from a known address/port pair will be
delivered to the appropriate
:ref:\`PacketPeerUDP\<class_PacketPeerUDP\>\`, while any packet received
from an unknown address/port pair will be added as a pending connection
(see
:ref:\`is_connection_available()\<class_UDPServer_method_is_connection_available\>\`
and
:ref:\`take_connection()\<class_UDPServer_method_take_connection\>\`).
The maximum number of pending connections is defined via
:ref:\`max_pending_connections\<class_UDPServer_property_max_pending_connections\>\`.

------------------------------------------------------------------------

\|void\| **stop**() :ref:\`🔗\<class_UDPServer_method_stop\>\`

Stops the server, closing the UDP socket if open. Will close all
connected :ref:\`PacketPeerUDP\<class_PacketPeerUDP\>\` accepted via
:ref:\`take_connection()\<class_UDPServer_method_take_connection\>\`
(remote peers will not be notified).

------------------------------------------------------------------------

:ref:\`PacketPeerUDP\<class_PacketPeerUDP\>\` **take_connection**()
:ref:\`🔗\<class_UDPServer_method_take_connection\>\`

Returns the first pending connection (connected to the appropriate
address/port). Will return `null`{.docutils .literal} if no new
connection is available. See also
:ref:\`is_connection_available()\<class_UDPServer_method_is_connection_available\>\`,
:ref:\`PacketPeerUDP.connect_to_host()\<class_PacketPeerUDP_method_connect_to_host\>\`.
:::
::::::::
:::::::::
