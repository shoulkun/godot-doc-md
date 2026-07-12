::::::::: document
  ------------- ------
  github_url:   hide
  ------------- ------

:::::::: {#enetconnection .section}
[]{#class-enetconnection}

# ENetConnection

**Inherits:** :ref:\`RefCounted\<class_RefCounted\>\` **\<**
:ref:\`Object\<class_Object\>\`

A wrapper class for an
[ENetHost](http://enet.bespin.org/group__host.html){.reference
.external}.

::: {#description .classref-introduction-group .section}
## Description

ENet\'s purpose is to provide a relatively thin, simple and robust
network communication layer on top of UDP (User Datagram Protocol).
:::

::: {#tutorials .classref-introduction-group .section}
## Tutorials

- [API documentation on the ENet
  website](http://enet.bespin.org/usergroup0.html){.reference .external}
:::

::: {#methods .classref-reftable-group .section}
## Methods

  ---------------------------------------------------------------------------------- -----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------
  \|void\|                                                                           :ref:\`bandwidth_limit\<class_ENetConnection_method_bandwidth_limit\>\`(in_bandwidth: :ref:\`int\<class_int\>\` = 0, out_bandwidth: :ref:\`int\<class_int\>\` = 0)
  \|void\|                                                                           :ref:\`broadcast\<class_ENetConnection_method_broadcast\>\`(channel: :ref:\`int\<class_int\>\`, packet: :ref:\`PackedByteArray\<class_PackedByteArray\>\`, flags: :ref:\`int\<class_int\>\`)
  \|void\|                                                                           :ref:\`channel_limit\<class_ENetConnection_method_channel_limit\>\`(limit: :ref:\`int\<class_int\>\`)
  \|void\|                                                                           :ref:\`compress\<class_ENetConnection_method_compress\>\`(mode: :ref:\`CompressionMode\<enum_ENetConnection_CompressionMode\>\`)
  :ref:\`ENetPacketPeer\<class_ENetPacketPeer\>\`                                    :ref:\`connect_to_host\<class_ENetConnection_method_connect_to_host\>\`(address: :ref:\`String\<class_String\>\`, port: :ref:\`int\<class_int\>\`, channels: :ref:\`int\<class_int\>\` = 0, data: :ref:\`int\<class_int\>\` = 0)
  :ref:\`Error\<enum_@GlobalScope_Error\>\`                                         :ref:\`create_host\<class_ENetConnection_method_create_host\>\`(max_peers: :ref:\`int\<class_int\>\` = 32, max_channels: :ref:\`int\<class_int\>\` = 0, in_bandwidth: :ref:\`int\<class_int\>\` = 0, out_bandwidth: :ref:\`int\<class_int\>\` = 0)
  :ref:\`Error\<enum_@GlobalScope_Error\>\`                                         :ref:\`create_host_bound\<class_ENetConnection_method_create_host_bound\>\`(bind_address: :ref:\`String\<class_String\>\`, bind_port: :ref:\`int\<class_int\>\`, max_peers: :ref:\`int\<class_int\>\` = 32, max_channels: :ref:\`int\<class_int\>\` = 0, in_bandwidth: :ref:\`int\<class_int\>\` = 0, out_bandwidth: :ref:\`int\<class_int\>\` = 0)
  \|void\|                                                                           :ref:\`destroy\<class_ENetConnection_method_destroy\>\`()
  :ref:\`Error\<enum_@GlobalScope_Error\>\`                                         :ref:\`dtls_client_setup\<class_ENetConnection_method_dtls_client_setup\>\`(hostname: :ref:\`String\<class_String\>\`, client_options: :ref:\`TLSOptions\<class_TLSOptions\>\` = null)
  :ref:\`Error\<enum_@GlobalScope_Error\>\`                                         :ref:\`dtls_server_setup\<class_ENetConnection_method_dtls_server_setup\>\`(server_options: :ref:\`TLSOptions\<class_TLSOptions\>\`)
  \|void\|                                                                           :ref:\`flush\<class_ENetConnection_method_flush\>\`()
  :ref:\`int\<class_int\>\`                                                          :ref:\`get_local_port\<class_ENetConnection_method_get_local_port\>\`() \|const\|
  :ref:\`int\<class_int\>\`                                                          :ref:\`get_max_channels\<class_ENetConnection_method_get_max_channels\>\`() \|const\|
  :ref:\`Array\<class_Array\>\`\[:ref:\`ENetPacketPeer\<class_ENetPacketPeer\>\`\]   :ref:\`get_peers\<class_ENetConnection_method_get_peers\>\`()
  :ref:\`float\<class_float\>\`                                                      :ref:\`pop_statistic\<class_ENetConnection_method_pop_statistic\>\`(statistic: :ref:\`HostStatistic\<enum_ENetConnection_HostStatistic\>\`)
  \|void\|                                                                           :ref:\`refuse_new_connections\<class_ENetConnection_method_refuse_new_connections\>\`(refuse: :ref:\`bool\<class_bool\>\`)
  :ref:\`Array\<class_Array\>\`                                                      :ref:\`service\<class_ENetConnection_method_service\>\`(timeout: :ref:\`int\<class_int\>\` = 0)
  \|void\|                                                                           :ref:\`socket_send\<class_ENetConnection_method_socket_send\>\`(destination_address: :ref:\`String\<class_String\>\`, destination_port: :ref:\`int\<class_int\>\`, packet: :ref:\`PackedByteArray\<class_PackedByteArray\>\`)
  ---------------------------------------------------------------------------------- -----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------
:::

------------------------------------------------------------------------

::: {#enumerations .classref-descriptions-group .section}
## Enumerations

enum **CompressionMode**:
:ref:\`🔗\<enum_ENetConnection_CompressionMode\>\`

:ref:\`CompressionMode\<enum_ENetConnection_CompressionMode\>\`
**COMPRESS_NONE** = `0`{.docutils .literal}

No compression. This uses the most bandwidth, but has the upside of
requiring the fewest CPU resources. This option may also be used to make
network debugging using tools like Wireshark easier.

:ref:\`CompressionMode\<enum_ENetConnection_CompressionMode\>\`
**COMPRESS_RANGE_CODER** = `1`{.docutils .literal}

ENet\'s built-in range encoding. Works well on small packets, but is not
the most efficient algorithm on packets larger than 4 KB.

:ref:\`CompressionMode\<enum_ENetConnection_CompressionMode\>\`
**COMPRESS_FASTLZ** = `2`{.docutils .literal}

[FastLZ](https://fastlz.org/){.reference .external} compression. This
option uses less CPU resources compared to
:ref:\`COMPRESS_ZLIB\<class_ENetConnection_constant_COMPRESS_ZLIB\>\`,
at the expense of using more bandwidth.

:ref:\`CompressionMode\<enum_ENetConnection_CompressionMode\>\`
**COMPRESS_ZLIB** = `3`{.docutils .literal}

[Zlib](https://www.zlib.net/){.reference .external} compression. This
option uses less bandwidth compared to
:ref:\`COMPRESS_FASTLZ\<class_ENetConnection_constant_COMPRESS_FASTLZ\>\`,
at the expense of using more CPU resources.

:ref:\`CompressionMode\<enum_ENetConnection_CompressionMode\>\`
**COMPRESS_ZSTD** = `4`{.docutils .literal}

[Zstandard](https://facebook.github.io/zstd/){.reference .external}
compression. Note that this algorithm is not very efficient on packets
smaller than 4 KB. Therefore, it\'s recommended to use other compression
algorithms in most cases.

------------------------------------------------------------------------

enum **EventType**: :ref:\`🔗\<enum_ENetConnection_EventType\>\`

:ref:\`EventType\<enum_ENetConnection_EventType\>\` **EVENT_ERROR** =
[`-1`{.docutils .literal}](.pre)

An error occurred during
:ref:\`service()\<class_ENetConnection_method_service\>\`. You will
likely need to :ref:\`destroy()\<class_ENetConnection_method_destroy\>\`
the host and recreate it.

:ref:\`EventType\<enum_ENetConnection_EventType\>\` **EVENT_NONE** =
`0`{.docutils .literal}

No event occurred within the specified time limit.

:ref:\`EventType\<enum_ENetConnection_EventType\>\` **EVENT_CONNECT** =
`1`{.docutils .literal}

A connection request initiated by enet_host_connect has completed. The
array will contain the peer which successfully connected.

:ref:\`EventType\<enum_ENetConnection_EventType\>\` **EVENT_DISCONNECT**
= `2`{.docutils .literal}

A peer has disconnected. This event is generated on a successful
completion of a disconnect initiated by
:ref:\`ENetPacketPeer.peer_disconnect()\<class_ENetPacketPeer_method_peer_disconnect\>\`,
if a peer has timed out, or if a connection request initialized by
:ref:\`connect_to_host()\<class_ENetConnection_method_connect_to_host\>\`
has timed out. The array will contain the peer which disconnected. The
data field contains user supplied data describing the disconnection, or
0, if none is available.

:ref:\`EventType\<enum_ENetConnection_EventType\>\` **EVENT_RECEIVE** =
`3`{.docutils .literal}

A packet has been received from a peer. The array will contain the peer
which sent the packet and the channel number upon which the packet was
received. The received packet will be queued to the associated
:ref:\`ENetPacketPeer\<class_ENetPacketPeer\>\`.

------------------------------------------------------------------------

enum **HostStatistic**: :ref:\`🔗\<enum_ENetConnection_HostStatistic\>\`

:ref:\`HostStatistic\<enum_ENetConnection_HostStatistic\>\`
**HOST_TOTAL_SENT_DATA** = `0`{.docutils .literal}

Total data sent.

:ref:\`HostStatistic\<enum_ENetConnection_HostStatistic\>\`
**HOST_TOTAL_SENT_PACKETS** = `1`{.docutils .literal}

Total UDP packets sent.

:ref:\`HostStatistic\<enum_ENetConnection_HostStatistic\>\`
**HOST_TOTAL_RECEIVED_DATA** = `2`{.docutils .literal}

Total data received.

:ref:\`HostStatistic\<enum_ENetConnection_HostStatistic\>\`
**HOST_TOTAL_RECEIVED_PACKETS** = `3`{.docutils .literal}

Total UDP packets received.
:::

------------------------------------------------------------------------

::: {#method-descriptions .classref-descriptions-group .section}
## Method Descriptions

\|void\| **bandwidth_limit**(in_bandwidth: :ref:\`int\<class_int\>\` =
0, out_bandwidth: :ref:\`int\<class_int\>\` = 0)
:ref:\`🔗\<class_ENetConnection_method_bandwidth_limit\>\`

Adjusts the bandwidth limits of a host.

------------------------------------------------------------------------

\|void\| **broadcast**(channel: :ref:\`int\<class_int\>\`, packet:
:ref:\`PackedByteArray\<class_PackedByteArray\>\`, flags:
:ref:\`int\<class_int\>\`)
:ref:\`🔗\<class_ENetConnection_method_broadcast\>\`

Queues a `packet`{.docutils .literal} to be sent to all peers associated
with the host over the specified `channel`{.docutils .literal}. See
:ref:\`ENetPacketPeer\<class_ENetPacketPeer\>\` `FLAG_*`{.docutils
.literal} constants for available packet flags.

------------------------------------------------------------------------

\|void\| **channel_limit**(limit: :ref:\`int\<class_int\>\`)
:ref:\`🔗\<class_ENetConnection_method_channel_limit\>\`

Limits the maximum allowed channels of future incoming connections.

------------------------------------------------------------------------

\|void\| **compress**(mode:
:ref:\`CompressionMode\<enum_ENetConnection_CompressionMode\>\`)
:ref:\`🔗\<class_ENetConnection_method_compress\>\`

Sets the compression method used for network packets. These have
different tradeoffs of compression speed versus bandwidth, you may need
to test which one works best for your use case if you use compression at
all.

**Note:** Most games\' network design involve sending many small packets
frequently (smaller than 4 KB each). If in doubt, it is recommended to
keep the default compression algorithm as it works best on these small
packets.

**Note:** The compression mode must be set to the same value on both the
server and all its clients. Clients will fail to connect if the
compression mode set on the client differs from the one set on the
server.

------------------------------------------------------------------------

:ref:\`ENetPacketPeer\<class_ENetPacketPeer\>\`
**connect_to_host**(address: :ref:\`String\<class_String\>\`, port:
:ref:\`int\<class_int\>\`, channels: :ref:\`int\<class_int\>\` = 0,
data: :ref:\`int\<class_int\>\` = 0)
:ref:\`🔗\<class_ENetConnection_method_connect_to_host\>\`

Initiates a connection to a foreign `address`{.docutils .literal} using
the specified `port`{.docutils .literal} and allocating the requested
`channels`{.docutils .literal}. Optional `data`{.docutils .literal} can
be passed during connection in the form of a 32 bit integer.

**Note:** You must call either
:ref:\`create_host()\<class_ENetConnection_method_create_host\>\` or
:ref:\`create_host_bound()\<class_ENetConnection_method_create_host_bound\>\`
on both ends before calling this method.

------------------------------------------------------------------------

:ref:\`Error\<enum_@GlobalScope_Error\>\` **create_host**(max_peers:
:ref:\`int\<class_int\>\` = 32, max_channels: :ref:\`int\<class_int\>\`
= 0, in_bandwidth: :ref:\`int\<class_int\>\` = 0, out_bandwidth:
:ref:\`int\<class_int\>\` = 0)
:ref:\`🔗\<class_ENetConnection_method_create_host\>\`

Creates an ENetHost that allows up to `max_peers`{.docutils .literal}
connected peers, each allocating up to `max_channels`{.docutils
.literal} channels, optionally limiting bandwidth to
`in_bandwidth`{.docutils .literal} and `out_bandwidth`{.docutils
.literal} (if greater than zero).

This method binds a random available dynamic UDP port on the host
machine at the *unspecified* address. Use
:ref:\`create_host_bound()\<class_ENetConnection_method_create_host_bound\>\`
to specify the address and port.

**Note:** It is necessary to create a host in both client and server in
order to establish a connection.

------------------------------------------------------------------------

:ref:\`Error\<enum_@GlobalScope_Error\>\`
**create_host_bound**(bind_address: :ref:\`String\<class_String\>\`,
bind_port: :ref:\`int\<class_int\>\`, max_peers:
:ref:\`int\<class_int\>\` = 32, max_channels: :ref:\`int\<class_int\>\`
= 0, in_bandwidth: :ref:\`int\<class_int\>\` = 0, out_bandwidth:
:ref:\`int\<class_int\>\` = 0)
:ref:\`🔗\<class_ENetConnection_method_create_host_bound\>\`

Creates an ENetHost bound to the given `bind_address`{.docutils
.literal} and `bind_port`{.docutils .literal} that allows up to
`max_peers`{.docutils .literal} connected peers, each allocating up to
`max_channels`{.docutils .literal} channels, optionally limiting
bandwidth to `in_bandwidth`{.docutils .literal} and
`out_bandwidth`{.docutils .literal} (if greater than zero).

**Note:** It is necessary to create a host in both client and server in
order to establish a connection.

------------------------------------------------------------------------

\|void\| **destroy**()
:ref:\`🔗\<class_ENetConnection_method_destroy\>\`

Destroys the host and all resources associated with it.

------------------------------------------------------------------------

:ref:\`Error\<enum_@GlobalScope_Error\>\`
**dtls_client_setup**(hostname: :ref:\`String\<class_String\>\`,
client_options: :ref:\`TLSOptions\<class_TLSOptions\>\` = null)
:ref:\`🔗\<class_ENetConnection_method_dtls_client_setup\>\`

Configure this ENetHost to use the custom Godot extension allowing DTLS
encryption for ENet clients. Call this before
:ref:\`connect_to_host()\<class_ENetConnection_method_connect_to_host\>\`
to have ENet connect using DTLS validating the server certificate
against `hostname`{.docutils .literal}. You can pass the optional
`client_options`{.docutils .literal} parameter to customize the trusted
certification authorities, or disable the common name verification. See
:ref:\`TLSOptions.client()\<class_TLSOptions_method_client\>\` and
:ref:\`TLSOptions.client_unsafe()\<class_TLSOptions_method_client_unsafe\>\`.

------------------------------------------------------------------------

:ref:\`Error\<enum_@GlobalScope_Error\>\`
**dtls_server_setup**(server_options:
:ref:\`TLSOptions\<class_TLSOptions\>\`)
:ref:\`🔗\<class_ENetConnection_method_dtls_server_setup\>\`

Configure this ENetHost to use the custom Godot extension allowing DTLS
encryption for ENet servers. Call this right after
:ref:\`create_host_bound()\<class_ENetConnection_method_create_host_bound\>\`
to have ENet expect peers to connect using DTLS. See
:ref:\`TLSOptions.server()\<class_TLSOptions_method_server\>\`.

------------------------------------------------------------------------

\|void\| **flush**() :ref:\`🔗\<class_ENetConnection_method_flush\>\`

Sends any queued packets on the host specified to its designated peers.

------------------------------------------------------------------------

:ref:\`int\<class_int\>\` **get_local_port**() \|const\|
:ref:\`🔗\<class_ENetConnection_method_get_local_port\>\`

Returns the local port to which this peer is bound.

------------------------------------------------------------------------

:ref:\`int\<class_int\>\` **get_max_channels**() \|const\|
:ref:\`🔗\<class_ENetConnection_method_get_max_channels\>\`

Returns the maximum number of channels allowed for connected peers.

------------------------------------------------------------------------

:ref:\`Array\<class_Array\>\`\[:ref:\`ENetPacketPeer\<class_ENetPacketPeer\>\`\]
**get_peers**() :ref:\`🔗\<class_ENetConnection_method_get_peers\>\`

Returns the list of peers associated with this host.

**Note:** This list might include some peers that are not fully
connected or are still being disconnected.

------------------------------------------------------------------------

:ref:\`float\<class_float\>\` **pop_statistic**(statistic:
:ref:\`HostStatistic\<enum_ENetConnection_HostStatistic\>\`)
:ref:\`🔗\<class_ENetConnection_method_pop_statistic\>\`

Returns and resets host statistics.

------------------------------------------------------------------------

\|void\| **refuse_new_connections**(refuse: :ref:\`bool\<class_bool\>\`)
:ref:\`🔗\<class_ENetConnection_method_refuse_new_connections\>\`

Configures the DTLS server to automatically drop new connections.

**Note:** This method is only relevant after calling
:ref:\`dtls_server_setup()\<class_ENetConnection_method_dtls_server_setup\>\`.

------------------------------------------------------------------------

:ref:\`Array\<class_Array\>\` **service**(timeout:
:ref:\`int\<class_int\>\` = 0)
:ref:\`🔗\<class_ENetConnection_method_service\>\`

Waits for events on this connection and shuttles packets between the
host and its peers, with the given `timeout`{.docutils .literal} (in
milliseconds). The returned :ref:\`Array\<class_Array\>\` will have 4
elements. An :ref:\`EventType\<enum_ENetConnection_EventType\>\`, the
:ref:\`ENetPacketPeer\<class_ENetPacketPeer\>\` which generated the
event, the event associated data (if any), the event associated channel
(if any). If the generated event is
:ref:\`EVENT_RECEIVE\<class_ENetConnection_constant_EVENT_RECEIVE\>\`,
the received packet will be queued to the associated
:ref:\`ENetPacketPeer\<class_ENetPacketPeer\>\`.

Call this function regularly to handle connections, disconnections, and
to receive new packets.

**Note:** This method must be called on both ends involved in the event
(sending and receiving hosts).

------------------------------------------------------------------------

\|void\| **socket_send**(destination_address:
:ref:\`String\<class_String\>\`, destination_port:
:ref:\`int\<class_int\>\`, packet:
:ref:\`PackedByteArray\<class_PackedByteArray\>\`)
:ref:\`🔗\<class_ENetConnection_method_socket_send\>\`

Sends a `packet`{.docutils .literal} toward a destination from the
address and port currently bound by this ENetConnection instance.

This is useful as it serves to establish entries in NAT routing tables
on all devices between this bound instance and the public facing
internet, allowing a prospective client\'s connection packets to be
routed backward through the NAT device(s) between the public internet
and this host.

This requires forward knowledge of a prospective client\'s address and
communication port as seen by the public internet - after any NAT
devices have handled their connection request. This information can be
obtained by a [STUN](https://en.wikipedia.org/wiki/STUN){.reference
.external} service, and must be handed off to your host by an entity
that is not the prospective client. This will never work for a client
behind a Symmetric NAT due to the nature of the Symmetric NAT routing
algorithm, as their IP and Port cannot be known beforehand.
:::
::::::::
:::::::::
