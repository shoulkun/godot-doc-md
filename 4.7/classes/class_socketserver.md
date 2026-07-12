github_url
:   hide

# SocketServer {#class_SocketServer}

**Inherits:** [RefCounted](#class_RefCounted) **\<** [Object](#class_Object)

**Inherited By:** [TCPServer](#class_TCPServer), [UDSServer](#class_UDSServer)

An abstract class for servers based on sockets.

## Description

A socket server.

## Methods

------------------------------------------------------------------------

## Method Descriptions

::: {#class_SocketServer_method_is_connection_available}
:::

[bool](#class_bool) **is_connection_available**() const (This method has no side effects. It doesn\'t modify any of the instance\'s member variables.) [🔗](#class_SocketServer_method_is_connection_available)

Returns `true` if a connection is available for taking.

------------------------------------------------------------------------

::: {#class_SocketServer_method_is_listening}
:::

[bool](#class_bool) **is_listening**() const (This method has no side effects. It doesn\'t modify any of the instance\'s member variables.) [🔗](#class_SocketServer_method_is_listening)

Returns `true` if the server is currently listening for connections.

------------------------------------------------------------------------

::: {#class_SocketServer_method_stop}
:::

void (No return value.) **stop**() [🔗](#class_SocketServer_method_stop)

Stops listening.

------------------------------------------------------------------------

::: {#class_SocketServer_method_take_socket_connection}
:::

[StreamPeerSocket](#class_StreamPeerSocket) **take_socket_connection**() [🔗](#class_SocketServer_method_take_socket_connection)

If a connection is available, returns a StreamPeerSocket with the connection.
