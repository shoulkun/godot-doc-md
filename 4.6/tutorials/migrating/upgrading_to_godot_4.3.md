::::::::::::::::::::::::::::::::::::::::: {#upgrading-from-godot-4-2-to-godot-4-3 .document}
[]{#doc-upgrading-to-godot-4-3}

# Upgrading from Godot 4.2 to Godot 4.3 {#upgrading-from-godot-4.2-to-godot-4.3 .title}

For most games and apps made with 4.2 it should be relatively safe to
migrate to 4.3. This page intends to cover everything you need to pay
attention to when migrating your project.

:::::::::::::::::: {#breaking-changes .section}
# Breaking changes

If you are migrating from 4.2 to 4.3, the breaking changes listed here
might affect you. Changes are grouped by areas/systems.

This article indicates whether each breaking change affects GDScript and
whether the C# breaking change is *binary compatible* or *source
compatible*:

- **Binary compatible** - Existing binaries will load and execute
  successfully without recompilation, and the runtime behavior won\'t
  change.
- **Source compatible** - Source code will compile successfully without
  changes when upgrading Godot.

::: {#gdextension .section}
## GDExtension

  ------------------------------------------------------------------------------------------------------------------------------------------------------------
  Change                                       GDScript     C# Binary    C# Source    Introduced
                                               Compatible   Compatible   Compatible   
  -------------------------------------------- ------------ ------------ ------------ ------------------------------------------------------------------------
  **GDExtension**                                                                      

  Method `close_library`{.docutils .literal}   \|❌\|       \|❌\|       \|❌\|       [GH-88418](https://github.com/godotengine/godot/pull/88418){.reference
  removed                                                                             .external}

  Method `initialize_library`{.docutils        \|❌\|       \|❌\|       \|❌\|       [GH-88418](https://github.com/godotengine/godot/pull/88418){.reference
  .literal} removed                                                                   .external}

  Method `open_library`{.docutils .literal}    \|❌\|       \|❌\|       \|❌\|       [GH-88418](https://github.com/godotengine/godot/pull/88418){.reference
  removed                                                                             .external}
  ------------------------------------------------------------------------------------------------------------------------------------------------------------

Since it was basically impossible to use these methods in any useful
way, these methods have been removed. Use
[`GDExtensionManager::load_extension`{.docutils .literal}](.pre) and
[`GDExtensionManager::unload_extension`{.docutils .literal}](.pre)
instead to correctly load and unload a GDExtension.
:::

::: {#animation .section}
## Animation

  ------------------------------------------------------------------------------------------------------------------------------------------------------------
  Change                                       GDScript     C# Binary    C# Source    Introduced
                                               Compatible   Compatible   Compatible   
  -------------------------------------------- ------------ ------------ ------------ ------------------------------------------------------------------------
  **Animation**                                                                        

  Method                                       \|✔️\|       \|✔️ with    \|✔️\|       [GH-86629](https://github.com/godotengine/godot/pull/86629){.reference
  `position_track_interpolate`{.docutils                    compat\|                  .external}
  .literal} adds a new `backward`{.docutils                                           
  .literal} optional parameter                                                        

  Method                                       \|✔️\|       \|✔️ with    \|✔️\|       [GH-86629](https://github.com/godotengine/godot/pull/86629){.reference
  `rotation_track_interpolate`{.docutils                    compat\|                  .external}
  .literal} adds a new `backward`{.docutils                                           
  .literal} optional parameter                                                        

  Method `scale_track_interpolate`{.docutils   \|✔️\|       \|✔️ with    \|✔️\|       [GH-86629](https://github.com/godotengine/godot/pull/86629){.reference
  .literal} adds a new `backward`{.docutils                 compat\|                  .external}
  .literal} optional parameter                                                        

  Method                                       \|✔️\|       \|✔️ with    \|✔️\|       [GH-86629](https://github.com/godotengine/godot/pull/86629){.reference
  `blend_shape_track_interpolate`{.docutils                 compat\|                  .external}
  .literal} adds a new `backward`{.docutils                                           
  .literal} optional parameter                                                        

  Method `value_track_interpolate`{.docutils   \|✔️\|       \|✔️ with    \|✔️\|       [GH-86629](https://github.com/godotengine/godot/pull/86629){.reference
  .literal} adds a new `backward`{.docutils                 compat\|                  .external}
  .literal} optional parameter                                                        

  Method `track_find_key`{.docutils .literal}  \|✔️\|       \|✔️ with    \|✔️\|       [GH-86661](https://github.com/godotengine/godot/pull/86661){.reference
  adds a new `limit`{.docutils .literal}                    compat\|                  .external}
  optional parameter                                                                  

  Method `track_find_key`{.docutils .literal}  \|✔️\|       \|✔️ with    \|✔️\|       [GH-92861](https://github.com/godotengine/godot/pull/92861){.reference
  adds a new `backward`{.docutils .literal}                 compat\|                  .external}
  optional parameter                                                                  

  **AnimationMixer**                                                                   

  Method `_post_process_key_value`{.docutils   \|✔️\|       \|❌\|       \|❌\|       [GH-86687](https://github.com/godotengine/godot/pull/86687){.reference
  .literal} changes `object`{.docutils                                                .external}
  .literal} parameter type from                                                       
  `Object`{.docutils .literal} to                                                     
  `uint64`{.docutils .literal}                                                        

  **Skeleton3D**                                                                       

  Method `add_bone`{.docutils .literal}        \|✔️\|       \|❌\|       \|✔️\|       [GH-88791](https://github.com/godotengine/godot/pull/88791){.reference
  changes return type from `void`{.docutils                                           .external}
  .literal} to `int32`{.docutils .literal}                                            

  Signal `bone_pose_changed`{.docutils         \|❌\|       \|❌\|       \|❌\|       [GH-90575](https://github.com/godotengine/godot/pull/90575){.reference
  .literal} replaced by                                                               .external}
  `skeleton_updated`{.docutils .literal}                                              

  **BoneAttachment3D**                                                                 

  Method `on_bone_pose_update`{.docutils       \|✔️\|       \|✔️ with    \|✔️ with    [GH-90575](https://github.com/godotengine/godot/pull/90575){.reference
  .literal} replaced by                                     compat\|     compat\|     .external}
  `on_skeleton_update`{.docutils .literal}                                            
  ------------------------------------------------------------------------------------------------------------------------------------------------------------
:::

::: {#gui-nodes .section}
## GUI nodes

  ------------------------------------------------------------------------------------------------------------------------------------------------------------
  Change                                       GDScript     C# Binary    C# Source    Introduced
                                               Compatible   Compatible   Compatible   
  -------------------------------------------- ------------ ------------ ------------ ------------------------------------------------------------------------
  **AcceptDialog**                                                                     

  Method `register_text_enter`{.docutils       \|✔️\|       \|✔️ with    \|✔️ with    [GH-89419](https://github.com/godotengine/godot/pull/89419){.reference
  .literal} changes parameter                               compat\|     compat\|     .external}
  `line_edit`{.docutils .literal} type from                                           
  `Control`{.docutils .literal} to                                                    
  `LineEdit`{.docutils .literal}                                                      

  Method `remove_button`{.docutils .literal}   \|✔️\|       \|✔️ with    \|✔️ with    [GH-89419](https://github.com/godotengine/godot/pull/89419){.reference
  changes parameter `button`{.docutils                      compat\|     compat\|     .external}
  .literal} type from `Control`{.docutils                                             
  .literal} to `Button`{.docutils .literal}                                           
  ------------------------------------------------------------------------------------------------------------------------------------------------------------
:::

:::: {#physics .section}
## Physics

  ------------------------------------------------------------------------------------------------------------------------------------------------------------
  Change                                       GDScript     C# Binary    C# Source    Introduced
                                               Compatible   Compatible   Compatible   
  -------------------------------------------- ------------ ------------ ------------ ------------------------------------------------------------------------
  **PhysicsShapeQueryParameters3D**                                                    

  Property `motion`{.docutils .literal}        \|❌\|       \|❌\|       \|❌\|       [GH-85393](https://github.com/godotengine/godot/pull/85393){.reference
  changes type from `Vector2`{.docutils                                               .external}
  .literal} to `Vector3`{.docutils .literal}                                          
  ------------------------------------------------------------------------------------------------------------------------------------------------------------

::: {.admonition .note}
Note

In C#, the enum `PhysicsServer3D.G6DofJointAxisFlag`{.docutils .literal}
breaks compatibility because of the way the bindings generator detects
the enum prefix. New members were added in
[GH-89851](https://github.com/godotengine/godot/pull/89851){.reference
.external} to the enum that caused the enum members to be renamed.
:::
::::

::::: {#rendering .section}
## Rendering

  --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------
  Change                                                           GDScript     C# Binary    C# Source    Introduced
                                                                   Compatible   Compatible   Compatible   
  ---------------------------------------------------------------- ------------ ------------ ------------ ------------------------------------------------------------------------
  **RenderingDevice**                                                                                      

  Enum field `FinalAction.FINAL_ACTION_CONTINUE`{.docutils         \|✔️\|       \|❌\|       \|❌\|       [GH-84976](https://github.com/godotengine/godot/pull/84976){.reference
  .literal} changes value from `2`{.docutils .literal} to                                                 .external}
  `0`{.docutils .literal}                                                                                 

  Enum field `InitialAction.INITIAL_ACTION_CLEAR`{.docutils        \|✔️\|       \|❌\|       \|❌\|       [GH-84976](https://github.com/godotengine/godot/pull/84976){.reference
  .literal} changes value from `0`{.docutils .literal} to                                                 .external}
  `1`{.docutils .literal}                                                                                 

  Enum field                                                       \|✔️\|       \|❌\|       \|❌\|       [GH-84976](https://github.com/godotengine/godot/pull/84976){.reference
  `InitialAction.INITIAL_ACTION_CLEAR_REGION_CONTINUE`{.docutils                                          .external}
  .literal} changes value from `2`{.docutils .literal} to                                                 
  `1`{.docutils .literal}                                                                                 

  Enum field `InitialAction.INITIAL_ACTION_CONTINUE`{.docutils     \|✔️\|       \|❌\|       \|❌\|       [GH-84976](https://github.com/godotengine/godot/pull/84976){.reference
  .literal} changes value from `5`{.docutils .literal} to                                                 .external}
  `0`{.docutils .literal}                                                                                 

  Enum field `InitialAction.INITIAL_ACTION_DROP`{.docutils         \|✔️\|       \|❌\|       \|❌\|       [GH-84976](https://github.com/godotengine/godot/pull/84976){.reference
  .literal} changes value from `4`{.docutils .literal} to                                                 .external}
  `2`{.docutils .literal}                                                                                 

  Enum field `InitialAction.INITIAL_ACTION_KEEP`{.docutils         \|✔️\|       \|❌\|       \|❌\|       [GH-84976](https://github.com/godotengine/godot/pull/84976){.reference
  .literal} changes value from `3`{.docutils .literal} to                                                 .external}
  `0`{.docutils .literal}                                                                                 

  Method `buffer_clear`{.docutils .literal} removes                \|✔️\|       \|✔️ with    \|✔️ with    [GH-84976](https://github.com/godotengine/godot/pull/84976){.reference
  `post_barrier`{.docutils .literal} parameter                                  compat\|     compat\|     .external}

  Method `buffer_update`{.docutils .literal} removes               \|✔️\|       \|✔️ with    \|✔️ with    [GH-84976](https://github.com/godotengine/godot/pull/84976){.reference
  `post_barrier`{.docutils .literal} parameter                                  compat\|     compat\|     .external}

  Method `compute_list_begin`{.docutils .literal} removes          \|✔️\|       \|✔️ with    \|✔️ with    [GH-84976](https://github.com/godotengine/godot/pull/84976){.reference
  `allow_draw_overlap`{.docutils .literal} parameter                            compat\|     compat\|     .external}

  Method `compute_list_end`{.docutils .literal} removes            \|✔️\|       \|✔️ with    \|✔️ with    [GH-84976](https://github.com/godotengine/godot/pull/84976){.reference
  `post_barrier`{.docutils .literal} parameter                                  compat\|     compat\|     .external}

  Method `draw_list_begin`{.docutils .literal} removes             \|✔️\|       \|✔️ with    \|✔️ with    [GH-84976](https://github.com/godotengine/godot/pull/84976){.reference
  `storage_textures`{.docutils .literal} parameter                              compat\|     compat\|     .external}

  Method `draw_list_end`{.docutils .literal} removes               \|✔️\|       \|✔️ with    \|✔️ with    [GH-84976](https://github.com/godotengine/godot/pull/84976){.reference
  `post_barrier`{.docutils .literal} parameter                                  compat\|     compat\|     .external}

  Method `texture_clear`{.docutils .literal} removes               \|✔️\|       \|✔️ with    \|✔️ with    [GH-84976](https://github.com/godotengine/godot/pull/84976){.reference
  `post_barrier`{.docutils .literal} parameter                                  compat\|     compat\|     .external}

  Method `texture_copy`{.docutils .literal} removes                \|✔️\|       \|✔️ with    \|✔️ with    [GH-84976](https://github.com/godotengine/godot/pull/84976){.reference
  `post_barrier`{.docutils .literal} parameter                                  compat\|     compat\|     .external}

  Method `texture_resolve_multisample`{.docutils .literal} removes \|✔️\|       \|✔️ with    \|✔️ with    [GH-84976](https://github.com/godotengine/godot/pull/84976){.reference
  `post_barrier`{.docutils .literal} parameter                                  compat\|     compat\|     .external}

  Method `texture_update`{.docutils .literal} removes              \|✔️\|       \|✔️ with    \|✔️ with    [GH-84976](https://github.com/godotengine/godot/pull/84976){.reference
  `post_barrier`{.docutils .literal} parameter                                  compat\|     compat\|     .external}

  **RenderingServer**                                                                                      

  Method `environment_set_fog`{.docutils .literal} adds a new      \|✔️\|       \|✔️ with    \|✔️\|       [GH-84792](https://github.com/godotengine/godot/pull/84792){.reference
  `fog_mode`{.docutils .literal} optional parameter                             compat\|                  .external}

  **RenderSceneBuffersRD**                                                                                 

  Method `get_color_layer`{.docutils .literal} adds a new          \|✔️\|       \|✔️ with    \|✔️\|       [GH-80214](https://github.com/godotengine/godot/pull/80214){.reference
  `msaa`{.docutils .literal} optional parameter                                 compat\|                  .external}

  Method `get_depth_layer`{.docutils .literal} adds a new          \|✔️\|       \|✔️ with    \|✔️\|       [GH-80214](https://github.com/godotengine/godot/pull/80214){.reference
  `msaa`{.docutils .literal} optional parameter                                 compat\|                  .external}

  Method `get_velocity_layer`{.docutils .literal} adds a new       \|✔️\|       \|✔️ with    \|✔️\|       [GH-80214](https://github.com/godotengine/godot/pull/80214){.reference
  `msaa`{.docutils .literal} optional parameter                                 compat\|                  .external}

  Method `get_color_texture`{.docutils .literal} adds a new        \|✔️\|       \|✔️ with    \|✔️\|       [GH-80214](https://github.com/godotengine/godot/pull/80214){.reference
  `msaa`{.docutils .literal} optional parameter                                 compat\|                  .external}

  Method `get_depth_texture`{.docutils .literal} adds a new        \|✔️\|       \|✔️ with    \|✔️\|       [GH-80214](https://github.com/godotengine/godot/pull/80214){.reference
  `msaa`{.docutils .literal} optional parameter                                 compat\|                  .external}

  Method `get_velocity_texture`{.docutils .literal} adds a new     \|✔️\|       \|✔️ with    \|✔️\|       [GH-80214](https://github.com/godotengine/godot/pull/80214){.reference
  `msaa`{.docutils .literal} optional parameter                                 compat\|                  .external}
  --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------

::: {.admonition .note}
Note

While the values of the enum fields in
`RenderingDevice.InitialAction`{.docutils .literal} and
`RenderingDevice.FinalAction`{.docutils .literal} changed, the only
method that consumed them (`draw_list_begin`{.docutils .literal}) added
a compatibility method which supports the old values. So in practice it
doesn\'t break compatibility.
:::

::: {.admonition .note}
Note

In C#, the enum `RenderingDevice.DriverResource`{.docutils .literal}
breaks compatibility because of the way the bindings generator detects
the enum prefix. New members were added in
[GH-83452](https://github.com/godotengine/godot/pull/83452){.reference
.external} to the enum that caused the enum members to be renamed.
:::
:::::

::: {#text .section}
## Text

  ------------------------------------------------------------------------------------------------------------------------------------------------------------
  Change                                       GDScript     C# Binary    C# Source    Introduced
                                               Compatible   Compatible   Compatible   
  -------------------------------------------- ------------ ------------ ------------ ------------------------------------------------------------------------
  **Font**                                                                             

  Method `find_variation`{.docutils .literal}  \|✔️\|       \|✔️ with    \|✔️\|       [GH-87668](https://github.com/godotengine/godot/pull/87668){.reference
  adds a new `baseline_offset`{.docutils                    compat\|                  .external}
  .literal} optional parameter                                                        

  **RichTextLabel**                                                                    

  Method `push_meta`{.docutils .literal} adds  \|✔️\|       \|✔️ with    \|✔️\|       [GH-89024](https://github.com/godotengine/godot/pull/89024){.reference
  a new `underline_mode`{.docutils .literal}                compat\|                  .external}
  optional parameter                                                                  

  **TextServer**                                                                       

  Method                                       \|✔️\|       \|✔️ with    \|✔️\|       [GH-90732](https://github.com/godotengine/godot/pull/90732){.reference
  `shaped_text_get_word_breaks`{.docutils                   compat\|                  .external}
  .literal} adds a new optional                                                       
  `skip_grapheme_flags`{.docutils .literal}                                           
  parameter                                                                           

  **TextServerExtension**                                                              

  Method                                       \|❌\|       \|❌\|       \|❌\|       [GH-90732](https://github.com/godotengine/godot/pull/90732){.reference
  `_shaped_text_get_word_breaks`{.docutils                                            .external}
  .literal} adds a new                                                                
  `skip_grapheme_flags`{.docutils .literal}                                           
  parameter                                                                           
  ------------------------------------------------------------------------------------------------------------------------------------------------------------
:::

::: {#audio .section}
## Audio

  ------------------------------------------------------------------------------------------------------------------------------------------------------------
  Change                                       GDScript     C# Binary    C# Source    Introduced
                                               Compatible   Compatible   Compatible   
  -------------------------------------------- ------------ ------------ ------------ ------------------------------------------------------------------------
  **AudioStreamPlaybackPolyphonic**                                                    

  Method `play_stream`{.docutils .literal}     \|✔️\|       \|✔️ with    \|✔️\|       [GH-91382](https://github.com/godotengine/godot/pull/91382){.reference
  adds new `playback_type`{.docutils                        compat\|                  .external}
  .literal}, and `bus`{.docutils .literal}                                            
  optional parameters                                                                 
  ------------------------------------------------------------------------------------------------------------------------------------------------------------
:::

:::: {#navigation .section}
## Navigation

  ------------------------------------------------------------------------------------------------------------------------------------------------------------
  Change                                       GDScript     C# Binary    C# Source    Introduced
                                               Compatible   Compatible   Compatible   
  -------------------------------------------- ------------ ------------ ------------ ------------------------------------------------------------------------
  **AStar2D**                                                                          

  Method `get_id_path`{.docutils .literal}     \|✔️\|       \|✔️ with    \|✔️\|       [GH-88047](https://github.com/godotengine/godot/pull/88047){.reference
  adds new `allow_partial_path`{.docutils                   compat\|                  .external}
  .literal} optional parameter                                                        

  Method `get_point_path`{.docutils .literal}  \|✔️\|       \|✔️ with    \|✔️\|       [GH-88047](https://github.com/godotengine/godot/pull/88047){.reference
  adds new `allow_partial_path`{.docutils                   compat\|                  .external}
  .literal} optional parameter                                                        

  **AStar3D**                                                                          

  Method `get_id_path`{.docutils .literal}     \|✔️\|       \|✔️ with    \|✔️\|       [GH-88047](https://github.com/godotengine/godot/pull/88047){.reference
  adds new `allow_partial_path`{.docutils                   compat\|                  .external}
  .literal} optional parameter                                                        

  Method `get_point_path`{.docutils .literal}  \|✔️\|       \|✔️ with    \|✔️\|       [GH-88047](https://github.com/godotengine/godot/pull/88047){.reference
  adds new `allow_partial_path`{.docutils                   compat\|                  .external}
  .literal} optional parameter                                                        

  **AStarGrid2D**                                                                      

  Method `get_id_path`{.docutils .literal}     \|✔️\|       \|✔️ with    \|✔️\|       [GH-88047](https://github.com/godotengine/godot/pull/88047){.reference
  adds new `allow_partial_path`{.docutils                   compat\|                  .external}
  .literal} optional parameter                                                        

  Method `get_point_path`{.docutils .literal}  \|✔️\|       \|✔️ with    \|✔️\|       [GH-88047](https://github.com/godotengine/godot/pull/88047){.reference
  adds new `allow_partial_path`{.docutils                   compat\|                  .external}
  .literal} optional parameter                                                        

  **NavigationRegion2D**                                                               

  Property `avoidance_layers`{.docutils        \|❌\|       \|❌\|       \|❌\|       [GH-90747](https://github.com/godotengine/godot/pull/90747){.reference
  .literal} removed                                                                   .external}

  Property `constrain_avoidance`{.docutils     \|❌\|       \|❌\|       \|❌\|       [GH-90747](https://github.com/godotengine/godot/pull/90747){.reference
  .literal} removed                                                                   .external}

  Method `get_avoidance_layer_value`{.docutils \|❌\|       \|❌\|       \|❌\|       [GH-90747](https://github.com/godotengine/godot/pull/90747){.reference
  .literal} removed                                                                   .external}

  Method `set_avoidance_layer_value`{.docutils \|❌\|       \|❌\|       \|❌\|       [GH-90747](https://github.com/godotengine/godot/pull/90747){.reference
  .literal} removed                                                                   .external}
  ------------------------------------------------------------------------------------------------------------------------------------------------------------

::: {.admonition .note}
Note

The constrain avoidance feature in `NavigationRegion2D`{.docutils
.literal} was experimental and has been discontinued with no
replacement.
:::
::::

::: {#tilemap .section}
## TileMap

  ------------------------------------------------------------------------------------------------------------------------------------------------------------
  Change                                       GDScript     C# Binary    C# Source    Introduced
                                               Compatible   Compatible   Compatible   
  -------------------------------------------- ------------ ------------ ------------ ------------------------------------------------------------------------
  **TileData**                                                                         

  Method `get_navigation_polygon`{.docutils    \|✔️\|       \|✔️ with    \|✔️\|       [GH-84660](https://github.com/godotengine/godot/pull/84660){.reference
  .literal} adds new `flip_h`{.docutils                     compat\|                  .external}
  .literal}, `flip_v`{.docutils .literal}, and                                        
  `transpose`{.docutils .literal} optional                                            
  parameters                                                                          

  Method `get_occluder`{.docutils .literal}    \|✔️\|       \|✔️ with    \|✔️\|       [GH-84660](https://github.com/godotengine/godot/pull/84660){.reference
  adds new `flip_h`{.docutils .literal},                    compat\|                  .external}
  `flip_v`{.docutils .literal}, and                                                   
  `transpose`{.docutils .literal} optional                                            
  parameters                                                                          
  ------------------------------------------------------------------------------------------------------------------------------------------------------------
:::

::: {#xr .section}
## XR

  ------------------------------------------------------------------------------------------------------------------------------------------------------------
  Change                                       GDScript     C# Binary    C# Source    Introduced
                                               Compatible   Compatible   Compatible   
  -------------------------------------------- ------------ ------------ ------------ ------------------------------------------------------------------------
  **WebXRInterface**                                                                   

  Method `get_input_source_tracker`{.docutils  \|✔️\|       \|❌\|       \|✔️\|       [GH-90645](https://github.com/godotengine/godot/pull/90645){.reference
  .literal} changes return type from                                                  .external}
  `XRPositionalTracker`{.docutils .literal} to                                        
  `XRControllerTracker`{.docutils .literal}                                           

  **XRServer**                                                                         

  Method `get_tracker`{.docutils .literal}     \|✔️\|       \|❌\|       \|❌\|       [GH-90645](https://github.com/godotengine/godot/pull/90645){.reference
  changes return type from                                                            .external}
  `XRPositionalTracker`{.docutils .literal} to                                        
  `XRTracker`{.docutils .literal}                                                     
  ------------------------------------------------------------------------------------------------------------------------------------------------------------
:::

::: {#editor-plugins .section}
## Editor plugins

  ---------------------------------------------------------------------------------------------------------------------------------------------------------------
  Change                                          GDScript     C# Binary    C# Source    Introduced
                                                  Compatible   Compatible   Compatible   
  ----------------------------------------------- ------------ ------------ ------------ ------------------------------------------------------------------------
  **EditorInspectorPlugin**                                                               

  Method `add_property_editor`{.docutils          \|✔️\|       \|✔️ with    \|✔️\|       [GH-92322](https://github.com/godotengine/godot/pull/92322){.reference
  .literal} adds a new `label`{.docutils                       compat\|                  .external}
  .literal} optional parameter                                                           

  **EditorPlugin**                                                                        

  Method `add_control_to_bottom_panel`{.docutils  \|✔️\|       \|✔️ with    \|✔️\|       [GH-88081](https://github.com/godotengine/godot/pull/88081){.reference
  .literal} adds a new `shortcut`{.docutils                    compat\|                  .external}
  .literal} optional parameter                                                           

  Method `add_control_to_dock`{.docutils          \|✔️\|       \|✔️ with    \|✔️\|       [GH-88081](https://github.com/godotengine/godot/pull/88081){.reference
  .literal} adds a new `shortcut`{.docutils                    compat\|                  .external}
  .literal} optional parameter                                                           

  **EditorSceneFormatImporterFBX**                                                        

  Type renamed to                                 \|❌\|       \|❌\|       \|❌\|       [GH-81746](https://github.com/godotengine/godot/pull/81746){.reference
  `EditorSceneFormatImporterFBX2GLTF`{.docutils                                          .external}
  .literal}                                                                              
  ---------------------------------------------------------------------------------------------------------------------------------------------------------------
:::
::::::::::::::::::

:::::::::::::::::::::::: {#behavior-changes .section}
# Behavior changes

In 4.3, some behavior changes have been introduced, which might require
you to adjust your project.

:::::::: {#core .section}
## Core

::: {.admonition .note}
Note

Binary serialization was modified to fix some issues with the
serialization of scripted Objects and typed Arrays
([GH-78219](https://github.com/godotengine/godot/pull/78219){.reference
.external}). This breaks compat with script encoding/decoding.
:::

::: {.admonition .note}
Note

`PackedByteArray`{.docutils .literal} is now able to use a more compact
base64 encoding for storage. But the trade-off is that it breaks
compatibility, meaning that older versions of Godot may not be able to
open resources saved by 4.3
([GH-89186](https://github.com/godotengine/godot/pull/89186){.reference
.external}).

To maximize compatibility, this new storage format will only be enabled
for resources and scenes that contain large PackedByteArrays for now.
Support for this new format will also be added in patch updates for
older versions of Godot. Once all supported Godot versions are able to
read the new format, we will gradually retire the compatibility measures
and have all resources and scenes use the new storage format.
:::

::: {.admonition .note}
Note

In C#, the `Transform3D.InterpolateWith`{.docutils .literal}
implementation was fixed to use the right order of operations, applying
the rotation before the scale
([GH-89843](https://github.com/godotengine/godot/pull/89843){.reference
.external}).
:::

::: {.admonition .note}
Note

In C#, the `Aabb.GetSupport`{.docutils .literal} implementation was
fixed to properly return the support vector
([GH-88919](https://github.com/godotengine/godot/pull/88919){.reference
.external}).
:::

::: {.admonition .note}
Note

In C#, the Variant types\' `ToString`{.docutils .literal} implementation
now defaults to using the `InvariantCulture`{.docutils .literal}
([GH-89547](https://github.com/godotengine/godot/pull/89547){.reference
.external}) which means `Vector2(1.2, 3.4)`{.docutils .literal} is
formatted using `.`{.docutils .literal} as the decimal separator
independently of the language of the operating system that the program
is running on.
:::
::::::::

::::: {#animation-1 .section}
## Animation

::: {.admonition .note}
Note

`AnimationMixer`{.docutils .literal} replaced its Capture mode with a
new Capture feature that works much better than the old one, this
replaces the existing cache
([GH-86715](https://github.com/godotengine/godot/pull/86715){.reference
.external}).
:::

::: {.admonition .note}
Note

`AnimationNode`{.docutils .literal} has a reworked process for
retrieving the semantic time info. This ensures that time-related
behavior works as expected, but changes the blending behavior.
Implementors of the `_process`{.docutils .literal} virtual method should
also note that this method is now deprecated and will be replaced by a
new one in the future
([GH-87171](https://github.com/godotengine/godot/pull/87171){.reference
.external}).
:::

More information about the changes to Animation can be found in the
[Migrating Animations from Godot 4.0 to
4.3](https://godotengine.org/article/migrating-animations-from-godot-4-0-to-4-3){.reference
.external} article.
:::::

::::: {#gui-nodes-1 .section}
## GUI nodes

::: {.admonition .note}
Note

The default font outline color was changed from white to black
([GH-54641](https://github.com/godotengine/godot/pull/54641){.reference
.external}).
:::

::: {.admonition .note}
Note

The `auto_translate`{.docutils .literal} property is deprecated in favor
of the `auto_translate_mode`{.docutils .literal} property which is now
in `Node`{.docutils .literal}
([GH-87530](https://github.com/godotengine/godot/pull/87530){.reference
.external}). The default value for `auto_translate_mode`{.docutils
.literal} is `AUTO_TRANSLATE_INHERIT`{.docutils .literal}, which means
nodes inherit the `auto_translate_mode`{.docutils .literal} value from
their parent. This means, existing nodes with the
`auto_translate`{.docutils .literal} property set to `true`{.docutils
.literal} may no longer be translated if they are children of a node
with the `auto_translate`{.docutils .literal} property set to
`false`{.docutils .literal}.
:::
:::::

:::: {#multiplayer .section}
## Multiplayer

::: {.admonition .note}
Note

The `SceneMultiplayer`{.docutils .literal} caching protocol was changed
to send the received ID instead of the Node path when sending a node
removal confirmation packet
([GH-90027](https://github.com/godotengine/godot/pull/90027){.reference
.external}).

This is a breaking change for the high-level multiplayer protocol making
it incompatible with previous Godot versions. Upgrade both your server
and client versions to Godot 4.3 to handle this change gracefully.

Note that high-level multiplayer facilities are only ever meant to be
compatible with server and client using the same Godot version. It is
recommended to implement some kind of version checking.
:::
::::

::::: {#rendering-1 .section}
## Rendering

::: {.admonition .note}
Note

Decals now convert the modulate color from an sRGB color to a linear
color, like all other inputs, to ensure proper blending
([GH-89849](https://github.com/godotengine/godot/pull/89849){.reference
.external}). Existing projects that were using the decal\'s modulate
property will notice a change in their visuals.
:::

::: {.admonition .note}
Note

The reverse Z depth buffer technique is now implemented. This may break
compatibility for some shaders. Read the [Introducing Reverse Z (AKA
I\'m sorry for breaking your
shader)](https://godotengine.org/article/introducing-reverse-z/){.reference
.external} article for more information and guidance on how to fix
common scenarios.
:::
:::::

:::: {#tilemap-1 .section}
## TileMap

::: {.admonition .note}
Note

`TileMap`{.docutils .literal} layers were moved to individual nodes
([GH-87379](https://github.com/godotengine/godot/pull/87379){.reference
.external} and
[GH-89179](https://github.com/godotengine/godot/pull/89179){.reference
.external}).
:::
::::

:::: {#android .section}
## Android

::: {.admonition .note}
Note

Android permissions are no longer requested automatically because it
goes against the recommended best practices
([GH-87080](https://github.com/godotengine/godot/pull/87080){.reference
.external}). Use the `request_permission`{.docutils .literal} method in
`OS`{.docutils .literal} and the
`on_request_permissions_result`{.docutils .literal} signal on
`MainLoop`{.docutils .literal} to request permissions and wait for the
user response.
:::
::::
::::::::::::::::::::::::
:::::::::::::::::::::::::::::::::::::::::
