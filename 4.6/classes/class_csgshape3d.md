::::::::::: document
  ------------- ------
  github_url:   hide
  ------------- ------

:::::::::: {#csgshape3d .section}
[]{#class-csgshape3d}

# CSGShape3D

**Inherits:** :ref:\`GeometryInstance3D\<class_GeometryInstance3D\>\`
**\<** :ref:\`VisualInstance3D\<class_VisualInstance3D\>\` **\<**
:ref:\`Node3D\<class_Node3D\>\` **\<** :ref:\`Node\<class_Node\>\`
**\<** :ref:\`Object\<class_Object\>\`

**Inherited By:** :ref:\`CSGCombiner3D\<class_CSGCombiner3D\>\`,
:ref:\`CSGPrimitive3D\<class_CSGPrimitive3D\>\`

The CSG base class.

::: {#description .classref-introduction-group .section}
## Description

This is the CSG base class that provides CSG operation support to the
various CSG nodes in Godot.

**Performance:** CSG nodes are only intended for prototyping as they
have a significant CPU performance cost. Consider baking final CSG
operation results into static geometry that replaces the CSG nodes.

Individual CSG root node results can be baked to nodes with static
resources with the editor menu that appears when a CSG root node is
selected.

Individual CSG root nodes can also be baked to static resources with
scripts by calling
:ref:\`bake_static_mesh()\<class_CSGShape3D_method_bake_static_mesh\>\`
for the visual mesh or
:ref:\`bake_collision_shape()\<class_CSGShape3D_method_bake_collision_shape\>\`
for the physics collision.

Entire scenes of CSG nodes can be baked to static geometry and exported
with the editor glTF scene exporter: **Scene \> Export As\... \> glTF
2.0 Scene\...**
:::

::: {#tutorials .classref-introduction-group .section}
## Tutorials

- :doc:\`Prototyping levels with CSG \<../tutorials/3d/csg_tools\>\`
:::

::: {#properties .classref-reftable-group .section}
## Properties

  ------------------------------------------------- ----------------------------------------------------------------------------- -----------------------------
  :ref:\`bool\<class_bool\>\`                       :ref:\`calculate_tangents\<class_CSGShape3D_property_calculate_tangents\>\`   `true`{.docutils .literal}
  :ref:\`int\<class_int\>\`                         :ref:\`collision_layer\<class_CSGShape3D_property_collision_layer\>\`         `1`{.docutils .literal}
  :ref:\`int\<class_int\>\`                         :ref:\`collision_mask\<class_CSGShape3D_property_collision_mask\>\`           `1`{.docutils .literal}
  :ref:\`float\<class_float\>\`                     :ref:\`collision_priority\<class_CSGShape3D_property_collision_priority\>\`   `1.0`{.docutils .literal}
  :ref:\`Operation\<enum_CSGShape3D_Operation\>\`   :ref:\`operation\<class_CSGShape3D_property_operation\>\`                     `0`{.docutils .literal}
  :ref:\`float\<class_float\>\`                     :ref:\`snap\<class_CSGShape3D_property_snap\>\`                                
  :ref:\`bool\<class_bool\>\`                       :ref:\`use_collision\<class_CSGShape3D_property_use_collision\>\`             `false`{.docutils .literal}
  ------------------------------------------------- ----------------------------------------------------------------------------- -----------------------------
:::

::: {#methods .classref-reftable-group .section}
## Methods

  --------------------------------------------------------------- ----------------------------------------------------------------------------------------------------------------------------------------------------------------------
  :ref:\`ConcavePolygonShape3D\<class_ConcavePolygonShape3D\>\`   :ref:\`bake_collision_shape\<class_CSGShape3D_method_bake_collision_shape\>\`()
  :ref:\`ArrayMesh\<class_ArrayMesh\>\`                           :ref:\`bake_static_mesh\<class_CSGShape3D_method_bake_static_mesh\>\`()
  :ref:\`bool\<class_bool\>\`                                     :ref:\`get_collision_layer_value\<class_CSGShape3D_method_get_collision_layer_value\>\`(layer_number: :ref:\`int\<class_int\>\`) \|const\|
  :ref:\`bool\<class_bool\>\`                                     :ref:\`get_collision_mask_value\<class_CSGShape3D_method_get_collision_mask_value\>\`(layer_number: :ref:\`int\<class_int\>\`) \|const\|
  :ref:\`Array\<class_Array\>\`                                   :ref:\`get_meshes\<class_CSGShape3D_method_get_meshes\>\`() \|const\|
  :ref:\`bool\<class_bool\>\`                                     :ref:\`is_root_shape\<class_CSGShape3D_method_is_root_shape\>\`() \|const\|
  \|void\|                                                        :ref:\`set_collision_layer_value\<class_CSGShape3D_method_set_collision_layer_value\>\`(layer_number: :ref:\`int\<class_int\>\`, value: :ref:\`bool\<class_bool\>\`)
  \|void\|                                                        :ref:\`set_collision_mask_value\<class_CSGShape3D_method_set_collision_mask_value\>\`(layer_number: :ref:\`int\<class_int\>\`, value: :ref:\`bool\<class_bool\>\`)
  --------------------------------------------------------------- ----------------------------------------------------------------------------------------------------------------------------------------------------------------------
:::

------------------------------------------------------------------------

::: {#enumerations .classref-descriptions-group .section}
## Enumerations

enum **Operation**: :ref:\`🔗\<enum_CSGShape3D_Operation\>\`

:ref:\`Operation\<enum_CSGShape3D_Operation\>\` **OPERATION_UNION** =
`0`{.docutils .literal}

Geometry of both primitives is merged, intersecting geometry is removed.

:ref:\`Operation\<enum_CSGShape3D_Operation\>\`
**OPERATION_INTERSECTION** = `1`{.docutils .literal}

Only intersecting geometry remains, the rest is removed.

:ref:\`Operation\<enum_CSGShape3D_Operation\>\`
**OPERATION_SUBTRACTION** = `2`{.docutils .literal}

The second shape is subtracted from the first, leaving a dent with its
shape.
:::

------------------------------------------------------------------------

::: {#property-descriptions .classref-descriptions-group .section}
## Property Descriptions

:ref:\`bool\<class_bool\>\` **calculate_tangents** = `true`{.docutils
.literal} :ref:\`🔗\<class_CSGShape3D_property_calculate_tangents\>\`

- \|void\| **set_calculate_tangents**(value:
  :ref:\`bool\<class_bool\>\`)
- :ref:\`bool\<class_bool\>\` **is_calculating_tangents**()

Calculate tangents for the CSG shape which allows the use of normal and
height maps. This is only applied on the root shape, this setting is
ignored on any child. Setting this to `false`{.docutils .literal} can
speed up shape generation slightly.

------------------------------------------------------------------------

:ref:\`int\<class_int\>\` **collision_layer** = `1`{.docutils .literal}
:ref:\`🔗\<class_CSGShape3D_property_collision_layer\>\`

- \|void\| **set_collision_layer**(value: :ref:\`int\<class_int\>\`)
- :ref:\`int\<class_int\>\` **get_collision_layer**()

The physics layers this area is in.

Collidable objects can exist in any of 32 different layers. These layers
work like a tagging system, and are not visual. A collidable can use
these layers to select with which objects it can collide, using the
collision_mask property.

A contact is detected if object A is in any of the layers that object B
scans, or object B is in any layer scanned by object A. See [Collision
layers and
masks](../tutorials/physics/physics_introduction.html#collision-layers-and-masks){.reference
.external} in the documentation for more information.

------------------------------------------------------------------------

:ref:\`int\<class_int\>\` **collision_mask** = `1`{.docutils .literal}
:ref:\`🔗\<class_CSGShape3D_property_collision_mask\>\`

- \|void\| **set_collision_mask**(value: :ref:\`int\<class_int\>\`)
- :ref:\`int\<class_int\>\` **get_collision_mask**()

The physics layers this CSG shape scans for collisions. Only effective
if :ref:\`use_collision\<class_CSGShape3D_property_use_collision\>\` is
`true`{.docutils .literal}. See [Collision layers and
masks](../tutorials/physics/physics_introduction.html#collision-layers-and-masks){.reference
.external} in the documentation for more information.

------------------------------------------------------------------------

:ref:\`float\<class_float\>\` **collision_priority** = `1.0`{.docutils
.literal} :ref:\`🔗\<class_CSGShape3D_property_collision_priority\>\`

- \|void\| **set_collision_priority**(value:
  :ref:\`float\<class_float\>\`)
- :ref:\`float\<class_float\>\` **get_collision_priority**()

The priority used to solve colliding when occurring penetration. Only
effective if
:ref:\`use_collision\<class_CSGShape3D_property_use_collision\>\` is
`true`{.docutils .literal}. The higher the priority is, the lower the
penetration into the object will be. This can for example be used to
prevent the player from breaking through the boundaries of a level.

------------------------------------------------------------------------

:ref:\`Operation\<enum_CSGShape3D_Operation\>\` **operation** =
`0`{.docutils .literal}
:ref:\`🔗\<class_CSGShape3D_property_operation\>\`

- \|void\| **set_operation**(value:
  :ref:\`Operation\<enum_CSGShape3D_Operation\>\`)
- :ref:\`Operation\<enum_CSGShape3D_Operation\>\` **get_operation**()

The operation that is performed on this shape. This is ignored for the
first CSG child node as the operation is between this node and the
previous child of this nodes parent.

------------------------------------------------------------------------

:ref:\`float\<class_float\>\` **snap**
:ref:\`🔗\<class_CSGShape3D_property_snap\>\`

- \|void\| **set_snap**(value: :ref:\`float\<class_float\>\`)
- :ref:\`float\<class_float\>\` **get_snap**()

**Deprecated:** The CSG library no longer uses snapping.

This property does nothing.

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **use_collision** = `false`{.docutils
.literal} :ref:\`🔗\<class_CSGShape3D_property_use_collision\>\`

- \|void\| **set_use_collision**(value: :ref:\`bool\<class_bool\>\`)
- :ref:\`bool\<class_bool\>\` **is_using_collision**()

Adds a collision shape to the physics engine for our CSG shape. This
will always act like a static body. Note that the collision shape is
still active even if the CSG shape itself is hidden. See also
:ref:\`collision_mask\<class_CSGShape3D_property_collision_mask\>\` and
:ref:\`collision_priority\<class_CSGShape3D_property_collision_priority\>\`.
:::

------------------------------------------------------------------------

::: {#method-descriptions .classref-descriptions-group .section}
## Method Descriptions

:ref:\`ConcavePolygonShape3D\<class_ConcavePolygonShape3D\>\`
**bake_collision_shape**()
:ref:\`🔗\<class_CSGShape3D_method_bake_collision_shape\>\`

Returns a baked physics
:ref:\`ConcavePolygonShape3D\<class_ConcavePolygonShape3D\>\` of this
node\'s CSG operation result. Returns an empty shape if the node is not
a CSG root node or has no valid geometry.

**Performance:** If the CSG operation results in a very detailed
geometry with many faces physics performance will be very slow. Concave
shapes should in general only be used for static level geometry and not
with dynamic objects that are moving.

**Note:** CSG mesh data updates are deferred, which means they are
updated with a delay of one rendered frame. To avoid getting an empty
shape or outdated mesh data, make sure to call `await `{.docutils
.literal}[`get_tree().process_frame`{.docutils .literal}](.pre) before
using
:ref:\`bake_collision_shape()\<class_CSGShape3D_method_bake_collision_shape\>\`
in :ref:\`Node._ready()\<class_Node_private_method__ready\>\` or
after changing properties on the **CSGShape3D**.

------------------------------------------------------------------------

:ref:\`ArrayMesh\<class_ArrayMesh\>\` **bake_static_mesh**()
:ref:\`🔗\<class_CSGShape3D_method_bake_static_mesh\>\`

Returns a baked static :ref:\`ArrayMesh\<class_ArrayMesh\>\` of this
node\'s CSG operation result. Materials from involved CSG nodes are
added as extra mesh surfaces. Returns an empty mesh if the node is not a
CSG root node or has no valid geometry.

**Note:** CSG mesh data updates are deferred, which means they are
updated with a delay of one rendered frame. To avoid getting an empty
mesh or outdated mesh data, make sure to call `await `{.docutils
.literal}[`get_tree().process_frame`{.docutils .literal}](.pre) before
using
:ref:\`bake_static_mesh()\<class_CSGShape3D_method_bake_static_mesh\>\`
in :ref:\`Node._ready()\<class_Node_private_method__ready\>\` or
after changing properties on the **CSGShape3D**.

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **get_collision_layer_value**(layer_number:
:ref:\`int\<class_int\>\`) \|const\|
:ref:\`🔗\<class_CSGShape3D_method_get_collision_layer_value\>\`

Returns whether or not the specified layer of the
:ref:\`collision_layer\<class_CSGShape3D_property_collision_layer\>\` is
enabled, given a `layer_number`{.docutils .literal} between 1 and 32.

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **get_collision_mask_value**(layer_number:
:ref:\`int\<class_int\>\`) \|const\|
:ref:\`🔗\<class_CSGShape3D_method_get_collision_mask_value\>\`

Returns whether or not the specified layer of the
:ref:\`collision_mask\<class_CSGShape3D_property_collision_mask\>\` is
enabled, given a `layer_number`{.docutils .literal} between 1 and 32.

------------------------------------------------------------------------

:ref:\`Array\<class_Array\>\` **get_meshes**() \|const\|
:ref:\`🔗\<class_CSGShape3D_method_get_meshes\>\`

Returns an :ref:\`Array\<class_Array\>\` with two elements, the first is
the :ref:\`Transform3D\<class_Transform3D\>\` of this node and the
second is the root :ref:\`Mesh\<class_Mesh\>\` of this node. Only works
when this node is the root shape.

**Note:** CSG mesh data updates are deferred, which means they are
updated with a delay of one rendered frame. To avoid getting an empty
shape or outdated mesh data, make sure to call `await `{.docutils
.literal}[`get_tree().process_frame`{.docutils .literal}](.pre) before
using :ref:\`get_meshes()\<class_CSGShape3D_method_get_meshes\>\` in
:ref:\`Node._ready()\<class_Node_private_method__ready\>\` or after
changing properties on the **CSGShape3D**.

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **is_root_shape**() \|const\|
:ref:\`🔗\<class_CSGShape3D_method_is_root_shape\>\`

Returns `true`{.docutils .literal} if this is a root shape and is thus
the object that is rendered.

------------------------------------------------------------------------

\|void\| **set_collision_layer_value**(layer_number:
:ref:\`int\<class_int\>\`, value: :ref:\`bool\<class_bool\>\`)
:ref:\`🔗\<class_CSGShape3D_method_set_collision_layer_value\>\`

Based on `value`{.docutils .literal}, enables or disables the specified
layer in the
:ref:\`collision_layer\<class_CSGShape3D_property_collision_layer\>\`,
given a `layer_number`{.docutils .literal} between 1 and 32.

------------------------------------------------------------------------

\|void\| **set_collision_mask_value**(layer_number:
:ref:\`int\<class_int\>\`, value: :ref:\`bool\<class_bool\>\`)
:ref:\`🔗\<class_CSGShape3D_method_set_collision_mask_value\>\`

Based on `value`{.docutils .literal}, enables or disables the specified
layer in the
:ref:\`collision_mask\<class_CSGShape3D_property_collision_mask\>\`,
given a `layer_number`{.docutils .literal} between 1 and 32.
:::
::::::::::
:::::::::::
