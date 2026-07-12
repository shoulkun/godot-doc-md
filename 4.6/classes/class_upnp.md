:::::::::: document
  ------------- ------
  github_url:   hide
  ------------- ------

::::::::: {#upnp .section}
[]{#class-upnp}

# UPNP

**Inherits:** :ref:\`RefCounted\<class_RefCounted\>\` **\<**
:ref:\`Object\<class_Object\>\`

Universal Plug and Play (UPnP) functions for network device discovery,
querying and port forwarding.

::: {#description .classref-introduction-group .section}
## Description

This class can be used to discover compatible
:ref:\`UPNPDevice\<class_UPNPDevice\>\`s on the local network and
execute commands on them, like managing port mappings (for port
forwarding/NAT traversal) and querying the local and remote network IP
address. Note that methods on this class are synchronous and block the
calling thread.

To forward a specific port (here `7777`{.docutils .literal}, note both
:ref:\`discover()\<class_UPNP_method_discover\>\` and
:ref:\`add_port_mapping()\<class_UPNP_method_add_port_mapping\>\` can
return errors that should be checked):

``` literal-block

var upnp = UPNP.new()
upnp.discover()
upnp.add_port_mapping(7777)
```

To close a specific port (e.g. after you have finished using it):

``` literal-block

upnp.delete_port_mapping(port)
```

**Note:** UPnP discovery blocks the current thread. To perform discovery
without blocking the main thread, use :ref:\`Thread\<class_Thread\>\`s
like this:

``` literal-block

# Emitted when UPnP port mapping setup is completed (regardless of success or failure).
signal upnp_completed(error)

# Replace this with your own server port number between 1024 and 65535.
const SERVER_PORT = 3928
var thread = null

func _upnp_setup(server_port):
    # UPNP queries take some time.
    var upnp = UPNP.new()
    var err = upnp.discover()

    if err != OK:
        push_error(str(err))
        upnp_completed.emit(err)
        return

    if upnp.get_gateway() and upnp.get_gateway().is_valid_gateway():
        upnp.add_port_mapping(server_port, server_port, ProjectSettings.get_setting("application/config/name"), "UDP")
        upnp.add_port_mapping(server_port, server_port, ProjectSettings.get_setting("application/config/name"), "TCP")
        upnp_completed.emit(OK)

func _ready():
    thread = Thread.new()
    thread.start(_upnp_setup.bind(SERVER_PORT))

func _exit_tree():
    # Wait for thread finish here to handle game exit while the thread is running.
    thread.wait_to_finish()
```

**Terminology:** In the context of UPnP networking, \"gateway\" (or
\"internet gateway device\", short IGD) refers to network devices that
allow computers in the local network to access the internet (\"wide area
network\", WAN). These gateways are often also called \"routers\".

**Pitfalls:**

- As explained above, these calls are blocking and shouldn\'t be run on
  the main thread, especially as they can block for multiple seconds at
  a time. Use threading!
- Networking is physical and messy. Packets get lost in transit or get
  filtered, addresses, free ports and assigned mappings change, and
  devices may leave or join the network at any time. Be mindful of this,
  be diligent when checking and handling errors, and handle these
  gracefully if you can: add clear error UI, timeouts and re-try
  handling.
- Port mappings may change (and be removed) at any time, and the
  remote/external IP address of the gateway can change likewise. You
  should consider re-querying the external IP and try to update/refresh
  the port mapping periodically (for example, every 5 minutes and on
  networking failures).
- Not all devices support UPnP, and some users disable UPnP support. You
  need to handle this (e.g. documenting and requiring the user to
  manually forward ports, or adding alternative methods of NAT
  traversal, like a relay/mirror server, or NAT hole punching,
  STUN/TURN, etc.).
- Consider what happens on mapping conflicts. Maybe multiple users on
  the same network would like to play your game at the same time, or
  maybe another application uses the same port. Make the port
  configurable, and optimally choose a port automatically (re-trying
  with a different port on failure).

**Further reading:** If you want to know more about UPnP (and the
Internet Gateway Device (IGD) and Port Control Protocol (PCP)
specifically),
[Wikipedia](https://en.wikipedia.org/wiki/Universal_Plug_and_Play){.reference
.external} is a good first stop, the specification can be found at the
[Open Connectivity
Foundation](https://openconnectivity.org/developer/specifications/upnp-resources/upnp/){.reference
.external} and Godot\'s implementation is based on the [MiniUPnP
client](https://github.com/miniupnp/miniupnp){.reference .external}.
:::

::: {#properties .classref-reftable-group .section}
## Properties

  --------------------------------- ----------------------------------------------------------------------------- -----------------------------
  :ref:\`bool\<class_bool\>\`       :ref:\`discover_ipv6\<class_UPNP_property_discover_ipv6\>\`                   `false`{.docutils .literal}
  :ref:\`int\<class_int\>\`         :ref:\`discover_local_port\<class_UPNP_property_discover_local_port\>\`       `0`{.docutils .literal}
  :ref:\`String\<class_String\>\`   :ref:\`discover_multicast_if\<class_UPNP_property_discover_multicast_if\>\`   `""`{.docutils .literal}
  --------------------------------- ----------------------------------------------------------------------------- -----------------------------
:::

::: {#methods .classref-reftable-group .section}
## Methods

  ----------------------------------------- ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------
  \|void\|                                  :ref:\`add_device\<class_UPNP_method_add_device\>\`(device: :ref:\`UPNPDevice\<class_UPNPDevice\>\`)
  :ref:\`int\<class_int\>\`                 :ref:\`add_port_mapping\<class_UPNP_method_add_port_mapping\>\`(port: :ref:\`int\<class_int\>\`, port_internal: :ref:\`int\<class_int\>\` = 0, desc: :ref:\`String\<class_String\>\` = \"\", proto: :ref:\`String\<class_String\>\` = \"UDP\", duration: :ref:\`int\<class_int\>\` = 0) \|const\|
  \|void\|                                  :ref:\`clear_devices\<class_UPNP_method_clear_devices\>\`()
  :ref:\`int\<class_int\>\`                 :ref:\`delete_port_mapping\<class_UPNP_method_delete_port_mapping\>\`(port: :ref:\`int\<class_int\>\`, proto: :ref:\`String\<class_String\>\` = \"UDP\") \|const\|
  :ref:\`int\<class_int\>\`                 :ref:\`discover\<class_UPNP_method_discover\>\`(timeout: :ref:\`int\<class_int\>\` = 2000, ttl: :ref:\`int\<class_int\>\` = 2, device_filter: :ref:\`String\<class_String\>\` = \"InternetGatewayDevice\")
  :ref:\`UPNPDevice\<class_UPNPDevice\>\`   :ref:\`get_device\<class_UPNP_method_get_device\>\`(index: :ref:\`int\<class_int\>\`) \|const\|
  :ref:\`int\<class_int\>\`                 :ref:\`get_device_count\<class_UPNP_method_get_device_count\>\`() \|const\|
  :ref:\`UPNPDevice\<class_UPNPDevice\>\`   :ref:\`get_gateway\<class_UPNP_method_get_gateway\>\`() \|const\|
  :ref:\`String\<class_String\>\`           :ref:\`query_external_address\<class_UPNP_method_query_external_address\>\`() \|const\|
  \|void\|                                  :ref:\`remove_device\<class_UPNP_method_remove_device\>\`(index: :ref:\`int\<class_int\>\`)
  \|void\|                                  :ref:\`set_device\<class_UPNP_method_set_device\>\`(index: :ref:\`int\<class_int\>\`, device: :ref:\`UPNPDevice\<class_UPNPDevice\>\`)
  ----------------------------------------- ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------
:::

------------------------------------------------------------------------

::: {#enumerations .classref-descriptions-group .section}
## Enumerations

enum **UPNPResult**: :ref:\`🔗\<enum_UPNP_UPNPResult\>\`

:ref:\`UPNPResult\<enum_UPNP_UPNPResult\>\` **UPNP_RESULT_SUCCESS** =
`0`{.docutils .literal}

UPNP command or discovery was successful.

:ref:\`UPNPResult\<enum_UPNP_UPNPResult\>\`
**UPNP_RESULT_NOT_AUTHORIZED** = `1`{.docutils .literal}

Not authorized to use the command on the
:ref:\`UPNPDevice\<class_UPNPDevice\>\`. May be returned when the user
disabled UPNP on their router.

:ref:\`UPNPResult\<enum_UPNP_UPNPResult\>\`
**UPNP_RESULT_PORT_MAPPING_NOT_FOUND** = `2`{.docutils .literal}

No port mapping was found for the given port, protocol combination on
the given :ref:\`UPNPDevice\<class_UPNPDevice\>\`.

:ref:\`UPNPResult\<enum_UPNP_UPNPResult\>\`
**UPNP_RESULT_INCONSISTENT_PARAMETERS** = `3`{.docutils .literal}

Inconsistent parameters.

:ref:\`UPNPResult\<enum_UPNP_UPNPResult\>\`
**UPNP_RESULT_NO_SUCH_ENTRY_IN_ARRAY** = `4`{.docutils .literal}

No such entry in array. May be returned if a given port, protocol
combination is not found on a :ref:\`UPNPDevice\<class_UPNPDevice\>\`.

:ref:\`UPNPResult\<enum_UPNP_UPNPResult\>\`
**UPNP_RESULT_ACTION_FAILED** = `5`{.docutils .literal}

The action failed.

:ref:\`UPNPResult\<enum_UPNP_UPNPResult\>\`
**UPNP_RESULT_SRC_IP_WILDCARD_NOT_PERMITTED** = `6`{.docutils .literal}

The :ref:\`UPNPDevice\<class_UPNPDevice\>\` does not allow wildcard
values for the source IP address.

:ref:\`UPNPResult\<enum_UPNP_UPNPResult\>\`
**UPNP_RESULT_EXT_PORT_WILDCARD_NOT_PERMITTED** = `7`{.docutils
.literal}

The :ref:\`UPNPDevice\<class_UPNPDevice\>\` does not allow wildcard
values for the external port.

:ref:\`UPNPResult\<enum_UPNP_UPNPResult\>\`
**UPNP_RESULT_INT_PORT_WILDCARD_NOT_PERMITTED** = `8`{.docutils
.literal}

The :ref:\`UPNPDevice\<class_UPNPDevice\>\` does not allow wildcard
values for the internal port.

:ref:\`UPNPResult\<enum_UPNP_UPNPResult\>\`
**UPNP_RESULT_REMOTE_HOST_MUST_BE_WILDCARD** = `9`{.docutils .literal}

The remote host value must be a wildcard.

:ref:\`UPNPResult\<enum_UPNP_UPNPResult\>\`
**UPNP_RESULT_EXT_PORT_MUST_BE_WILDCARD** = `10`{.docutils .literal}

The external port value must be a wildcard.

:ref:\`UPNPResult\<enum_UPNP_UPNPResult\>\`
**UPNP_RESULT_NO_PORT_MAPS_AVAILABLE** = `11`{.docutils .literal}

No port maps are available. May also be returned if port mapping
functionality is not available.

:ref:\`UPNPResult\<enum_UPNP_UPNPResult\>\`
**UPNP_RESULT_CONFLICT_WITH_OTHER_MECHANISM** = `12`{.docutils .literal}

Conflict with other mechanism. May be returned instead of
:ref:\`UPNP_RESULT_CONFLICT_WITH_OTHER_MAPPING\<class_UPNP_constant_UPNP_RESULT_CONFLICT_WITH_OTHER_MAPPING\>\`
if a port mapping conflicts with an existing one.

:ref:\`UPNPResult\<enum_UPNP_UPNPResult\>\`
**UPNP_RESULT_CONFLICT_WITH_OTHER_MAPPING** = `13`{.docutils .literal}

Conflict with an existing port mapping.

:ref:\`UPNPResult\<enum_UPNP_UPNPResult\>\`
**UPNP_RESULT_SAME_PORT_VALUES_REQUIRED** = `14`{.docutils .literal}

External and internal port values must be the same.

:ref:\`UPNPResult\<enum_UPNP_UPNPResult\>\`
**UPNP_RESULT_ONLY_PERMANENT_LEASE_SUPPORTED** = `15`{.docutils
.literal}

Only permanent leases are supported. Do not use the `duration`{.docutils
.literal} parameter when adding port mappings.

:ref:\`UPNPResult\<enum_UPNP_UPNPResult\>\`
**UPNP_RESULT_INVALID_GATEWAY** = `16`{.docutils .literal}

Invalid gateway.

:ref:\`UPNPResult\<enum_UPNP_UPNPResult\>\` **UPNP_RESULT_INVALID_PORT**
= `17`{.docutils .literal}

Invalid port.

:ref:\`UPNPResult\<enum_UPNP_UPNPResult\>\`
**UPNP_RESULT_INVALID_PROTOCOL** = `18`{.docutils .literal}

Invalid protocol.

:ref:\`UPNPResult\<enum_UPNP_UPNPResult\>\`
**UPNP_RESULT_INVALID_DURATION** = `19`{.docutils .literal}

Invalid duration.

:ref:\`UPNPResult\<enum_UPNP_UPNPResult\>\` **UPNP_RESULT_INVALID_ARGS**
= `20`{.docutils .literal}

Invalid arguments.

:ref:\`UPNPResult\<enum_UPNP_UPNPResult\>\`
**UPNP_RESULT_INVALID_RESPONSE** = `21`{.docutils .literal}

Invalid response.

:ref:\`UPNPResult\<enum_UPNP_UPNPResult\>\`
**UPNP_RESULT_INVALID_PARAM** = `22`{.docutils .literal}

Invalid parameter.

:ref:\`UPNPResult\<enum_UPNP_UPNPResult\>\` **UPNP_RESULT_HTTP_ERROR** =
`23`{.docutils .literal}

HTTP error.

:ref:\`UPNPResult\<enum_UPNP_UPNPResult\>\` **UPNP_RESULT_SOCKET_ERROR**
= `24`{.docutils .literal}

Socket error.

:ref:\`UPNPResult\<enum_UPNP_UPNPResult\>\`
**UPNP_RESULT_MEM_ALLOC_ERROR** = `25`{.docutils .literal}

Error allocating memory.

:ref:\`UPNPResult\<enum_UPNP_UPNPResult\>\` **UPNP_RESULT_NO_GATEWAY** =
`26`{.docutils .literal}

No gateway available. You may need to call
:ref:\`discover()\<class_UPNP_method_discover\>\` first, or discovery
didn\'t detect any valid IGDs (InternetGatewayDevices).

:ref:\`UPNPResult\<enum_UPNP_UPNPResult\>\` **UPNP_RESULT_NO_DEVICES** =
`27`{.docutils .literal}

No devices available. You may need to call
:ref:\`discover()\<class_UPNP_method_discover\>\` first, or discovery
didn\'t detect any valid :ref:\`UPNPDevice\<class_UPNPDevice\>\`s.

:ref:\`UPNPResult\<enum_UPNP_UPNPResult\>\`
**UPNP_RESULT_UNKNOWN_ERROR** = `28`{.docutils .literal}

Unknown error.
:::

------------------------------------------------------------------------

::: {#property-descriptions .classref-descriptions-group .section}
## Property Descriptions

:ref:\`bool\<class_bool\>\` **discover_ipv6** = `false`{.docutils
.literal} :ref:\`🔗\<class_UPNP_property_discover_ipv6\>\`

- \|void\| **set_discover_ipv6**(value: :ref:\`bool\<class_bool\>\`)
- :ref:\`bool\<class_bool\>\` **is_discover_ipv6**()

If `true`{.docutils .literal}, IPv6 is used for
:ref:\`UPNPDevice\<class_UPNPDevice\>\` discovery.

------------------------------------------------------------------------

:ref:\`int\<class_int\>\` **discover_local_port** = `0`{.docutils
.literal} :ref:\`🔗\<class_UPNP_property_discover_local_port\>\`

- \|void\| **set_discover_local_port**(value: :ref:\`int\<class_int\>\`)
- :ref:\`int\<class_int\>\` **get_discover_local_port**()

If `0`{.docutils .literal}, the local port to use for discovery is
chosen automatically by the system. If `1`{.docutils .literal},
discovery will be done from the source port 1900 (same as destination
port). Otherwise, the value will be used as the port.

------------------------------------------------------------------------

:ref:\`String\<class_String\>\` **discover_multicast_if** =
`""`{.docutils .literal}
:ref:\`🔗\<class_UPNP_property_discover_multicast_if\>\`

- \|void\| **set_discover_multicast_if**(value:
  :ref:\`String\<class_String\>\`)
- :ref:\`String\<class_String\>\` **get_discover_multicast_if**()

Multicast interface to use for discovery. Uses the default multicast
interface if empty.
:::

------------------------------------------------------------------------

::: {#method-descriptions .classref-descriptions-group .section}
## Method Descriptions

\|void\| **add_device**(device: :ref:\`UPNPDevice\<class_UPNPDevice\>\`)
:ref:\`🔗\<class_UPNP_method_add_device\>\`

Adds the given :ref:\`UPNPDevice\<class_UPNPDevice\>\` to the list of
discovered devices.

------------------------------------------------------------------------

:ref:\`int\<class_int\>\` **add_port_mapping**(port:
:ref:\`int\<class_int\>\`, port_internal: :ref:\`int\<class_int\>\` = 0,
desc: :ref:\`String\<class_String\>\` = \"\", proto:
:ref:\`String\<class_String\>\` = \"UDP\", duration:
:ref:\`int\<class_int\>\` = 0) \|const\|
:ref:\`🔗\<class_UPNP_method_add_port_mapping\>\`

Adds a mapping to forward the external `port`{.docutils .literal}
(between 1 and 65535, although recommended to use port 1024 or above) on
the default gateway (see
:ref:\`get_gateway()\<class_UPNP_method_get_gateway\>\`) to the
`port_internal`{.docutils .literal} on the local machine for the given
protocol `proto`{.docutils .literal} (either `"TCP"`{.docutils .literal}
or `"UDP"`{.docutils .literal}, with UDP being the default). If a port
mapping for the given port and protocol combination already exists on
that gateway device, this method tries to overwrite it. If that is not
desired, you can retrieve the gateway manually with
:ref:\`get_gateway()\<class_UPNP_method_get_gateway\>\` and call
:ref:\`add_port_mapping()\<class_UPNP_method_add_port_mapping\>\` on it,
if any. Note that forwarding a well-known port (below 1024) with UPnP
may fail depending on the device.

Depending on the gateway device, if a mapping for that port already
exists, it will either be updated or it will refuse this command due to
that conflict, especially if the existing mapping for that port wasn\'t
created via UPnP or points to a different network address (or device)
than this one.

If `port_internal`{.docutils .literal} is `0`{.docutils .literal} (the
default), the same port number is used for both the external and the
internal port (the `port`{.docutils .literal} value).

The description (`desc`{.docutils .literal}) is shown in some routers
management UIs and can be used to point out which application added the
mapping.

The mapping\'s lease `duration`{.docutils .literal} can be limited by
specifying a duration in seconds. The default of `0`{.docutils .literal}
means no duration, i.e. a permanent lease and notably some devices only
support these permanent leases. Note that whether permanent or not, this
is only a request and the gateway may still decide at any point to
remove the mapping (which usually happens on a reboot of the gateway,
when its external IP address changes, or on some models when it detects
a port mapping has become inactive, i.e. had no traffic for multiple
minutes). If not `0`{.docutils .literal} (permanent), the allowed range
according to spec is between `120`{.docutils .literal} (2 minutes) and
`86400`{.docutils .literal} seconds (24 hours).

See :ref:\`UPNPResult\<enum_UPNP_UPNPResult\>\` for possible return
values.

------------------------------------------------------------------------

\|void\| **clear_devices**()
:ref:\`🔗\<class_UPNP_method_clear_devices\>\`

Clears the list of discovered devices.

------------------------------------------------------------------------

:ref:\`int\<class_int\>\` **delete_port_mapping**(port:
:ref:\`int\<class_int\>\`, proto: :ref:\`String\<class_String\>\` =
\"UDP\") \|const\| :ref:\`🔗\<class_UPNP_method_delete_port_mapping\>\`

Deletes the port mapping for the given port and protocol combination on
the default gateway (see
:ref:\`get_gateway()\<class_UPNP_method_get_gateway\>\`) if one exists.
`port`{.docutils .literal} must be a valid port between 1 and 65535,
`proto`{.docutils .literal} can be either `"TCP"`{.docutils .literal} or
`"UDP"`{.docutils .literal}. May be refused for mappings pointing to
addresses other than this one, for well-known ports (below 1024), or for
mappings not added via UPnP. See
:ref:\`UPNPResult\<enum_UPNP_UPNPResult\>\` for possible return values.

------------------------------------------------------------------------

:ref:\`int\<class_int\>\` **discover**(timeout:
:ref:\`int\<class_int\>\` = 2000, ttl: :ref:\`int\<class_int\>\` = 2,
device_filter: :ref:\`String\<class_String\>\` =
\"InternetGatewayDevice\") :ref:\`🔗\<class_UPNP_method_discover\>\`

Discovers local :ref:\`UPNPDevice\<class_UPNPDevice\>\`s. Clears the
list of previously discovered devices.

Filters for IGD (InternetGatewayDevice) type devices by default, as
those manage port forwarding. `timeout`{.docutils .literal} is the time
to wait for responses in milliseconds. `ttl`{.docutils .literal} is the
time-to-live; only touch this if you know what you\'re doing.

See :ref:\`UPNPResult\<enum_UPNP_UPNPResult\>\` for possible return
values.

------------------------------------------------------------------------

:ref:\`UPNPDevice\<class_UPNPDevice\>\` **get_device**(index:
:ref:\`int\<class_int\>\`) \|const\|
:ref:\`🔗\<class_UPNP_method_get_device\>\`

Returns the :ref:\`UPNPDevice\<class_UPNPDevice\>\` at the given
`index`{.docutils .literal}.

------------------------------------------------------------------------

:ref:\`int\<class_int\>\` **get_device_count**() \|const\|
:ref:\`🔗\<class_UPNP_method_get_device_count\>\`

Returns the number of discovered
:ref:\`UPNPDevice\<class_UPNPDevice\>\`s.

------------------------------------------------------------------------

:ref:\`UPNPDevice\<class_UPNPDevice\>\` **get_gateway**() \|const\|
:ref:\`🔗\<class_UPNP_method_get_gateway\>\`

Returns the default gateway. That is the first discovered
:ref:\`UPNPDevice\<class_UPNPDevice\>\` that is also a valid IGD
(InternetGatewayDevice).

------------------------------------------------------------------------

:ref:\`String\<class_String\>\` **query_external_address**() \|const\|
:ref:\`🔗\<class_UPNP_method_query_external_address\>\`

Returns the external :ref:\`IP\<class_IP\>\` address of the default
gateway (see :ref:\`get_gateway()\<class_UPNP_method_get_gateway\>\`) as
string. Returns an empty string on error.

------------------------------------------------------------------------

\|void\| **remove_device**(index: :ref:\`int\<class_int\>\`)
:ref:\`🔗\<class_UPNP_method_remove_device\>\`

Removes the device at `index`{.docutils .literal} from the list of
discovered devices.

------------------------------------------------------------------------

\|void\| **set_device**(index: :ref:\`int\<class_int\>\`, device:
:ref:\`UPNPDevice\<class_UPNPDevice\>\`)
:ref:\`🔗\<class_UPNP_method_set_device\>\`

Sets the device at `index`{.docutils .literal} from the list of
discovered devices to `device`{.docutils .literal}.
:::
:::::::::
::::::::::
