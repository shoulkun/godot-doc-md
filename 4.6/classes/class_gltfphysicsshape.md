:::::::::: document
  ------------- ------
  github_url:   hide
  ------------- ------

::::::::: {#gltfphysicsshape .section}
[]{#class-gltfphysicsshape}

# GLTFPhysicsShape

**Inherits:** :ref:\`Resource\<class_Resource\>\` **\<**
:ref:\`RefCounted\<class_RefCounted\>\` **\<**
:ref:\`Object\<class_Object\>\`

Represents a glTF physics shape.

::: {#description .classref-introduction-group .section}
## Description

Represents a physics shape as defined by the
`OMI_physics_shape`{.docutils .literal} or `OMI_collider`{.docutils
.literal} glTF extensions. This class is an intermediary between the
glTF data and Godot\'s nodes, and it\'s abstracted in a way that allows
adding support for different glTF physics extensions in the future.
:::

::: {#tutorials .classref-introduction-group .section}
## Tutorials

- :doc:\`Runtime file loading and saving
  \<../tutorials/io/runtime_file_loading_and_saving\>\`
- [OMI_physics_shape glTF
  extension](https://github.com/omigroup/gltf-extensions/tree/main/extensions/2.0/OMI_physics_shape){.reference
  .external}
- [OMI_collider glTF
  extension](https://github.com/omigroup/gltf-extensions/tree/main/extensions/2.0/Archived/OMI_collider){.reference
  .external}
:::

::: {#properties .classref-reftable-group .section}
## Properties

  --------------------------------------------- ------------------------------------------------------------------------- ----------------------------------------
  :ref:\`float\<class_float\>\`                 :ref:\`height\<class_GLTFPhysicsShape_property_height\>\`                 `2.0`{.docutils .literal}
  :ref:\`ImporterMesh\<class_ImporterMesh\>\`   :ref:\`importer_mesh\<class_GLTFPhysicsShape_property_importer_mesh\>\`    
  :ref:\`bool\<class_bool\>\`                   :ref:\`is_trigger\<class_GLTFPhysicsShape_property_is_trigger\>\`         `false`{.docutils .literal}
  :ref:\`int\<class_int\>\`                     :ref:\`mesh_index\<class_GLTFPhysicsShape_property_mesh_index\>\`         [`-1`{.docutils .literal}](.pre)
  :ref:\`float\<class_float\>\`                 :ref:\`radius\<class_GLTFPhysicsShape_property_radius\>\`                 `0.5`{.docutils .literal}
  :ref:\`String\<class_String\>\`               :ref:\`shape_type\<class_GLTFPhysicsShape_property_shape_type\>\`         `""`{.docutils .literal}
  :ref:\`Vector3\<class_Vector3\>\`             :ref:\`size\<class_GLTFPhysicsShape_property_size\>\`                     `Vector3(1, 1, 1)`{.docutils .literal}
  --------------------------------------------- ------------------------------------------------------------------------- ----------------------------------------
:::

::: {#methods .classref-reftable-group .section}
## Methods

  ----------------------------------------------------- -------------------------------------------------------------------------------------------------------------------------------------------
  :ref:\`GLTFPhysicsShape\<class_GLTFPhysicsShape\>\`   :ref:\`from_dictionary\<class_GLTFPhysicsShape_method_from_dictionary\>\`(dictionary: :ref:\`Dictionary\<class_Dictionary\>\`) \|static\|
  :ref:\`GLTFPhysicsShape\<class_GLTFPhysicsShape\>\`   :ref:\`from_node\<class_GLTFPhysicsShape_method_from_node\>\`(shape_node: :ref:\`CollisionShape3D\<class_CollisionShape3D\>\`) \|static\|
  :ref:\`GLTFPhysicsShape\<class_GLTFPhysicsShape\>\`   :ref:\`from_resource\<class_GLTFPhysicsShape_method_from_resource\>\`(shape_resource: :ref:\`Shape3D\<class_Shape3D\>\`) \|static\|
  :ref:\`Dictionary\<class_Dictionary\>\`               :ref:\`to_dictionary\<class_GLTFPhysicsShape_method_to_dictionary\>\`() \|const\|
  :ref:\`CollisionShape3D\<class_CollisionShape3D\>\`   :ref:\`to_node\<class_GLTFPhysicsShape_method_to_node\>\`(cache_shapes: :ref:\`bool\<class_bool\>\` = false)
  :ref:\`Shape3D\<class_Shape3D\>\`                     :ref:\`to_resource\<class_GLTFPhysicsShape_method_to_resource\>\`(cache_shapes: :ref:\`bool\<class_bool\>\` = false)
  ----------------------------------------------------- -------------------------------------------------------------------------------------------------------------------------------------------
:::

------------------------------------------------------------------------

::: {#property-descriptions .classref-descriptions-group .section}
## Property Descriptions

:ref:\`float\<class_float\>\` **height** = `2.0`{.docutils .literal}
:ref:\`🔗\<class_GLTFPhysicsShape_property_height\>\`

- \|void\| **set_height**(value: :ref:\`float\<class_float\>\`)
- :ref:\`float\<class_float\>\` **get_height**()

The height of the shape, in meters. This is only used when the shape
type is `"capsule"`{.docutils .literal} or `"cylinder"`{.docutils
.literal}. This value should not be negative, and for
`"capsule"`{.docutils .literal} it should be at least twice the radius.

------------------------------------------------------------------------

:ref:\`ImporterMesh\<class_ImporterMesh\>\` **importer_mesh**
:ref:\`🔗\<class_GLTFPhysicsShape_property_importer_mesh\>\`

- \|void\| **set_importer_mesh**(value:
  :ref:\`ImporterMesh\<class_ImporterMesh\>\`)
- :ref:\`ImporterMesh\<class_ImporterMesh\>\` **get_importer_mesh**()

The :ref:\`ImporterMesh\<class_ImporterMesh\>\` resource of the shape.
This is only used when the shape type is `"hull"`{.docutils .literal}
(convex hull) or `"trimesh"`{.docutils .literal} (concave trimesh).

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **is_trigger** = `false`{.docutils .literal}
:ref:\`🔗\<class_GLTFPhysicsShape_property_is_trigger\>\`

- \|void\| **set_is_trigger**(value: :ref:\`bool\<class_bool\>\`)
- :ref:\`bool\<class_bool\>\` **get_is_trigger**()

If `true`{.docutils .literal}, indicates that this shape is a trigger.
For Godot, this means that the shape should be a child of an
:ref:\`Area3D\<class_Area3D\>\` node.

This is the only variable not used in the
:ref:\`to_node()\<class_GLTFPhysicsShape_method_to_node\>\` method,
it\'s intended to be used alongside when deciding where to add the
generated node as a child.

------------------------------------------------------------------------

:ref:\`int\<class_int\>\` **mesh_index** = [`-1`{.docutils
.literal}](.pre)
:ref:\`🔗\<class_GLTFPhysicsShape_property_mesh_index\>\`

- \|void\| **set_mesh_index**(value: :ref:\`int\<class_int\>\`)
- :ref:\`int\<class_int\>\` **get_mesh_index**()

The index of the shape\'s mesh in the glTF file. This is only used when
the shape type is `"hull"`{.docutils .literal} (convex hull) or
`"trimesh"`{.docutils .literal} (concave trimesh).

------------------------------------------------------------------------

:ref:\`float\<class_float\>\` **radius** = `0.5`{.docutils .literal}
:ref:\`🔗\<class_GLTFPhysicsShape_property_radius\>\`

- \|void\| **set_radius**(value: :ref:\`float\<class_float\>\`)
- :ref:\`float\<class_float\>\` **get_radius**()

The radius of the shape, in meters. This is only used when the shape
type is `"capsule"`{.docutils .literal}, `"cylinder"`{.docutils
.literal}, or `"sphere"`{.docutils .literal}. This value should not be
negative.

------------------------------------------------------------------------

:ref:\`String\<class_String\>\` **shape_type** = `""`{.docutils
.literal} :ref:\`🔗\<class_GLTFPhysicsShape_property_shape_type\>\`

- \|void\| **set_shape_type**(value: :ref:\`String\<class_String\>\`)
- :ref:\`String\<class_String\>\` **get_shape_type**()

The type of shape this shape represents. Valid values are
`"box"`{.docutils .literal}, `"capsule"`{.docutils .literal},
`"cylinder"`{.docutils .literal}, `"sphere"`{.docutils .literal},
`"hull"`{.docutils .literal}, and `"trimesh"`{.docutils .literal}.

------------------------------------------------------------------------

:ref:\`Vector3\<class_Vector3\>\` **size** =
`Vector3(1, 1, 1)`{.docutils .literal}
:ref:\`🔗\<class_GLTFPhysicsShape_property_size\>\`

- \|void\| **set_size**(value: :ref:\`Vector3\<class_Vector3\>\`)
- :ref:\`Vector3\<class_Vector3\>\` **get_size**()

The size of the shape, in meters. This is only used when the shape type
is `"box"`{.docutils .literal}, and it represents the
`"diameter"`{.docutils .literal} of the box. This value should not be
negative.
:::

------------------------------------------------------------------------

::: {#method-descriptions .classref-descriptions-group .section}
## Method Descriptions

:ref:\`GLTFPhysicsShape\<class_GLTFPhysicsShape\>\`
**from_dictionary**(dictionary: :ref:\`Dictionary\<class_Dictionary\>\`)
\|static\| :ref:\`🔗\<class_GLTFPhysicsShape_method_from_dictionary\>\`

Creates a new GLTFPhysicsShape instance by parsing the given
:ref:\`Dictionary\<class_Dictionary\>\`.

------------------------------------------------------------------------

:ref:\`GLTFPhysicsShape\<class_GLTFPhysicsShape\>\`
**from_node**(shape_node:
:ref:\`CollisionShape3D\<class_CollisionShape3D\>\`) \|static\|
:ref:\`🔗\<class_GLTFPhysicsShape_method_from_node\>\`

Creates a new GLTFPhysicsShape instance from the given Godot
:ref:\`CollisionShape3D\<class_CollisionShape3D\>\` node.

------------------------------------------------------------------------

:ref:\`GLTFPhysicsShape\<class_GLTFPhysicsShape\>\`
**from_resource**(shape_resource: :ref:\`Shape3D\<class_Shape3D\>\`)
\|static\| :ref:\`🔗\<class_GLTFPhysicsShape_method_from_resource\>\`

Creates a new GLTFPhysicsShape instance from the given Godot
:ref:\`Shape3D\<class_Shape3D\>\` resource.

------------------------------------------------------------------------

:ref:\`Dictionary\<class_Dictionary\>\` **to_dictionary**() \|const\|
:ref:\`🔗\<class_GLTFPhysicsShape_method_to_dictionary\>\`

Serializes this GLTFPhysicsShape instance into a
:ref:\`Dictionary\<class_Dictionary\>\` in the format defined by
`OMI_physics_shape`{.docutils .literal}.

------------------------------------------------------------------------

:ref:\`CollisionShape3D\<class_CollisionShape3D\>\`
**to_node**(cache_shapes: :ref:\`bool\<class_bool\>\` = false)
:ref:\`🔗\<class_GLTFPhysicsShape_method_to_node\>\`

Converts this GLTFPhysicsShape instance into a Godot
:ref:\`CollisionShape3D\<class_CollisionShape3D\>\` node.

------------------------------------------------------------------------

:ref:\`Shape3D\<class_Shape3D\>\` **to_resource**(cache_shapes:
:ref:\`bool\<class_bool\>\` = false)
:ref:\`🔗\<class_GLTFPhysicsShape_method_to_resource\>\`

Converts this GLTFPhysicsShape instance into a Godot
:ref:\`Shape3D\<class_Shape3D\>\` resource.
:::
:::::::::
::::::::::
