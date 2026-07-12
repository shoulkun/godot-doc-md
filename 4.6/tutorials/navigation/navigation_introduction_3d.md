::::: {#d-navigation-overview .document}
[]{#doc-navigation-overview-3d}

# 3D navigation overview {#d-navigation-overview .title}

Godot provides multiple objects, classes and servers to facilitate
grid-based or mesh-based navigation and pathfinding for 2D and 3D games.
The following section provides a quick overview over all available
navigation related objects in Godot for 3D scenes and their primary use.

Godot provides the following objects and classes for 3D navigation:

- 

  :ref:\`Astar3D\<class_Astar3D\>\`

  :   `Astar3D`{.docutils .literal} objects provide an option to find
      the shortest path in a graph of weighted **points**.

      The AStar3D class is best suited for cell-based 3D gameplay that
      does not require actors to reach any possible position within an
      area but only predefined, distinct positions.

- 

  :ref:\`NavigationServer3D\<class_NavigationServer3D\>\`

  :   `NavigationServer3D`{.docutils .literal} provides a powerful
      server API to find the shortest path between two positions on an
      area defined by a navigation mesh.

      The NavigationServer is best suited for 3D realtime gameplay that
      does require actors to reach any possible position within a
      navigation mesh defined area. Mesh-based navigation scales well
      with large game worlds as a large area can often be defined with a
      single polygon when it would require many, many grid cells.

      The NavigationServer holds different navigation maps that each
      consist of regions that hold navigation mesh data. Agents can be
      placed on a map for avoidance calculation. RIDs are used to
      reference internal maps, regions, and agents when communicating
      with the server.

      The following NavigationServer RID types are available.

      :   - 

            NavMap RID
            :   Reference to a specific navigation map that holds
                regions and agents. The map will attempt to join the
                navigation meshes of the regions by proximity. The map
                will synchronize regions and agents each physics frame.

          - 

            NavRegion RID
            :   Reference to a specific navigation region that can hold
                navigation mesh data. The region can be enabled /
                disabled or the use restricted with a navigation layer
                bitmask.

          - 

            NavLink RID
            :   Reference to a specific navigation link that connects
                two navigation mesh positions over arbitrary distances.

          - 

            NavAgent RID
            :   Reference to a specific avoidance agent. The avoidance
                is defined by a radius value.

          - 

            NavObstacle RID
            :   Reference to a specific avoidance obstacle used to
                affect and constrain the avoidance velocity of agents.

The following scene tree nodes are available as helpers to work with the
NavigationServer3D API.

- 

  :ref:\`NavigationRegion3D\<class_NavigationRegion3D\>\` Node

  :   A Node that holds a Navigation Mesh resource that defines a
      navigation mesh for the NavigationServer3D.

      - The region can be enabled / disabled.
      - The use in pathfinding can be further restricted through the
        `navigation_layers`{.docutils .literal} bitmask.
      - The NavigationServer3D will join the navigation meshes of
        regions by proximity for a combined navigation mesh.

- 

  :ref:\`NavigationLink3D\<class_NavigationLink3D\>\` Node

  :   A Node that connects two positions on navigation meshes over
      arbitrary distances for pathfinding.

      - The link can be enabled / disabled.
      - The link can be made one-way or bidirectional.
      - The use in pathfinding can be further restricted through the
        `navigation_layers`{.docutils .literal} bitmask.

      Links tell the pathfinding that a connection exists and at what
      cost. The actual agent handling and movement needs to happen in
      custom scripts.

- 

  :ref:\`NavigationAgent3D\<class_NavigationAgent3D\>\` Node

  :   A helper Node used to facilitate common NavigationServer3D API
      calls for pathfinding and avoidance. Use this Node with a Node3D
      inheriting parent Node.

- 

  :ref:\`NavigationObstacle3D\<class_NavigationObstacle3D\>\` Node

  :   A Node that can be used to affect and constrain the avoidance
      velocity of avoidance enabled agents. This Node does NOT affect
      the pathfinding of agents. You need to change the navigation
      meshes for that instead.

The 3D navigation meshes are defined with the following resources:

- 

  :ref:\`NavigationMesh\<class_NavigationMesh\>\` Resource
  :   A resource that holds 3D navigation mesh data. It provides 3D
      geometry baking options to define navigation areas inside the
      Editor as well as at runtime.
      - The NavigationRegion3D Node uses this resource to define its
        navigation area.
      - The NavigationServer3D uses this resource to update the
        navigation mesh of individual regions.
      - The GridMap Editor uses this resource when specific navigation
        meshes are defined for each grid cell.

:::: {#setup-for-3d-scene .section}
# Setup for 3D scene

The following steps show a basic setup for minimal viable navigation in
3D. It uses the NavigationServer3D and a NavigationAgent3D for path
movement.

1.  Add a NavigationRegion3D Node to the scene.

2.  Click on the region node and add a new
    :ref:\`NavigationMesh\<class_NavigationMesh\>\` Resource to the
    region node.

    ![](../tutorials/img/nav_3d_min_setup_step1.png)

3.  Add a new MeshInstance3D node as a child of the region node.

4.  Select the MeshInstance3D node and add a new PlaneMesh and increase
    the xy size to 10.

5.  Select the region node again and press the \"Bake Navmesh\" button
    on the top bar.

    ![](../tutorials/img/nav_3d_min_setup_step2.png)

6.  Now a transparent navigation mesh appears that hovers some distance
    on top of the PlaneMesh.

    ![](../tutorials/img/nav_3d_min_setup_step3.png)

7.  Add a CharacterBody3D node in the scene with a basic collision shape
    and some mesh for visuals.

8.  Add a NavigationAgent3D node below the character node.

    ![](../tutorials/img/nav_3d_min_setup_step4.webp)

9.  Add a script to the CharacterBody3D node with the following content.
    We make sure to set a movement target after the scene has fully
    loaded and the NavigationServer had time to sync. Also, add a
    Camera3D and some light and environment to see something.

::: {.admonition .note}
Note

On the first frame the NavigationServer map has not synchronized region
data and any path query will return empty. Wait for the NavigationServer
synchronization by awaiting one frame in the script.
:::
::::
:::::
