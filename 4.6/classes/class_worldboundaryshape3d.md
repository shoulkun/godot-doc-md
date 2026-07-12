::::::: document
  ------------- ------
  github_url:   hide
  ------------- ------

:::::: {#worldboundaryshape3d .section}
[]{#class-worldboundaryshape3d}

# WorldBoundaryShape3D

**Inherits:** :ref:\`Shape3D\<class_Shape3D\>\` **\<**
:ref:\`Resource\<class_Resource\>\` **\<**
:ref:\`RefCounted\<class_RefCounted\>\` **\<**
:ref:\`Object\<class_Object\>\`

A 3D world boundary (half-space) shape used for physics collision.

::: {#description .classref-introduction-group .section}
## Description

A 3D world boundary shape, intended for use in physics.
**WorldBoundaryShape3D** works like an infinite plane that forces all
physics bodies to stay above it. The
:ref:\`plane\<class_WorldBoundaryShape3D_property_plane\>\`\'s normal
determines which direction is considered as \"above\" and in the editor,
the line over the plane represents this direction. It can for example be
used for endless flat floors.

**Note:** When the physics engine is set to **Jolt Physics** in the
project settings
(:ref:\`ProjectSettings.physics/3d/physics_engine\<class_ProjectSettings_property_physics/3d/physics_engine\>\`),
**WorldBoundaryShape3D** has a finite size (centered at the shape\'s
origin). It can be adjusted by changing
:ref:\`ProjectSettings.physics/jolt_physics_3d/limits/world_boundary_shape_size\<class_ProjectSettings_property_physics/jolt_physics_3d/limits/world_boundary_shape_size\>\`.
:::

::: {#properties .classref-reftable-group .section}
## Properties

  ------------------------------- ------------------------------------------------------------- -----------------------------------------
  :ref:\`Plane\<class_Plane\>\`   :ref:\`plane\<class_WorldBoundaryShape3D_property_plane\>\`   `Plane(0, 1, 0, 0)`{.docutils .literal}
  ------------------------------- ------------------------------------------------------------- -----------------------------------------
:::

------------------------------------------------------------------------

::: {#property-descriptions .classref-descriptions-group .section}
## Property Descriptions

:ref:\`Plane\<class_Plane\>\` **plane** = `Plane(0, 1, 0, 0)`{.docutils
.literal} :ref:\`🔗\<class_WorldBoundaryShape3D_property_plane\>\`

- \|void\| **set_plane**(value: :ref:\`Plane\<class_Plane\>\`)
- :ref:\`Plane\<class_Plane\>\` **get_plane**()

The :ref:\`Plane\<class_Plane\>\` used by the **WorldBoundaryShape3D**
for collision.
:::
::::::
:::::::
