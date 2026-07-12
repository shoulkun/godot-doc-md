::::::: document
  ------------- ------
  github_url:   hide
  ------------- ------

:::::: {#socketserver .section}
[]{#class-socketserver}

# SocketServer

**Inherits:** :ref:\`RefCounted\<class_RefCounted\>\` **\<**
:ref:\`Object\<class_Object\>\`

**Inherited By:** :ref:\`TCPServer\<class_TCPServer\>\`,
:ref:\`UDSServer\<class_UDSServer\>\`

An abstract class for servers based on sockets.

::: {#description .classref-introduction-group .section}
## Description

A socket server.
:::

::: {#methods .classref-reftable-group .section}
## Methods

  ----------------------------------------------------- ---------------------------------------------------------------------------------------------------
  :ref:\`bool\<class_bool\>\`                           :ref:\`is_connection_available\<class_SocketServer_method_is_connection_available\>\`() \|const\|
  :ref:\`bool\<class_bool\>\`                           :ref:\`is_listening\<class_SocketServer_method_is_listening\>\`() \|const\|
  \|void\|                                              :ref:\`stop\<class_SocketServer_method_stop\>\`()
  :ref:\`StreamPeerSocket\<class_StreamPeerSocket\>\`   :ref:\`take_socket_connection\<class_SocketServer_method_take_socket_connection\>\`()
  ----------------------------------------------------- ---------------------------------------------------------------------------------------------------
:::

------------------------------------------------------------------------

::: {#method-descriptions .classref-descriptions-group .section}
## Method Descriptions

:ref:\`bool\<class_bool\>\` **is_connection_available**() \|const\|
:ref:\`🔗\<class_SocketServer_method_is_connection_available\>\`

Returns `true`{.docutils .literal} if a connection is available for
taking.

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **is_listening**() \|const\|
:ref:\`🔗\<class_SocketServer_method_is_listening\>\`

Returns `true`{.docutils .literal} if the server is currently listening
for connections.

------------------------------------------------------------------------

\|void\| **stop**() :ref:\`🔗\<class_SocketServer_method_stop\>\`

Stops listening.

------------------------------------------------------------------------

:ref:\`StreamPeerSocket\<class_StreamPeerSocket\>\`
**take_socket_connection**()
:ref:\`🔗\<class_SocketServer_method_take_socket_connection\>\`

If a connection is available, returns a StreamPeerSocket with the
connection.
:::
::::::
:::::::
