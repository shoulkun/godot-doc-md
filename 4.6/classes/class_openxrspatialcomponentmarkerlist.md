:::::::: document
  ------------- ------
  github_url:   hide
  ------------- ------

::::::: {#openxrspatialcomponentmarkerlist .section}
[]{#class-openxrspatialcomponentmarkerlist}

# OpenXRSpatialComponentMarkerList

**Experimental:** This class may be changed or removed in future
versions.

**Inherits:**
:ref:\`OpenXRSpatialComponentData\<class_OpenXRSpatialComponentData\>\`
**\<** :ref:\`RefCounted\<class_RefCounted\>\` **\<**
:ref:\`Object\<class_Object\>\`

Object for storing the queries marker result data.

::: {#description .classref-introduction-group .section}
## Description

Object for storing the queries marker result data when calling
:ref:\`OpenXRSpatialEntityExtension.query_snapshot()\<class_OpenXRSpatialEntityExtension_method_query_snapshot\>\`.
:::

::: {#methods .classref-reftable-group .section}
## Methods

  ------------------------------------------------------------------------- ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------
  :ref:\`Variant\<class_Variant\>\`                                         :ref:\`get_marker_data\<class_OpenXRSpatialComponentMarkerList_method_get_marker_data\>\`(snapshot: :ref:\`RID\<class_RID\>\`, index: :ref:\`int\<class_int\>\`) \|const\|
  :ref:\`int\<class_int\>\`                                                 :ref:\`get_marker_id\<class_OpenXRSpatialComponentMarkerList_method_get_marker_id\>\`(index: :ref:\`int\<class_int\>\`) \|const\|
  :ref:\`MarkerType\<enum_OpenXRSpatialComponentMarkerList_MarkerType\>\`   :ref:\`get_marker_type\<class_OpenXRSpatialComponentMarkerList_method_get_marker_type\>\`(index: :ref:\`int\<class_int\>\`) \|const\|
  ------------------------------------------------------------------------- ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------
:::

------------------------------------------------------------------------

::: {#enumerations .classref-descriptions-group .section}
## Enumerations

enum **MarkerType**:
:ref:\`🔗\<enum_OpenXRSpatialComponentMarkerList_MarkerType\>\`

:ref:\`MarkerType\<enum_OpenXRSpatialComponentMarkerList_MarkerType\>\`
**MARKER_TYPE_UNKNOWN** = `0`{.docutils .literal}

Unknown or unset marker type.

:ref:\`MarkerType\<enum_OpenXRSpatialComponentMarkerList_MarkerType\>\`
**MARKER_TYPE_QRCODE** = `1`{.docutils .literal}

Marker based on a QR code.

:ref:\`MarkerType\<enum_OpenXRSpatialComponentMarkerList_MarkerType\>\`
**MARKER_TYPE_MICRO_QRCODE** = `2`{.docutils .literal}

Marker based on a micro QR code.

:ref:\`MarkerType\<enum_OpenXRSpatialComponentMarkerList_MarkerType\>\`
**MARKER_TYPE_ARUCO** = `3`{.docutils .literal}

Marker based on an Aruco code.

:ref:\`MarkerType\<enum_OpenXRSpatialComponentMarkerList_MarkerType\>\`
**MARKER_TYPE_APRIL_TAG** = `4`{.docutils .literal}

Marker based on an April Tag.

:ref:\`MarkerType\<enum_OpenXRSpatialComponentMarkerList_MarkerType\>\`
**MARKER_TYPE_MAX** = `5`{.docutils .literal}

Maximum value for this enum.
:::

------------------------------------------------------------------------

::: {#method-descriptions .classref-descriptions-group .section}
## Method Descriptions

:ref:\`Variant\<class_Variant\>\` **get_marker_data**(snapshot:
:ref:\`RID\<class_RID\>\`, index: :ref:\`int\<class_int\>\`) \|const\|
:ref:\`🔗\<class_OpenXRSpatialComponentMarkerList_method_get_marker_data\>\`

Returns either a :ref:\`String\<class_String\>\` or a
:ref:\`PackedByteArray\<class_PackedByteArray\>\` buffer with data for
the marker at this `index`{.docutils .literal}. Only applicable for QR
code markers.

------------------------------------------------------------------------

:ref:\`int\<class_int\>\` **get_marker_id**(index:
:ref:\`int\<class_int\>\`) \|const\|
:ref:\`🔗\<class_OpenXRSpatialComponentMarkerList_method_get_marker_id\>\`

Returns the marker ID for the marker at this `index`{.docutils
.literal}. Only applicable for Aruco or April Tag markers.

------------------------------------------------------------------------

:ref:\`MarkerType\<enum_OpenXRSpatialComponentMarkerList_MarkerType\>\`
**get_marker_type**(index: :ref:\`int\<class_int\>\`) \|const\|
:ref:\`🔗\<class_OpenXRSpatialComponentMarkerList_method_get_marker_type\>\`

Returns the marker type for the marker at this `index`{.docutils
.literal}.
:::
:::::::
::::::::
