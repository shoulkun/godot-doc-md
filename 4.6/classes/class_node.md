::::::::::::: document
  ------------- ------
  github_url:   hide
  ------------- ------

:::::::::::: {#node .section}
[]{#class-node}

# Node

**Inherits:** :ref:\`Object\<class_Object\>\`

**Inherited By:** :ref:\`AnimationMixer\<class_AnimationMixer\>\`,
:ref:\`AudioStreamPlayer\<class_AudioStreamPlayer\>\`,
:ref:\`CanvasItem\<class_CanvasItem\>\`,
:ref:\`CanvasLayer\<class_CanvasLayer\>\`,
:ref:\`EditorFileSystem\<class_EditorFileSystem\>\`,
:ref:\`EditorPlugin\<class_EditorPlugin\>\`,
:ref:\`EditorResourcePreview\<class_EditorResourcePreview\>\`,
:ref:\`HTTPRequest\<class_HTTPRequest\>\`,
:ref:\`InstancePlaceholder\<class_InstancePlaceholder\>\`,
:ref:\`MissingNode\<class_MissingNode\>\`,
:ref:\`MultiplayerSpawner\<class_MultiplayerSpawner\>\`,
:ref:\`MultiplayerSynchronizer\<class_MultiplayerSynchronizer\>\`,
:ref:\`NavigationAgent2D\<class_NavigationAgent2D\>\`,
:ref:\`NavigationAgent3D\<class_NavigationAgent3D\>\`,
:ref:\`Node3D\<class_Node3D\>\`,
:ref:\`ResourcePreloader\<class_ResourcePreloader\>\`,
:ref:\`ShaderGlobalsOverride\<class_ShaderGlobalsOverride\>\`,
:ref:\`StatusIndicator\<class_StatusIndicator\>\`,
:ref:\`Timer\<class_Timer\>\`, :ref:\`Viewport\<class_Viewport\>\`,
:ref:\`WorldEnvironment\<class_WorldEnvironment\>\`

Base class for all scene objects.

::: {#description .classref-introduction-group .section}
## Description

Nodes are Godot\'s building blocks. They can be assigned as the child of
another node, resulting in a tree arrangement. A given node can contain
any number of nodes as children with the requirement that all siblings
(direct children of a node) should have unique names.

A tree of nodes is called a *scene*. Scenes can be saved to the disk and
then instantiated into other scenes. This allows for very high
flexibility in the architecture and data model of Godot projects.

**Scene tree:** The :ref:\`SceneTree\<class_SceneTree\>\` contains the
active tree of nodes. When a node is added to the scene tree, it
receives the
:ref:\`NOTIFICATION_ENTER_TREE\<class_Node_constant_NOTIFICATION_ENTER_TREE\>\`
notification and its
:ref:\`_enter_tree()\<class_Node_private_method__enter_tree\>\`
callback is triggered. Child nodes are always added *after* their parent
node, i.e. the
:ref:\`_enter_tree()\<class_Node_private_method__enter_tree\>\`
callback of a parent node will be triggered before its child\'s.

Once all nodes have been added in the scene tree, they receive the
:ref:\`NOTIFICATION_READY\<class_Node_constant_NOTIFICATION_READY\>\`
notification and their respective
:ref:\`_ready()\<class_Node_private_method__ready\>\` callbacks are
triggered. For groups of nodes, the
:ref:\`_ready()\<class_Node_private_method__ready\>\` callback is
called in reverse order, starting with the children and moving up to the
parent nodes.

This means that when adding a node to the scene tree, the following
order will be used for the callbacks:
:ref:\`_enter_tree()\<class_Node_private_method__enter_tree\>\` of
the parent,
:ref:\`_enter_tree()\<class_Node_private_method__enter_tree\>\` of
the children, :ref:\`_ready()\<class_Node_private_method__ready\>\`
of the children and finally
:ref:\`_ready()\<class_Node_private_method__ready\>\` of the parent
(recursively for the entire scene tree).

**Processing:** Nodes can override the \"process\" state, so that they
receive a callback on each frame requesting them to process (do
something). Normal processing (callback
:ref:\`_process()\<class_Node_private_method__process\>\`, toggled
with :ref:\`set_process()\<class_Node_method_set_process\>\`) happens as
fast as possible and is dependent on the frame rate, so the processing
time *delta* (in seconds) is passed as an argument. Physics processing
(callback
:ref:\`_physics_process()\<class_Node_private_method__physics_process\>\`,
toggled with
:ref:\`set_physics_process()\<class_Node_method_set_physics_process\>\`)
happens a fixed number of times per second (60 by default) and is useful
for code related to the physics engine.

Nodes can also process input events. When present, the
:ref:\`_input()\<class_Node_private_method__input\>\` function will
be called for each input that the program receives. In many cases, this
can be overkill (unless used for simple projects), and the
:ref:\`_unhandled_input()\<class_Node_private_method__unhandled_input\>\`
function might be preferred; it is called when the input event was not
handled by anyone else (typically, GUI :ref:\`Control\<class_Control\>\`
nodes), ensuring that the node only receives the events that were meant
for it.

To keep track of the scene hierarchy (especially when instantiating
scenes into other scenes), an \"owner\" can be set for the node with the
:ref:\`owner\<class_Node_property_owner\>\` property. This keeps track
of who instantiated what. This is mostly useful when writing editors and
tools, though.

Finally, when a node is freed with
:ref:\`Object.free()\<class_Object_method_free\>\` or
:ref:\`queue_free()\<class_Node_method_queue_free\>\`, it will also free
all its children.

**Groups:** Nodes can be added to as many groups as you want to be easy
to manage, you could create groups like \"enemies\" or \"collectables\"
for example, depending on your game. See
:ref:\`add_to_group()\<class_Node_method_add_to_group\>\`,
:ref:\`is_in_group()\<class_Node_method_is_in_group\>\` and
:ref:\`remove_from_group()\<class_Node_method_remove_from_group\>\`. You
can then retrieve all nodes in these groups, iterate them and even call
methods on groups via the methods on
:ref:\`SceneTree\<class_SceneTree\>\`.

**Networking with nodes:** After connecting to a server (or making one,
see :ref:\`ENetMultiplayerPeer\<class_ENetMultiplayerPeer\>\`), it is
possible to use the built-in RPC (remote procedure call) system to
communicate over the network. By calling
:ref:\`rpc()\<class_Node_method_rpc\>\` with a method name, it will be
called locally and in all connected peers (peers = clients and the
server that accepts connections). To identify which node receives the
RPC call, Godot will use its :ref:\`NodePath\<class_NodePath\>\` (make
sure node names are the same on all peers). Also, take a look at the
high-level networking tutorial and corresponding demos.

**Note:** The `script`{.docutils .literal} property is part of the
:ref:\`Object\<class_Object\>\` class, not **Node**. It isn\'t exposed
like most properties but does have a setter and getter (see
:ref:\`Object.set_script()\<class_Object_method_set_script\>\` and
:ref:\`Object.get_script()\<class_Object_method_get_script\>\`).
:::

::: {#tutorials .classref-introduction-group .section}
## Tutorials

- :doc:\`Nodes and scenes
  \<../getting_started/step_by_step/nodes_and_scenes\>\`
- [All
  Demos](https://github.com/godotengine/godot-demo-projects/){.reference
  .external}
:::

::: {#properties .classref-reftable-group .section}
## Properties

  ----------------------------------------------------------------------------------- --------------------------------------------------------------------------------------- -----------------------------
  :ref:\`AutoTranslateMode\<enum_Node_AutoTranslateMode\>\`                           :ref:\`auto_translate_mode\<class_Node_property_auto_translate_mode\>\`                 `0`{.docutils .literal}
  :ref:\`String\<class_String\>\`                                                     :ref:\`editor_description\<class_Node_property_editor_description\>\`                   `""`{.docutils .literal}
  :ref:\`MultiplayerAPI\<class_MultiplayerAPI\>\`                                     :ref:\`multiplayer\<class_Node_property_multiplayer\>\`                                  
  :ref:\`StringName\<class_StringName\>\`                                             :ref:\`name\<class_Node_property_name\>\`                                                
  :ref:\`Node\<class_Node\>\`                                                         :ref:\`owner\<class_Node_property_owner\>\`                                              
  :ref:\`PhysicsInterpolationMode\<enum_Node_PhysicsInterpolationMode\>\`             :ref:\`physics_interpolation_mode\<class_Node_property_physics_interpolation_mode\>\`   `0`{.docutils .literal}
  :ref:\`ProcessMode\<enum_Node_ProcessMode\>\`                                       :ref:\`process_mode\<class_Node_property_process_mode\>\`                               `0`{.docutils .literal}
  :ref:\`int\<class_int\>\`                                                           :ref:\`process_physics_priority\<class_Node_property_process_physics_priority\>\`       `0`{.docutils .literal}
  :ref:\`int\<class_int\>\`                                                           :ref:\`process_priority\<class_Node_property_process_priority\>\`                       `0`{.docutils .literal}
  :ref:\`ProcessThreadGroup\<enum_Node_ProcessThreadGroup\>\`                         :ref:\`process_thread_group\<class_Node_property_process_thread_group\>\`               `0`{.docutils .literal}
  :ref:\`int\<class_int\>\`                                                           :ref:\`process_thread_group_order\<class_Node_property_process_thread_group_order\>\`    
  \|bitfield\|\[:ref:\`ProcessThreadMessages\<enum_Node_ProcessThreadMessages\>\`\]   :ref:\`process_thread_messages\<class_Node_property_process_thread_messages\>\`          
  :ref:\`String\<class_String\>\`                                                     :ref:\`scene_file_path\<class_Node_property_scene_file_path\>\`                          
  :ref:\`bool\<class_bool\>\`                                                         :ref:\`unique_name_in_owner\<class_Node_property_unique_name_in_owner\>\`               `false`{.docutils .literal}
  ----------------------------------------------------------------------------------- --------------------------------------------------------------------------------------- -----------------------------
:::

::: {#methods .classref-reftable-group .section}
## Methods

  -------------------------------------------------------------------------- -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------
  \|void\|                                                                   :ref:\`_enter_tree\<class_Node_private_method__enter_tree\>\`() \|virtual\|
  \|void\|                                                                   :ref:\`_exit_tree\<class_Node_private_method__exit_tree\>\`() \|virtual\|
  :ref:\`PackedStringArray\<class_PackedStringArray\>\`                      :ref:\`_get_accessibility_configuration_warnings\<class_Node_private_method__get_accessibility_configuration_warnings\>\`() \|virtual\| \|const\|
  :ref:\`PackedStringArray\<class_PackedStringArray\>\`                      :ref:\`_get_configuration_warnings\<class_Node_private_method__get_configuration_warnings\>\`() \|virtual\| \|const\|
  :ref:\`RID\<class_RID\>\`                                                  :ref:\`_get_focused_accessibility_element\<class_Node_private_method__get_focused_accessibility_element\>\`() \|virtual\| \|const\|
  \|void\|                                                                   :ref:\`_input\<class_Node_private_method__input\>\`(event: :ref:\`InputEvent\<class_InputEvent\>\`) \|virtual\|
  \|void\|                                                                   :ref:\`_physics_process\<class_Node_private_method__physics_process\>\`(delta: :ref:\`float\<class_float\>\`) \|virtual\|
  \|void\|                                                                   :ref:\`_process\<class_Node_private_method__process\>\`(delta: :ref:\`float\<class_float\>\`) \|virtual\|
  \|void\|                                                                   :ref:\`_ready\<class_Node_private_method__ready\>\`() \|virtual\|
  \|void\|                                                                   :ref:\`_shortcut_input\<class_Node_private_method__shortcut_input\>\`(event: :ref:\`InputEvent\<class_InputEvent\>\`) \|virtual\|
  \|void\|                                                                   :ref:\`_unhandled_input\<class_Node_private_method__unhandled_input\>\`(event: :ref:\`InputEvent\<class_InputEvent\>\`) \|virtual\|
  \|void\|                                                                   :ref:\`_unhandled_key_input\<class_Node_private_method__unhandled_key_input\>\`(event: :ref:\`InputEvent\<class_InputEvent\>\`) \|virtual\|
  \|void\|                                                                   :ref:\`add_child\<class_Node_method_add_child\>\`(node: :ref:\`Node\<class_Node\>\`, force_readable_name: :ref:\`bool\<class_bool\>\` = false, internal: :ref:\`InternalMode\<enum_Node_InternalMode\>\` = 0)
  \|void\|                                                                   :ref:\`add_sibling\<class_Node_method_add_sibling\>\`(sibling: :ref:\`Node\<class_Node\>\`, force_readable_name: :ref:\`bool\<class_bool\>\` = false)
  \|void\|                                                                   :ref:\`add_to_group\<class_Node_method_add_to_group\>\`(group: :ref:\`StringName\<class_StringName\>\`, persistent: :ref:\`bool\<class_bool\>\` = false)
  :ref:\`String\<class_String\>\`                                            :ref:\`atr\<class_Node_method_atr\>\`(message: :ref:\`String\<class_String\>\`, context: :ref:\`StringName\<class_StringName\>\` = \"\") \|const\|
  :ref:\`String\<class_String\>\`                                            :ref:\`atr_n\<class_Node_method_atr_n\>\`(message: :ref:\`String\<class_String\>\`, plural_message: :ref:\`StringName\<class_StringName\>\`, n: :ref:\`int\<class_int\>\`, context: :ref:\`StringName\<class_StringName\>\` = \"\") \|const\|
  :ref:\`Variant\<class_Variant\>\`                                          :ref:\`call_deferred_thread_group\<class_Node_method_call_deferred_thread_group\>\`(method: :ref:\`StringName\<class_StringName\>\`, \...) \|vararg\|
  :ref:\`Variant\<class_Variant\>\`                                          :ref:\`call_thread_safe\<class_Node_method_call_thread_safe\>\`(method: :ref:\`StringName\<class_StringName\>\`, \...) \|vararg\|
  :ref:\`bool\<class_bool\>\`                                                :ref:\`can_auto_translate\<class_Node_method_can_auto_translate\>\`() \|const\|
  :ref:\`bool\<class_bool\>\`                                                :ref:\`can_process\<class_Node_method_can_process\>\`() \|const\|
  :ref:\`Tween\<class_Tween\>\`                                              :ref:\`create_tween\<class_Node_method_create_tween\>\`()
  :ref:\`Node\<class_Node\>\`                                                :ref:\`duplicate\<class_Node_method_duplicate\>\`(flags: :ref:\`int\<class_int\>\` = 15) \|const\|
  :ref:\`Node\<class_Node\>\`                                                :ref:\`find_child\<class_Node_method_find_child\>\`(pattern: :ref:\`String\<class_String\>\`, recursive: :ref:\`bool\<class_bool\>\` = true, owned: :ref:\`bool\<class_bool\>\` = true) \|const\|
  :ref:\`Array\<class_Array\>\`\[:ref:\`Node\<class_Node\>\`\]               :ref:\`find_children\<class_Node_method_find_children\>\`(pattern: :ref:\`String\<class_String\>\`, type: :ref:\`String\<class_String\>\` = \"\", recursive: :ref:\`bool\<class_bool\>\` = true, owned: :ref:\`bool\<class_bool\>\` = true) \|const\|
  :ref:\`Node\<class_Node\>\`                                                :ref:\`find_parent\<class_Node_method_find_parent\>\`(pattern: :ref:\`String\<class_String\>\`) \|const\|
  :ref:\`RID\<class_RID\>\`                                                  :ref:\`get_accessibility_element\<class_Node_method_get_accessibility_element\>\`() \|const\|
  :ref:\`Node\<class_Node\>\`                                                :ref:\`get_child\<class_Node_method_get_child\>\`(idx: :ref:\`int\<class_int\>\`, include_internal: :ref:\`bool\<class_bool\>\` = false) \|const\|
  :ref:\`int\<class_int\>\`                                                  :ref:\`get_child_count\<class_Node_method_get_child_count\>\`(include_internal: :ref:\`bool\<class_bool\>\` = false) \|const\|
  :ref:\`Array\<class_Array\>\`\[:ref:\`Node\<class_Node\>\`\]               :ref:\`get_children\<class_Node_method_get_children\>\`(include_internal: :ref:\`bool\<class_bool\>\` = false) \|const\|
  :ref:\`Array\<class_Array\>\`\[:ref:\`StringName\<class_StringName\>\`\]   :ref:\`get_groups\<class_Node_method_get_groups\>\`() \|const\|
  :ref:\`int\<class_int\>\`                                                  :ref:\`get_index\<class_Node_method_get_index\>\`(include_internal: :ref:\`bool\<class_bool\>\` = false) \|const\|
  :ref:\`Window\<class_Window\>\`                                            :ref:\`get_last_exclusive_window\<class_Node_method_get_last_exclusive_window\>\`() \|const\|
  :ref:\`int\<class_int\>\`                                                  :ref:\`get_multiplayer_authority\<class_Node_method_get_multiplayer_authority\>\`() \|const\|
  :ref:\`Node\<class_Node\>\`                                                :ref:\`get_node\<class_Node_method_get_node\>\`(path: :ref:\`NodePath\<class_NodePath\>\`) \|const\|
  :ref:\`Array\<class_Array\>\`                                              :ref:\`get_node_and_resource\<class_Node_method_get_node_and_resource\>\`(path: :ref:\`NodePath\<class_NodePath\>\`)
  :ref:\`Node\<class_Node\>\`                                                :ref:\`get_node_or_null\<class_Node_method_get_node_or_null\>\`(path: :ref:\`NodePath\<class_NodePath\>\`) \|const\|
  :ref:\`Variant\<class_Variant\>\`                                          :ref:\`get_node_rpc_config\<class_Node_method_get_node_rpc_config\>\`() \|const\|
  :ref:\`Array\<class_Array\>\`\[:ref:\`int\<class_int\>\`\]                 :ref:\`get_orphan_node_ids\<class_Node_method_get_orphan_node_ids\>\`() \|static\|
  :ref:\`Node\<class_Node\>\`                                                :ref:\`get_parent\<class_Node_method_get_parent\>\`() \|const\|
  :ref:\`NodePath\<class_NodePath\>\`                                        :ref:\`get_path\<class_Node_method_get_path\>\`() \|const\|
  :ref:\`NodePath\<class_NodePath\>\`                                        :ref:\`get_path_to\<class_Node_method_get_path_to\>\`(node: :ref:\`Node\<class_Node\>\`, use_unique_path: :ref:\`bool\<class_bool\>\` = false) \|const\|
  :ref:\`float\<class_float\>\`                                              :ref:\`get_physics_process_delta_time\<class_Node_method_get_physics_process_delta_time\>\`() \|const\|
  :ref:\`float\<class_float\>\`                                              :ref:\`get_process_delta_time\<class_Node_method_get_process_delta_time\>\`() \|const\|
  :ref:\`bool\<class_bool\>\`                                                :ref:\`get_scene_instance_load_placeholder\<class_Node_method_get_scene_instance_load_placeholder\>\`() \|const\|
  :ref:\`SceneTree\<class_SceneTree\>\`                                      :ref:\`get_tree\<class_Node_method_get_tree\>\`() \|const\|
  :ref:\`String\<class_String\>\`                                            :ref:\`get_tree_string\<class_Node_method_get_tree_string\>\`()
  :ref:\`String\<class_String\>\`                                            :ref:\`get_tree_string_pretty\<class_Node_method_get_tree_string_pretty\>\`()
  :ref:\`Viewport\<class_Viewport\>\`                                        :ref:\`get_viewport\<class_Node_method_get_viewport\>\`() \|const\|
  :ref:\`Window\<class_Window\>\`                                            :ref:\`get_window\<class_Node_method_get_window\>\`() \|const\|
  :ref:\`bool\<class_bool\>\`                                                :ref:\`has_node\<class_Node_method_has_node\>\`(path: :ref:\`NodePath\<class_NodePath\>\`) \|const\|
  :ref:\`bool\<class_bool\>\`                                                :ref:\`has_node_and_resource\<class_Node_method_has_node_and_resource\>\`(path: :ref:\`NodePath\<class_NodePath\>\`) \|const\|
  :ref:\`bool\<class_bool\>\`                                                :ref:\`is_ancestor_of\<class_Node_method_is_ancestor_of\>\`(node: :ref:\`Node\<class_Node\>\`) \|const\|
  :ref:\`bool\<class_bool\>\`                                                :ref:\`is_displayed_folded\<class_Node_method_is_displayed_folded\>\`() \|const\|
  :ref:\`bool\<class_bool\>\`                                                :ref:\`is_editable_instance\<class_Node_method_is_editable_instance\>\`(node: :ref:\`Node\<class_Node\>\`) \|const\|
  :ref:\`bool\<class_bool\>\`                                                :ref:\`is_greater_than\<class_Node_method_is_greater_than\>\`(node: :ref:\`Node\<class_Node\>\`) \|const\|
  :ref:\`bool\<class_bool\>\`                                                :ref:\`is_in_group\<class_Node_method_is_in_group\>\`(group: :ref:\`StringName\<class_StringName\>\`) \|const\|
  :ref:\`bool\<class_bool\>\`                                                :ref:\`is_inside_tree\<class_Node_method_is_inside_tree\>\`() \|const\|
  :ref:\`bool\<class_bool\>\`                                                :ref:\`is_multiplayer_authority\<class_Node_method_is_multiplayer_authority\>\`() \|const\|
  :ref:\`bool\<class_bool\>\`                                                :ref:\`is_node_ready\<class_Node_method_is_node_ready\>\`() \|const\|
  :ref:\`bool\<class_bool\>\`                                                :ref:\`is_part_of_edited_scene\<class_Node_method_is_part_of_edited_scene\>\`() \|const\|
  :ref:\`bool\<class_bool\>\`                                                :ref:\`is_physics_interpolated\<class_Node_method_is_physics_interpolated\>\`() \|const\|
  :ref:\`bool\<class_bool\>\`                                                :ref:\`is_physics_interpolated_and_enabled\<class_Node_method_is_physics_interpolated_and_enabled\>\`() \|const\|
  :ref:\`bool\<class_bool\>\`                                                :ref:\`is_physics_processing\<class_Node_method_is_physics_processing\>\`() \|const\|
  :ref:\`bool\<class_bool\>\`                                                :ref:\`is_physics_processing_internal\<class_Node_method_is_physics_processing_internal\>\`() \|const\|
  :ref:\`bool\<class_bool\>\`                                                :ref:\`is_processing\<class_Node_method_is_processing\>\`() \|const\|
  :ref:\`bool\<class_bool\>\`                                                :ref:\`is_processing_input\<class_Node_method_is_processing_input\>\`() \|const\|
  :ref:\`bool\<class_bool\>\`                                                :ref:\`is_processing_internal\<class_Node_method_is_processing_internal\>\`() \|const\|
  :ref:\`bool\<class_bool\>\`                                                :ref:\`is_processing_shortcut_input\<class_Node_method_is_processing_shortcut_input\>\`() \|const\|
  :ref:\`bool\<class_bool\>\`                                                :ref:\`is_processing_unhandled_input\<class_Node_method_is_processing_unhandled_input\>\`() \|const\|
  :ref:\`bool\<class_bool\>\`                                                :ref:\`is_processing_unhandled_key_input\<class_Node_method_is_processing_unhandled_key_input\>\`() \|const\|
  \|void\|                                                                   :ref:\`move_child\<class_Node_method_move_child\>\`(child_node: :ref:\`Node\<class_Node\>\`, to_index: :ref:\`int\<class_int\>\`)
  \|void\|                                                                   :ref:\`notify_deferred_thread_group\<class_Node_method_notify_deferred_thread_group\>\`(what: :ref:\`int\<class_int\>\`)
  \|void\|                                                                   :ref:\`notify_thread_safe\<class_Node_method_notify_thread_safe\>\`(what: :ref:\`int\<class_int\>\`)
  \|void\|                                                                   :ref:\`print_orphan_nodes\<class_Node_method_print_orphan_nodes\>\`() \|static\|
  \|void\|                                                                   :ref:\`print_tree\<class_Node_method_print_tree\>\`()
  \|void\|                                                                   :ref:\`print_tree_pretty\<class_Node_method_print_tree_pretty\>\`()
  \|void\|                                                                   :ref:\`propagate_call\<class_Node_method_propagate_call\>\`(method: :ref:\`StringName\<class_StringName\>\`, args: :ref:\`Array\<class_Array\>\` = \[\], parent_first: :ref:\`bool\<class_bool\>\` = false)
  \|void\|                                                                   :ref:\`propagate_notification\<class_Node_method_propagate_notification\>\`(what: :ref:\`int\<class_int\>\`)
  \|void\|                                                                   :ref:\`queue_accessibility_update\<class_Node_method_queue_accessibility_update\>\`()
  \|void\|                                                                   :ref:\`queue_free\<class_Node_method_queue_free\>\`()
  \|void\|                                                                   :ref:\`remove_child\<class_Node_method_remove_child\>\`(node: :ref:\`Node\<class_Node\>\`)
  \|void\|                                                                   :ref:\`remove_from_group\<class_Node_method_remove_from_group\>\`(group: :ref:\`StringName\<class_StringName\>\`)
  \|void\|                                                                   :ref:\`reparent\<class_Node_method_reparent\>\`(new_parent: :ref:\`Node\<class_Node\>\`, keep_global_transform: :ref:\`bool\<class_bool\>\` = true)
  \|void\|                                                                   :ref:\`replace_by\<class_Node_method_replace_by\>\`(node: :ref:\`Node\<class_Node\>\`, keep_groups: :ref:\`bool\<class_bool\>\` = false)
  \|void\|                                                                   :ref:\`request_ready\<class_Node_method_request_ready\>\`()
  \|void\|                                                                   :ref:\`reset_physics_interpolation\<class_Node_method_reset_physics_interpolation\>\`()
  :ref:\`Error\<enum_@GlobalScope_Error\>\`                                 :ref:\`rpc\<class_Node_method_rpc\>\`(method: :ref:\`StringName\<class_StringName\>\`, \...) \|vararg\|
  \|void\|                                                                   :ref:\`rpc_config\<class_Node_method_rpc_config\>\`(method: :ref:\`StringName\<class_StringName\>\`, config: :ref:\`Variant\<class_Variant\>\`)
  :ref:\`Error\<enum_@GlobalScope_Error\>\`                                 :ref:\`rpc_id\<class_Node_method_rpc_id\>\`(peer_id: :ref:\`int\<class_int\>\`, method: :ref:\`StringName\<class_StringName\>\`, \...) \|vararg\|
  \|void\|                                                                   :ref:\`set_deferred_thread_group\<class_Node_method_set_deferred_thread_group\>\`(property: :ref:\`StringName\<class_StringName\>\`, value: :ref:\`Variant\<class_Variant\>\`)
  \|void\|                                                                   :ref:\`set_display_folded\<class_Node_method_set_display_folded\>\`(fold: :ref:\`bool\<class_bool\>\`)
  \|void\|                                                                   :ref:\`set_editable_instance\<class_Node_method_set_editable_instance\>\`(node: :ref:\`Node\<class_Node\>\`, is_editable: :ref:\`bool\<class_bool\>\`)
  \|void\|                                                                   :ref:\`set_multiplayer_authority\<class_Node_method_set_multiplayer_authority\>\`(id: :ref:\`int\<class_int\>\`, recursive: :ref:\`bool\<class_bool\>\` = true)
  \|void\|                                                                   :ref:\`set_physics_process\<class_Node_method_set_physics_process\>\`(enable: :ref:\`bool\<class_bool\>\`)
  \|void\|                                                                   :ref:\`set_physics_process_internal\<class_Node_method_set_physics_process_internal\>\`(enable: :ref:\`bool\<class_bool\>\`)
  \|void\|                                                                   :ref:\`set_process\<class_Node_method_set_process\>\`(enable: :ref:\`bool\<class_bool\>\`)
  \|void\|                                                                   :ref:\`set_process_input\<class_Node_method_set_process_input\>\`(enable: :ref:\`bool\<class_bool\>\`)
  \|void\|                                                                   :ref:\`set_process_internal\<class_Node_method_set_process_internal\>\`(enable: :ref:\`bool\<class_bool\>\`)
  \|void\|                                                                   :ref:\`set_process_shortcut_input\<class_Node_method_set_process_shortcut_input\>\`(enable: :ref:\`bool\<class_bool\>\`)
  \|void\|                                                                   :ref:\`set_process_unhandled_input\<class_Node_method_set_process_unhandled_input\>\`(enable: :ref:\`bool\<class_bool\>\`)
  \|void\|                                                                   :ref:\`set_process_unhandled_key_input\<class_Node_method_set_process_unhandled_key_input\>\`(enable: :ref:\`bool\<class_bool\>\`)
  \|void\|                                                                   :ref:\`set_scene_instance_load_placeholder\<class_Node_method_set_scene_instance_load_placeholder\>\`(load_placeholder: :ref:\`bool\<class_bool\>\`)
  \|void\|                                                                   :ref:\`set_thread_safe\<class_Node_method_set_thread_safe\>\`(property: :ref:\`StringName\<class_StringName\>\`, value: :ref:\`Variant\<class_Variant\>\`)
  \|void\|                                                                   :ref:\`set_translation_domain_inherited\<class_Node_method_set_translation_domain_inherited\>\`()
  \|void\|                                                                   :ref:\`update_configuration_warnings\<class_Node_method_update_configuration_warnings\>\`()
  -------------------------------------------------------------------------- -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------
:::

------------------------------------------------------------------------

::: {#signals .classref-descriptions-group .section}
## Signals

**child_entered_tree**(node: :ref:\`Node\<class_Node\>\`)
:ref:\`🔗\<class_Node_signal_child_entered_tree\>\`

Emitted when the child `node`{.docutils .literal} enters the
:ref:\`SceneTree\<class_SceneTree\>\`, usually because this node entered
the tree (see :ref:\`tree_entered\<class_Node_signal_tree_entered\>\`),
or :ref:\`add_child()\<class_Node_method_add_child\>\` has been called.

This signal is emitted *after* the child node\'s own
:ref:\`NOTIFICATION_ENTER_TREE\<class_Node_constant_NOTIFICATION_ENTER_TREE\>\`
and :ref:\`tree_entered\<class_Node_signal_tree_entered\>\`.

------------------------------------------------------------------------

**child_exiting_tree**(node: :ref:\`Node\<class_Node\>\`)
:ref:\`🔗\<class_Node_signal_child_exiting_tree\>\`

Emitted when the child `node`{.docutils .literal} is about to exit the
:ref:\`SceneTree\<class_SceneTree\>\`, usually because this node is
exiting the tree (see
:ref:\`tree_exiting\<class_Node_signal_tree_exiting\>\`), or because the
child `node`{.docutils .literal} is being removed or freed.

When this signal is received, the child `node`{.docutils .literal} is
still accessible inside the tree. This signal is emitted *after* the
child node\'s own
:ref:\`tree_exiting\<class_Node_signal_tree_exiting\>\` and
:ref:\`NOTIFICATION_EXIT_TREE\<class_Node_constant_NOTIFICATION_EXIT_TREE\>\`.

------------------------------------------------------------------------

**child_order_changed**()
:ref:\`🔗\<class_Node_signal_child_order_changed\>\`

Emitted when the list of children is changed. This happens when child
nodes are added, moved or removed.

------------------------------------------------------------------------

**editor_description_changed**(node: :ref:\`Node\<class_Node\>\`)
:ref:\`🔗\<class_Node_signal_editor_description_changed\>\`

Emitted when the node\'s editor description field changed.

------------------------------------------------------------------------

**editor_state_changed**()
:ref:\`🔗\<class_Node_signal_editor_state_changed\>\`

Emitted when an attribute of the node that is relevant to the editor is
changed. Only emitted in the editor.

------------------------------------------------------------------------

**ready**() :ref:\`🔗\<class_Node_signal_ready\>\`

Emitted when the node is considered ready, after
:ref:\`_ready()\<class_Node_private_method__ready\>\` is called.

------------------------------------------------------------------------

**renamed**() :ref:\`🔗\<class_Node_signal_renamed\>\`

Emitted when the node\'s :ref:\`name\<class_Node_property_name\>\` is
changed, if the node is inside the tree.

------------------------------------------------------------------------

**replacing_by**(node: :ref:\`Node\<class_Node\>\`)
:ref:\`🔗\<class_Node_signal_replacing_by\>\`

Emitted when this node is being replaced by the `node`{.docutils
.literal}, see :ref:\`replace_by()\<class_Node_method_replace_by\>\`.

This signal is emitted *after* `node`{.docutils .literal} has been added
as a child of the original parent node, but *before* all original child
nodes have been reparented to `node`{.docutils .literal}.

------------------------------------------------------------------------

**tree_entered**() :ref:\`🔗\<class_Node_signal_tree_entered\>\`

Emitted when the node enters the tree.

This signal is emitted *after* the related
:ref:\`NOTIFICATION_ENTER_TREE\<class_Node_constant_NOTIFICATION_ENTER_TREE\>\`
notification.

------------------------------------------------------------------------

**tree_exited**() :ref:\`🔗\<class_Node_signal_tree_exited\>\`

Emitted after the node exits the tree and is no longer active.

This signal is emitted *after* the related
:ref:\`NOTIFICATION_EXIT_TREE\<class_Node_constant_NOTIFICATION_EXIT_TREE\>\`
notification.

------------------------------------------------------------------------

**tree_exiting**() :ref:\`🔗\<class_Node_signal_tree_exiting\>\`

Emitted when the node is just about to exit the tree. The node is still
valid. As such, this is the right place for de-initialization (or a
\"destructor\", if you will).

This signal is emitted *after* the node\'s
:ref:\`_exit_tree()\<class_Node_private_method__exit_tree\>\`, and
*before* the related
:ref:\`NOTIFICATION_EXIT_TREE\<class_Node_constant_NOTIFICATION_EXIT_TREE\>\`.
:::

------------------------------------------------------------------------

::: {#enumerations .classref-descriptions-group .section}
## Enumerations

enum **ProcessMode**: :ref:\`🔗\<enum_Node_ProcessMode\>\`

:ref:\`ProcessMode\<enum_Node_ProcessMode\>\` **PROCESS_MODE_INHERIT** =
`0`{.docutils .literal}

Inherits :ref:\`process_mode\<class_Node_property_process_mode\>\` from
the node\'s parent. This is the default for any newly created node.

:ref:\`ProcessMode\<enum_Node_ProcessMode\>\` **PROCESS_MODE_PAUSABLE**
= `1`{.docutils .literal}

Stops processing when
:ref:\`SceneTree.paused\<class_SceneTree_property_paused\>\` is
`true`{.docutils .literal}. This is the inverse of
:ref:\`PROCESS_MODE_WHEN_PAUSED\<class_Node_constant_PROCESS_MODE_WHEN_PAUSED\>\`,
and the default for the root node.

:ref:\`ProcessMode\<enum_Node_ProcessMode\>\`
**PROCESS_MODE_WHEN_PAUSED** = `2`{.docutils .literal}

Process **only** when
:ref:\`SceneTree.paused\<class_SceneTree_property_paused\>\` is
`true`{.docutils .literal}. This is the inverse of
:ref:\`PROCESS_MODE_PAUSABLE\<class_Node_constant_PROCESS_MODE_PAUSABLE\>\`.

:ref:\`ProcessMode\<enum_Node_ProcessMode\>\` **PROCESS_MODE_ALWAYS** =
`3`{.docutils .literal}

Always process. Keeps processing, ignoring
:ref:\`SceneTree.paused\<class_SceneTree_property_paused\>\`. This is
the inverse of
:ref:\`PROCESS_MODE_DISABLED\<class_Node_constant_PROCESS_MODE_DISABLED\>\`.

:ref:\`ProcessMode\<enum_Node_ProcessMode\>\` **PROCESS_MODE_DISABLED**
= `4`{.docutils .literal}

Never process. Completely disables processing, ignoring
:ref:\`SceneTree.paused\<class_SceneTree_property_paused\>\`. This is
the inverse of
:ref:\`PROCESS_MODE_ALWAYS\<class_Node_constant_PROCESS_MODE_ALWAYS\>\`.

------------------------------------------------------------------------

enum **ProcessThreadGroup**: :ref:\`🔗\<enum_Node_ProcessThreadGroup\>\`

:ref:\`ProcessThreadGroup\<enum_Node_ProcessThreadGroup\>\`
**PROCESS_THREAD_GROUP_INHERIT** = `0`{.docutils .literal}

Process this node based on the thread group mode of the first parent (or
grandparent) node that has a thread group mode that is not inherit. See
:ref:\`process_thread_group\<class_Node_property_process_thread_group\>\`
for more information.

:ref:\`ProcessThreadGroup\<enum_Node_ProcessThreadGroup\>\`
**PROCESS_THREAD_GROUP_MAIN_THREAD** = `1`{.docutils .literal}

Process this node (and child nodes set to inherit) on the main thread.
See
:ref:\`process_thread_group\<class_Node_property_process_thread_group\>\`
for more information.

:ref:\`ProcessThreadGroup\<enum_Node_ProcessThreadGroup\>\`
**PROCESS_THREAD_GROUP_SUB_THREAD** = `2`{.docutils .literal}

Process this node (and child nodes set to inherit) on a sub-thread. See
:ref:\`process_thread_group\<class_Node_property_process_thread_group\>\`
for more information.

------------------------------------------------------------------------

flags **ProcessThreadMessages**:
:ref:\`🔗\<enum_Node_ProcessThreadMessages\>\`

:ref:\`ProcessThreadMessages\<enum_Node_ProcessThreadMessages\>\`
**FLAG_PROCESS_THREAD_MESSAGES** = `1`{.docutils .literal}

Allows this node to process threaded messages created with
:ref:\`call_deferred_thread_group()\<class_Node_method_call_deferred_thread_group\>\`
right before
:ref:\`_process()\<class_Node_private_method__process\>\` is called.

:ref:\`ProcessThreadMessages\<enum_Node_ProcessThreadMessages\>\`
**FLAG_PROCESS_THREAD_MESSAGES_PHYSICS** = `2`{.docutils .literal}

Allows this node to process threaded messages created with
:ref:\`call_deferred_thread_group()\<class_Node_method_call_deferred_thread_group\>\`
right before
:ref:\`_physics_process()\<class_Node_private_method__physics_process\>\`
is called.

:ref:\`ProcessThreadMessages\<enum_Node_ProcessThreadMessages\>\`
**FLAG_PROCESS_THREAD_MESSAGES_ALL** = `3`{.docutils .literal}

Allows this node to process threaded messages created with
:ref:\`call_deferred_thread_group()\<class_Node_method_call_deferred_thread_group\>\`
right before either
:ref:\`_process()\<class_Node_private_method__process\>\` or
:ref:\`_physics_process()\<class_Node_private_method__physics_process\>\`
are called.

------------------------------------------------------------------------

enum **PhysicsInterpolationMode**:
:ref:\`🔗\<enum_Node_PhysicsInterpolationMode\>\`

:ref:\`PhysicsInterpolationMode\<enum_Node_PhysicsInterpolationMode\>\`
**PHYSICS_INTERPOLATION_MODE_INHERIT** = `0`{.docutils .literal}

Inherits
:ref:\`physics_interpolation_mode\<class_Node_property_physics_interpolation_mode\>\`
from the node\'s parent. This is the default for any newly created node.

:ref:\`PhysicsInterpolationMode\<enum_Node_PhysicsInterpolationMode\>\`
**PHYSICS_INTERPOLATION_MODE_ON** = `1`{.docutils .literal}

Enables physics interpolation for this node and for children set to
:ref:\`PHYSICS_INTERPOLATION_MODE_INHERIT\<class_Node_constant_PHYSICS_INTERPOLATION_MODE_INHERIT\>\`.
This is the default for the root node.

:ref:\`PhysicsInterpolationMode\<enum_Node_PhysicsInterpolationMode\>\`
**PHYSICS_INTERPOLATION_MODE_OFF** = `2`{.docutils .literal}

Disables physics interpolation for this node and for children set to
:ref:\`PHYSICS_INTERPOLATION_MODE_INHERIT\<class_Node_constant_PHYSICS_INTERPOLATION_MODE_INHERIT\>\`.

------------------------------------------------------------------------

enum **DuplicateFlags**: :ref:\`🔗\<enum_Node_DuplicateFlags\>\`

:ref:\`DuplicateFlags\<enum_Node_DuplicateFlags\>\`
**DUPLICATE_SIGNALS** = `1`{.docutils .literal}

Duplicate the node\'s signal connections that are connected with the
:ref:\`Object.CONNECT_PERSIST\<class_Object_constant_CONNECT_PERSIST\>\`
flag.

:ref:\`DuplicateFlags\<enum_Node_DuplicateFlags\>\` **DUPLICATE_GROUPS**
= `2`{.docutils .literal}

Duplicate the node\'s groups.

:ref:\`DuplicateFlags\<enum_Node_DuplicateFlags\>\`
**DUPLICATE_SCRIPTS** = `4`{.docutils .literal}

Duplicate the node\'s script (also overriding the duplicated children\'s
scripts, if combined with
:ref:\`DUPLICATE_USE_INSTANTIATION\<class_Node_constant_DUPLICATE_USE_INSTANTIATION\>\`).

:ref:\`DuplicateFlags\<enum_Node_DuplicateFlags\>\`
**DUPLICATE_USE_INSTANTIATION** = `8`{.docutils .literal}

Duplicate using
:ref:\`PackedScene.instantiate()\<class_PackedScene_method_instantiate\>\`.
If the node comes from a scene saved on disk, reuses
:ref:\`PackedScene.instantiate()\<class_PackedScene_method_instantiate\>\`
as the base for the duplicated node and its children.

:ref:\`DuplicateFlags\<enum_Node_DuplicateFlags\>\`
**DUPLICATE_INTERNAL_STATE** = `16`{.docutils .literal}

Duplicate also non-serializable variables (i.e. without
:ref:\`@GlobalScope.PROPERTY_USAGE_STORAGE\<class_@GlobalScope_constant_PROPERTY_USAGE_STORAGE\>\`).

:ref:\`DuplicateFlags\<enum_Node_DuplicateFlags\>\`
**DUPLICATE_DEFAULT** = `15`{.docutils .literal}

Duplicate using default flags. This constant is useful to add or remove
a single flag.

``` literal-block

# Duplicate non-exported variables.
var dupe = duplicate(DUPLICATE_DEFAULT | DUPLICATE_INTERNAL_STATE)
```

------------------------------------------------------------------------

enum **InternalMode**: :ref:\`🔗\<enum_Node_InternalMode\>\`

:ref:\`InternalMode\<enum_Node_InternalMode\>\`
**INTERNAL_MODE_DISABLED** = `0`{.docutils .literal}

The node will not be internal.

:ref:\`InternalMode\<enum_Node_InternalMode\>\` **INTERNAL_MODE_FRONT**
= `1`{.docutils .literal}

The node will be placed at the beginning of the parent\'s children,
before any non-internal sibling.

:ref:\`InternalMode\<enum_Node_InternalMode\>\` **INTERNAL_MODE_BACK** =
`2`{.docutils .literal}

The node will be placed at the end of the parent\'s children, after any
non-internal sibling.

------------------------------------------------------------------------

enum **AutoTranslateMode**: :ref:\`🔗\<enum_Node_AutoTranslateMode\>\`

:ref:\`AutoTranslateMode\<enum_Node_AutoTranslateMode\>\`
**AUTO_TRANSLATE_MODE_INHERIT** = `0`{.docutils .literal}

Inherits
:ref:\`auto_translate_mode\<class_Node_property_auto_translate_mode\>\`
from the node\'s parent. This is the default for any newly created node.

:ref:\`AutoTranslateMode\<enum_Node_AutoTranslateMode\>\`
**AUTO_TRANSLATE_MODE_ALWAYS** = `1`{.docutils .literal}

Always automatically translate. This is the inverse of
:ref:\`AUTO_TRANSLATE_MODE_DISABLED\<class_Node_constant_AUTO_TRANSLATE_MODE_DISABLED\>\`,
and the default for the root node.

:ref:\`AutoTranslateMode\<enum_Node_AutoTranslateMode\>\`
**AUTO_TRANSLATE_MODE_DISABLED** = `2`{.docutils .literal}

Never automatically translate. This is the inverse of
:ref:\`AUTO_TRANSLATE_MODE_ALWAYS\<class_Node_constant_AUTO_TRANSLATE_MODE_ALWAYS\>\`.

String parsing for translation template generation will be skipped for
this node and children that are set to
:ref:\`AUTO_TRANSLATE_MODE_INHERIT\<class_Node_constant_AUTO_TRANSLATE_MODE_INHERIT\>\`.
:::

------------------------------------------------------------------------

::: {#constants .classref-descriptions-group .section}
## Constants

**NOTIFICATION_ENTER_TREE** = `10`{.docutils .literal}
:ref:\`🔗\<class_Node_constant_NOTIFICATION_ENTER_TREE\>\`

Notification received when the node enters a
:ref:\`SceneTree\<class_SceneTree\>\`. See
:ref:\`_enter_tree()\<class_Node_private_method__enter_tree\>\`.

This notification is received *before* the related
:ref:\`tree_entered\<class_Node_signal_tree_entered\>\` signal.

**NOTIFICATION_EXIT_TREE** = `11`{.docutils .literal}
:ref:\`🔗\<class_Node_constant_NOTIFICATION_EXIT_TREE\>\`

Notification received when the node is about to exit a
:ref:\`SceneTree\<class_SceneTree\>\`. See
:ref:\`_exit_tree()\<class_Node_private_method__exit_tree\>\`.

This notification is received *after* the related
:ref:\`tree_exiting\<class_Node_signal_tree_exiting\>\` signal.

This notification is sent in reversed order.

**NOTIFICATION_MOVED_IN_PARENT** = `12`{.docutils .literal}
:ref:\`🔗\<class_Node_constant_NOTIFICATION_MOVED_IN_PARENT\>\`

**Deprecated:** This notification is no longer sent by the engine. Use
:ref:\`NOTIFICATION_CHILD_ORDER_CHANGED\<class_Node_constant_NOTIFICATION_CHILD_ORDER_CHANGED\>\`
instead.

**NOTIFICATION_READY** = `13`{.docutils .literal}
:ref:\`🔗\<class_Node_constant_NOTIFICATION_READY\>\`

Notification received when the node is ready. See
:ref:\`_ready()\<class_Node_private_method__ready\>\`.

**NOTIFICATION_PAUSED** = `14`{.docutils .literal}
:ref:\`🔗\<class_Node_constant_NOTIFICATION_PAUSED\>\`

Notification received when the node is paused. See
:ref:\`process_mode\<class_Node_property_process_mode\>\`.

**NOTIFICATION_UNPAUSED** = `15`{.docutils .literal}
:ref:\`🔗\<class_Node_constant_NOTIFICATION_UNPAUSED\>\`

Notification received when the node is unpaused. See
:ref:\`process_mode\<class_Node_property_process_mode\>\`.

**NOTIFICATION_PHYSICS_PROCESS** = `16`{.docutils .literal}
:ref:\`🔗\<class_Node_constant_NOTIFICATION_PHYSICS_PROCESS\>\`

Notification received from the tree every physics frame when
:ref:\`is_physics_processing()\<class_Node_method_is_physics_processing\>\`
returns `true`{.docutils .literal}. See
:ref:\`_physics_process()\<class_Node_private_method__physics_process\>\`.

**NOTIFICATION_PROCESS** = `17`{.docutils .literal}
:ref:\`🔗\<class_Node_constant_NOTIFICATION_PROCESS\>\`

Notification received from the tree every rendered frame when
:ref:\`is_processing()\<class_Node_method_is_processing\>\` returns
`true`{.docutils .literal}. See
:ref:\`_process()\<class_Node_private_method__process\>\`.

**NOTIFICATION_PARENTED** = `18`{.docutils .literal}
:ref:\`🔗\<class_Node_constant_NOTIFICATION_PARENTED\>\`

Notification received when the node is set as a child of another node
(see :ref:\`add_child()\<class_Node_method_add_child\>\` and
:ref:\`add_sibling()\<class_Node_method_add_sibling\>\`).

**Note:** This does *not* mean that the node entered the
:ref:\`SceneTree\<class_SceneTree\>\`.

**NOTIFICATION_UNPARENTED** = `19`{.docutils .literal}
:ref:\`🔗\<class_Node_constant_NOTIFICATION_UNPARENTED\>\`

Notification received when the parent node calls
:ref:\`remove_child()\<class_Node_method_remove_child\>\` on this node.

**Note:** This does *not* mean that the node exited the
:ref:\`SceneTree\<class_SceneTree\>\`.

**NOTIFICATION_SCENE_INSTANTIATED** = `20`{.docutils .literal}
:ref:\`🔗\<class_Node_constant_NOTIFICATION_SCENE_INSTANTIATED\>\`

Notification received *only* by the newly instantiated scene root node,
when
:ref:\`PackedScene.instantiate()\<class_PackedScene_method_instantiate\>\`
is completed.

**NOTIFICATION_DRAG_BEGIN** = `21`{.docutils .literal}
:ref:\`🔗\<class_Node_constant_NOTIFICATION_DRAG_BEGIN\>\`

Notification received when a drag operation begins. All nodes receive
this notification, not only the dragged one.

Can be triggered either by dragging a :ref:\`Control\<class_Control\>\`
that provides drag data (see
:ref:\`Control._get_drag_data()\<class_Control_private_method__get_drag_data\>\`)
or using
:ref:\`Control.force_drag()\<class_Control_method_force_drag\>\`.

Use
:ref:\`Viewport.gui_get_drag_data()\<class_Viewport_method_gui_get_drag_data\>\`
to get the dragged data.

**NOTIFICATION_DRAG_END** = `22`{.docutils .literal}
:ref:\`🔗\<class_Node_constant_NOTIFICATION_DRAG_END\>\`

Notification received when a drag operation ends.

Use
:ref:\`Viewport.gui_is_drag_successful()\<class_Viewport_method_gui_is_drag_successful\>\`
to check if the drag succeeded.

**NOTIFICATION_PATH_RENAMED** = `23`{.docutils .literal}
:ref:\`🔗\<class_Node_constant_NOTIFICATION_PATH_RENAMED\>\`

Notification received when the node\'s
:ref:\`name\<class_Node_property_name\>\` or one of its ancestors\'
:ref:\`name\<class_Node_property_name\>\` is changed. This notification
is *not* received when the node is removed from the
:ref:\`SceneTree\<class_SceneTree\>\`.

**NOTIFICATION_CHILD_ORDER_CHANGED** = `24`{.docutils .literal}
:ref:\`🔗\<class_Node_constant_NOTIFICATION_CHILD_ORDER_CHANGED\>\`

Notification received when the list of children is changed. This happens
when child nodes are added, moved or removed.

**NOTIFICATION_INTERNAL_PROCESS** = `25`{.docutils .literal}
:ref:\`🔗\<class_Node_constant_NOTIFICATION_INTERNAL_PROCESS\>\`

Notification received from the tree every rendered frame when
:ref:\`is_processing_internal()\<class_Node_method_is_processing_internal\>\`
returns `true`{.docutils .literal}.

**NOTIFICATION_INTERNAL_PHYSICS_PROCESS** = `26`{.docutils .literal}
:ref:\`🔗\<class_Node_constant_NOTIFICATION_INTERNAL_PHYSICS_PROCESS\>\`

Notification received from the tree every physics frame when
:ref:\`is_physics_processing_internal()\<class_Node_method_is_physics_processing_internal\>\`
returns `true`{.docutils .literal}.

**NOTIFICATION_POST_ENTER_TREE** = `27`{.docutils .literal}
:ref:\`🔗\<class_Node_constant_NOTIFICATION_POST_ENTER_TREE\>\`

Notification received when the node enters the tree, just before
:ref:\`NOTIFICATION_READY\<class_Node_constant_NOTIFICATION_READY\>\`
may be received. Unlike the latter, it is sent every time the node
enters tree, not just once.

**NOTIFICATION_DISABLED** = `28`{.docutils .literal}
:ref:\`🔗\<class_Node_constant_NOTIFICATION_DISABLED\>\`

Notification received when the node is disabled. See
:ref:\`PROCESS_MODE_DISABLED\<class_Node_constant_PROCESS_MODE_DISABLED\>\`.

**NOTIFICATION_ENABLED** = `29`{.docutils .literal}
:ref:\`🔗\<class_Node_constant_NOTIFICATION_ENABLED\>\`

Notification received when the node is enabled again after being
disabled. See
:ref:\`PROCESS_MODE_DISABLED\<class_Node_constant_PROCESS_MODE_DISABLED\>\`.

**NOTIFICATION_RESET_PHYSICS_INTERPOLATION** = `2001`{.docutils
.literal}
:ref:\`🔗\<class_Node_constant_NOTIFICATION_RESET_PHYSICS_INTERPOLATION\>\`

Notification received when
:ref:\`reset_physics_interpolation()\<class_Node_method_reset_physics_interpolation\>\`
is called on the node or its ancestors.

**NOTIFICATION_EDITOR_PRE_SAVE** = `9001`{.docutils .literal}
:ref:\`🔗\<class_Node_constant_NOTIFICATION_EDITOR_PRE_SAVE\>\`

Notification received right before the scene with the node is saved in
the editor. This notification is only sent in the Godot editor and will
not occur in exported projects.

**NOTIFICATION_EDITOR_POST_SAVE** = `9002`{.docutils .literal}
:ref:\`🔗\<class_Node_constant_NOTIFICATION_EDITOR_POST_SAVE\>\`

Notification received right after the scene with the node is saved in
the editor. This notification is only sent in the Godot editor and will
not occur in exported projects.

**NOTIFICATION_WM_MOUSE_ENTER** = `1002`{.docutils .literal}
:ref:\`🔗\<class_Node_constant_NOTIFICATION_WM_MOUSE_ENTER\>\`

Notification received when the mouse enters the window.

Implemented for embedded windows and on desktop and web platforms.

**NOTIFICATION_WM_MOUSE_EXIT** = `1003`{.docutils .literal}
:ref:\`🔗\<class_Node_constant_NOTIFICATION_WM_MOUSE_EXIT\>\`

Notification received when the mouse leaves the window.

Implemented for embedded windows and on desktop and web platforms.

**NOTIFICATION_WM_WINDOW_FOCUS_IN** = `1004`{.docutils .literal}
:ref:\`🔗\<class_Node_constant_NOTIFICATION_WM_WINDOW_FOCUS_IN\>\`

Notification received from the OS when the node\'s
:ref:\`Window\<class_Window\>\` ancestor is focused. This may be a
change of focus between two windows of the same engine instance, or from
the OS desktop or a third-party application to a window of the game (in
which case
:ref:\`NOTIFICATION_APPLICATION_FOCUS_IN\<class_Node_constant_NOTIFICATION_APPLICATION_FOCUS_IN\>\`
is also received).

A :ref:\`Window\<class_Window\>\` node receives this notification when
it is focused.

**NOTIFICATION_WM_WINDOW_FOCUS_OUT** = `1005`{.docutils .literal}
:ref:\`🔗\<class_Node_constant_NOTIFICATION_WM_WINDOW_FOCUS_OUT\>\`

Notification received from the OS when the node\'s
:ref:\`Window\<class_Window\>\` ancestor is defocused. This may be a
change of focus between two windows of the same engine instance, or from
a window of the game to the OS desktop or a third-party application (in
which case
:ref:\`NOTIFICATION_APPLICATION_FOCUS_OUT\<class_Node_constant_NOTIFICATION_APPLICATION_FOCUS_OUT\>\`
is also received).

A :ref:\`Window\<class_Window\>\` node receives this notification when
it is defocused.

**NOTIFICATION_WM_CLOSE_REQUEST** = `1006`{.docutils .literal}
:ref:\`🔗\<class_Node_constant_NOTIFICATION_WM_CLOSE_REQUEST\>\`

Notification received from the OS when a close request is sent (e.g.
closing the window with a \"Close\" button or :kbd:\`Alt + F4\`).

Implemented on desktop platforms.

**NOTIFICATION_WM_GO_BACK_REQUEST** = `1007`{.docutils .literal}
:ref:\`🔗\<class_Node_constant_NOTIFICATION_WM_GO_BACK_REQUEST\>\`

Notification received from the OS when a go back request is sent (e.g.
pressing the \"Back\" button on Android).

Implemented only on Android.

**NOTIFICATION_WM_SIZE_CHANGED** = `1008`{.docutils .literal}
:ref:\`🔗\<class_Node_constant_NOTIFICATION_WM_SIZE_CHANGED\>\`

Notification received when the window is resized.

**Note:** Only the resized :ref:\`Window\<class_Window\>\` node receives
this notification, and it\'s not propagated to the child nodes.

**NOTIFICATION_WM_DPI_CHANGE** = `1009`{.docutils .literal}
:ref:\`🔗\<class_Node_constant_NOTIFICATION_WM_DPI_CHANGE\>\`

Notification received from the OS when the screen\'s dots per inch (DPI)
scale is changed. Only implemented on macOS.

**NOTIFICATION_VP_MOUSE_ENTER** = `1010`{.docutils .literal}
:ref:\`🔗\<class_Node_constant_NOTIFICATION_VP_MOUSE_ENTER\>\`

Notification received when the mouse cursor enters the
:ref:\`Viewport\<class_Viewport\>\`\'s visible area, that is not
occluded behind other :ref:\`Control\<class_Control\>\`s or
:ref:\`Window\<class_Window\>\`s, provided its
:ref:\`Viewport.gui_disable_input\<class_Viewport_property_gui_disable_input\>\`
is `false`{.docutils .literal} and regardless if it\'s currently focused
or not.

**NOTIFICATION_VP_MOUSE_EXIT** = `1011`{.docutils .literal}
:ref:\`🔗\<class_Node_constant_NOTIFICATION_VP_MOUSE_EXIT\>\`

Notification received when the mouse cursor leaves the
:ref:\`Viewport\<class_Viewport\>\`\'s visible area, that is not
occluded behind other :ref:\`Control\<class_Control\>\`s or
:ref:\`Window\<class_Window\>\`s, provided its
:ref:\`Viewport.gui_disable_input\<class_Viewport_property_gui_disable_input\>\`
is `false`{.docutils .literal} and regardless if it\'s currently focused
or not.

**NOTIFICATION_WM_POSITION_CHANGED** = `1012`{.docutils .literal}
:ref:\`🔗\<class_Node_constant_NOTIFICATION_WM_POSITION_CHANGED\>\`

Notification received when the window is moved.

**NOTIFICATION_OS_MEMORY_WARNING** = `2009`{.docutils .literal}
:ref:\`🔗\<class_Node_constant_NOTIFICATION_OS_MEMORY_WARNING\>\`

Notification received from the OS when the application is exceeding its
allocated memory.

Implemented only on iOS.

**NOTIFICATION_TRANSLATION_CHANGED** = `2010`{.docutils .literal}
:ref:\`🔗\<class_Node_constant_NOTIFICATION_TRANSLATION_CHANGED\>\`

Notification received when translations may have changed. Can be
triggered by the user changing the locale, changing
:ref:\`auto_translate_mode\<class_Node_property_auto_translate_mode\>\`
or when the node enters the scene tree. Can be used to respond to
language changes, for example to change the UI strings on the fly.
Useful when working with the built-in translation support, like
:ref:\`Object.tr()\<class_Object_method_tr\>\`.

**Note:** This notification is received alongside
:ref:\`NOTIFICATION_ENTER_TREE\<class_Node_constant_NOTIFICATION_ENTER_TREE\>\`,
so if you are instantiating a scene, the child nodes will not be
initialized yet. You can use it to setup translations for this node,
child nodes created from script, or if you want to access child nodes
added in the editor, make sure the node is ready using
:ref:\`is_node_ready()\<class_Node_method_is_node_ready\>\`.

``` literal-block

func _notification(what):
    if what == NOTIFICATION_TRANSLATION_CHANGED:
        if not is_node_ready():
            await ready # Wait until ready signal.
        $Label.text = atr("%d Bananas") % banana_counter
```

**NOTIFICATION_WM_ABOUT** = `2011`{.docutils .literal}
:ref:\`🔗\<class_Node_constant_NOTIFICATION_WM_ABOUT\>\`

Notification received from the OS when a request for \"About\"
information is sent.

Implemented only on macOS.

**NOTIFICATION_CRASH** = `2012`{.docutils .literal}
:ref:\`🔗\<class_Node_constant_NOTIFICATION_CRASH\>\`

Notification received from Godot\'s crash handler when the engine is
about to crash.

Implemented on desktop platforms, if the crash handler is enabled.

**NOTIFICATION_OS_IME_UPDATE** = `2013`{.docutils .literal}
:ref:\`🔗\<class_Node_constant_NOTIFICATION_OS_IME_UPDATE\>\`

Notification received from the OS when an update of the Input Method
Engine occurs (e.g. change of IME cursor position or composition
string).

Implemented on desktop and web platforms.

**NOTIFICATION_APPLICATION_RESUMED** = `2014`{.docutils .literal}
:ref:\`🔗\<class_Node_constant_NOTIFICATION_APPLICATION_RESUMED\>\`

Notification received from the OS when the application is resumed.

Specific to the Android and iOS platforms.

**NOTIFICATION_APPLICATION_PAUSED** = `2015`{.docutils .literal}
:ref:\`🔗\<class_Node_constant_NOTIFICATION_APPLICATION_PAUSED\>\`

Notification received from the OS when the application is paused.

Specific to the Android and iOS platforms.

**Note:** On iOS, you only have approximately 5 seconds to finish a task
started by this signal. If you go over this allotment, iOS will kill the
app instead of pausing it.

**NOTIFICATION_APPLICATION_FOCUS_IN** = `2016`{.docutils .literal}
:ref:\`🔗\<class_Node_constant_NOTIFICATION_APPLICATION_FOCUS_IN\>\`

Notification received from the OS when the application is focused, i.e.
when changing the focus from the OS desktop or a thirdparty application
to any open window of the Godot instance.

Implemented on desktop and mobile platforms.

**NOTIFICATION_APPLICATION_FOCUS_OUT** = `2017`{.docutils .literal}
:ref:\`🔗\<class_Node_constant_NOTIFICATION_APPLICATION_FOCUS_OUT\>\`

Notification received from the OS when the application is defocused,
i.e. when changing the focus from any open window of the Godot instance
to the OS desktop or a thirdparty application.

Implemented on desktop and mobile platforms.

**NOTIFICATION_TEXT_SERVER_CHANGED** = `2018`{.docutils .literal}
:ref:\`🔗\<class_Node_constant_NOTIFICATION_TEXT_SERVER_CHANGED\>\`

Notification received when the :ref:\`TextServer\<class_TextServer\>\`
is changed.

**NOTIFICATION_ACCESSIBILITY_UPDATE** = `3000`{.docutils .literal}
:ref:\`🔗\<class_Node_constant_NOTIFICATION_ACCESSIBILITY_UPDATE\>\`

Notification received when an accessibility information update is
required.

**NOTIFICATION_ACCESSIBILITY_INVALIDATE** = `3001`{.docutils .literal}
:ref:\`🔗\<class_Node_constant_NOTIFICATION_ACCESSIBILITY_INVALIDATE\>\`

Notification received when accessibility elements are invalidated. All
node accessibility elements are automatically deleted after receiving
this message, therefore all existing references to such elements should
be discarded.
:::

------------------------------------------------------------------------

::: {#property-descriptions .classref-descriptions-group .section}
## Property Descriptions

:ref:\`AutoTranslateMode\<enum_Node_AutoTranslateMode\>\`
**auto_translate_mode** = `0`{.docutils .literal}
:ref:\`🔗\<class_Node_property_auto_translate_mode\>\`

- \|void\| **set_auto_translate_mode**(value:
  :ref:\`AutoTranslateMode\<enum_Node_AutoTranslateMode\>\`)
- :ref:\`AutoTranslateMode\<enum_Node_AutoTranslateMode\>\`
  **get_auto_translate_mode**()

Defines if any text should automatically change to its translated
version depending on the current locale (for nodes such as
:ref:\`Label\<class_Label\>\`,
:ref:\`RichTextLabel\<class_RichTextLabel\>\`,
:ref:\`Window\<class_Window\>\`, etc.). Also decides if the node\'s
strings should be parsed for translation template generation.

**Note:** For the root node, auto translate mode can also be set via
:ref:\`ProjectSettings.internationalization/rendering/root_node_auto_translate\<class_ProjectSettings_property_internationalization/rendering/root_node_auto_translate\>\`.

------------------------------------------------------------------------

:ref:\`String\<class_String\>\` **editor_description** = `""`{.docutils
.literal} :ref:\`🔗\<class_Node_property_editor_description\>\`

- \|void\| **set_editor_description**(value:
  :ref:\`String\<class_String\>\`)
- :ref:\`String\<class_String\>\` **get_editor_description**()

An optional description to the node. It will be displayed as a tooltip
when hovering over the node in the editor\'s Scene dock.

------------------------------------------------------------------------

:ref:\`MultiplayerAPI\<class_MultiplayerAPI\>\` **multiplayer**
:ref:\`🔗\<class_Node_property_multiplayer\>\`

- :ref:\`MultiplayerAPI\<class_MultiplayerAPI\>\` **get_multiplayer**()

The :ref:\`MultiplayerAPI\<class_MultiplayerAPI\>\` instance associated
with this node. See
:ref:\`SceneTree.get_multiplayer()\<class_SceneTree_method_get_multiplayer\>\`.

**Note:** Renaming the node, or moving it in the tree, will not move the
:ref:\`MultiplayerAPI\<class_MultiplayerAPI\>\` to the new path, you
will have to update this manually.

------------------------------------------------------------------------

:ref:\`StringName\<class_StringName\>\` **name**
:ref:\`🔗\<class_Node_property_name\>\`

- \|void\| **set_name**(value: :ref:\`StringName\<class_StringName\>\`)
- :ref:\`StringName\<class_StringName\>\` **get_name**()

The name of the node. This name must be unique among the siblings (other
child nodes from the same parent). When set to an existing sibling\'s
name, the node is automatically renamed.

**Note:** When changing the name, the following characters will be
replaced with an underscore: (`.`{.docutils .literal} `:`{.docutils
.literal} `@`{.docutils .literal} `/`{.docutils .literal} `"`{.docutils
.literal} `%`{.docutils .literal}). In particular, the `@`{.docutils
.literal} character is reserved for auto-generated names. See also
:ref:\`String.validate_node_name()\<class_String_method_validate_node_name\>\`.

------------------------------------------------------------------------

:ref:\`Node\<class_Node\>\` **owner**
:ref:\`🔗\<class_Node_property_owner\>\`

- \|void\| **set_owner**(value: :ref:\`Node\<class_Node\>\`)
- :ref:\`Node\<class_Node\>\` **get_owner**()

The owner of this node. The owner must be an ancestor of this node. When
packing the owner node in a :ref:\`PackedScene\<class_PackedScene\>\`,
all the nodes it owns are also saved with it. See also
:ref:\`unique_name_in_owner\<class_Node_property_unique_name_in_owner\>\`.

**Note:** In the editor, nodes not owned by the scene root are usually
not displayed in the Scene dock, and will **not** be saved. To prevent
this, remember to set the owner after calling
:ref:\`add_child()\<class_Node_method_add_child\>\`.

**Note:** The owner needs to be the current scene root. See [Instancing
scenes](../tutorials/plugins/running_code_in_the_editor.html#instancing-scenes){.reference
.external} in the documentation for more information.

------------------------------------------------------------------------

:ref:\`PhysicsInterpolationMode\<enum_Node_PhysicsInterpolationMode\>\`
**physics_interpolation_mode** = `0`{.docutils .literal}
:ref:\`🔗\<class_Node_property_physics_interpolation_mode\>\`

- \|void\| **set_physics_interpolation_mode**(value:
  :ref:\`PhysicsInterpolationMode\<enum_Node_PhysicsInterpolationMode\>\`)
- :ref:\`PhysicsInterpolationMode\<enum_Node_PhysicsInterpolationMode\>\`
  **get_physics_interpolation_mode**()

The physics interpolation mode to use for this node. Only effective if
:ref:\`ProjectSettings.physics/common/physics_interpolation\<class_ProjectSettings_property_physics/common/physics_interpolation\>\`
or
:ref:\`SceneTree.physics_interpolation\<class_SceneTree_property_physics_interpolation\>\`
is `true`{.docutils .literal}.

By default, nodes inherit the physics interpolation mode from their
parent. This property can enable or disable physics interpolation
individually for each node, regardless of their parents\' physics
interpolation mode.

**Note:** Some node types like
:ref:\`VehicleWheel3D\<class_VehicleWheel3D\>\` have physics
interpolation disabled by default, as they rely on their own custom
solution.

**Note:** When teleporting a node to a distant position, it\'s
recommended to temporarily disable interpolation with
:ref:\`reset_physics_interpolation()\<class_Node_method_reset_physics_interpolation\>\`
*after* moving the node. This avoids creating a visual streak between
the old and new positions.

------------------------------------------------------------------------

:ref:\`ProcessMode\<enum_Node_ProcessMode\>\` **process_mode** =
`0`{.docutils .literal} :ref:\`🔗\<class_Node_property_process_mode\>\`

- \|void\| **set_process_mode**(value:
  :ref:\`ProcessMode\<enum_Node_ProcessMode\>\`)
- :ref:\`ProcessMode\<enum_Node_ProcessMode\>\` **get_process_mode**()

The node\'s processing behavior. To check if the node can process in its
current mode, use
:ref:\`can_process()\<class_Node_method_can_process\>\`.

------------------------------------------------------------------------

:ref:\`int\<class_int\>\` **process_physics_priority** = `0`{.docutils
.literal} :ref:\`🔗\<class_Node_property_process_physics_priority\>\`

- \|void\| **set_physics_process_priority**(value:
  :ref:\`int\<class_int\>\`)
- :ref:\`int\<class_int\>\` **get_physics_process_priority**()

Similar to
:ref:\`process_priority\<class_Node_property_process_priority\>\` but
for
:ref:\`NOTIFICATION_PHYSICS_PROCESS\<class_Node_constant_NOTIFICATION_PHYSICS_PROCESS\>\`,
:ref:\`_physics_process()\<class_Node_private_method__physics_process\>\`,
or
:ref:\`NOTIFICATION_INTERNAL_PHYSICS_PROCESS\<class_Node_constant_NOTIFICATION_INTERNAL_PHYSICS_PROCESS\>\`.

------------------------------------------------------------------------

:ref:\`int\<class_int\>\` **process_priority** = `0`{.docutils .literal}
:ref:\`🔗\<class_Node_property_process_priority\>\`

- \|void\| **set_process_priority**(value: :ref:\`int\<class_int\>\`)
- :ref:\`int\<class_int\>\` **get_process_priority**()

The node\'s execution order of the process callbacks
(:ref:\`_process()\<class_Node_private_method__process\>\`,
:ref:\`NOTIFICATION_PROCESS\<class_Node_constant_NOTIFICATION_PROCESS\>\`,
and
:ref:\`NOTIFICATION_INTERNAL_PROCESS\<class_Node_constant_NOTIFICATION_INTERNAL_PROCESS\>\`).
Nodes whose priority value is *lower* call their process callbacks
first, regardless of tree order.

------------------------------------------------------------------------

:ref:\`ProcessThreadGroup\<enum_Node_ProcessThreadGroup\>\`
**process_thread_group** = `0`{.docutils .literal}
:ref:\`🔗\<class_Node_property_process_thread_group\>\`

- \|void\| **set_process_thread_group**(value:
  :ref:\`ProcessThreadGroup\<enum_Node_ProcessThreadGroup\>\`)
- :ref:\`ProcessThreadGroup\<enum_Node_ProcessThreadGroup\>\`
  **get_process_thread_group**()

Set the process thread group for this node (basically, whether it
receives
:ref:\`NOTIFICATION_PROCESS\<class_Node_constant_NOTIFICATION_PROCESS\>\`,
:ref:\`NOTIFICATION_PHYSICS_PROCESS\<class_Node_constant_NOTIFICATION_PHYSICS_PROCESS\>\`,
:ref:\`_process()\<class_Node_private_method__process\>\` or
:ref:\`_physics_process()\<class_Node_private_method__physics_process\>\`
(and the internal versions) on the main thread or in a sub-thread.

By default, the thread group is
:ref:\`PROCESS_THREAD_GROUP_INHERIT\<class_Node_constant_PROCESS_THREAD_GROUP_INHERIT\>\`,
which means that this node belongs to the same thread group as the
parent node. The thread groups means that nodes in a specific thread
group will process together, separate to other thread groups (depending
on
:ref:\`process_thread_group_order\<class_Node_property_process_thread_group_order\>\`).
If the value is set is
:ref:\`PROCESS_THREAD_GROUP_SUB_THREAD\<class_Node_constant_PROCESS_THREAD_GROUP_SUB_THREAD\>\`,
this thread group will occur on a sub thread (not the main thread),
otherwise if set to
:ref:\`PROCESS_THREAD_GROUP_MAIN_THREAD\<class_Node_constant_PROCESS_THREAD_GROUP_MAIN_THREAD\>\`
it will process on the main thread. If there is not a parent or
grandparent node set to something other than inherit, the node will
belong to the *default thread group*. This default group will process on
the main thread and its group order is 0.

During processing in a sub-thread, accessing most functions in nodes
outside the thread group is forbidden (and it will result in an error in
debug mode). Use
:ref:\`Object.call_deferred()\<class_Object_method_call_deferred\>\`,
:ref:\`call_thread_safe()\<class_Node_method_call_thread_safe\>\`,
:ref:\`call_deferred_thread_group()\<class_Node_method_call_deferred_thread_group\>\`
and the likes in order to communicate from the thread groups to the main
thread (or to other thread groups).

To better understand process thread groups, the idea is that any node
set to any other value than
:ref:\`PROCESS_THREAD_GROUP_INHERIT\<class_Node_constant_PROCESS_THREAD_GROUP_INHERIT\>\`
will include any child (and grandchild) nodes set to inherit into its
process thread group. This means that the processing of all the nodes in
the group will happen together, at the same time as the node including
them.

------------------------------------------------------------------------

:ref:\`int\<class_int\>\` **process_thread_group_order**
:ref:\`🔗\<class_Node_property_process_thread_group_order\>\`

- \|void\| **set_process_thread_group_order**(value:
  :ref:\`int\<class_int\>\`)
- :ref:\`int\<class_int\>\` **get_process_thread_group_order**()

Change the process thread group order. Groups with a lesser order will
process before groups with a greater order. This is useful when a large
amount of nodes process in sub thread and, afterwards, another group
wants to collect their result in the main thread, as an example.

------------------------------------------------------------------------

\|bitfield\|\[:ref:\`ProcessThreadMessages\<enum_Node_ProcessThreadMessages\>\`\]
**process_thread_messages**
:ref:\`🔗\<class_Node_property_process_thread_messages\>\`

- \|void\| **set_process_thread_messages**(value:
  \|bitfield\|\[:ref:\`ProcessThreadMessages\<enum_Node_ProcessThreadMessages\>\`\])
- \|bitfield\|\[:ref:\`ProcessThreadMessages\<enum_Node_ProcessThreadMessages\>\`\]
  **get_process_thread_messages**()

Set whether the current thread group will process messages (calls to
:ref:\`call_deferred_thread_group()\<class_Node_method_call_deferred_thread_group\>\`
on threads), and whether it wants to receive them during regular process
or physics process callbacks.

------------------------------------------------------------------------

:ref:\`String\<class_String\>\` **scene_file_path**
:ref:\`🔗\<class_Node_property_scene_file_path\>\`

- \|void\| **set_scene_file_path**(value:
  :ref:\`String\<class_String\>\`)
- :ref:\`String\<class_String\>\` **get_scene_file_path**()

The original scene\'s file path, if the node has been instantiated from
a :ref:\`PackedScene\<class_PackedScene\>\` file. Only scene root nodes
contains this.

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **unique_name_in_owner** = `false`{.docutils
.literal} :ref:\`🔗\<class_Node_property_unique_name_in_owner\>\`

- \|void\| **set_unique_name_in_owner**(value:
  :ref:\`bool\<class_bool\>\`)
- :ref:\`bool\<class_bool\>\` **is_unique_name_in_owner**()

If `true`{.docutils .literal}, the node can be accessed from any node
sharing the same :ref:\`owner\<class_Node_property_owner\>\` or from the
:ref:\`owner\<class_Node_property_owner\>\` itself, with special
`%Name`{.docutils .literal} syntax in
:ref:\`get_node()\<class_Node_method_get_node\>\`.

**Note:** If another node with the same
:ref:\`owner\<class_Node_property_owner\>\` shares the same
:ref:\`name\<class_Node_property_name\>\` as this node, the other node
will no longer be accessible as unique.
:::

------------------------------------------------------------------------

::: {#method-descriptions .classref-descriptions-group .section}
## Method Descriptions

\|void\| **_enter_tree**() \|virtual\|
:ref:\`🔗\<class_Node_private_method__enter_tree\>\`

Called when the node enters the :ref:\`SceneTree\<class_SceneTree\>\`
(e.g. upon instantiating, scene changing, or after calling
:ref:\`add_child()\<class_Node_method_add_child\>\` in a script). If the
node has children, its
:ref:\`_enter_tree()\<class_Node_private_method__enter_tree\>\`
callback will be called first, and then that of the children.

Corresponds to the
:ref:\`NOTIFICATION_ENTER_TREE\<class_Node_constant_NOTIFICATION_ENTER_TREE\>\`
notification in
:ref:\`Object._notification()\<class_Object_private_method__notification\>\`.

------------------------------------------------------------------------

\|void\| **_exit_tree**() \|virtual\|
:ref:\`🔗\<class_Node_private_method__exit_tree\>\`

Called when the node is about to leave the
:ref:\`SceneTree\<class_SceneTree\>\` (e.g. upon freeing, scene
changing, or after calling
:ref:\`remove_child()\<class_Node_method_remove_child\>\` in a script).
If the node has children, its
:ref:\`_exit_tree()\<class_Node_private_method__exit_tree\>\`
callback will be called last, after all its children have left the tree.

Corresponds to the
:ref:\`NOTIFICATION_EXIT_TREE\<class_Node_constant_NOTIFICATION_EXIT_TREE\>\`
notification in
:ref:\`Object._notification()\<class_Object_private_method__notification\>\`
and signal :ref:\`tree_exiting\<class_Node_signal_tree_exiting\>\`. To
get notified when the node has already left the active tree, connect to
the :ref:\`tree_exited\<class_Node_signal_tree_exited\>\`.

------------------------------------------------------------------------

:ref:\`PackedStringArray\<class_PackedStringArray\>\`
**_get_accessibility_configuration_warnings**() \|virtual\| \|const\|
:ref:\`🔗\<class_Node_private_method__get_accessibility_configuration_warnings\>\`

The elements in the array returned from this method are displayed as
warnings in the Scene dock if the script that overrides it is a
`tool`{.docutils .literal} script, and accessibility warnings are
enabled in the editor settings.

Returning an empty array produces no warnings.

------------------------------------------------------------------------

:ref:\`PackedStringArray\<class_PackedStringArray\>\`
**_get_configuration_warnings**() \|virtual\| \|const\|
:ref:\`🔗\<class_Node_private_method__get_configuration_warnings\>\`

The elements in the array returned from this method are displayed as
warnings in the Scene dock if the script that overrides it is a
`tool`{.docutils .literal} script.

Returning an empty array produces no warnings.

Call
:ref:\`update_configuration_warnings()\<class_Node_method_update_configuration_warnings\>\`
when the warnings need to be updated for this node.

``` literal-block

