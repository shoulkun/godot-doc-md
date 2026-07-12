::::::::::::::::: {#upgrading-from-godot-4-0-to-godot-4-1 .document}
[]{#doc-upgrading-to-godot-4-1}

# Upgrading from Godot 4.0 to Godot 4.1 {#upgrading-from-godot-4.0-to-godot-4.1 .title}

For most games and apps made with 4.0, it should be relatively safe to
migrate to 4.1. This page intends to cover everything you need to pay
attention to when migrating your project.

:::::::::::::: {#breaking-changes .section}
# Breaking changes

If you are migrating from 4.0 to 4.1, the breaking changes listed here
might affect you. Changes are grouped by areas/systems.

::: {.admonition .warning}
Warning

The GDExtension API completely breaks compatibility in 4.1, so it\'s not
included in the table below. See the
:ref:\`updating_your_gdextension_for_godot_4_1\` section for more
information.
:::

This article indicates whether each breaking change affects GDScript and
whether the C# breaking change is *binary compatible* or *source
compatible*:

- **Binary compatible** - Existing binaries will load and execute
  successfully without recompilation, and the runtime behavior won\'t
  change.
- **Source compatible** - Source code will compile successfully without
  changes when upgrading Godot.

::: {#core .section}
## Core

  ------------------------------------------------------------------------------------------------------------------------------------------------------------
  Change                                       GDScript     C# Binary    C# Source    Introduced
                                               Compatible   Compatible   Compatible   
  -------------------------------------------- ------------ ------------ ------------ ------------------------------------------------------------------------
  **Basis**                                                                            

  Method `looking_at`{.docutils .literal} adds \|✔️\|       \|✔️\|       \|✔️\|       [GH-76082](https://github.com/godotengine/godot/pull/76082){.reference
  a new `use_model_front`{.docutils .literal}                                         .external}
  optional parameter                                                                  

  **Object**                                                                           

  Method `get_meta_list`{.docutils .literal}   \|✔️\|       \|❌\|       \|❌\|       [GH-76418](https://github.com/godotengine/godot/pull/76418){.reference
  changes return type from                                                            .external}
  `PackedStringArray`{.docutils .literal} to                                          
  `Array[StringName]`{.docutils .literal}                                             

  **Transform3D**                                                                      

  Method `looking_at`{.docutils .literal} adds \|✔️\|       \|✔️\|       \|✔️\|       [GH-76082](https://github.com/godotengine/godot/pull/76082){.reference
  a new `use_model_front`{.docutils .literal}                                         .external}
  optional parameter                                                                  

  **UndoRedo**                                                                         

  Method `create_action`{.docutils .literal}   \|✔️\|       \|✔️ with    \|✔️\|       [GH-76688](https://github.com/godotengine/godot/pull/76688){.reference
  adds a new `backward_undo_ops`{.docutils                  compat\|                  .external}
  .literal} optional parameter                                                        

  **WorkerThreadPool**                                                                 

  Method `wait_for_task_completion`{.docutils  \|✔️\|       \|❌\|       \|✔️\|       [GH-77143](https://github.com/godotengine/godot/pull/77143){.reference
  .literal} changes return type from                                                  .external}
  `void`{.docutils .literal} to                                                       
  `Error`{.docutils .literal}                                                         
  ------------------------------------------------------------------------------------------------------------------------------------------------------------
:::

::: {#animation .section}
## Animation

  ------------------------------------------------------------------------------------------------------------------------------------------------------------
  Change                                       GDScript     C# Binary    C# Source    Introduced
                                               Compatible   Compatible   Compatible   
  -------------------------------------------- ------------ ------------ ------------ ------------------------------------------------------------------------
  **AnimationNode**                                                                    

  Method `_process`{.docutils .literal} adds a \|❌\|       \|❌\|       \|❌\|       [GH-75759](https://github.com/godotengine/godot/pull/75759){.reference
  new `test_only`{.docutils .literal}                                                 .external}
  parameter                                                                           

  Method `blend_input`{.docutils .literal}     \|✔️\|       \|✔️ with    \|✔️\|       [GH-75759](https://github.com/godotengine/godot/pull/75759){.reference
  adds a new `test_only`{.docutils .literal}                compat\|                  .external}
  optional parameter                                                                  

  Method `blend_node`{.docutils .literal} adds \|✔️\|       \|✔️ with    \|✔️\|       [GH-75759](https://github.com/godotengine/godot/pull/75759){.reference
  a new `test_only`{.docutils .literal}                     compat\|                  .external}
  optional parameter                                                                  

  **AnimationNodeStateMachinePlayback**                                                

  Method `get_travel_path`{.docutils .literal} \|✔️\|       \|❌\|       \|❌\|       [GH-76418](https://github.com/godotengine/godot/pull/76418){.reference
  changes return type from                                                            .external}
  `PackedStringArray`{.docutils .literal} to                                          
  `Array[StringName]`{.docutils .literal}                                             
  ------------------------------------------------------------------------------------------------------------------------------------------------------------
:::

::: {#d-nodes .section}
## 2D nodes

  ------------------------------------------------------------------------------------------------------------------------------------------------------------
  Change                                       GDScript     C# Binary    C# Source    Introduced
                                               Compatible   Compatible   Compatible   
  -------------------------------------------- ------------ ------------ ------------ ------------------------------------------------------------------------
  **PathFollow2D**                                                                     

  Property `lookahead`{.docutils .literal}     \|❌\|       \|❌\|       \|❌\|       [GH-72842](https://github.com/godotengine/godot/pull/72842){.reference
  removed                                                                             .external}
  ------------------------------------------------------------------------------------------------------------------------------------------------------------
:::

::: {#d-nodes-1 .section}
## 3D nodes

  ---------------------------------------------------------------------------------------------------------------------------------------------------------------
  Change                                          GDScript     C# Binary    C# Source    Introduced
                                                  Compatible   Compatible   Compatible   
  ----------------------------------------------- ------------ ------------ ------------ ------------------------------------------------------------------------
  **Geometry3D**                                                                          

  Method `segment_intersects_convex`{.docutils    \|✔️\|       \|✔️ with    \|❌\|       [GH-76418](https://github.com/godotengine/godot/pull/76418){.reference
  .literal} changes `planes`{.docutils .literal}               compat\|                  .external}
  parameter type from untyped `Array`{.docutils                                          
  .literal} to `Array[Plane]`{.docutils .literal}                                        

  **MeshInstance3D**                                                                      

  Method                                          \|✔️\|       \|✔️ with    \|✔️\|       [GH-72152](https://github.com/godotengine/godot/pull/72152){.reference
  `create_multiple_convex_collisions`{.docutils                compat\|                  .external}
  .literal} adds a new `settings`{.docutils                                              
  .literal} optional parameter                                                           

  **Node3D**                                                                              

  Method `look_at`{.docutils .literal} adds a new \|✔️\|       \|✔️ with    \|✔️\|       [GH-76082](https://github.com/godotengine/godot/pull/76082){.reference
  `use_model_front`{.docutils .literal} optional               compat\|                  .external}
  parameter                                                                              

  Method `look_at_from_position`{.docutils        \|✔️\|       \|✔️ with    \|✔️\|       [GH-76082](https://github.com/godotengine/godot/pull/76082){.reference
  .literal} adds a new                                         compat\|                  .external}
  `use_model_front`{.docutils .literal} optional                                         
  parameter                                                                              
  ---------------------------------------------------------------------------------------------------------------------------------------------------------------
:::

::: {#gui-nodes .section}
## GUI nodes

  ------------------------------------------------------------------------------------------------------------------------------------------------------------
  Change                                       GDScript     C# Binary    C# Source    Introduced
                                               Compatible   Compatible   Compatible   
  -------------------------------------------- ------------ ------------ ------------ ------------------------------------------------------------------------
  **CodeEdit**                                                                         

  Method                                       \|✔️\|       \|✔️ with    \|✔️\|       [GH-75746](https://github.com/godotengine/godot/pull/75746){.reference
  `add_code_completion_option`{.docutils                    compat\|                  .external}
  .literal} adds a new `location`{.docutils                                           
  .literal} optional parameter                                                        

  **RichTextLabel**                                                                    

  Method `push_list`{.docutils .literal} adds  \|✔️\|       \|✔️ with    \|✔️\|       [GH-75017](https://github.com/godotengine/godot/pull/75017){.reference
  a new `bullet`{.docutils .literal} optional               compat\|                  .external}
  parameter                                                                           

  Method `push_paragraph`{.docutils .literal}  \|✔️\|       \|✔️ with    \|✔️\|       [GH-75250](https://github.com/godotengine/godot/pull/75250){.reference
  adds a new `justification_flags`{.docutils                compat\|                  .external}
  .literal} optional parameter                                                        

  Method `push_paragraph`{.docutils .literal}  \|✔️\|       \|✔️ with    \|✔️\|       [GH-76401](https://github.com/godotengine/godot/pull/76401){.reference
  adds a new `tab_stops`{.docutils .literal}                compat\|                  .external}
  optional parameter                                                                  

  **Tree**                                                                             

  Method `edit_selected`{.docutils .literal}   \|✔️\|       \|✔️ with    \|✔️\|       [GH-76794](https://github.com/godotengine/godot/pull/76794){.reference
  adds a new `force_edit`{.docutils .literal}               compat\|                  .external}
  optional parameter                                                                  
  ------------------------------------------------------------------------------------------------------------------------------------------------------------
:::

::: {#physics .section}
## Physics

  ------------------------------------------------------------------------------------------------------------------------------------------------------------
  Change                                       GDScript     C# Binary    C# Source    Introduced
                                               Compatible   Compatible   Compatible   
  -------------------------------------------- ------------ ------------ ------------ ------------------------------------------------------------------------
  **Area2D**                                                                           

  Property `priority`{.docutils .literal}      \|❌\|       \|❌\|       \|❌\|       [GH-72749](https://github.com/godotengine/godot/pull/72749){.reference
  changes type from `float`{.docutils                                                 .external}
  .literal} to `int`{.docutils .literal}                                              

  **Area3D**                                                                           

  Property `priority`{.docutils .literal}      \|❌\|       \|❌\|       \|❌\|       [GH-72749](https://github.com/godotengine/godot/pull/72749){.reference
  changes type from `float`{.docutils                                                 .external}
  .literal} to `int`{.docutils .literal}                                              

  **PhysicsDirectSpaceState2D**                                                        

  Method `collide_shape`{.docutils .literal}   \|❌\|       \|❌\|       \|❌\|       [GH-75260](https://github.com/godotengine/godot/pull/75260){.reference
  changes return type from                                                            .external}
  `Array[PackedVector2Array]`{.docutils                                               
  .literal} to `Array[Vector2]`{.docutils                                             
  .literal}                                                                           

  **PhysicsDirectSpaceState3D**                                                        

  Method `collide_shape`{.docutils .literal}   \|❌\|       \|❌\|       \|❌\|       [GH-75260](https://github.com/godotengine/godot/pull/75260){.reference
  changes return type from                                                            .external}
  `Array[PackedVector3Array]`{.docutils                                               
  .literal} to `Array[Vector3]`{.docutils                                             
  .literal}                                                                           
  ------------------------------------------------------------------------------------------------------------------------------------------------------------
:::

::: {#rendering .section}
## Rendering

  --------------------------------------------------------------------------------------------------------------------------------------------------------------
  Change                                         GDScript     C# Binary    C# Source    Introduced
                                                 Compatible   Compatible   Compatible   
  ---------------------------------------------- ------------ ------------ ------------ ------------------------------------------------------------------------
  **RDShaderFile**                                                                       

  Method `get_version_list`{.docutils .literal}  \|✔️\|       \|❌\|       \|❌\|       [GH-76418](https://github.com/godotengine/godot/pull/76418){.reference
  changes return type from                                                              .external}
  `PackedStringArray`{.docutils .literal} to                                            
  `Array[StringName]`{.docutils .literal}                                               

  **RenderingDevice**                                                                    

  Method `draw_list_begin`{.docutils .literal}   \|✔️\|       \|✔️ with    \|❌\|       [GH-76418](https://github.com/godotengine/godot/pull/76418){.reference
  changes `storage_textures`{.docutils .literal}              compat\|                  .external}
  parameter type from untyped `Array`{.docutils                                         
  .literal} to `Array[RID]`{.docutils .literal}                                         

  **RenderingServer**                                                                    

  Method                                         \|✔️\|       \|❌\|       \|❌\|       [GH-76418](https://github.com/godotengine/godot/pull/76418){.reference
  `global_shader_parameter_get_list`{.docutils                                          .external}
  .literal} changes return type from                                                    
  `PackedStringArray`{.docutils .literal} to                                            
  `Array[StringName]`{.docutils .literal}                                               

  **SurfaceTool**                                                                        

  Method `add_triangle_fan`{.docutils .literal}  \|✔️\|       \|✔️ with    \|❌\|       [GH-76418](https://github.com/godotengine/godot/pull/76418){.reference
  changes `tangents`{.docutils .literal}                      compat\|                  .external}
  parameter type from untyped `Array`{.docutils                                         
  .literal} to `Array[Plane]`{.docutils                                                 
  .literal}                                                                             
  --------------------------------------------------------------------------------------------------------------------------------------------------------------
:::

::: {#navigation .section}
## Navigation

  --------------------------------------------------------------------------------------------------------------------------------------------------------------
  Change                                         GDScript     C# Binary    C# Source    Introduced
                                                 Compatible   Compatible   Compatible   
  ---------------------------------------------- ------------ ------------ ------------ ------------------------------------------------------------------------
  **NavigationAgent2D**                                                                  

  Method `set_velocity`{.docutils .literal}      \|✔️\|       \|❌\|       \|❌\|       [GH-69988](https://github.com/godotengine/godot/pull/69988){.reference
  replaced with `velocity`{.docutils .literal}                                          .external}
  property                                                                              

  Property `time_horizon`{.docutils .literal}    \|❌\|       \|❌\|       \|❌\|       [GH-69988](https://github.com/godotengine/godot/pull/69988){.reference
  split into `time_horizon_agents`{.docutils                                            .external}
  .literal} and                                                                         
  `time_horizon_obstacles`{.docutils .literal}                                          

  **NavigationAgent3D**                                                                  

  Property `agent_height_offset`{.docutils       \|❌\|       \|❌\|       \|❌\|       [GH-69988](https://github.com/godotengine/godot/pull/69988){.reference
  .literal} renamed to                                                                  .external}
  `path_height_offset`{.docutils .literal}                                              

  Property `ignore_y`{.docutils .literal}        \|❌\|       \|❌\|       \|❌\|       [GH-69988](https://github.com/godotengine/godot/pull/69988){.reference
  removed                                                                               .external}

  Method `set_velocity`{.docutils .literal}      \|✔️\|       \|❌\|       \|❌\|       [GH-69988](https://github.com/godotengine/godot/pull/69988){.reference
  replaced with `velocity`{.docutils .literal}                                          .external}
  property                                                                              

  Property `time_horizon`{.docutils .literal}    \|❌\|       \|❌\|       \|❌\|       [GH-69988](https://github.com/godotengine/godot/pull/69988){.reference
  split into `time_horizon_agents`{.docutils                                            .external}
  .literal} and                                                                         
  `time_horizon_obstacles`{.docutils .literal}                                          

  **NavigationObstacle2D**                                                               

  Property `estimate_radius`{.docutils .literal} \|❌\|       \|❌\|       \|❌\|       [GH-69988](https://github.com/godotengine/godot/pull/69988){.reference
  removed                                                                               .external}

  Method `get_rid`{.docutils .literal} renamed   \|❌\|       \|❌\|       \|❌\|       [GH-69988](https://github.com/godotengine/godot/pull/69988){.reference
  to `get_agent_rid`{.docutils .literal}                                                .external}

  **NavigationObstacle3D**                                                               

  Property `estimate_radius`{.docutils .literal} \|❌\|       \|❌\|       \|❌\|       [GH-69988](https://github.com/godotengine/godot/pull/69988){.reference
  removed                                                                               .external}

  Method `get_rid`{.docutils .literal} renamed   \|❌\|       \|❌\|       \|❌\|       [GH-69988](https://github.com/godotengine/godot/pull/69988){.reference
  to `get_agent_rid`{.docutils .literal}                                                .external}

  **NavigationServer2D**                                                                 

  Method `agent_set_callback`{.docutils          \|❌\|       \|❌\|       \|❌\|       [GH-69988](https://github.com/godotengine/godot/pull/69988){.reference
  .literal} renamed to                                                                  .external}
  `agent_set_avoidance_callback`{.docutils                                              
  .literal}                                                                             

  Method `agent_set_target_velocity`{.docutils   \|❌\|       \|❌\|       \|❌\|       [GH-69988](https://github.com/godotengine/godot/pull/69988){.reference
  .literal} removed                                                                     .external}

  Method `agent_set_time_horizon`{.docutils      \|❌\|       \|❌\|       \|❌\|       [GH-69988](https://github.com/godotengine/godot/pull/69988){.reference
  .literal} split into                                                                  .external}
  `agent_set_time_horizon_agents`{.docutils                                             
  .literal} and                                                                         
  `agent_set_time_horizon_obstacles`{.docutils                                          
  .literal}                                                                             

  **NavigationServer3D**                                                                 

  Method `agent_set_callback`{.docutils          \|❌\|       \|❌\|       \|❌\|       [GH-69988](https://github.com/godotengine/godot/pull/69988){.reference
  .literal} renamed to                                                                  .external}
  `agent_set_avoidance_callback`{.docutils                                              
  .literal}                                                                             

  Method `agent_set_target_velocity`{.docutils   \|❌\|       \|❌\|       \|❌\|       [GH-69988](https://github.com/godotengine/godot/pull/69988){.reference
  .literal} removed                                                                     .external}

  Method `agent_set_time_horizon`{.docutils      \|❌\|       \|❌\|       \|❌\|       [GH-69988](https://github.com/godotengine/godot/pull/69988){.reference
  .literal} split into                                                                  .external}
  `agent_set_time_horizon_agents`{.docutils                                             
  .literal} and                                                                         
  `agent_set_time_horizon_obstacles`{.docutils                                          
  .literal}                                                                             
  --------------------------------------------------------------------------------------------------------------------------------------------------------------
:::

::: {#networking .section}
## Networking

  ------------------------------------------------------------------------------------------------------------------------------------------------------------
  Change                                       GDScript     C# Binary    C# Source    Introduced
                                               Compatible   Compatible   Compatible   
  -------------------------------------------- ------------ ------------ ------------ ------------------------------------------------------------------------
  **WebRTCPeerConnectionExtension**                                                    

  Method `_create_data_channel`{.docutils      \|✔️\|       \|❌\|       \|✔️\|       [GH-78237](https://github.com/godotengine/godot/pull/78237){.reference
  .literal} changes return type from                                                  .external}
  `Object`{.docutils .literal} to                                                     
  `WebRTCDataChannel`{.docutils .literal}                                             
  ------------------------------------------------------------------------------------------------------------------------------------------------------------
:::

::: {#editor-plugins .section}
## Editor plugins

  ------------------------------------------------------------------------------------------------------------------------------------------------------------
  Change                                       GDScript     C# Binary    C# Source    Introduced
                                               Compatible   Compatible   Compatible   
  -------------------------------------------- ------------ ------------ ------------ ------------------------------------------------------------------------
  **AnimationTrackEditPlugin**                                                         

  Type `AnimationTrackEditPlugin`{.docutils    \|❌\|       \|❌\|       \|❌\|       [GH-76413](https://github.com/godotengine/godot/pull/76413){.reference
  .literal} removed                                                                   .external}

  **EditorInterface**                                                                  

  Type `EditorInterface`{.docutils .literal}   \|✔️\|       \|❌\|       \|❌\|       [GH-76176](https://github.com/godotengine/godot/pull/76176){.reference
  changes inheritance from `Node`{.docutils                                           .external}
  .literal} to `Object`{.docutils .literal}                                           

  Method `set_movie_maker_enabled`{.docutils   \|✔️\|       \|❌\|       \|❌\|       [GH-76176](https://github.com/godotengine/godot/pull/76176){.reference
  .literal} replaced with                                                             .external}
  `movie_maker_enabled`{.docutils .literal}                                           
  property                                                                            

  Method `is_movie_maker_enabled`{.docutils    \|✔️\|       \|❌\|       \|❌\|       [GH-76176](https://github.com/godotengine/godot/pull/76176){.reference
  .literal} replaced with                                                             .external}
  `movie_maker_enabled`{.docutils .literal}                                           
  property                                                                            

  **EditorResourcePreviewGenerator**                                                   

  Method `_generate`{.docutils .literal} adds  \|❌\|       \|❌\|       \|❌\|       [GH-64628](https://github.com/godotengine/godot/pull/64628){.reference
  a new `metadata`{.docutils .literal}                                                .external}
  parameter                                                                           

  Method `_generate_from_path`{.docutils       \|❌\|       \|❌\|       \|❌\|       [GH-64628](https://github.com/godotengine/godot/pull/64628){.reference
  .literal} adds a new `metadata`{.docutils                                           .external}
  .literal} parameter                                                                 

  **EditorUndoRedoManager**                                                            

  Method `create_action`{.docutils .literal}   \|✔️\|       \|✔️ with    \|✔️\|       [GH-76688](https://github.com/godotengine/godot/pull/76688){.reference
  adds a new `backward_undo_ops`{.docutils                  compat\|                  .external}
  .literal} optional parameter                                                        
  ------------------------------------------------------------------------------------------------------------------------------------------------------------
:::
::::::::::::::

::: {#behavior-changes .section}
# Behavior changes

In 4.1, some behavior changes have been introduced, which might require
you to adjust your project.

  ---------------------------------------------------------------------------------------------------------------------------------------------------
  Change                                                                     Introduced
  -------------------------------------------------------------------------- ------------------------------------------------------------------------
  **SubViewportContainer**                                                    

  When input events should reach SubViewports and their children,            [GH-57894](https://github.com/godotengine/godot/pull/57894){.reference
  `SubViewportContainer.mouse_filter`{.docutils .literal} now needs to be    .external}
  `MOUSE_FILTER_STOP`{.docutils .literal} or `MOUSE_FILTER_PASS`{.docutils   
  .literal}. See                                                             
  [GH-79271](https://github.com/godotengine/godot/issues/79271){.reference   
  .external} for details.                                                    

  Multiple layered `SubViewportContainer`{.docutils .literal} nodes, that    [GH-57894](https://github.com/godotengine/godot/pull/57894){.reference
  should all receive mouse input events, now need to be replaced by          .external}
  `Area2D`{.docutils .literal} nodes. See                                    
  [GH-79128](https://github.com/godotengine/godot/issues/79128){.reference   
  .external} for details.                                                    

  **Viewport**                                                                

  `Viewport`{.docutils .literal} nodes, that have Physics Picking enabled,   [GH-77595](https://github.com/godotengine/godot/pull/77595){.reference
  now automatically set InputEvents as handled. See                          .external}
  [GH-79897](https://github.com/godotengine/godot/issues/79897){.reference   
  .external} for workarounds.                                                
  ---------------------------------------------------------------------------------------------------------------------------------------------------
:::

::: {#updating-your-gdextension-for-4-1 .section}
[]{#updating-your-gdextension-for-godot-4-1}

# Updating your GDExtension for 4.1

In order to fix a serious bug, in Godot 4.1 we had to break binary
compatibility in a big way and source compatibility in a small way.

This means that GDExtensions made for Godot 4.0 will need to be
recompiled for Godot 4.1 (using the `4.1`{.docutils .literal} branch of
godot-cpp), with a small change to their source code.

In Godot 4.0, your \"entry_symbol\" function looks something like this:

``` {.code .cpp .literal-block}

GDExtensionBool GDE_EXPORT example_library_init(const GDExtensionInterface *p_interface, const GDExtensionClassLibraryPtr p_library, GDExtensionInitialization *r_initialization) {
    godot::GDExtensionBinding::InitObject init_obj(p_interface, p_library, r_initialization);

    init_obj.register_initializer(initialize_example_module);
    init_obj.register_terminator(uninitialize_example_module);
    init_obj.set_minimum_library_initialization_level(MODULE_INITIALIZATION_LEVEL_SCENE);

    return init_obj.init();
}
```

However, for Godot 4.1, it should look like:

``` {.code .cpp .literal-block}

GDExtensionBool GDE_EXPORT example_library_init(GDExtensionInterfaceGetProcAddress p_get_proc_address, const GDExtensionClassLibraryPtr p_library, GDExtensionInitialization *r_initialization) {
    godot::GDExtensionBinding::InitObject init_obj(p_get_proc_address, p_library, r_initialization);

    init_obj.register_initializer(initialize_example_module);
    init_obj.register_terminator(uninitialize_example_module);
    init_obj.set_minimum_library_initialization_level(MODULE_INITIALIZATION_LEVEL_SCENE);

    return init_obj.init();
}
```

There are two small changes:

1.  The first argument changes from
    `const GDExtensionInterface *p_interface`{.docutils .literal} to
    `GDExtensionInterfaceGetProcAddress p_get_proc_address`{.docutils
    .literal}
2.  The constructor for the init_obj variable now receives
    `p_get_proc_address`{.docutils .literal} as its first parameter

You also need to add an extra `compatibility_minimum`{.docutils
.literal} line to your `.gdextension`{.docutils .literal} file, so that
it looks something like:

``` literal-block

[configuration]

entry_symbol = "example_library_init"
compatibility_minimum = 4.1
```

This lets Godot know that your GDExtension has been updated and is safe
to load in Godot 4.1.
:::
:::::::::::::::::
