:::::::::::::: {#upgrading-from-godot-4-1-to-godot-4-2 .document}
[]{#doc-upgrading-to-godot-4-2}

# Upgrading from Godot 4.1 to Godot 4.2 {#upgrading-from-godot-4.1-to-godot-4.2 .title}

For most games and apps made with 4.1 it should be relatively safe to
migrate to 4.2. This page intends to cover everything you need to pay
attention to when migrating your project.

::::::::::::: {#breaking-changes .section}
# Breaking changes

If you are migrating from 4.1 to 4.2, the breaking changes listed here
might affect you. Changes are grouped by areas/systems.

::: {.admonition .warning}
Warning

The :ref:\`class_Mesh\` resource format has changed in 4.2 to allow for
[vertex and attribute
compression](https://github.com/godotengine/godot/pull/81138){.reference
.external}. This allows for improved rendering performance, especially
on platforms constrained by memory bandwidth such as mobile.

It is still possible to load the Godot 4.0-4.1 Mesh formats, but it is
**not** possible to load the Godot 4.2 Mesh format in prior Godot
versions. When opening a Godot project made with a version prior to 4.2,
you may be presented with an upgrade dialog that offers two options:

- **Restart & Upgrade:** Upgrades the mesh format for all meshes in the
  project and saves the result to disk. Once chosen, this option
  prevents downgrading the project to a Godot version prior to 4.2. Set
  up a version control system and push your changes *before* choosing
  this option!
- **Upgrade Only:** Upgrades the mesh format in-memory without writing
  it to disk. This allows downgrading the project to a Godot version
  older than 4.2 if you need to do so in the future. The downside is
  that loading the project will be slower every time as the mesh format
  needs to be upgraded every time the project is loaded. These increased
  loading times will also affect the exported project. The number and
  complexity of Mesh resources determines how much loading times are
  affected.

If this dialog doesn\'t appear, use **Project \> Tools \> Upgrade Mesh
Surfaces...** at the top of the editor.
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

  -----------------------------------------------------------------------------------------------------------------------------------------------------------------
  Change                                            GDScript     C# Binary    C# Source    Introduced
                                                    Compatible   Compatible   Compatible   
  ------------------------------------------------- ------------ ------------ ------------ ------------------------------------------------------------------------
  **Node**                                                                                  

  Constant                                          \|❌\|       \|✔️\|       \|❌\|       [GH-84419](https://github.com/godotengine/godot/pull/84419){.reference
  `NOTIFICATION_NODE_RECACHE_REQUESTED`{.docutils                                          .external}
  .literal} removed                                                                        
  -----------------------------------------------------------------------------------------------------------------------------------------------------------------
:::

::: {#animation .section}
## Animation

  ------------------------------------------------------------------------------------------------------------------------------------------------------------------
  Change                                             GDScript     C# Binary    C# Source    Introduced
                                                     Compatible   Compatible   Compatible   
  -------------------------------------------------- ------------ ------------ ------------ ------------------------------------------------------------------------
  **AnimationPlayer**                                                                        

  Method `_post_process_key_value`{.docutils         \|✔️\|       \|✔️\|       \|✔️\|       [GH-80813](https://github.com/godotengine/godot/pull/80813){.reference
  .literal} moved to base class                                                             .external}
  `AnimationMixer`{.docutils .literal}                                                      

  Method `add_animation_library`{.docutils .literal} \|✔️\|       \|✔️\|       \|✔️\|       [GH-80813](https://github.com/godotengine/godot/pull/80813){.reference
  moved to base class `AnimationMixer`{.docutils                                            .external}
  .literal}                                                                                 

  Method `advance`{.docutils .literal} moved to base \|✔️\|       \|✔️\|       \|✔️\|       [GH-80813](https://github.com/godotengine/godot/pull/80813){.reference
  class `AnimationMixer`{.docutils .literal}                                                .external}

  Signal `animation_finished`{.docutils .literal}    \|✔️\|       \|❌\|       \|❌\|       [GH-80813](https://github.com/godotengine/godot/pull/80813){.reference
  moved to base class `AnimationMixer`{.docutils                                            .external}
  .literal}                                                                                 

  Signal `animation_started`{.docutils .literal}     \|✔️\|       \|❌\|       \|❌\|       [GH-80813](https://github.com/godotengine/godot/pull/80813){.reference
  moved to base class `AnimationMixer`{.docutils                                            .external}
  .literal}                                                                                 

  Signal `animation_libraries_updated`{.docutils     \|✔️\|       \|✔️\|       \|✔️\|       [GH-80813](https://github.com/godotengine/godot/pull/80813){.reference
  .literal} moved to base class                                                             .external}
  `AnimationMixer`{.docutils .literal}                                                      

  Signal `animation_list_changed`{.docutils          \|✔️\|       \|✔️\|       \|✔️\|       [GH-80813](https://github.com/godotengine/godot/pull/80813){.reference
  .literal} moved to base class                                                             .external}
  `AnimationMixer`{.docutils .literal}                                                      

  Property `audio_max_polyphony`{.docutils .literal} \|✔️\|       \|✔️\|       \|✔️\|       [GH-80813](https://github.com/godotengine/godot/pull/80813){.reference
  moved to base class `AnimationMixer`{.docutils                                            .external}
  .literal}                                                                                 

  Signal `caches_cleared`{.docutils .literal} moved  \|✔️\|       \|✔️\|       \|✔️\|       [GH-80813](https://github.com/godotengine/godot/pull/80813){.reference
  to base class `AnimationMixer`{.docutils .literal}                                        .external}

  Method `clear_caches`{.docutils .literal} moved to \|✔️\|       \|✔️\|       \|✔️\|       [GH-80813](https://github.com/godotengine/godot/pull/80813){.reference
  base class `AnimationMixer`{.docutils .literal}                                           .external}

  Method `find_animation`{.docutils .literal} moved  \|✔️\|       \|✔️\|       \|✔️\|       [GH-80813](https://github.com/godotengine/godot/pull/80813){.reference
  to base class `AnimationMixer`{.docutils .literal}                                        .external}

  Method `find_animation_library`{.docutils          \|✔️\|       \|✔️\|       \|✔️\|       [GH-80813](https://github.com/godotengine/godot/pull/80813){.reference
  .literal} moved to base class                                                             .external}
  `AnimationMixer`{.docutils .literal}                                                      

  Method `get_animation`{.docutils .literal} moved   \|✔️\|       \|✔️\|       \|✔️\|       [GH-80813](https://github.com/godotengine/godot/pull/80813){.reference
  to base class `AnimationMixer`{.docutils .literal}                                        .external}

  Method `get_animation_library`{.docutils .literal} \|✔️\|       \|✔️\|       \|✔️\|       [GH-80813](https://github.com/godotengine/godot/pull/80813){.reference
  moved to base class `AnimationMixer`{.docutils                                            .external}
  .literal}                                                                                 

  Method `get_animation_library_list`{.docutils      \|✔️\|       \|✔️\|       \|✔️\|       [GH-80813](https://github.com/godotengine/godot/pull/80813){.reference
  .literal} moved to base class                                                             .external}
  `AnimationMixer`{.docutils .literal}                                                      

  Method `get_animation_list`{.docutils .literal}    \|✔️\|       \|✔️\|       \|✔️\|       [GH-80813](https://github.com/godotengine/godot/pull/80813){.reference
  moved to base class `AnimationMixer`{.docutils                                            .external}
  .literal}                                                                                 

  Method `has_animation`{.docutils .literal} moved   \|✔️\|       \|✔️\|       \|✔️\|       [GH-80813](https://github.com/godotengine/godot/pull/80813){.reference
  to base class `AnimationMixer`{.docutils .literal}                                        .external}

  Method `has_animation_library`{.docutils .literal} \|✔️\|       \|✔️\|       \|✔️\|       [GH-80813](https://github.com/godotengine/godot/pull/80813){.reference
  moved to base class `AnimationMixer`{.docutils                                            .external}
  .literal}                                                                                 

  Property `method_call_mode`{.docutils .literal}    \|✔️\|       \|✔️ with    \|✔️ with    [GH-80813](https://github.com/godotengine/godot/pull/80813){.reference
  renamed to `callback_mode_method`{.docutils                     compat\|     compat\|     .external}
  .literal} and moved to base class                                                         
  `AnimationMixer`{.docutils .literal}                                                      

  Property `playback_active`{.docutils .literal}     \|✔️\|       \|✔️ with    \|✔️ with    [GH-80813](https://github.com/godotengine/godot/pull/80813){.reference
  renamed to `active`{.docutils .literal} and moved               compat\|     compat\|     .external}
  to base class `AnimationMixer`{.docutils .literal}                                        

  Property `playback_process_mode`{.docutils         \|✔️\|       \|✔️ with    \|✔️ with    [GH-80813](https://github.com/godotengine/godot/pull/80813){.reference
  .literal} renamed to                                            compat\|     compat\|     .external}
  `callback_mode_process`{.docutils .literal} and                                           
  moved to base class `AnimationMixer`{.docutils                                            
  .literal}                                                                                 

  Method `remove_animation_library`{.docutils        \|✔️\|       \|✔️\|       \|✔️\|       [GH-80813](https://github.com/godotengine/godot/pull/80813){.reference
  .literal} moved to base class                                                             .external}
  `AnimationMixer`{.docutils .literal}                                                      

  Method `rename_animation_library`{.docutils        \|✔️\|       \|✔️\|       \|✔️\|       [GH-80813](https://github.com/godotengine/godot/pull/80813){.reference
  .literal} moved to base class                                                             .external}
  `AnimationMixer`{.docutils .literal}                                                      

  Property `reset_on_save`{.docutils .literal} moved \|✔️\|       \|✔️\|       \|✔️\|       [GH-80813](https://github.com/godotengine/godot/pull/80813){.reference
  to base class `AnimationMixer`{.docutils .literal}                                        .external}

  Property `root_node`{.docutils .literal} moved to  \|✔️\|       \|✔️\|       \|✔️\|       [GH-80813](https://github.com/godotengine/godot/pull/80813){.reference
  base class `AnimationMixer`{.docutils .literal}                                           .external}

  Method `set_reset_on_save_enabled`{.docutils       \|✔️\|       \|✔️\|       \|✔️\|       [GH-80813](https://github.com/godotengine/godot/pull/80813){.reference
  .literal} moved to base class                                                             .external}
  `AnimationMixer`{.docutils .literal}                                                      

  Method `seek`{.docutils .literal} adds a new       \|✔️\|       \|✔️ with    \|✔️\|       [GH-80813](https://github.com/godotengine/godot/pull/80813){.reference
  `update_only`{.docutils .literal} optional                      compat\|                  .external}
  parameter                                                                                 

  **AnimationTree**                                                                          

  Method `_post_process_key_value`{.docutils         \|✔️\|       \|✔️\|       \|✔️\|       [GH-80813](https://github.com/godotengine/godot/pull/80813){.reference
  .literal} moved to base class                                                             .external}
  `AnimationMixer`{.docutils .literal}                                                      

  Property `active`{.docutils .literal} moved to     \|✔️\|       \|✔️\|       \|✔️\|       [GH-80813](https://github.com/godotengine/godot/pull/80813){.reference
  base class `AnimationMixer`{.docutils .literal}                                           .external}

  Method `advance`{.docutils .literal} moved to base \|✔️\|       \|✔️\|       \|✔️\|       [GH-80813](https://github.com/godotengine/godot/pull/80813){.reference
  class `AnimationMixer`{.docutils .literal}                                                .external}

  Signal `animation_finished`{.docutils .literal}    \|✔️\|       \|❌\|       \|❌\|       [GH-80813](https://github.com/godotengine/godot/pull/80813){.reference
  moved to base class `AnimationMixer`{.docutils                                            .external}
  .literal}                                                                                 

  Signal `animation_started`{.docutils .literal}     \|✔️\|       \|❌\|       \|❌\|       [GH-80813](https://github.com/godotengine/godot/pull/80813){.reference
  moved to base class `AnimationMixer`{.docutils                                            .external}
  .literal}                                                                                 

  Property `audio_max_polyphony`{.docutils .literal} \|✔️\|       \|✔️\|       \|✔️\|       [GH-80813](https://github.com/godotengine/godot/pull/80813){.reference
  moved to base class `AnimationMixer`{.docutils                                            .external}
  .literal}                                                                                 

  Method `get_root_motion_position`{.docutils        \|✔️\|       \|✔️\|       \|✔️\|       [GH-80813](https://github.com/godotengine/godot/pull/80813){.reference
  .literal} moved to base class                                                             .external}
  `AnimationMixer`{.docutils .literal}                                                      

  Method                                             \|✔️\|       \|✔️\|       \|✔️\|       [GH-80813](https://github.com/godotengine/godot/pull/80813){.reference
  `get_root_motion_position_accumulator`{.docutils                                          .external}
  .literal} moved to base class                                                             
  `AnimationMixer`{.docutils .literal}                                                      

  Method `get_root_motion_rotation`{.docutils        \|✔️\|       \|✔️\|       \|✔️\|       [GH-80813](https://github.com/godotengine/godot/pull/80813){.reference
  .literal} moved to base class                                                             .external}
  `AnimationMixer`{.docutils .literal}                                                      

  Method                                             \|✔️\|       \|✔️\|       \|✔️\|       [GH-80813](https://github.com/godotengine/godot/pull/80813){.reference
  `get_root_motion_rotation_accumulator`{.docutils                                          .external}
  .literal} moved to base class                                                             
  `AnimationMixer`{.docutils .literal}                                                      

  Method `get_root_motion_scale`{.docutils .literal} \|✔️\|       \|✔️\|       \|✔️\|       [GH-80813](https://github.com/godotengine/godot/pull/80813){.reference
  moved to base class `AnimationMixer`{.docutils                                            .external}
  .literal}                                                                                 

  Method                                             \|✔️\|       \|✔️\|       \|✔️\|       [GH-80813](https://github.com/godotengine/godot/pull/80813){.reference
  `get_root_motion_scale_accumulator`{.docutils                                             .external}
  .literal} moved to base class                                                             
  `AnimationMixer`{.docutils .literal}                                                      

  Property `process_callback`{.docutils .literal}    \|✔️\|       \|✔️ with    \|✔️ with    [GH-80813](https://github.com/godotengine/godot/pull/80813){.reference
  renamed to `callback_mode_process`{.docutils                    compat\|     compat\|     .external}
  .literal} and moved to base class                                                         
  `AnimationMixer`{.docutils .literal}                                                      

  Property `root_motion_track`{.docutils .literal}   \|✔️\|       \|✔️\|       \|✔️\|       [GH-80813](https://github.com/godotengine/godot/pull/80813){.reference
  moved to base class `AnimationMixer`{.docutils                                            .external}
  .literal}                                                                                 

  Property `tree_root`{.docutils .literal} changes   \|✔️\|       \|❌\|       \|❌\|       [GH-80813](https://github.com/godotengine/godot/pull/80813){.reference
  type from `AnimationNode`{.docutils .literal} to                                          .external}
  `AnimationRootNode`{.docutils .literal}                                                   
  ------------------------------------------------------------------------------------------------------------------------------------------------------------------
:::

::: {#gui-nodes .section}
## GUI nodes

  ------------------------------------------------------------------------------------------------------------------------------------------------------------
  Change                                       GDScript     C# Binary    C# Source    Introduced
                                               Compatible   Compatible   Compatible   
  -------------------------------------------- ------------ ------------ ------------ ------------------------------------------------------------------------
  **PopupMenu**                                                                        

  Method `add_icon_shortcut`{.docutils         \|✔️\|       \|✔️ with    \|✔️ with    [GH-36493](https://github.com/godotengine/godot/pull/36493){.reference
  .literal} adds a new `allow_echo`{.docutils               compat\|     compat\|     .external}
  .literal} optional parameter                                                        

  Method `add_shortcut`{.docutils .literal}    \|✔️\|       \|✔️ with    \|✔️ with    [GH-36493](https://github.com/godotengine/godot/pull/36493){.reference
  adds a new `allow_echo`{.docutils .literal}               compat\|     compat\|     .external}
  optional parameter                                                                  

  Method `clear`{.docutils .literal} adds a    \|✔️\|       \|✔️ with    \|✔️ with    [GH-79965](https://github.com/godotengine/godot/pull/79965){.reference
  new `free_submenus`{.docutils .literal}                   compat\|     compat\|     .external}
  optional parameter                                                                  

  **RichTextLabel**                                                                    

  Method `add_image`{.docutils .literal} adds  \|✔️\|       \|✔️ with    \|✔️\|       [GH-80410](https://github.com/godotengine/godot/pull/80410){.reference
  new `key`{.docutils .literal},                            compat\|                  .external}
  `pad`{.docutils .literal},                                                          
  `tooltip`{.docutils .literal}, and                                                  
  `size_in_percent`{.docutils .literal}                                               
  optional parameters                                                                 
  ------------------------------------------------------------------------------------------------------------------------------------------------------------
:::

::: {#rendering .section}
## Rendering

  -------------------------------------------------------------------------------------------------------------------------------------------------------------------
  Change                                              GDScript     C# Binary    C# Source    Introduced
                                                      Compatible   Compatible   Compatible   
  --------------------------------------------------- ------------ ------------ ------------ ------------------------------------------------------------------------
  **ImporterMesh**                                                                            

  Method `add_surface`{.docutils .literal} changes    \|✔️\|       \|✔️ with    \|✔️ with    [GH-81138](https://github.com/godotengine/godot/pull/81138){.reference
  `flags`{.docutils .literal} parameter type from                  compat\|     compat\|     .external}
  `uint32`{.docutils .literal} to `uint64`{.docutils                                         
  .literal}                                                                                  

  Method `get_surface_format`{.docutils .literal}     \|✔️\|       \|❌\|       \|❌\|       [GH-81138](https://github.com/godotengine/godot/pull/81138){.reference
  changes return type from `uint32`{.docutils                                                .external}
  .literal} to `uint64`{.docutils .literal}                                                  

  **MeshDataTool**                                                                            

  Method `commit_to_surface`{.docutils .literal} adds \|✔️\|       \|✔️ with    \|✔️\|       [GH-81138](https://github.com/godotengine/godot/pull/81138){.reference
  a new `compression_flags`{.docutils .literal}                    compat\|                  .external}
  optional parameter                                                                         

  Method `get_format`{.docutils .literal} changes     \|✔️\|       \|❌\|       \|❌\|       [GH-81138](https://github.com/godotengine/godot/pull/81138){.reference
  return type from `uint32`{.docutils .literal} to                                           .external}
  `uint64`{.docutils .literal}                                                               

  **RenderingDevice**                                                                         

  Enum field                                          \|✔️\|       \|✔️\|       \|✔️\|       [GH-79911](https://github.com/godotengine/godot/pull/79911){.reference
  `BarrierMask.BARRIER_MASK_RASTER`{.docutils                                                .external}
  .literal} changes value from `1`{.docutils                                                 
  .literal} to `9`{.docutils .literal}                                                       

  Enum field                                          \|✔️\|       \|✔️\|       \|✔️\|       [GH-79911](https://github.com/godotengine/godot/pull/79911){.reference
  `BarrierMask.BARRIER_MASK_ALL_BARRIERS`{.docutils                                          .external}
  .literal} changes value from `7`{.docutils                                                 
  .literal} to `32767`{.docutils .literal}                                                   

  Enum field                                          \|✔️\|       \|✔️\|       \|✔️\|       [GH-79911](https://github.com/godotengine/godot/pull/79911){.reference
  `BarrierMask.BARRIER_MASK_NO_BARRIER`{.docutils                                            .external}
  .literal} changes value from `8`{.docutils                                                 
  .literal} to `32768`{.docutils .literal}                                                   

  Method `shader_create_from_bytecode`{.docutils      \|✔️\|       \|✔️ with    \|✔️\|       [GH-79606](https://github.com/godotengine/godot/pull/79606){.reference
  .literal} adds a new `placeholder_rid`{.docutils                 compat\|                  .external}
  .literal} optional parameter                                                               

  Method                                              \|✔️\|       \|❌\|       \|❌\|       [GH-81138](https://github.com/godotengine/godot/pull/81138){.reference
  `shader_get_vertex_input_attribute_ask`{.docutils                                          .external}
  .literal} changes return type from                                                         
  `uint32`{.docutils .literal} to `uint64`{.docutils                                         
  .literal}                                                                                  

  **SurfaceTool**                                                                             

  Method `commit`{.docutils .literal} changes         \|✔️\|       \|✔️ with    \|✔️ with    [GH-81138](https://github.com/godotengine/godot/pull/81138){.reference
  `flags`{.docutils .literal} parameter type from                  compat\|     compat\|     .external}
  `uint32`{.docutils .literal} to `uint64`{.docutils                                         
  .literal}                                                                                  
  -------------------------------------------------------------------------------------------------------------------------------------------------------------------
:::

::: {#text .section}
## Text

  --------------------------------------------------------------------------------------------------------------------------------------------------------------
  Change                                         GDScript     C# Binary    C# Source    Introduced
                                                 Compatible   Compatible   Compatible   
  ---------------------------------------------- ------------ ------------ ------------ ------------------------------------------------------------------------
  **Font**                                                                               

  Method `set_fallbacks`{.docutils .literal}     \|✔️\|       \|❌\|       \|❌\|       [GH-78266](https://github.com/godotengine/godot/pull/78266){.reference
  replaced with `fallbacks`{.docutils .literal}                                         .external}
  property                                                                              

  Method `get_fallbacks`{.docutils .literal}     \|✔️\|       \|❌\|       \|❌\|       [GH-78266](https://github.com/godotengine/godot/pull/78266){.reference
  replaced with `fallbacks`{.docutils .literal}                                         .external}
  property                                                                              

  Method `find_variation`{.docutils .literal}    \|✔️\|       \|✔️ with    \|✔️\|       [GH-80954](https://github.com/godotengine/godot/pull/80954){.reference
  adds new `spacing_top`{.docutils .literal},                 compat\|                  .external}
  `spacing_bottom`{.docutils .literal},                                                 
  `spacing_space`{.docutils .literal}, and                                              
  `spacing_glyph`{.docutils .literal} optional                                          
  parameters                                                                            
  --------------------------------------------------------------------------------------------------------------------------------------------------------------
:::

::: {#graphedit .section}
## GraphEdit

  ------------------------------------------------------------------------------------------------------------------------------------------------------------
  Change                                       GDScript     C# Binary    C# Source    Introduced
                                               Compatible   Compatible   Compatible   
  -------------------------------------------- ------------ ------------ ------------ ------------------------------------------------------------------------
  **GraphEdit**                                                                        

  Property                                     \|❌\|       \|✔️ with    \|✔️ with    [GH-81582](https://github.com/godotengine/godot/pull/81582){.reference
  `arrange_nodes_button_hidden`{.docutils                   compat\|     compat\|     .external}
  .literal} renamed to                                                                
  `show_arrange_button`{.docutils .literal}                                           

  Method `get_zoom_hbox`{.docutils .literal}   \|❌\|       \|✔️ with    \|✔️ with    [GH-79308](https://github.com/godotengine/godot/pull/79308){.reference
  renamed to `get_menu_hbox`{.docutils                      compat\|     compat\|     .external}
  .literal}                                                                           

  Property `snap_distance`{.docutils .literal} \|❌\|       \|✔️ with    \|✔️ with    [GH-79308](https://github.com/godotengine/godot/pull/79308){.reference
  renamed to `snapping_distance`{.docutils                  compat\|     compat\|     .external}
  .literal}                                                                           

  Property `use_snap`{.docutils .literal}      \|❌\|       \|✔️ with    \|✔️ with    [GH-79308](https://github.com/godotengine/godot/pull/79308){.reference
  renamed to `snapping_enabled`{.docutils                   compat\|     compat\|     .external}
  .literal}                                                                           

  **GraphNode**                                                                        

  Property `comment`{.docutils .literal}       \|❌\|       \|❌\|       \|❌\|       [GH-79307](https://github.com/godotengine/godot/pull/79307){.reference
  removed                                                                             .external}

  Signal `close_request`{.docutils .literal}   \|❌\|       \|✔️ with    \|✔️ with    [GH-79311](https://github.com/godotengine/godot/pull/79311){.reference
  renamed to `delete_request`{.docutils                     compat\|     compat\|     .external}
  .literal} and moved to base class                                                   
  `GraphElement`{.docutils .literal}                                                  

  Property `draggable`{.docutils .literal}     \|✔️\|       \|✔️\|       \|✔️\|       [GH-79311](https://github.com/godotengine/godot/pull/79311){.reference
  moved to base class `GraphElement`{.docutils                                        .external}
  .literal}                                                                           

  Property `draggable`{.docutils .literal}     \|✔️\|       \|✔️\|       \|✔️\|       [GH-79311](https://github.com/godotengine/godot/pull/79311){.reference
  moved to base class `GraphElement`{.docutils                                        .external}
  .literal}                                                                           

  Signal `dragged`{.docutils .literal} moved   \|✔️\|       \|❌\|       \|❌\|       [GH-79311](https://github.com/godotengine/godot/pull/79311){.reference
  to base class `GraphElement`{.docutils                                              .external}
  .literal}                                                                           

  Method                                       \|❌\|       \|❌\|       \|❌\|       [GH-79311](https://github.com/godotengine/godot/pull/79311){.reference
  `get_connection_input_color`{.docutils                                              .external}
  .literal} removed                                                                   

  Method                                       \|❌\|       \|❌\|       \|❌\|       [GH-79311](https://github.com/godotengine/godot/pull/79311){.reference
  `get_connection_input_count`{.docutils                                              .external}
  .literal} removed                                                                   

  Method                                       \|❌\|       \|❌\|       \|❌\|       [GH-79311](https://github.com/godotengine/godot/pull/79311){.reference
  `get_connection_input_height`{.docutils                                             .external}
  .literal} removed                                                                   

  Method                                       \|❌\|       \|❌\|       \|❌\|       [GH-79311](https://github.com/godotengine/godot/pull/79311){.reference
  `get_connection_input_position`{.docutils                                           .external}
  .literal} removed                                                                   

  Method `get_connection_input_slot`{.docutils \|❌\|       \|❌\|       \|❌\|       [GH-79311](https://github.com/godotengine/godot/pull/79311){.reference
  .literal} removed                                                                   .external}

  Method `get_connection_input_type`{.docutils \|❌\|       \|❌\|       \|❌\|       [GH-79311](https://github.com/godotengine/godot/pull/79311){.reference
  .literal} removed                                                                   .external}

  Method                                       \|❌\|       \|❌\|       \|❌\|       [GH-79311](https://github.com/godotengine/godot/pull/79311){.reference
  `get_connection_output_color`{.docutils                                             .external}
  .literal} removed                                                                   

  Method                                       \|❌\|       \|❌\|       \|❌\|       [GH-79311](https://github.com/godotengine/godot/pull/79311){.reference
  `get_connection_output_count`{.docutils                                             .external}
  .literal} removed                                                                   

  Method                                       \|❌\|       \|❌\|       \|❌\|       [GH-79311](https://github.com/godotengine/godot/pull/79311){.reference
  `get_connection_output_height`{.docutils                                            .external}
  .literal} removed                                                                   

  Method                                       \|❌\|       \|❌\|       \|❌\|       [GH-79311](https://github.com/godotengine/godot/pull/79311){.reference
  `get_connection_output_position`{.docutils                                          .external}
  .literal} removed                                                                   

  Method                                       \|❌\|       \|❌\|       \|❌\|       [GH-79311](https://github.com/godotengine/godot/pull/79311){.reference
  `get_connection_output_slot`{.docutils                                              .external}
  .literal} removed                                                                   

  Method                                       \|❌\|       \|❌\|       \|❌\|       [GH-79311](https://github.com/godotengine/godot/pull/79311){.reference
  `get_connection_output_type`{.docutils                                              .external}
  .literal} removed                                                                   

  Property `language`{.docutils .literal}      \|❌\|       \|❌\|       \|❌\|       [GH-79311](https://github.com/godotengine/godot/pull/79311){.reference
  removed                                                                             .external}

  Signal `node_deselected`{.docutils .literal} \|✔️\|       \|✔️\|       \|✔️\|       [GH-79311](https://github.com/godotengine/godot/pull/79311){.reference
  moved to base class `GraphElement`{.docutils                                        .external}
  .literal}                                                                           

  Signal `node_selected`{.docutils .literal}   \|✔️\|       \|✔️\|       \|✔️\|       [GH-79311](https://github.com/godotengine/godot/pull/79311){.reference
  moved to base class `GraphElement`{.docutils                                        .external}
  .literal}                                                                           

  Property `overlay`{.docutils .literal}       \|❌\|       \|❌\|       \|❌\|       [GH-79311](https://github.com/godotengine/godot/pull/79311){.reference
  removed                                                                             .external}

  Property `position_offset`{.docutils         \|✔️\|       \|✔️\|       \|✔️\|       [GH-79311](https://github.com/godotengine/godot/pull/79311){.reference
  .literal} moved to base class                                                       .external}
  `GraphElement`{.docutils .literal}                                                  

  Signal `position_offset_changed`{.docutils   \|✔️\|       \|✔️\|       \|✔️\|       [GH-79311](https://github.com/godotengine/godot/pull/79311){.reference
  .literal} moved to base class                                                       .external}
  `GraphElement`{.docutils .literal}                                                  

  Signal `raise_request`{.docutils .literal}   \|✔️\|       \|✔️\|       \|✔️\|       [GH-79311](https://github.com/godotengine/godot/pull/79311){.reference
  moved to base class `GraphElement`{.docutils                                        .external}
  .literal}                                                                           

  Property `resizable`{.docutils .literal}     \|✔️\|       \|✔️\|       \|✔️\|       [GH-79311](https://github.com/godotengine/godot/pull/79311){.reference
  moved to base class `GraphElement`{.docutils                                        .external}
  .literal}                                                                           

  Signal `resize_request`{.docutils .literal}  \|✔️\|       \|❌\|       \|❌\|       [GH-79311](https://github.com/godotengine/godot/pull/79311){.reference
  moved to base class `GraphElement`{.docutils                                        .external}
  .literal}                                                                           

  Property `selectable`{.docutils .literal}    \|✔️\|       \|✔️\|       \|✔️\|       [GH-79311](https://github.com/godotengine/godot/pull/79311){.reference
  moved to base class `GraphElement`{.docutils                                        .external}
  .literal}                                                                           

  Property `selected`{.docutils .literal}      \|✔️\|       \|✔️\|       \|✔️\|       [GH-79311](https://github.com/godotengine/godot/pull/79311){.reference
  moved to base class `GraphElement`{.docutils                                        .external}
  .literal}                                                                           

  Property `show_close`{.docutils .literal}    \|❌\|       \|❌\|       \|❌\|       [GH-79311](https://github.com/godotengine/godot/pull/79311){.reference
  removed                                                                             .external}

  Property `text_direction`{.docutils          \|❌\|       \|❌\|       \|❌\|       [GH-79311](https://github.com/godotengine/godot/pull/79311){.reference
  .literal} removed                                                                   .external}
  ------------------------------------------------------------------------------------------------------------------------------------------------------------
:::

::: {#tilemap .section}
## TileMap

  ------------------------------------------------------------------------------------------------------------------------------------------------------------
  Change                                       GDScript     C# Binary    C# Source    Introduced
                                               Compatible   Compatible   Compatible   
  -------------------------------------------- ------------ ------------ ------------ ------------------------------------------------------------------------
  **TileMap**                                                                          

  Property `cell_quadrant_size`{.docutils      \|❌\|       \|✔️ with    \|✔️ with    [GH-81070](https://github.com/godotengine/godot/pull/81070){.reference
  .literal} renamed to                                      compat\|     compat\|     .external}
  `rendering_quadrant_size`{.docutils                                                 
  .literal}                                                                           
  ------------------------------------------------------------------------------------------------------------------------------------------------------------
:::

:::: {#xr .section}
## XR

  ------------------------------------------------------------------------------------------------------------------------------------------------------------
  Change                                       GDScript     C# Binary    C# Source    Introduced
                                               Compatible   Compatible   Compatible   
  -------------------------------------------- ------------ ------------ ------------ ------------------------------------------------------------------------
  **XRInterface**                                                                      

  Property `environment_blend_mode`{.docutils  \|✔️\|       \|❌\|       \|❌\|       [GH-81561](https://github.com/godotengine/godot/pull/81561){.reference
  .literal} added                                                                     .external}
  ------------------------------------------------------------------------------------------------------------------------------------------------------------

::: {.admonition .note}
Note

This change breaks compatibility in C# because the new property
conflicts with the name of an existing enum and the C# bindings
generator gives priority to properties, so the enum type was renamed
from `EnvironmentBlendMode`{.docutils .literal} to
`EnvironmentBlendModeEnum`{.docutils .literal}.
:::
::::
:::::::::::::
::::::::::::::
