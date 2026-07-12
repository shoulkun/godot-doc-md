github_url
:   hide

# StreamPeerTLS {#class_StreamPeerTLS}

**Inherits:** [StreamPeer](#class_StreamPeer) **\<** [RefCounted](#class_RefCounted) **\<** [Object](#class_Object)

A stream peer that handles TLS connections.

## Description

A stream peer that handles TLS connections. This object can be used to connect to a TLS server or accept a single TLS client connection.

\*\*Note:\*\* When exporting to Android, make sure to enable the `INTERNET` permission in the Android export preset before exporting the project or using one-click deploy. Otherwise, network communication of any kind will be blocked by Android.

## Tutorials

- [TLS certificates](tutorials/networking/ssl_certificates.md)

## Methods

------------------------------------------------------------------------

## Enumerations

::: {#enum_StreamPeerTLS_Status}
:::

enum **Status**: [🔗](#enum_StreamPeerTLS_Status)

::: {#class_StreamPeerTLS_constant_STATUS_DISCONNECTED}
:::

[Status](#enum_StreamPeerTLS_Status) **STATUS_DISCONNECTED** = `0`

A status representing a **StreamPeerTLS** that is disconnected.

::: {#class_StreamPeerTLS_constant_STATUS_HANDSHAKING}
:::

[Status](#enum_StreamPeerTLS_Status) **STATUS_HANDSHAKING** = `1`

A status representing a **StreamPeerTLS** during handshaking.

::: {#class_StreamPeerTLS_constant_STATUS_CONNECTED}
:::

[Status](#enum_StreamPeerTLS_Status) **STATUS_CONNECTED** = `2`

A status representing a **StreamPeerTLS** that is connected to a host.

::: {#class_StreamPeerTLS_constant_STATUS_ERROR}
:::

[Status](#enum_StreamPeerTLS_Status) **STATUS_ERROR** = `3`

A status representing a **StreamPeerTLS** in error state.

::: {#class_StreamPeerTLS_constant_STATUS_ERROR_HOSTNAME_MISMATCH}
:::

[Status](#enum_StreamPeerTLS_Status) **STATUS_ERROR_HOSTNAME_MISMATCH** = `4`

An error status that shows a mismatch in the TLS certificate domain presented by the host and the domain requested for validation.

------------------------------------------------------------------------

## Method Descriptions

::: {#class_StreamPeerTLS_method_accept_stream}
:::

[Error](#enum_@GlobalScope_Error) **accept_stream**(stream: [StreamPeer](#class_StreamPeer), server_options: [TLSOptions](#class_TLSOptions)) [🔗](#class_StreamPeerTLS_method_accept_stream)

Accepts a peer connection as a server using the given `server_options`. See [TLSOptions.server()](#class_TLSOptions_method_server).

------------------------------------------------------------------------

::: {#class_StreamPeerTLS_method_connect_to_stream}
:::

[Error](#enum_@GlobalScope_Error) **connect_to_stream**(stream: [StreamPeer](#class_StreamPeer), common_name: [String](#class_String), client_options: [TLSOptions](#class_TLSOptions) = null) [🔗](#class_StreamPeerTLS_method_connect_to_stream)

Connects to a peer using an underlying [StreamPeer](#class_StreamPeer) `stream` and verifying the remote certificate is correctly signed for the given `common_name`. You can pass the optional `client_options` parameter to customize the trusted certification authorities, or disable the common name verification. See [TLSOptions.client()](#class_TLSOptions_method_client) and [TLSOptions.client_unsafe()](#class_TLSOptions_method_client_unsafe).

------------------------------------------------------------------------

::: {#class_StreamPeerTLS_method_disconnect_from_stream}
:::

void (No return value.) **disconnect_from_stream**() [🔗](#class_StreamPeerTLS_method_disconnect_from_stream)

Disconnects from host.

------------------------------------------------------------------------

::: {#class_StreamPeerTLS_method_get_status}
:::

[Status](#enum_StreamPeerTLS_Status) **get_status**() const (This method has no side effects. It doesn\'t modify any of the instance\'s member variables.) [🔗](#class_StreamPeerTLS_method_get_status)

Returns the status of the connection.

------------------------------------------------------------------------

::: {#class_StreamPeerTLS_method_get_stream}
:::

[StreamPeer](#class_StreamPeer) **get_stream**() const (This method has no side effects. It doesn\'t modify any of the instance\'s member variables.) [🔗](#class_StreamPeerTLS_method_get_stream)

Returns the underlying [StreamPeer](#class_StreamPeer) connection, used in [accept_stream()](#class_StreamPeerTLS_method_accept_stream) or [connect_to_stream()](#class_StreamPeerTLS_method_connect_to_stream).

------------------------------------------------------------------------

::: {#class_StreamPeerTLS_method_poll}
:::

void (No return value.) **poll**() [🔗](#class_StreamPeerTLS_method_poll)

Poll the connection to check for incoming bytes. Call this right before [StreamPeer.get_available_bytes()](#class_StreamPeer_method_get_available_bytes) for it to work properly.
