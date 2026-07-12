:::::::: document
  ------------- ------
  github_url:   hide
  ------------- ------

::::::: {#streampeersocket .section}
[]{#class-streampeersocket}

# StreamPeerSocket

**Inherits:** :ref:\`StreamPeer\<class_StreamPeer\>\` **\<**
:ref:\`RefCounted\<class_RefCounted\>\` **\<**
:ref:\`Object\<class_Object\>\`

**Inherited By:** :ref:\`StreamPeerTCP\<class_StreamPeerTCP\>\`,
:ref:\`StreamPeerUDS\<class_StreamPeerUDS\>\`

Abstract base class for interacting with socket streams.

::: {#description .classref-introduction-group .section}
## Description

StreamPeerSocket is an abstract base class that defines common behavior
for socket-based streams.
:::

::: {#methods .classref-reftable-group .section}
## Methods

  ------------------------------------------------- ---------------------------------------------------------------------------------------
  \|void\|                                          :ref:\`disconnect_from_host\<class_StreamPeerSocket_method_disconnect_from_host\>\`()
  :ref:\`Status\<enum_StreamPeerSocket_Status\>\`   :ref:\`get_status\<class_StreamPeerSocket_method_get_status\>\`() \|const\|
  :ref:\`Error\<enum_@GlobalScope_Error\>\`        :ref:\`poll\<class_StreamPeerSocket_method_poll\>\`()
  ------------------------------------------------- ---------------------------------------------------------------------------------------
:::

------------------------------------------------------------------------

::: {#enumerations .classref-descriptions-group .section}
## Enumerations

enum **Status**: :ref:\`🔗\<enum_StreamPeerSocket_Status\>\`

:ref:\`Status\<enum_StreamPeerSocket_Status\>\` **STATUS_NONE** =
`0`{.docutils .literal}

The initial status of the **StreamPeerSocket**. This is also the status
after disconnecting.

:ref:\`Status\<enum_StreamPeerSocket_Status\>\` **STATUS_CONNECTING** =
`1`{.docutils .literal}

A status representing a **StreamPeerSocket** that is connecting to a
host.

:ref:\`Status\<enum_StreamPeerSocket_Status\>\` **STATUS_CONNECTED** =
`2`{.docutils .literal}

A status representing a **StreamPeerSocket** that is connected to a
host.

:ref:\`Status\<enum_StreamPeerSocket_Status\>\` **STATUS_ERROR** =
`3`{.docutils .literal}

A status representing a **StreamPeerSocket** in error state.
:::

------------------------------------------------------------------------

::: {#method-descriptions .classref-descriptions-group .section}
## Method Descriptions

\|void\| **disconnect_from_host**()
:ref:\`🔗\<class_StreamPeerSocket_method_disconnect_from_host\>\`

Disconnects from host.

------------------------------------------------------------------------

:ref:\`Status\<enum_StreamPeerSocket_Status\>\` **get_status**()
\|const\| :ref:\`🔗\<class_StreamPeerSocket_method_get_status\>\`

Returns the status of the connection.

------------------------------------------------------------------------

:ref:\`Error\<enum_@GlobalScope_Error\>\` **poll**()
:ref:\`🔗\<class_StreamPeerSocket_method_poll\>\`

Polls the socket, updating its state. See
:ref:\`get_status()\<class_StreamPeerSocket_method_get_status\>\`.
:::
:::::::
::::::::
