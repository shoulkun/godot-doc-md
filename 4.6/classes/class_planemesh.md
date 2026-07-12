:::::::: document
  ------------- ------
  github_url:   hide
  ------------- ------

::::::: {#planemesh .section}
[]{#class-planemesh}

# PlaneMesh

**Inherits:** :ref:\`PrimitiveMesh\<class_PrimitiveMesh\>\` **\<**
:ref:\`Mesh\<class_Mesh\>\` **\<** :ref:\`Resource\<class_Resource\>\`
**\<** :ref:\`RefCounted\<class_RefCounted\>\` **\<**
:ref:\`Object\<class_Object\>\`

**Inherited By:** :ref:\`QuadMesh\<class_QuadMesh\>\`

Class representing a planar
:ref:\`PrimitiveMesh\<class_PrimitiveMesh\>\`.

::: {#description .classref-introduction-group .section}
## Description

Class representing a planar
:ref:\`PrimitiveMesh\<class_PrimitiveMesh\>\`. This flat mesh does not
have a thickness. By default, this mesh is aligned on the X and Z axes;
this default rotation isn\'t suited for use with billboarded materials.
For billboarded materials, change
:ref:\`orientation\<class_PlaneMesh_property_orientation\>\` to
:ref:\`FACE_Z\<class_PlaneMesh_constant_FACE_Z\>\`.

**Note:** When using a large textured **PlaneMesh** (e.g. as a floor),
you may stumble upon UV jittering issues depending on the camera angle.
To solve this, increase
:ref:\`subdivide_depth\<class_PlaneMesh_property_subdivide_depth\>\` and
:ref:\`subdivide_width\<class_PlaneMesh_property_subdivide_width\>\`
until you no longer notice UV jittering.
:::

::: {#properties .classref-reftable-group .section}
## Properties

  ---------------------------------------------------- ---------------------------------------------------------------------- ----------------------------------------
  :ref:\`Vector3\<class_Vector3\>\`                    :ref:\`center_offset\<class_PlaneMesh_property_center_offset\>\`       `Vector3(0, 0, 0)`{.docutils .literal}
  :ref:\`Orientation\<enum_PlaneMesh_Orientation\>\`   :ref:\`orientation\<class_PlaneMesh_property_orientation\>\`           `1`{.docutils .literal}
  :ref:\`Vector2\<class_Vector2\>\`                    :ref:\`size\<class_PlaneMesh_property_size\>\`                         `Vector2(2, 2)`{.docutils .literal}
  :ref:\`int\<class_int\>\`                            :ref:\`subdivide_depth\<class_PlaneMesh_property_subdivide_depth\>\`   `0`{.docutils .literal}
  :ref:\`int\<class_int\>\`                            :ref:\`subdivide_width\<class_PlaneMesh_property_subdivide_width\>\`   `0`{.docutils .literal}
  ---------------------------------------------------- ---------------------------------------------------------------------- ----------------------------------------
:::

------------------------------------------------------------------------

::: {#enumerations .classref-descriptions-group .section}
## Enumerations

enum **Orientation**: :ref:\`🔗\<enum_PlaneMesh_Orientation\>\`

:ref:\`Orientation\<enum_PlaneMesh_Orientation\>\` **FACE_X** =
`0`{.docutils .literal}

**PlaneMesh** will face the positive X-axis.

:ref:\`Orientation\<enum_PlaneMesh_Orientation\>\` **FACE_Y** =
`1`{.docutils .literal}

**PlaneMesh** will face the positive Y-axis. This matches the behavior
of the **PlaneMesh** in Godot 3.x.

:ref:\`Orientation\<enum_PlaneMesh_Orientation\>\` **FACE_Z** =
`2`{.docutils .literal}

**PlaneMesh** will face the positive Z-axis. This matches the behavior
of the QuadMesh in Godot 3.x.
:::

------------------------------------------------------------------------

::: {#property-descriptions .classref-descriptions-group .section}
## Property Descriptions

:ref:\`Vector3\<class_Vector3\>\` **center_offset** =
`Vector3(0, 0, 0)`{.docutils .literal}
:ref:\`🔗\<class_PlaneMesh_property_center_offset\>\`

- \|void\| **set_center_offset**(value:
  :ref:\`Vector3\<class_Vector3\>\`)
- :ref:\`Vector3\<class_Vector3\>\` **get_center_offset**()

Offset of the generated plane. Useful for particles.

------------------------------------------------------------------------

:ref:\`Orientation\<enum_PlaneMesh_Orientation\>\` **orientation** =
`1`{.docutils .literal}
:ref:\`🔗\<class_PlaneMesh_property_orientation\>\`

- \|void\| **set_orientation**(value:
  :ref:\`Orientation\<enum_PlaneMesh_Orientation\>\`)
- :ref:\`Orientation\<enum_PlaneMesh_Orientation\>\`
  **get_orientation**()

Direction that the **PlaneMesh** is facing.

------------------------------------------------------------------------

:ref:\`Vector2\<class_Vector2\>\` **size** = `Vector2(2, 2)`{.docutils
.literal} :ref:\`🔗\<class_PlaneMesh_property_size\>\`

- \|void\| **set_size**(value: :ref:\`Vector2\<class_Vector2\>\`)
- :ref:\`Vector2\<class_Vector2\>\` **get_size**()

Size of the generated plane.

------------------------------------------------------------------------

:ref:\`int\<class_int\>\` **subdivide_depth** = `0`{.docutils .literal}
:ref:\`🔗\<class_PlaneMesh_property_subdivide_depth\>\`

- \|void\| **set_subdivide_depth**(value: :ref:\`int\<class_int\>\`)
- :ref:\`int\<class_int\>\` **get_subdivide_depth**()

Number of subdivision along the Z axis.

------------------------------------------------------------------------

:ref:\`int\<class_int\>\` **subdivide_width** = `0`{.docutils .literal}
:ref:\`🔗\<class_PlaneMesh_property_subdivide_width\>\`

- \|void\| **set_subdivide_width**(value: :ref:\`int\<class_int\>\`)
- :ref:\`int\<class_int\>\` **get_subdivide_width**()

Number of subdivision along the X axis.
:::
:::::::
::::::::
