github_url
:   hide

# OpenXRSpatialComponentBounded3DList {#class_OpenXRSpatialComponentBounded3DList}

**Experimental:** This class may be changed or removed in future versions.

**Inherits:** [OpenXRSpatialComponentData](#class_OpenXRSpatialComponentData) **\<** [RefCounted](#class_RefCounted) **\<** [Object](#class_Object)

Object for storing the queries bounded3d result data.

## Description

Object for storing the queries 3d bounding box result data when calling [OpenXRSpatialEntityExtension.query_snapshot()](#class_OpenXRSpatialEntityExtension_method_query_snapshot).

## Methods

------------------------------------------------------------------------

## Method Descriptions

::: {#class_OpenXRSpatialComponentBounded3DList_method_get_center_pose}
:::

[Transform3D](#class_Transform3D) **get_center_pose**(index: [int](#class_int)) const (This method has no side effects. It doesn\'t modify any of the instance\'s member variables.) [🔗](#class_OpenXRSpatialComponentBounded3DList_method_get_center_pose)

Returns the center of our bounding box for the entity at this `index`.

------------------------------------------------------------------------

::: {#class_OpenXRSpatialComponentBounded3DList_method_get_size}
:::

[Vector3](#class_Vector3) **get_size**(index: [int](#class_int)) const (This method has no side effects. It doesn\'t modify any of the instance\'s member variables.) [🔗](#class_OpenXRSpatialComponentBounded3DList_method_get_size)

Returns the size of our bounding box for the entity at this `index`.