@export var energy = 0:
    set(value):
        energy = value
        update_configuration_warnings()

func _get_configuration_warnings():
    if energy < 0:
        return ["Energy must be 0 or greater."]
    else:
        return []
```

------------------------------------------------------------------------

:ref:\`RID\<class_RID\>\` **_get_focused_accessibility_element**()
\|virtual\| \|const\|
:ref:\`🔗\<class_Node_private_method__get_focused_accessibility_element\>\`

Called during accessibility information updates to determine the
currently focused sub-element, should return a sub-element RID or the
value returned by
:ref:\`get_accessibility_element()\<class_Node_method_get_accessibility_element\>\`.

------------------------------------------------------------------------

\|void\| **_input**(event: :ref:\`InputEvent\<class_InputEvent\>\`)
\|virtual\| :ref:\`🔗\<class_Node_private_method__input\>\`

Called when there is an input event. The input event propagates up
through the node tree until a node consumes it.

It is only called if input processing is enabled, which is done
automatically if this method is overridden, and can be toggled with
:ref:\`set_process_input()\<class_Node_method_set_process_input\>\`.

To consume the input event and stop it propagating further to other
nodes,
:ref:\`Viewport.set_input_as_handled()\<class_Viewport_method_set_input_as_handled\>\`
can be called.

For gameplay input,
:ref:\`_unhandled_input()\<class_Node_private_method__unhandled_input\>\`
and
:ref:\`_unhandled_key_input()\<class_Node_private_method__unhandled_key_input\>\`
are usually a better fit as they allow the GUI to intercept the events
first.

**Note:** This method is only called if the node is present in the scene
tree (i.e. if it\'s not an orphan).

------------------------------------------------------------------------

\|void\| **_physics_process**(delta: :ref:\`float\<class_float\>\`)
\|virtual\| :ref:\`🔗\<class_Node_private_method__physics_process\>\`

Called once on each physics tick, and allows Nodes to synchronize their
logic with physics ticks. `delta`{.docutils .literal} is the logical
time between physics ticks in seconds and is equal to
:ref:\`Engine.time_scale\<class_Engine_property_time_scale\>\` /
:ref:\`Engine.physics_ticks_per_second\<class_Engine_property_physics_ticks_per_second\>\`.

It is only called if physics processing is enabled for this Node, which
is done automatically if this method is overridden, and can be toggled
with
:ref:\`set_physics_process()\<class_Node_method_set_physics_process\>\`.

Processing happens in order of
:ref:\`process_physics_priority\<class_Node_property_process_physics_priority\>\`,
lower priority values are called first. Nodes with the same priority are
processed in tree order, or top to bottom as seen in the editor (also
known as pre-order traversal).

Corresponds to the
:ref:\`NOTIFICATION_PHYSICS_PROCESS\<class_Node_constant_NOTIFICATION_PHYSICS_PROCESS\>\`
notification in
:ref:\`Object._notification()\<class_Object_private_method__notification\>\`.

**Note:** This method is only called if the node is present in the scene
tree (i.e. if it\'s not an orphan).

**Note:** Accumulated `delta`{.docutils .literal} may diverge from real
world seconds.

------------------------------------------------------------------------

\|void\| **_process**(delta: :ref:\`float\<class_float\>\`) \|virtual\|
:ref:\`🔗\<class_Node_private_method__process\>\`

Called on each idle frame, prior to rendering, and after physics ticks
have been processed. `delta`{.docutils .literal} is the time between
frames in seconds.

It is only called if processing is enabled for this Node, which is done
automatically if this method is overridden, and can be toggled with
:ref:\`set_process()\<class_Node_method_set_process\>\`.

Processing happens in order of
:ref:\`process_priority\<class_Node_property_process_priority\>\`, lower
priority values are called first. Nodes with the same priority are
processed in tree order, or top to bottom as seen in the editor (also
known as pre-order traversal).

Corresponds to the
:ref:\`NOTIFICATION_PROCESS\<class_Node_constant_NOTIFICATION_PROCESS\>\`
notification in
:ref:\`Object._notification()\<class_Object_private_method__notification\>\`.

**Note:** This method is only called if the node is present in the scene
tree (i.e. if it\'s not an orphan).

**Note:** When the engine is struggling and the frame rate is lowered,
`delta`{.docutils .literal} will increase. When `delta`{.docutils
.literal} is increased, it\'s capped at a maximum of
:ref:\`Engine.time_scale\<class_Engine_property_time_scale\>\` \*
:ref:\`Engine.max_physics_steps_per_frame\<class_Engine_property_max_physics_steps_per_frame\>\`
/
:ref:\`Engine.physics_ticks_per_second\<class_Engine_property_physics_ticks_per_second\>\`.
As a result, accumulated `delta`{.docutils .literal} may not represent
real world time.

**Note:** When [`--fixed-fps`{.docutils .literal}](.pre) is enabled or
the engine is running in Movie Maker mode (see
:ref:\`MovieWriter\<class_MovieWriter\>\`), process `delta`{.docutils
.literal} will always be the same for every frame, regardless of how
much time the frame took to render.

**Note:** Frame delta may be post-processed by
:ref:\`OS.delta_smoothing\<class_OS_property_delta_smoothing\>\` if this
is enabled for the project.

------------------------------------------------------------------------

\|void\| **_ready**() \|virtual\|
:ref:\`🔗\<class_Node_private_method__ready\>\`

Called when the node is \"ready\", i.e. when both the node and its
children have entered the scene tree. If the node has children, their
:ref:\`_ready()\<class_Node_private_method__ready\>\` callbacks get
triggered first, and the parent node will receive the ready notification
afterwards.

Corresponds to the
:ref:\`NOTIFICATION_READY\<class_Node_constant_NOTIFICATION_READY\>\`
notification in
:ref:\`Object._notification()\<class_Object_private_method__notification\>\`.
See also the `@onready`{.docutils .literal} annotation for variables.

Usually used for initialization. For even earlier initialization,
:ref:\`Object._init()\<class_Object_private_method__init\>\` may be
used. See also
:ref:\`_enter_tree()\<class_Node_private_method__enter_tree\>\`.

**Note:** This method may be called only once for each node. After
removing a node from the scene tree and adding it again,
:ref:\`_ready()\<class_Node_private_method__ready\>\` will **not** be
called a second time. This can be bypassed by requesting another call
with :ref:\`request_ready()\<class_Node_method_request_ready\>\`, which
may be called anywhere before adding the node again.

------------------------------------------------------------------------

\|void\| **_shortcut_input**(event:
:ref:\`InputEvent\<class_InputEvent\>\`) \|virtual\|
:ref:\`🔗\<class_Node_private_method__shortcut_input\>\`

Called when an :ref:\`InputEventKey\<class_InputEventKey\>\`,
:ref:\`InputEventShortcut\<class_InputEventShortcut\>\`, or
:ref:\`InputEventJoypadButton\<class_InputEventJoypadButton\>\` hasn\'t
been consumed by
:ref:\`_input()\<class_Node_private_method__input\>\` or any GUI
:ref:\`Control\<class_Control\>\` item. It is called before
:ref:\`_unhandled_key_input()\<class_Node_private_method__unhandled_key_input\>\`
and
:ref:\`_unhandled_input()\<class_Node_private_method__unhandled_input\>\`.
The input event propagates up through the node tree until a node
consumes it.

It is only called if shortcut processing is enabled, which is done
automatically if this method is overridden, and can be toggled with
:ref:\`set_process_shortcut_input()\<class_Node_method_set_process_shortcut_input\>\`.

To consume the input event and stop it propagating further to other
nodes,
:ref:\`Viewport.set_input_as_handled()\<class_Viewport_method_set_input_as_handled\>\`
can be called.

This method can be used to handle shortcuts. For generic GUI events, use
:ref:\`_input()\<class_Node_private_method__input\>\` instead.
Gameplay events should usually be handled with either
:ref:\`_unhandled_input()\<class_Node_private_method__unhandled_input\>\`
or
:ref:\`_unhandled_key_input()\<class_Node_private_method__unhandled_key_input\>\`.

**Note:** This method is only called if the node is present in the scene
tree (i.e. if it\'s not orphan).

------------------------------------------------------------------------

\|void\| **_unhandled_input**(event:
:ref:\`InputEvent\<class_InputEvent\>\`) \|virtual\|
:ref:\`🔗\<class_Node_private_method__unhandled_input\>\`

Called when an :ref:\`InputEvent\<class_InputEvent\>\` hasn\'t been
consumed by :ref:\`_input()\<class_Node_private_method__input\>\` or
any GUI :ref:\`Control\<class_Control\>\` item. It is called after
:ref:\`_shortcut_input()\<class_Node_private_method__shortcut_input\>\`
and after
:ref:\`_unhandled_key_input()\<class_Node_private_method__unhandled_key_input\>\`.
The input event propagates up through the node tree until a node
consumes it.

It is only called if unhandled input processing is enabled, which is
done automatically if this method is overridden, and can be toggled with
:ref:\`set_process_unhandled_input()\<class_Node_method_set_process_unhandled_input\>\`.

To consume the input event and stop it propagating further to other
nodes,
:ref:\`Viewport.set_input_as_handled()\<class_Viewport_method_set_input_as_handled\>\`
can be called.

For gameplay input, this method is usually a better fit than
:ref:\`_input()\<class_Node_private_method__input\>\`, as GUI events
need a higher priority. For keyboard shortcuts, consider using
:ref:\`_shortcut_input()\<class_Node_private_method__shortcut_input\>\`
instead, as it is called before this method. Finally, to handle keyboard
events, consider using
:ref:\`_unhandled_key_input()\<class_Node_private_method__unhandled_key_input\>\`
for performance reasons.

**Note:** This method is only called if the node is present in the scene
tree (i.e. if it\'s not an orphan).

------------------------------------------------------------------------

\|void\| **_unhandled_key_input**(event:
:ref:\`InputEvent\<class_InputEvent\>\`) \|virtual\|
:ref:\`🔗\<class_Node_private_method__unhandled_key_input\>\`

Called when an :ref:\`InputEventKey\<class_InputEventKey\>\` hasn\'t
been consumed by
:ref:\`_input()\<class_Node_private_method__input\>\` or any GUI
:ref:\`Control\<class_Control\>\` item. It is called after
:ref:\`_shortcut_input()\<class_Node_private_method__shortcut_input\>\`
but before
:ref:\`_unhandled_input()\<class_Node_private_method__unhandled_input\>\`.
The input event propagates up through the node tree until a node
consumes it.

It is only called if unhandled key input processing is enabled, which is
done automatically if this method is overridden, and can be toggled with
:ref:\`set_process_unhandled_key_input()\<class_Node_method_set_process_unhandled_key_input\>\`.

To consume the input event and stop it propagating further to other
nodes,
:ref:\`Viewport.set_input_as_handled()\<class_Viewport_method_set_input_as_handled\>\`
can be called.

This method can be used to handle Unicode character input with
:kbd:\`Alt\`, :kbd:\`Alt + Ctrl\`, and :kbd:\`Alt + Shift\` modifiers,
after shortcuts were handled.

For gameplay input, this and
:ref:\`_unhandled_input()\<class_Node_private_method__unhandled_input\>\`
are usually a better fit than
:ref:\`_input()\<class_Node_private_method__input\>\`, as GUI events
should be handled first. This method also performs better than
:ref:\`_unhandled_input()\<class_Node_private_method__unhandled_input\>\`,
since unrelated events such as
:ref:\`InputEventMouseMotion\<class_InputEventMouseMotion\>\` are
automatically filtered. For shortcuts, consider using
:ref:\`_shortcut_input()\<class_Node_private_method__shortcut_input\>\`
instead.

**Note:** This method is only called if the node is present in the scene
tree (i.e. if it\'s not an orphan).

------------------------------------------------------------------------

\|void\| **add_child**(node: :ref:\`Node\<class_Node\>\`,
force_readable_name: :ref:\`bool\<class_bool\>\` = false, internal:
:ref:\`InternalMode\<enum_Node_InternalMode\>\` = 0)
:ref:\`🔗\<class_Node_method_add_child\>\`

Adds a child `node`{.docutils .literal}. Nodes can have any number of
children, but every child must have a unique name. Child nodes are
automatically deleted when the parent node is deleted, so an entire
scene can be removed by deleting its topmost node.

If `force_readable_name`{.docutils .literal} is `true`{.docutils
.literal}, improves the readability of the added `node`{.docutils
.literal}. If not named, the `node`{.docutils .literal} is renamed to
its type, and if it shares :ref:\`name\<class_Node_property_name\>\`
with a sibling, a number is suffixed more appropriately. This operation
is very slow. As such, it is recommended leaving this to
`false`{.docutils .literal}, which assigns a dummy name featuring
`@`{.docutils .literal} in both situations.

If `internal`{.docutils .literal} is different than
:ref:\`INTERNAL_MODE_DISABLED\<class_Node_constant_INTERNAL_MODE_DISABLED\>\`,
the child will be added as internal node. These nodes are ignored by
methods like :ref:\`get_children()\<class_Node_method_get_children\>\`,
unless their parameter `include_internal`{.docutils .literal} is
`true`{.docutils .literal}. It also prevents these nodes being
duplicated with their parent. The intended usage is to hide the internal
nodes from the user, so the user won\'t accidentally delete or modify
them. Used by some GUI nodes, e.g.
:ref:\`ColorPicker\<class_ColorPicker\>\`.

**Note:** If `node`{.docutils .literal} already has a parent, this
method will fail. Use
:ref:\`remove_child()\<class_Node_method_remove_child\>\` first to
remove `node`{.docutils .literal} from its current parent. For example:

If you need the child node to be added below a specific node in the list
of children, use :ref:\`add_sibling()\<class_Node_method_add_sibling\>\`
instead of this method.

**Note:** If you want a child to be persisted to a
:ref:\`PackedScene\<class_PackedScene\>\`, you must set
:ref:\`owner\<class_Node_property_owner\>\` in addition to calling
:ref:\`add_child()\<class_Node_method_add_child\>\`. This is typically
relevant for :doc:\`tool scripts
\<../tutorials/plugins/running_code_in_the_editor\>\` and :doc:\`editor
plugins \<../tutorials/plugins/editor/index\>\`. If
:ref:\`add_child()\<class_Node_method_add_child\>\` is called without
setting :ref:\`owner\<class_Node_property_owner\>\`, the newly added
**Node** will not be visible in the scene tree, though it will be
visible in the 2D/3D view.

------------------------------------------------------------------------

\|void\| **add_sibling**(sibling: :ref:\`Node\<class_Node\>\`,
force_readable_name: :ref:\`bool\<class_bool\>\` = false)
:ref:\`🔗\<class_Node_method_add_sibling\>\`

Adds a `sibling`{.docutils .literal} node to this node\'s parent, and
moves the added sibling right below this node.

If `force_readable_name`{.docutils .literal} is `true`{.docutils
.literal}, improves the readability of the added `sibling`{.docutils
.literal}. If not named, the `sibling`{.docutils .literal} is renamed to
its type, and if it shares :ref:\`name\<class_Node_property_name\>\`
with a sibling, a number is suffixed more appropriately. This operation
is very slow. As such, it is recommended leaving this to
`false`{.docutils .literal}, which assigns a dummy name featuring
`@`{.docutils .literal} in both situations.

Use :ref:\`add_child()\<class_Node_method_add_child\>\` instead of this
method if you don\'t need the child node to be added below a specific
node in the list of children.

**Note:** If this node is internal, the added sibling will be internal
too (see :ref:\`add_child()\<class_Node_method_add_child\>\`\'s
`internal`{.docutils .literal} parameter).

------------------------------------------------------------------------

\|void\| **add_to_group**(group:
:ref:\`StringName\<class_StringName\>\`, persistent:
:ref:\`bool\<class_bool\>\` = false)
:ref:\`🔗\<class_Node_method_add_to_group\>\`

Adds the node to the `group`{.docutils .literal}. Groups can be helpful
to organize a subset of nodes, for example `"enemies"`{.docutils
.literal} or `"collectables"`{.docutils .literal}. See notes in the
description, and the group methods in
:ref:\`SceneTree\<class_SceneTree\>\`.

If `persistent`{.docutils .literal} is `true`{.docutils .literal}, the
group will be stored when saved inside a
:ref:\`PackedScene\<class_PackedScene\>\`. All groups created and
displayed in the Groups dock are persistent.

**Note:** To improve performance, the order of group names is *not*
guaranteed and may vary between project runs. Therefore, do not rely on
the group order.

**Note:** :ref:\`SceneTree\<class_SceneTree\>\`\'s group methods will
*not* work on this node if not inside the tree (see
:ref:\`is_inside_tree()\<class_Node_method_is_inside_tree\>\`).

------------------------------------------------------------------------

:ref:\`String\<class_String\>\` **atr**(message:
:ref:\`String\<class_String\>\`, context:
:ref:\`StringName\<class_StringName\>\` = \"\") \|const\|
:ref:\`🔗\<class_Node_method_atr\>\`

Translates a `message`{.docutils .literal}, using the translation
catalogs configured in the Project Settings. Further `context`{.docutils
.literal} can be specified to help with the translation. Note that most
:ref:\`Control\<class_Control\>\` nodes automatically translate their
strings, so this method is mostly useful for formatted strings or custom
drawn text.

This method works the same as
:ref:\`Object.tr()\<class_Object_method_tr\>\`, with the addition of
respecting the
:ref:\`auto_translate_mode\<class_Node_property_auto_translate_mode\>\`
state.

If
:ref:\`Object.can_translate_messages()\<class_Object_method_can_translate_messages\>\`
is `false`{.docutils .literal}, or no translation is available, this
method returns the `message`{.docutils .literal} without changes. See
:ref:\`Object.set_message_translation()\<class_Object_method_set_message_translation\>\`.

For detailed examples, see :doc:\`Internationalizing games
\<../tutorials/i18n/internationalizing_games\>\`.

------------------------------------------------------------------------

:ref:\`String\<class_String\>\` **atr_n**(message:
:ref:\`String\<class_String\>\`, plural_message:
:ref:\`StringName\<class_StringName\>\`, n: :ref:\`int\<class_int\>\`,
context: :ref:\`StringName\<class_StringName\>\` = \"\") \|const\|
:ref:\`🔗\<class_Node_method_atr_n\>\`

Translates a `message`{.docutils .literal} or `plural_message`{.docutils
.literal}, using the translation catalogs configured in the Project
Settings. Further `context`{.docutils .literal} can be specified to help
with the translation.

This method works the same as
:ref:\`Object.tr_n()\<class_Object_method_tr_n\>\`, with the addition of
respecting the
:ref:\`auto_translate_mode\<class_Node_property_auto_translate_mode\>\`
state.

If
:ref:\`Object.can_translate_messages()\<class_Object_method_can_translate_messages\>\`
is `false`{.docutils .literal}, or no translation is available, this
method returns `message`{.docutils .literal} or
`plural_message`{.docutils .literal}, without changes. See
:ref:\`Object.set_message_translation()\<class_Object_method_set_message_translation\>\`.

The `n`{.docutils .literal} is the number, or amount, of the message\'s
subject. It is used by the translation system to fetch the correct
plural form for the current language.

For detailed examples, see :doc:\`Localization using gettext
\<../tutorials/i18n/localization_using_gettext\>\`.

**Note:** Negative and :ref:\`float\<class_float\>\` numbers may not
properly apply to some countable subjects. It\'s recommended to handle
these cases with :ref:\`atr()\<class_Node_method_atr\>\`.

------------------------------------------------------------------------

:ref:\`Variant\<class_Variant\>\` **call_deferred_thread_group**(method:
:ref:\`StringName\<class_StringName\>\`, \...) \|vararg\|
:ref:\`🔗\<class_Node_method_call_deferred_thread_group\>\`

This function is similar to
:ref:\`Object.call_deferred()\<class_Object_method_call_deferred\>\`
except that the call will take place when the node thread group is
processed. If the node thread group processes in sub-threads, then the
call will be done on that thread, right before
:ref:\`NOTIFICATION_PROCESS\<class_Node_constant_NOTIFICATION_PROCESS\>\`
or
:ref:\`NOTIFICATION_PHYSICS_PROCESS\<class_Node_constant_NOTIFICATION_PHYSICS_PROCESS\>\`,
the :ref:\`_process()\<class_Node_private_method__process\>\` or
:ref:\`_physics_process()\<class_Node_private_method__physics_process\>\`
or their internal versions are called.

------------------------------------------------------------------------

:ref:\`Variant\<class_Variant\>\` **call_thread_safe**(method:
:ref:\`StringName\<class_StringName\>\`, \...) \|vararg\|
:ref:\`🔗\<class_Node_method_call_thread_safe\>\`

This function ensures that the calling of this function will succeed, no
matter whether it\'s being done from a thread or not. If called from a
thread that is not allowed to call the function, the call will become
deferred. Otherwise, the call will go through directly.

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **can_auto_translate**() \|const\|
:ref:\`🔗\<class_Node_method_can_auto_translate\>\`

Returns `true`{.docutils .literal} if this node can automatically
translate messages depending on the current locale. See
:ref:\`auto_translate_mode\<class_Node_property_auto_translate_mode\>\`,
:ref:\`atr()\<class_Node_method_atr\>\`, and
:ref:\`atr_n()\<class_Node_method_atr_n\>\`.

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **can_process**() \|const\|
:ref:\`🔗\<class_Node_method_can_process\>\`

Returns `true`{.docutils .literal} if the node can receive processing
notifications and input callbacks
(:ref:\`NOTIFICATION_PROCESS\<class_Node_constant_NOTIFICATION_PROCESS\>\`,
:ref:\`_input()\<class_Node_private_method__input\>\`, etc.) from the
:ref:\`SceneTree\<class_SceneTree\>\` and
:ref:\`Viewport\<class_Viewport\>\`. The returned value depends on
:ref:\`process_mode\<class_Node_property_process_mode\>\`:

- If set to
  :ref:\`PROCESS_MODE_PAUSABLE\<class_Node_constant_PROCESS_MODE_PAUSABLE\>\`,
  returns `true`{.docutils .literal} when the game is processing, i.e.
  :ref:\`SceneTree.paused\<class_SceneTree_property_paused\>\` is
  `false`{.docutils .literal};
- If set to
  :ref:\`PROCESS_MODE_WHEN_PAUSED\<class_Node_constant_PROCESS_MODE_WHEN_PAUSED\>\`,
  returns `true`{.docutils .literal} when the game is paused, i.e.
  :ref:\`SceneTree.paused\<class_SceneTree_property_paused\>\` is
  `true`{.docutils .literal};
- If set to
  :ref:\`PROCESS_MODE_ALWAYS\<class_Node_constant_PROCESS_MODE_ALWAYS\>\`,
  always returns `true`{.docutils .literal};
- If set to
  :ref:\`PROCESS_MODE_DISABLED\<class_Node_constant_PROCESS_MODE_DISABLED\>\`,
  always returns `false`{.docutils .literal};
- If set to
  :ref:\`PROCESS_MODE_INHERIT\<class_Node_constant_PROCESS_MODE_INHERIT\>\`,
  use the parent node\'s
  :ref:\`process_mode\<class_Node_property_process_mode\>\` to determine
  the result.

If the node is not inside the tree, returns `false`{.docutils .literal}
no matter the value of
:ref:\`process_mode\<class_Node_property_process_mode\>\`.

------------------------------------------------------------------------

:ref:\`Tween\<class_Tween\>\` **create_tween**()
:ref:\`🔗\<class_Node_method_create_tween\>\`

Creates a new :ref:\`Tween\<class_Tween\>\` and binds it to this node.

This is the equivalent of doing:

The Tween will start automatically on the next process frame or physics
frame (depending on
:ref:\`TweenProcessMode\<enum_Tween_TweenProcessMode\>\`). See
:ref:\`Tween.bind_node()\<class_Tween_method_bind_node\>\` for more info
on Tweens bound to nodes.

**Note:** The method can still be used when the node is not inside
:ref:\`SceneTree\<class_SceneTree\>\`. It can fail in an unlikely case
of using a custom :ref:\`MainLoop\<class_MainLoop\>\`.

------------------------------------------------------------------------

:ref:\`Node\<class_Node\>\` **duplicate**(flags:
:ref:\`int\<class_int\>\` = 15) \|const\|
:ref:\`🔗\<class_Node_method_duplicate\>\`

Duplicates the node, returning a new node with all of its properties,
signals, groups, and children copied from the original, recursively. The
behavior can be tweaked through the `flags`{.docutils .literal} (see
:ref:\`DuplicateFlags\<enum_Node_DuplicateFlags\>\`). Internal nodes are
not duplicated.

**Note:** For nodes with a :ref:\`Script\<class_Script\>\` attached, if
:ref:\`Object._init()\<class_Object_private_method__init\>\` has been
defined with required parameters, the duplicated node will not have a
:ref:\`Script\<class_Script\>\`.

**Note:** By default, this method will duplicate only properties marked
for serialization (i.e. using
:ref:\`@GlobalScope.PROPERTY_USAGE_STORAGE\<class_@GlobalScope_constant_PROPERTY_USAGE_STORAGE\>\`,
or in GDScript,
:ref:\`@GDScript.@export\<class_@GDScript_annotation_@export\>\`). If
you want to duplicate all properties, use
:ref:\`DUPLICATE_INTERNAL_STATE\<class_Node_constant_DUPLICATE_INTERNAL_STATE\>\`.

------------------------------------------------------------------------

:ref:\`Node\<class_Node\>\` **find_child**(pattern:
:ref:\`String\<class_String\>\`, recursive: :ref:\`bool\<class_bool\>\`
= true, owned: :ref:\`bool\<class_bool\>\` = true) \|const\|
:ref:\`🔗\<class_Node_method_find_child\>\`

Finds the first descendant of this node whose
:ref:\`name\<class_Node_property_name\>\` matches `pattern`{.docutils
.literal}, returning `null`{.docutils .literal} if no match is found.
The matching is done against node names, *not* their paths, through
:ref:\`String.match()\<class_String_method_match\>\`. As such, it is
case-sensitive, `"*"`{.docutils .literal} matches zero or more
characters, and [`"?"`{.docutils .literal}](.pre) matches any single
character.

If `recursive`{.docutils .literal} is `false`{.docutils .literal}, only
this node\'s direct children are checked. Nodes are checked in tree
order, so this node\'s first direct child is checked first, then its own
direct children, etc., before moving to the second direct child, and so
on. Internal children are also included in the search (see
`internal`{.docutils .literal} parameter in
:ref:\`add_child()\<class_Node_method_add_child\>\`).

If `owned`{.docutils .literal} is `true`{.docutils .literal}, only
descendants with a valid :ref:\`owner\<class_Node_property_owner\>\`
node are checked.

**Note:** This method can be very slow. Consider storing a reference to
the found node in a variable. Alternatively, use
:ref:\`get_node()\<class_Node_method_get_node\>\` with unique names (see
:ref:\`unique_name_in_owner\<class_Node_property_unique_name_in_owner\>\`).

**Note:** To find all descendant nodes matching a pattern or a class
type, see :ref:\`find_children()\<class_Node_method_find_children\>\`.

------------------------------------------------------------------------

:ref:\`Array\<class_Array\>\`\[:ref:\`Node\<class_Node\>\`\]
**find_children**(pattern: :ref:\`String\<class_String\>\`, type:
:ref:\`String\<class_String\>\` = \"\", recursive:
:ref:\`bool\<class_bool\>\` = true, owned: :ref:\`bool\<class_bool\>\` =
true) \|const\| :ref:\`🔗\<class_Node_method_find_children\>\`

Finds all descendants of this node whose names match `pattern`{.docutils
.literal}, returning an empty :ref:\`Array\<class_Array\>\` if no match
is found. The matching is done against node names, *not* their paths,
through :ref:\`String.match()\<class_String_method_match\>\`. As such,
it is case-sensitive, `"*"`{.docutils .literal} matches zero or more
characters, and [`"?"`{.docutils .literal}](.pre) matches any single
character.

If `type`{.docutils .literal} is not empty, only ancestors inheriting
from `type`{.docutils .literal} are included (see
:ref:\`Object.is_class()\<class_Object_method_is_class\>\`).

If `recursive`{.docutils .literal} is `false`{.docutils .literal}, only
this node\'s direct children are checked. Nodes are checked in tree
order, so this node\'s first direct child is checked first, then its own
direct children, etc., before moving to the second direct child, and so
on. Internal children are also included in the search (see
`internal`{.docutils .literal} parameter in
:ref:\`add_child()\<class_Node_method_add_child\>\`).

If `owned`{.docutils .literal} is `true`{.docutils .literal}, only
descendants with a valid :ref:\`owner\<class_Node_property_owner\>\`
node are checked.

**Note:** This method can be very slow. Consider storing references to
the found nodes in a variable.

**Note:** To find a single descendant node matching a pattern, see
:ref:\`find_child()\<class_Node_method_find_child\>\`.

------------------------------------------------------------------------

:ref:\`Node\<class_Node\>\` **find_parent**(pattern:
:ref:\`String\<class_String\>\`) \|const\|
:ref:\`🔗\<class_Node_method_find_parent\>\`

Finds the first ancestor of this node whose
:ref:\`name\<class_Node_property_name\>\` matches `pattern`{.docutils
.literal}, returning `null`{.docutils .literal} if no match is found.
The matching is done through
:ref:\`String.match()\<class_String_method_match\>\`. As such, it is
case-sensitive, `"*"`{.docutils .literal} matches zero or more
characters, and [`"?"`{.docutils .literal}](.pre) matches any single
character. See also
:ref:\`find_child()\<class_Node_method_find_child\>\` and
:ref:\`find_children()\<class_Node_method_find_children\>\`.

**Note:** As this method walks upwards in the scene tree, it can be slow
in large, deeply nested nodes. Consider storing a reference to the found
node in a variable. Alternatively, use
:ref:\`get_node()\<class_Node_method_get_node\>\` with unique names (see
:ref:\`unique_name_in_owner\<class_Node_property_unique_name_in_owner\>\`).

------------------------------------------------------------------------

:ref:\`RID\<class_RID\>\` **get_accessibility_element**() \|const\|
:ref:\`🔗\<class_Node_method_get_accessibility_element\>\`

Returns main accessibility element RID.

**Note:** This method should be called only during accessibility
information updates
(:ref:\`NOTIFICATION_ACCESSIBILITY_UPDATE\<class_Node_constant_NOTIFICATION_ACCESSIBILITY_UPDATE\>\`).

------------------------------------------------------------------------

:ref:\`Node\<class_Node\>\` **get_child**(idx:
:ref:\`int\<class_int\>\`, include_internal: :ref:\`bool\<class_bool\>\`
= false) \|const\| :ref:\`🔗\<class_Node_method_get_child\>\`

Fetches a child node by its index. Each child node has an index relative
to its siblings (see
:ref:\`get_index()\<class_Node_method_get_index\>\`). The first child is
at index 0. Negative values can also be used to start from the end of
the list. This method can be used in combination with
:ref:\`get_child_count()\<class_Node_method_get_child_count\>\` to
iterate over this node\'s children. If no child exists at the given
index, this method returns `null`{.docutils .literal} and an error is
generated.

If `include_internal`{.docutils .literal} is `false`{.docutils
.literal}, internal children are ignored (see
:ref:\`add_child()\<class_Node_method_add_child\>\`\'s
`internal`{.docutils .literal} parameter).

``` literal-block

