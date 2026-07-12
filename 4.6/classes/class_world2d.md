:::::::: document
  ------------- ------
  github_url:   hide
  ------------- ------

::::::: {#world2d .section}
[]{#class-world2d}

# World2D

**Inherits:** :ref:\`Resource\<class_Resource\>\` **\<**
:ref:\`RefCounted\<class_RefCounted\>\` **\<**
:ref:\`Object\<class_Object\>\`

A resource that holds all components of a 2D world, such as a canvas and
a physics space.

::: {#description .classref-introduction-group .section}
## Description

Class that has everything pertaining to a 2D world: A physics space, a
canvas, and a sound space. 2D nodes register their resources into the
current 2D world.
:::

::: {#tutorials .classref-introduction-group .section}
## Tutorials

- :doc:\`Ray-casting \<../tutorials/physics/ray-casting\>\`
:::

::: {#properties .classref-reftable-group .section}
## Properties

  ----------------------------------------------------------------------- --------------------------------------------------------------------------
  :ref:\`RID\<class_RID\>\`                                               :ref:\`canvas\<class_World2D_property_canvas\>\`
  :ref:\`PhysicsDirectSpaceState2D\<class_PhysicsDirectSpaceState2D\>\`   :ref:\`direct_space_state\<class_World2D_property_direct_space_state\>\`
  :ref:\`RID\<class_RID\>\`                                               :ref:\`navigation_map\<class_World2D_property_navigation_map\>\`
  :ref:\`RID\<class_RID\>\`                                               :ref:\`space\<class_World2D_property_space\>\`
  ----------------------------------------------------------------------- --------------------------------------------------------------------------
:::

------------------------------------------------------------------------

::: {#property-descriptions .classref-descriptions-group .section}
## Property Descriptions

:ref:\`RID\<class_RID\>\` **canvas**
:ref:\`🔗\<class_World2D_property_canvas\>\`

- :ref:\`RID\<class_RID\>\` **get_canvas**()

The :ref:\`RID\<class_RID\>\` of this world\'s canvas resource. Used by
the :ref:\`RenderingServer\<class_RenderingServer\>\` for 2D drawing.

------------------------------------------------------------------------

:ref:\`PhysicsDirectSpaceState2D\<class_PhysicsDirectSpaceState2D\>\`
**direct_space_state**
:ref:\`🔗\<class_World2D_property_direct_space_state\>\`

- :ref:\`PhysicsDirectSpaceState2D\<class_PhysicsDirectSpaceState2D\>\`
  **get_direct_space_state**()

Direct access to the world\'s physics 2D space state. Used for querying
current and potential collisions. When using multi-threaded physics,
access is limited to
:ref:\`Node._physics_process()\<class_Node_private_method__physics_process\>\`
in the main thread.

------------------------------------------------------------------------

:ref:\`RID\<class_RID\>\` **navigation_map**
:ref:\`🔗\<class_World2D_property_navigation_map\>\`

- :ref:\`RID\<class_RID\>\` **get_navigation_map**()

The :ref:\`RID\<class_RID\>\` of this world\'s navigation map. Used by
the :ref:\`NavigationServer2D\<class_NavigationServer2D\>\`.

------------------------------------------------------------------------

:ref:\`RID\<class_RID\>\` **space**
:ref:\`🔗\<class_World2D_property_space\>\`

- :ref:\`RID\<class_RID\>\` **get_space**()

The :ref:\`RID\<class_RID\>\` of this world\'s physics space resource.
Used by the :ref:\`PhysicsServer2D\<class_PhysicsServer2D\>\` for 2D
physics, treating it as both a space and an area.
:::
:::::::
::::::::
