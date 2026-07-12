::::::: document
  ------------- ------
  github_url:   hide
  ------------- ------

:::::: {#openxrspatialcapabilityconfigurationbaseheader .section}
[]{#class-openxrspatialcapabilityconfigurationbaseheader}

# OpenXRSpatialCapabilityConfigurationBaseHeader

**Experimental:** This class may be changed or removed in future
versions.

**Inherits:** :ref:\`RefCounted\<class_RefCounted\>\` **\<**
:ref:\`Object\<class_Object\>\`

**Inherited By:**
:ref:\`OpenXRSpatialCapabilityConfigurationAnchor\<class_OpenXRSpatialCapabilityConfigurationAnchor\>\`,
:ref:\`OpenXRSpatialCapabilityConfigurationAprilTag\<class_OpenXRSpatialCapabilityConfigurationAprilTag\>\`,
:ref:\`OpenXRSpatialCapabilityConfigurationAruco\<class_OpenXRSpatialCapabilityConfigurationAruco\>\`,
:ref:\`OpenXRSpatialCapabilityConfigurationMicroQrCode\<class_OpenXRSpatialCapabilityConfigurationMicroQrCode\>\`,
:ref:\`OpenXRSpatialCapabilityConfigurationPlaneTracking\<class_OpenXRSpatialCapabilityConfigurationPlaneTracking\>\`,
:ref:\`OpenXRSpatialCapabilityConfigurationQrCode\<class_OpenXRSpatialCapabilityConfigurationQrCode\>\`

Wrapper base class for OpenXR Spatial Capability Configuration headers.

::: {#description .classref-introduction-group .section}
## Description

Wrapper base class for OpenXR Spatial Capability Configuration headers.
This class needs to be implemented for each capability configuration
structure usable within OpenXR\'s spatial entities system.
:::

::: {#methods .classref-reftable-group .section}
## Methods

  ----------------------------- --------------------------------------------------------------------------------------------------------------------------------------------------------------
  :ref:\`int\<class_int\>\`     :ref:\`_get_configuration\<class_OpenXRSpatialCapabilityConfigurationBaseHeader_private_method__get_configuration\>\`() \|virtual\|
  :ref:\`bool\<class_bool\>\`   :ref:\`_has_valid_configuration\<class_OpenXRSpatialCapabilityConfigurationBaseHeader_private_method__has_valid_configuration\>\`() \|virtual\| \|const\|
  :ref:\`bool\<class_bool\>\`   :ref:\`has_valid_configuration\<class_OpenXRSpatialCapabilityConfigurationBaseHeader_method_has_valid_configuration\>\`() \|const\|
  ----------------------------- --------------------------------------------------------------------------------------------------------------------------------------------------------------
:::

------------------------------------------------------------------------

::: {#method-descriptions .classref-descriptions-group .section}
## Method Descriptions

:ref:\`int\<class_int\>\` **_get_configuration**() \|virtual\|
:ref:\`🔗\<class_OpenXRSpatialCapabilityConfigurationBaseHeader_private_method__get_configuration\>\`

Return a pointer (encoded as an `int64_t`{.docutils .literal}) to a
struct holding the spatial capability configuration data. The memory for
this struct should remain accessible as long as this object remains
instantiated.

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **_has_valid_configuration**() \|virtual\|
\|const\|
:ref:\`🔗\<class_OpenXRSpatialCapabilityConfigurationBaseHeader_private_method__has_valid_configuration\>\`

Return `true`{.docutils .literal} if this object contains a valid
configuration that can be retrieved when calling
:ref:\`_get_configuration()\<class_OpenXRSpatialCapabilityConfigurationBaseHeader_private_method__get_configuration\>\`.

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **has_valid_configuration**() \|const\|
:ref:\`🔗\<class_OpenXRSpatialCapabilityConfigurationBaseHeader_method_has_valid_configuration\>\`

Returns `true`{.docutils .literal} if this object contains a valid
configuration that can be used when calling
:ref:\`OpenXRSpatialEntityExtension.create_spatial_context()\<class_OpenXRSpatialEntityExtension_method_create_spatial_context\>\`.
:::
::::::
:::::::
