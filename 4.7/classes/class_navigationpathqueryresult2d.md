github_url
:   hide

# NavigationPathQueryResult2D {#class_NavigationPathQueryResult2D}

**Experimental:** This class may be changed or removed in future versions.

**Inherits:** [RefCounted](#class_RefCounted) **\<** [Object](#class_Object)

Represents the result of a 2D pathfinding query.

## Description

This class stores the result of a 2D navigation path query from the [NavigationServer2D](#class_NavigationServer2D).

## Tutorials

- [Using NavigationPathQueryObjects](tutorials/navigation/navigation_using_navigationpathqueryobjects.md)

## Properties

## Methods

------------------------------------------------------------------------

## Enumerations

::: {#enum_NavigationPathQueryResult2D_PathSegmentType}
:::

enum **PathSegmentType**: [🔗](#enum_NavigationPathQueryResult2D_PathSegmentType)

::: {#class_NavigationPathQueryResult2D_constant_PATH_SEGMENT_TYPE_REGION}
:::

[PathSegmentType](#enum_NavigationPathQueryResult2D_PathSegmentType) **PATH_SEGMENT_TYPE_REGION** = `0`

This segment of the path goes through a region.

::: {#class_NavigationPathQueryResult2D_constant_PATH_SEGMENT_TYPE_LINK}
:::

[PathSegmentType](#enum_NavigationPathQueryResult2D_PathSegmentType) **PATH_SEGMENT_TYPE_LINK** = `1`

This segment of the path goes through a link.

------------------------------------------------------------------------

## Property Descriptions

::: {#class_NavigationPathQueryResult2D_property_path}
:::

[PackedVector2Array](#class_PackedVector2Array) **path** = `PackedVector2Array()` [🔗](#class_NavigationPathQueryResult2D_property_path)

- void (No return value.) **set_path**(value: [PackedVector2Array](#class_PackedVector2Array))
- [PackedVector2Array](#class_PackedVector2Array) **get_path**()

The resulting path array from the navigation query. All path array positions are in global coordinates. Without customized query parameters this is the same path as returned by [NavigationServer2D.map_get_path()](#class_NavigationServer2D_method_map_get_path).

**Note:** The returned array is *copied* and any changes to it will not update the original property value. See [PackedVector2Array](#class_PackedVector2Array) for more details.

------------------------------------------------------------------------

::: {#class_NavigationPathQueryResult2D_property_path_length}
:::

[float](#class_float) **path_length** = `0.0` [🔗](#class_NavigationPathQueryResult2D_property_path_length)

- void (No return value.) **set_path_length**(value: [float](#class_float))
- [float](#class_float) **get_path_length**()

Returns the length of the path.

------------------------------------------------------------------------

::: {#class_NavigationPathQueryResult2D_property_path_owner_ids}
:::

[PackedInt64Array](#class_PackedInt64Array) **path_owner_ids** = `PackedInt64Array()` [🔗](#class_NavigationPathQueryResult2D_property_path_owner_ids)

- void (No return value.) **set_path_owner_ids**(value: [PackedInt64Array](#class_PackedInt64Array))
- [PackedInt64Array](#class_PackedInt64Array) **get_path_owner_ids**()

The `ObjectID`s of the [Object](#class_Object)s which manage the regions and links each point of the path goes through.

**Note:** The returned array is *copied* and any changes to it will not update the original property value. See [PackedInt64Array](#class_PackedInt64Array) for more details.

------------------------------------------------------------------------

::: {#class_NavigationPathQueryResult2D_property_path_rids}
:::

[Array](#class_Array)\[[RID](#class_RID)\] **path_rids** = `[]` [🔗](#class_NavigationPathQueryResult2D_property_path_rids)

- void (No return value.) **set_path_rids**(value: [Array](#class_Array)\[[RID](#class_RID)\])
- [Array](#class_Array)\[[RID](#class_RID)\] **get_path_rids**()

The [RID](#class_RID)s of the regions and links that each point of the path goes through.

------------------------------------------------------------------------

::: {#class_NavigationPathQueryResult2D_property_path_types}
:::

[PackedInt32Array](#class_PackedInt32Array) **path_types** = `PackedInt32Array()` [🔗](#class_NavigationPathQueryResult2D_property_path_types)

- void (No return value.) **set_path_types**(value: [PackedInt32Array](#class_PackedInt32Array))
- [PackedInt32Array](#class_PackedInt32Array) **get_path_types**()

The type of navigation primitive (region or link) that each point of the path goes through.

**Note:** The returned array is *copied* and any changes to it will not update the original property value. See [PackedInt32Array](#class_PackedInt32Array) for more details.

------------------------------------------------------------------------

## Method Descriptions

::: {#class_NavigationPathQueryResult2D_method_reset}
:::

void (No return value.) **reset**() [🔗](#class_NavigationPathQueryResult2D_method_reset)

Reset the result object to its initial state. This is useful to reuse the object across multiple queries.