# Assuming the following are children of this node, in order:
# First, Middle, Last.

var a = get_child(0).name  # a is "First"
var b = get_child(1).name  # b is "Middle"
var b = get_child(2).name  # b is "Last"
var c = get_child(-1).name # c is "Last"
```

**Note:** To fetch a node by :ref:\`NodePath\<class_NodePath\>\`, use
:ref:\`get_node()\<class_Node_method_get_node\>\`.

------------------------------------------------------------------------

:ref:\`int\<class_int\>\` **get_child_count**(include_internal:
:ref:\`bool\<class_bool\>\` = false) \|const\|
:ref:\`🔗\<class_Node_method_get_child_count\>\`

Returns the number of children of this node.

If `include_internal`{.docutils .literal} is `false`{.docutils
.literal}, internal children are not counted (see
:ref:\`add_child()\<class_Node_method_add_child\>\`\'s
`internal`{.docutils .literal} parameter).

------------------------------------------------------------------------

:ref:\`Array\<class_Array\>\`\[:ref:\`Node\<class_Node\>\`\]
**get_children**(include_internal: :ref:\`bool\<class_bool\>\` = false)
\|const\| :ref:\`🔗\<class_Node_method_get_children\>\`

Returns all children of this node inside an
:ref:\`Array\<class_Array\>\`.

If `include_internal`{.docutils .literal} is `false`{.docutils
.literal}, excludes internal children from the returned array (see
:ref:\`add_child()\<class_Node_method_add_child\>\`\'s
`internal`{.docutils .literal} parameter).

------------------------------------------------------------------------

:ref:\`Array\<class_Array\>\`\[:ref:\`StringName\<class_StringName\>\`\]
**get_groups**() \|const\| :ref:\`🔗\<class_Node_method_get_groups\>\`

Returns an :ref:\`Array\<class_Array\>\` of group names that the node
has been added to.

**Note:** To improve performance, the order of group names is *not*
guaranteed and may vary between project runs. Therefore, do not rely on
the group order.

**Note:** This method may also return some group names starting with an
underscore (`_`{.docutils .literal}). These are internally used by the
engine. To avoid conflicts, do not use custom groups starting with
underscores. To exclude internal groups, see the following code snippet:

------------------------------------------------------------------------

:ref:\`int\<class_int\>\` **get_index**(include_internal:
:ref:\`bool\<class_bool\>\` = false) \|const\|
:ref:\`🔗\<class_Node_method_get_index\>\`

Returns this node\'s order among its siblings. The first node\'s index
is `0`{.docutils .literal}. See also
:ref:\`get_child()\<class_Node_method_get_child\>\`.

If `include_internal`{.docutils .literal} is `false`{.docutils
.literal}, returns the index ignoring internal children. The first,
non-internal child will have an index of `0`{.docutils .literal} (see
:ref:\`add_child()\<class_Node_method_add_child\>\`\'s
`internal`{.docutils .literal} parameter).

------------------------------------------------------------------------

:ref:\`Window\<class_Window\>\` **get_last_exclusive_window**()
\|const\| :ref:\`🔗\<class_Node_method_get_last_exclusive_window\>\`

Returns the :ref:\`Window\<class_Window\>\` that contains this node, or
the last exclusive child in a chain of windows starting with the one
that contains this node.

------------------------------------------------------------------------

:ref:\`int\<class_int\>\` **get_multiplayer_authority**() \|const\|
:ref:\`🔗\<class_Node_method_get_multiplayer_authority\>\`

Returns the peer ID of the multiplayer authority for this node. See
:ref:\`set_multiplayer_authority()\<class_Node_method_set_multiplayer_authority\>\`.

------------------------------------------------------------------------

:ref:\`Node\<class_Node\>\` **get_node**(path:
:ref:\`NodePath\<class_NodePath\>\`) \|const\|
:ref:\`🔗\<class_Node_method_get_node\>\`

Fetches a node. The :ref:\`NodePath\<class_NodePath\>\` can either be a
relative path (from this node), or an absolute path (from the
:ref:\`SceneTree.root\<class_SceneTree_property_root\>\`) to a node. If
`path`{.docutils .literal} does not point to a valid node, generates an
error and returns `null`{.docutils .literal}. Attempts to access methods
on the return value will result in an *\"Attempt to call \<method\> on a
null instance.\"* error.

**Note:** Fetching by absolute path only works when the node is inside
the scene tree (see
:ref:\`is_inside_tree()\<class_Node_method_is_inside_tree\>\`).

**Example:** Assume this method is called from the Character node,
inside the following tree:

``` {.code .text .literal-block}

