github_url
:   hide

# OpenXRSpatialComponentPlaneAlignmentList {#class_OpenXRSpatialComponentPlaneAlignmentList}

**Experimental:** This class may be changed or removed in future versions.

**Inherits:** [OpenXRSpatialComponentData](#class_OpenXRSpatialComponentData) **\<** [RefCounted](#class_RefCounted) **\<** [Object](#class_Object)

Object for storing the queries plane alignment result data.

## Description

Object for storing the queries plane alignment result data when calling [OpenXRSpatialEntityExtension.query_snapshot()](#class_OpenXRSpatialEntityExtension_method_query_snapshot).

## Methods

------------------------------------------------------------------------

## Enumerations

::: {#enum_OpenXRSpatialComponentPlaneAlignmentList_PlaneAlignment}
:::

enum **PlaneAlignment**: [🔗](#enum_OpenXRSpatialComponentPlaneAlignmentList_PlaneAlignment)

::: {#class_OpenXRSpatialComponentPlaneAlignmentList_constant_PLANE_ALIGNMENT_HORIZONTAL_UPWARD}
:::

[PlaneAlignment](#enum_OpenXRSpatialComponentPlaneAlignmentList_PlaneAlignment) **PLANE_ALIGNMENT_HORIZONTAL_UPWARD** = `0`

Plane is facing upward.

::: {#class_OpenXRSpatialComponentPlaneAlignmentList_constant_PLANE_ALIGNMENT_HORIZONTAL_DOWNWARD}
:::

[PlaneAlignment](#enum_OpenXRSpatialComponentPlaneAlignmentList_PlaneAlignment) **PLANE_ALIGNMENT_HORIZONTAL_DOWNWARD** = `1`

Plane is facing downwards.

::: {#class_OpenXRSpatialComponentPlaneAlignmentList_constant_PLANE_ALIGNMENT_VERTICAL}
:::

[PlaneAlignment](#enum_OpenXRSpatialComponentPlaneAlignmentList_PlaneAlignment) **PLANE_ALIGNMENT_VERTICAL** = `2`

Plane is vertically aligned.

::: {#class_OpenXRSpatialComponentPlaneAlignmentList_constant_PLANE_ALIGNMENT_ARBITRARY}
:::

[PlaneAlignment](#enum_OpenXRSpatialComponentPlaneAlignmentList_PlaneAlignment) **PLANE_ALIGNMENT_ARBITRARY** = `3`

Plane has an arbitrary alignment.

------------------------------------------------------------------------

## Method Descriptions

::: {#class_OpenXRSpatialComponentPlaneAlignmentList_method_get_plane_alignment}
:::

[PlaneAlignment](#enum_OpenXRSpatialComponentPlaneAlignmentList_PlaneAlignment) **get_plane_alignment**(index: [int](#class_int)) const (This method has no side effects. It doesn\'t modify any of the instance\'s member variables.) [🔗](#class_OpenXRSpatialComponentPlaneAlignmentList_method_get_plane_alignment)

Returns the plane alignment for the parent entity at this `index`.
