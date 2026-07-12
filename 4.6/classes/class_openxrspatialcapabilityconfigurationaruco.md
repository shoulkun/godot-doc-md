:::::::::: document
  ------------- ------
  github_url:   hide
  ------------- ------

::::::::: {#openxrspatialcapabilityconfigurationaruco .section}
[]{#class-openxrspatialcapabilityconfigurationaruco}

# OpenXRSpatialCapabilityConfigurationAruco

**Experimental:** This class may be changed or removed in future
versions.

**Inherits:**
:ref:\`OpenXRSpatialCapabilityConfigurationBaseHeader\<class_OpenXRSpatialCapabilityConfigurationBaseHeader\>\`
**\<** :ref:\`RefCounted\<class_RefCounted\>\` **\<**
:ref:\`Object\<class_Object\>\`

Configuration header for Aruco markers.

::: {#description .classref-introduction-group .section}
## Description

Configuration header for Aruco markers. Pass this to
:ref:\`OpenXRSpatialEntityExtension.create_spatial_context()\<class_OpenXRSpatialEntityExtension_method_create_spatial_context\>\`
to create a spatial context that can detect Aruco markers.
:::

::: {#properties .classref-reftable-group .section}
## Properties

  -------------------------------------------------------------------------------- -------------------------------------------------------------------------------------------- --------------------------
  :ref:\`ArucoDict\<enum_OpenXRSpatialCapabilityConfigurationAruco_ArucoDict\>\`   :ref:\`aruco_dict\<class_OpenXRSpatialCapabilityConfigurationAruco_property_aruco_dict\>\`   `16`{.docutils .literal}
  -------------------------------------------------------------------------------- -------------------------------------------------------------------------------------------- --------------------------
:::

::: {#methods .classref-reftable-group .section}
## Methods

  ----------------------------------------------------- ------------------------------------------------------------------------------------------------------------------------------
  :ref:\`PackedInt64Array\<class_PackedInt64Array\>\`   :ref:\`get_enabled_components\<class_OpenXRSpatialCapabilityConfigurationAruco_method_get_enabled_components\>\`() \|const\|
  ----------------------------------------------------- ------------------------------------------------------------------------------------------------------------------------------
:::

------------------------------------------------------------------------

::: {#enumerations .classref-descriptions-group .section}
## Enumerations

enum **ArucoDict**:
:ref:\`🔗\<enum_OpenXRSpatialCapabilityConfigurationAruco_ArucoDict\>\`

:ref:\`ArucoDict\<enum_OpenXRSpatialCapabilityConfigurationAruco_ArucoDict\>\`
**ARUCO_DICT_4X4_50** = `1`{.docutils .literal}

4 by 4 pixel Aruco marker dictionary with 50 IDs.

:ref:\`ArucoDict\<enum_OpenXRSpatialCapabilityConfigurationAruco_ArucoDict\>\`
**ARUCO_DICT_4X4_100** = `2`{.docutils .literal}

4 by 4 pixel Aruco marker dictionary with 100 IDs.

:ref:\`ArucoDict\<enum_OpenXRSpatialCapabilityConfigurationAruco_ArucoDict\>\`
**ARUCO_DICT_4X4_250** = `3`{.docutils .literal}

4 by 4 pixel Aruco marker dictionary with 250 IDs.

:ref:\`ArucoDict\<enum_OpenXRSpatialCapabilityConfigurationAruco_ArucoDict\>\`
**ARUCO_DICT_4X4_1000** = `4`{.docutils .literal}

4 by 4 pixel Aruco marker dictionary with 1000 IDs.

:ref:\`ArucoDict\<enum_OpenXRSpatialCapabilityConfigurationAruco_ArucoDict\>\`
**ARUCO_DICT_5X5_50** = `5`{.docutils .literal}

5 by 5 pixel Aruco marker dictionary with 50 IDs.

:ref:\`ArucoDict\<enum_OpenXRSpatialCapabilityConfigurationAruco_ArucoDict\>\`
**ARUCO_DICT_5X5_100** = `6`{.docutils .literal}

5 by 5 pixel Aruco marker dictionary with 100 IDs.

:ref:\`ArucoDict\<enum_OpenXRSpatialCapabilityConfigurationAruco_ArucoDict\>\`
**ARUCO_DICT_5X5_250** = `7`{.docutils .literal}

5 by 5 pixel Aruco marker dictionary with 250 IDs.

:ref:\`ArucoDict\<enum_OpenXRSpatialCapabilityConfigurationAruco_ArucoDict\>\`
**ARUCO_DICT_5X5_1000** = `8`{.docutils .literal}

5 by 5 pixel Aruco marker dictionary with 1000 IDs.

:ref:\`ArucoDict\<enum_OpenXRSpatialCapabilityConfigurationAruco_ArucoDict\>\`
**ARUCO_DICT_6X6_50** = `9`{.docutils .literal}

6 by 6 pixel Aruco marker dictionary with 50 IDs.

:ref:\`ArucoDict\<enum_OpenXRSpatialCapabilityConfigurationAruco_ArucoDict\>\`
**ARUCO_DICT_6X6_100** = `10`{.docutils .literal}

6 by 6 pixel Aruco marker dictionary with 100 IDs.

:ref:\`ArucoDict\<enum_OpenXRSpatialCapabilityConfigurationAruco_ArucoDict\>\`
**ARUCO_DICT_6X6_250** = `11`{.docutils .literal}

6 by 6 pixel Aruco marker dictionary with 250 IDs.

:ref:\`ArucoDict\<enum_OpenXRSpatialCapabilityConfigurationAruco_ArucoDict\>\`
**ARUCO_DICT_6X6_1000** = `12`{.docutils .literal}

6 by 6 pixel Aruco marker dictionary with 1000 IDs.

:ref:\`ArucoDict\<enum_OpenXRSpatialCapabilityConfigurationAruco_ArucoDict\>\`
**ARUCO_DICT_7X7_50** = `13`{.docutils .literal}

7 by 7 pixel Aruco marker dictionary with 50 IDs.

:ref:\`ArucoDict\<enum_OpenXRSpatialCapabilityConfigurationAruco_ArucoDict\>\`
**ARUCO_DICT_7X7_100** = `14`{.docutils .literal}

7 by 7 pixel Aruco marker dictionary with 100 IDs.

:ref:\`ArucoDict\<enum_OpenXRSpatialCapabilityConfigurationAruco_ArucoDict\>\`
**ARUCO_DICT_7X7_250** = `15`{.docutils .literal}

7 by 7 pixel Aruco marker dictionary with 250 IDs.

:ref:\`ArucoDict\<enum_OpenXRSpatialCapabilityConfigurationAruco_ArucoDict\>\`
**ARUCO_DICT_7X7_1000** = `16`{.docutils .literal}

7 by 7 pixel Aruco marker dictionary with 1000 IDs.
:::

------------------------------------------------------------------------

::: {#property-descriptions .classref-descriptions-group .section}
## Property Descriptions

:ref:\`ArucoDict\<enum_OpenXRSpatialCapabilityConfigurationAruco_ArucoDict\>\`
**aruco_dict** = `16`{.docutils .literal}
:ref:\`🔗\<class_OpenXRSpatialCapabilityConfigurationAruco_property_aruco_dict\>\`

- \|void\| **set_aruco_dict**(value:
  :ref:\`ArucoDict\<enum_OpenXRSpatialCapabilityConfigurationAruco_ArucoDict\>\`)
- :ref:\`ArucoDict\<enum_OpenXRSpatialCapabilityConfigurationAruco_ArucoDict\>\`
  **get_aruco_dict**()

Dictionary to use to decode Aruco markers.

**Note:** Must be set before using this configuration to create a
spatial context.
:::

------------------------------------------------------------------------

::: {#method-descriptions .classref-descriptions-group .section}
## Method Descriptions

:ref:\`PackedInt64Array\<class_PackedInt64Array\>\`
**get_enabled_components**() \|const\|
:ref:\`🔗\<class_OpenXRSpatialCapabilityConfigurationAruco_method_get_enabled_components\>\`

Returns the components enabled by this configuration.

**Note:** Only valid after this configuration was used to create a
spatial context.
:::
:::::::::
::::::::::
