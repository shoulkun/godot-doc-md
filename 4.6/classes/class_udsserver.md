::::::: document
  ------------- ------
  github_url:   hide
  ------------- ------

:::::: {#udsserver .section}
[]{#class-udsserver}

# UDSServer

**Inherits:** :ref:\`SocketServer\<class_SocketServer\>\` **\<**
:ref:\`RefCounted\<class_RefCounted\>\` **\<**
:ref:\`Object\<class_Object\>\`

A Unix Domain Socket (UDS) server.

::: {#description .classref-introduction-group .section}
## Description

A Unix Domain Socket (UDS) server. Listens to connections on a socket
path and returns a :ref:\`StreamPeerUDS\<class_StreamPeerUDS\>\` when it
gets an incoming connection. Unix Domain Sockets provide inter-process
communication on the same machine using the filesystem namespace.

**Note:** Unix Domain Sockets are only available on Unix-like systems
(Linux, macOS, etc.) and are not supported on Windows.
:::

::: {#methods .classref-reftable-group .section}
## Methods

  ----------------------------------------------- -----------------------------------------------------------------------------------------
  :ref:\`Error\<enum_@GlobalScope_Error\>\`      :ref:\`listen\<class_UDSServer_method_listen\>\`(path: :ref:\`String\<class_String\>\`)
  :ref:\`StreamPeerUDS\<class_StreamPeerUDS\>\`   :ref:\`take_connection\<class_UDSServer_method_take_connection\>\`()
  ----------------------------------------------- -----------------------------------------------------------------------------------------
:::

------------------------------------------------------------------------

::: {#method-descriptions .classref-descriptions-group .section}
## Method Descriptions

:ref:\`Error\<enum_@GlobalScope_Error\>\` **listen**(path:
:ref:\`String\<class_String\>\`)
:ref:\`🔗\<class_UDSServer_method_listen\>\`

Listens on the socket at `path`{.docutils .literal}. The socket file
will be created at the specified path.

**Note:** The socket file must not already exist at the specified path.
You may need to remove any existing socket file before calling this
method.

------------------------------------------------------------------------

:ref:\`StreamPeerUDS\<class_StreamPeerUDS\>\` **take_connection**()
:ref:\`🔗\<class_UDSServer_method_take_connection\>\`

If a connection is available, returns a StreamPeerUDS with the
connection.
:::
::::::
:::::::
