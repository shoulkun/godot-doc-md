:::::::::::::::::::::::::::::::::: document
  ------------- ------
  github_url:   hide
  ------------- ------

::::::::::::::::::::::::::::::::: {#physicsserver3d .section}
[]{#class-physicsserver3d}

# PhysicsServer3D

**Inherits:** :ref:\`Object\<class_Object\>\`

**Inherited By:**
:ref:\`PhysicsServer3DExtension\<class_PhysicsServer3DExtension\>\`

A server interface for low-level 3D physics access.

::: {#description .classref-introduction-group .section}
## Description

PhysicsServer3D is the server responsible for all 3D physics. It can
directly create and manipulate all physics objects:

- A *space* is a self-contained world for a physics simulation. It
  contains bodies, areas, and joints. Its state can be queried for
  collision and intersection information, and several parameters of the
  simulation can be modified.
- A *shape* is a geometric shape such as a sphere, a box, a cylinder, or
  a polygon. It can be used for collision detection by adding it to a
  body/area, possibly with an extra transformation relative to the
  body/area\'s origin. Bodies/areas can have multiple (transformed)
  shapes added to them, and a single shape can be added to bodies/areas
  multiple times with different local transformations.
- A *body* is a physical object which can be in static, kinematic, or
  rigid mode. Its state (such as position and velocity) can be queried
  and updated. A force integration callback can be set to customize the
  body\'s physics.
- An *area* is a region in space which can be used to detect bodies and
  areas entering and exiting it. A body monitoring callback can be set
  to report entering/exiting body shapes, and similarly an area
  monitoring callback can be set. Gravity and damping can be overridden
  within the area by setting area parameters.
- A *joint* is a constraint, either between two bodies or on one body
  relative to a point. Parameters such as the joint bias and the rest
  length of a spring joint can be adjusted.

Physics objects in **PhysicsServer3D** may be created and manipulated
independently; they do not have to be tied to nodes in the scene tree.

**Note:** All the 3D physics nodes use the physics server internally.
Adding a physics node to the scene tree will cause a corresponding
physics object to be created in the physics server. A rigid body node
registers a callback that updates the node\'s transform with the
transform of the respective body object in the physics server (every
physics update). An area node registers a callback to inform the area
node about overlaps with the respective area object in the physics
server. The raycast node queries the direct state of the relevant space
in the physics server.
:::

::: {#methods .classref-reftable-group .section}
## Methods

  ----------------------------------------------------------------------- ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------
  \|void\|                                                                :ref:\`area_add_shape\<class_PhysicsServer3D_method_area_add_shape\>\`(area: :ref:\`RID\<class_RID\>\`, shape: :ref:\`RID\<class_RID\>\`, transform: :ref:\`Transform3D\<class_Transform3D\>\` = Transform3D(1, 0, 0, 0, 1, 0, 0, 0, 1, 0, 0, 0), disabled: :ref:\`bool\<class_bool\>\` = false)
  \|void\|                                                                :ref:\`area_attach_object_instance_id\<class_PhysicsServer3D_method_area_attach_object_instance_id\>\`(area: :ref:\`RID\<class_RID\>\`, id: :ref:\`int\<class_int\>\`)
  \|void\|                                                                :ref:\`area_clear_shapes\<class_PhysicsServer3D_method_area_clear_shapes\>\`(area: :ref:\`RID\<class_RID\>\`)
  :ref:\`RID\<class_RID\>\`                                               :ref:\`area_create\<class_PhysicsServer3D_method_area_create\>\`()
  :ref:\`int\<class_int\>\`                                               :ref:\`area_get_collision_layer\<class_PhysicsServer3D_method_area_get_collision_layer\>\`(area: :ref:\`RID\<class_RID\>\`) \|const\|
  :ref:\`int\<class_int\>\`                                               :ref:\`area_get_collision_mask\<class_PhysicsServer3D_method_area_get_collision_mask\>\`(area: :ref:\`RID\<class_RID\>\`) \|const\|
  :ref:\`int\<class_int\>\`                                               :ref:\`area_get_object_instance_id\<class_PhysicsServer3D_method_area_get_object_instance_id\>\`(area: :ref:\`RID\<class_RID\>\`) \|const\|
  :ref:\`Variant\<class_Variant\>\`                                       :ref:\`area_get_param\<class_PhysicsServer3D_method_area_get_param\>\`(area: :ref:\`RID\<class_RID\>\`, param: :ref:\`AreaParameter\<enum_PhysicsServer3D_AreaParameter\>\`) \|const\|
  :ref:\`RID\<class_RID\>\`                                               :ref:\`area_get_shape\<class_PhysicsServer3D_method_area_get_shape\>\`(area: :ref:\`RID\<class_RID\>\`, shape_idx: :ref:\`int\<class_int\>\`) \|const\|
  :ref:\`int\<class_int\>\`                                               :ref:\`area_get_shape_count\<class_PhysicsServer3D_method_area_get_shape_count\>\`(area: :ref:\`RID\<class_RID\>\`) \|const\|
  :ref:\`Transform3D\<class_Transform3D\>\`                               :ref:\`area_get_shape_transform\<class_PhysicsServer3D_method_area_get_shape_transform\>\`(area: :ref:\`RID\<class_RID\>\`, shape_idx: :ref:\`int\<class_int\>\`) \|const\|
  :ref:\`RID\<class_RID\>\`                                               :ref:\`area_get_space\<class_PhysicsServer3D_method_area_get_space\>\`(area: :ref:\`RID\<class_RID\>\`) \|const\|
  :ref:\`Transform3D\<class_Transform3D\>\`                               :ref:\`area_get_transform\<class_PhysicsServer3D_method_area_get_transform\>\`(area: :ref:\`RID\<class_RID\>\`) \|const\|
  \|void\|                                                                :ref:\`area_remove_shape\<class_PhysicsServer3D_method_area_remove_shape\>\`(area: :ref:\`RID\<class_RID\>\`, shape_idx: :ref:\`int\<class_int\>\`)
  \|void\|                                                                :ref:\`area_set_area_monitor_callback\<class_PhysicsServer3D_method_area_set_area_monitor_callback\>\`(area: :ref:\`RID\<class_RID\>\`, callback: :ref:\`Callable\<class_Callable\>\`)
  \|void\|                                                                :ref:\`area_set_collision_layer\<class_PhysicsServer3D_method_area_set_collision_layer\>\`(area: :ref:\`RID\<class_RID\>\`, layer: :ref:\`int\<class_int\>\`)
  \|void\|                                                                :ref:\`area_set_collision_mask\<class_PhysicsServer3D_method_area_set_collision_mask\>\`(area: :ref:\`RID\<class_RID\>\`, mask: :ref:\`int\<class_int\>\`)
  \|void\|                                                                :ref:\`area_set_monitor_callback\<class_PhysicsServer3D_method_area_set_monitor_callback\>\`(area: :ref:\`RID\<class_RID\>\`, callback: :ref:\`Callable\<class_Callable\>\`)
  \|void\|                                                                :ref:\`area_set_monitorable\<class_PhysicsServer3D_method_area_set_monitorable\>\`(area: :ref:\`RID\<class_RID\>\`, monitorable: :ref:\`bool\<class_bool\>\`)
  \|void\|                                                                :ref:\`area_set_param\<class_PhysicsServer3D_method_area_set_param\>\`(area: :ref:\`RID\<class_RID\>\`, param: :ref:\`AreaParameter\<enum_PhysicsServer3D_AreaParameter\>\`, value: :ref:\`Variant\<class_Variant\>\`)
  \|void\|                                                                :ref:\`area_set_ray_pickable\<class_PhysicsServer3D_method_area_set_ray_pickable\>\`(area: :ref:\`RID\<class_RID\>\`, enable: :ref:\`bool\<class_bool\>\`)
  \|void\|                                                                :ref:\`area_set_shape\<class_PhysicsServer3D_method_area_set_shape\>\`(area: :ref:\`RID\<class_RID\>\`, shape_idx: :ref:\`int\<class_int\>\`, shape: :ref:\`RID\<class_RID\>\`)
  \|void\|                                                                :ref:\`area_set_shape_disabled\<class_PhysicsServer3D_method_area_set_shape_disabled\>\`(area: :ref:\`RID\<class_RID\>\`, shape_idx: :ref:\`int\<class_int\>\`, disabled: :ref:\`bool\<class_bool\>\`)
  \|void\|                                                                :ref:\`area_set_shape_transform\<class_PhysicsServer3D_method_area_set_shape_transform\>\`(area: :ref:\`RID\<class_RID\>\`, shape_idx: :ref:\`int\<class_int\>\`, transform: :ref:\`Transform3D\<class_Transform3D\>\`)
  \|void\|                                                                :ref:\`area_set_space\<class_PhysicsServer3D_method_area_set_space\>\`(area: :ref:\`RID\<class_RID\>\`, space: :ref:\`RID\<class_RID\>\`)
  \|void\|                                                                :ref:\`area_set_transform\<class_PhysicsServer3D_method_area_set_transform\>\`(area: :ref:\`RID\<class_RID\>\`, transform: :ref:\`Transform3D\<class_Transform3D\>\`)
  \|void\|                                                                :ref:\`body_add_collision_exception\<class_PhysicsServer3D_method_body_add_collision_exception\>\`(body: :ref:\`RID\<class_RID\>\`, excepted_body: :ref:\`RID\<class_RID\>\`)
  \|void\|                                                                :ref:\`body_add_constant_central_force\<class_PhysicsServer3D_method_body_add_constant_central_force\>\`(body: :ref:\`RID\<class_RID\>\`, force: :ref:\`Vector3\<class_Vector3\>\`)
  \|void\|                                                                :ref:\`body_add_constant_force\<class_PhysicsServer3D_method_body_add_constant_force\>\`(body: :ref:\`RID\<class_RID\>\`, force: :ref:\`Vector3\<class_Vector3\>\`, position: :ref:\`Vector3\<class_Vector3\>\` = Vector3(0, 0, 0))
  \|void\|                                                                :ref:\`body_add_constant_torque\<class_PhysicsServer3D_method_body_add_constant_torque\>\`(body: :ref:\`RID\<class_RID\>\`, torque: :ref:\`Vector3\<class_Vector3\>\`)
  \|void\|                                                                :ref:\`body_add_shape\<class_PhysicsServer3D_method_body_add_shape\>\`(body: :ref:\`RID\<class_RID\>\`, shape: :ref:\`RID\<class_RID\>\`, transform: :ref:\`Transform3D\<class_Transform3D\>\` = Transform3D(1, 0, 0, 0, 1, 0, 0, 0, 1, 0, 0, 0), disabled: :ref:\`bool\<class_bool\>\` = false)
  \|void\|                                                                :ref:\`body_apply_central_force\<class_PhysicsServer3D_method_body_apply_central_force\>\`(body: :ref:\`RID\<class_RID\>\`, force: :ref:\`Vector3\<class_Vector3\>\`)
  \|void\|                                                                :ref:\`body_apply_central_impulse\<class_PhysicsServer3D_method_body_apply_central_impulse\>\`(body: :ref:\`RID\<class_RID\>\`, impulse: :ref:\`Vector3\<class_Vector3\>\`)
  \|void\|                                                                :ref:\`body_apply_force\<class_PhysicsServer3D_method_body_apply_force\>\`(body: :ref:\`RID\<class_RID\>\`, force: :ref:\`Vector3\<class_Vector3\>\`, position: :ref:\`Vector3\<class_Vector3\>\` = Vector3(0, 0, 0))
  \|void\|                                                                :ref:\`body_apply_impulse\<class_PhysicsServer3D_method_body_apply_impulse\>\`(body: :ref:\`RID\<class_RID\>\`, impulse: :ref:\`Vector3\<class_Vector3\>\`, position: :ref:\`Vector3\<class_Vector3\>\` = Vector3(0, 0, 0))
  \|void\|                                                                :ref:\`body_apply_torque\<class_PhysicsServer3D_method_body_apply_torque\>\`(body: :ref:\`RID\<class_RID\>\`, torque: :ref:\`Vector3\<class_Vector3\>\`)
  \|void\|                                                                :ref:\`body_apply_torque_impulse\<class_PhysicsServer3D_method_body_apply_torque_impulse\>\`(body: :ref:\`RID\<class_RID\>\`, impulse: :ref:\`Vector3\<class_Vector3\>\`)
  \|void\|                                                                :ref:\`body_attach_object_instance_id\<class_PhysicsServer3D_method_body_attach_object_instance_id\>\`(body: :ref:\`RID\<class_RID\>\`, id: :ref:\`int\<class_int\>\`)
  \|void\|                                                                :ref:\`body_clear_shapes\<class_PhysicsServer3D_method_body_clear_shapes\>\`(body: :ref:\`RID\<class_RID\>\`)
  :ref:\`RID\<class_RID\>\`                                               :ref:\`body_create\<class_PhysicsServer3D_method_body_create\>\`()
  :ref:\`int\<class_int\>\`                                               :ref:\`body_get_collision_layer\<class_PhysicsServer3D_method_body_get_collision_layer\>\`(body: :ref:\`RID\<class_RID\>\`) \|const\|
  :ref:\`int\<class_int\>\`                                               :ref:\`body_get_collision_mask\<class_PhysicsServer3D_method_body_get_collision_mask\>\`(body: :ref:\`RID\<class_RID\>\`) \|const\|
  :ref:\`float\<class_float\>\`                                           :ref:\`body_get_collision_priority\<class_PhysicsServer3D_method_body_get_collision_priority\>\`(body: :ref:\`RID\<class_RID\>\`) \|const\|
  :ref:\`Vector3\<class_Vector3\>\`                                       :ref:\`body_get_constant_force\<class_PhysicsServer3D_method_body_get_constant_force\>\`(body: :ref:\`RID\<class_RID\>\`) \|const\|
  :ref:\`Vector3\<class_Vector3\>\`                                       :ref:\`body_get_constant_torque\<class_PhysicsServer3D_method_body_get_constant_torque\>\`(body: :ref:\`RID\<class_RID\>\`) \|const\|
  :ref:\`PhysicsDirectBodyState3D\<class_PhysicsDirectBodyState3D\>\`     :ref:\`body_get_direct_state\<class_PhysicsServer3D_method_body_get_direct_state\>\`(body: :ref:\`RID\<class_RID\>\`)
  :ref:\`int\<class_int\>\`                                               :ref:\`body_get_max_contacts_reported\<class_PhysicsServer3D_method_body_get_max_contacts_reported\>\`(body: :ref:\`RID\<class_RID\>\`) \|const\|
  :ref:\`BodyMode\<enum_PhysicsServer3D_BodyMode\>\`                      :ref:\`body_get_mode\<class_PhysicsServer3D_method_body_get_mode\>\`(body: :ref:\`RID\<class_RID\>\`) \|const\|
  :ref:\`int\<class_int\>\`                                               :ref:\`body_get_object_instance_id\<class_PhysicsServer3D_method_body_get_object_instance_id\>\`(body: :ref:\`RID\<class_RID\>\`) \|const\|
  :ref:\`Variant\<class_Variant\>\`                                       :ref:\`body_get_param\<class_PhysicsServer3D_method_body_get_param\>\`(body: :ref:\`RID\<class_RID\>\`, param: :ref:\`BodyParameter\<enum_PhysicsServer3D_BodyParameter\>\`) \|const\|
  :ref:\`RID\<class_RID\>\`                                               :ref:\`body_get_shape\<class_PhysicsServer3D_method_body_get_shape\>\`(body: :ref:\`RID\<class_RID\>\`, shape_idx: :ref:\`int\<class_int\>\`) \|const\|
  :ref:\`int\<class_int\>\`                                               :ref:\`body_get_shape_count\<class_PhysicsServer3D_method_body_get_shape_count\>\`(body: :ref:\`RID\<class_RID\>\`) \|const\|
  :ref:\`Transform3D\<class_Transform3D\>\`                               :ref:\`body_get_shape_transform\<class_PhysicsServer3D_method_body_get_shape_transform\>\`(body: :ref:\`RID\<class_RID\>\`, shape_idx: :ref:\`int\<class_int\>\`) \|const\|
  :ref:\`RID\<class_RID\>\`                                               :ref:\`body_get_space\<class_PhysicsServer3D_method_body_get_space\>\`(body: :ref:\`RID\<class_RID\>\`) \|const\|
  :ref:\`Variant\<class_Variant\>\`                                       :ref:\`body_get_state\<class_PhysicsServer3D_method_body_get_state\>\`(body: :ref:\`RID\<class_RID\>\`, state: :ref:\`BodyState\<enum_PhysicsServer3D_BodyState\>\`) \|const\|
  :ref:\`bool\<class_bool\>\`                                             :ref:\`body_is_axis_locked\<class_PhysicsServer3D_method_body_is_axis_locked\>\`(body: :ref:\`RID\<class_RID\>\`, axis: :ref:\`BodyAxis\<enum_PhysicsServer3D_BodyAxis\>\`) \|const\|
  :ref:\`bool\<class_bool\>\`                                             :ref:\`body_is_continuous_collision_detection_enabled\<class_PhysicsServer3D_method_body_is_continuous_collision_detection_enabled\>\`(body: :ref:\`RID\<class_RID\>\`) \|const\|
  :ref:\`bool\<class_bool\>\`                                             :ref:\`body_is_omitting_force_integration\<class_PhysicsServer3D_method_body_is_omitting_force_integration\>\`(body: :ref:\`RID\<class_RID\>\`) \|const\|
  \|void\|                                                                :ref:\`body_remove_collision_exception\<class_PhysicsServer3D_method_body_remove_collision_exception\>\`(body: :ref:\`RID\<class_RID\>\`, excepted_body: :ref:\`RID\<class_RID\>\`)
  \|void\|                                                                :ref:\`body_remove_shape\<class_PhysicsServer3D_method_body_remove_shape\>\`(body: :ref:\`RID\<class_RID\>\`, shape_idx: :ref:\`int\<class_int\>\`)
  \|void\|                                                                :ref:\`body_reset_mass_properties\<class_PhysicsServer3D_method_body_reset_mass_properties\>\`(body: :ref:\`RID\<class_RID\>\`)
  \|void\|                                                                :ref:\`body_set_axis_lock\<class_PhysicsServer3D_method_body_set_axis_lock\>\`(body: :ref:\`RID\<class_RID\>\`, axis: :ref:\`BodyAxis\<enum_PhysicsServer3D_BodyAxis\>\`, lock: :ref:\`bool\<class_bool\>\`)
  \|void\|                                                                :ref:\`body_set_axis_velocity\<class_PhysicsServer3D_method_body_set_axis_velocity\>\`(body: :ref:\`RID\<class_RID\>\`, axis_velocity: :ref:\`Vector3\<class_Vector3\>\`)
  \|void\|                                                                :ref:\`body_set_collision_layer\<class_PhysicsServer3D_method_body_set_collision_layer\>\`(body: :ref:\`RID\<class_RID\>\`, layer: :ref:\`int\<class_int\>\`)
  \|void\|                                                                :ref:\`body_set_collision_mask\<class_PhysicsServer3D_method_body_set_collision_mask\>\`(body: :ref:\`RID\<class_RID\>\`, mask: :ref:\`int\<class_int\>\`)
  \|void\|                                                                :ref:\`body_set_collision_priority\<class_PhysicsServer3D_method_body_set_collision_priority\>\`(body: :ref:\`RID\<class_RID\>\`, priority: :ref:\`float\<class_float\>\`)
  \|void\|                                                                :ref:\`body_set_constant_force\<class_PhysicsServer3D_method_body_set_constant_force\>\`(body: :ref:\`RID\<class_RID\>\`, force: :ref:\`Vector3\<class_Vector3\>\`)
  \|void\|                                                                :ref:\`body_set_constant_torque\<class_PhysicsServer3D_method_body_set_constant_torque\>\`(body: :ref:\`RID\<class_RID\>\`, torque: :ref:\`Vector3\<class_Vector3\>\`)
  \|void\|                                                                :ref:\`body_set_enable_continuous_collision_detection\<class_PhysicsServer3D_method_body_set_enable_continuous_collision_detection\>\`(body: :ref:\`RID\<class_RID\>\`, enable: :ref:\`bool\<class_bool\>\`)
  \|void\|                                                                :ref:\`body_set_force_integration_callback\<class_PhysicsServer3D_method_body_set_force_integration_callback\>\`(body: :ref:\`RID\<class_RID\>\`, callable: :ref:\`Callable\<class_Callable\>\`, userdata: :ref:\`Variant\<class_Variant\>\` = null)
  \|void\|                                                                :ref:\`body_set_max_contacts_reported\<class_PhysicsServer3D_method_body_set_max_contacts_reported\>\`(body: :ref:\`RID\<class_RID\>\`, amount: :ref:\`int\<class_int\>\`)
  \|void\|                                                                :ref:\`body_set_mode\<class_PhysicsServer3D_method_body_set_mode\>\`(body: :ref:\`RID\<class_RID\>\`, mode: :ref:\`BodyMode\<enum_PhysicsServer3D_BodyMode\>\`)
  \|void\|                                                                :ref:\`body_set_omit_force_integration\<class_PhysicsServer3D_method_body_set_omit_force_integration\>\`(body: :ref:\`RID\<class_RID\>\`, enable: :ref:\`bool\<class_bool\>\`)
  \|void\|                                                                :ref:\`body_set_param\<class_PhysicsServer3D_method_body_set_param\>\`(body: :ref:\`RID\<class_RID\>\`, param: :ref:\`BodyParameter\<enum_PhysicsServer3D_BodyParameter\>\`, value: :ref:\`Variant\<class_Variant\>\`)
  \|void\|                                                                :ref:\`body_set_ray_pickable\<class_PhysicsServer3D_method_body_set_ray_pickable\>\`(body: :ref:\`RID\<class_RID\>\`, enable: :ref:\`bool\<class_bool\>\`)
  \|void\|                                                                :ref:\`body_set_shape\<class_PhysicsServer3D_method_body_set_shape\>\`(body: :ref:\`RID\<class_RID\>\`, shape_idx: :ref:\`int\<class_int\>\`, shape: :ref:\`RID\<class_RID\>\`)
  \|void\|                                                                :ref:\`body_set_shape_disabled\<class_PhysicsServer3D_method_body_set_shape_disabled\>\`(body: :ref:\`RID\<class_RID\>\`, shape_idx: :ref:\`int\<class_int\>\`, disabled: :ref:\`bool\<class_bool\>\`)
  \|void\|                                                                :ref:\`body_set_shape_transform\<class_PhysicsServer3D_method_body_set_shape_transform\>\`(body: :ref:\`RID\<class_RID\>\`, shape_idx: :ref:\`int\<class_int\>\`, transform: :ref:\`Transform3D\<class_Transform3D\>\`)
  \|void\|                                                                :ref:\`body_set_space\<class_PhysicsServer3D_method_body_set_space\>\`(body: :ref:\`RID\<class_RID\>\`, space: :ref:\`RID\<class_RID\>\`)
  \|void\|                                                                :ref:\`body_set_state\<class_PhysicsServer3D_method_body_set_state\>\`(body: :ref:\`RID\<class_RID\>\`, state: :ref:\`BodyState\<enum_PhysicsServer3D_BodyState\>\`, value: :ref:\`Variant\<class_Variant\>\`)
  \|void\|                                                                :ref:\`body_set_state_sync_callback\<class_PhysicsServer3D_method_body_set_state_sync_callback\>\`(body: :ref:\`RID\<class_RID\>\`, callable: :ref:\`Callable\<class_Callable\>\`)
  :ref:\`bool\<class_bool\>\`                                             :ref:\`body_test_motion\<class_PhysicsServer3D_method_body_test_motion\>\`(body: :ref:\`RID\<class_RID\>\`, parameters: :ref:\`PhysicsTestMotionParameters3D\<class_PhysicsTestMotionParameters3D\>\`, result: :ref:\`PhysicsTestMotionResult3D\<class_PhysicsTestMotionResult3D\>\` = null)
  :ref:\`RID\<class_RID\>\`                                               :ref:\`box_shape_create\<class_PhysicsServer3D_method_box_shape_create\>\`()
  :ref:\`RID\<class_RID\>\`                                               :ref:\`capsule_shape_create\<class_PhysicsServer3D_method_capsule_shape_create\>\`()
  :ref:\`RID\<class_RID\>\`                                               :ref:\`concave_polygon_shape_create\<class_PhysicsServer3D_method_concave_polygon_shape_create\>\`()
  :ref:\`float\<class_float\>\`                                           :ref:\`cone_twist_joint_get_param\<class_PhysicsServer3D_method_cone_twist_joint_get_param\>\`(joint: :ref:\`RID\<class_RID\>\`, param: :ref:\`ConeTwistJointParam\<enum_PhysicsServer3D_ConeTwistJointParam\>\`) \|const\|
  \|void\|                                                                :ref:\`cone_twist_joint_set_param\<class_PhysicsServer3D_method_cone_twist_joint_set_param\>\`(joint: :ref:\`RID\<class_RID\>\`, param: :ref:\`ConeTwistJointParam\<enum_PhysicsServer3D_ConeTwistJointParam\>\`, value: :ref:\`float\<class_float\>\`)
  :ref:\`RID\<class_RID\>\`                                               :ref:\`convex_polygon_shape_create\<class_PhysicsServer3D_method_convex_polygon_shape_create\>\`()
  :ref:\`RID\<class_RID\>\`                                               :ref:\`custom_shape_create\<class_PhysicsServer3D_method_custom_shape_create\>\`()
  :ref:\`RID\<class_RID\>\`                                               :ref:\`cylinder_shape_create\<class_PhysicsServer3D_method_cylinder_shape_create\>\`()
  \|void\|                                                                :ref:\`free_rid\<class_PhysicsServer3D_method_free_rid\>\`(rid: :ref:\`RID\<class_RID\>\`)
  :ref:\`bool\<class_bool\>\`                                             :ref:\`generic_6dof_joint_get_flag\<class_PhysicsServer3D_method_generic_6dof_joint_get_flag\>\`(joint: :ref:\`RID\<class_RID\>\`, axis: :ref:\`Axis\<enum_Vector3_Axis\>\`, flag: :ref:\`G6DOFJointAxisFlag\<enum_PhysicsServer3D_G6DOFJointAxisFlag\>\`) \|const\|
  :ref:\`float\<class_float\>\`                                           :ref:\`generic_6dof_joint_get_param\<class_PhysicsServer3D_method_generic_6dof_joint_get_param\>\`(joint: :ref:\`RID\<class_RID\>\`, axis: :ref:\`Axis\<enum_Vector3_Axis\>\`, param: :ref:\`G6DOFJointAxisParam\<enum_PhysicsServer3D_G6DOFJointAxisParam\>\`) \|const\|
  \|void\|                                                                :ref:\`generic_6dof_joint_set_flag\<class_PhysicsServer3D_method_generic_6dof_joint_set_flag\>\`(joint: :ref:\`RID\<class_RID\>\`, axis: :ref:\`Axis\<enum_Vector3_Axis\>\`, flag: :ref:\`G6DOFJointAxisFlag\<enum_PhysicsServer3D_G6DOFJointAxisFlag\>\`, enable: :ref:\`bool\<class_bool\>\`)
  \|void\|                                                                :ref:\`generic_6dof_joint_set_param\<class_PhysicsServer3D_method_generic_6dof_joint_set_param\>\`(joint: :ref:\`RID\<class_RID\>\`, axis: :ref:\`Axis\<enum_Vector3_Axis\>\`, param: :ref:\`G6DOFJointAxisParam\<enum_PhysicsServer3D_G6DOFJointAxisParam\>\`, value: :ref:\`float\<class_float\>\`)
  :ref:\`int\<class_int\>\`                                               :ref:\`get_process_info\<class_PhysicsServer3D_method_get_process_info\>\`(process_info: :ref:\`ProcessInfo\<enum_PhysicsServer3D_ProcessInfo\>\`)
  :ref:\`RID\<class_RID\>\`                                               :ref:\`heightmap_shape_create\<class_PhysicsServer3D_method_heightmap_shape_create\>\`()
  :ref:\`bool\<class_bool\>\`                                             :ref:\`hinge_joint_get_flag\<class_PhysicsServer3D_method_hinge_joint_get_flag\>\`(joint: :ref:\`RID\<class_RID\>\`, flag: :ref:\`HingeJointFlag\<enum_PhysicsServer3D_HingeJointFlag\>\`) \|const\|
  :ref:\`float\<class_float\>\`                                           :ref:\`hinge_joint_get_param\<class_PhysicsServer3D_method_hinge_joint_get_param\>\`(joint: :ref:\`RID\<class_RID\>\`, param: :ref:\`HingeJointParam\<enum_PhysicsServer3D_HingeJointParam\>\`) \|const\|
  \|void\|                                                                :ref:\`hinge_joint_set_flag\<class_PhysicsServer3D_method_hinge_joint_set_flag\>\`(joint: :ref:\`RID\<class_RID\>\`, flag: :ref:\`HingeJointFlag\<enum_PhysicsServer3D_HingeJointFlag\>\`, enabled: :ref:\`bool\<class_bool\>\`)
  \|void\|                                                                :ref:\`hinge_joint_set_param\<class_PhysicsServer3D_method_hinge_joint_set_param\>\`(joint: :ref:\`RID\<class_RID\>\`, param: :ref:\`HingeJointParam\<enum_PhysicsServer3D_HingeJointParam\>\`, value: :ref:\`float\<class_float\>\`)
  \|void\|                                                                :ref:\`joint_clear\<class_PhysicsServer3D_method_joint_clear\>\`(joint: :ref:\`RID\<class_RID\>\`)
  :ref:\`RID\<class_RID\>\`                                               :ref:\`joint_create\<class_PhysicsServer3D_method_joint_create\>\`()
  \|void\|                                                                :ref:\`joint_disable_collisions_between_bodies\<class_PhysicsServer3D_method_joint_disable_collisions_between_bodies\>\`(joint: :ref:\`RID\<class_RID\>\`, disable: :ref:\`bool\<class_bool\>\`)
  :ref:\`int\<class_int\>\`                                               :ref:\`joint_get_solver_priority\<class_PhysicsServer3D_method_joint_get_solver_priority\>\`(joint: :ref:\`RID\<class_RID\>\`) \|const\|
  :ref:\`JointType\<enum_PhysicsServer3D_JointType\>\`                    :ref:\`joint_get_type\<class_PhysicsServer3D_method_joint_get_type\>\`(joint: :ref:\`RID\<class_RID\>\`) \|const\|
  :ref:\`bool\<class_bool\>\`                                             :ref:\`joint_is_disabled_collisions_between_bodies\<class_PhysicsServer3D_method_joint_is_disabled_collisions_between_bodies\>\`(joint: :ref:\`RID\<class_RID\>\`) \|const\|
  \|void\|                                                                :ref:\`joint_make_cone_twist\<class_PhysicsServer3D_method_joint_make_cone_twist\>\`(joint: :ref:\`RID\<class_RID\>\`, body_A: :ref:\`RID\<class_RID\>\`, local_ref_A: :ref:\`Transform3D\<class_Transform3D\>\`, body_B: :ref:\`RID\<class_RID\>\`, local_ref_B: :ref:\`Transform3D\<class_Transform3D\>\`)
  \|void\|                                                                :ref:\`joint_make_generic_6dof\<class_PhysicsServer3D_method_joint_make_generic_6dof\>\`(joint: :ref:\`RID\<class_RID\>\`, body_A: :ref:\`RID\<class_RID\>\`, local_ref_A: :ref:\`Transform3D\<class_Transform3D\>\`, body_B: :ref:\`RID\<class_RID\>\`, local_ref_B: :ref:\`Transform3D\<class_Transform3D\>\`)
  \|void\|                                                                :ref:\`joint_make_hinge\<class_PhysicsServer3D_method_joint_make_hinge\>\`(joint: :ref:\`RID\<class_RID\>\`, body_A: :ref:\`RID\<class_RID\>\`, hinge_A: :ref:\`Transform3D\<class_Transform3D\>\`, body_B: :ref:\`RID\<class_RID\>\`, hinge_B: :ref:\`Transform3D\<class_Transform3D\>\`)
  \|void\|                                                                :ref:\`joint_make_pin\<class_PhysicsServer3D_method_joint_make_pin\>\`(joint: :ref:\`RID\<class_RID\>\`, body_A: :ref:\`RID\<class_RID\>\`, local_A: :ref:\`Vector3\<class_Vector3\>\`, body_B: :ref:\`RID\<class_RID\>\`, local_B: :ref:\`Vector3\<class_Vector3\>\`)
  \|void\|                                                                :ref:\`joint_make_slider\<class_PhysicsServer3D_method_joint_make_slider\>\`(joint: :ref:\`RID\<class_RID\>\`, body_A: :ref:\`RID\<class_RID\>\`, local_ref_A: :ref:\`Transform3D\<class_Transform3D\>\`, body_B: :ref:\`RID\<class_RID\>\`, local_ref_B: :ref:\`Transform3D\<class_Transform3D\>\`)
  \|void\|                                                                :ref:\`joint_set_solver_priority\<class_PhysicsServer3D_method_joint_set_solver_priority\>\`(joint: :ref:\`RID\<class_RID\>\`, priority: :ref:\`int\<class_int\>\`)
  :ref:\`Vector3\<class_Vector3\>\`                                       :ref:\`pin_joint_get_local_a\<class_PhysicsServer3D_method_pin_joint_get_local_a\>\`(joint: :ref:\`RID\<class_RID\>\`) \|const\|
  :ref:\`Vector3\<class_Vector3\>\`                                       :ref:\`pin_joint_get_local_b\<class_PhysicsServer3D_method_pin_joint_get_local_b\>\`(joint: :ref:\`RID\<class_RID\>\`) \|const\|
  :ref:\`float\<class_float\>\`                                           :ref:\`pin_joint_get_param\<class_PhysicsServer3D_method_pin_joint_get_param\>\`(joint: :ref:\`RID\<class_RID\>\`, param: :ref:\`PinJointParam\<enum_PhysicsServer3D_PinJointParam\>\`) \|const\|
  \|void\|                                                                :ref:\`pin_joint_set_local_a\<class_PhysicsServer3D_method_pin_joint_set_local_a\>\`(joint: :ref:\`RID\<class_RID\>\`, local_A: :ref:\`Vector3\<class_Vector3\>\`)
  \|void\|                                                                :ref:\`pin_joint_set_local_b\<class_PhysicsServer3D_method_pin_joint_set_local_b\>\`(joint: :ref:\`RID\<class_RID\>\`, local_B: :ref:\`Vector3\<class_Vector3\>\`)
  \|void\|                                                                :ref:\`pin_joint_set_param\<class_PhysicsServer3D_method_pin_joint_set_param\>\`(joint: :ref:\`RID\<class_RID\>\`, param: :ref:\`PinJointParam\<enum_PhysicsServer3D_PinJointParam\>\`, value: :ref:\`float\<class_float\>\`)
  :ref:\`RID\<class_RID\>\`                                               :ref:\`separation_ray_shape_create\<class_PhysicsServer3D_method_separation_ray_shape_create\>\`()
  \|void\|                                                                :ref:\`set_active\<class_PhysicsServer3D_method_set_active\>\`(active: :ref:\`bool\<class_bool\>\`)
  :ref:\`Variant\<class_Variant\>\`                                       :ref:\`shape_get_data\<class_PhysicsServer3D_method_shape_get_data\>\`(shape: :ref:\`RID\<class_RID\>\`) \|const\|
  :ref:\`float\<class_float\>\`                                           :ref:\`shape_get_margin\<class_PhysicsServer3D_method_shape_get_margin\>\`(shape: :ref:\`RID\<class_RID\>\`) \|const\|
  :ref:\`ShapeType\<enum_PhysicsServer3D_ShapeType\>\`                    :ref:\`shape_get_type\<class_PhysicsServer3D_method_shape_get_type\>\`(shape: :ref:\`RID\<class_RID\>\`) \|const\|
  \|void\|                                                                :ref:\`shape_set_data\<class_PhysicsServer3D_method_shape_set_data\>\`(shape: :ref:\`RID\<class_RID\>\`, data: :ref:\`Variant\<class_Variant\>\`)
  \|void\|                                                                :ref:\`shape_set_margin\<class_PhysicsServer3D_method_shape_set_margin\>\`(shape: :ref:\`RID\<class_RID\>\`, margin: :ref:\`float\<class_float\>\`)
  :ref:\`float\<class_float\>\`                                           :ref:\`slider_joint_get_param\<class_PhysicsServer3D_method_slider_joint_get_param\>\`(joint: :ref:\`RID\<class_RID\>\`, param: :ref:\`SliderJointParam\<enum_PhysicsServer3D_SliderJointParam\>\`) \|const\|
  \|void\|                                                                :ref:\`slider_joint_set_param\<class_PhysicsServer3D_method_slider_joint_set_param\>\`(joint: :ref:\`RID\<class_RID\>\`, param: :ref:\`SliderJointParam\<enum_PhysicsServer3D_SliderJointParam\>\`, value: :ref:\`float\<class_float\>\`)
  \|void\|                                                                :ref:\`soft_body_add_collision_exception\<class_PhysicsServer3D_method_soft_body_add_collision_exception\>\`(body: :ref:\`RID\<class_RID\>\`, body_b: :ref:\`RID\<class_RID\>\`)
  \|void\|                                                                :ref:\`soft_body_apply_central_force\<class_PhysicsServer3D_method_soft_body_apply_central_force\>\`(body: :ref:\`RID\<class_RID\>\`, force: :ref:\`Vector3\<class_Vector3\>\`)
  \|void\|                                                                :ref:\`soft_body_apply_central_impulse\<class_PhysicsServer3D_method_soft_body_apply_central_impulse\>\`(body: :ref:\`RID\<class_RID\>\`, impulse: :ref:\`Vector3\<class_Vector3\>\`)
  \|void\|                                                                :ref:\`soft_body_apply_point_force\<class_PhysicsServer3D_method_soft_body_apply_point_force\>\`(body: :ref:\`RID\<class_RID\>\`, point_index: :ref:\`int\<class_int\>\`, force: :ref:\`Vector3\<class_Vector3\>\`)
  \|void\|                                                                :ref:\`soft_body_apply_point_impulse\<class_PhysicsServer3D_method_soft_body_apply_point_impulse\>\`(body: :ref:\`RID\<class_RID\>\`, point_index: :ref:\`int\<class_int\>\`, impulse: :ref:\`Vector3\<class_Vector3\>\`)
  :ref:\`RID\<class_RID\>\`                                               :ref:\`soft_body_create\<class_PhysicsServer3D_method_soft_body_create\>\`()
  :ref:\`AABB\<class_AABB\>\`                                             :ref:\`soft_body_get_bounds\<class_PhysicsServer3D_method_soft_body_get_bounds\>\`(body: :ref:\`RID\<class_RID\>\`) \|const\|
  :ref:\`int\<class_int\>\`                                               :ref:\`soft_body_get_collision_layer\<class_PhysicsServer3D_method_soft_body_get_collision_layer\>\`(body: :ref:\`RID\<class_RID\>\`) \|const\|
  :ref:\`int\<class_int\>\`                                               :ref:\`soft_body_get_collision_mask\<class_PhysicsServer3D_method_soft_body_get_collision_mask\>\`(body: :ref:\`RID\<class_RID\>\`) \|const\|
  :ref:\`float\<class_float\>\`                                           :ref:\`soft_body_get_damping_coefficient\<class_PhysicsServer3D_method_soft_body_get_damping_coefficient\>\`(body: :ref:\`RID\<class_RID\>\`) \|const\|
  :ref:\`float\<class_float\>\`                                           :ref:\`soft_body_get_drag_coefficient\<class_PhysicsServer3D_method_soft_body_get_drag_coefficient\>\`(body: :ref:\`RID\<class_RID\>\`) \|const\|
  :ref:\`float\<class_float\>\`                                           :ref:\`soft_body_get_linear_stiffness\<class_PhysicsServer3D_method_soft_body_get_linear_stiffness\>\`(body: :ref:\`RID\<class_RID\>\`) \|const\|
  :ref:\`Vector3\<class_Vector3\>\`                                       :ref:\`soft_body_get_point_global_position\<class_PhysicsServer3D_method_soft_body_get_point_global_position\>\`(body: :ref:\`RID\<class_RID\>\`, point_index: :ref:\`int\<class_int\>\`) \|const\|
  :ref:\`float\<class_float\>\`                                           :ref:\`soft_body_get_pressure_coefficient\<class_PhysicsServer3D_method_soft_body_get_pressure_coefficient\>\`(body: :ref:\`RID\<class_RID\>\`) \|const\|
  :ref:\`float\<class_float\>\`                                           :ref:\`soft_body_get_shrinking_factor\<class_PhysicsServer3D_method_soft_body_get_shrinking_factor\>\`(body: :ref:\`RID\<class_RID\>\`) \|const\|
  :ref:\`int\<class_int\>\`                                               :ref:\`soft_body_get_simulation_precision\<class_PhysicsServer3D_method_soft_body_get_simulation_precision\>\`(body: :ref:\`RID\<class_RID\>\`) \|const\|
  :ref:\`RID\<class_RID\>\`                                               :ref:\`soft_body_get_space\<class_PhysicsServer3D_method_soft_body_get_space\>\`(body: :ref:\`RID\<class_RID\>\`) \|const\|
  :ref:\`Variant\<class_Variant\>\`                                       :ref:\`soft_body_get_state\<class_PhysicsServer3D_method_soft_body_get_state\>\`(body: :ref:\`RID\<class_RID\>\`, state: :ref:\`BodyState\<enum_PhysicsServer3D_BodyState\>\`) \|const\|
  :ref:\`float\<class_float\>\`                                           :ref:\`soft_body_get_total_mass\<class_PhysicsServer3D_method_soft_body_get_total_mass\>\`(body: :ref:\`RID\<class_RID\>\`) \|const\|
  :ref:\`bool\<class_bool\>\`                                             :ref:\`soft_body_is_point_pinned\<class_PhysicsServer3D_method_soft_body_is_point_pinned\>\`(body: :ref:\`RID\<class_RID\>\`, point_index: :ref:\`int\<class_int\>\`) \|const\|
  \|void\|                                                                :ref:\`soft_body_move_point\<class_PhysicsServer3D_method_soft_body_move_point\>\`(body: :ref:\`RID\<class_RID\>\`, point_index: :ref:\`int\<class_int\>\`, global_position: :ref:\`Vector3\<class_Vector3\>\`)
  \|void\|                                                                :ref:\`soft_body_pin_point\<class_PhysicsServer3D_method_soft_body_pin_point\>\`(body: :ref:\`RID\<class_RID\>\`, point_index: :ref:\`int\<class_int\>\`, pin: :ref:\`bool\<class_bool\>\`)
  \|void\|                                                                :ref:\`soft_body_remove_all_pinned_points\<class_PhysicsServer3D_method_soft_body_remove_all_pinned_points\>\`(body: :ref:\`RID\<class_RID\>\`)
  \|void\|                                                                :ref:\`soft_body_remove_collision_exception\<class_PhysicsServer3D_method_soft_body_remove_collision_exception\>\`(body: :ref:\`RID\<class_RID\>\`, body_b: :ref:\`RID\<class_RID\>\`)
  \|void\|                                                                :ref:\`soft_body_set_collision_layer\<class_PhysicsServer3D_method_soft_body_set_collision_layer\>\`(body: :ref:\`RID\<class_RID\>\`, layer: :ref:\`int\<class_int\>\`)
  \|void\|                                                                :ref:\`soft_body_set_collision_mask\<class_PhysicsServer3D_method_soft_body_set_collision_mask\>\`(body: :ref:\`RID\<class_RID\>\`, mask: :ref:\`int\<class_int\>\`)
  \|void\|                                                                :ref:\`soft_body_set_damping_coefficient\<class_PhysicsServer3D_method_soft_body_set_damping_coefficient\>\`(body: :ref:\`RID\<class_RID\>\`, damping_coefficient: :ref:\`float\<class_float\>\`)
  \|void\|                                                                :ref:\`soft_body_set_drag_coefficient\<class_PhysicsServer3D_method_soft_body_set_drag_coefficient\>\`(body: :ref:\`RID\<class_RID\>\`, drag_coefficient: :ref:\`float\<class_float\>\`)
  \|void\|                                                                :ref:\`soft_body_set_linear_stiffness\<class_PhysicsServer3D_method_soft_body_set_linear_stiffness\>\`(body: :ref:\`RID\<class_RID\>\`, stiffness: :ref:\`float\<class_float\>\`)
  \|void\|                                                                :ref:\`soft_body_set_mesh\<class_PhysicsServer3D_method_soft_body_set_mesh\>\`(body: :ref:\`RID\<class_RID\>\`, mesh: :ref:\`RID\<class_RID\>\`)
  \|void\|                                                                :ref:\`soft_body_set_pressure_coefficient\<class_PhysicsServer3D_method_soft_body_set_pressure_coefficient\>\`(body: :ref:\`RID\<class_RID\>\`, pressure_coefficient: :ref:\`float\<class_float\>\`)
  \|void\|                                                                :ref:\`soft_body_set_ray_pickable\<class_PhysicsServer3D_method_soft_body_set_ray_pickable\>\`(body: :ref:\`RID\<class_RID\>\`, enable: :ref:\`bool\<class_bool\>\`)
  \|void\|                                                                :ref:\`soft_body_set_shrinking_factor\<class_PhysicsServer3D_method_soft_body_set_shrinking_factor\>\`(body: :ref:\`RID\<class_RID\>\`, shrinking_factor: :ref:\`float\<class_float\>\`)
  \|void\|                                                                :ref:\`soft_body_set_simulation_precision\<class_PhysicsServer3D_method_soft_body_set_simulation_precision\>\`(body: :ref:\`RID\<class_RID\>\`, simulation_precision: :ref:\`int\<class_int\>\`)
  \|void\|                                                                :ref:\`soft_body_set_space\<class_PhysicsServer3D_method_soft_body_set_space\>\`(body: :ref:\`RID\<class_RID\>\`, space: :ref:\`RID\<class_RID\>\`)
  \|void\|                                                                :ref:\`soft_body_set_state\<class_PhysicsServer3D_method_soft_body_set_state\>\`(body: :ref:\`RID\<class_RID\>\`, state: :ref:\`BodyState\<enum_PhysicsServer3D_BodyState\>\`, variant: :ref:\`Variant\<class_Variant\>\`)
  \|void\|                                                                :ref:\`soft_body_set_total_mass\<class_PhysicsServer3D_method_soft_body_set_total_mass\>\`(body: :ref:\`RID\<class_RID\>\`, total_mass: :ref:\`float\<class_float\>\`)
  \|void\|                                                                :ref:\`soft_body_set_transform\<class_PhysicsServer3D_method_soft_body_set_transform\>\`(body: :ref:\`RID\<class_RID\>\`, transform: :ref:\`Transform3D\<class_Transform3D\>\`)
  \|void\|                                                                :ref:\`soft_body_update_rendering_server\<class_PhysicsServer3D_method_soft_body_update_rendering_server\>\`(body: :ref:\`RID\<class_RID\>\`, rendering_server_handler: :ref:\`PhysicsServer3DRenderingServerHandler\<class_PhysicsServer3DRenderingServerHandler\>\`)
  :ref:\`RID\<class_RID\>\`                                               :ref:\`space_create\<class_PhysicsServer3D_method_space_create\>\`()
  :ref:\`PhysicsDirectSpaceState3D\<class_PhysicsDirectSpaceState3D\>\`   :ref:\`space_get_direct_state\<class_PhysicsServer3D_method_space_get_direct_state\>\`(space: :ref:\`RID\<class_RID\>\`)
  :ref:\`float\<class_float\>\`                                           :ref:\`space_get_param\<class_PhysicsServer3D_method_space_get_param\>\`(space: :ref:\`RID\<class_RID\>\`, param: :ref:\`SpaceParameter\<enum_PhysicsServer3D_SpaceParameter\>\`) \|const\|
  :ref:\`bool\<class_bool\>\`                                             :ref:\`space_is_active\<class_PhysicsServer3D_method_space_is_active\>\`(space: :ref:\`RID\<class_RID\>\`) \|const\|
  \|void\|                                                                :ref:\`space_set_active\<class_PhysicsServer3D_method_space_set_active\>\`(space: :ref:\`RID\<class_RID\>\`, active: :ref:\`bool\<class_bool\>\`)
  \|void\|                                                                :ref:\`space_set_param\<class_PhysicsServer3D_method_space_set_param\>\`(space: :ref:\`RID\<class_RID\>\`, param: :ref:\`SpaceParameter\<enum_PhysicsServer3D_SpaceParameter\>\`, value: :ref:\`float\<class_float\>\`)
  :ref:\`RID\<class_RID\>\`                                               :ref:\`sphere_shape_create\<class_PhysicsServer3D_method_sphere_shape_create\>\`()
  :ref:\`RID\<class_RID\>\`                                               :ref:\`world_boundary_shape_create\<class_PhysicsServer3D_method_world_boundary_shape_create\>\`()
  ----------------------------------------------------------------------- ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------
:::

------------------------------------------------------------------------

:::::::::::::::::: {#enumerations .classref-descriptions-group .section}
## Enumerations

enum **JointType**: :ref:\`🔗\<enum_PhysicsServer3D_JointType\>\`

:ref:\`JointType\<enum_PhysicsServer3D_JointType\>\` **JOINT_TYPE_PIN**
= `0`{.docutils .literal}

The :ref:\`Joint3D\<class_Joint3D\>\` is a
:ref:\`PinJoint3D\<class_PinJoint3D\>\`.

:ref:\`JointType\<enum_PhysicsServer3D_JointType\>\`
**JOINT_TYPE_HINGE** = `1`{.docutils .literal}

The :ref:\`Joint3D\<class_Joint3D\>\` is a
:ref:\`HingeJoint3D\<class_HingeJoint3D\>\`.

:ref:\`JointType\<enum_PhysicsServer3D_JointType\>\`
**JOINT_TYPE_SLIDER** = `2`{.docutils .literal}

The :ref:\`Joint3D\<class_Joint3D\>\` is a
:ref:\`SliderJoint3D\<class_SliderJoint3D\>\`.

:ref:\`JointType\<enum_PhysicsServer3D_JointType\>\`
**JOINT_TYPE_CONE_TWIST** = `3`{.docutils .literal}

The :ref:\`Joint3D\<class_Joint3D\>\` is a
:ref:\`ConeTwistJoint3D\<class_ConeTwistJoint3D\>\`.

:ref:\`JointType\<enum_PhysicsServer3D_JointType\>\` **JOINT_TYPE_6DOF**
= `4`{.docutils .literal}

The :ref:\`Joint3D\<class_Joint3D\>\` is a
:ref:\`Generic6DOFJoint3D\<class_Generic6DOFJoint3D\>\`.

:ref:\`JointType\<enum_PhysicsServer3D_JointType\>\` **JOINT_TYPE_MAX**
= `5`{.docutils .literal}

Represents the size of the
:ref:\`JointType\<enum_PhysicsServer3D_JointType\>\` enum.

------------------------------------------------------------------------

enum **PinJointParam**:
:ref:\`🔗\<enum_PhysicsServer3D_PinJointParam\>\`

:ref:\`PinJointParam\<enum_PhysicsServer3D_PinJointParam\>\`
**PIN_JOINT_BIAS** = `0`{.docutils .literal}

The strength with which the pinned objects try to stay in positional
relation to each other.

The higher, the stronger.

:ref:\`PinJointParam\<enum_PhysicsServer3D_PinJointParam\>\`
**PIN_JOINT_DAMPING** = `1`{.docutils .literal}

The strength with which the pinned objects try to stay in velocity
relation to each other.

The higher, the stronger.

:ref:\`PinJointParam\<enum_PhysicsServer3D_PinJointParam\>\`
**PIN_JOINT_IMPULSE_CLAMP** = `2`{.docutils .literal}

If above 0, this value is the maximum value for an impulse that this
Joint3D puts on its ends.

------------------------------------------------------------------------

enum **HingeJointParam**:
:ref:\`🔗\<enum_PhysicsServer3D_HingeJointParam\>\`

:ref:\`HingeJointParam\<enum_PhysicsServer3D_HingeJointParam\>\`
**HINGE_JOINT_BIAS** = `0`{.docutils .literal}

The speed with which the two bodies get pulled together when they move
in different directions.

:ref:\`HingeJointParam\<enum_PhysicsServer3D_HingeJointParam\>\`
**HINGE_JOINT_LIMIT_UPPER** = `1`{.docutils .literal}

The maximum rotation across the Hinge.

:ref:\`HingeJointParam\<enum_PhysicsServer3D_HingeJointParam\>\`
**HINGE_JOINT_LIMIT_LOWER** = `2`{.docutils .literal}

The minimum rotation across the Hinge.

:ref:\`HingeJointParam\<enum_PhysicsServer3D_HingeJointParam\>\`
**HINGE_JOINT_LIMIT_BIAS** = `3`{.docutils .literal}

The speed with which the rotation across the axis perpendicular to the
hinge gets corrected.

:ref:\`HingeJointParam\<enum_PhysicsServer3D_HingeJointParam\>\`
**HINGE_JOINT_LIMIT_SOFTNESS** = `4`{.docutils .literal}

::: {.contribute .docutils .container}
There is currently no description for this enum. Please help us by
[contributing
one](https://contributing.godotengine.org/en/latest/documentation/class_reference.html){.reference
.external}!
:::

:ref:\`HingeJointParam\<enum_PhysicsServer3D_HingeJointParam\>\`
**HINGE_JOINT_LIMIT_RELAXATION** = `5`{.docutils .literal}

The lower this value, the more the rotation gets slowed down.

:ref:\`HingeJointParam\<enum_PhysicsServer3D_HingeJointParam\>\`
**HINGE_JOINT_MOTOR_TARGET_VELOCITY** = `6`{.docutils .literal}

Target speed for the motor.

:ref:\`HingeJointParam\<enum_PhysicsServer3D_HingeJointParam\>\`
**HINGE_JOINT_MOTOR_MAX_IMPULSE** = `7`{.docutils .literal}

Maximum acceleration for the motor.

------------------------------------------------------------------------

enum **HingeJointFlag**:
:ref:\`🔗\<enum_PhysicsServer3D_HingeJointFlag\>\`

:ref:\`HingeJointFlag\<enum_PhysicsServer3D_HingeJointFlag\>\`
**HINGE_JOINT_FLAG_USE_LIMIT** = `0`{.docutils .literal}

If `true`{.docutils .literal}, the Hinge has a maximum and a minimum
rotation.

:ref:\`HingeJointFlag\<enum_PhysicsServer3D_HingeJointFlag\>\`
**HINGE_JOINT_FLAG_ENABLE_MOTOR** = `1`{.docutils .literal}

If `true`{.docutils .literal}, a motor turns the Hinge.

------------------------------------------------------------------------

enum **SliderJointParam**:
:ref:\`🔗\<enum_PhysicsServer3D_SliderJointParam\>\`

:ref:\`SliderJointParam\<enum_PhysicsServer3D_SliderJointParam\>\`
**SLIDER_JOINT_LINEAR_LIMIT_UPPER** = `0`{.docutils .literal}

The maximum difference between the pivot points on their X axis before
damping happens.

:ref:\`SliderJointParam\<enum_PhysicsServer3D_SliderJointParam\>\`
**SLIDER_JOINT_LINEAR_LIMIT_LOWER** = `1`{.docutils .literal}

The minimum difference between the pivot points on their X axis before
damping happens.

:ref:\`SliderJointParam\<enum_PhysicsServer3D_SliderJointParam\>\`
**SLIDER_JOINT_LINEAR_LIMIT_SOFTNESS** = `2`{.docutils .literal}

A factor applied to the movement across the slider axis once the limits
get surpassed. The lower, the slower the movement.

:ref:\`SliderJointParam\<enum_PhysicsServer3D_SliderJointParam\>\`
**SLIDER_JOINT_LINEAR_LIMIT_RESTITUTION** = `3`{.docutils .literal}

The amount of restitution once the limits are surpassed. The lower, the
more velocity-energy gets lost.

:ref:\`SliderJointParam\<enum_PhysicsServer3D_SliderJointParam\>\`
**SLIDER_JOINT_LINEAR_LIMIT_DAMPING** = `4`{.docutils .literal}

The amount of damping once the slider limits are surpassed.

:ref:\`SliderJointParam\<enum_PhysicsServer3D_SliderJointParam\>\`
**SLIDER_JOINT_LINEAR_MOTION_SOFTNESS** = `5`{.docutils .literal}

A factor applied to the movement across the slider axis as long as the
slider is in the limits. The lower, the slower the movement.

:ref:\`SliderJointParam\<enum_PhysicsServer3D_SliderJointParam\>\`
**SLIDER_JOINT_LINEAR_MOTION_RESTITUTION** = `6`{.docutils .literal}

The amount of restitution inside the slider limits.

:ref:\`SliderJointParam\<enum_PhysicsServer3D_SliderJointParam\>\`
**SLIDER_JOINT_LINEAR_MOTION_DAMPING** = `7`{.docutils .literal}

The amount of damping inside the slider limits.

:ref:\`SliderJointParam\<enum_PhysicsServer3D_SliderJointParam\>\`
**SLIDER_JOINT_LINEAR_ORTHOGONAL_SOFTNESS** = `8`{.docutils .literal}

A factor applied to the movement across axes orthogonal to the slider.

:ref:\`SliderJointParam\<enum_PhysicsServer3D_SliderJointParam\>\`
**SLIDER_JOINT_LINEAR_ORTHOGONAL_RESTITUTION** = `9`{.docutils .literal}

The amount of restitution when movement is across axes orthogonal to the
slider.

:ref:\`SliderJointParam\<enum_PhysicsServer3D_SliderJointParam\>\`
**SLIDER_JOINT_LINEAR_ORTHOGONAL_DAMPING** = `10`{.docutils .literal}

The amount of damping when movement is across axes orthogonal to the
slider.

:ref:\`SliderJointParam\<enum_PhysicsServer3D_SliderJointParam\>\`
**SLIDER_JOINT_ANGULAR_LIMIT_UPPER** = `11`{.docutils .literal}

The upper limit of rotation in the slider.

:ref:\`SliderJointParam\<enum_PhysicsServer3D_SliderJointParam\>\`
**SLIDER_JOINT_ANGULAR_LIMIT_LOWER** = `12`{.docutils .literal}

The lower limit of rotation in the slider.

:ref:\`SliderJointParam\<enum_PhysicsServer3D_SliderJointParam\>\`
**SLIDER_JOINT_ANGULAR_LIMIT_SOFTNESS** = `13`{.docutils .literal}

A factor applied to the all rotation once the limit is surpassed.

:ref:\`SliderJointParam\<enum_PhysicsServer3D_SliderJointParam\>\`
**SLIDER_JOINT_ANGULAR_LIMIT_RESTITUTION** = `14`{.docutils .literal}

The amount of restitution of the rotation when the limit is surpassed.

:ref:\`SliderJointParam\<enum_PhysicsServer3D_SliderJointParam\>\`
**SLIDER_JOINT_ANGULAR_LIMIT_DAMPING** = `15`{.docutils .literal}

The amount of damping of the rotation when the limit is surpassed.

:ref:\`SliderJointParam\<enum_PhysicsServer3D_SliderJointParam\>\`
**SLIDER_JOINT_ANGULAR_MOTION_SOFTNESS** = `16`{.docutils .literal}

A factor that gets applied to the all rotation in the limits.

:ref:\`SliderJointParam\<enum_PhysicsServer3D_SliderJointParam\>\`
**SLIDER_JOINT_ANGULAR_MOTION_RESTITUTION** = `17`{.docutils .literal}

The amount of restitution of the rotation in the limits.

:ref:\`SliderJointParam\<enum_PhysicsServer3D_SliderJointParam\>\`
**SLIDER_JOINT_ANGULAR_MOTION_DAMPING** = `18`{.docutils .literal}

The amount of damping of the rotation in the limits.

:ref:\`SliderJointParam\<enum_PhysicsServer3D_SliderJointParam\>\`
**SLIDER_JOINT_ANGULAR_ORTHOGONAL_SOFTNESS** = `19`{.docutils .literal}

A factor that gets applied to the all rotation across axes orthogonal to
the slider.

:ref:\`SliderJointParam\<enum_PhysicsServer3D_SliderJointParam\>\`
**SLIDER_JOINT_ANGULAR_ORTHOGONAL_RESTITUTION** = `20`{.docutils
.literal}

The amount of restitution of the rotation across axes orthogonal to the
slider.

:ref:\`SliderJointParam\<enum_PhysicsServer3D_SliderJointParam\>\`
**SLIDER_JOINT_ANGULAR_ORTHOGONAL_DAMPING** = `21`{.docutils .literal}

The amount of damping of the rotation across axes orthogonal to the
slider.

:ref:\`SliderJointParam\<enum_PhysicsServer3D_SliderJointParam\>\`
**SLIDER_JOINT_MAX** = `22`{.docutils .literal}

Represents the size of the
:ref:\`SliderJointParam\<enum_PhysicsServer3D_SliderJointParam\>\` enum.

------------------------------------------------------------------------

enum **ConeTwistJointParam**:
:ref:\`🔗\<enum_PhysicsServer3D_ConeTwistJointParam\>\`

:ref:\`ConeTwistJointParam\<enum_PhysicsServer3D_ConeTwistJointParam\>\`
**CONE_TWIST_JOINT_SWING_SPAN** = `0`{.docutils .literal}

Swing is rotation from side to side, around the axis perpendicular to
the twist axis.

The swing span defines, how much rotation will not get corrected along
the swing axis.

Could be defined as looseness in the
:ref:\`ConeTwistJoint3D\<class_ConeTwistJoint3D\>\`.

If below 0.05, this behavior is locked.

:ref:\`ConeTwistJointParam\<enum_PhysicsServer3D_ConeTwistJointParam\>\`
**CONE_TWIST_JOINT_TWIST_SPAN** = `1`{.docutils .literal}

Twist is the rotation around the twist axis, this value defined how far
the joint can twist.

Twist is locked if below 0.05.

:ref:\`ConeTwistJointParam\<enum_PhysicsServer3D_ConeTwistJointParam\>\`
**CONE_TWIST_JOINT_BIAS** = `2`{.docutils .literal}

The speed with which the swing or twist will take place.

The higher, the faster.

:ref:\`ConeTwistJointParam\<enum_PhysicsServer3D_ConeTwistJointParam\>\`
**CONE_TWIST_JOINT_SOFTNESS** = `3`{.docutils .literal}

The ease with which the Joint3D twists, if it\'s too low, it takes more
force to twist the joint.

:ref:\`ConeTwistJointParam\<enum_PhysicsServer3D_ConeTwistJointParam\>\`
**CONE_TWIST_JOINT_RELAXATION** = `4`{.docutils .literal}

Defines, how fast the swing- and twist-speed-difference on both sides
gets synced.

------------------------------------------------------------------------

enum **G6DOFJointAxisParam**:
:ref:\`🔗\<enum_PhysicsServer3D_G6DOFJointAxisParam\>\`

:ref:\`G6DOFJointAxisParam\<enum_PhysicsServer3D_G6DOFJointAxisParam\>\`
**G6DOF_JOINT_LINEAR_LOWER_LIMIT** = `0`{.docutils .literal}

The minimum difference between the pivot points\' axes.

:ref:\`G6DOFJointAxisParam\<enum_PhysicsServer3D_G6DOFJointAxisParam\>\`
**G6DOF_JOINT_LINEAR_UPPER_LIMIT** = `1`{.docutils .literal}

The maximum difference between the pivot points\' axes.

:ref:\`G6DOFJointAxisParam\<enum_PhysicsServer3D_G6DOFJointAxisParam\>\`
**G6DOF_JOINT_LINEAR_LIMIT_SOFTNESS** = `2`{.docutils .literal}

A factor that gets applied to the movement across the axes. The lower,
the slower the movement.

:ref:\`G6DOFJointAxisParam\<enum_PhysicsServer3D_G6DOFJointAxisParam\>\`
**G6DOF_JOINT_LINEAR_RESTITUTION** = `3`{.docutils .literal}

The amount of restitution on the axes movement. The lower, the more
velocity-energy gets lost.

:ref:\`G6DOFJointAxisParam\<enum_PhysicsServer3D_G6DOFJointAxisParam\>\`
**G6DOF_JOINT_LINEAR_DAMPING** = `4`{.docutils .literal}

The amount of damping that happens at the linear motion across the axes.

:ref:\`G6DOFJointAxisParam\<enum_PhysicsServer3D_G6DOFJointAxisParam\>\`
**G6DOF_JOINT_LINEAR_MOTOR_TARGET_VELOCITY** = `5`{.docutils .literal}

The velocity that the joint\'s linear motor will attempt to reach.

:ref:\`G6DOFJointAxisParam\<enum_PhysicsServer3D_G6DOFJointAxisParam\>\`
**G6DOF_JOINT_LINEAR_MOTOR_FORCE_LIMIT** = `6`{.docutils .literal}

The maximum force that the linear motor can apply while trying to reach
the target velocity.

:ref:\`G6DOFJointAxisParam\<enum_PhysicsServer3D_G6DOFJointAxisParam\>\`
**G6DOF_JOINT_LINEAR_SPRING_STIFFNESS** = `7`{.docutils .literal}

::: {.contribute .docutils .container}
There is currently no description for this enum. Please help us by
[contributing
one](https://contributing.godotengine.org/en/latest/documentation/class_reference.html){.reference
.external}!
:::

:ref:\`G6DOFJointAxisParam\<enum_PhysicsServer3D_G6DOFJointAxisParam\>\`
**G6DOF_JOINT_LINEAR_SPRING_DAMPING** = `8`{.docutils .literal}

::: {.contribute .docutils .container}
There is currently no description for this enum. Please help us by
[contributing
one](https://contributing.godotengine.org/en/latest/documentation/class_reference.html){.reference
.external}!
:::

:ref:\`G6DOFJointAxisParam\<enum_PhysicsServer3D_G6DOFJointAxisParam\>\`
**G6DOF_JOINT_LINEAR_SPRING_EQUILIBRIUM_POINT** = `9`{.docutils
.literal}

::: {.contribute .docutils .container}
There is currently no description for this enum. Please help us by
[contributing
one](https://contributing.godotengine.org/en/latest/documentation/class_reference.html){.reference
.external}!
:::

:ref:\`G6DOFJointAxisParam\<enum_PhysicsServer3D_G6DOFJointAxisParam\>\`
**G6DOF_JOINT_ANGULAR_LOWER_LIMIT** = `10`{.docutils .literal}

The minimum rotation in negative direction to break loose and rotate
around the axes.

:ref:\`G6DOFJointAxisParam\<enum_PhysicsServer3D_G6DOFJointAxisParam\>\`
**G6DOF_JOINT_ANGULAR_UPPER_LIMIT** = `11`{.docutils .literal}

The minimum rotation in positive direction to break loose and rotate
around the axes.

:ref:\`G6DOFJointAxisParam\<enum_PhysicsServer3D_G6DOFJointAxisParam\>\`
**G6DOF_JOINT_ANGULAR_LIMIT_SOFTNESS** = `12`{.docutils .literal}

A factor that gets multiplied onto all rotations across the axes.

:ref:\`G6DOFJointAxisParam\<enum_PhysicsServer3D_G6DOFJointAxisParam\>\`
**G6DOF_JOINT_ANGULAR_DAMPING** = `13`{.docutils .literal}

The amount of rotational damping across the axes. The lower, the more
damping occurs.

:ref:\`G6DOFJointAxisParam\<enum_PhysicsServer3D_G6DOFJointAxisParam\>\`
**G6DOF_JOINT_ANGULAR_RESTITUTION** = `14`{.docutils .literal}

The amount of rotational restitution across the axes. The lower, the
more restitution occurs.

:ref:\`G6DOFJointAxisParam\<enum_PhysicsServer3D_G6DOFJointAxisParam\>\`
**G6DOF_JOINT_ANGULAR_FORCE_LIMIT** = `15`{.docutils .literal}

The maximum amount of force that can occur, when rotating around the
axes.

:ref:\`G6DOFJointAxisParam\<enum_PhysicsServer3D_G6DOFJointAxisParam\>\`
**G6DOF_JOINT_ANGULAR_ERP** = `16`{.docutils .literal}

When correcting the crossing of limits in rotation across the axes, this
error tolerance factor defines how much the correction gets slowed down.
The lower, the slower.

:ref:\`G6DOFJointAxisParam\<enum_PhysicsServer3D_G6DOFJointAxisParam\>\`
**G6DOF_JOINT_ANGULAR_MOTOR_TARGET_VELOCITY** = `17`{.docutils .literal}

Target speed for the motor at the axes.

:ref:\`G6DOFJointAxisParam\<enum_PhysicsServer3D_G6DOFJointAxisParam\>\`
**G6DOF_JOINT_ANGULAR_MOTOR_FORCE_LIMIT** = `18`{.docutils .literal}

Maximum acceleration for the motor at the axes.

:ref:\`G6DOFJointAxisParam\<enum_PhysicsServer3D_G6DOFJointAxisParam\>\`
**G6DOF_JOINT_ANGULAR_SPRING_STIFFNESS** = `19`{.docutils .literal}

::: {.contribute .docutils .container}
There is currently no description for this enum. Please help us by
[contributing
one](https://contributing.godotengine.org/en/latest/documentation/class_reference.html){.reference
.external}!
:::

:ref:\`G6DOFJointAxisParam\<enum_PhysicsServer3D_G6DOFJointAxisParam\>\`
**G6DOF_JOINT_ANGULAR_SPRING_DAMPING** = `20`{.docutils .literal}

::: {.contribute .docutils .container}
There is currently no description for this enum. Please help us by
[contributing
one](https://contributing.godotengine.org/en/latest/documentation/class_reference.html){.reference
.external}!
:::

:ref:\`G6DOFJointAxisParam\<enum_PhysicsServer3D_G6DOFJointAxisParam\>\`
**G6DOF_JOINT_ANGULAR_SPRING_EQUILIBRIUM_POINT** = `21`{.docutils
.literal}

::: {.contribute .docutils .container}
There is currently no description for this enum. Please help us by
[contributing
one](https://contributing.godotengine.org/en/latest/documentation/class_reference.html){.reference
.external}!
:::

:ref:\`G6DOFJointAxisParam\<enum_PhysicsServer3D_G6DOFJointAxisParam\>\`
**G6DOF_JOINT_MAX** = `22`{.docutils .literal}

Represents the size of the
:ref:\`G6DOFJointAxisParam\<enum_PhysicsServer3D_G6DOFJointAxisParam\>\`
enum.

------------------------------------------------------------------------

enum **G6DOFJointAxisFlag**:
:ref:\`🔗\<enum_PhysicsServer3D_G6DOFJointAxisFlag\>\`

:ref:\`G6DOFJointAxisFlag\<enum_PhysicsServer3D_G6DOFJointAxisFlag\>\`
**G6DOF_JOINT_FLAG_ENABLE_LINEAR_LIMIT** = `0`{.docutils .literal}

If set, linear motion is possible within the given limits.

:ref:\`G6DOFJointAxisFlag\<enum_PhysicsServer3D_G6DOFJointAxisFlag\>\`
**G6DOF_JOINT_FLAG_ENABLE_ANGULAR_LIMIT** = `1`{.docutils .literal}

If set, rotational motion is possible.

:ref:\`G6DOFJointAxisFlag\<enum_PhysicsServer3D_G6DOFJointAxisFlag\>\`
**G6DOF_JOINT_FLAG_ENABLE_ANGULAR_SPRING** = `2`{.docutils .literal}

::: {.contribute .docutils .container}
There is currently no description for this enum. Please help us by
[contributing
one](https://contributing.godotengine.org/en/latest/documentation/class_reference.html){.reference
.external}!
:::

:ref:\`G6DOFJointAxisFlag\<enum_PhysicsServer3D_G6DOFJointAxisFlag\>\`
**G6DOF_JOINT_FLAG_ENABLE_LINEAR_SPRING** = `3`{.docutils .literal}

::: {.contribute .docutils .container}
There is currently no description for this enum. Please help us by
[contributing
one](https://contributing.godotengine.org/en/latest/documentation/class_reference.html){.reference
.external}!
:::

:ref:\`G6DOFJointAxisFlag\<enum_PhysicsServer3D_G6DOFJointAxisFlag\>\`
**G6DOF_JOINT_FLAG_ENABLE_MOTOR** = `4`{.docutils .literal}

If set, there is a rotational motor across these axes.

:ref:\`G6DOFJointAxisFlag\<enum_PhysicsServer3D_G6DOFJointAxisFlag\>\`
**G6DOF_JOINT_FLAG_ENABLE_LINEAR_MOTOR** = `5`{.docutils .literal}

If set, there is a linear motor on this axis that targets a specific
velocity.

:ref:\`G6DOFJointAxisFlag\<enum_PhysicsServer3D_G6DOFJointAxisFlag\>\`
**G6DOF_JOINT_FLAG_MAX** = `6`{.docutils .literal}

Represents the size of the
:ref:\`G6DOFJointAxisFlag\<enum_PhysicsServer3D_G6DOFJointAxisFlag\>\`
enum.

------------------------------------------------------------------------

enum **ShapeType**: :ref:\`🔗\<enum_PhysicsServer3D_ShapeType\>\`

:ref:\`ShapeType\<enum_PhysicsServer3D_ShapeType\>\`
**SHAPE_WORLD_BOUNDARY** = `0`{.docutils .literal}

Constant for creating a world boundary shape (used by the
:ref:\`WorldBoundaryShape3D\<class_WorldBoundaryShape3D\>\` resource).

:ref:\`ShapeType\<enum_PhysicsServer3D_ShapeType\>\`
**SHAPE_SEPARATION_RAY** = `1`{.docutils .literal}

Constant for creating a separation ray shape (used by the
:ref:\`SeparationRayShape3D\<class_SeparationRayShape3D\>\` resource).

:ref:\`ShapeType\<enum_PhysicsServer3D_ShapeType\>\` **SHAPE_SPHERE** =
`2`{.docutils .literal}

Constant for creating a sphere shape (used by the
:ref:\`SphereShape3D\<class_SphereShape3D\>\` resource).

:ref:\`ShapeType\<enum_PhysicsServer3D_ShapeType\>\` **SHAPE_BOX** =
`3`{.docutils .literal}

Constant for creating a box shape (used by the
:ref:\`BoxShape3D\<class_BoxShape3D\>\` resource).

:ref:\`ShapeType\<enum_PhysicsServer3D_ShapeType\>\` **SHAPE_CAPSULE** =
`4`{.docutils .literal}

Constant for creating a capsule shape (used by the
:ref:\`CapsuleShape3D\<class_CapsuleShape3D\>\` resource).

:ref:\`ShapeType\<enum_PhysicsServer3D_ShapeType\>\` **SHAPE_CYLINDER**
= `5`{.docutils .literal}

Constant for creating a cylinder shape (used by the
:ref:\`CylinderShape3D\<class_CylinderShape3D\>\` resource).

:ref:\`ShapeType\<enum_PhysicsServer3D_ShapeType\>\`
**SHAPE_CONVEX_POLYGON** = `6`{.docutils .literal}

Constant for creating a convex polygon shape (used by the
:ref:\`ConvexPolygonShape3D\<class_ConvexPolygonShape3D\>\` resource).

:ref:\`ShapeType\<enum_PhysicsServer3D_ShapeType\>\`
**SHAPE_CONCAVE_POLYGON** = `7`{.docutils .literal}

Constant for creating a concave polygon (trimesh) shape (used by the
:ref:\`ConcavePolygonShape3D\<class_ConcavePolygonShape3D\>\` resource).

:ref:\`ShapeType\<enum_PhysicsServer3D_ShapeType\>\` **SHAPE_HEIGHTMAP**
= `8`{.docutils .literal}

Constant for creating a heightmap shape (used by the
:ref:\`HeightMapShape3D\<class_HeightMapShape3D\>\` resource).

:ref:\`ShapeType\<enum_PhysicsServer3D_ShapeType\>\` **SHAPE_SOFT_BODY**
= `9`{.docutils .literal}

Constant used internally for a soft body shape. Any attempt to create
this kind of shape results in an error.

:ref:\`ShapeType\<enum_PhysicsServer3D_ShapeType\>\` **SHAPE_CUSTOM** =
`10`{.docutils .literal}

Constant used internally for a custom shape. Any attempt to create this
kind of shape results in an error when using Godot Physics or Jolt
Physics.

------------------------------------------------------------------------

enum **AreaParameter**:
:ref:\`🔗\<enum_PhysicsServer3D_AreaParameter\>\`

:ref:\`AreaParameter\<enum_PhysicsServer3D_AreaParameter\>\`
**AREA_PARAM_GRAVITY_OVERRIDE_MODE** = `0`{.docutils .literal}

Constant to set/get gravity override mode in an area. See
:ref:\`AreaSpaceOverrideMode\<enum_PhysicsServer3D_AreaSpaceOverrideMode\>\`
for possible values.

:ref:\`AreaParameter\<enum_PhysicsServer3D_AreaParameter\>\`
**AREA_PARAM_GRAVITY** = `1`{.docutils .literal}

Constant to set/get gravity strength in an area.

:ref:\`AreaParameter\<enum_PhysicsServer3D_AreaParameter\>\`
**AREA_PARAM_GRAVITY_VECTOR** = `2`{.docutils .literal}

Constant to set/get gravity vector/center in an area.

:ref:\`AreaParameter\<enum_PhysicsServer3D_AreaParameter\>\`
**AREA_PARAM_GRAVITY_IS_POINT** = `3`{.docutils .literal}

Constant to set/get whether the gravity vector of an area is a
direction, or a center point.

:ref:\`AreaParameter\<enum_PhysicsServer3D_AreaParameter\>\`
**AREA_PARAM_GRAVITY_POINT_UNIT_DISTANCE** = `4`{.docutils .literal}

Constant to set/get the distance at which the gravity strength is equal
to the gravity controlled by
:ref:\`AREA_PARAM_GRAVITY\<class_PhysicsServer3D_constant_AREA_PARAM_GRAVITY\>\`.
For example, on a planet 100 meters in radius with a surface gravity of
4.0 m/s², set the gravity to 4.0 and the unit distance to 100.0. The
gravity will have falloff according to the inverse square law, so in the
example, at 200 meters from the center the gravity will be 1.0 m/s²
(twice the distance, 1/4th the gravity), at 50 meters it will be 16.0
m/s² (half the distance, 4x the gravity), and so on.

The above is true only when the unit distance is a positive number. When
this is set to 0.0, the gravity will be constant regardless of distance.

:ref:\`AreaParameter\<enum_PhysicsServer3D_AreaParameter\>\`
**AREA_PARAM_LINEAR_DAMP_OVERRIDE_MODE** = `5`{.docutils .literal}

Constant to set/get linear damping override mode in an area. See
:ref:\`AreaSpaceOverrideMode\<enum_PhysicsServer3D_AreaSpaceOverrideMode\>\`
for possible values.

:ref:\`AreaParameter\<enum_PhysicsServer3D_AreaParameter\>\`
**AREA_PARAM_LINEAR_DAMP** = `6`{.docutils .literal}

Constant to set/get the linear damping factor of an area.

:ref:\`AreaParameter\<enum_PhysicsServer3D_AreaParameter\>\`
**AREA_PARAM_ANGULAR_DAMP_OVERRIDE_MODE** = `7`{.docutils .literal}

Constant to set/get angular damping override mode in an area. See
:ref:\`AreaSpaceOverrideMode\<enum_PhysicsServer3D_AreaSpaceOverrideMode\>\`
for possible values.

:ref:\`AreaParameter\<enum_PhysicsServer3D_AreaParameter\>\`
**AREA_PARAM_ANGULAR_DAMP** = `8`{.docutils .literal}

Constant to set/get the angular damping factor of an area.

:ref:\`AreaParameter\<enum_PhysicsServer3D_AreaParameter\>\`
**AREA_PARAM_PRIORITY** = `9`{.docutils .literal}

Constant to set/get the priority (order of processing) of an area.

:ref:\`AreaParameter\<enum_PhysicsServer3D_AreaParameter\>\`
**AREA_PARAM_WIND_FORCE_MAGNITUDE** = `10`{.docutils .literal}

Constant to set/get the magnitude of area-specific wind force. This wind
force only applies to :ref:\`SoftBody3D\<class_SoftBody3D\>\` nodes.
Other physics bodies are currently not affected by wind.

:ref:\`AreaParameter\<enum_PhysicsServer3D_AreaParameter\>\`
**AREA_PARAM_WIND_SOURCE** = `11`{.docutils .literal}

Constant to set/get the 3D vector that specifies the origin from which
an area-specific wind blows.

:ref:\`AreaParameter\<enum_PhysicsServer3D_AreaParameter\>\`
**AREA_PARAM_WIND_DIRECTION** = `12`{.docutils .literal}

Constant to set/get the 3D vector that specifies the direction in which
an area-specific wind blows.

:ref:\`AreaParameter\<enum_PhysicsServer3D_AreaParameter\>\`
**AREA_PARAM_WIND_ATTENUATION_FACTOR** = `13`{.docutils .literal}

Constant to set/get the exponential rate at which wind force decreases
with distance from its origin.

------------------------------------------------------------------------

enum **AreaSpaceOverrideMode**:
:ref:\`🔗\<enum_PhysicsServer3D_AreaSpaceOverrideMode\>\`

:ref:\`AreaSpaceOverrideMode\<enum_PhysicsServer3D_AreaSpaceOverrideMode\>\`
**AREA_SPACE_OVERRIDE_DISABLED** = `0`{.docutils .literal}

This area does not affect gravity/damp. These are generally areas that
exist only to detect collisions, and objects entering or exiting them.

:ref:\`AreaSpaceOverrideMode\<enum_PhysicsServer3D_AreaSpaceOverrideMode\>\`
**AREA_SPACE_OVERRIDE_COMBINE** = `1`{.docutils .literal}

This area adds its gravity/damp values to whatever has been calculated
so far. This way, many overlapping areas can combine their physics to
make interesting effects.

:ref:\`AreaSpaceOverrideMode\<enum_PhysicsServer3D_AreaSpaceOverrideMode\>\`
**AREA_SPACE_OVERRIDE_COMBINE_REPLACE** = `2`{.docutils .literal}

This area adds its gravity/damp values to whatever has been calculated
so far. Then stops taking into account the rest of the areas, even the
default one.

:ref:\`AreaSpaceOverrideMode\<enum_PhysicsServer3D_AreaSpaceOverrideMode\>\`
**AREA_SPACE_OVERRIDE_REPLACE** = `3`{.docutils .literal}

This area replaces any gravity/damp, even the default one, and stops
taking into account the rest of the areas.

:ref:\`AreaSpaceOverrideMode\<enum_PhysicsServer3D_AreaSpaceOverrideMode\>\`
**AREA_SPACE_OVERRIDE_REPLACE_COMBINE** = `4`{.docutils .literal}

This area replaces any gravity/damp calculated so far, but keeps
calculating the rest of the areas, down to the default one.

------------------------------------------------------------------------

enum **BodyMode**: :ref:\`🔗\<enum_PhysicsServer3D_BodyMode\>\`

:ref:\`BodyMode\<enum_PhysicsServer3D_BodyMode\>\` **BODY_MODE_STATIC**
= `0`{.docutils .literal}

Constant for static bodies. In this mode, a body can be only moved by
user code and doesn\'t collide with other bodies along its path when
moved.

:ref:\`BodyMode\<enum_PhysicsServer3D_BodyMode\>\`
**BODY_MODE_KINEMATIC** = `1`{.docutils .literal}

Constant for kinematic bodies. In this mode, a body can be only moved by
user code and collides with other bodies along its path.

:ref:\`BodyMode\<enum_PhysicsServer3D_BodyMode\>\` **BODY_MODE_RIGID** =
`2`{.docutils .literal}

Constant for rigid bodies. In this mode, a body can be pushed by other
bodies and has forces applied.

:ref:\`BodyMode\<enum_PhysicsServer3D_BodyMode\>\`
**BODY_MODE_RIGID_LINEAR** = `3`{.docutils .literal}

Constant for linear rigid bodies. In this mode, a body can not rotate,
and only its linear velocity is affected by external forces.

------------------------------------------------------------------------

enum **BodyParameter**:
:ref:\`🔗\<enum_PhysicsServer3D_BodyParameter\>\`

:ref:\`BodyParameter\<enum_PhysicsServer3D_BodyParameter\>\`
**BODY_PARAM_BOUNCE** = `0`{.docutils .literal}

Constant to set/get a body\'s bounce factor.

:ref:\`BodyParameter\<enum_PhysicsServer3D_BodyParameter\>\`
**BODY_PARAM_FRICTION** = `1`{.docutils .literal}

Constant to set/get a body\'s friction.

:ref:\`BodyParameter\<enum_PhysicsServer3D_BodyParameter\>\`
**BODY_PARAM_MASS** = `2`{.docutils .literal}

Constant to set/get a body\'s mass.

:ref:\`BodyParameter\<enum_PhysicsServer3D_BodyParameter\>\`
**BODY_PARAM_INERTIA** = `3`{.docutils .literal}

Constant to set/get a body\'s inertia.

:ref:\`BodyParameter\<enum_PhysicsServer3D_BodyParameter\>\`
**BODY_PARAM_CENTER_OF_MASS** = `4`{.docutils .literal}

Constant to set/get a body\'s center of mass position in the body\'s
local coordinate system.

:ref:\`BodyParameter\<enum_PhysicsServer3D_BodyParameter\>\`
**BODY_PARAM_GRAVITY_SCALE** = `5`{.docutils .literal}

Constant to set/get a body\'s gravity multiplier.

:ref:\`BodyParameter\<enum_PhysicsServer3D_BodyParameter\>\`
**BODY_PARAM_LINEAR_DAMP_MODE** = `6`{.docutils .literal}

Constant to set/get a body\'s linear damping mode. See
:ref:\`BodyDampMode\<enum_PhysicsServer3D_BodyDampMode\>\` for possible
values.

:ref:\`BodyParameter\<enum_PhysicsServer3D_BodyParameter\>\`
**BODY_PARAM_ANGULAR_DAMP_MODE** = `7`{.docutils .literal}

Constant to set/get a body\'s angular damping mode. See
:ref:\`BodyDampMode\<enum_PhysicsServer3D_BodyDampMode\>\` for possible
values.

:ref:\`BodyParameter\<enum_PhysicsServer3D_BodyParameter\>\`
**BODY_PARAM_LINEAR_DAMP** = `8`{.docutils .literal}

Constant to set/get a body\'s linear damping factor.

:ref:\`BodyParameter\<enum_PhysicsServer3D_BodyParameter\>\`
**BODY_PARAM_ANGULAR_DAMP** = `9`{.docutils .literal}

Constant to set/get a body\'s angular damping factor.

:ref:\`BodyParameter\<enum_PhysicsServer3D_BodyParameter\>\`
**BODY_PARAM_MAX** = `10`{.docutils .literal}

Represents the size of the
:ref:\`BodyParameter\<enum_PhysicsServer3D_BodyParameter\>\` enum.

------------------------------------------------------------------------

enum **BodyDampMode**: :ref:\`🔗\<enum_PhysicsServer3D_BodyDampMode\>\`

:ref:\`BodyDampMode\<enum_PhysicsServer3D_BodyDampMode\>\`
**BODY_DAMP_MODE_COMBINE** = `0`{.docutils .literal}

The body\'s damping value is added to any value set in areas or the
default value.

:ref:\`BodyDampMode\<enum_PhysicsServer3D_BodyDampMode\>\`
**BODY_DAMP_MODE_REPLACE** = `1`{.docutils .literal}

The body\'s damping value replaces any value set in areas or the default
value.

------------------------------------------------------------------------

enum **BodyState**: :ref:\`🔗\<enum_PhysicsServer3D_BodyState\>\`

:ref:\`BodyState\<enum_PhysicsServer3D_BodyState\>\`
**BODY_STATE_TRANSFORM** = `0`{.docutils .literal}

Constant to set/get the current transform matrix of the body.

:ref:\`BodyState\<enum_PhysicsServer3D_BodyState\>\`
**BODY_STATE_LINEAR_VELOCITY** = `1`{.docutils .literal}

Constant to set/get the current linear velocity of the body.

:ref:\`BodyState\<enum_PhysicsServer3D_BodyState\>\`
**BODY_STATE_ANGULAR_VELOCITY** = `2`{.docutils .literal}

Constant to set/get the current angular velocity of the body.

:ref:\`BodyState\<enum_PhysicsServer3D_BodyState\>\`
**BODY_STATE_SLEEPING** = `3`{.docutils .literal}

Constant to sleep/wake up a body, or to get whether it is sleeping.

:ref:\`BodyState\<enum_PhysicsServer3D_BodyState\>\`
**BODY_STATE_CAN_SLEEP** = `4`{.docutils .literal}

Constant to set/get whether the body can sleep.

------------------------------------------------------------------------

enum **AreaBodyStatus**:
:ref:\`🔗\<enum_PhysicsServer3D_AreaBodyStatus\>\`

:ref:\`AreaBodyStatus\<enum_PhysicsServer3D_AreaBodyStatus\>\`
**AREA_BODY_ADDED** = `0`{.docutils .literal}

The value of the first parameter and area callback function receives,
when an object enters one of its shapes.

:ref:\`AreaBodyStatus\<enum_PhysicsServer3D_AreaBodyStatus\>\`
**AREA_BODY_REMOVED** = `1`{.docutils .literal}

The value of the first parameter and area callback function receives,
when an object exits one of its shapes.

------------------------------------------------------------------------

enum **ProcessInfo**: :ref:\`🔗\<enum_PhysicsServer3D_ProcessInfo\>\`

:ref:\`ProcessInfo\<enum_PhysicsServer3D_ProcessInfo\>\`
**INFO_ACTIVE_OBJECTS** = `0`{.docutils .literal}

Constant to get the number of objects that are not sleeping.

:ref:\`ProcessInfo\<enum_PhysicsServer3D_ProcessInfo\>\`
**INFO_COLLISION_PAIRS** = `1`{.docutils .literal}

Constant to get the number of possible collisions.

:ref:\`ProcessInfo\<enum_PhysicsServer3D_ProcessInfo\>\`
**INFO_ISLAND_COUNT** = `2`{.docutils .literal}

Constant to get the number of space regions where a collision could
occur.

------------------------------------------------------------------------

enum **SpaceParameter**:
:ref:\`🔗\<enum_PhysicsServer3D_SpaceParameter\>\`

:ref:\`SpaceParameter\<enum_PhysicsServer3D_SpaceParameter\>\`
**SPACE_PARAM_CONTACT_RECYCLE_RADIUS** = `0`{.docutils .literal}

Constant to set/get the maximum distance a pair of bodies has to move
before their collision status has to be recalculated.

:ref:\`SpaceParameter\<enum_PhysicsServer3D_SpaceParameter\>\`
**SPACE_PARAM_CONTACT_MAX_SEPARATION** = `1`{.docutils .literal}

Constant to set/get the maximum distance a shape can be from another
before they are considered separated and the contact is discarded.

:ref:\`SpaceParameter\<enum_PhysicsServer3D_SpaceParameter\>\`
**SPACE_PARAM_CONTACT_MAX_ALLOWED_PENETRATION** = `2`{.docutils
.literal}

Constant to set/get the maximum distance a shape can penetrate another
shape before it is considered a collision.

:ref:\`SpaceParameter\<enum_PhysicsServer3D_SpaceParameter\>\`
**SPACE_PARAM_CONTACT_DEFAULT_BIAS** = `3`{.docutils .literal}

Constant to set/get the default solver bias for all physics contacts. A
solver bias is a factor controlling how much two objects \"rebound\",
after overlapping, to avoid leaving them in that state because of
numerical imprecision.

:ref:\`SpaceParameter\<enum_PhysicsServer3D_SpaceParameter\>\`
**SPACE_PARAM_BODY_LINEAR_VELOCITY_SLEEP_THRESHOLD** = `4`{.docutils
.literal}

Constant to set/get the threshold linear velocity of activity. A body
marked as potentially inactive for both linear and angular velocity will
be put to sleep after the time given.

:ref:\`SpaceParameter\<enum_PhysicsServer3D_SpaceParameter\>\`
**SPACE_PARAM_BODY_ANGULAR_VELOCITY_SLEEP_THRESHOLD** = `5`{.docutils
.literal}

Constant to set/get the threshold angular velocity of activity. A body
marked as potentially inactive for both linear and angular velocity will
be put to sleep after the time given.

:ref:\`SpaceParameter\<enum_PhysicsServer3D_SpaceParameter\>\`
**SPACE_PARAM_BODY_TIME_TO_SLEEP** = `6`{.docutils .literal}

Constant to set/get the maximum time of activity. A body marked as
potentially inactive for both linear and angular velocity will be put to
sleep after this time.

:ref:\`SpaceParameter\<enum_PhysicsServer3D_SpaceParameter\>\`
**SPACE_PARAM_SOLVER_ITERATIONS** = `7`{.docutils .literal}

Constant to set/get the number of solver iterations for contacts and
constraints. The greater the number of iterations, the more accurate the
collisions and constraints will be. However, a greater number of
iterations requires more CPU power, which can decrease performance.

------------------------------------------------------------------------

enum **BodyAxis**: :ref:\`🔗\<enum_PhysicsServer3D_BodyAxis\>\`

:ref:\`BodyAxis\<enum_PhysicsServer3D_BodyAxis\>\`
**BODY_AXIS_LINEAR_X** = `1`{.docutils .literal}

::: {.contribute .docutils .container}
There is currently no description for this enum. Please help us by
[contributing
one](https://contributing.godotengine.org/en/latest/documentation/class_reference.html){.reference
.external}!
:::

:ref:\`BodyAxis\<enum_PhysicsServer3D_BodyAxis\>\`
**BODY_AXIS_LINEAR_Y** = `2`{.docutils .literal}

::: {.contribute .docutils .container}
There is currently no description for this enum. Please help us by
[contributing
one](https://contributing.godotengine.org/en/latest/documentation/class_reference.html){.reference
.external}!
:::

:ref:\`BodyAxis\<enum_PhysicsServer3D_BodyAxis\>\`
**BODY_AXIS_LINEAR_Z** = `4`{.docutils .literal}

::: {.contribute .docutils .container}
There is currently no description for this enum. Please help us by
[contributing
one](https://contributing.godotengine.org/en/latest/documentation/class_reference.html){.reference
.external}!
:::

:ref:\`BodyAxis\<enum_PhysicsServer3D_BodyAxis\>\`
**BODY_AXIS_ANGULAR_X** = `8`{.docutils .literal}

::: {.contribute .docutils .container}
There is currently no description for this enum. Please help us by
[contributing
one](https://contributing.godotengine.org/en/latest/documentation/class_reference.html){.reference
.external}!
:::

:ref:\`BodyAxis\<enum_PhysicsServer3D_BodyAxis\>\`
**BODY_AXIS_ANGULAR_Y** = `16`{.docutils .literal}

::: {.contribute .docutils .container}
There is currently no description for this enum. Please help us by
[contributing
one](https://contributing.godotengine.org/en/latest/documentation/class_reference.html){.reference
.external}!
:::

:ref:\`BodyAxis\<enum_PhysicsServer3D_BodyAxis\>\`
**BODY_AXIS_ANGULAR_Z** = `32`{.docutils .literal}

::: {.contribute .docutils .container}
There is currently no description for this enum. Please help us by
[contributing
one](https://contributing.godotengine.org/en/latest/documentation/class_reference.html){.reference
.external}!
:::
::::::::::::::::::

------------------------------------------------------------------------

:::::::::::::: {#method-descriptions .classref-descriptions-group .section}
## Method Descriptions

\|void\| **area_add_shape**(area: :ref:\`RID\<class_RID\>\`, shape:
:ref:\`RID\<class_RID\>\`, transform:
:ref:\`Transform3D\<class_Transform3D\>\` = Transform3D(1, 0, 0, 0, 1,
0, 0, 0, 1, 0, 0, 0), disabled: :ref:\`bool\<class_bool\>\` = false)
:ref:\`🔗\<class_PhysicsServer3D_method_area_add_shape\>\`

Adds a shape to the area, along with a transform matrix. Shapes are
usually referenced by their index, so you should track which shape has a
given index.

------------------------------------------------------------------------

\|void\| **area_attach_object_instance_id**(area:
:ref:\`RID\<class_RID\>\`, id: :ref:\`int\<class_int\>\`)
:ref:\`🔗\<class_PhysicsServer3D_method_area_attach_object_instance_id\>\`

Assigns the area to a descendant of :ref:\`Object\<class_Object\>\`, so
it can exist in the node tree.

------------------------------------------------------------------------

\|void\| **area_clear_shapes**(area: :ref:\`RID\<class_RID\>\`)
:ref:\`🔗\<class_PhysicsServer3D_method_area_clear_shapes\>\`

Removes all shapes from an area. It does not delete the shapes, so they
can be reassigned later.

------------------------------------------------------------------------

:ref:\`RID\<class_RID\>\` **area_create**()
:ref:\`🔗\<class_PhysicsServer3D_method_area_create\>\`

Creates a 3D area object in the physics server, and returns the
:ref:\`RID\<class_RID\>\` that identifies it. The default settings for
the created area include a collision layer and mask set to `1`{.docutils
.literal}, and `monitorable`{.docutils .literal} set to
`false`{.docutils .literal}.

Use
:ref:\`area_add_shape()\<class_PhysicsServer3D_method_area_add_shape\>\`
to add shapes to it, use
:ref:\`area_set_transform()\<class_PhysicsServer3D_method_area_set_transform\>\`
to set its transform, and use
:ref:\`area_set_space()\<class_PhysicsServer3D_method_area_set_space\>\`
to add the area to a space. If you want the area to be detectable use
:ref:\`area_set_monitorable()\<class_PhysicsServer3D_method_area_set_monitorable\>\`.

------------------------------------------------------------------------

:ref:\`int\<class_int\>\` **area_get_collision_layer**(area:
:ref:\`RID\<class_RID\>\`) \|const\|
:ref:\`🔗\<class_PhysicsServer3D_method_area_get_collision_layer\>\`

Returns the physics layer or layers an area belongs to.

------------------------------------------------------------------------

:ref:\`int\<class_int\>\` **area_get_collision_mask**(area:
:ref:\`RID\<class_RID\>\`) \|const\|
:ref:\`🔗\<class_PhysicsServer3D_method_area_get_collision_mask\>\`

Returns the physics layer or layers an area can contact with.

------------------------------------------------------------------------

:ref:\`int\<class_int\>\` **area_get_object_instance_id**(area:
:ref:\`RID\<class_RID\>\`) \|const\|
:ref:\`🔗\<class_PhysicsServer3D_method_area_get_object_instance_id\>\`

Gets the instance ID of the object the area is assigned to.

------------------------------------------------------------------------

:ref:\`Variant\<class_Variant\>\` **area_get_param**(area:
:ref:\`RID\<class_RID\>\`, param:
:ref:\`AreaParameter\<enum_PhysicsServer3D_AreaParameter\>\`) \|const\|
:ref:\`🔗\<class_PhysicsServer3D_method_area_get_param\>\`

Returns an area parameter value. A list of available parameters is on
the :ref:\`AreaParameter\<enum_PhysicsServer3D_AreaParameter\>\`
constants.

------------------------------------------------------------------------

:ref:\`RID\<class_RID\>\` **area_get_shape**(area:
:ref:\`RID\<class_RID\>\`, shape_idx: :ref:\`int\<class_int\>\`)
\|const\| :ref:\`🔗\<class_PhysicsServer3D_method_area_get_shape\>\`

Returns the :ref:\`RID\<class_RID\>\` of the nth shape of an area.

------------------------------------------------------------------------

:ref:\`int\<class_int\>\` **area_get_shape_count**(area:
:ref:\`RID\<class_RID\>\`) \|const\|
:ref:\`🔗\<class_PhysicsServer3D_method_area_get_shape_count\>\`

Returns the number of shapes assigned to an area.

------------------------------------------------------------------------

:ref:\`Transform3D\<class_Transform3D\>\`
**area_get_shape_transform**(area: :ref:\`RID\<class_RID\>\`, shape_idx:
:ref:\`int\<class_int\>\`) \|const\|
:ref:\`🔗\<class_PhysicsServer3D_method_area_get_shape_transform\>\`

Returns the transform matrix of a shape within an area.

------------------------------------------------------------------------

:ref:\`RID\<class_RID\>\` **area_get_space**(area:
:ref:\`RID\<class_RID\>\`) \|const\|
:ref:\`🔗\<class_PhysicsServer3D_method_area_get_space\>\`

Returns the space assigned to the area.

------------------------------------------------------------------------

:ref:\`Transform3D\<class_Transform3D\>\` **area_get_transform**(area:
:ref:\`RID\<class_RID\>\`) \|const\|
:ref:\`🔗\<class_PhysicsServer3D_method_area_get_transform\>\`

Returns the transform matrix for an area.

------------------------------------------------------------------------

\|void\| **area_remove_shape**(area: :ref:\`RID\<class_RID\>\`,
shape_idx: :ref:\`int\<class_int\>\`)
:ref:\`🔗\<class_PhysicsServer3D_method_area_remove_shape\>\`

Removes a shape from an area. It does not delete the shape, so it can be
reassigned later.

------------------------------------------------------------------------

\|void\| **area_set_area_monitor_callback**(area:
:ref:\`RID\<class_RID\>\`, callback:
:ref:\`Callable\<class_Callable\>\`)
:ref:\`🔗\<class_PhysicsServer3D_method_area_set_area_monitor_callback\>\`

Sets the area\'s area monitor callback. This callback will be called
when any other (shape of an) area enters or exits (a shape of) the given
area, and must take the following five parameters:

1.  an integer `status`{.docutils .literal}: either
    :ref:\`AREA_BODY_ADDED\<class_PhysicsServer3D_constant_AREA_BODY_ADDED\>\`
    or
    :ref:\`AREA_BODY_REMOVED\<class_PhysicsServer3D_constant_AREA_BODY_REMOVED\>\`
    depending on whether the other area\'s shape entered or exited the
    area,
2.  an :ref:\`RID\<class_RID\>\` `area_rid`{.docutils .literal}: the
    :ref:\`RID\<class_RID\>\` of the other area that entered or exited
    the area,
3.  an integer `instance_id`{.docutils .literal}: the
    `ObjectID`{.docutils .literal} attached to the other area,
4.  an integer `area_shape_idx`{.docutils .literal}: the index of the
    shape of the other area that entered or exited the area,
5.  an integer `self_shape_idx`{.docutils .literal}: the index of the
    shape of the area where the other area entered or exited.

By counting (or keeping track of) the shapes that enter and exit, it can
be determined if an area (with all its shapes) is entering for the first
time or exiting for the last time.

------------------------------------------------------------------------

\|void\| **area_set_collision_layer**(area: :ref:\`RID\<class_RID\>\`,
layer: :ref:\`int\<class_int\>\`)
:ref:\`🔗\<class_PhysicsServer3D_method_area_set_collision_layer\>\`

Assigns the area to one or many physics layers.

------------------------------------------------------------------------

\|void\| **area_set_collision_mask**(area: :ref:\`RID\<class_RID\>\`,
mask: :ref:\`int\<class_int\>\`)
:ref:\`🔗\<class_PhysicsServer3D_method_area_set_collision_mask\>\`

Sets which physics layers the area will monitor.

------------------------------------------------------------------------

\|void\| **area_set_monitor_callback**(area: :ref:\`RID\<class_RID\>\`,
callback: :ref:\`Callable\<class_Callable\>\`)
:ref:\`🔗\<class_PhysicsServer3D_method_area_set_monitor_callback\>\`

Sets the area\'s body monitor callback. This callback will be called
when any other (shape of a) body enters or exits (a shape of) the given
area, and must take the following five parameters:

1.  an integer `status`{.docutils .literal}: either
    :ref:\`AREA_BODY_ADDED\<class_PhysicsServer3D_constant_AREA_BODY_ADDED\>\`
    or
    :ref:\`AREA_BODY_REMOVED\<class_PhysicsServer3D_constant_AREA_BODY_REMOVED\>\`
    depending on whether the other body shape entered or exited the
    area,
2.  an :ref:\`RID\<class_RID\>\` `body_rid`{.docutils .literal}: the
    :ref:\`RID\<class_RID\>\` of the body that entered or exited the
    area,
3.  an integer `instance_id`{.docutils .literal}: the
    `ObjectID`{.docutils .literal} attached to the body,
4.  an integer `body_shape_idx`{.docutils .literal}: the index of the
    shape of the body that entered or exited the area,
5.  an integer `self_shape_idx`{.docutils .literal}: the index of the
    shape of the area where the body entered or exited.

By counting (or keeping track of) the shapes that enter and exit, it can
be determined if a body (with all its shapes) is entering for the first
time or exiting for the last time.

------------------------------------------------------------------------

\|void\| **area_set_monitorable**(area: :ref:\`RID\<class_RID\>\`,
monitorable: :ref:\`bool\<class_bool\>\`)
:ref:\`🔗\<class_PhysicsServer3D_method_area_set_monitorable\>\`

::: {.contribute .docutils .container}
There is currently no description for this method. Please help us by
[contributing
one](https://contributing.godotengine.org/en/latest/documentation/class_reference.html){.reference
.external}!
:::

------------------------------------------------------------------------

\|void\| **area_set_param**(area: :ref:\`RID\<class_RID\>\`, param:
:ref:\`AreaParameter\<enum_PhysicsServer3D_AreaParameter\>\`, value:
:ref:\`Variant\<class_Variant\>\`)
:ref:\`🔗\<class_PhysicsServer3D_method_area_set_param\>\`

Sets the value for an area parameter. A list of available parameters is
on the :ref:\`AreaParameter\<enum_PhysicsServer3D_AreaParameter\>\`
constants.

------------------------------------------------------------------------

\|void\| **area_set_ray_pickable**(area: :ref:\`RID\<class_RID\>\`,
enable: :ref:\`bool\<class_bool\>\`)
:ref:\`🔗\<class_PhysicsServer3D_method_area_set_ray_pickable\>\`

Sets object pickable with rays.

------------------------------------------------------------------------

\|void\| **area_set_shape**(area: :ref:\`RID\<class_RID\>\`, shape_idx:
:ref:\`int\<class_int\>\`, shape: :ref:\`RID\<class_RID\>\`)
:ref:\`🔗\<class_PhysicsServer3D_method_area_set_shape\>\`

Substitutes a given area shape by another. The old shape is selected by
its index, the new one by its :ref:\`RID\<class_RID\>\`.

------------------------------------------------------------------------

\|void\| **area_set_shape_disabled**(area: :ref:\`RID\<class_RID\>\`,
shape_idx: :ref:\`int\<class_int\>\`, disabled:
:ref:\`bool\<class_bool\>\`)
:ref:\`🔗\<class_PhysicsServer3D_method_area_set_shape_disabled\>\`

::: {.contribute .docutils .container}
There is currently no description for this method. Please help us by
[contributing
one](https://contributing.godotengine.org/en/latest/documentation/class_reference.html){.reference
.external}!
:::

------------------------------------------------------------------------

\|void\| **area_set_shape_transform**(area: :ref:\`RID\<class_RID\>\`,
shape_idx: :ref:\`int\<class_int\>\`, transform:
:ref:\`Transform3D\<class_Transform3D\>\`)
:ref:\`🔗\<class_PhysicsServer3D_method_area_set_shape_transform\>\`

Sets the transform matrix for an area shape.

------------------------------------------------------------------------

\|void\| **area_set_space**(area: :ref:\`RID\<class_RID\>\`, space:
:ref:\`RID\<class_RID\>\`)
:ref:\`🔗\<class_PhysicsServer3D_method_area_set_space\>\`

Assigns a space to the area.

------------------------------------------------------------------------

\|void\| **area_set_transform**(area: :ref:\`RID\<class_RID\>\`,
transform: :ref:\`Transform3D\<class_Transform3D\>\`)
:ref:\`🔗\<class_PhysicsServer3D_method_area_set_transform\>\`

Sets the transform matrix for an area.

------------------------------------------------------------------------

\|void\| **body_add_collision_exception**(body:
:ref:\`RID\<class_RID\>\`, excepted_body: :ref:\`RID\<class_RID\>\`)
:ref:\`🔗\<class_PhysicsServer3D_method_body_add_collision_exception\>\`

Adds a body to the list of bodies exempt from collisions.

------------------------------------------------------------------------

\|void\| **body_add_constant_central_force**(body:
:ref:\`RID\<class_RID\>\`, force: :ref:\`Vector3\<class_Vector3\>\`)
:ref:\`🔗\<class_PhysicsServer3D_method_body_add_constant_central_force\>\`

Adds a constant directional force without affecting rotation that keeps
being applied over time until cleared with
`body_set_constant_force(body, Vector3(0, 0, 0))`{.docutils .literal}.

This is equivalent to using
:ref:\`body_add_constant_force()\<class_PhysicsServer3D_method_body_add_constant_force\>\`
at the body\'s center of mass.

------------------------------------------------------------------------

\|void\| **body_add_constant_force**(body: :ref:\`RID\<class_RID\>\`,
force: :ref:\`Vector3\<class_Vector3\>\`, position:
:ref:\`Vector3\<class_Vector3\>\` = Vector3(0, 0, 0))
:ref:\`🔗\<class_PhysicsServer3D_method_body_add_constant_force\>\`

Adds a constant positioned force to the body that keeps being applied
over time until cleared with
`body_set_constant_force(body, Vector3(0, 0, 0))`{.docutils .literal}.

`position`{.docutils .literal} is the offset from the body origin in
global coordinates.

------------------------------------------------------------------------

\|void\| **body_add_constant_torque**(body: :ref:\`RID\<class_RID\>\`,
torque: :ref:\`Vector3\<class_Vector3\>\`)
:ref:\`🔗\<class_PhysicsServer3D_method_body_add_constant_torque\>\`

Adds a constant rotational force without affecting position that keeps
being applied over time until cleared with
`body_set_constant_torque(body, Vector3(0, 0, 0))`{.docutils .literal}.

------------------------------------------------------------------------

\|void\| **body_add_shape**(body: :ref:\`RID\<class_RID\>\`, shape:
:ref:\`RID\<class_RID\>\`, transform:
:ref:\`Transform3D\<class_Transform3D\>\` = Transform3D(1, 0, 0, 0, 1,
0, 0, 0, 1, 0, 0, 0), disabled: :ref:\`bool\<class_bool\>\` = false)
:ref:\`🔗\<class_PhysicsServer3D_method_body_add_shape\>\`

Adds a shape to the body, along with a transform matrix. Shapes are
usually referenced by their index, so you should track which shape has a
given index.

------------------------------------------------------------------------

\|void\| **body_apply_central_force**(body: :ref:\`RID\<class_RID\>\`,
force: :ref:\`Vector3\<class_Vector3\>\`)
:ref:\`🔗\<class_PhysicsServer3D_method_body_apply_central_force\>\`

Applies a directional force without affecting rotation. A force is time
dependent and meant to be applied every physics update.

This is equivalent to using
:ref:\`body_apply_force()\<class_PhysicsServer3D_method_body_apply_force\>\`
at the body\'s center of mass.

------------------------------------------------------------------------

\|void\| **body_apply_central_impulse**(body: :ref:\`RID\<class_RID\>\`,
impulse: :ref:\`Vector3\<class_Vector3\>\`)
:ref:\`🔗\<class_PhysicsServer3D_method_body_apply_central_impulse\>\`

Applies a directional impulse without affecting rotation.

An impulse is time-independent! Applying an impulse every frame would
result in a framerate-dependent force. For this reason, it should only
be used when simulating one-time impacts (use the \"_force\" functions
otherwise).

This is equivalent to using
:ref:\`body_apply_impulse()\<class_PhysicsServer3D_method_body_apply_impulse\>\`
at the body\'s center of mass.

------------------------------------------------------------------------

\|void\| **body_apply_force**(body: :ref:\`RID\<class_RID\>\`, force:
:ref:\`Vector3\<class_Vector3\>\`, position:
:ref:\`Vector3\<class_Vector3\>\` = Vector3(0, 0, 0))
:ref:\`🔗\<class_PhysicsServer3D_method_body_apply_force\>\`

Applies a positioned force to the body. A force is time dependent and
meant to be applied every physics update.

`position`{.docutils .literal} is the offset from the body origin in
global coordinates.

------------------------------------------------------------------------

\|void\| **body_apply_impulse**(body: :ref:\`RID\<class_RID\>\`,
impulse: :ref:\`Vector3\<class_Vector3\>\`, position:
:ref:\`Vector3\<class_Vector3\>\` = Vector3(0, 0, 0))
:ref:\`🔗\<class_PhysicsServer3D_method_body_apply_impulse\>\`

Applies a positioned impulse to the body.

An impulse is time-independent! Applying an impulse every frame would
result in a framerate-dependent force. For this reason, it should only
be used when simulating one-time impacts (use the \"_force\" functions
otherwise).

`position`{.docutils .literal} is the offset from the body origin in
global coordinates.

------------------------------------------------------------------------

\|void\| **body_apply_torque**(body: :ref:\`RID\<class_RID\>\`, torque:
:ref:\`Vector3\<class_Vector3\>\`)
:ref:\`🔗\<class_PhysicsServer3D_method_body_apply_torque\>\`

Applies a rotational force without affecting position. A force is time
dependent and meant to be applied every physics update.

------------------------------------------------------------------------

\|void\| **body_apply_torque_impulse**(body: :ref:\`RID\<class_RID\>\`,
impulse: :ref:\`Vector3\<class_Vector3\>\`)
:ref:\`🔗\<class_PhysicsServer3D_method_body_apply_torque_impulse\>\`

Applies a rotational impulse to the body without affecting the position.

An impulse is time-independent! Applying an impulse every frame would
result in a framerate-dependent force. For this reason, it should only
be used when simulating one-time impacts (use the \"_force\" functions
otherwise).

------------------------------------------------------------------------

\|void\| **body_attach_object_instance_id**(body:
:ref:\`RID\<class_RID\>\`, id: :ref:\`int\<class_int\>\`)
:ref:\`🔗\<class_PhysicsServer3D_method_body_attach_object_instance_id\>\`

Assigns the area to a descendant of :ref:\`Object\<class_Object\>\`, so
it can exist in the node tree.

------------------------------------------------------------------------

\|void\| **body_clear_shapes**(body: :ref:\`RID\<class_RID\>\`)
:ref:\`🔗\<class_PhysicsServer3D_method_body_clear_shapes\>\`

Removes all shapes from a body.

------------------------------------------------------------------------

:ref:\`RID\<class_RID\>\` **body_create**()
:ref:\`🔗\<class_PhysicsServer3D_method_body_create\>\`

Creates a 3D body object in the physics server, and returns the
:ref:\`RID\<class_RID\>\` that identifies it. The default settings for
the created area include a collision layer and mask set to `1`{.docutils
.literal}, and body mode set to
:ref:\`BODY_MODE_RIGID\<class_PhysicsServer3D_constant_BODY_MODE_RIGID\>\`.

Use
:ref:\`body_add_shape()\<class_PhysicsServer3D_method_body_add_shape\>\`
to add shapes to it, use
:ref:\`body_set_state()\<class_PhysicsServer3D_method_body_set_state\>\`
to set its transform, and use
:ref:\`body_set_space()\<class_PhysicsServer3D_method_body_set_space\>\`
to add the body to a space.

------------------------------------------------------------------------

:ref:\`int\<class_int\>\` **body_get_collision_layer**(body:
:ref:\`RID\<class_RID\>\`) \|const\|
:ref:\`🔗\<class_PhysicsServer3D_method_body_get_collision_layer\>\`

Returns the physics layer or layers a body belongs to.

------------------------------------------------------------------------

:ref:\`int\<class_int\>\` **body_get_collision_mask**(body:
:ref:\`RID\<class_RID\>\`) \|const\|
:ref:\`🔗\<class_PhysicsServer3D_method_body_get_collision_mask\>\`

Returns the physics layer or layers a body can collide with.

------------------------------------------------------------------------

:ref:\`float\<class_float\>\` **body_get_collision_priority**(body:
:ref:\`RID\<class_RID\>\`) \|const\|
:ref:\`🔗\<class_PhysicsServer3D_method_body_get_collision_priority\>\`

Returns the body\'s collision priority.

------------------------------------------------------------------------

:ref:\`Vector3\<class_Vector3\>\` **body_get_constant_force**(body:
:ref:\`RID\<class_RID\>\`) \|const\|
:ref:\`🔗\<class_PhysicsServer3D_method_body_get_constant_force\>\`

Returns the body\'s total constant positional forces applied during each
physics update.

See
:ref:\`body_add_constant_force()\<class_PhysicsServer3D_method_body_add_constant_force\>\`
and
:ref:\`body_add_constant_central_force()\<class_PhysicsServer3D_method_body_add_constant_central_force\>\`.

------------------------------------------------------------------------

:ref:\`Vector3\<class_Vector3\>\` **body_get_constant_torque**(body:
:ref:\`RID\<class_RID\>\`) \|const\|
:ref:\`🔗\<class_PhysicsServer3D_method_body_get_constant_torque\>\`

Returns the body\'s total constant rotational forces applied during each
physics update.

See
:ref:\`body_add_constant_torque()\<class_PhysicsServer3D_method_body_add_constant_torque\>\`.

------------------------------------------------------------------------

:ref:\`PhysicsDirectBodyState3D\<class_PhysicsDirectBodyState3D\>\`
**body_get_direct_state**(body: :ref:\`RID\<class_RID\>\`)
:ref:\`🔗\<class_PhysicsServer3D_method_body_get_direct_state\>\`

Returns the
:ref:\`PhysicsDirectBodyState3D\<class_PhysicsDirectBodyState3D\>\` of
the body. Returns `null`{.docutils .literal} if the body is destroyed or
removed from the physics space.

------------------------------------------------------------------------

:ref:\`int\<class_int\>\` **body_get_max_contacts_reported**(body:
:ref:\`RID\<class_RID\>\`) \|const\|
:ref:\`🔗\<class_PhysicsServer3D_method_body_get_max_contacts_reported\>\`

Returns the maximum contacts that can be reported. See
:ref:\`body_set_max_contacts_reported()\<class_PhysicsServer3D_method_body_set_max_contacts_reported\>\`.

------------------------------------------------------------------------

:ref:\`BodyMode\<enum_PhysicsServer3D_BodyMode\>\`
**body_get_mode**(body: :ref:\`RID\<class_RID\>\`) \|const\|
:ref:\`🔗\<class_PhysicsServer3D_method_body_get_mode\>\`

Returns the body mode.

------------------------------------------------------------------------

:ref:\`int\<class_int\>\` **body_get_object_instance_id**(body:
:ref:\`RID\<class_RID\>\`) \|const\|
:ref:\`🔗\<class_PhysicsServer3D_method_body_get_object_instance_id\>\`

Gets the instance ID of the object the area is assigned to.

------------------------------------------------------------------------

:ref:\`Variant\<class_Variant\>\` **body_get_param**(body:
:ref:\`RID\<class_RID\>\`, param:
:ref:\`BodyParameter\<enum_PhysicsServer3D_BodyParameter\>\`) \|const\|
:ref:\`🔗\<class_PhysicsServer3D_method_body_get_param\>\`

Returns the value of a body parameter. A list of available parameters is
on the :ref:\`BodyParameter\<enum_PhysicsServer3D_BodyParameter\>\`
constants.

------------------------------------------------------------------------

:ref:\`RID\<class_RID\>\` **body_get_shape**(body:
:ref:\`RID\<class_RID\>\`, shape_idx: :ref:\`int\<class_int\>\`)
\|const\| :ref:\`🔗\<class_PhysicsServer3D_method_body_get_shape\>\`

Returns the :ref:\`RID\<class_RID\>\` of the nth shape of a body.

------------------------------------------------------------------------

:ref:\`int\<class_int\>\` **body_get_shape_count**(body:
:ref:\`RID\<class_RID\>\`) \|const\|
:ref:\`🔗\<class_PhysicsServer3D_method_body_get_shape_count\>\`

Returns the number of shapes assigned to a body.

------------------------------------------------------------------------

:ref:\`Transform3D\<class_Transform3D\>\`
**body_get_shape_transform**(body: :ref:\`RID\<class_RID\>\`, shape_idx:
:ref:\`int\<class_int\>\`) \|const\|
:ref:\`🔗\<class_PhysicsServer3D_method_body_get_shape_transform\>\`

Returns the transform matrix of a body shape.

------------------------------------------------------------------------

:ref:\`RID\<class_RID\>\` **body_get_space**(body:
:ref:\`RID\<class_RID\>\`) \|const\|
:ref:\`🔗\<class_PhysicsServer3D_method_body_get_space\>\`

Returns the :ref:\`RID\<class_RID\>\` of the space assigned to a body.

------------------------------------------------------------------------

:ref:\`Variant\<class_Variant\>\` **body_get_state**(body:
:ref:\`RID\<class_RID\>\`, state:
:ref:\`BodyState\<enum_PhysicsServer3D_BodyState\>\`) \|const\|
:ref:\`🔗\<class_PhysicsServer3D_method_body_get_state\>\`

Returns a body state.

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **body_is_axis_locked**(body:
:ref:\`RID\<class_RID\>\`, axis:
:ref:\`BodyAxis\<enum_PhysicsServer3D_BodyAxis\>\`) \|const\|
:ref:\`🔗\<class_PhysicsServer3D_method_body_is_axis_locked\>\`

::: {.contribute .docutils .container}
There is currently no description for this method. Please help us by
[contributing
one](https://contributing.godotengine.org/en/latest/documentation/class_reference.html){.reference
.external}!
:::

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\`
**body_is_continuous_collision_detection_enabled**(body:
:ref:\`RID\<class_RID\>\`) \|const\|
:ref:\`🔗\<class_PhysicsServer3D_method_body_is_continuous_collision_detection_enabled\>\`

If `true`{.docutils .literal}, the continuous collision detection mode
is enabled.

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **body_is_omitting_force_integration**(body:
:ref:\`RID\<class_RID\>\`) \|const\|
:ref:\`🔗\<class_PhysicsServer3D_method_body_is_omitting_force_integration\>\`

Returns `true`{.docutils .literal} if the body is omitting the standard
force integration. See
:ref:\`body_set_omit_force_integration()\<class_PhysicsServer3D_method_body_set_omit_force_integration\>\`.

------------------------------------------------------------------------

\|void\| **body_remove_collision_exception**(body:
:ref:\`RID\<class_RID\>\`, excepted_body: :ref:\`RID\<class_RID\>\`)
:ref:\`🔗\<class_PhysicsServer3D_method_body_remove_collision_exception\>\`

Removes a body from the list of bodies exempt from collisions.

Continuous collision detection tries to predict where a moving body will
collide, instead of moving it and correcting its movement if it
collided.

------------------------------------------------------------------------

\|void\| **body_remove_shape**(body: :ref:\`RID\<class_RID\>\`,
shape_idx: :ref:\`int\<class_int\>\`)
:ref:\`🔗\<class_PhysicsServer3D_method_body_remove_shape\>\`

Removes a shape from a body. The shape is not deleted, so it can be
reused afterwards.

------------------------------------------------------------------------

\|void\| **body_reset_mass_properties**(body: :ref:\`RID\<class_RID\>\`)
:ref:\`🔗\<class_PhysicsServer3D_method_body_reset_mass_properties\>\`

Restores the default inertia and center of mass based on shapes to
cancel any custom values previously set using
:ref:\`body_set_param()\<class_PhysicsServer3D_method_body_set_param\>\`.

------------------------------------------------------------------------

\|void\| **body_set_axis_lock**(body: :ref:\`RID\<class_RID\>\`, axis:
:ref:\`BodyAxis\<enum_PhysicsServer3D_BodyAxis\>\`, lock:
:ref:\`bool\<class_bool\>\`)
:ref:\`🔗\<class_PhysicsServer3D_method_body_set_axis_lock\>\`

::: {.contribute .docutils .container}
There is currently no description for this method. Please help us by
[contributing
one](https://contributing.godotengine.org/en/latest/documentation/class_reference.html){.reference
.external}!
:::

------------------------------------------------------------------------

\|void\| **body_set_axis_velocity**(body: :ref:\`RID\<class_RID\>\`,
axis_velocity: :ref:\`Vector3\<class_Vector3\>\`)
:ref:\`🔗\<class_PhysicsServer3D_method_body_set_axis_velocity\>\`

Sets an axis velocity. The velocity in the given vector axis will be set
as the given vector length. This is useful for jumping behavior.

------------------------------------------------------------------------

\|void\| **body_set_collision_layer**(body: :ref:\`RID\<class_RID\>\`,
layer: :ref:\`int\<class_int\>\`)
:ref:\`🔗\<class_PhysicsServer3D_method_body_set_collision_layer\>\`

Sets the physics layer or layers a body belongs to.

------------------------------------------------------------------------

\|void\| **body_set_collision_mask**(body: :ref:\`RID\<class_RID\>\`,
mask: :ref:\`int\<class_int\>\`)
:ref:\`🔗\<class_PhysicsServer3D_method_body_set_collision_mask\>\`

Sets the physics layer or layers a body can collide with.

------------------------------------------------------------------------

\|void\| **body_set_collision_priority**(body:
:ref:\`RID\<class_RID\>\`, priority: :ref:\`float\<class_float\>\`)
:ref:\`🔗\<class_PhysicsServer3D_method_body_set_collision_priority\>\`

Sets the body\'s collision priority.

------------------------------------------------------------------------

\|void\| **body_set_constant_force**(body: :ref:\`RID\<class_RID\>\`,
force: :ref:\`Vector3\<class_Vector3\>\`)
:ref:\`🔗\<class_PhysicsServer3D_method_body_set_constant_force\>\`

Sets the body\'s total constant positional forces applied during each
physics update.

See
:ref:\`body_add_constant_force()\<class_PhysicsServer3D_method_body_add_constant_force\>\`
and
:ref:\`body_add_constant_central_force()\<class_PhysicsServer3D_method_body_add_constant_central_force\>\`.

------------------------------------------------------------------------

\|void\| **body_set_constant_torque**(body: :ref:\`RID\<class_RID\>\`,
torque: :ref:\`Vector3\<class_Vector3\>\`)
:ref:\`🔗\<class_PhysicsServer3D_method_body_set_constant_torque\>\`

Sets the body\'s total constant rotational forces applied during each
physics update.

See
:ref:\`body_add_constant_torque()\<class_PhysicsServer3D_method_body_add_constant_torque\>\`.

------------------------------------------------------------------------

\|void\| **body_set_enable_continuous_collision_detection**(body:
:ref:\`RID\<class_RID\>\`, enable: :ref:\`bool\<class_bool\>\`)
:ref:\`🔗\<class_PhysicsServer3D_method_body_set_enable_continuous_collision_detection\>\`

If `true`{.docutils .literal}, the continuous collision detection mode
is enabled.

Continuous collision detection tries to predict where a moving body will
collide, instead of moving it and correcting its movement if it
collided.

------------------------------------------------------------------------

\|void\| **body_set_force_integration_callback**(body:
:ref:\`RID\<class_RID\>\`, callable:
:ref:\`Callable\<class_Callable\>\`, userdata:
:ref:\`Variant\<class_Variant\>\` = null)
:ref:\`🔗\<class_PhysicsServer3D_method_body_set_force_integration_callback\>\`

Sets the body\'s custom force integration callback function to
`callable`{.docutils .literal}. Use an empty
:ref:\`Callable\<class_Callable\>\` (`Callable()`{.docutils .literal})
to clear the custom callback.

The function `callable`{.docutils .literal} will be called every physics
tick, before the standard force integration (see
:ref:\`body_set_omit_force_integration()\<class_PhysicsServer3D_method_body_set_omit_force_integration\>\`).
It can be used for example to update the body\'s linear and angular
velocity based on contact with other bodies.

If `userdata`{.docutils .literal} is not `null`{.docutils .literal}, the
function `callable`{.docutils .literal} must take the following two
parameters:

1.  `state`{.docutils .literal}: a
    :ref:\`PhysicsDirectBodyState3D\<class_PhysicsDirectBodyState3D\>\`,
    used to retrieve and modify the body\'s state,
2.  `userdata`{.docutils .literal}: a :ref:\`Variant\<class_Variant\>\`;
    its value will be the `userdata`{.docutils .literal} passed into
    this method.

If `userdata`{.docutils .literal} is `null`{.docutils .literal}, then
`callable`{.docutils .literal} must take only the `state`{.docutils
.literal} parameter.

------------------------------------------------------------------------

\|void\| **body_set_max_contacts_reported**(body:
:ref:\`RID\<class_RID\>\`, amount: :ref:\`int\<class_int\>\`)
:ref:\`🔗\<class_PhysicsServer3D_method_body_set_max_contacts_reported\>\`

Sets the maximum contacts to report. Bodies can keep a log of the
contacts with other bodies. This is enabled by setting the maximum
number of contacts reported to a number greater than 0.

------------------------------------------------------------------------

\|void\| **body_set_mode**(body: :ref:\`RID\<class_RID\>\`, mode:
:ref:\`BodyMode\<enum_PhysicsServer3D_BodyMode\>\`)
:ref:\`🔗\<class_PhysicsServer3D_method_body_set_mode\>\`

Sets the body mode.

------------------------------------------------------------------------

\|void\| **body_set_omit_force_integration**(body:
:ref:\`RID\<class_RID\>\`, enable: :ref:\`bool\<class_bool\>\`)
:ref:\`🔗\<class_PhysicsServer3D_method_body_set_omit_force_integration\>\`

Sets whether the body omits the standard force integration. If
`enable`{.docutils .literal} is `true`{.docutils .literal}, the body
will not automatically use applied forces, torques, and damping to
update the body\'s linear and angular velocity. In this case,
:ref:\`body_set_force_integration_callback()\<class_PhysicsServer3D_method_body_set_force_integration_callback\>\`
can be used to manually update the linear and angular velocity instead.

This method is called when the property
:ref:\`RigidBody3D.custom_integrator\<class_RigidBody3D_property_custom_integrator\>\`
is set.

------------------------------------------------------------------------

\|void\| **body_set_param**(body: :ref:\`RID\<class_RID\>\`, param:
:ref:\`BodyParameter\<enum_PhysicsServer3D_BodyParameter\>\`, value:
:ref:\`Variant\<class_Variant\>\`)
:ref:\`🔗\<class_PhysicsServer3D_method_body_set_param\>\`

Sets a body parameter. A list of available parameters is on the
:ref:\`BodyParameter\<enum_PhysicsServer3D_BodyParameter\>\` constants.

------------------------------------------------------------------------

\|void\| **body_set_ray_pickable**(body: :ref:\`RID\<class_RID\>\`,
enable: :ref:\`bool\<class_bool\>\`)
:ref:\`🔗\<class_PhysicsServer3D_method_body_set_ray_pickable\>\`

Sets the body pickable with rays if `enable`{.docutils .literal} is set.

------------------------------------------------------------------------

\|void\| **body_set_shape**(body: :ref:\`RID\<class_RID\>\`, shape_idx:
:ref:\`int\<class_int\>\`, shape: :ref:\`RID\<class_RID\>\`)
:ref:\`🔗\<class_PhysicsServer3D_method_body_set_shape\>\`

Substitutes a given body shape by another. The old shape is selected by
its index, the new one by its :ref:\`RID\<class_RID\>\`.

------------------------------------------------------------------------

\|void\| **body_set_shape_disabled**(body: :ref:\`RID\<class_RID\>\`,
shape_idx: :ref:\`int\<class_int\>\`, disabled:
:ref:\`bool\<class_bool\>\`)
:ref:\`🔗\<class_PhysicsServer3D_method_body_set_shape_disabled\>\`

::: {.contribute .docutils .container}
There is currently no description for this method. Please help us by
[contributing
one](https://contributing.godotengine.org/en/latest/documentation/class_reference.html){.reference
.external}!
:::

------------------------------------------------------------------------

\|void\| **body_set_shape_transform**(body: :ref:\`RID\<class_RID\>\`,
shape_idx: :ref:\`int\<class_int\>\`, transform:
:ref:\`Transform3D\<class_Transform3D\>\`)
:ref:\`🔗\<class_PhysicsServer3D_method_body_set_shape_transform\>\`

Sets the transform matrix for a body shape.

------------------------------------------------------------------------

\|void\| **body_set_space**(body: :ref:\`RID\<class_RID\>\`, space:
:ref:\`RID\<class_RID\>\`)
:ref:\`🔗\<class_PhysicsServer3D_method_body_set_space\>\`

Assigns a space to the body (see
:ref:\`space_create()\<class_PhysicsServer3D_method_space_create\>\`).

------------------------------------------------------------------------

\|void\| **body_set_state**(body: :ref:\`RID\<class_RID\>\`, state:
:ref:\`BodyState\<enum_PhysicsServer3D_BodyState\>\`, value:
:ref:\`Variant\<class_Variant\>\`)
:ref:\`🔗\<class_PhysicsServer3D_method_body_set_state\>\`

Sets a body state.

------------------------------------------------------------------------

\|void\| **body_set_state_sync_callback**(body:
:ref:\`RID\<class_RID\>\`, callable:
:ref:\`Callable\<class_Callable\>\`)
:ref:\`🔗\<class_PhysicsServer3D_method_body_set_state_sync_callback\>\`

Sets the body\'s state synchronization callback function to
`callable`{.docutils .literal}. Use an empty
:ref:\`Callable\<class_Callable\>\` (`Callable()`{.docutils .literal})
to clear the callback.

The function `callable`{.docutils .literal} will be called every physics
frame, assuming that the body was active during the previous physics
tick, and can be used to fetch the latest state from the physics server.

The function `callable`{.docutils .literal} must take the following
parameters:

1.  `state`{.docutils .literal}: a
    :ref:\`PhysicsDirectBodyState3D\<class_PhysicsDirectBodyState3D\>\`,
    used to retrieve the body\'s state.

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **body_test_motion**(body:
:ref:\`RID\<class_RID\>\`, parameters:
:ref:\`PhysicsTestMotionParameters3D\<class_PhysicsTestMotionParameters3D\>\`,
result:
:ref:\`PhysicsTestMotionResult3D\<class_PhysicsTestMotionResult3D\>\` =
null) :ref:\`🔗\<class_PhysicsServer3D_method_body_test_motion\>\`

Returns `true`{.docutils .literal} if a collision would result from
moving along a motion vector from a given point in space.
:ref:\`PhysicsTestMotionParameters3D\<class_PhysicsTestMotionParameters3D\>\`
is passed to set motion parameters.
:ref:\`PhysicsTestMotionResult3D\<class_PhysicsTestMotionResult3D\>\`
can be passed to return additional information.

------------------------------------------------------------------------

:ref:\`RID\<class_RID\>\` **box_shape_create**()
:ref:\`🔗\<class_PhysicsServer3D_method_box_shape_create\>\`

Creates a 3D box shape in the physics server, and returns the
:ref:\`RID\<class_RID\>\` that identifies it. Use
:ref:\`shape_set_data()\<class_PhysicsServer3D_method_shape_set_data\>\`
to set the box\'s half-extents.

------------------------------------------------------------------------

:ref:\`RID\<class_RID\>\` **capsule_shape_create**()
:ref:\`🔗\<class_PhysicsServer3D_method_capsule_shape_create\>\`

Creates a 3D capsule shape in the physics server, and returns the
:ref:\`RID\<class_RID\>\` that identifies it. Use
:ref:\`shape_set_data()\<class_PhysicsServer3D_method_shape_set_data\>\`
to set the capsule\'s height and radius.

------------------------------------------------------------------------

:ref:\`RID\<class_RID\>\` **concave_polygon_shape_create**()
:ref:\`🔗\<class_PhysicsServer3D_method_concave_polygon_shape_create\>\`

Creates a 3D concave polygon shape in the physics server, and returns
the :ref:\`RID\<class_RID\>\` that identifies it. Use
:ref:\`shape_set_data()\<class_PhysicsServer3D_method_shape_set_data\>\`
to set the concave polygon\'s triangles.

------------------------------------------------------------------------

:ref:\`float\<class_float\>\` **cone_twist_joint_get_param**(joint:
:ref:\`RID\<class_RID\>\`, param:
:ref:\`ConeTwistJointParam\<enum_PhysicsServer3D_ConeTwistJointParam\>\`)
\|const\|
:ref:\`🔗\<class_PhysicsServer3D_method_cone_twist_joint_get_param\>\`

Gets a cone twist joint parameter.

------------------------------------------------------------------------

\|void\| **cone_twist_joint_set_param**(joint:
:ref:\`RID\<class_RID\>\`, param:
:ref:\`ConeTwistJointParam\<enum_PhysicsServer3D_ConeTwistJointParam\>\`,
value: :ref:\`float\<class_float\>\`)
:ref:\`🔗\<class_PhysicsServer3D_method_cone_twist_joint_set_param\>\`

Sets a cone twist joint parameter.

------------------------------------------------------------------------

:ref:\`RID\<class_RID\>\` **convex_polygon_shape_create**()
:ref:\`🔗\<class_PhysicsServer3D_method_convex_polygon_shape_create\>\`

Creates a 3D convex polygon shape in the physics server, and returns the
:ref:\`RID\<class_RID\>\` that identifies it. Use
:ref:\`shape_set_data()\<class_PhysicsServer3D_method_shape_set_data\>\`
to set the convex polygon\'s points.

------------------------------------------------------------------------

:ref:\`RID\<class_RID\>\` **custom_shape_create**()
:ref:\`🔗\<class_PhysicsServer3D_method_custom_shape_create\>\`

Creates a custom shape in the physics server, and returns the
:ref:\`RID\<class_RID\>\` that identifies it. Use
:ref:\`shape_set_data()\<class_PhysicsServer3D_method_shape_set_data\>\`
to set the shape\'s data.

**Note:** Custom shapes are not supported by the built-in physics
servers, so calling this method always produces an error when using
Godot Physics or Jolt Physics. Custom physics servers implemented as
GDExtensions may support a custom shape.

------------------------------------------------------------------------

:ref:\`RID\<class_RID\>\` **cylinder_shape_create**()
:ref:\`🔗\<class_PhysicsServer3D_method_cylinder_shape_create\>\`

Creates a 3D cylinder shape in the physics server, and returns the
:ref:\`RID\<class_RID\>\` that identifies it. Use
:ref:\`shape_set_data()\<class_PhysicsServer3D_method_shape_set_data\>\`
to set the cylinder\'s height and radius.

------------------------------------------------------------------------

\|void\| **free_rid**(rid: :ref:\`RID\<class_RID\>\`)
:ref:\`🔗\<class_PhysicsServer3D_method_free_rid\>\`

Destroys any of the objects created by PhysicsServer3D. If the
:ref:\`RID\<class_RID\>\` passed is not one of the objects that can be
created by PhysicsServer3D, an error will be sent to the console.

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **generic_6dof_joint_get_flag**(joint:
:ref:\`RID\<class_RID\>\`, axis: :ref:\`Axis\<enum_Vector3_Axis\>\`,
flag:
:ref:\`G6DOFJointAxisFlag\<enum_PhysicsServer3D_G6DOFJointAxisFlag\>\`)
\|const\|
:ref:\`🔗\<class_PhysicsServer3D_method_generic_6dof_joint_get_flag\>\`

Returns the value of a generic 6DOF joint flag.

------------------------------------------------------------------------

:ref:\`float\<class_float\>\` **generic_6dof_joint_get_param**(joint:
:ref:\`RID\<class_RID\>\`, axis: :ref:\`Axis\<enum_Vector3_Axis\>\`,
param:
:ref:\`G6DOFJointAxisParam\<enum_PhysicsServer3D_G6DOFJointAxisParam\>\`)
\|const\|
:ref:\`🔗\<class_PhysicsServer3D_method_generic_6dof_joint_get_param\>\`

Returns the value of a generic 6DOF joint parameter.

------------------------------------------------------------------------

\|void\| **generic_6dof_joint_set_flag**(joint:
:ref:\`RID\<class_RID\>\`, axis: :ref:\`Axis\<enum_Vector3_Axis\>\`,
flag:
:ref:\`G6DOFJointAxisFlag\<enum_PhysicsServer3D_G6DOFJointAxisFlag\>\`,
enable: :ref:\`bool\<class_bool\>\`)
:ref:\`🔗\<class_PhysicsServer3D_method_generic_6dof_joint_set_flag\>\`

Sets the value of a given generic 6DOF joint flag.

------------------------------------------------------------------------

\|void\| **generic_6dof_joint_set_param**(joint:
:ref:\`RID\<class_RID\>\`, axis: :ref:\`Axis\<enum_Vector3_Axis\>\`,
param:
:ref:\`G6DOFJointAxisParam\<enum_PhysicsServer3D_G6DOFJointAxisParam\>\`,
value: :ref:\`float\<class_float\>\`)
:ref:\`🔗\<class_PhysicsServer3D_method_generic_6dof_joint_set_param\>\`

Sets the value of a given generic 6DOF joint parameter.

------------------------------------------------------------------------

:ref:\`int\<class_int\>\` **get_process_info**(process_info:
:ref:\`ProcessInfo\<enum_PhysicsServer3D_ProcessInfo\>\`)
:ref:\`🔗\<class_PhysicsServer3D_method_get_process_info\>\`

Returns the value of a physics engine state specified by
`process_info`{.docutils .literal}.

------------------------------------------------------------------------

:ref:\`RID\<class_RID\>\` **heightmap_shape_create**()
:ref:\`🔗\<class_PhysicsServer3D_method_heightmap_shape_create\>\`

Creates a 3D heightmap shape in the physics server, and returns the
:ref:\`RID\<class_RID\>\` that identifies it. Use
:ref:\`shape_set_data()\<class_PhysicsServer3D_method_shape_set_data\>\`
to set the heightmap\'s data.

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **hinge_joint_get_flag**(joint:
:ref:\`RID\<class_RID\>\`, flag:
:ref:\`HingeJointFlag\<enum_PhysicsServer3D_HingeJointFlag\>\`)
\|const\|
:ref:\`🔗\<class_PhysicsServer3D_method_hinge_joint_get_flag\>\`

Gets a hinge joint flag.

------------------------------------------------------------------------

:ref:\`float\<class_float\>\` **hinge_joint_get_param**(joint:
:ref:\`RID\<class_RID\>\`, param:
:ref:\`HingeJointParam\<enum_PhysicsServer3D_HingeJointParam\>\`)
\|const\|
:ref:\`🔗\<class_PhysicsServer3D_method_hinge_joint_get_param\>\`

Gets a hinge joint parameter.

------------------------------------------------------------------------

\|void\| **hinge_joint_set_flag**(joint: :ref:\`RID\<class_RID\>\`,
flag: :ref:\`HingeJointFlag\<enum_PhysicsServer3D_HingeJointFlag\>\`,
enabled: :ref:\`bool\<class_bool\>\`)
:ref:\`🔗\<class_PhysicsServer3D_method_hinge_joint_set_flag\>\`

Sets a hinge joint flag.

------------------------------------------------------------------------

\|void\| **hinge_joint_set_param**(joint: :ref:\`RID\<class_RID\>\`,
param: :ref:\`HingeJointParam\<enum_PhysicsServer3D_HingeJointParam\>\`,
value: :ref:\`float\<class_float\>\`)
:ref:\`🔗\<class_PhysicsServer3D_method_hinge_joint_set_param\>\`

Sets a hinge joint parameter.

------------------------------------------------------------------------

\|void\| **joint_clear**(joint: :ref:\`RID\<class_RID\>\`)
:ref:\`🔗\<class_PhysicsServer3D_method_joint_clear\>\`

::: {.contribute .docutils .container}
There is currently no description for this method. Please help us by
[contributing
one](https://contributing.godotengine.org/en/latest/documentation/class_reference.html){.reference
.external}!
:::

------------------------------------------------------------------------

:ref:\`RID\<class_RID\>\` **joint_create**()
:ref:\`🔗\<class_PhysicsServer3D_method_joint_create\>\`

::: {.contribute .docutils .container}
There is currently no description for this method. Please help us by
[contributing
one](https://contributing.godotengine.org/en/latest/documentation/class_reference.html){.reference
.external}!
:::

------------------------------------------------------------------------

\|void\| **joint_disable_collisions_between_bodies**(joint:
:ref:\`RID\<class_RID\>\`, disable: :ref:\`bool\<class_bool\>\`)
:ref:\`🔗\<class_PhysicsServer3D_method_joint_disable_collisions_between_bodies\>\`

Sets whether the bodies attached to the
:ref:\`Joint3D\<class_Joint3D\>\` will collide with each other.

------------------------------------------------------------------------

:ref:\`int\<class_int\>\` **joint_get_solver_priority**(joint:
:ref:\`RID\<class_RID\>\`) \|const\|
:ref:\`🔗\<class_PhysicsServer3D_method_joint_get_solver_priority\>\`

Gets the priority value of the Joint3D.

------------------------------------------------------------------------

:ref:\`JointType\<enum_PhysicsServer3D_JointType\>\`
**joint_get_type**(joint: :ref:\`RID\<class_RID\>\`) \|const\|
:ref:\`🔗\<class_PhysicsServer3D_method_joint_get_type\>\`

Returns the type of the Joint3D.

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\`
**joint_is_disabled_collisions_between_bodies**(joint:
:ref:\`RID\<class_RID\>\`) \|const\|
:ref:\`🔗\<class_PhysicsServer3D_method_joint_is_disabled_collisions_between_bodies\>\`

Returns whether the bodies attached to the
:ref:\`Joint3D\<class_Joint3D\>\` will collide with each other.

------------------------------------------------------------------------

\|void\| **joint_make_cone_twist**(joint: :ref:\`RID\<class_RID\>\`,
body_A: :ref:\`RID\<class_RID\>\`, local_ref_A:
:ref:\`Transform3D\<class_Transform3D\>\`, body_B:
:ref:\`RID\<class_RID\>\`, local_ref_B:
:ref:\`Transform3D\<class_Transform3D\>\`)
:ref:\`🔗\<class_PhysicsServer3D_method_joint_make_cone_twist\>\`

::: {.contribute .docutils .container}
There is currently no description for this method. Please help us by
[contributing
one](https://contributing.godotengine.org/en/latest/documentation/class_reference.html){.reference
.external}!
:::

------------------------------------------------------------------------

\|void\| **joint_make_generic_6dof**(joint: :ref:\`RID\<class_RID\>\`,
body_A: :ref:\`RID\<class_RID\>\`, local_ref_A:
:ref:\`Transform3D\<class_Transform3D\>\`, body_B:
:ref:\`RID\<class_RID\>\`, local_ref_B:
:ref:\`Transform3D\<class_Transform3D\>\`)
:ref:\`🔗\<class_PhysicsServer3D_method_joint_make_generic_6dof\>\`

Make the joint a generic six degrees of freedom (6DOF) joint. Use
:ref:\`generic_6dof_joint_set_flag()\<class_PhysicsServer3D_method_generic_6dof_joint_set_flag\>\`
and
:ref:\`generic_6dof_joint_set_param()\<class_PhysicsServer3D_method_generic_6dof_joint_set_param\>\`
to set the joint\'s flags and parameters respectively.

------------------------------------------------------------------------

\|void\| **joint_make_hinge**(joint: :ref:\`RID\<class_RID\>\`, body_A:
:ref:\`RID\<class_RID\>\`, hinge_A:
:ref:\`Transform3D\<class_Transform3D\>\`, body_B:
:ref:\`RID\<class_RID\>\`, hinge_B:
:ref:\`Transform3D\<class_Transform3D\>\`)
:ref:\`🔗\<class_PhysicsServer3D_method_joint_make_hinge\>\`

::: {.contribute .docutils .container}
There is currently no description for this method. Please help us by
[contributing
one](https://contributing.godotengine.org/en/latest/documentation/class_reference.html){.reference
.external}!
:::

------------------------------------------------------------------------

\|void\| **joint_make_pin**(joint: :ref:\`RID\<class_RID\>\`, body_A:
:ref:\`RID\<class_RID\>\`, local_A: :ref:\`Vector3\<class_Vector3\>\`,
body_B: :ref:\`RID\<class_RID\>\`, local_B:
:ref:\`Vector3\<class_Vector3\>\`)
:ref:\`🔗\<class_PhysicsServer3D_method_joint_make_pin\>\`

::: {.contribute .docutils .container}
There is currently no description for this method. Please help us by
[contributing
one](https://contributing.godotengine.org/en/latest/documentation/class_reference.html){.reference
.external}!
:::

------------------------------------------------------------------------

\|void\| **joint_make_slider**(joint: :ref:\`RID\<class_RID\>\`, body_A:
:ref:\`RID\<class_RID\>\`, local_ref_A:
:ref:\`Transform3D\<class_Transform3D\>\`, body_B:
:ref:\`RID\<class_RID\>\`, local_ref_B:
:ref:\`Transform3D\<class_Transform3D\>\`)
:ref:\`🔗\<class_PhysicsServer3D_method_joint_make_slider\>\`

::: {.contribute .docutils .container}
There is currently no description for this method. Please help us by
[contributing
one](https://contributing.godotengine.org/en/latest/documentation/class_reference.html){.reference
.external}!
:::

------------------------------------------------------------------------

\|void\| **joint_set_solver_priority**(joint: :ref:\`RID\<class_RID\>\`,
priority: :ref:\`int\<class_int\>\`)
:ref:\`🔗\<class_PhysicsServer3D_method_joint_set_solver_priority\>\`

Sets the priority value of the Joint3D.

------------------------------------------------------------------------

:ref:\`Vector3\<class_Vector3\>\` **pin_joint_get_local_a**(joint:
:ref:\`RID\<class_RID\>\`) \|const\|
:ref:\`🔗\<class_PhysicsServer3D_method_pin_joint_get_local_a\>\`

Returns position of the joint in the local space of body a of the joint.

------------------------------------------------------------------------

:ref:\`Vector3\<class_Vector3\>\` **pin_joint_get_local_b**(joint:
:ref:\`RID\<class_RID\>\`) \|const\|
:ref:\`🔗\<class_PhysicsServer3D_method_pin_joint_get_local_b\>\`

Returns position of the joint in the local space of body b of the joint.

------------------------------------------------------------------------

:ref:\`float\<class_float\>\` **pin_joint_get_param**(joint:
:ref:\`RID\<class_RID\>\`, param:
:ref:\`PinJointParam\<enum_PhysicsServer3D_PinJointParam\>\`) \|const\|
:ref:\`🔗\<class_PhysicsServer3D_method_pin_joint_get_param\>\`

Gets a pin joint parameter.

------------------------------------------------------------------------

\|void\| **pin_joint_set_local_a**(joint: :ref:\`RID\<class_RID\>\`,
local_A: :ref:\`Vector3\<class_Vector3\>\`)
:ref:\`🔗\<class_PhysicsServer3D_method_pin_joint_set_local_a\>\`

Sets position of the joint in the local space of body a of the joint.

------------------------------------------------------------------------

\|void\| **pin_joint_set_local_b**(joint: :ref:\`RID\<class_RID\>\`,
local_B: :ref:\`Vector3\<class_Vector3\>\`)
:ref:\`🔗\<class_PhysicsServer3D_method_pin_joint_set_local_b\>\`

Sets position of the joint in the local space of body b of the joint.

------------------------------------------------------------------------

\|void\| **pin_joint_set_param**(joint: :ref:\`RID\<class_RID\>\`,
param: :ref:\`PinJointParam\<enum_PhysicsServer3D_PinJointParam\>\`,
value: :ref:\`float\<class_float\>\`)
:ref:\`🔗\<class_PhysicsServer3D_method_pin_joint_set_param\>\`

Sets a pin joint parameter.

------------------------------------------------------------------------

:ref:\`RID\<class_RID\>\` **separation_ray_shape_create**()
:ref:\`🔗\<class_PhysicsServer3D_method_separation_ray_shape_create\>\`

Creates a 3D separation ray shape in the physics server, and returns the
:ref:\`RID\<class_RID\>\` that identifies it. Use
:ref:\`shape_set_data()\<class_PhysicsServer3D_method_shape_set_data\>\`
to set the shape\'s `length`{.docutils .literal} and
`slide_on_slope`{.docutils .literal} properties.

------------------------------------------------------------------------

\|void\| **set_active**(active: :ref:\`bool\<class_bool\>\`)
:ref:\`🔗\<class_PhysicsServer3D_method_set_active\>\`

Activates or deactivates the 3D physics engine.

------------------------------------------------------------------------

:ref:\`Variant\<class_Variant\>\` **shape_get_data**(shape:
:ref:\`RID\<class_RID\>\`) \|const\|
:ref:\`🔗\<class_PhysicsServer3D_method_shape_get_data\>\`

Returns the shape data that configures the shape, such as the
half-extents of a box or the triangles of a concave (trimesh) shape. See
:ref:\`shape_set_data()\<class_PhysicsServer3D_method_shape_set_data\>\`
for the precise format of this data in each case.

------------------------------------------------------------------------

:ref:\`float\<class_float\>\` **shape_get_margin**(shape:
:ref:\`RID\<class_RID\>\`) \|const\|
:ref:\`🔗\<class_PhysicsServer3D_method_shape_get_margin\>\`

Returns the collision margin for the shape.

**Note:** This is not used in Godot Physics, so will always return
`0`{.docutils .literal}.

------------------------------------------------------------------------

:ref:\`ShapeType\<enum_PhysicsServer3D_ShapeType\>\`
**shape_get_type**(shape: :ref:\`RID\<class_RID\>\`) \|const\|
:ref:\`🔗\<class_PhysicsServer3D_method_shape_get_type\>\`

Returns the shape\'s type.

------------------------------------------------------------------------

\|void\| **shape_set_data**(shape: :ref:\`RID\<class_RID\>\`, data:
:ref:\`Variant\<class_Variant\>\`)
:ref:\`🔗\<class_PhysicsServer3D_method_shape_set_data\>\`

Sets the shape data that configures the shape. The `data`{.docutils
.literal} to be passed depends on the shape\'s type (see
:ref:\`shape_get_type()\<class_PhysicsServer3D_method_shape_get_type\>\`):

- :ref:\`SHAPE_WORLD_BOUNDARY\<class_PhysicsServer3D_constant_SHAPE_WORLD_BOUNDARY\>\`:
  a :ref:\`Plane\<class_Plane\>\`,
- :ref:\`SHAPE_SEPARATION_RAY\<class_PhysicsServer3D_constant_SHAPE_SEPARATION_RAY\>\`:
  a dictionary containing the key `"length"`{.docutils .literal} with a
  :ref:\`float\<class_float\>\` value and the key
  `"slide_on_slope"`{.docutils .literal} with a
  :ref:\`bool\<class_bool\>\` value,
- :ref:\`SHAPE_SPHERE\<class_PhysicsServer3D_constant_SHAPE_SPHERE\>\`:
  a :ref:\`float\<class_float\>\` that is the radius of the sphere,
- :ref:\`SHAPE_BOX\<class_PhysicsServer3D_constant_SHAPE_BOX\>\`: a
  :ref:\`Vector3\<class_Vector3\>\` containing the half-extents of the
  box,
- :ref:\`SHAPE_CAPSULE\<class_PhysicsServer3D_constant_SHAPE_CAPSULE\>\`:
  a dictionary containing the keys `"height"`{.docutils .literal} and
  `"radius"`{.docutils .literal} with :ref:\`float\<class_float\>\`
  values,
- :ref:\`SHAPE_CYLINDER\<class_PhysicsServer3D_constant_SHAPE_CYLINDER\>\`:
  a dictionary containing the keys `"height"`{.docutils .literal} and
  `"radius"`{.docutils .literal} with :ref:\`float\<class_float\>\`
  values,
- :ref:\`SHAPE_CONVEX_POLYGON\<class_PhysicsServer3D_constant_SHAPE_CONVEX_POLYGON\>\`:
  a :ref:\`PackedVector3Array\<class_PackedVector3Array\>\` of points
  defining a convex polygon (the shape will be the convex hull of the
  points),
- :ref:\`SHAPE_CONCAVE_POLYGON\<class_PhysicsServer3D_constant_SHAPE_CONCAVE_POLYGON\>\`:
  a dictionary containing the key `"faces"`{.docutils .literal} with a
  :ref:\`PackedVector3Array\<class_PackedVector3Array\>\` value (with a
  length divisible by 3, so that each 3-tuple of points forms a face)
  and the key `"backface_collision"`{.docutils .literal} with a
  :ref:\`bool\<class_bool\>\` value,
- :ref:\`SHAPE_HEIGHTMAP\<class_PhysicsServer3D_constant_SHAPE_HEIGHTMAP\>\`:
  a dictionary containing the keys `"width"`{.docutils .literal} and
  `"depth"`{.docutils .literal} with :ref:\`int\<class_int\>\` values,
  and the key `"heights"`{.docutils .literal} with a value that is a
  packed array of :ref:\`float\<class_float\>\`s of length
  `width * depth`{.docutils .literal} (that is a
  :ref:\`PackedFloat32Array\<class_PackedFloat32Array\>\`, or a
  :ref:\`PackedFloat64Array\<class_PackedFloat64Array\>\` if Godot was
  compiled with the `precision=double`{.docutils .literal} option), and
  optionally the keys `"min_height"`{.docutils .literal} and
  `"max_height"`{.docutils .literal} with :ref:\`float\<class_float\>\`
  values,
- :ref:\`SHAPE_SOFT_BODY\<class_PhysicsServer3D_constant_SHAPE_SOFT_BODY\>\`:
  the input `data`{.docutils .literal} is ignored and this method has no
  effect,
- :ref:\`SHAPE_CUSTOM\<class_PhysicsServer3D_constant_SHAPE_CUSTOM\>\`:
  the input `data`{.docutils .literal} is interpreted by a custom
  physics server, if it supports custom shapes.

------------------------------------------------------------------------

\|void\| **shape_set_margin**(shape: :ref:\`RID\<class_RID\>\`, margin:
:ref:\`float\<class_float\>\`)
:ref:\`🔗\<class_PhysicsServer3D_method_shape_set_margin\>\`

Sets the collision margin for the shape.

**Note:** This is not used in Godot Physics.

------------------------------------------------------------------------

:ref:\`float\<class_float\>\` **slider_joint_get_param**(joint:
:ref:\`RID\<class_RID\>\`, param:
:ref:\`SliderJointParam\<enum_PhysicsServer3D_SliderJointParam\>\`)
\|const\|
:ref:\`🔗\<class_PhysicsServer3D_method_slider_joint_get_param\>\`

Gets a slider joint parameter.

------------------------------------------------------------------------

\|void\| **slider_joint_set_param**(joint: :ref:\`RID\<class_RID\>\`,
param:
:ref:\`SliderJointParam\<enum_PhysicsServer3D_SliderJointParam\>\`,
value: :ref:\`float\<class_float\>\`)
:ref:\`🔗\<class_PhysicsServer3D_method_slider_joint_set_param\>\`

Gets a slider joint parameter.

------------------------------------------------------------------------

\|void\| **soft_body_add_collision_exception**(body:
:ref:\`RID\<class_RID\>\`, body_b: :ref:\`RID\<class_RID\>\`)
:ref:\`🔗\<class_PhysicsServer3D_method_soft_body_add_collision_exception\>\`

Adds the given body to the list of bodies exempt from collisions.

------------------------------------------------------------------------

\|void\| **soft_body_apply_central_force**(body:
:ref:\`RID\<class_RID\>\`, force: :ref:\`Vector3\<class_Vector3\>\`)
:ref:\`🔗\<class_PhysicsServer3D_method_soft_body_apply_central_force\>\`

Distributes and applies a force to all points. A force is time dependent
and meant to be applied every physics update.

------------------------------------------------------------------------

\|void\| **soft_body_apply_central_impulse**(body:
:ref:\`RID\<class_RID\>\`, impulse: :ref:\`Vector3\<class_Vector3\>\`)
:ref:\`🔗\<class_PhysicsServer3D_method_soft_body_apply_central_impulse\>\`

Distributes and applies an impulse to all points.

An impulse is time-independent! Applying an impulse every frame would
result in a framerate-dependent force. For this reason, it should only
be used when simulating one-time impacts (use the \"_force\" functions
otherwise).

------------------------------------------------------------------------

\|void\| **soft_body_apply_point_force**(body:
:ref:\`RID\<class_RID\>\`, point_index: :ref:\`int\<class_int\>\`,
force: :ref:\`Vector3\<class_Vector3\>\`)
:ref:\`🔗\<class_PhysicsServer3D_method_soft_body_apply_point_force\>\`

Applies a force to a point. A force is time dependent and meant to be
applied every physics update.

------------------------------------------------------------------------

\|void\| **soft_body_apply_point_impulse**(body:
:ref:\`RID\<class_RID\>\`, point_index: :ref:\`int\<class_int\>\`,
impulse: :ref:\`Vector3\<class_Vector3\>\`)
:ref:\`🔗\<class_PhysicsServer3D_method_soft_body_apply_point_impulse\>\`

Applies an impulse to a point.

An impulse is time-independent! Applying an impulse every frame would
result in a framerate-dependent force. For this reason, it should only
be used when simulating one-time impacts (use the \"_force\" functions
otherwise).

------------------------------------------------------------------------

:ref:\`RID\<class_RID\>\` **soft_body_create**()
:ref:\`🔗\<class_PhysicsServer3D_method_soft_body_create\>\`

Creates a new soft body and returns its internal
:ref:\`RID\<class_RID\>\`.

------------------------------------------------------------------------

:ref:\`AABB\<class_AABB\>\` **soft_body_get_bounds**(body:
:ref:\`RID\<class_RID\>\`) \|const\|
:ref:\`🔗\<class_PhysicsServer3D_method_soft_body_get_bounds\>\`

Returns the bounds of the given soft body in global coordinates.

------------------------------------------------------------------------

:ref:\`int\<class_int\>\` **soft_body_get_collision_layer**(body:
:ref:\`RID\<class_RID\>\`) \|const\|
:ref:\`🔗\<class_PhysicsServer3D_method_soft_body_get_collision_layer\>\`

Returns the physics layer or layers that the given soft body belongs to.

------------------------------------------------------------------------

:ref:\`int\<class_int\>\` **soft_body_get_collision_mask**(body:
:ref:\`RID\<class_RID\>\`) \|const\|
:ref:\`🔗\<class_PhysicsServer3D_method_soft_body_get_collision_mask\>\`

Returns the physics layer or layers that the given soft body can collide
with.

------------------------------------------------------------------------

:ref:\`float\<class_float\>\`
**soft_body_get_damping_coefficient**(body: :ref:\`RID\<class_RID\>\`)
\|const\|
:ref:\`🔗\<class_PhysicsServer3D_method_soft_body_get_damping_coefficient\>\`

Returns the damping coefficient of the given soft body.

------------------------------------------------------------------------

:ref:\`float\<class_float\>\` **soft_body_get_drag_coefficient**(body:
:ref:\`RID\<class_RID\>\`) \|const\|
:ref:\`🔗\<class_PhysicsServer3D_method_soft_body_get_drag_coefficient\>\`

Returns the drag coefficient of the given soft body.

------------------------------------------------------------------------

:ref:\`float\<class_float\>\` **soft_body_get_linear_stiffness**(body:
:ref:\`RID\<class_RID\>\`) \|const\|
:ref:\`🔗\<class_PhysicsServer3D_method_soft_body_get_linear_stiffness\>\`

Returns the linear stiffness of the given soft body.

------------------------------------------------------------------------

:ref:\`Vector3\<class_Vector3\>\`
**soft_body_get_point_global_position**(body: :ref:\`RID\<class_RID\>\`,
point_index: :ref:\`int\<class_int\>\`) \|const\|
:ref:\`🔗\<class_PhysicsServer3D_method_soft_body_get_point_global_position\>\`

Returns the current position of the given soft body point in global
coordinates.

------------------------------------------------------------------------

:ref:\`float\<class_float\>\`
**soft_body_get_pressure_coefficient**(body: :ref:\`RID\<class_RID\>\`)
\|const\|
:ref:\`🔗\<class_PhysicsServer3D_method_soft_body_get_pressure_coefficient\>\`

Returns the pressure coefficient of the given soft body.

------------------------------------------------------------------------

:ref:\`float\<class_float\>\` **soft_body_get_shrinking_factor**(body:
:ref:\`RID\<class_RID\>\`) \|const\|
:ref:\`🔗\<class_PhysicsServer3D_method_soft_body_get_shrinking_factor\>\`

Returns the shrinking factor of the given soft body.

------------------------------------------------------------------------

:ref:\`int\<class_int\>\` **soft_body_get_simulation_precision**(body:
:ref:\`RID\<class_RID\>\`) \|const\|
:ref:\`🔗\<class_PhysicsServer3D_method_soft_body_get_simulation_precision\>\`

Returns the simulation precision of the given soft body.

------------------------------------------------------------------------

:ref:\`RID\<class_RID\>\` **soft_body_get_space**(body:
:ref:\`RID\<class_RID\>\`) \|const\|
:ref:\`🔗\<class_PhysicsServer3D_method_soft_body_get_space\>\`

Returns the :ref:\`RID\<class_RID\>\` of the space assigned to the given
soft body.

------------------------------------------------------------------------

:ref:\`Variant\<class_Variant\>\` **soft_body_get_state**(body:
:ref:\`RID\<class_RID\>\`, state:
:ref:\`BodyState\<enum_PhysicsServer3D_BodyState\>\`) \|const\|
:ref:\`🔗\<class_PhysicsServer3D_method_soft_body_get_state\>\`

Returns the given soft body state.

**Note:** Godot\'s default physics implementation does not support
:ref:\`BODY_STATE_LINEAR_VELOCITY\<class_PhysicsServer3D_constant_BODY_STATE_LINEAR_VELOCITY\>\`,
:ref:\`BODY_STATE_ANGULAR_VELOCITY\<class_PhysicsServer3D_constant_BODY_STATE_ANGULAR_VELOCITY\>\`,
:ref:\`BODY_STATE_SLEEPING\<class_PhysicsServer3D_constant_BODY_STATE_SLEEPING\>\`,
or
:ref:\`BODY_STATE_CAN_SLEEP\<class_PhysicsServer3D_constant_BODY_STATE_CAN_SLEEP\>\`.

------------------------------------------------------------------------

:ref:\`float\<class_float\>\` **soft_body_get_total_mass**(body:
:ref:\`RID\<class_RID\>\`) \|const\|
:ref:\`🔗\<class_PhysicsServer3D_method_soft_body_get_total_mass\>\`

Returns the total mass assigned to the given soft body.

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **soft_body_is_point_pinned**(body:
:ref:\`RID\<class_RID\>\`, point_index: :ref:\`int\<class_int\>\`)
\|const\|
:ref:\`🔗\<class_PhysicsServer3D_method_soft_body_is_point_pinned\>\`

Returns whether the given soft body point is pinned.

------------------------------------------------------------------------

\|void\| **soft_body_move_point**(body: :ref:\`RID\<class_RID\>\`,
point_index: :ref:\`int\<class_int\>\`, global_position:
:ref:\`Vector3\<class_Vector3\>\`)
:ref:\`🔗\<class_PhysicsServer3D_method_soft_body_move_point\>\`

Moves the given soft body point to a position in global coordinates.

------------------------------------------------------------------------

\|void\| **soft_body_pin_point**(body: :ref:\`RID\<class_RID\>\`,
point_index: :ref:\`int\<class_int\>\`, pin:
:ref:\`bool\<class_bool\>\`)
:ref:\`🔗\<class_PhysicsServer3D_method_soft_body_pin_point\>\`

Pins or unpins the given soft body point based on the value of
`pin`{.docutils .literal}.

**Note:** Pinning a point effectively makes it kinematic, preventing it
from being affected by forces, but you can still move it using
:ref:\`soft_body_move_point()\<class_PhysicsServer3D_method_soft_body_move_point\>\`.

------------------------------------------------------------------------

\|void\| **soft_body_remove_all_pinned_points**(body:
:ref:\`RID\<class_RID\>\`)
:ref:\`🔗\<class_PhysicsServer3D_method_soft_body_remove_all_pinned_points\>\`

Unpins all points of the given soft body.

------------------------------------------------------------------------

\|void\| **soft_body_remove_collision_exception**(body:
:ref:\`RID\<class_RID\>\`, body_b: :ref:\`RID\<class_RID\>\`)
:ref:\`🔗\<class_PhysicsServer3D_method_soft_body_remove_collision_exception\>\`

Removes the given body from the list of bodies exempt from collisions.

------------------------------------------------------------------------

\|void\| **soft_body_set_collision_layer**(body:
:ref:\`RID\<class_RID\>\`, layer: :ref:\`int\<class_int\>\`)
:ref:\`🔗\<class_PhysicsServer3D_method_soft_body_set_collision_layer\>\`

Sets the physics layer or layers the given soft body belongs to.

------------------------------------------------------------------------

\|void\| **soft_body_set_collision_mask**(body:
:ref:\`RID\<class_RID\>\`, mask: :ref:\`int\<class_int\>\`)
:ref:\`🔗\<class_PhysicsServer3D_method_soft_body_set_collision_mask\>\`

Sets the physics layer or layers the given soft body can collide with.

------------------------------------------------------------------------

\|void\| **soft_body_set_damping_coefficient**(body:
:ref:\`RID\<class_RID\>\`, damping_coefficient:
:ref:\`float\<class_float\>\`)
:ref:\`🔗\<class_PhysicsServer3D_method_soft_body_set_damping_coefficient\>\`

Sets the damping coefficient of the given soft body. Higher values will
slow down the body more noticeably when forces are applied.

------------------------------------------------------------------------

\|void\| **soft_body_set_drag_coefficient**(body:
:ref:\`RID\<class_RID\>\`, drag_coefficient:
:ref:\`float\<class_float\>\`)
:ref:\`🔗\<class_PhysicsServer3D_method_soft_body_set_drag_coefficient\>\`

Sets the drag coefficient of the given soft body. Higher values increase
this body\'s air resistance.

**Note:** This value is currently unused by Godot\'s default physics
implementation.

------------------------------------------------------------------------

\|void\| **soft_body_set_linear_stiffness**(body:
:ref:\`RID\<class_RID\>\`, stiffness: :ref:\`float\<class_float\>\`)
:ref:\`🔗\<class_PhysicsServer3D_method_soft_body_set_linear_stiffness\>\`

Sets the linear stiffness of the given soft body. Higher values will
result in a stiffer body, while lower values will increase the body\'s
ability to bend. The value can be between `0.0`{.docutils .literal} and
`1.0`{.docutils .literal} (inclusive).

------------------------------------------------------------------------

\|void\| **soft_body_set_mesh**(body: :ref:\`RID\<class_RID\>\`, mesh:
:ref:\`RID\<class_RID\>\`)
:ref:\`🔗\<class_PhysicsServer3D_method_soft_body_set_mesh\>\`

Sets the mesh of the given soft body.

------------------------------------------------------------------------

\|void\| **soft_body_set_pressure_coefficient**(body:
:ref:\`RID\<class_RID\>\`, pressure_coefficient:
:ref:\`float\<class_float\>\`)
:ref:\`🔗\<class_PhysicsServer3D_method_soft_body_set_pressure_coefficient\>\`

Sets the pressure coefficient of the given soft body. Simulates pressure
build-up from inside this body. Higher values increase the strength of
this effect.

------------------------------------------------------------------------

\|void\| **soft_body_set_ray_pickable**(body: :ref:\`RID\<class_RID\>\`,
enable: :ref:\`bool\<class_bool\>\`)
:ref:\`🔗\<class_PhysicsServer3D_method_soft_body_set_ray_pickable\>\`

Sets whether the given soft body will be pickable when using object
picking.

------------------------------------------------------------------------

\|void\| **soft_body_set_shrinking_factor**(body:
:ref:\`RID\<class_RID\>\`, shrinking_factor:
:ref:\`float\<class_float\>\`)
:ref:\`🔗\<class_PhysicsServer3D_method_soft_body_set_shrinking_factor\>\`

Sets the shrinking factor of the given soft body.

------------------------------------------------------------------------

\|void\| **soft_body_set_simulation_precision**(body:
:ref:\`RID\<class_RID\>\`, simulation_precision:
:ref:\`int\<class_int\>\`)
:ref:\`🔗\<class_PhysicsServer3D_method_soft_body_set_simulation_precision\>\`

Sets the simulation precision of the given soft body. Increasing this
value will improve the resulting simulation, but can affect performance.
Use with care.

------------------------------------------------------------------------

\|void\| **soft_body_set_space**(body: :ref:\`RID\<class_RID\>\`, space:
:ref:\`RID\<class_RID\>\`)
:ref:\`🔗\<class_PhysicsServer3D_method_soft_body_set_space\>\`

Assigns a space to the given soft body (see
:ref:\`space_create()\<class_PhysicsServer3D_method_space_create\>\`).

------------------------------------------------------------------------

\|void\| **soft_body_set_state**(body: :ref:\`RID\<class_RID\>\`, state:
:ref:\`BodyState\<enum_PhysicsServer3D_BodyState\>\`, variant:
:ref:\`Variant\<class_Variant\>\`)
:ref:\`🔗\<class_PhysicsServer3D_method_soft_body_set_state\>\`

Sets the given body state for the given body.

**Note:** Godot\'s default physics implementation does not support
:ref:\`BODY_STATE_LINEAR_VELOCITY\<class_PhysicsServer3D_constant_BODY_STATE_LINEAR_VELOCITY\>\`,
:ref:\`BODY_STATE_ANGULAR_VELOCITY\<class_PhysicsServer3D_constant_BODY_STATE_ANGULAR_VELOCITY\>\`,
:ref:\`BODY_STATE_SLEEPING\<class_PhysicsServer3D_constant_BODY_STATE_SLEEPING\>\`,
or
:ref:\`BODY_STATE_CAN_SLEEP\<class_PhysicsServer3D_constant_BODY_STATE_CAN_SLEEP\>\`.

------------------------------------------------------------------------

\|void\| **soft_body_set_total_mass**(body: :ref:\`RID\<class_RID\>\`,
total_mass: :ref:\`float\<class_float\>\`)
:ref:\`🔗\<class_PhysicsServer3D_method_soft_body_set_total_mass\>\`

Sets the total mass for the given soft body.

------------------------------------------------------------------------

\|void\| **soft_body_set_transform**(body: :ref:\`RID\<class_RID\>\`,
transform: :ref:\`Transform3D\<class_Transform3D\>\`)
:ref:\`🔗\<class_PhysicsServer3D_method_soft_body_set_transform\>\`

Sets the global transform of the given soft body.

------------------------------------------------------------------------

\|void\| **soft_body_update_rendering_server**(body:
:ref:\`RID\<class_RID\>\`, rendering_server_handler:
:ref:\`PhysicsServer3DRenderingServerHandler\<class_PhysicsServer3DRenderingServerHandler\>\`)
:ref:\`🔗\<class_PhysicsServer3D_method_soft_body_update_rendering_server\>\`

Requests that the physics server updates the rendering server with the
latest positions of the given soft body\'s points through the
`rendering_server_handler`{.docutils .literal} interface.

------------------------------------------------------------------------

:ref:\`RID\<class_RID\>\` **space_create**()
:ref:\`🔗\<class_PhysicsServer3D_method_space_create\>\`

Creates a space. A space is a collection of parameters for the physics
engine that can be assigned to an area or a body. It can be assigned to
an area with
:ref:\`area_set_space()\<class_PhysicsServer3D_method_area_set_space\>\`,
or to a body with
:ref:\`body_set_space()\<class_PhysicsServer3D_method_body_set_space\>\`.

------------------------------------------------------------------------

:ref:\`PhysicsDirectSpaceState3D\<class_PhysicsDirectSpaceState3D\>\`
**space_get_direct_state**(space: :ref:\`RID\<class_RID\>\`)
:ref:\`🔗\<class_PhysicsServer3D_method_space_get_direct_state\>\`

Returns the state of a space, a
:ref:\`PhysicsDirectSpaceState3D\<class_PhysicsDirectSpaceState3D\>\`.
This object can be used to make collision/intersection queries.

------------------------------------------------------------------------

:ref:\`float\<class_float\>\` **space_get_param**(space:
:ref:\`RID\<class_RID\>\`, param:
:ref:\`SpaceParameter\<enum_PhysicsServer3D_SpaceParameter\>\`)
\|const\| :ref:\`🔗\<class_PhysicsServer3D_method_space_get_param\>\`

Returns the value of a space parameter.

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **space_is_active**(space:
:ref:\`RID\<class_RID\>\`) \|const\|
:ref:\`🔗\<class_PhysicsServer3D_method_space_is_active\>\`

Returns whether the space is active.

------------------------------------------------------------------------

\|void\| **space_set_active**(space: :ref:\`RID\<class_RID\>\`, active:
:ref:\`bool\<class_bool\>\`)
:ref:\`🔗\<class_PhysicsServer3D_method_space_set_active\>\`

Marks a space as active. It will not have an effect, unless it is
assigned to an area or body.

------------------------------------------------------------------------

\|void\| **space_set_param**(space: :ref:\`RID\<class_RID\>\`, param:
:ref:\`SpaceParameter\<enum_PhysicsServer3D_SpaceParameter\>\`, value:
:ref:\`float\<class_float\>\`)
:ref:\`🔗\<class_PhysicsServer3D_method_space_set_param\>\`

Sets the value for a space parameter. A list of available parameters is
on the :ref:\`SpaceParameter\<enum_PhysicsServer3D_SpaceParameter\>\`
constants.

------------------------------------------------------------------------

:ref:\`RID\<class_RID\>\` **sphere_shape_create**()
:ref:\`🔗\<class_PhysicsServer3D_method_sphere_shape_create\>\`

Creates a 3D sphere shape in the physics server, and returns the
:ref:\`RID\<class_RID\>\` that identifies it. Use
:ref:\`shape_set_data()\<class_PhysicsServer3D_method_shape_set_data\>\`
to set the sphere\'s radius.

------------------------------------------------------------------------

:ref:\`RID\<class_RID\>\` **world_boundary_shape_create**()
:ref:\`🔗\<class_PhysicsServer3D_method_world_boundary_shape_create\>\`

Creates a 3D world boundary shape in the physics server, and returns the
:ref:\`RID\<class_RID\>\` that identifies it. Use
:ref:\`shape_set_data()\<class_PhysicsServer3D_method_shape_set_data\>\`
to set the shape\'s normal direction and distance properties.
::::::::::::::
:::::::::::::::::::::::::::::::::
::::::::::::::::::::::::::::::::::
