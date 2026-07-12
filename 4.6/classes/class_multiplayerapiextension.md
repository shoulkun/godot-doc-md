::::::: document
  ------------- ------
  github_url:   hide
  ------------- ------

:::::: {#multiplayerapiextension .section}
[]{#class-multiplayerapiextension}

# MultiplayerAPIExtension

**Inherits:** :ref:\`MultiplayerAPI\<class_MultiplayerAPI\>\` **\<**
:ref:\`RefCounted\<class_RefCounted\>\` **\<**
:ref:\`Object\<class_Object\>\`

Base class used for extending the
:ref:\`MultiplayerAPI\<class_MultiplayerAPI\>\`.

::: {#description .classref-introduction-group .section}
## Description

This class can be used to extend or replace the default
:ref:\`MultiplayerAPI\<class_MultiplayerAPI\>\` implementation via
script or extensions.

The following example extend the default implementation
(:ref:\`SceneMultiplayer\<class_SceneMultiplayer\>\`) by logging every
RPC being made, and every object being configured for replication.

Then in your main scene or in an autoload call
:ref:\`SceneTree.set_multiplayer()\<class_SceneTree_method_set_multiplayer\>\`
to start using your custom
:ref:\`MultiplayerAPI\<class_MultiplayerAPI\>\`:

Native extensions can alternatively use the
:ref:\`MultiplayerAPI.set_default_interface()\<class_MultiplayerAPI_method_set_default_interface\>\`
method during initialization to configure themselves as the default
implementation.
:::

::: {#methods .classref-reftable-group .section}
## Methods

  ----------------------------------------------------- ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------
  :ref:\`MultiplayerPeer\<class_MultiplayerPeer\>\`     :ref:\`_get_multiplayer_peer\<class_MultiplayerAPIExtension_private_method__get_multiplayer_peer\>\`() \|virtual\|
  :ref:\`PackedInt32Array\<class_PackedInt32Array\>\`   :ref:\`_get_peer_ids\<class_MultiplayerAPIExtension_private_method__get_peer_ids\>\`() \|virtual\| \|const\|
  :ref:\`int\<class_int\>\`                             :ref:\`_get_remote_sender_id\<class_MultiplayerAPIExtension_private_method__get_remote_sender_id\>\`() \|virtual\| \|const\|
  :ref:\`int\<class_int\>\`                             :ref:\`_get_unique_id\<class_MultiplayerAPIExtension_private_method__get_unique_id\>\`() \|virtual\| \|const\|
  :ref:\`Error\<enum_@GlobalScope_Error\>\`            :ref:\`_object_configuration_add\<class_MultiplayerAPIExtension_private_method__object_configuration_add\>\`(object: :ref:\`Object\<class_Object\>\`, configuration: :ref:\`Variant\<class_Variant\>\`) \|virtual\|
  :ref:\`Error\<enum_@GlobalScope_Error\>\`            :ref:\`_object_configuration_remove\<class_MultiplayerAPIExtension_private_method__object_configuration_remove\>\`(object: :ref:\`Object\<class_Object\>\`, configuration: :ref:\`Variant\<class_Variant\>\`) \|virtual\|
  :ref:\`Error\<enum_@GlobalScope_Error\>\`            :ref:\`_poll\<class_MultiplayerAPIExtension_private_method__poll\>\`() \|virtual\|
  :ref:\`Error\<enum_@GlobalScope_Error\>\`            :ref:\`_rpc\<class_MultiplayerAPIExtension_private_method__rpc\>\`(peer: :ref:\`int\<class_int\>\`, object: :ref:\`Object\<class_Object\>\`, method: :ref:\`StringName\<class_StringName\>\`, args: :ref:\`Array\<class_Array\>\`) \|virtual\|
  \|void\|                                              :ref:\`_set_multiplayer_peer\<class_MultiplayerAPIExtension_private_method__set_multiplayer_peer\>\`(multiplayer_peer: :ref:\`MultiplayerPeer\<class_MultiplayerPeer\>\`) \|virtual\|
  ----------------------------------------------------- ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------
:::

------------------------------------------------------------------------

::: {#method-descriptions .classref-descriptions-group .section}
## Method Descriptions

:ref:\`MultiplayerPeer\<class_MultiplayerPeer\>\`
**_get_multiplayer_peer**() \|virtual\|
:ref:\`🔗\<class_MultiplayerAPIExtension_private_method__get_multiplayer_peer\>\`

Called when the
:ref:\`MultiplayerAPI.multiplayer_peer\<class_MultiplayerAPI_property_multiplayer_peer\>\`
is retrieved.

------------------------------------------------------------------------

:ref:\`PackedInt32Array\<class_PackedInt32Array\>\` **_get_peer_ids**()
\|virtual\| \|const\|
:ref:\`🔗\<class_MultiplayerAPIExtension_private_method__get_peer_ids\>\`

Callback for
:ref:\`MultiplayerAPI.get_peers()\<class_MultiplayerAPI_method_get_peers\>\`.

------------------------------------------------------------------------

:ref:\`int\<class_int\>\` **_get_remote_sender_id**() \|virtual\|
\|const\|
:ref:\`🔗\<class_MultiplayerAPIExtension_private_method__get_remote_sender_id\>\`

Callback for
:ref:\`MultiplayerAPI.get_remote_sender_id()\<class_MultiplayerAPI_method_get_remote_sender_id\>\`.

------------------------------------------------------------------------

:ref:\`int\<class_int\>\` **_get_unique_id**() \|virtual\| \|const\|
:ref:\`🔗\<class_MultiplayerAPIExtension_private_method__get_unique_id\>\`

Callback for
:ref:\`MultiplayerAPI.get_unique_id()\<class_MultiplayerAPI_method_get_unique_id\>\`.

------------------------------------------------------------------------

:ref:\`Error\<enum_@GlobalScope_Error\>\`
**_object_configuration_add**(object: :ref:\`Object\<class_Object\>\`,
configuration: :ref:\`Variant\<class_Variant\>\`) \|virtual\|
:ref:\`🔗\<class_MultiplayerAPIExtension_private_method__object_configuration_add\>\`

Callback for
:ref:\`MultiplayerAPI.object_configuration_add()\<class_MultiplayerAPI_method_object_configuration_add\>\`.

------------------------------------------------------------------------

:ref:\`Error\<enum_@GlobalScope_Error\>\`
**_object_configuration_remove**(object:
:ref:\`Object\<class_Object\>\`, configuration:
:ref:\`Variant\<class_Variant\>\`) \|virtual\|
:ref:\`🔗\<class_MultiplayerAPIExtension_private_method__object_configuration_remove\>\`

Callback for
:ref:\`MultiplayerAPI.object_configuration_remove()\<class_MultiplayerAPI_method_object_configuration_remove\>\`.

------------------------------------------------------------------------

:ref:\`Error\<enum_@GlobalScope_Error\>\` **_poll**() \|virtual\|
:ref:\`🔗\<class_MultiplayerAPIExtension_private_method__poll\>\`

Callback for
:ref:\`MultiplayerAPI.poll()\<class_MultiplayerAPI_method_poll\>\`.

------------------------------------------------------------------------

:ref:\`Error\<enum_@GlobalScope_Error\>\` **_rpc**(peer:
:ref:\`int\<class_int\>\`, object: :ref:\`Object\<class_Object\>\`,
method: :ref:\`StringName\<class_StringName\>\`, args:
:ref:\`Array\<class_Array\>\`) \|virtual\|
:ref:\`🔗\<class_MultiplayerAPIExtension_private_method__rpc\>\`

Callback for
:ref:\`MultiplayerAPI.rpc()\<class_MultiplayerAPI_method_rpc\>\`.

------------------------------------------------------------------------

\|void\| **_set_multiplayer_peer**(multiplayer_peer:
:ref:\`MultiplayerPeer\<class_MultiplayerPeer\>\`) \|virtual\|
:ref:\`🔗\<class_MultiplayerAPIExtension_private_method__set_multiplayer_peer\>\`

Called when the
:ref:\`MultiplayerAPI.multiplayer_peer\<class_MultiplayerAPI_property_multiplayer_peer\>\`
is set.
:::
::::::
:::::::
