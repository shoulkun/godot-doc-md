::::::: document
  ------------- ------
  github_url:   hide
  ------------- ------

:::::: {#openxrspatialcomponentdata .section}
[]{#class-openxrspatialcomponentdata}

# OpenXRSpatialComponentData

**Experimental:** This class may be changed or removed in future
versions.

**Inherits:** :ref:\`RefCounted\<class_RefCounted\>\` **\<**
:ref:\`Object\<class_Object\>\`

**Inherited By:**
:ref:\`OpenXRSpatialComponentAnchorList\<class_OpenXRSpatialComponentAnchorList\>\`,
:ref:\`OpenXRSpatialComponentBounded2DList\<class_OpenXRSpatialComponentBounded2DList\>\`,
:ref:\`OpenXRSpatialComponentBounded3DList\<class_OpenXRSpatialComponentBounded3DList\>\`,
:ref:\`OpenXRSpatialComponentMarkerList\<class_OpenXRSpatialComponentMarkerList\>\`,
:ref:\`OpenXRSpatialComponentMesh2DList\<class_OpenXRSpatialComponentMesh2DList\>\`,
:ref:\`OpenXRSpatialComponentMesh3DList\<class_OpenXRSpatialComponentMesh3DList\>\`,
:ref:\`OpenXRSpatialComponentParentList\<class_OpenXRSpatialComponentParentList\>\`,
:ref:\`OpenXRSpatialComponentPersistenceList\<class_OpenXRSpatialComponentPersistenceList\>\`,
:ref:\`OpenXRSpatialComponentPlaneAlignmentList\<class_OpenXRSpatialComponentPlaneAlignmentList\>\`,
:ref:\`OpenXRSpatialComponentPlaneSemanticLabelList\<class_OpenXRSpatialComponentPlaneSemanticLabelList\>\`,
:ref:\`OpenXRSpatialComponentPolygon2DList\<class_OpenXRSpatialComponentPolygon2DList\>\`,
:ref:\`OpenXRSpatialQueryResultData\<class_OpenXRSpatialQueryResultData\>\`

Object for storing OpenXR spatial entity component data.

::: {#description .classref-introduction-group .section}
## Description

Object for storing OpenXR spatial entity component data.
:::

::: {#methods .classref-reftable-group .section}
## Methods

  --------------------------- ---------------------------------------------------------------------------------------------------------------------------------------------------------------
  :ref:\`int\<class_int\>\`   :ref:\`_get_component_type\<class_OpenXRSpatialComponentData_private_method__get_component_type\>\`() \|virtual\| \|const\|
  :ref:\`int\<class_int\>\`   :ref:\`_get_structure_data\<class_OpenXRSpatialComponentData_private_method__get_structure_data\>\`(next: :ref:\`int\<class_int\>\`) \|virtual\| \|const\|
  \|void\|                    :ref:\`_set_capacity\<class_OpenXRSpatialComponentData_private_method__set_capacity\>\`(capacity: :ref:\`int\<class_int\>\`) \|virtual\|
  \|void\|                    :ref:\`set_capacity\<class_OpenXRSpatialComponentData_method_set_capacity\>\`(capacity: :ref:\`int\<class_int\>\`)
  --------------------------- ---------------------------------------------------------------------------------------------------------------------------------------------------------------
:::

------------------------------------------------------------------------

::: {#method-descriptions .classref-descriptions-group .section}
## Method Descriptions

:ref:\`int\<class_int\>\` **_get_component_type**() \|virtual\|
\|const\|
:ref:\`🔗\<class_OpenXRSpatialComponentData_private_method__get_component_type\>\`

Return the component type for the component we store data for.

------------------------------------------------------------------------

:ref:\`int\<class_int\>\` **_get_structure_data**(next:
:ref:\`int\<class_int\>\`) \|virtual\| \|const\|
:ref:\`🔗\<class_OpenXRSpatialComponentData_private_method__get_structure_data\>\`

Return a pointer to the structure data that will be submitted along with
the snapshot query. This pointer must remain valid as long as this
object is instantiated.

------------------------------------------------------------------------

\|void\| **_set_capacity**(capacity: :ref:\`int\<class_int\>\`)
\|virtual\|
:ref:\`🔗\<class_OpenXRSpatialComponentData_private_method__set_capacity\>\`

Set the expected capacity as provided by the spatial entities query
system. Buffers should be initialized with the correct storage.

------------------------------------------------------------------------

\|void\| **set_capacity**(capacity: :ref:\`int\<class_int\>\`)
:ref:\`🔗\<class_OpenXRSpatialComponentData_method_set_capacity\>\`

Set the expected capacity as provided by the spatial entities query
system. Buffers should be initialized with the correct storage.
:::
::::::
:::::::
