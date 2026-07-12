::::::: document
  ------------- ------
  github_url:   hide
  ------------- ------

:::::: {#tcpserver .section}
[]{#class-tcpserver}

# TCPServer

**Inherits:** :ref:\`SocketServer\<class_SocketServer\>\` **\<**
:ref:\`RefCounted\<class_RefCounted\>\` **\<**
:ref:\`Object\<class_Object\>\`

A TCP server.

::: {#description .classref-introduction-group .section}
## Description

A TCP server. Listens to connections on a port and returns a
:ref:\`StreamPeerTCP\<class_StreamPeerTCP\>\` when it gets an incoming
connection.

**Note:** When exporting to Android, make sure to enable the
`INTERNET`{.docutils .literal} permission in the Android export preset
before exporting the project or using one-click deploy. Otherwise,
network communication of any kind will be blocked by Android.
:::

::: {#methods .classref-reftable-group .section}
## Methods

  ----------------------------------------------- -------------------------------------------------------------------------------------------------------------------------------------------
  :ref:\`int\<class_int\>\`                       :ref:\`get_local_port\<class_TCPServer_method_get_local_port\>\`() \|const\|
  :ref:\`Error\<enum_@GlobalScope_Error\>\`      :ref:\`listen\<class_TCPServer_method_listen\>\`(port: :ref:\`int\<class_int\>\`, bind_address: :ref:\`String\<class_String\>\` = \"\*\")
  :ref:\`StreamPeerTCP\<class_StreamPeerTCP\>\`   :ref:\`take_connection\<class_TCPServer_method_take_connection\>\`()
  ----------------------------------------------- -------------------------------------------------------------------------------------------------------------------------------------------
:::

------------------------------------------------------------------------

::: {#method-descriptions .classref-descriptions-group .section}
## Method Descriptions

:ref:\`int\<class_int\>\` **get_local_port**() \|const\|
:ref:\`🔗\<class_TCPServer_method_get_local_port\>\`

Returns the local port this server is listening to.

------------------------------------------------------------------------

:ref:\`Error\<enum_@GlobalScope_Error\>\` **listen**(port:
:ref:\`int\<class_int\>\`, bind_address: :ref:\`String\<class_String\>\`
= \"\*\") :ref:\`🔗\<class_TCPServer_method_listen\>\`

Listen on the `port`{.docutils .literal} binding to
`bind_address`{.docutils .literal}.

If `bind_address`{.docutils .literal} is set as `"*"`{.docutils
.literal} (default), the server will listen on all available addresses
(both IPv4 and IPv6).

If `bind_address`{.docutils .literal} is set as `"0.0.0.0"`{.docutils
.literal} (for IPv4) or [`"::"`{.docutils .literal}](.pre) (for IPv6),
the server will listen on all available addresses matching that IP type.

If `bind_address`{.docutils .literal} is set to any valid address (e.g.
`"192.168.1.101"`{.docutils .literal}, [`"::1"`{.docutils
.literal}](.pre), etc.), the server will only listen on the interface
with that address (or fail if no interface with the given address
exists).

------------------------------------------------------------------------

:ref:\`StreamPeerTCP\<class_StreamPeerTCP\>\` **take_connection**()
:ref:\`🔗\<class_TCPServer_method_take_connection\>\`

If a connection is available, returns a StreamPeerTCP with the
connection.
:::
::::::
:::::::
