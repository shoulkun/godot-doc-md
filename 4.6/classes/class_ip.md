::::::::: document
  ------------- ------
  github_url:   hide
  ------------- ------

:::::::: {#ip .section}
[]{#class-ip}

# IP

**Inherits:** :ref:\`Object\<class_Object\>\`

Internet protocol (IP) support functions such as DNS resolution.

::: {#description .classref-introduction-group .section}
## Description

IP contains support functions for the Internet Protocol (IP). TCP/IP
support is in different classes (see
:ref:\`StreamPeerTCP\<class_StreamPeerTCP\>\` and
:ref:\`TCPServer\<class_TCPServer\>\`). IP provides DNS hostname
resolution support, both blocking and threaded.
:::

::: {#methods .classref-reftable-group .section}
## Methods

  -------------------------------------------------------------------------- ------------------------------------------------------------------------------------------------------------------------------------------------------------------------
  \|void\|                                                                   :ref:\`clear_cache\<class_IP_method_clear_cache\>\`(hostname: :ref:\`String\<class_String\>\` = \"\")
  \|void\|                                                                   :ref:\`erase_resolve_item\<class_IP_method_erase_resolve_item\>\`(id: :ref:\`int\<class_int\>\`)
  :ref:\`PackedStringArray\<class_PackedStringArray\>\`                      :ref:\`get_local_addresses\<class_IP_method_get_local_addresses\>\`() \|const\|
  :ref:\`Array\<class_Array\>\`\[:ref:\`Dictionary\<class_Dictionary\>\`\]   :ref:\`get_local_interfaces\<class_IP_method_get_local_interfaces\>\`() \|const\|
  :ref:\`String\<class_String\>\`                                            :ref:\`get_resolve_item_address\<class_IP_method_get_resolve_item_address\>\`(id: :ref:\`int\<class_int\>\`) \|const\|
  :ref:\`Array\<class_Array\>\`                                              :ref:\`get_resolve_item_addresses\<class_IP_method_get_resolve_item_addresses\>\`(id: :ref:\`int\<class_int\>\`) \|const\|
  :ref:\`ResolverStatus\<enum_IP_ResolverStatus\>\`                          :ref:\`get_resolve_item_status\<class_IP_method_get_resolve_item_status\>\`(id: :ref:\`int\<class_int\>\`) \|const\|
  :ref:\`String\<class_String\>\`                                            :ref:\`resolve_hostname\<class_IP_method_resolve_hostname\>\`(host: :ref:\`String\<class_String\>\`, ip_type: :ref:\`Type\<enum_IP_Type\>\` = 3)
  :ref:\`PackedStringArray\<class_PackedStringArray\>\`                      :ref:\`resolve_hostname_addresses\<class_IP_method_resolve_hostname_addresses\>\`(host: :ref:\`String\<class_String\>\`, ip_type: :ref:\`Type\<enum_IP_Type\>\` = 3)
  :ref:\`int\<class_int\>\`                                                  :ref:\`resolve_hostname_queue_item\<class_IP_method_resolve_hostname_queue_item\>\`(host: :ref:\`String\<class_String\>\`, ip_type: :ref:\`Type\<enum_IP_Type\>\` = 3)
  -------------------------------------------------------------------------- ------------------------------------------------------------------------------------------------------------------------------------------------------------------------
:::

------------------------------------------------------------------------

::: {#enumerations .classref-descriptions-group .section}
## Enumerations

enum **ResolverStatus**: :ref:\`🔗\<enum_IP_ResolverStatus\>\`

:ref:\`ResolverStatus\<enum_IP_ResolverStatus\>\`
**RESOLVER_STATUS_NONE** = `0`{.docutils .literal}

DNS hostname resolver status: No status.

:ref:\`ResolverStatus\<enum_IP_ResolverStatus\>\`
**RESOLVER_STATUS_WAITING** = `1`{.docutils .literal}

DNS hostname resolver status: Waiting.

:ref:\`ResolverStatus\<enum_IP_ResolverStatus\>\`
**RESOLVER_STATUS_DONE** = `2`{.docutils .literal}

DNS hostname resolver status: Done.

:ref:\`ResolverStatus\<enum_IP_ResolverStatus\>\`
**RESOLVER_STATUS_ERROR** = `3`{.docutils .literal}

DNS hostname resolver status: Error.

------------------------------------------------------------------------

enum **Type**: :ref:\`🔗\<enum_IP_Type\>\`

:ref:\`Type\<enum_IP_Type\>\` **TYPE_NONE** = `0`{.docutils .literal}

Address type: None.

:ref:\`Type\<enum_IP_Type\>\` **TYPE_IPV4** = `1`{.docutils .literal}

Address type: Internet protocol version 4 (IPv4).

:ref:\`Type\<enum_IP_Type\>\` **TYPE_IPV6** = `2`{.docutils .literal}

Address type: Internet protocol version 6 (IPv6).

:ref:\`Type\<enum_IP_Type\>\` **TYPE_ANY** = `3`{.docutils .literal}

Address type: Any.
:::

------------------------------------------------------------------------

::: {#constants .classref-descriptions-group .section}
## Constants

**RESOLVER_MAX_QUERIES** = `256`{.docutils .literal}
:ref:\`🔗\<class_IP_constant_RESOLVER_MAX_QUERIES\>\`

Maximum number of concurrent DNS resolver queries allowed,
:ref:\`RESOLVER_INVALID_ID\<class_IP_constant_RESOLVER_INVALID_ID\>\` is
returned if exceeded.

**RESOLVER_INVALID_ID** = [`-1`{.docutils .literal}](.pre)
:ref:\`🔗\<class_IP_constant_RESOLVER_INVALID_ID\>\`

Invalid ID constant. Returned if
:ref:\`RESOLVER_MAX_QUERIES\<class_IP_constant_RESOLVER_MAX_QUERIES\>\`
is exceeded.
:::

------------------------------------------------------------------------

::: {#method-descriptions .classref-descriptions-group .section}
## Method Descriptions

\|void\| **clear_cache**(hostname: :ref:\`String\<class_String\>\` =
\"\") :ref:\`🔗\<class_IP_method_clear_cache\>\`

Removes all of a `hostname`{.docutils .literal}\'s cached references. If
no `hostname`{.docutils .literal} is given, all cached IP addresses are
removed.

------------------------------------------------------------------------

\|void\| **erase_resolve_item**(id: :ref:\`int\<class_int\>\`)
:ref:\`🔗\<class_IP_method_erase_resolve_item\>\`

Removes a given item `id`{.docutils .literal} from the queue. This
should be used to free a queue after it has completed to enable more
queries to happen.

------------------------------------------------------------------------

:ref:\`PackedStringArray\<class_PackedStringArray\>\`
**get_local_addresses**() \|const\|
:ref:\`🔗\<class_IP_method_get_local_addresses\>\`

Returns all the user\'s current IPv4 and IPv6 addresses as an array.

------------------------------------------------------------------------

:ref:\`Array\<class_Array\>\`\[:ref:\`Dictionary\<class_Dictionary\>\`\]
**get_local_interfaces**() \|const\|
:ref:\`🔗\<class_IP_method_get_local_interfaces\>\`

Returns all network adapters as an array.

Each adapter is a dictionary of the form:

``` literal-block

{
    "index": "1", # Interface index.
    "name": "eth0", # Interface name.
    "friendly": "Ethernet One", # A friendly name (might be empty).
    "addresses": ["192.168.1.101"], # An array of IP addresses associated to this interface.
}
```

------------------------------------------------------------------------

:ref:\`String\<class_String\>\` **get_resolve_item_address**(id:
:ref:\`int\<class_int\>\`) \|const\|
:ref:\`🔗\<class_IP_method_get_resolve_item_address\>\`

Returns a queued hostname\'s IP address, given its queue `id`{.docutils
.literal}. Returns an empty string on error or if resolution hasn\'t
happened yet (see
:ref:\`get_resolve_item_status()\<class_IP_method_get_resolve_item_status\>\`).

------------------------------------------------------------------------

:ref:\`Array\<class_Array\>\` **get_resolve_item_addresses**(id:
:ref:\`int\<class_int\>\`) \|const\|
:ref:\`🔗\<class_IP_method_get_resolve_item_addresses\>\`

Returns resolved addresses, or an empty array if an error happened or
resolution didn\'t happen yet (see
:ref:\`get_resolve_item_status()\<class_IP_method_get_resolve_item_status\>\`).

------------------------------------------------------------------------

:ref:\`ResolverStatus\<enum_IP_ResolverStatus\>\`
**get_resolve_item_status**(id: :ref:\`int\<class_int\>\`) \|const\|
:ref:\`🔗\<class_IP_method_get_resolve_item_status\>\`

Returns a queued hostname\'s status as a
:ref:\`ResolverStatus\<enum_IP_ResolverStatus\>\` constant, given its
queue `id`{.docutils .literal}.

------------------------------------------------------------------------

:ref:\`String\<class_String\>\` **resolve_hostname**(host:
:ref:\`String\<class_String\>\`, ip_type: :ref:\`Type\<enum_IP_Type\>\`
= 3) :ref:\`🔗\<class_IP_method_resolve_hostname\>\`

Returns a given hostname\'s IPv4 or IPv6 address when resolved
(blocking-type method). The address type returned depends on the
:ref:\`Type\<enum_IP_Type\>\` constant given as `ip_type`{.docutils
.literal}.

------------------------------------------------------------------------

:ref:\`PackedStringArray\<class_PackedStringArray\>\`
**resolve_hostname_addresses**(host: :ref:\`String\<class_String\>\`,
ip_type: :ref:\`Type\<enum_IP_Type\>\` = 3)
:ref:\`🔗\<class_IP_method_resolve_hostname_addresses\>\`

Resolves a given hostname in a blocking way. Addresses are returned as
an :ref:\`Array\<class_Array\>\` of IPv4 or IPv6 addresses depending on
`ip_type`{.docutils .literal}.

------------------------------------------------------------------------

:ref:\`int\<class_int\>\` **resolve_hostname_queue_item**(host:
:ref:\`String\<class_String\>\`, ip_type: :ref:\`Type\<enum_IP_Type\>\`
= 3) :ref:\`🔗\<class_IP_method_resolve_hostname_queue_item\>\`

Creates a queue item to resolve a hostname to an IPv4 or IPv6 address
depending on the :ref:\`Type\<enum_IP_Type\>\` constant given as
`ip_type`{.docutils .literal}. Returns the queue ID if successful, or
:ref:\`RESOLVER_INVALID_ID\<class_IP_constant_RESOLVER_INVALID_ID\>\` on
error.
:::
::::::::
:::::::::
