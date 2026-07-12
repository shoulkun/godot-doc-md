::::::::: document
  ------------- ------
  github_url:   hide
  ------------- ------

:::::::: {#openxrmarkertracker .section}
[]{#class-openxrmarkertracker}

# OpenXRMarkerTracker

**Experimental:** This class may be changed or removed in future
versions.

**Inherits:**
:ref:\`OpenXRSpatialEntityTracker\<class_OpenXRSpatialEntityTracker\>\`
**\<** :ref:\`XRPositionalTracker\<class_XRPositionalTracker\>\` **\<**
:ref:\`XRTracker\<class_XRTracker\>\` **\<**
:ref:\`RefCounted\<class_RefCounted\>\` **\<**
:ref:\`Object\<class_Object\>\`

Spatial entity tracker for our spatial entity marker tracking extension.

::: {#description .classref-introduction-group .section}
## Description

Spatial entity tracker for our OpenXR spatial entity marker tracking
extension. These trackers identify entities in our real space detected
by a visual marker such as a QRCode or Aruco code, and map their
location to our virtual space.
:::

::: {#properties .classref-reftable-group .section}
## Properties

  ------------------------------------------------------------------------- ------------------------------------------------------------------------ -------------------------------------
  :ref:\`Vector2\<class_Vector2\>\`                                         :ref:\`bounds_size\<class_OpenXRMarkerTracker_property_bounds_size\>\`   `Vector2(0, 0)`{.docutils .literal}
  :ref:\`int\<class_int\>\`                                                 :ref:\`marker_id\<class_OpenXRMarkerTracker_property_marker_id\>\`       `0`{.docutils .literal}
  :ref:\`MarkerType\<enum_OpenXRSpatialComponentMarkerList_MarkerType\>\`   :ref:\`marker_type\<class_OpenXRMarkerTracker_property_marker_type\>\`   `0`{.docutils .literal}
  ------------------------------------------------------------------------- ------------------------------------------------------------------------ -------------------------------------
:::

::: {#methods .classref-reftable-group .section}
## Methods

  ----------------------------------- ------------------------------------------------------------------------------------------------------------------------------
  :ref:\`Variant\<class_Variant\>\`   :ref:\`get_marker_data\<class_OpenXRMarkerTracker_method_get_marker_data\>\`() \|const\|
  \|void\|                            :ref:\`set_marker_data\<class_OpenXRMarkerTracker_method_set_marker_data\>\`(marker_data: :ref:\`Variant\<class_Variant\>\`)
  ----------------------------------- ------------------------------------------------------------------------------------------------------------------------------
:::

------------------------------------------------------------------------

::: {#property-descriptions .classref-descriptions-group .section}
## Property Descriptions

:ref:\`Vector2\<class_Vector2\>\` **bounds_size** =
`Vector2(0, 0)`{.docutils .literal}
:ref:\`🔗\<class_OpenXRMarkerTracker_property_bounds_size\>\`

- \|void\| **set_bounds_size**(value: :ref:\`Vector2\<class_Vector2\>\`)
- :ref:\`Vector2\<class_Vector2\>\` **get_bounds_size**()

The bounds size for this marker.

------------------------------------------------------------------------

:ref:\`int\<class_int\>\` **marker_id** = `0`{.docutils .literal}
:ref:\`🔗\<class_OpenXRMarkerTracker_property_marker_id\>\`

- \|void\| **set_marker_id**(value: :ref:\`int\<class_int\>\`)
- :ref:\`int\<class_int\>\` **get_marker_id**()

The marker ID for this marker, this is only returned for Aruco and April
Tag markers. Call
:ref:\`get_marker_data()\<class_OpenXRMarkerTracker_method_get_marker_data\>\`
for QRCode markers.

------------------------------------------------------------------------

:ref:\`MarkerType\<enum_OpenXRSpatialComponentMarkerList_MarkerType\>\`
**marker_type** = `0`{.docutils .literal}
:ref:\`🔗\<class_OpenXRMarkerTracker_property_marker_type\>\`

- \|void\| **set_marker_type**(value:
  :ref:\`MarkerType\<enum_OpenXRSpatialComponentMarkerList_MarkerType\>\`)
- :ref:\`MarkerType\<enum_OpenXRSpatialComponentMarkerList_MarkerType\>\`
  **get_marker_type**()

The type of marker.
:::

------------------------------------------------------------------------

::: {#method-descriptions .classref-descriptions-group .section}
## Method Descriptions

:ref:\`Variant\<class_Variant\>\` **get_marker_data**() \|const\|
:ref:\`🔗\<class_OpenXRMarkerTracker_method_get_marker_data\>\`

Returns the marker data for this marker. This can return a
:ref:\`String\<class_String\>\` or
:ref:\`PackedByteArray\<class_PackedByteArray\>\`. Only applicable to QR
Code based markers.

------------------------------------------------------------------------

\|void\| **set_marker_data**(marker_data:
:ref:\`Variant\<class_Variant\>\`)
:ref:\`🔗\<class_OpenXRMarkerTracker_method_set_marker_data\>\`

Sets the marker data for this marker.

**Note:** This should only be set by marker discovery logic.
:::
::::::::
:::::::::