┖╴root
   ┠╴Character (you are here!)
   ┃  ┠╴Sword
   ┃  ┖╴Backpack
   ┃     ┖╴Dagger
   ┠╴MyGame
   ┖╴Swamp
      ┠╴Alligator
      ┠╴Mosquito
      ┖╴Goblin
```

The following calls will return a valid node:

------------------------------------------------------------------------

:ref:\`Array\<class_Array\>\` **get_node_and_resource**(path:
:ref:\`NodePath\<class_NodePath\>\`)
:ref:\`🔗\<class_Node_method_get_node_and_resource\>\`

Fetches a node and its most nested resource as specified by the
:ref:\`NodePath\<class_NodePath\>\`\'s subname. Returns an
:ref:\`Array\<class_Array\>\` of size `3`{.docutils .literal} where:

- Element `0`{.docutils .literal} is the **Node**, or `null`{.docutils
  .literal} if not found;
- Element `1`{.docutils .literal} is the subname\'s last nested
  :ref:\`Resource\<class_Resource\>\`, or `null`{.docutils .literal} if
  not found;
- Element `2`{.docutils .literal} is the remaining
  :ref:\`NodePath\<class_NodePath\>\`, referring to an existing,
  non-:ref:\`Resource\<class_Resource\>\` property (see
  :ref:\`Object.get_indexed()\<class_Object_method_get_indexed\>\`).

**Example:** Assume that the child\'s
:ref:\`Sprite2D.texture\<class_Sprite2D_property_texture\>\` has been
assigned an :ref:\`AtlasTexture\<class_AtlasTexture\>\`:

------------------------------------------------------------------------

:ref:\`Node\<class_Node\>\` **get_node_or_null**(path:
:ref:\`NodePath\<class_NodePath\>\`) \|const\|
:ref:\`🔗\<class_Node_method_get_node_or_null\>\`

Fetches a node by :ref:\`NodePath\<class_NodePath\>\`. Similar to
:ref:\`get_node()\<class_Node_method_get_node\>\`, but does not generate
an error if `path`{.docutils .literal} does not point to a valid node.

------------------------------------------------------------------------

:ref:\`Variant\<class_Variant\>\` **get_node_rpc_config**() \|const\|
:ref:\`🔗\<class_Node_method_get_node_rpc_config\>\`

Returns a :ref:\`Dictionary\<class_Dictionary\>\` mapping method names
to their RPC configuration defined for this node using
:ref:\`rpc_config()\<class_Node_method_rpc_config\>\`.

**Note:** This method only returns the RPC configuration assigned via
:ref:\`rpc_config()\<class_Node_method_rpc_config\>\`. See
:ref:\`Script.get_rpc_config()\<class_Script_method_get_rpc_config\>\`
to retrieve the RPCs defined by the :ref:\`Script\<class_Script\>\`.

------------------------------------------------------------------------

:ref:\`Array\<class_Array\>\`\[:ref:\`int\<class_int\>\`\]
**get_orphan_node_ids**() \|static\|
:ref:\`🔗\<class_Node_method_get_orphan_node_ids\>\`

Returns object IDs of all orphan nodes (nodes outside the
:ref:\`SceneTree\<class_SceneTree\>\`). Used for debugging.

**Note:**
:ref:\`get_orphan_node_ids()\<class_Node_method_get_orphan_node_ids\>\`
only works in debug builds. When called in a project exported in release
mode,
:ref:\`get_orphan_node_ids()\<class_Node_method_get_orphan_node_ids\>\`
will return an empty array.

------------------------------------------------------------------------

:ref:\`Node\<class_Node\>\` **get_parent**() \|const\|
:ref:\`🔗\<class_Node_method_get_parent\>\`

Returns this node\'s parent node, or `null`{.docutils .literal} if the
node doesn\'t have a parent.

------------------------------------------------------------------------

:ref:\`NodePath\<class_NodePath\>\` **get_path**() \|const\|
:ref:\`🔗\<class_Node_method_get_path\>\`

Returns the node\'s absolute path, relative to the
:ref:\`SceneTree.root\<class_SceneTree_property_root\>\`. If the node is
not inside the scene tree, this method fails and returns an empty
:ref:\`NodePath\<class_NodePath\>\`.

------------------------------------------------------------------------

:ref:\`NodePath\<class_NodePath\>\` **get_path_to**(node:
:ref:\`Node\<class_Node\>\`, use_unique_path:
:ref:\`bool\<class_bool\>\` = false) \|const\|
:ref:\`🔗\<class_Node_method_get_path_to\>\`

Returns the relative :ref:\`NodePath\<class_NodePath\>\` from this node
to the specified `node`{.docutils .literal}. Both nodes must be in the
same :ref:\`SceneTree\<class_SceneTree\>\` or scene hierarchy, otherwise
this method fails and returns an empty
:ref:\`NodePath\<class_NodePath\>\`.

If `use_unique_path`{.docutils .literal} is `true`{.docutils .literal},
returns the shortest path accounting for this node\'s unique name (see
:ref:\`unique_name_in_owner\<class_Node_property_unique_name_in_owner\>\`).

**Note:** If you get a relative path which starts from a unique node,
the path may be longer than a normal relative path, due to the addition
of the unique node\'s name.

------------------------------------------------------------------------

:ref:\`float\<class_float\>\` **get_physics_process_delta_time**()
\|const\|
:ref:\`🔗\<class_Node_method_get_physics_process_delta_time\>\`

Returns the time elapsed (in seconds) since the last physics callback.
This value is identical to
:ref:\`_physics_process()\<class_Node_private_method__physics_process\>\`\'s
`delta`{.docutils .literal} parameter, and is often consistent at
run-time, unless
:ref:\`Engine.physics_ticks_per_second\<class_Engine_property_physics_ticks_per_second\>\`
is changed. See also
:ref:\`NOTIFICATION_PHYSICS_PROCESS\<class_Node_constant_NOTIFICATION_PHYSICS_PROCESS\>\`.

**Note:** The returned value will be larger than expected if running at
a framerate lower than
:ref:\`Engine.physics_ticks_per_second\<class_Engine_property_physics_ticks_per_second\>\`
/
:ref:\`Engine.max_physics_steps_per_frame\<class_Engine_property_max_physics_steps_per_frame\>\`
FPS. This is done to avoid \"spiral of death\" scenarios where
performance would plummet due to an ever-increasing number of physics
steps per frame. This behavior affects both
:ref:\`_process()\<class_Node_private_method__process\>\` and
:ref:\`_physics_process()\<class_Node_private_method__physics_process\>\`.
As a result, avoid using `delta`{.docutils .literal} for time
measurements in real-world seconds. Use the :ref:\`Time\<class_Time\>\`
singleton\'s methods for this purpose instead, such as
:ref:\`Time.get_ticks_usec()\<class_Time_method_get_ticks_usec\>\`.

------------------------------------------------------------------------

:ref:\`float\<class_float\>\` **get_process_delta_time**() \|const\|
:ref:\`🔗\<class_Node_method_get_process_delta_time\>\`

Returns the time elapsed (in seconds) since the last process callback.
This value is identical to
:ref:\`_process()\<class_Node_private_method__process\>\`\'s
`delta`{.docutils .literal} parameter, and may vary from frame to frame.
See also
:ref:\`NOTIFICATION_PROCESS\<class_Node_constant_NOTIFICATION_PROCESS\>\`.

**Note:** The returned value will be larger than expected if running at
a framerate lower than
:ref:\`Engine.physics_ticks_per_second\<class_Engine_property_physics_ticks_per_second\>\`
/
:ref:\`Engine.max_physics_steps_per_frame\<class_Engine_property_max_physics_steps_per_frame\>\`
FPS. This is done to avoid \"spiral of death\" scenarios where
performance would plummet due to an ever-increasing number of physics
steps per frame. This behavior affects both
:ref:\`_process()\<class_Node_private_method__process\>\` and
:ref:\`_physics_process()\<class_Node_private_method__physics_process\>\`.
As a result, avoid using `delta`{.docutils .literal} for time
measurements in real-world seconds. Use the :ref:\`Time\<class_Time\>\`
singleton\'s methods for this purpose instead, such as
:ref:\`Time.get_ticks_usec()\<class_Time_method_get_ticks_usec\>\`.

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **get_scene_instance_load_placeholder**()
\|const\|
:ref:\`🔗\<class_Node_method_get_scene_instance_load_placeholder\>\`

Returns `true`{.docutils .literal} if this node is an instance load
placeholder. See
:ref:\`InstancePlaceholder\<class_InstancePlaceholder\>\` and
:ref:\`set_scene_instance_load_placeholder()\<class_Node_method_set_scene_instance_load_placeholder\>\`.

------------------------------------------------------------------------

:ref:\`SceneTree\<class_SceneTree\>\` **get_tree**() \|const\|
:ref:\`🔗\<class_Node_method_get_tree\>\`

Returns the :ref:\`SceneTree\<class_SceneTree\>\` that contains this
node. If this node is not inside the tree, generates an error and
returns `null`{.docutils .literal}. See also
:ref:\`is_inside_tree()\<class_Node_method_is_inside_tree\>\`.

------------------------------------------------------------------------

:ref:\`String\<class_String\>\` **get_tree_string**()
:ref:\`🔗\<class_Node_method_get_tree_string\>\`

Returns the tree as a :ref:\`String\<class_String\>\`. Used mainly for
debugging purposes. This version displays the path relative to the
current node, and is good for copy/pasting into the
:ref:\`get_node()\<class_Node_method_get_node\>\` function. It also can
be used in game UI/UX.

May print, for example:

``` {.code .text .literal-block}

