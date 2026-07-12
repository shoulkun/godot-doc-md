:::::::::: document
  ------------- ------
  github_url:   hide
  ------------- ------

::::::::: {#openxrspatialcapabilityconfigurationapriltag .section}
[]{#class-openxrspatialcapabilityconfigurationapriltag}

# OpenXRSpatialCapabilityConfigurationAprilTag

**Experimental:** This class may be changed or removed in future
versions.

**Inherits:**
:ref:\`OpenXRSpatialCapabilityConfigurationBaseHeader\<class_OpenXRSpatialCapabilityConfigurationBaseHeader\>\`
**\<** :ref:\`RefCounted\<class_RefCounted\>\` **\<**
:ref:\`Object\<class_Object\>\`

Configuration header for April tag markers.

::: {#description .classref-introduction-group .section}
## Description

Configuration header for April tag markers. Pass this to
:ref:\`OpenXRSpatialEntityExtension.create_spatial_context()\<class_OpenXRSpatialEntityExtension_method_create_spatial_context\>\`
to create a spatial context that can detect April tags.
:::

::: {#properties .classref-reftable-group .section}
## Properties

  ----------------------------------------------------------------------------------------- ----------------------------------------------------------------------------------------------- -------------------------
  :ref:\`AprilTagDict\<enum_OpenXRSpatialCapabilityConfigurationAprilTag_AprilTagDict\>\`   :ref:\`april_dict\<class_OpenXRSpatialCapabilityConfigurationAprilTag_property_april_dict\>\`   `4`{.docutils .literal}
  ----------------------------------------------------------------------------------------- ----------------------------------------------------------------------------------------------- -------------------------
:::

::: {#methods .classref-reftable-group .section}
## Methods

  ----------------------------------------------------- ---------------------------------------------------------------------------------------------------------------------------------
  :ref:\`PackedInt64Array\<class_PackedInt64Array\>\`   :ref:\`get_enabled_components\<class_OpenXRSpatialCapabilityConfigurationAprilTag_method_get_enabled_components\>\`() \|const\|
  ----------------------------------------------------- ---------------------------------------------------------------------------------------------------------------------------------
:::

------------------------------------------------------------------------

::: {#enumerations .classref-descriptions-group .section}
## Enumerations

enum **AprilTagDict**:
:ref:\`🔗\<enum_OpenXRSpatialCapabilityConfigurationAprilTag_AprilTagDict\>\`

:ref:\`AprilTagDict\<enum_OpenXRSpatialCapabilityConfigurationAprilTag_AprilTagDict\>\`
**APRIL_TAG_DICT_16H5** = `1`{.docutils .literal}

4 by 4 bits, minimum Hamming distance between any two codes = 5, 30
codes.

:ref:\`AprilTagDict\<enum_OpenXRSpatialCapabilityConfigurationAprilTag_AprilTagDict\>\`
**APRIL_TAG_DICT_25H9** = `2`{.docutils .literal}

5 by 5 bits, minimum Hamming distance between any two codes = 9, 35
codes.

:ref:\`AprilTagDict\<enum_OpenXRSpatialCapabilityConfigurationAprilTag_AprilTagDict\>\`
**APRIL_TAG_DICT_36H10** = `3`{.docutils .literal}

6 by 6 bits, minimum Hamming distance between any two codes = 10, 2320
codes.

:ref:\`AprilTagDict\<enum_OpenXRSpatialCapabilityConfigurationAprilTag_AprilTagDict\>\`
**APRIL_TAG_DICT_36H11** = `4`{.docutils .literal}

6 by 6 bits, minimum Hamming distance between any two codes = 11, 587
codes.
:::

------------------------------------------------------------------------

::: {#property-descriptions .classref-descriptions-group .section}
## Property Descriptions

:ref:\`AprilTagDict\<enum_OpenXRSpatialCapabilityConfigurationAprilTag_AprilTagDict\>\`
**april_dict** = `4`{.docutils .literal}
:ref:\`🔗\<class_OpenXRSpatialCapabilityConfigurationAprilTag_property_april_dict\>\`

- \|void\| **set_april_dict**(value:
  :ref:\`AprilTagDict\<enum_OpenXRSpatialCapabilityConfigurationAprilTag_AprilTagDict\>\`)
- :ref:\`AprilTagDict\<enum_OpenXRSpatialCapabilityConfigurationAprilTag_AprilTagDict\>\`
  **get_april_dict**()

Dictionary to use to decode April tags.

**Note:** Must be set before using this configuration to create a
spatial context.
:::

------------------------------------------------------------------------

::: {#method-descriptions .classref-descriptions-group .section}
## Method Descriptions

:ref:\`PackedInt64Array\<class_PackedInt64Array\>\`
**get_enabled_components**() \|const\|
:ref:\`🔗\<class_OpenXRSpatialCapabilityConfigurationAprilTag_method_get_enabled_components\>\`

Returns the components enabled by this configuration.

**Note:** Only valid after this configuration was used to create a
spatial context.
:::
:::::::::
::::::::::
