:::::::::::: {#using-navigationobstacles .document}
[]{#doc-navigation-using-navigationobstacles}

# Using NavigationObstacles {#using-navigationobstacles .title}

2D and 3D versions of NavigationObstacles nodes are available as
:ref:\`NavigationObstacle2D\<class_NavigationObstacle2D\>\` and
:ref:\`NavigationObstacle3D\<class_NavigationObstacle3D\>\`
respectively.

Navigation obstacles are dual purpose in that they can affect both the
navigation mesh baking, and the agent avoidance.

- With `affect_navigation_mesh`{.docutils .literal} enabled the obstacle
  will affect navigation mesh when baked.
- With `avoidance_enabled`{.docutils .literal} the obstacle will affect
  avoidance agents.

::: {.admonition .tip}
Tip

Avoidance is enabled by default. If the obstacle is not used for
avoidance disable `enabled_avoidance`{.docutils .literal} to save
performance.
:::

::::: {#obstacles-and-navigation-mesh .section}
# Obstacles and navigation mesh

::: {.figure .align-center}
![Navigation obstacles affecting navigation mesh
baking](../tutorials/img/nav_mesh_obstacles.webp)

Navigation obstacles affecting navigation mesh baking.
:::

For navigation mesh baking, obstacles can be used to discard parts of
all other source geometry inside the obstacle shape.

This can be used to stop navigation meshes being baked in unwanted
places, e.g. inside \"solid\" geometry like thick walls or on top of
other geometry that should not be included for gameplay like roofs.

::: {.figure .align-center}
![Navigation obstacles discard of unwanted navigation
mesh](../tutorials/img/nav_mesh_obstacles_discard.webp)

Navigation obstacles discard of unwanted navigation mesh.
:::

An obstacle does not add geometry in the baking process, it only removes
geometry. It does so by nullifying all the (voxel) cells with rasterized
source geometry that are within the obstacle shape. As such its effect
and shape detail is limited to the cell resolution used by the baking
process.

For more details on the navigation mesh baking see
:ref:\`doc_navigation_using_navigationmeshes\`.

![](../tutorials/img/nav_mesh_obstacles_properties.webp)

The property `affect_navigation_mesh`{.docutils .literal} makes the
obstacle contribute to the navigation mesh baking. It will be parsed or
unparsed like all other node objects in a navigation mesh baking
process.

The `carve_navigation_mesh`{.docutils .literal} property makes the shape
unaffected by offsets of the baking, e.g. the offset added by the
navigation mesh `agent_radius`{.docutils .literal}. It will basically
act as a stencil and cut into the already offset navigation mesh
surface. It will still be affected by further postprocessing of the
baking process like edge simplification.

The obstacle shape and placement is defined with the `height`{.docutils
.literal} and `vertices`{.docutils .literal} properties, and the
`global_position`{.docutils .literal} of the obstacle. The y-axis value
of any Vector3 used for the vertices is ignored as the obstacle is
projected on a flat horizontal plane.

When baking navigation meshes in scripts obstacles can be added
procedurally as a projected obstruction. Obstacles are not involved in
the source geometry parsing so adding them just before baking is enough.
:::::

:::::: {#obstacles-and-agent-avoidance .section}
# Obstacles and agent avoidance

For avoidance navigation obstacles can be used either as static or
dynamic obstacles to affect avoidance controlled agents.

- When used statically NavigationObstacles constrain avoidance
  controlled agents outside or inside a polygon defined area.
- When used dynamically NavigationObstacles push away avoidance
  controlled agents in a radius around them.

:::: {#static-avoidance-obstacles .section}
## Static avoidance obstacles

An avoidance obstacle is considered static when its `vertices`{.docutils
.literal} property is populated with an outline array of positions to
form a polygon.

::: {.figure .align-center}
![Static obstacle drawn in the editor to block or contain navigation
agents](../tutorials/img/nav_static_obstacle_build.gif)

Static obstacle drawn in the editor to block or contain navigation
agents.
:::

- Static obstacles act as hard do-not-cross boundaries for avoidance
  using agents, e.g. similar to physics collision but for avoidance.
- Static obstacles define their boundaries with an array of outline
  `vertices`{.docutils .literal} (positions), and in case of 3D with an
  additional `height`{.docutils .literal} property.
- Static obstacles only work for agents that use the 2D avoidance mode.
- Static obstacles define through winding order of the vertices if
  agents are pushed out or sucked in.
- Static obstacles can not change their position. They can only be
  warped to a new position and rebuilt from scratch. Static obstacles as
  a result are ill-suited for usages where the position is changed every
  frame, as the constant rebuild has a high performance cost.
- Static obstacles that are warped to another position can not be
  predicted by agents. This creates the risk of getting agents stuck
  should a static obstacle be warped on top of agents.

When the 2D avoidance is used in 3D the y-axis of Vector3 vertices is
ignored. Instead, the global y-axis position of the obstacle is used as
the elevation level. Agents will ignore static obstacles in 3D that are
below or above them. This is automatically determined by global y-axis
position of both obstacle and agent as the elevation level as well as
their respective height properties.
::::

::: {#dynamic-avoidance-obstacles .section}
## Dynamic avoidance obstacles

An avoidance obstacle is considered dynamic when its `radius`{.docutils
.literal} property is greater than zero.

- Dynamic obstacles act as a soft please-move-away-from-me object for
  avoidance using agents, e.g. similar to how they avoid other agents.
- Dynamic obstacles define their boundaries with a single
  `radius`{.docutils .literal} for a 2D circle, or in case of 3D
  avoidance a sphere shape.
- Dynamic obstacles can change their position every frame without
  additional performance cost.
- Dynamic obstacles with a set velocity can be predicted in their
  movement by agents.
- Dynamic obstacles are not a reliable way to constrain agents in
  crowded or narrow spaces.

While both static and dynamic properties can be active at the same time
on the same obstacle this is not recommended for performance. Ideally
when an obstacle is moving the static vertices are removed and instead
the radius activated. When the obstacle reaches the new final position
it should gradually enlarge its radius to push all other agents away.
With enough created safe space around the obstacle it should add the
static vertices again and remove the radius. This helps avoid getting
agents stuck in the suddenly appearing static obstacle when the rebuilt
static boundary is finished.

Similar to agents the obstacles can make use of the
`avoidance_layers`{.docutils .literal} bitmask. All agents with a
matching bit on their own avoidance mask will avoid the obstacle.
:::
::::::

::: {#procedural-obstacles .section}
# Procedural obstacles

New obstacles can be created in a script without a Node by using the
NavigationServer directly.

Obstacles created with scripts require at least a `map`{.docutils
.literal} and a `position`{.docutils .literal}. For dynamic use a
`radius`{.docutils .literal} is required. For static use an array of
`vertices`{.docutils .literal} is required.
:::
::::::::::::