TheGame
TheGame/Menu
TheGame/Menu/Label
TheGame/Menu/Camera2D
TheGame/SplashScreen
TheGame/SplashScreen/Camera2D
```

------------------------------------------------------------------------

:ref:\`String\<class_String\>\` **get_tree_string_pretty**()
:ref:\`🔗\<class_Node_method_get_tree_string_pretty\>\`

Similar to
:ref:\`get_tree_string()\<class_Node_method_get_tree_string\>\`, this
returns the tree as a :ref:\`String\<class_String\>\`. This version
displays a more graphical representation similar to what is displayed in
the Scene Dock. It is useful for inspecting larger trees.

May print, for example:

``` {.code .text .literal-block}

┖╴TheGame
   ┠╴Menu
   ┃  ┠╴Label
   ┃  ┖╴Camera2D
   ┖╴SplashScreen
      ┖╴Camera2D
```

------------------------------------------------------------------------

:ref:\`Viewport\<class_Viewport\>\` **get_viewport**() \|const\|
:ref:\`🔗\<class_Node_method_get_viewport\>\`

Returns the node\'s closest :ref:\`Viewport\<class_Viewport\>\`
ancestor, if the node is inside the tree. Otherwise, returns
`null`{.docutils .literal}.

------------------------------------------------------------------------

:ref:\`Window\<class_Window\>\` **get_window**() \|const\|
:ref:\`🔗\<class_Node_method_get_window\>\`

Returns the :ref:\`Window\<class_Window\>\` that contains this node. If
the node is in the main window, this is equivalent to getting the root
node ([`get_tree().get_root()`{.docutils .literal}](.pre)).

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **has_node**(path:
:ref:\`NodePath\<class_NodePath\>\`) \|const\|
:ref:\`🔗\<class_Node_method_has_node\>\`

Returns `true`{.docutils .literal} if the `path`{.docutils .literal}
points to a valid node. See also
:ref:\`get_node()\<class_Node_method_get_node\>\`.

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **has_node_and_resource**(path:
:ref:\`NodePath\<class_NodePath\>\`) \|const\|
:ref:\`🔗\<class_Node_method_has_node_and_resource\>\`

Returns `true`{.docutils .literal} if `path`{.docutils .literal} points
to a valid node and its subnames point to a valid
:ref:\`Resource\<class_Resource\>\`, e.g.
`Area2D/CollisionShape2D:shape`{.docutils .literal}. Properties that are
not :ref:\`Resource\<class_Resource\>\` types (such as nodes or other
:ref:\`Variant\<class_Variant\>\` types) are not considered. See also
:ref:\`get_node_and_resource()\<class_Node_method_get_node_and_resource\>\`.

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **is_ancestor_of**(node:
:ref:\`Node\<class_Node\>\`) \|const\|
:ref:\`🔗\<class_Node_method_is_ancestor_of\>\`

Returns `true`{.docutils .literal} if the given `node`{.docutils
.literal} is a direct or indirect child of this node.

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **is_displayed_folded**() \|const\|
:ref:\`🔗\<class_Node_method_is_displayed_folded\>\`

Returns `true`{.docutils .literal} if the node is folded (collapsed) in
the Scene dock. This method is intended to be used in editor plugins and
tools. See also
:ref:\`set_display_folded()\<class_Node_method_set_display_folded\>\`.

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **is_editable_instance**(node:
:ref:\`Node\<class_Node\>\`) \|const\|
:ref:\`🔗\<class_Node_method_is_editable_instance\>\`

Returns `true`{.docutils .literal} if `node`{.docutils .literal} has
editable children enabled relative to this node. This method is intended
to be used in editor plugins and tools. See also
:ref:\`set_editable_instance()\<class_Node_method_set_editable_instance\>\`.

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **is_greater_than**(node:
:ref:\`Node\<class_Node\>\`) \|const\|
:ref:\`🔗\<class_Node_method_is_greater_than\>\`

Returns `true`{.docutils .literal} if the given `node`{.docutils
.literal} occurs later in the scene hierarchy than this node. A node
occurring later is usually processed last.

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **is_in_group**(group:
:ref:\`StringName\<class_StringName\>\`) \|const\|
:ref:\`🔗\<class_Node_method_is_in_group\>\`

Returns `true`{.docutils .literal} if this node has been added to the
given `group`{.docutils .literal}. See
:ref:\`add_to_group()\<class_Node_method_add_to_group\>\` and
:ref:\`remove_from_group()\<class_Node_method_remove_from_group\>\`. See
also notes in the description, and the
:ref:\`SceneTree\<class_SceneTree\>\`\'s group methods.

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **is_inside_tree**() \|const\|
:ref:\`🔗\<class_Node_method_is_inside_tree\>\`

Returns `true`{.docutils .literal} if this node is currently inside a
:ref:\`SceneTree\<class_SceneTree\>\`. See also
:ref:\`get_tree()\<class_Node_method_get_tree\>\`.

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **is_multiplayer_authority**() \|const\|
:ref:\`🔗\<class_Node_method_is_multiplayer_authority\>\`

Returns `true`{.docutils .literal} if the local system is the
multiplayer authority of this node.

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **is_node_ready**() \|const\|
:ref:\`🔗\<class_Node_method_is_node_ready\>\`

Returns `true`{.docutils .literal} if the node is ready, i.e. it\'s
inside scene tree and all its children are initialized.

:ref:\`request_ready()\<class_Node_method_request_ready\>\` resets it
back to `false`{.docutils .literal}.

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **is_part_of_edited_scene**() \|const\|
:ref:\`🔗\<class_Node_method_is_part_of_edited_scene\>\`

Returns `true`{.docutils .literal} if the node is part of the scene
currently opened in the editor.

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **is_physics_interpolated**() \|const\|
:ref:\`🔗\<class_Node_method_is_physics_interpolated\>\`

Returns `true`{.docutils .literal} if physics interpolation is enabled
for this node (see
:ref:\`physics_interpolation_mode\<class_Node_property_physics_interpolation_mode\>\`).

**Note:** Interpolation will only be active if both the flag is set
**and** physics interpolation is enabled within the
:ref:\`SceneTree\<class_SceneTree\>\`. This can be tested using
:ref:\`is_physics_interpolated_and_enabled()\<class_Node_method_is_physics_interpolated_and_enabled\>\`.

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **is_physics_interpolated_and_enabled**()
\|const\|
:ref:\`🔗\<class_Node_method_is_physics_interpolated_and_enabled\>\`

Returns `true`{.docutils .literal} if physics interpolation is enabled
(see
:ref:\`physics_interpolation_mode\<class_Node_property_physics_interpolation_mode\>\`)
**and** enabled in the :ref:\`SceneTree\<class_SceneTree\>\`.

This is a convenience version of
:ref:\`is_physics_interpolated()\<class_Node_method_is_physics_interpolated\>\`
that also checks whether physics interpolation is enabled globally.

See
:ref:\`SceneTree.physics_interpolation\<class_SceneTree_property_physics_interpolation\>\`
and
:ref:\`ProjectSettings.physics/common/physics_interpolation\<class_ProjectSettings_property_physics/common/physics_interpolation\>\`.

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **is_physics_processing**() \|const\|
:ref:\`🔗\<class_Node_method_is_physics_processing\>\`

Returns `true`{.docutils .literal} if physics processing is enabled (see
:ref:\`set_physics_process()\<class_Node_method_set_physics_process\>\`).

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **is_physics_processing_internal**()
\|const\|
:ref:\`🔗\<class_Node_method_is_physics_processing_internal\>\`

Returns `true`{.docutils .literal} if internal physics processing is
enabled (see
:ref:\`set_physics_process_internal()\<class_Node_method_set_physics_process_internal\>\`).

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **is_processing**() \|const\|
:ref:\`🔗\<class_Node_method_is_processing\>\`

Returns `true`{.docutils .literal} if processing is enabled (see
:ref:\`set_process()\<class_Node_method_set_process\>\`).

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **is_processing_input**() \|const\|
:ref:\`🔗\<class_Node_method_is_processing_input\>\`

Returns `true`{.docutils .literal} if the node is processing input (see
:ref:\`set_process_input()\<class_Node_method_set_process_input\>\`).

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **is_processing_internal**() \|const\|
:ref:\`🔗\<class_Node_method_is_processing_internal\>\`

Returns `true`{.docutils .literal} if internal processing is enabled
(see
:ref:\`set_process_internal()\<class_Node_method_set_process_internal\>\`).

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **is_processing_shortcut_input**() \|const\|
:ref:\`🔗\<class_Node_method_is_processing_shortcut_input\>\`

Returns `true`{.docutils .literal} if the node is processing shortcuts
(see
:ref:\`set_process_shortcut_input()\<class_Node_method_set_process_shortcut_input\>\`).

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **is_processing_unhandled_input**()
\|const\| :ref:\`🔗\<class_Node_method_is_processing_unhandled_input\>\`

Returns `true`{.docutils .literal} if the node is processing unhandled
input (see
:ref:\`set_process_unhandled_input()\<class_Node_method_set_process_unhandled_input\>\`).

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **is_processing_unhandled_key_input**()
\|const\|
:ref:\`🔗\<class_Node_method_is_processing_unhandled_key_input\>\`

Returns `true`{.docutils .literal} if the node is processing unhandled
key input (see
:ref:\`set_process_unhandled_key_input()\<class_Node_method_set_process_unhandled_key_input\>\`).

------------------------------------------------------------------------

\|void\| **move_child**(child_node: :ref:\`Node\<class_Node\>\`,
to_index: :ref:\`int\<class_int\>\`)
:ref:\`🔗\<class_Node_method_move_child\>\`

Moves `child_node`{.docutils .literal} to the given index. A node\'s
index is the order among its siblings. If `to_index`{.docutils .literal}
is negative, the index is counted from the end of the list. See also
:ref:\`get_child()\<class_Node_method_get_child\>\` and
:ref:\`get_index()\<class_Node_method_get_index\>\`.

**Note:** The processing order of several engine callbacks
(:ref:\`_ready()\<class_Node_private_method__ready\>\`,
:ref:\`_process()\<class_Node_private_method__process\>\`, etc.) and
notifications sent through
:ref:\`propagate_notification()\<class_Node_method_propagate_notification\>\`
is affected by tree order. :ref:\`CanvasItem\<class_CanvasItem\>\` nodes
are also rendered in tree order. See also
:ref:\`process_priority\<class_Node_property_process_priority\>\`.

------------------------------------------------------------------------

\|void\| **notify_deferred_thread_group**(what:
:ref:\`int\<class_int\>\`)
:ref:\`🔗\<class_Node_method_notify_deferred_thread_group\>\`

Similar to
:ref:\`call_deferred_thread_group()\<class_Node_method_call_deferred_thread_group\>\`,
but for notifications.

------------------------------------------------------------------------

\|void\| **notify_thread_safe**(what: :ref:\`int\<class_int\>\`)
:ref:\`🔗\<class_Node_method_notify_thread_safe\>\`

Similar to
:ref:\`call_thread_safe()\<class_Node_method_call_thread_safe\>\`, but
for notifications.

------------------------------------------------------------------------

\|void\| **print_orphan_nodes**() \|static\|
:ref:\`🔗\<class_Node_method_print_orphan_nodes\>\`

Prints all orphan nodes (nodes outside the
:ref:\`SceneTree\<class_SceneTree\>\`). Useful for debugging.

**Note:** This method only works in debug builds. It does nothing in a
project exported in release mode.

------------------------------------------------------------------------

\|void\| **print_tree**() :ref:\`🔗\<class_Node_method_print_tree\>\`

Prints the node and its children to the console, recursively. The node
does not have to be inside the tree. This method outputs
:ref:\`NodePath\<class_NodePath\>\`s relative to this node, and is good
for copy/pasting into :ref:\`get_node()\<class_Node_method_get_node\>\`.
See also
:ref:\`print_tree_pretty()\<class_Node_method_print_tree_pretty\>\`.

May print, for example:

``` {.code .text .literal-block}

