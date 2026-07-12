::::::: {#using-navigationregions .document}
[]{#doc-navigation-using-navigationregions}

# Using NavigationRegions {#using-navigationregions .title}

NavigationRegions are the visual Node representation of a **region** of
the navigation **map** on the NavigationServer. Each NavigationRegion
node holds a resource for the navigation mesh data.

Both 2D and 3D version are available as
:ref:\`NavigationRegion2D\<class_NavigationRegion2D\>\` and
:ref:\`NavigationRegion3D\<class_NavigationRegion3D\>\` respectively.

Individual NavigationRegions upload their 2D NavigationPolygon or 3D
NavigationMesh resource data to the NavigationServer. The
NavigationServer map turns this information into a combined navigation
map for pathfinding.

To create a navigation region using the scene tree add a
`NavigationRegion2D`{.docutils .literal} or
`NavigationRegion3D`{.docutils .literal} node to the scene. All regions
require a navigation mesh resource to function. See
:ref:\`doc_navigation_using_navigationmeshes\` to learn how to create
and apply navigation meshes.

NavigationRegions will automatically push `global_transform`{.docutils
.literal} changes to the region on the NavigationServer which makes them
suitable for moving platforms. The NavigationServer will attempt to
connect the navigation meshes of individual regions when they are close
enough. For more details see :ref:\`doc_navigation_connecting_navmesh\`.
To connect NavigationRegions over arbitrary distances see
:ref:\`doc_navigation_using_navigationlinks\` to learn how to create and
use `NavigationLinks`{.docutils .literal}.

::: {.admonition .warning}
Warning

While changing the transform of a NavigationRegion node does update the
region position on the NavigationServer, changing the scale does not. A
navigation mesh resource has no scale and needs to be fully updated when
source geometry changes scale.
:::

Regions can be enabled / disabled and if disabled will not contribute to
future pathfinding queries.

::: {.admonition .note}
Note

Existing paths will not be automatically updated when a region gets
enabled / disabled.
:::

:::: {#creating-new-navigation-regions .section}
# Creating new navigation regions

New NavigationRegion nodes will automatically register to the default
world navigation map for their 2D/3D dimension.

The region RID can then be obtained from NavigationRegion Nodes with
`get_rid()`{.docutils .literal}.

New regions can also be created with the NavigationServer API and added
to any existing map.

If regions are created with the NavigationServer API directly they need
to be assigned a navigation map manually.

::: {.admonition .note}
Note

Navigation regions can only be assigned to a single navigation map. If
an existing region is assigned to a new navigation map it will leave the
old map.
:::
::::
:::::::
