::::::: document
  ------------- ------
  github_url:   hide
  ------------- ------

:::::: {#openxrspatialcontextpersistenceconfig .section}
[]{#class-openxrspatialcontextpersistenceconfig}

# OpenXRSpatialContextPersistenceConfig

**Experimental:** This class may be changed or removed in future
versions.

**Inherits:** :ref:\`OpenXRStructureBase\<class_OpenXRStructureBase\>\`
**\<** :ref:\`RefCounted\<class_RefCounted\>\` **\<**
:ref:\`Object\<class_Object\>\`

Configuration header for spatial persistence.

::: {#description .classref-introduction-group .section}
## Description

Configuration header for spatial persistence. Pass this to
:ref:\`OpenXRSpatialEntityExtension.create_spatial_context()\<class_OpenXRSpatialEntityExtension_method_create_spatial_context\>\`
as the next parameter to create a spatial context with spatial
persistence capabilities.
:::

::: {#methods .classref-reftable-group .section}
## Methods

  ---------- ----------------------------------------------------------------------------------------------------------------------------------------------------------------------
  \|void\|   :ref:\`add_persistence_context\<class_OpenXRSpatialContextPersistenceConfig_method_add_persistence_context\>\`(persistence_context: :ref:\`RID\<class_RID\>\`)
  \|void\|   :ref:\`remove_persistence_context\<class_OpenXRSpatialContextPersistenceConfig_method_remove_persistence_context\>\`(persistence_context: :ref:\`RID\<class_RID\>\`)
  ---------- ----------------------------------------------------------------------------------------------------------------------------------------------------------------------
:::

------------------------------------------------------------------------

::: {#method-descriptions .classref-descriptions-group .section}
## Method Descriptions

\|void\| **add_persistence_context**(persistence_context:
:ref:\`RID\<class_RID\>\`)
:ref:\`🔗\<class_OpenXRSpatialContextPersistenceConfig_method_add_persistence_context\>\`

Adds a persistence context to this configuration. You must add at least
one persistence context to create a valid configuration. You can create
a persistence context by calling
:ref:\`OpenXRSpatialAnchorCapability.create_persistence_context()\<class_OpenXRSpatialAnchorCapability_method_create_persistence_context\>\`.

------------------------------------------------------------------------

\|void\| **remove_persistence_context**(persistence_context:
:ref:\`RID\<class_RID\>\`)
:ref:\`🔗\<class_OpenXRSpatialContextPersistenceConfig_method_remove_persistence_context\>\`

Removes a persistence context.
:::
::::::
:::::::
