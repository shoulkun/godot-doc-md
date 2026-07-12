::::::: document
  ------------- ------
  github_url:   hide
  ------------- ------

:::::: {#scenereplicationconfig .section}
[]{#class-scenereplicationconfig}

# SceneReplicationConfig

**Inherits:** :ref:\`Resource\<class_Resource\>\` **\<**
:ref:\`RefCounted\<class_RefCounted\>\` **\<**
:ref:\`Object\<class_Object\>\`

Configuration for properties to synchronize with a
:ref:\`MultiplayerSynchronizer\<class_MultiplayerSynchronizer\>\`.

::: {#methods .classref-reftable-group .section}
## Methods

  ------------------------------------------------------------------------- ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------
  \|void\|                                                                  :ref:\`add_property\<class_SceneReplicationConfig_method_add_property\>\`(path: :ref:\`NodePath\<class_NodePath\>\`, index: :ref:\`int\<class_int\>\` = -1)
  :ref:\`Array\<class_Array\>\`\[:ref:\`NodePath\<class_NodePath\>\`\]      :ref:\`get_properties\<class_SceneReplicationConfig_method_get_properties\>\`() \|const\|
  :ref:\`bool\<class_bool\>\`                                               :ref:\`has_property\<class_SceneReplicationConfig_method_has_property\>\`(path: :ref:\`NodePath\<class_NodePath\>\`) \|const\|
  :ref:\`int\<class_int\>\`                                                 :ref:\`property_get_index\<class_SceneReplicationConfig_method_property_get_index\>\`(path: :ref:\`NodePath\<class_NodePath\>\`) \|const\|
  :ref:\`ReplicationMode\<enum_SceneReplicationConfig_ReplicationMode\>\`   :ref:\`property_get_replication_mode\<class_SceneReplicationConfig_method_property_get_replication_mode\>\`(path: :ref:\`NodePath\<class_NodePath\>\`)
  :ref:\`bool\<class_bool\>\`                                               :ref:\`property_get_spawn\<class_SceneReplicationConfig_method_property_get_spawn\>\`(path: :ref:\`NodePath\<class_NodePath\>\`)
  :ref:\`bool\<class_bool\>\`                                               :ref:\`property_get_sync\<class_SceneReplicationConfig_method_property_get_sync\>\`(path: :ref:\`NodePath\<class_NodePath\>\`)
  :ref:\`bool\<class_bool\>\`                                               :ref:\`property_get_watch\<class_SceneReplicationConfig_method_property_get_watch\>\`(path: :ref:\`NodePath\<class_NodePath\>\`)
  \|void\|                                                                  :ref:\`property_set_replication_mode\<class_SceneReplicationConfig_method_property_set_replication_mode\>\`(path: :ref:\`NodePath\<class_NodePath\>\`, mode: :ref:\`ReplicationMode\<enum_SceneReplicationConfig_ReplicationMode\>\`)
  \|void\|                                                                  :ref:\`property_set_spawn\<class_SceneReplicationConfig_method_property_set_spawn\>\`(path: :ref:\`NodePath\<class_NodePath\>\`, enabled: :ref:\`bool\<class_bool\>\`)
  \|void\|                                                                  :ref:\`property_set_sync\<class_SceneReplicationConfig_method_property_set_sync\>\`(path: :ref:\`NodePath\<class_NodePath\>\`, enabled: :ref:\`bool\<class_bool\>\`)
  \|void\|                                                                  :ref:\`property_set_watch\<class_SceneReplicationConfig_method_property_set_watch\>\`(path: :ref:\`NodePath\<class_NodePath\>\`, enabled: :ref:\`bool\<class_bool\>\`)
  \|void\|                                                                  :ref:\`remove_property\<class_SceneReplicationConfig_method_remove_property\>\`(path: :ref:\`NodePath\<class_NodePath\>\`)
  ------------------------------------------------------------------------- ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------
:::

------------------------------------------------------------------------

::: {#enumerations .classref-descriptions-group .section}
## Enumerations

enum **ReplicationMode**:
:ref:\`🔗\<enum_SceneReplicationConfig_ReplicationMode\>\`

:ref:\`ReplicationMode\<enum_SceneReplicationConfig_ReplicationMode\>\`
**REPLICATION_MODE_NEVER** = `0`{.docutils .literal}

Do not keep the given property synchronized.

:ref:\`ReplicationMode\<enum_SceneReplicationConfig_ReplicationMode\>\`
**REPLICATION_MODE_ALWAYS** = `1`{.docutils .literal}

Replicate the given property on process by constantly sending updates
using unreliable transfer mode.

:ref:\`ReplicationMode\<enum_SceneReplicationConfig_ReplicationMode\>\`
**REPLICATION_MODE_ON_CHANGE** = `2`{.docutils .literal}

Replicate the given property on process by sending updates using
reliable transfer mode when its value changes.
:::

------------------------------------------------------------------------

::: {#method-descriptions .classref-descriptions-group .section}
## Method Descriptions

\|void\| **add_property**(path: :ref:\`NodePath\<class_NodePath\>\`,
index: :ref:\`int\<class_int\>\` = -1)
:ref:\`🔗\<class_SceneReplicationConfig_method_add_property\>\`

Adds the property identified by the given `path`{.docutils .literal} to
the list of the properties being synchronized, optionally passing an
`index`{.docutils .literal}.

**Note:** For details on restrictions and limitations on property
synchronization, see
:ref:\`MultiplayerSynchronizer\<class_MultiplayerSynchronizer\>\`.

------------------------------------------------------------------------

:ref:\`Array\<class_Array\>\`\[:ref:\`NodePath\<class_NodePath\>\`\]
**get_properties**() \|const\|
:ref:\`🔗\<class_SceneReplicationConfig_method_get_properties\>\`

Returns a list of synchronized property
:ref:\`NodePath\<class_NodePath\>\`s.

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **has_property**(path:
:ref:\`NodePath\<class_NodePath\>\`) \|const\|
:ref:\`🔗\<class_SceneReplicationConfig_method_has_property\>\`

Returns `true`{.docutils .literal} if the given `path`{.docutils
.literal} is configured for synchronization.

------------------------------------------------------------------------

:ref:\`int\<class_int\>\` **property_get_index**(path:
:ref:\`NodePath\<class_NodePath\>\`) \|const\|
:ref:\`🔗\<class_SceneReplicationConfig_method_property_get_index\>\`

Finds the index of the given `path`{.docutils .literal}.

------------------------------------------------------------------------

:ref:\`ReplicationMode\<enum_SceneReplicationConfig_ReplicationMode\>\`
**property_get_replication_mode**(path:
:ref:\`NodePath\<class_NodePath\>\`)
:ref:\`🔗\<class_SceneReplicationConfig_method_property_get_replication_mode\>\`

Returns the replication mode for the property identified by the given
`path`{.docutils .literal}.

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **property_get_spawn**(path:
:ref:\`NodePath\<class_NodePath\>\`)
:ref:\`🔗\<class_SceneReplicationConfig_method_property_get_spawn\>\`

Returns `true`{.docutils .literal} if the property identified by the
given `path`{.docutils .literal} is configured to be synchronized on
spawn.

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **property_get_sync**(path:
:ref:\`NodePath\<class_NodePath\>\`)
:ref:\`🔗\<class_SceneReplicationConfig_method_property_get_sync\>\`

**Deprecated:** Use
:ref:\`property_get_replication_mode()\<class_SceneReplicationConfig_method_property_get_replication_mode\>\`
instead.

Returns `true`{.docutils .literal} if the property identified by the
given `path`{.docutils .literal} is configured to be synchronized on
process.

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **property_get_watch**(path:
:ref:\`NodePath\<class_NodePath\>\`)
:ref:\`🔗\<class_SceneReplicationConfig_method_property_get_watch\>\`

**Deprecated:** Use
:ref:\`property_get_replication_mode()\<class_SceneReplicationConfig_method_property_get_replication_mode\>\`
instead.

Returns `true`{.docutils .literal} if the property identified by the
given `path`{.docutils .literal} is configured to be reliably
synchronized when changes are detected on process.

------------------------------------------------------------------------

\|void\| **property_set_replication_mode**(path:
:ref:\`NodePath\<class_NodePath\>\`, mode:
:ref:\`ReplicationMode\<enum_SceneReplicationConfig_ReplicationMode\>\`)
:ref:\`🔗\<class_SceneReplicationConfig_method_property_set_replication_mode\>\`

Sets the synchronization mode for the property identified by the given
`path`{.docutils .literal}.

------------------------------------------------------------------------

\|void\| **property_set_spawn**(path:
:ref:\`NodePath\<class_NodePath\>\`, enabled:
:ref:\`bool\<class_bool\>\`)
:ref:\`🔗\<class_SceneReplicationConfig_method_property_set_spawn\>\`

Sets whether the property identified by the given `path`{.docutils
.literal} is configured to be synchronized on spawn.

------------------------------------------------------------------------

\|void\| **property_set_sync**(path:
:ref:\`NodePath\<class_NodePath\>\`, enabled:
:ref:\`bool\<class_bool\>\`)
:ref:\`🔗\<class_SceneReplicationConfig_method_property_set_sync\>\`

**Deprecated:** Use
:ref:\`property_set_replication_mode()\<class_SceneReplicationConfig_method_property_set_replication_mode\>\`
with
:ref:\`REPLICATION_MODE_ALWAYS\<class_SceneReplicationConfig_constant_REPLICATION_MODE_ALWAYS\>\`
instead.

Sets whether the property identified by the given `path`{.docutils
.literal} is configured to be synchronized on process.

------------------------------------------------------------------------

\|void\| **property_set_watch**(path:
:ref:\`NodePath\<class_NodePath\>\`, enabled:
:ref:\`bool\<class_bool\>\`)
:ref:\`🔗\<class_SceneReplicationConfig_method_property_set_watch\>\`

**Deprecated:** Use
:ref:\`property_set_replication_mode()\<class_SceneReplicationConfig_method_property_set_replication_mode\>\`
with
:ref:\`REPLICATION_MODE_ON_CHANGE\<class_SceneReplicationConfig_constant_REPLICATION_MODE_ON_CHANGE\>\`
instead.

Sets whether the property identified by the given `path`{.docutils
.literal} is configured to be reliably synchronized when changes are
detected on process.

------------------------------------------------------------------------

\|void\| **remove_property**(path: :ref:\`NodePath\<class_NodePath\>\`)
:ref:\`🔗\<class_SceneReplicationConfig_method_remove_property\>\`

Removes the property identified by the given `path`{.docutils .literal}
from the configuration.
:::
::::::
:::::::
