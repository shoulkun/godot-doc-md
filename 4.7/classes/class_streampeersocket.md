github_url
:   hide

# StreamPeerSocket {#class_StreamPeerSocket}

**Inherits:** [StreamPeer](#class_StreamPeer) **\<** [RefCounted](#class_RefCounted) **\<** [Object](#class_Object)

**Inherited By:** [StreamPeerTCP](#class_StreamPeerTCP), [StreamPeerUDS](#class_StreamPeerUDS)

Abstract base class for interacting with socket streams.

## Description

StreamPeerSocket is an abstract base class that defines common behavior for socket-based streams.

## Methods

------------------------------------------------------------------------

## Enumerations

::: {#enum_StreamPeerSocket_Status}
:::

enum **Status**: [🔗](#enum_StreamPeerSocket_Status)

::: {#class_StreamPeerSocket_constant_STATUS_NONE}
:::

[Status](#enum_StreamPeerSocket_Status) **STATUS_NONE** = `0`

The initial status of the **StreamPeerSocket**. This is also the status after disconnecting.

::: {#class_StreamPeerSocket_constant_STATUS_CONNECTING}
:::

[Status](#enum_StreamPeerSocket_Status) **STATUS_CONNECTING** = `1`

A status representing a **StreamPeerSocket** that is connecting to a host.

::: {#class_StreamPeerSocket_constant_STATUS_CONNECTED}
:::

[Status](#enum_StreamPeerSocket_Status) **STATUS_CONNECTED** = `2`

A status representing a **StreamPeerSocket** that is connected to a host.

::: {#class_StreamPeerSocket_constant_STATUS_ERROR}
:::

[Status](#enum_StreamPeerSocket_Status) **STATUS_ERROR** = `3`

A status representing a **StreamPeerSocket** in error state.

------------------------------------------------------------------------

## Method Descriptions

::: {#class_StreamPeerSocket_method_disconnect_from_host}
:::

void (No return value.) **disconnect_from_host**() [🔗](#class_StreamPeerSocket_method_disconnect_from_host)

Disconnects from host.

------------------------------------------------------------------------

::: {#class_StreamPeerSocket_method_get_status}
:::

[Status](#enum_StreamPeerSocket_Status) **get_status**() const (This method has no side effects. It doesn\'t modify any of the instance\'s member variables.) [🔗](#class_StreamPeerSocket_method_get_status)

Returns the status of the connection.

------------------------------------------------------------------------

::: {#class_StreamPeerSocket_method_poll}
:::

[Error](#enum_@GlobalScope_Error) **poll**() [🔗](#class_StreamPeerSocket_method_poll)

Polls the socket, updating its state. See [get_status()](#class_StreamPeerSocket_method_get_status).
