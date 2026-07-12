::::::: document
  ------------- ------
  github_url:   hide
  ------------- ------

:::::: {#openxrspatialcapabilityconfigurationplanetracking .section}
[]{#class-openxrspatialcapabilityconfigurationplanetracking}

# OpenXRSpatialCapabilityConfigurationPlaneTracking

**Experimental:** This class may be changed or removed in future
versions.

**Inherits:**
:ref:\`OpenXRSpatialCapabilityConfigurationBaseHeader\<class_OpenXRSpatialCapabilityConfigurationBaseHeader\>\`
**\<** :ref:\`RefCounted\<class_RefCounted\>\` **\<**
:ref:\`Object\<class_Object\>\`

Configuration header for plane tracking.

::: {#description .classref-introduction-group .section}
## Description

Configuration header for plane tracking. Pass this to
:ref:\`OpenXRSpatialEntityExtension.create_spatial_context()\<class_OpenXRSpatialEntityExtension_method_create_spatial_context\>\`
to create a spatial context with plane tracking capabilities.
:::

::: {#methods .classref-reftable-group .section}
## Methods

  ----------------------------------------------------- --------------------------------------------------------------------------------------------------------------------------------------
  :ref:\`PackedInt64Array\<class_PackedInt64Array\>\`   :ref:\`get_enabled_components\<class_OpenXRSpatialCapabilityConfigurationPlaneTracking_method_get_enabled_components\>\`() \|const\|
  :ref:\`bool\<class_bool\>\`                           :ref:\`supports_labels\<class_OpenXRSpatialCapabilityConfigurationPlaneTracking_method_supports_labels\>\`()
  :ref:\`bool\<class_bool\>\`                           :ref:\`supports_mesh_2d\<class_OpenXRSpatialCapabilityConfigurationPlaneTracking_method_supports_mesh_2d\>\`()
  :ref:\`bool\<class_bool\>\`                           :ref:\`supports_polygons\<class_OpenXRSpatialCapabilityConfigurationPlaneTracking_method_supports_polygons\>\`()
  ----------------------------------------------------- --------------------------------------------------------------------------------------------------------------------------------------
:::

------------------------------------------------------------------------

::: {#method-descriptions .classref-descriptions-group .section}
## Method Descriptions

:ref:\`PackedInt64Array\<class_PackedInt64Array\>\`
**get_enabled_components**() \|const\|
:ref:\`🔗\<class_OpenXRSpatialCapabilityConfigurationPlaneTracking_method_get_enabled_components\>\`

Returns the components enabled by this configuration.

**Note:** Only valid after this configuration was used to create a
spatial context.

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **supports_labels**()
:ref:\`🔗\<class_OpenXRSpatialCapabilityConfigurationPlaneTracking_method_supports_labels\>\`

Returns `true`{.docutils .literal} if we support the plane semantic
label component (only valid after the OpenXR session has started). You
can query these using the
:ref:\`OpenXRSpatialComponentPlaneSemanticLabelList\<class_OpenXRSpatialComponentPlaneSemanticLabelList\>\`
data object.

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **supports_mesh_2d**()
:ref:\`🔗\<class_OpenXRSpatialCapabilityConfigurationPlaneTracking_method_supports_mesh_2d\>\`

Returns `true`{.docutils .literal} if we support the mesh 2D component
(only valid after the OpenXR session has started). You can query these
using the
:ref:\`OpenXRSpatialComponentMesh2DList\<class_OpenXRSpatialComponentMesh2DList\>\`
data object.

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **supports_polygons**()
:ref:\`🔗\<class_OpenXRSpatialCapabilityConfigurationPlaneTracking_method_supports_polygons\>\`

Returns `true`{.docutils .literal} if we support the polygon 2D
component (only valid after the OpenXR session has started). You can
query these using the
:ref:\`OpenXRSpatialComponentPolygon2DList\<class_OpenXRSpatialComponentPolygon2DList\>\`
data object.
:::
::::::
:::::::