.
Menu
Menu/Label
Menu/Camera2D
SplashScreen
SplashScreen/Camera2D
```

------------------------------------------------------------------------

\|void\| **print_tree_pretty**()
:ref:\`🔗\<class_Node_method_print_tree_pretty\>\`

Prints the node and its children to the console, recursively. The node
does not have to be inside the tree. Similar to
:ref:\`print_tree()\<class_Node_method_print_tree\>\`, but the graphical
representation looks like what is displayed in the editor\'s Scene dock.
It is useful for inspecting larger trees.

May print, for example:

``` {.code .text .literal-block}

┖╴TheGame
   ┠╴Menu
   ┃  ┠╴Label
   ┃  ┖╴Camera2D
   ┖╴SplashScreen
      ┖╴Camera2D
```

------------------------------------------------------------------------

\|void\| **propagate_call**(method:
:ref:\`StringName\<class_StringName\>\`, args:
:ref:\`Array\<class_Array\>\` = \[\], parent_first:
:ref:\`bool\<class_bool\>\` = false)
:ref:\`🔗\<class_Node_method_propagate_call\>\`

Calls the given `method`{.docutils .literal} name, passing
`args`{.docutils .literal} as arguments, on this node and all of its
children, recursively.

If `parent_first`{.docutils .literal} is `true`{.docutils .literal}, the
method is called on this node first, then on all of its children. If
`false`{.docutils .literal}, the children\'s methods are called first.

------------------------------------------------------------------------

\|void\| **propagate_notification**(what: :ref:\`int\<class_int\>\`)
:ref:\`🔗\<class_Node_method_propagate_notification\>\`

Calls :ref:\`Object.notification()\<class_Object_method_notification\>\`
with `what`{.docutils .literal} on this node and all of its children,
recursively.

------------------------------------------------------------------------

\|void\| **queue_accessibility_update**()
:ref:\`🔗\<class_Node_method_queue_accessibility_update\>\`

Queues an accessibility information update for this node.

------------------------------------------------------------------------

\|void\| **queue_free**() :ref:\`🔗\<class_Node_method_queue_free\>\`

Queues this node to be deleted at the end of the current frame. When
deleted, all of its children are deleted as well, and all references to
the node and its children become invalid.

Unlike with :ref:\`Object.free()\<class_Object_method_free\>\`, the node
is not deleted instantly, and it can still be accessed before deletion.
It is also safe to call
:ref:\`queue_free()\<class_Node_method_queue_free\>\` multiple times.
Use
:ref:\`Object.is_queued_for_deletion()\<class_Object_method_is_queued_for_deletion\>\`
to check if the node will be deleted at the end of the frame.

**Note:** The node will only be freed after all other deferred calls are
finished. Using this method is not always the same as calling
:ref:\`Object.free()\<class_Object_method_free\>\` through
:ref:\`Object.call_deferred()\<class_Object_method_call_deferred\>\`.

------------------------------------------------------------------------

\|void\| **remove_child**(node: :ref:\`Node\<class_Node\>\`)
:ref:\`🔗\<class_Node_method_remove_child\>\`

Removes a child `node`{.docutils .literal}. The `node`{.docutils
.literal}, along with its children, are **not** deleted. To delete a
node, see :ref:\`queue_free()\<class_Node_method_queue_free\>\`.

**Note:** When this node is inside the tree, this method sets the
:ref:\`owner\<class_Node_property_owner\>\` of the removed
`node`{.docutils .literal} (or its descendants) to `null`{.docutils
.literal}, if their :ref:\`owner\<class_Node_property_owner\>\` is no
longer an ancestor (see
:ref:\`is_ancestor_of()\<class_Node_method_is_ancestor_of\>\`).

------------------------------------------------------------------------

\|void\| **remove_from_group**(group:
:ref:\`StringName\<class_StringName\>\`)
:ref:\`🔗\<class_Node_method_remove_from_group\>\`

Removes the node from the given `group`{.docutils .literal}. Does
nothing if the node is not in the `group`{.docutils .literal}. See also
notes in the description, and the
:ref:\`SceneTree\<class_SceneTree\>\`\'s group methods.

------------------------------------------------------------------------

\|void\| **reparent**(new_parent: :ref:\`Node\<class_Node\>\`,
keep_global_transform: :ref:\`bool\<class_bool\>\` = true)
:ref:\`🔗\<class_Node_method_reparent\>\`

Changes the parent of this **Node** to the `new_parent`{.docutils
.literal}. The node needs to already have a parent. The node\'s
:ref:\`owner\<class_Node_property_owner\>\` is preserved if its owner is
still reachable from the new location (i.e., the node is still a
descendant of the new parent after the operation).

If `keep_global_transform`{.docutils .literal} is `true`{.docutils
.literal}, the node\'s global transform will be preserved if supported.
:ref:\`Node2D\<class_Node2D\>\`, :ref:\`Node3D\<class_Node3D\>\` and
:ref:\`Control\<class_Control\>\` support this argument (but
:ref:\`Control\<class_Control\>\` keeps only position).

------------------------------------------------------------------------

\|void\| **replace_by**(node: :ref:\`Node\<class_Node\>\`, keep_groups:
:ref:\`bool\<class_bool\>\` = false)
:ref:\`🔗\<class_Node_method_replace_by\>\`

Replaces this node by the given `node`{.docutils .literal}. All children
of this node are moved to `node`{.docutils .literal}.

If `keep_groups`{.docutils .literal} is `true`{.docutils .literal}, the
`node`{.docutils .literal} is added to the same groups that the replaced
node is in (see
:ref:\`add_to_group()\<class_Node_method_add_to_group\>\`).

**Warning:** The replaced node is removed from the tree, but it is
**not** deleted. To prevent memory leaks, store a reference to the node
in a variable, or use
:ref:\`Object.free()\<class_Object_method_free\>\`.

------------------------------------------------------------------------

\|void\| **request_ready**()
:ref:\`🔗\<class_Node_method_request_ready\>\`

Requests :ref:\`_ready()\<class_Node_private_method__ready\>\` to be
called again the next time the node enters the tree. Does **not**
immediately call
:ref:\`_ready()\<class_Node_private_method__ready\>\`.

**Note:** This method only affects the current node. If the node\'s
children also need to request ready, this method needs to be called for
each one of them. When the node and its children enter the tree again,
the order of :ref:\`_ready()\<class_Node_private_method__ready\>\`
callbacks will be the same as normal.

------------------------------------------------------------------------

\|void\| **reset_physics_interpolation**()
:ref:\`🔗\<class_Node_method_reset_physics_interpolation\>\`

When physics interpolation is active, moving a node to a radically
different transform (such as placement within a level) can result in a
visible glitch as the object is rendered moving from the old to new
position over the physics tick.

That glitch can be prevented by calling this method, which temporarily
disables interpolation until the physics tick is complete.

The notification
:ref:\`NOTIFICATION_RESET_PHYSICS_INTERPOLATION\<class_Node_constant_NOTIFICATION_RESET_PHYSICS_INTERPOLATION\>\`
will be received by the node and all children recursively.

**Note:** This function should be called **after** moving the node,
rather than before.

------------------------------------------------------------------------

:ref:\`Error\<enum_@GlobalScope_Error\>\` **rpc**(method:
:ref:\`StringName\<class_StringName\>\`, \...) \|vararg\|
:ref:\`🔗\<class_Node_method_rpc\>\`

Sends a remote procedure call request for the given `method`{.docutils
.literal} to peers on the network (and locally), sending additional
arguments to the method called by the RPC. The call request will only be
received by nodes with the same :ref:\`NodePath\<class_NodePath\>\`,
including the exact same :ref:\`name\<class_Node_property_name\>\`.
Behavior depends on the RPC configuration for the given
`method`{.docutils .literal} (see
:ref:\`rpc_config()\<class_Node_method_rpc_config\>\` and
:ref:\`@GDScript.@rpc\<class_@GDScript_annotation_@rpc\>\`). By
default, methods are not exposed to RPCs.

May return :ref:\`@GlobalScope.OK\<class_@GlobalScope_constant_OK\>\`
if the call is successful,
:ref:\`@GlobalScope.ERR_INVALID_PARAMETER\<class_@GlobalScope_constant_ERR_INVALID_PARAMETER\>\`
if the arguments passed in the `method`{.docutils .literal} do not
match,
:ref:\`@GlobalScope.ERR_UNCONFIGURED\<class_@GlobalScope_constant_ERR_UNCONFIGURED\>\`
if the node\'s :ref:\`multiplayer\<class_Node_property_multiplayer\>\`
cannot be fetched (such as when the node is not inside the tree),
:ref:\`@GlobalScope.ERR_CONNECTION_ERROR\<class_@GlobalScope_constant_ERR_CONNECTION_ERROR\>\`
if :ref:\`multiplayer\<class_Node_property_multiplayer\>\`\'s connection
is not available.

**Note:** You can only safely use RPCs on clients after you received the
:ref:\`MultiplayerAPI.connected_to_server\<class_MultiplayerAPI_signal_connected_to_server\>\`
signal from the :ref:\`MultiplayerAPI\<class_MultiplayerAPI\>\`. You
also need to keep track of the connection state, either by the
:ref:\`MultiplayerAPI\<class_MultiplayerAPI\>\` signals like
:ref:\`MultiplayerAPI.server_disconnected\<class_MultiplayerAPI_signal_server_disconnected\>\`
or by checking
([`get_multiplayer().peer.get_connection_status()`{.docutils
.literal}](.pre)` == CONNECTION_CONNECTED`{.docutils .literal}).

------------------------------------------------------------------------

\|void\| **rpc_config**(method: :ref:\`StringName\<class_StringName\>\`,
config: :ref:\`Variant\<class_Variant\>\`)
:ref:\`🔗\<class_Node_method_rpc_config\>\`

Changes the RPC configuration for the given `method`{.docutils
.literal}. `config`{.docutils .literal} should either be
`null`{.docutils .literal} to disable the feature (as by default), or a
:ref:\`Dictionary\<class_Dictionary\>\` containing the following
entries:

- `rpc_mode`{.docutils .literal}: see
  :ref:\`RPCMode\<enum_MultiplayerAPI_RPCMode\>\`;
- `transfer_mode`{.docutils .literal}: see
  :ref:\`TransferMode\<enum_MultiplayerPeer_TransferMode\>\`;
- `call_local`{.docutils .literal}: if `true`{.docutils .literal}, the
  method will also be called locally;
- `channel`{.docutils .literal}: an :ref:\`int\<class_int\>\`
  representing the channel to send the RPC on.

**Note:** In GDScript, this method corresponds to the
:ref:\`@GDScript.@rpc\<class_@GDScript_annotation_@rpc\>\` annotation,
with various parameters passed (`@rpc(any)`{.docutils .literal},
`@rpc(authority)`{.docutils .literal}\...). See also the
:doc:\`high-level multiplayer
\<../tutorials/networking/high_level_multiplayer\>\` tutorial.

------------------------------------------------------------------------

:ref:\`Error\<enum_@GlobalScope_Error\>\` **rpc_id**(peer_id:
:ref:\`int\<class_int\>\`, method:
:ref:\`StringName\<class_StringName\>\`, \...) \|vararg\|
:ref:\`🔗\<class_Node_method_rpc_id\>\`

Sends a :ref:\`rpc()\<class_Node_method_rpc\>\` to a specific peer
identified by `peer_id`{.docutils .literal} (see
:ref:\`MultiplayerPeer.set_target_peer()\<class_MultiplayerPeer_method_set_target_peer\>\`).

May return :ref:\`@GlobalScope.OK\<class_@GlobalScope_constant_OK\>\`
if the call is successful,
:ref:\`@GlobalScope.ERR_INVALID_PARAMETER\<class_@GlobalScope_constant_ERR_INVALID_PARAMETER\>\`
if the arguments passed in the `method`{.docutils .literal} do not
match,
:ref:\`@GlobalScope.ERR_UNCONFIGURED\<class_@GlobalScope_constant_ERR_UNCONFIGURED\>\`
if the node\'s :ref:\`multiplayer\<class_Node_property_multiplayer\>\`
cannot be fetched (such as when the node is not inside the tree),
:ref:\`@GlobalScope.ERR_CONNECTION_ERROR\<class_@GlobalScope_constant_ERR_CONNECTION_ERROR\>\`
if :ref:\`multiplayer\<class_Node_property_multiplayer\>\`\'s connection
is not available.

------------------------------------------------------------------------

\|void\| **set_deferred_thread_group**(property:
:ref:\`StringName\<class_StringName\>\`, value:
:ref:\`Variant\<class_Variant\>\`)
:ref:\`🔗\<class_Node_method_set_deferred_thread_group\>\`

Similar to
:ref:\`call_deferred_thread_group()\<class_Node_method_call_deferred_thread_group\>\`,
but for setting properties.

------------------------------------------------------------------------

\|void\| **set_display_folded**(fold: :ref:\`bool\<class_bool\>\`)
:ref:\`🔗\<class_Node_method_set_display_folded\>\`

If set to `true`{.docutils .literal}, the node appears folded in the
Scene dock. As a result, all of its children are hidden. This method is
intended to be used in editor plugins and tools, but it also works in
release builds. See also
:ref:\`is_displayed_folded()\<class_Node_method_is_displayed_folded\>\`.

------------------------------------------------------------------------

\|void\| **set_editable_instance**(node: :ref:\`Node\<class_Node\>\`,
is_editable: :ref:\`bool\<class_bool\>\`)
:ref:\`🔗\<class_Node_method_set_editable_instance\>\`

Set to `true`{.docutils .literal} to allow all nodes owned by
`node`{.docutils .literal} to be available, and editable, in the Scene
dock, even if their :ref:\`owner\<class_Node_property_owner\>\` is not
the scene root. This method is intended to be used in editor plugins and
tools, but it also works in release builds. See also
:ref:\`is_editable_instance()\<class_Node_method_is_editable_instance\>\`.

------------------------------------------------------------------------

\|void\| **set_multiplayer_authority**(id: :ref:\`int\<class_int\>\`,
recursive: :ref:\`bool\<class_bool\>\` = true)
:ref:\`🔗\<class_Node_method_set_multiplayer_authority\>\`

Sets the node\'s multiplayer authority to the peer with the given peer
`id`{.docutils .literal}. The multiplayer authority is the peer that has
authority over the node on the network. Defaults to peer ID 1 (the
server). Useful in conjunction with
:ref:\`rpc_config()\<class_Node_method_rpc_config\>\` and the
:ref:\`MultiplayerAPI\<class_MultiplayerAPI\>\`.

If `recursive`{.docutils .literal} is `true`{.docutils .literal}, the
given peer is recursively set as the authority for all children of this
node.

**Warning:** This does **not** automatically replicate the new authority
to other peers. It is the developer\'s responsibility to do so. You may
replicate the new authority\'s information using
:ref:\`MultiplayerSpawner.spawn_function\<class_MultiplayerSpawner_property_spawn_function\>\`,
an RPC, or a
:ref:\`MultiplayerSynchronizer\<class_MultiplayerSynchronizer\>\`.
Furthermore, the parent\'s authority does **not** propagate to newly
added children.

------------------------------------------------------------------------

\|void\| **set_physics_process**(enable: :ref:\`bool\<class_bool\>\`)
:ref:\`🔗\<class_Node_method_set_physics_process\>\`

If set to `true`{.docutils .literal}, enables physics (fixed framerate)
processing. When a node is being processed, it will receive a
:ref:\`NOTIFICATION_PHYSICS_PROCESS\<class_Node_constant_NOTIFICATION_PHYSICS_PROCESS\>\`
at a fixed (usually 60 FPS, see
:ref:\`Engine.physics_ticks_per_second\<class_Engine_property_physics_ticks_per_second\>\`
to change) interval (and the
:ref:\`_physics_process()\<class_Node_private_method__physics_process\>\`
callback will be called if it exists).

**Note:** If
:ref:\`_physics_process()\<class_Node_private_method__physics_process\>\`
is overridden, this will be automatically enabled before
:ref:\`_ready()\<class_Node_private_method__ready\>\` is called.

------------------------------------------------------------------------

\|void\| **set_physics_process_internal**(enable:
:ref:\`bool\<class_bool\>\`)
:ref:\`🔗\<class_Node_method_set_physics_process_internal\>\`

If set to `true`{.docutils .literal}, enables internal physics for this
node. Internal physics processing happens in isolation from the normal
:ref:\`_physics_process()\<class_Node_private_method__physics_process\>\`
calls and is used by some nodes internally to guarantee proper
functioning even if the node is paused or physics processing is disabled
for scripting
(:ref:\`set_physics_process()\<class_Node_method_set_physics_process\>\`).

**Warning:** Built-in nodes rely on internal processing for their
internal logic. Disabling it is unsafe and may lead to unexpected
behavior. Use this method if you know what you are doing.

------------------------------------------------------------------------

\|void\| **set_process**(enable: :ref:\`bool\<class_bool\>\`)
:ref:\`🔗\<class_Node_method_set_process\>\`

If set to `true`{.docutils .literal}, enables processing. When a node is
being processed, it will receive a
:ref:\`NOTIFICATION_PROCESS\<class_Node_constant_NOTIFICATION_PROCESS\>\`
on every drawn frame (and the
:ref:\`_process()\<class_Node_private_method__process\>\` callback
will be called if it exists).

**Note:** If
:ref:\`_process()\<class_Node_private_method__process\>\` is
overridden, this will be automatically enabled before
:ref:\`_ready()\<class_Node_private_method__ready\>\` is called.

**Note:** This method only affects the
:ref:\`_process()\<class_Node_private_method__process\>\` callback,
i.e. it has no effect on other callbacks like
:ref:\`_physics_process()\<class_Node_private_method__physics_process\>\`.
If you want to disable all processing for the node, set
:ref:\`process_mode\<class_Node_property_process_mode\>\` to
:ref:\`PROCESS_MODE_DISABLED\<class_Node_constant_PROCESS_MODE_DISABLED\>\`.

------------------------------------------------------------------------

\|void\| **set_process_input**(enable: :ref:\`bool\<class_bool\>\`)
:ref:\`🔗\<class_Node_method_set_process_input\>\`

If set to `true`{.docutils .literal}, enables input processing.

**Note:** If :ref:\`_input()\<class_Node_private_method__input\>\` is
overridden, this will be automatically enabled before
:ref:\`_ready()\<class_Node_private_method__ready\>\` is called.
Input processing is also already enabled for GUI controls, such as
:ref:\`Button\<class_Button\>\` and :ref:\`TextEdit\<class_TextEdit\>\`.

------------------------------------------------------------------------

\|void\| **set_process_internal**(enable: :ref:\`bool\<class_bool\>\`)
:ref:\`🔗\<class_Node_method_set_process_internal\>\`

If set to `true`{.docutils .literal}, enables internal processing for
this node. Internal processing happens in isolation from the normal
:ref:\`_process()\<class_Node_private_method__process\>\` calls and
is used by some nodes internally to guarantee proper functioning even if
the node is paused or processing is disabled for scripting
(:ref:\`set_process()\<class_Node_method_set_process\>\`).

**Warning:** Built-in nodes rely on internal processing for their
internal logic. Disabling it is unsafe and may lead to unexpected
behavior. Use this method if you know what you are doing.

------------------------------------------------------------------------

\|void\| **set_process_shortcut_input**(enable:
:ref:\`bool\<class_bool\>\`)
:ref:\`🔗\<class_Node_method_set_process_shortcut_input\>\`

If set to `true`{.docutils .literal}, enables shortcut processing for
this node.

**Note:** If
:ref:\`_shortcut_input()\<class_Node_private_method__shortcut_input\>\`
is overridden, this will be automatically enabled before
:ref:\`_ready()\<class_Node_private_method__ready\>\` is called.

------------------------------------------------------------------------

\|void\| **set_process_unhandled_input**(enable:
:ref:\`bool\<class_bool\>\`)
:ref:\`🔗\<class_Node_method_set_process_unhandled_input\>\`

If set to `true`{.docutils .literal}, enables unhandled input
processing. It enables the node to receive all input that was not
previously handled (usually by a :ref:\`Control\<class_Control\>\`).

**Note:** If
:ref:\`_unhandled_input()\<class_Node_private_method__unhandled_input\>\`
is overridden, this will be automatically enabled before
:ref:\`_ready()\<class_Node_private_method__ready\>\` is called.
Unhandled input processing is also already enabled for GUI controls,
such as :ref:\`Button\<class_Button\>\` and
:ref:\`TextEdit\<class_TextEdit\>\`.

------------------------------------------------------------------------

\|void\| **set_process_unhandled_key_input**(enable:
:ref:\`bool\<class_bool\>\`)
:ref:\`🔗\<class_Node_method_set_process_unhandled_key_input\>\`

If set to `true`{.docutils .literal}, enables unhandled key input
processing.

**Note:** If
:ref:\`_unhandled_key_input()\<class_Node_private_method__unhandled_key_input\>\`
is overridden, this will be automatically enabled before
:ref:\`_ready()\<class_Node_private_method__ready\>\` is called.

------------------------------------------------------------------------

\|void\| **set_scene_instance_load_placeholder**(load_placeholder:
:ref:\`bool\<class_bool\>\`)
:ref:\`🔗\<class_Node_method_set_scene_instance_load_placeholder\>\`

If set to `true`{.docutils .literal}, the node becomes an
:ref:\`InstancePlaceholder\<class_InstancePlaceholder\>\` when packed
and instantiated from a :ref:\`PackedScene\<class_PackedScene\>\`. See
also
:ref:\`get_scene_instance_load_placeholder()\<class_Node_method_get_scene_instance_load_placeholder\>\`.

------------------------------------------------------------------------

\|void\| **set_thread_safe**(property:
:ref:\`StringName\<class_StringName\>\`, value:
:ref:\`Variant\<class_Variant\>\`)
:ref:\`🔗\<class_Node_method_set_thread_safe\>\`

Similar to
:ref:\`call_thread_safe()\<class_Node_method_call_thread_safe\>\`, but
for setting properties.

------------------------------------------------------------------------

\|void\| **set_translation_domain_inherited**()
:ref:\`🔗\<class_Node_method_set_translation_domain_inherited\>\`

Makes this node inherit the translation domain from its parent node. If
this node has no parent, the main translation domain will be used.

This is the default behavior for all nodes. Calling
:ref:\`Object.set_translation_domain()\<class_Object_method_set_translation_domain\>\`
disables this behavior.

------------------------------------------------------------------------

\|void\| **update_configuration_warnings**()
:ref:\`🔗\<class_Node_method_update_configuration_warnings\>\`

Refreshes the warnings displayed for this node in the Scene dock. Use
:ref:\`_get_configuration_warnings()\<class_Node_private_method__get_configuration_warnings\>\`
to customize the warning messages to display.
:::
::::::::::::
:::::::::::::
