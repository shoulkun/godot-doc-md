::::::::::: document
  ------------- ------
  github_url:   hide
  ------------- ------

:::::::::: {#navigationpathqueryresult2d .section}
[]{#class-navigationpathqueryresult2d}

# NavigationPathQueryResult2D

**Experimental:** This class may be changed or removed in future
versions.

**Inherits:** :ref:\`RefCounted\<class_RefCounted\>\` **\<**
:ref:\`Object\<class_Object\>\`

Represents the result of a 2D pathfinding query.

::: {#description .classref-introduction-group .section}
## Description

This class stores the result of a 2D navigation path query from the
:ref:\`NavigationServer2D\<class_NavigationServer2D\>\`.
:::

::: {#tutorials .classref-introduction-group .section}
## Tutorials

- :doc:\`Using NavigationPathQueryObjects
  \<../tutorials/navigation/navigation_using_navigationpathqueryobjects\>\`
:::

::: {#properties .classref-reftable-group .section}
## Properties

  ------------------------------------------------------------ -------------------------------------------------------------------------------------- --------------------------------------------
  :ref:\`PackedVector2Array\<class_PackedVector2Array\>\`      :ref:\`path\<class_NavigationPathQueryResult2D_property_path\>\`                       `PackedVector2Array()`{.docutils .literal}
  :ref:\`float\<class_float\>\`                                :ref:\`path_length\<class_NavigationPathQueryResult2D_property_path_length\>\`         `0.0`{.docutils .literal}
  :ref:\`PackedInt64Array\<class_PackedInt64Array\>\`          :ref:\`path_owner_ids\<class_NavigationPathQueryResult2D_property_path_owner_ids\>\`   `PackedInt64Array()`{.docutils .literal}
  :ref:\`Array\<class_Array\>\`\[:ref:\`RID\<class_RID\>\`\]   :ref:\`path_rids\<class_NavigationPathQueryResult2D_property_path_rids\>\`             `[]`{.docutils .literal}
  :ref:\`PackedInt32Array\<class_PackedInt32Array\>\`          :ref:\`path_types\<class_NavigationPathQueryResult2D_property_path_types\>\`           `PackedInt32Array()`{.docutils .literal}
  ------------------------------------------------------------ -------------------------------------------------------------------------------------- --------------------------------------------
:::

::: {#methods .classref-reftable-group .section}
## Methods

  ---------- --------------------------------------------------------------------
  \|void\|   :ref:\`reset\<class_NavigationPathQueryResult2D_method_reset\>\`()
  ---------- --------------------------------------------------------------------
:::

------------------------------------------------------------------------

::: {#enumerations .classref-descriptions-group .section}
## Enumerations

enum **PathSegmentType**:
:ref:\`🔗\<enum_NavigationPathQueryResult2D_PathSegmentType\>\`

:ref:\`PathSegmentType\<enum_NavigationPathQueryResult2D_PathSegmentType\>\`
**PATH_SEGMENT_TYPE_REGION** = `0`{.docutils .literal}

This segment of the path goes through a region.

:ref:\`PathSegmentType\<enum_NavigationPathQueryResult2D_PathSegmentType\>\`
**PATH_SEGMENT_TYPE_LINK** = `1`{.docutils .literal}

This segment of the path goes through a link.
:::

------------------------------------------------------------------------

::: {#property-descriptions .classref-descriptions-group .section}
## Property Descriptions

:ref:\`PackedVector2Array\<class_PackedVector2Array\>\` **path** =
`PackedVector2Array()`{.docutils .literal}
:ref:\`🔗\<class_NavigationPathQueryResult2D_property_path\>\`

- \|void\| **set_path**(value:
  :ref:\`PackedVector2Array\<class_PackedVector2Array\>\`)
- :ref:\`PackedVector2Array\<class_PackedVector2Array\>\` **get_path**()

The resulting path array from the navigation query. All path array
positions are in global coordinates. Without customized query parameters
this is the same path as returned by
:ref:\`NavigationServer2D.map_get_path()\<class_NavigationServer2D_method_map_get_path\>\`.

**Note:** The returned array is *copied* and any changes to it will not
update the original property value. See
:ref:\`PackedVector2Array\<class_PackedVector2Array\>\` for more
details.

------------------------------------------------------------------------

:ref:\`float\<class_float\>\` **path_length** = `0.0`{.docutils
.literal}
:ref:\`🔗\<class_NavigationPathQueryResult2D_property_path_length\>\`

- \|void\| **set_path_length**(value: :ref:\`float\<class_float\>\`)
- :ref:\`float\<class_float\>\` **get_path_length**()

Returns the length of the path.

------------------------------------------------------------------------

:ref:\`PackedInt64Array\<class_PackedInt64Array\>\` **path_owner_ids** =
`PackedInt64Array()`{.docutils .literal}
:ref:\`🔗\<class_NavigationPathQueryResult2D_property_path_owner_ids\>\`

- \|void\| **set_path_owner_ids**(value:
  :ref:\`PackedInt64Array\<class_PackedInt64Array\>\`)
- :ref:\`PackedInt64Array\<class_PackedInt64Array\>\`
  **get_path_owner_ids**()

The `ObjectID`{.docutils .literal}s of the
:ref:\`Object\<class_Object\>\`s which manage the regions and links each
point of the path goes through.

**Note:** The returned array is *copied* and any changes to it will not
update the original property value. See
:ref:\`PackedInt64Array\<class_PackedInt64Array\>\` for more details.

------------------------------------------------------------------------

:ref:\`Array\<class_Array\>\`\[:ref:\`RID\<class_RID\>\`\] **path_rids**
= `[]`{.docutils .literal}
:ref:\`🔗\<class_NavigationPathQueryResult2D_property_path_rids\>\`

- \|void\| **set_path_rids**(value:
  :ref:\`Array\<class_Array\>\`\[:ref:\`RID\<class_RID\>\`\])
- :ref:\`Array\<class_Array\>\`\[:ref:\`RID\<class_RID\>\`\]
  **get_path_rids**()

The :ref:\`RID\<class_RID\>\`s of the regions and links that each point
of the path goes through.

------------------------------------------------------------------------

:ref:\`PackedInt32Array\<class_PackedInt32Array\>\` **path_types** =
`PackedInt32Array()`{.docutils .literal}
:ref:\`🔗\<class_NavigationPathQueryResult2D_property_path_types\>\`

- \|void\| **set_path_types**(value:
  :ref:\`PackedInt32Array\<class_PackedInt32Array\>\`)
- :ref:\`PackedInt32Array\<class_PackedInt32Array\>\`
  **get_path_types**()

The type of navigation primitive (region or link) that each point of the
path goes through.

**Note:** The returned array is *copied* and any changes to it will not
update the original property value. See
:ref:\`PackedInt32Array\<class_PackedInt32Array\>\` for more details.
:::

------------------------------------------------------------------------

::: {#method-descriptions .classref-descriptions-group .section}
## Method Descriptions

\|void\| **reset**()
:ref:\`🔗\<class_NavigationPathQueryResult2D_method_reset\>\`

Reset the result object to its initial state. This is useful to reuse
the object across multiple queries.
:::
::::::::::
:::::::::::
