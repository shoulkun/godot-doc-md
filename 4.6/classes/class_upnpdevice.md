:::::::::: document
  ------------- ------
  github_url:   hide
  ------------- ------

::::::::: {#upnpdevice .section}
[]{#class-upnpdevice}

# UPNPDevice

**Inherits:** :ref:\`RefCounted\<class_RefCounted\>\` **\<**
:ref:\`Object\<class_Object\>\`

Universal Plug and Play (UPnP) device.

::: {#description .classref-introduction-group .section}
## Description

Universal Plug and Play (UPnP) device. See :ref:\`UPNP\<class_UPNP\>\`
for UPnP discovery and utility functions. Provides low-level access to
UPNP control commands. Allows to manage port mappings (port forwarding)
and to query network information of the device (like local and external
IP address and status). Note that methods on this class are synchronous
and block the calling thread.
:::

::: {#properties .classref-reftable-group .section}
## Properties

  ------------------------------------------------- ------------------------------------------------------------------------- --------------------------
  :ref:\`String\<class_String\>\`                   :ref:\`description_url\<class_UPNPDevice_property_description_url\>\`     `""`{.docutils .literal}
  :ref:\`String\<class_String\>\`                   :ref:\`igd_control_url\<class_UPNPDevice_property_igd_control_url\>\`     `""`{.docutils .literal}
  :ref:\`String\<class_String\>\`                   :ref:\`igd_our_addr\<class_UPNPDevice_property_igd_our_addr\>\`           `""`{.docutils .literal}
  :ref:\`String\<class_String\>\`                   :ref:\`igd_service_type\<class_UPNPDevice_property_igd_service_type\>\`   `""`{.docutils .literal}
  :ref:\`IGDStatus\<enum_UPNPDevice_IGDStatus\>\`   :ref:\`igd_status\<class_UPNPDevice_property_igd_status\>\`               `9`{.docutils .literal}
  :ref:\`String\<class_String\>\`                   :ref:\`service_type\<class_UPNPDevice_property_service_type\>\`           `""`{.docutils .literal}
  ------------------------------------------------- ------------------------------------------------------------------------- --------------------------
:::

::: {#methods .classref-reftable-group .section}
## Methods

  --------------------------------- ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------
  :ref:\`int\<class_int\>\`         :ref:\`add_port_mapping\<class_UPNPDevice_method_add_port_mapping\>\`(port: :ref:\`int\<class_int\>\`, port_internal: :ref:\`int\<class_int\>\` = 0, desc: :ref:\`String\<class_String\>\` = \"\", proto: :ref:\`String\<class_String\>\` = \"UDP\", duration: :ref:\`int\<class_int\>\` = 0) \|const\|
  :ref:\`int\<class_int\>\`         :ref:\`delete_port_mapping\<class_UPNPDevice_method_delete_port_mapping\>\`(port: :ref:\`int\<class_int\>\`, proto: :ref:\`String\<class_String\>\` = \"UDP\") \|const\|
  :ref:\`bool\<class_bool\>\`       :ref:\`is_valid_gateway\<class_UPNPDevice_method_is_valid_gateway\>\`() \|const\|
  :ref:\`String\<class_String\>\`   :ref:\`query_external_address\<class_UPNPDevice_method_query_external_address\>\`() \|const\|
  --------------------------------- ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------
:::

------------------------------------------------------------------------

::: {#enumerations .classref-descriptions-group .section}
## Enumerations

enum **IGDStatus**: :ref:\`🔗\<enum_UPNPDevice_IGDStatus\>\`

:ref:\`IGDStatus\<enum_UPNPDevice_IGDStatus\>\` **IGD_STATUS_OK** =
`0`{.docutils .literal}

OK.

:ref:\`IGDStatus\<enum_UPNPDevice_IGDStatus\>\`
**IGD_STATUS_HTTP_ERROR** = `1`{.docutils .literal}

HTTP error.

:ref:\`IGDStatus\<enum_UPNPDevice_IGDStatus\>\`
**IGD_STATUS_HTTP_EMPTY** = `2`{.docutils .literal}

Empty HTTP response.

:ref:\`IGDStatus\<enum_UPNPDevice_IGDStatus\>\` **IGD_STATUS_NO_URLS** =
`3`{.docutils .literal}

**Deprecated:** This value is no longer used.

Returned response contained no URLs.

:ref:\`IGDStatus\<enum_UPNPDevice_IGDStatus\>\` **IGD_STATUS_NO_IGD** =
`4`{.docutils .literal}

Not a valid IGD.

:ref:\`IGDStatus\<enum_UPNPDevice_IGDStatus\>\`
**IGD_STATUS_DISCONNECTED** = `5`{.docutils .literal}

Disconnected.

:ref:\`IGDStatus\<enum_UPNPDevice_IGDStatus\>\`
**IGD_STATUS_UNKNOWN_DEVICE** = `6`{.docutils .literal}

Unknown device.

:ref:\`IGDStatus\<enum_UPNPDevice_IGDStatus\>\`
**IGD_STATUS_INVALID_CONTROL** = `7`{.docutils .literal}

Invalid control.

:ref:\`IGDStatus\<enum_UPNPDevice_IGDStatus\>\`
**IGD_STATUS_MALLOC_ERROR** = `8`{.docutils .literal}

**Deprecated:** This value is no longer used.

Memory allocation error.

:ref:\`IGDStatus\<enum_UPNPDevice_IGDStatus\>\`
**IGD_STATUS_UNKNOWN_ERROR** = `9`{.docutils .literal}

Unknown error.
:::

------------------------------------------------------------------------

::: {#property-descriptions .classref-descriptions-group .section}
## Property Descriptions

:ref:\`String\<class_String\>\` **description_url** = `""`{.docutils
.literal} :ref:\`🔗\<class_UPNPDevice_property_description_url\>\`

- \|void\| **set_description_url**(value:
  :ref:\`String\<class_String\>\`)
- :ref:\`String\<class_String\>\` **get_description_url**()

URL to the device description.

------------------------------------------------------------------------

:ref:\`String\<class_String\>\` **igd_control_url** = `""`{.docutils
.literal} :ref:\`🔗\<class_UPNPDevice_property_igd_control_url\>\`

- \|void\| **set_igd_control_url**(value:
  :ref:\`String\<class_String\>\`)
- :ref:\`String\<class_String\>\` **get_igd_control_url**()

IDG control URL.

------------------------------------------------------------------------

:ref:\`String\<class_String\>\` **igd_our_addr** = `""`{.docutils
.literal} :ref:\`🔗\<class_UPNPDevice_property_igd_our_addr\>\`

- \|void\| **set_igd_our_addr**(value: :ref:\`String\<class_String\>\`)
- :ref:\`String\<class_String\>\` **get_igd_our_addr**()

Address of the local machine in the network connecting it to this
**UPNPDevice**.

------------------------------------------------------------------------

:ref:\`String\<class_String\>\` **igd_service_type** = `""`{.docutils
.literal} :ref:\`🔗\<class_UPNPDevice_property_igd_service_type\>\`

- \|void\| **set_igd_service_type**(value:
  :ref:\`String\<class_String\>\`)
- :ref:\`String\<class_String\>\` **get_igd_service_type**()

IGD service type.

------------------------------------------------------------------------

:ref:\`IGDStatus\<enum_UPNPDevice_IGDStatus\>\` **igd_status** =
`9`{.docutils .literal}
:ref:\`🔗\<class_UPNPDevice_property_igd_status\>\`

- \|void\| **set_igd_status**(value:
  :ref:\`IGDStatus\<enum_UPNPDevice_IGDStatus\>\`)
- :ref:\`IGDStatus\<enum_UPNPDevice_IGDStatus\>\` **get_igd_status**()

IGD status.

------------------------------------------------------------------------

:ref:\`String\<class_String\>\` **service_type** = `""`{.docutils
.literal} :ref:\`🔗\<class_UPNPDevice_property_service_type\>\`

- \|void\| **set_service_type**(value: :ref:\`String\<class_String\>\`)
- :ref:\`String\<class_String\>\` **get_service_type**()

Service type.
:::

------------------------------------------------------------------------

::: {#method-descriptions .classref-descriptions-group .section}
## Method Descriptions

:ref:\`int\<class_int\>\` **add_port_mapping**(port:
:ref:\`int\<class_int\>\`, port_internal: :ref:\`int\<class_int\>\` = 0,
desc: :ref:\`String\<class_String\>\` = \"\", proto:
:ref:\`String\<class_String\>\` = \"UDP\", duration:
:ref:\`int\<class_int\>\` = 0) \|const\|
:ref:\`🔗\<class_UPNPDevice_method_add_port_mapping\>\`

Adds a port mapping to forward the given external port on this
**UPNPDevice** for the given protocol to the local machine. See
:ref:\`UPNP.add_port_mapping()\<class_UPNP_method_add_port_mapping\>\`.

------------------------------------------------------------------------

:ref:\`int\<class_int\>\` **delete_port_mapping**(port:
:ref:\`int\<class_int\>\`, proto: :ref:\`String\<class_String\>\` =
\"UDP\") \|const\|
:ref:\`🔗\<class_UPNPDevice_method_delete_port_mapping\>\`

Deletes the port mapping identified by the given port and protocol
combination on this device. See
:ref:\`UPNP.delete_port_mapping()\<class_UPNP_method_delete_port_mapping\>\`.

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **is_valid_gateway**() \|const\|
:ref:\`🔗\<class_UPNPDevice_method_is_valid_gateway\>\`

Returns `true`{.docutils .literal} if this is a valid IGD
(InternetGatewayDevice) which potentially supports port forwarding.

------------------------------------------------------------------------

:ref:\`String\<class_String\>\` **query_external_address**() \|const\|
:ref:\`🔗\<class_UPNPDevice_method_query_external_address\>\`

Returns the external IP address of this **UPNPDevice** or an empty
string.
:::
:::::::::
::::::::::
