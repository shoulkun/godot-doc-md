::::::: document
  ------------- ------
  github_url:   hide
  ------------- ------

:::::: {#openxrspatialcapabilityconfigurationanchor .section}
[]{#class-openxrspatialcapabilityconfigurationanchor}

# OpenXRSpatialCapabilityConfigurationAnchor

**Experimental:** This class may be changed or removed in future
versions.

**Inherits:**
:ref:\`OpenXRSpatialCapabilityConfigurationBaseHeader\<class_OpenXRSpatialCapabilityConfigurationBaseHeader\>\`
**\<** :ref:\`RefCounted\<class_RefCounted\>\` **\<**
:ref:\`Object\<class_Object\>\`

Configuration header for spatial anchors.

::: {#description .classref-introduction-group .section}
## Description

Configuration header for spatial anchors. Pass this to
:ref:\`OpenXRSpatialEntityExtension.create_spatial_context()\<class_OpenXRSpatialEntityExtension_method_create_spatial_context\>\`
to create a spatial context with spatial anchor capabilities.
:::

::: {#methods .classref-reftable-group .section}
## Methods

  ----------------------------------------------------- -------------------------------------------------------------------------------------------------------------------------------
  :ref:\`PackedInt64Array\<class_PackedInt64Array\>\`   :ref:\`get_enabled_components\<class_OpenXRSpatialCapabilityConfigurationAnchor_method_get_enabled_components\>\`() \|const\|
  ----------------------------------------------------- -------------------------------------------------------------------------------------------------------------------------------
:::

------------------------------------------------------------------------

::: {#method-descriptions .classref-descriptions-group .section}
## Method Descriptions

:ref:\`PackedInt64Array\<class_PackedInt64Array\>\`
**get_enabled_components**() \|const\|
:ref:\`🔗\<class_OpenXRSpatialCapabilityConfigurationAnchor_method_get_enabled_components\>\`

Returns the components enabled by this configuration.

**Note:** Only valid after this configuration was used to create a
spatial context.
:::
::::::
:::::::
