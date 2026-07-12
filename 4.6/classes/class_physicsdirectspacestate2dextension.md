:::::::::::::: document
  ------------- ------
  github_url:   hide
  ------------- ------

::::::::::::: {#physicsdirectspacestate2dextension .section}
[]{#class-physicsdirectspacestate2dextension}

# PhysicsDirectSpaceState2DExtension

**Inherits:**
:ref:\`PhysicsDirectSpaceState2D\<class_PhysicsDirectSpaceState2D\>\`
**\<** :ref:\`Object\<class_Object\>\`

Provides virtual methods that can be overridden to create custom
:ref:\`PhysicsDirectSpaceState2D\<class_PhysicsDirectSpaceState2D\>\`
implementations.

::: {#description .classref-introduction-group .section}
## Description

This class extends
:ref:\`PhysicsDirectSpaceState2D\<class_PhysicsDirectSpaceState2D\>\` by
providing additional virtual methods that can be overridden. When these
methods are overridden, they will be called instead of the internal
methods of the physics server.

Intended for use with GDExtension to create custom implementations of
:ref:\`PhysicsDirectSpaceState2D\<class_PhysicsDirectSpaceState2D\>\`.
:::

::: {#methods .classref-reftable-group .section}
## Methods

  ----------------------------- ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------
  :ref:\`bool\<class_bool\>\`   :ref:\`_cast_motion\<class_PhysicsDirectSpaceState2DExtension_private_method__cast_motion\>\`(shape_rid: :ref:\`RID\<class_RID\>\`, transform: :ref:\`Transform2D\<class_Transform2D\>\`, motion: :ref:\`Vector2\<class_Vector2\>\`, margin: :ref:\`float\<class_float\>\`, collision_mask: :ref:\`int\<class_int\>\`, collide_with_bodies: :ref:\`bool\<class_bool\>\`, collide_with_areas: :ref:\`bool\<class_bool\>\`, closest_safe: `float*`{.docutils .literal}, closest_unsafe: `float*`{.docutils .literal}) \|virtual\| \|required\|
  :ref:\`bool\<class_bool\>\`   :ref:\`_collide_shape\<class_PhysicsDirectSpaceState2DExtension_private_method__collide_shape\>\`(shape_rid: :ref:\`RID\<class_RID\>\`, transform: :ref:\`Transform2D\<class_Transform2D\>\`, motion: :ref:\`Vector2\<class_Vector2\>\`, margin: :ref:\`float\<class_float\>\`, collision_mask: :ref:\`int\<class_int\>\`, collide_with_bodies: :ref:\`bool\<class_bool\>\`, collide_with_areas: :ref:\`bool\<class_bool\>\`, results: `void*`{.docutils .literal}, max_results: :ref:\`int\<class_int\>\`, result_count: `int32_t*`{.docutils .literal}) \|virtual\| \|required\|
  :ref:\`int\<class_int\>\`     :ref:\`_intersect_point\<class_PhysicsDirectSpaceState2DExtension_private_method__intersect_point\>\`(position: :ref:\`Vector2\<class_Vector2\>\`, canvas_instance_id: :ref:\`int\<class_int\>\`, collision_mask: :ref:\`int\<class_int\>\`, collide_with_bodies: :ref:\`bool\<class_bool\>\`, collide_with_areas: :ref:\`bool\<class_bool\>\`, results: `PhysicsServer2DExtensionShapeResult*`{.docutils .literal}, max_results: :ref:\`int\<class_int\>\`) \|virtual\| \|required\|
  :ref:\`bool\<class_bool\>\`   :ref:\`_intersect_ray\<class_PhysicsDirectSpaceState2DExtension_private_method__intersect_ray\>\`(from: :ref:\`Vector2\<class_Vector2\>\`, to: :ref:\`Vector2\<class_Vector2\>\`, collision_mask: :ref:\`int\<class_int\>\`, collide_with_bodies: :ref:\`bool\<class_bool\>\`, collide_with_areas: :ref:\`bool\<class_bool\>\`, hit_from_inside: :ref:\`bool\<class_bool\>\`, result: `PhysicsServer2DExtensionRayResult*`{.docutils .literal}) \|virtual\| \|required\|
  :ref:\`int\<class_int\>\`     :ref:\`_intersect_shape\<class_PhysicsDirectSpaceState2DExtension_private_method__intersect_shape\>\`(shape_rid: :ref:\`RID\<class_RID\>\`, transform: :ref:\`Transform2D\<class_Transform2D\>\`, motion: :ref:\`Vector2\<class_Vector2\>\`, margin: :ref:\`float\<class_float\>\`, collision_mask: :ref:\`int\<class_int\>\`, collide_with_bodies: :ref:\`bool\<class_bool\>\`, collide_with_areas: :ref:\`bool\<class_bool\>\`, result: `PhysicsServer2DExtensionShapeResult*`{.docutils .literal}, max_results: :ref:\`int\<class_int\>\`) \|virtual\| \|required\|
  :ref:\`bool\<class_bool\>\`   :ref:\`_rest_info\<class_PhysicsDirectSpaceState2DExtension_private_method__rest_info\>\`(shape_rid: :ref:\`RID\<class_RID\>\`, transform: :ref:\`Transform2D\<class_Transform2D\>\`, motion: :ref:\`Vector2\<class_Vector2\>\`, margin: :ref:\`float\<class_float\>\`, collision_mask: :ref:\`int\<class_int\>\`, collide_with_bodies: :ref:\`bool\<class_bool\>\`, collide_with_areas: :ref:\`bool\<class_bool\>\`, rest_info: `PhysicsServer2DExtensionShapeRestInfo*`{.docutils .literal}) \|virtual\| \|required\|
  :ref:\`bool\<class_bool\>\`   :ref:\`is_body_excluded_from_query\<class_PhysicsDirectSpaceState2DExtension_method_is_body_excluded_from_query\>\`(body: :ref:\`RID\<class_RID\>\`) \|const\|
  ----------------------------- ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------
:::

------------------------------------------------------------------------

:::::::::: {#method-descriptions .classref-descriptions-group .section}
## Method Descriptions

:ref:\`bool\<class_bool\>\` **_cast_motion**(shape_rid:
:ref:\`RID\<class_RID\>\`, transform:
:ref:\`Transform2D\<class_Transform2D\>\`, motion:
:ref:\`Vector2\<class_Vector2\>\`, margin:
:ref:\`float\<class_float\>\`, collision_mask:
:ref:\`int\<class_int\>\`, collide_with_bodies:
:ref:\`bool\<class_bool\>\`, collide_with_areas:
:ref:\`bool\<class_bool\>\`, closest_safe: `float*`{.docutils .literal},
closest_unsafe: `float*`{.docutils .literal}) \|virtual\| \|required\|
:ref:\`🔗\<class_PhysicsDirectSpaceState2DExtension_private_method__cast_motion\>\`

::: {.contribute .docutils .container}
There is currently no description for this method. Please help us by
[contributing
one](https://contributing.godotengine.org/en/latest/documentation/class_reference.html){.reference
.external}!
:::

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **_collide_shape**(shape_rid:
:ref:\`RID\<class_RID\>\`, transform:
:ref:\`Transform2D\<class_Transform2D\>\`, motion:
:ref:\`Vector2\<class_Vector2\>\`, margin:
:ref:\`float\<class_float\>\`, collision_mask:
:ref:\`int\<class_int\>\`, collide_with_bodies:
:ref:\`bool\<class_bool\>\`, collide_with_areas:
:ref:\`bool\<class_bool\>\`, results: `void*`{.docutils .literal},
max_results: :ref:\`int\<class_int\>\`, result_count:
`int32_t*`{.docutils .literal}) \|virtual\| \|required\|
:ref:\`🔗\<class_PhysicsDirectSpaceState2DExtension_private_method__collide_shape\>\`

::: {.contribute .docutils .container}
There is currently no description for this method. Please help us by
[contributing
one](https://contributing.godotengine.org/en/latest/documentation/class_reference.html){.reference
.external}!
:::

------------------------------------------------------------------------

:ref:\`int\<class_int\>\` **_intersect_point**(position:
:ref:\`Vector2\<class_Vector2\>\`, canvas_instance_id:
:ref:\`int\<class_int\>\`, collision_mask: :ref:\`int\<class_int\>\`,
collide_with_bodies: :ref:\`bool\<class_bool\>\`, collide_with_areas:
:ref:\`bool\<class_bool\>\`, results:
`PhysicsServer2DExtensionShapeResult*`{.docutils .literal}, max_results:
:ref:\`int\<class_int\>\`) \|virtual\| \|required\|
:ref:\`🔗\<class_PhysicsDirectSpaceState2DExtension_private_method__intersect_point\>\`

::: {.contribute .docutils .container}
There is currently no description for this method. Please help us by
[contributing
one](https://contributing.godotengine.org/en/latest/documentation/class_reference.html){.reference
.external}!
:::

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **_intersect_ray**(from:
:ref:\`Vector2\<class_Vector2\>\`, to:
:ref:\`Vector2\<class_Vector2\>\`, collision_mask:
:ref:\`int\<class_int\>\`, collide_with_bodies:
:ref:\`bool\<class_bool\>\`, collide_with_areas:
:ref:\`bool\<class_bool\>\`, hit_from_inside:
:ref:\`bool\<class_bool\>\`, result:
`PhysicsServer2DExtensionRayResult*`{.docutils .literal}) \|virtual\|
\|required\|
:ref:\`🔗\<class_PhysicsDirectSpaceState2DExtension_private_method__intersect_ray\>\`

::: {.contribute .docutils .container}
There is currently no description for this method. Please help us by
[contributing
one](https://contributing.godotengine.org/en/latest/documentation/class_reference.html){.reference
.external}!
:::

------------------------------------------------------------------------

:ref:\`int\<class_int\>\` **_intersect_shape**(shape_rid:
:ref:\`RID\<class_RID\>\`, transform:
:ref:\`Transform2D\<class_Transform2D\>\`, motion:
:ref:\`Vector2\<class_Vector2\>\`, margin:
:ref:\`float\<class_float\>\`, collision_mask:
:ref:\`int\<class_int\>\`, collide_with_bodies:
:ref:\`bool\<class_bool\>\`, collide_with_areas:
:ref:\`bool\<class_bool\>\`, result:
`PhysicsServer2DExtensionShapeResult*`{.docutils .literal}, max_results:
:ref:\`int\<class_int\>\`) \|virtual\| \|required\|
:ref:\`🔗\<class_PhysicsDirectSpaceState2DExtension_private_method__intersect_shape\>\`

::: {.contribute .docutils .container}
There is currently no description for this method. Please help us by
[contributing
one](https://contributing.godotengine.org/en/latest/documentation/class_reference.html){.reference
.external}!
:::

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **_rest_info**(shape_rid:
:ref:\`RID\<class_RID\>\`, transform:
:ref:\`Transform2D\<class_Transform2D\>\`, motion:
:ref:\`Vector2\<class_Vector2\>\`, margin:
:ref:\`float\<class_float\>\`, collision_mask:
:ref:\`int\<class_int\>\`, collide_with_bodies:
:ref:\`bool\<class_bool\>\`, collide_with_areas:
:ref:\`bool\<class_bool\>\`, rest_info:
`PhysicsServer2DExtensionShapeRestInfo*`{.docutils .literal})
\|virtual\| \|required\|
:ref:\`🔗\<class_PhysicsDirectSpaceState2DExtension_private_method__rest_info\>\`

::: {.contribute .docutils .container}
There is currently no description for this method. Please help us by
[contributing
one](https://contributing.godotengine.org/en/latest/documentation/class_reference.html){.reference
.external}!
:::

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **is_body_excluded_from_query**(body:
:ref:\`RID\<class_RID\>\`) \|const\|
:ref:\`🔗\<class_PhysicsDirectSpaceState2DExtension_method_is_body_excluded_from_query\>\`

::: {.contribute .docutils .container}
There is currently no description for this method. Please help us by
[contributing
one](https://contributing.godotengine.org/en/latest/documentation/class_reference.html){.reference
.external}!
:::
::::::::::
:::::::::::::
::::::::::::::
