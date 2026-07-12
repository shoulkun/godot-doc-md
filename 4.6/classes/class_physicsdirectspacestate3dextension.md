::::::::::::::: document
  ------------- ------
  github_url:   hide
  ------------- ------

:::::::::::::: {#physicsdirectspacestate3dextension .section}
[]{#class-physicsdirectspacestate3dextension}

# PhysicsDirectSpaceState3DExtension

**Inherits:**
:ref:\`PhysicsDirectSpaceState3D\<class_PhysicsDirectSpaceState3D\>\`
**\<** :ref:\`Object\<class_Object\>\`

Provides virtual methods that can be overridden to create custom
:ref:\`PhysicsDirectSpaceState3D\<class_PhysicsDirectSpaceState3D\>\`
implementations.

::: {#description .classref-introduction-group .section}
## Description

This class extends
:ref:\`PhysicsDirectSpaceState3D\<class_PhysicsDirectSpaceState3D\>\` by
providing additional virtual methods that can be overridden. When these
methods are overridden, they will be called instead of the internal
methods of the physics server.

Intended for use with GDExtension to create custom implementations of
:ref:\`PhysicsDirectSpaceState3D\<class_PhysicsDirectSpaceState3D\>\`.
:::

::: {#methods .classref-reftable-group .section}
## Methods

  ----------------------------------- ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------
  :ref:\`bool\<class_bool\>\`         :ref:\`_cast_motion\<class_PhysicsDirectSpaceState3DExtension_private_method__cast_motion\>\`(shape_rid: :ref:\`RID\<class_RID\>\`, transform: :ref:\`Transform3D\<class_Transform3D\>\`, motion: :ref:\`Vector3\<class_Vector3\>\`, margin: :ref:\`float\<class_float\>\`, collision_mask: :ref:\`int\<class_int\>\`, collide_with_bodies: :ref:\`bool\<class_bool\>\`, collide_with_areas: :ref:\`bool\<class_bool\>\`, closest_safe: `float*`{.docutils .literal}, closest_unsafe: `float*`{.docutils .literal}, info: `PhysicsServer3DExtensionShapeRestInfo*`{.docutils .literal}) \|virtual\| \|required\|
  :ref:\`bool\<class_bool\>\`         :ref:\`_collide_shape\<class_PhysicsDirectSpaceState3DExtension_private_method__collide_shape\>\`(shape_rid: :ref:\`RID\<class_RID\>\`, transform: :ref:\`Transform3D\<class_Transform3D\>\`, motion: :ref:\`Vector3\<class_Vector3\>\`, margin: :ref:\`float\<class_float\>\`, collision_mask: :ref:\`int\<class_int\>\`, collide_with_bodies: :ref:\`bool\<class_bool\>\`, collide_with_areas: :ref:\`bool\<class_bool\>\`, results: `void*`{.docutils .literal}, max_results: :ref:\`int\<class_int\>\`, result_count: `int32_t*`{.docutils .literal}) \|virtual\| \|required\|
  :ref:\`Vector3\<class_Vector3\>\`   :ref:\`_get_closest_point_to_object_volume\<class_PhysicsDirectSpaceState3DExtension_private_method__get_closest_point_to_object_volume\>\`(object: :ref:\`RID\<class_RID\>\`, point: :ref:\`Vector3\<class_Vector3\>\`) \|virtual\| \|required\| \|const\|
  :ref:\`int\<class_int\>\`           :ref:\`_intersect_point\<class_PhysicsDirectSpaceState3DExtension_private_method__intersect_point\>\`(position: :ref:\`Vector3\<class_Vector3\>\`, collision_mask: :ref:\`int\<class_int\>\`, collide_with_bodies: :ref:\`bool\<class_bool\>\`, collide_with_areas: :ref:\`bool\<class_bool\>\`, results: `PhysicsServer3DExtensionShapeResult*`{.docutils .literal}, max_results: :ref:\`int\<class_int\>\`) \|virtual\| \|required\|
  :ref:\`bool\<class_bool\>\`         :ref:\`_intersect_ray\<class_PhysicsDirectSpaceState3DExtension_private_method__intersect_ray\>\`(from: :ref:\`Vector3\<class_Vector3\>\`, to: :ref:\`Vector3\<class_Vector3\>\`, collision_mask: :ref:\`int\<class_int\>\`, collide_with_bodies: :ref:\`bool\<class_bool\>\`, collide_with_areas: :ref:\`bool\<class_bool\>\`, hit_from_inside: :ref:\`bool\<class_bool\>\`, hit_back_faces: :ref:\`bool\<class_bool\>\`, pick_ray: :ref:\`bool\<class_bool\>\`, result: `PhysicsServer3DExtensionRayResult*`{.docutils .literal}) \|virtual\| \|required\|
  :ref:\`int\<class_int\>\`           :ref:\`_intersect_shape\<class_PhysicsDirectSpaceState3DExtension_private_method__intersect_shape\>\`(shape_rid: :ref:\`RID\<class_RID\>\`, transform: :ref:\`Transform3D\<class_Transform3D\>\`, motion: :ref:\`Vector3\<class_Vector3\>\`, margin: :ref:\`float\<class_float\>\`, collision_mask: :ref:\`int\<class_int\>\`, collide_with_bodies: :ref:\`bool\<class_bool\>\`, collide_with_areas: :ref:\`bool\<class_bool\>\`, result_count: `PhysicsServer3DExtensionShapeResult*`{.docutils .literal}, max_results: :ref:\`int\<class_int\>\`) \|virtual\| \|required\|
  :ref:\`bool\<class_bool\>\`         :ref:\`_rest_info\<class_PhysicsDirectSpaceState3DExtension_private_method__rest_info\>\`(shape_rid: :ref:\`RID\<class_RID\>\`, transform: :ref:\`Transform3D\<class_Transform3D\>\`, motion: :ref:\`Vector3\<class_Vector3\>\`, margin: :ref:\`float\<class_float\>\`, collision_mask: :ref:\`int\<class_int\>\`, collide_with_bodies: :ref:\`bool\<class_bool\>\`, collide_with_areas: :ref:\`bool\<class_bool\>\`, rest_info: `PhysicsServer3DExtensionShapeRestInfo*`{.docutils .literal}) \|virtual\| \|required\|
  :ref:\`bool\<class_bool\>\`         :ref:\`is_body_excluded_from_query\<class_PhysicsDirectSpaceState3DExtension_method_is_body_excluded_from_query\>\`(body: :ref:\`RID\<class_RID\>\`) \|const\|
  ----------------------------------- ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------
:::

------------------------------------------------------------------------

::::::::::: {#method-descriptions .classref-descriptions-group .section}
## Method Descriptions

:ref:\`bool\<class_bool\>\` **_cast_motion**(shape_rid:
:ref:\`RID\<class_RID\>\`, transform:
:ref:\`Transform3D\<class_Transform3D\>\`, motion:
:ref:\`Vector3\<class_Vector3\>\`, margin:
:ref:\`float\<class_float\>\`, collision_mask:
:ref:\`int\<class_int\>\`, collide_with_bodies:
:ref:\`bool\<class_bool\>\`, collide_with_areas:
:ref:\`bool\<class_bool\>\`, closest_safe: `float*`{.docutils .literal},
closest_unsafe: `float*`{.docutils .literal}, info:
`PhysicsServer3DExtensionShapeRestInfo*`{.docutils .literal})
\|virtual\| \|required\|
:ref:\`🔗\<class_PhysicsDirectSpaceState3DExtension_private_method__cast_motion\>\`

::: {.contribute .docutils .container}
There is currently no description for this method. Please help us by
[contributing
one](https://contributing.godotengine.org/en/latest/documentation/class_reference.html){.reference
.external}!
:::

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **_collide_shape**(shape_rid:
:ref:\`RID\<class_RID\>\`, transform:
:ref:\`Transform3D\<class_Transform3D\>\`, motion:
:ref:\`Vector3\<class_Vector3\>\`, margin:
:ref:\`float\<class_float\>\`, collision_mask:
:ref:\`int\<class_int\>\`, collide_with_bodies:
:ref:\`bool\<class_bool\>\`, collide_with_areas:
:ref:\`bool\<class_bool\>\`, results: `void*`{.docutils .literal},
max_results: :ref:\`int\<class_int\>\`, result_count:
`int32_t*`{.docutils .literal}) \|virtual\| \|required\|
:ref:\`🔗\<class_PhysicsDirectSpaceState3DExtension_private_method__collide_shape\>\`

::: {.contribute .docutils .container}
There is currently no description for this method. Please help us by
[contributing
one](https://contributing.godotengine.org/en/latest/documentation/class_reference.html){.reference
.external}!
:::

------------------------------------------------------------------------

:ref:\`Vector3\<class_Vector3\>\`
**_get_closest_point_to_object_volume**(object:
:ref:\`RID\<class_RID\>\`, point: :ref:\`Vector3\<class_Vector3\>\`)
\|virtual\| \|required\| \|const\|
:ref:\`🔗\<class_PhysicsDirectSpaceState3DExtension_private_method__get_closest_point_to_object_volume\>\`

::: {.contribute .docutils .container}
There is currently no description for this method. Please help us by
[contributing
one](https://contributing.godotengine.org/en/latest/documentation/class_reference.html){.reference
.external}!
:::

------------------------------------------------------------------------

:ref:\`int\<class_int\>\` **_intersect_point**(position:
:ref:\`Vector3\<class_Vector3\>\`, collision_mask:
:ref:\`int\<class_int\>\`, collide_with_bodies:
:ref:\`bool\<class_bool\>\`, collide_with_areas:
:ref:\`bool\<class_bool\>\`, results:
`PhysicsServer3DExtensionShapeResult*`{.docutils .literal}, max_results:
:ref:\`int\<class_int\>\`) \|virtual\| \|required\|
:ref:\`🔗\<class_PhysicsDirectSpaceState3DExtension_private_method__intersect_point\>\`

::: {.contribute .docutils .container}
There is currently no description for this method. Please help us by
[contributing
one](https://contributing.godotengine.org/en/latest/documentation/class_reference.html){.reference
.external}!
:::

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **_intersect_ray**(from:
:ref:\`Vector3\<class_Vector3\>\`, to:
:ref:\`Vector3\<class_Vector3\>\`, collision_mask:
:ref:\`int\<class_int\>\`, collide_with_bodies:
:ref:\`bool\<class_bool\>\`, collide_with_areas:
:ref:\`bool\<class_bool\>\`, hit_from_inside:
:ref:\`bool\<class_bool\>\`, hit_back_faces:
:ref:\`bool\<class_bool\>\`, pick_ray: :ref:\`bool\<class_bool\>\`,
result: `PhysicsServer3DExtensionRayResult*`{.docutils .literal})
\|virtual\| \|required\|
:ref:\`🔗\<class_PhysicsDirectSpaceState3DExtension_private_method__intersect_ray\>\`

::: {.contribute .docutils .container}
There is currently no description for this method. Please help us by
[contributing
one](https://contributing.godotengine.org/en/latest/documentation/class_reference.html){.reference
.external}!
:::

------------------------------------------------------------------------

:ref:\`int\<class_int\>\` **_intersect_shape**(shape_rid:
:ref:\`RID\<class_RID\>\`, transform:
:ref:\`Transform3D\<class_Transform3D\>\`, motion:
:ref:\`Vector3\<class_Vector3\>\`, margin:
:ref:\`float\<class_float\>\`, collision_mask:
:ref:\`int\<class_int\>\`, collide_with_bodies:
:ref:\`bool\<class_bool\>\`, collide_with_areas:
:ref:\`bool\<class_bool\>\`, result_count:
`PhysicsServer3DExtensionShapeResult*`{.docutils .literal}, max_results:
:ref:\`int\<class_int\>\`) \|virtual\| \|required\|
:ref:\`🔗\<class_PhysicsDirectSpaceState3DExtension_private_method__intersect_shape\>\`

::: {.contribute .docutils .container}
There is currently no description for this method. Please help us by
[contributing
one](https://contributing.godotengine.org/en/latest/documentation/class_reference.html){.reference
.external}!
:::

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **_rest_info**(shape_rid:
:ref:\`RID\<class_RID\>\`, transform:
:ref:\`Transform3D\<class_Transform3D\>\`, motion:
:ref:\`Vector3\<class_Vector3\>\`, margin:
:ref:\`float\<class_float\>\`, collision_mask:
:ref:\`int\<class_int\>\`, collide_with_bodies:
:ref:\`bool\<class_bool\>\`, collide_with_areas:
:ref:\`bool\<class_bool\>\`, rest_info:
`PhysicsServer3DExtensionShapeRestInfo*`{.docutils .literal})
\|virtual\| \|required\|
:ref:\`🔗\<class_PhysicsDirectSpaceState3DExtension_private_method__rest_info\>\`

::: {.contribute .docutils .container}
There is currently no description for this method. Please help us by
[contributing
one](https://contributing.godotengine.org/en/latest/documentation/class_reference.html){.reference
.external}!
:::

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **is_body_excluded_from_query**(body:
:ref:\`RID\<class_RID\>\`) \|const\|
:ref:\`🔗\<class_PhysicsDirectSpaceState3DExtension_method_is_body_excluded_from_query\>\`

::: {.contribute .docutils .container}
There is currently no description for this method. Please help us by
[contributing
one](https://contributing.godotengine.org/en/latest/documentation/class_reference.html){.reference
.external}!
:::
:::::::::::
::::::::::::::
:::::::::::::::
