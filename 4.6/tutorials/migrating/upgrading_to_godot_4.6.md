:::::::::::::::::::::::::::::: {#upgrading-from-godot-4-5-to-godot-4-6 .document}
[]{#doc-upgrading-to-godot-4-6}

# Upgrading from Godot 4.5 to Godot 4.6 {#upgrading-from-godot-4.5-to-godot-4.6 .title}

For most games and apps made with 4.5 it should be relatively safe to
migrate to 4.6. This page intends to cover everything you need to pay
attention to when migrating your project.

:::::::::::: {#breaking-changes .section}
# Breaking changes

If you are migrating from 4.5 to 4.6, the breaking changes listed here
might affect you. Changes are grouped by areas/systems.

This article indicates whether each breaking change affects GDScript and
whether the C# breaking change is *binary compatible* or *source
compatible*:

- **Binary compatible** - Existing binaries will load and execute
  successfully without recompilation, and the run-time behavior won\'t
  change.
- **Source compatible** - Source code will compile successfully without
  changes when upgrading Godot.

::: {#core .section}
## Core

  --------------------------------------------------------------------------------------------------------------------------------------------------------------
  Change                                       GDScript     C# Binary    C# Source    Introduced
                                               Compatible   Compatible   Compatible   
  -------------------------------------------- ------------ ------------ ------------ --------------------------------------------------------------------------
  **FileAccess**                                                                       

  Method `create_temp`{.docutils .literal}     \|✔️\|       \|✔️ with    \|✔️ with    [GH-114053](https://github.com/godotengine/godot/pull/114053){.reference
  changes `mode_flags`{.docutils .literal}                  compat\|     compat\|     .external}
  parameter type from `int`{.docutils                                                 
  .literal} to                                                                        
  `FileAccess.ModeFlags`{.docutils .literal}                                          

  Method `get_as_text`{.docutils .literal}     \|✔️\|       \|✔️ with    \|✔️ with    [GH-110867](https://github.com/godotengine/godot/pull/110867){.reference
  removes `skip_cr`{.docutils .literal}                     compat\|     compat\|     .external}
  parameter                                                                           

  **Performance**                                                                      

  Method `add_custom_monitor`{.docutils        \|✔️\|       \|✔️ with    \|✔️ with    [GH-110433](https://github.com/godotengine/godot/pull/110433){.reference
  .literal} adds a new `type`{.docutils                     compat\|     compat\|     .external}
  .literal} optional parameter                                                        
  --------------------------------------------------------------------------------------------------------------------------------------------------------------
:::

::: {#animation .section}
## Animation

  --------------------------------------------------------------------------------------------------------------------------------------------------------------
  Change                                       GDScript     C# Binary    C# Source    Introduced
                                               Compatible   Compatible   Compatible   
  -------------------------------------------- ------------ ------------ ------------ --------------------------------------------------------------------------
  **AnimationPlayer**                                                                  

  Property `assigned_animation`{.docutils      \|✔️\|       \|❌\|       \|❌\|       [GH-110767](https://github.com/godotengine/godot/pull/110767){.reference
  .literal} changes type from                                                         .external}
  `String`{.docutils .literal} to                                                     
  `StringName`{.docutils .literal}                                                    

  Property `autoplay`{.docutils .literal}      \|✔️\|       \|❌\|       \|❌\|       [GH-110767](https://github.com/godotengine/godot/pull/110767){.reference
  changes type from `String`{.docutils                                                .external}
  .literal} to `StringName`{.docutils                                                 
  .literal}                                                                           

  Property `current_animation`{.docutils       \|✔️\|       \|❌\|       \|❌\|       [GH-110767](https://github.com/godotengine/godot/pull/110767){.reference
  .literal} changes type from                                                         .external}
  `String`{.docutils .literal} to                                                     
  `StringName`{.docutils .literal}                                                    

  Method `get_queue`{.docutils .literal}       \|✔️\|       \|❌\|       \|❌\|       [GH-110767](https://github.com/godotengine/godot/pull/110767){.reference
  changes return type from                                                            .external}
  `PackedStringArray`{.docutils .literal} to                                          
  `StringName[]`{.docutils .literal}                                                  

  Signal `current_animation_changed`{.docutils \|✔️\|       \|❌\|       \|❌\|       [GH-110767](https://github.com/godotengine/godot/pull/110767){.reference
  .literal} changes `name`{.docutils .literal}                                        .external}
  parameter type from `String`{.docutils                                              
  .literal} to `StringName`{.docutils                                                 
  .literal}                                                                           
  --------------------------------------------------------------------------------------------------------------------------------------------------------------
:::

::: {#d .section}
## 3D

  -------------------------------------------------------------------------------------------------------------------------------------------------------------------
  Change                                            GDScript     C# Binary    C# Source    Introduced
                                                    Compatible   Compatible   Compatible   
  ------------------------------------------------- ------------ ------------ ------------ --------------------------------------------------------------------------
  **SpringBoneSimulator3D**                                                                 

  Method `get_end_bone_direction`{.docutils         \|✔️\|       \|❌\|       \|✔️\|       [GH-110120](https://github.com/godotengine/godot/pull/110120){.reference
  .literal} changes return type from                                                       .external}
  `SpringBoneSimulator3D.BoneDirection`{.docutils                                          
  .literal} to                                                                             
  `SkeletonModifier3D.BoneDirection`{.docutils                                             
  .literal}                                                                                

  Method `get_joint_rotation_axis`{.docutils        \|✔️\|       \|❌\|       \|✔️\|       [GH-110120](https://github.com/godotengine/godot/pull/110120){.reference
  .literal} changes return type from                                                       .external}
  `SpringBoneSimulator3D.RotationAxis`{.docutils                                           
  .literal} to                                                                             
  `SkeletonModifier3D.RotationAxis`{.docutils                                              
  .literal}                                                                                

  Method `get_rotation_axis`{.docutils .literal}    \|✔️\|       \|❌\|       \|✔️\|       [GH-110120](https://github.com/godotengine/godot/pull/110120){.reference
  changes return type from                                                                 .external}
  `SpringBoneSimulator3D.RotationAxis`{.docutils                                           
  .literal} to                                                                             
  `SkeletonModifier3D.RotationAxis`{.docutils                                              
  .literal}                                                                                

  Method `set_end_bone_direction`{.docutils         \|✔️\|       \|❌\|       \|✔️\|       [GH-110120](https://github.com/godotengine/godot/pull/110120){.reference
  .literal} changes `bone_direction`{.docutils                                             .external}
  .literal} parameter type from                                                            
  `SpringBoneSimulator3D.BoneDirection`{.docutils                                          
  .literal} to                                                                             
  `SkeletonModifier3D.BoneDirection`{.docutils                                             
  .literal}                                                                                

  Method `set_joint_rotation_axis`{.docutils        \|✔️\|       \|❌\|       \|✔️\|       [GH-110120](https://github.com/godotengine/godot/pull/110120){.reference
  .literal} changes `axis`{.docutils .literal}                                             .external}
  parameter type from                                                                      
  `SpringBoneSimulator3D.RotationAxis`{.docutils                                           
  .literal} to                                                                             
  `SkeletonModifier3D.RotationAxis`{.docutils                                              
  .literal}                                                                                

  Method `set_rotation_axis`{.docutils .literal}    \|✔️\|       \|❌\|       \|✔️\|       [GH-110120](https://github.com/godotengine/godot/pull/110120){.reference
  changes `axis`{.docutils .literal} parameter type                                        .external}
  from                                                                                     
  `SpringBoneSimulator3D.RotationAxis`{.docutils                                           
  .literal} to                                                                             
  `SkeletonModifier3D.RotationAxis`{.docutils                                              
  .literal}                                                                                
  -------------------------------------------------------------------------------------------------------------------------------------------------------------------
:::

::: {#rendering .section}
## Rendering

  ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------
  Change                                                    GDScript     C# Binary    C# Source    Introduced
                                                            Compatible   Compatible   Compatible   
  --------------------------------------------------------- ------------ ------------ ------------ --------------------------------------------------------------------------
  **DisplayServer**                                                                                 

  Method                                                    \|✔️\|       \|✔️ with    \|✔️ with    [GH-113459](https://github.com/godotengine/godot/pull/113459){.reference
  `accessibility_create_sub_text_edit_elements`{.docutils                compat\|     compat\|     .external}
  .literal} adds a new `is_last_line`{.docutils .literal}                                          
  optional parameter                                                                               

  Method `tts_speak`{.docutils .literal} changes            \|✔️\|       \|✔️ with    \|✔️ with    [GH-112379](https://github.com/godotengine/godot/pull/112379){.reference
  `utterance_id`{.docutils .literal} parameter type                      compat\|     compat\|     .external}
  metadata from `int32`{.docutils .literal} to                                                     
  `int64`{.docutils .literal}                                                                      
  ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------
:::

::: {#gui-nodes .section}
## GUI nodes

  --------------------------------------------------------------------------------------------------------------------------------------------------------------
  Change                                       GDScript     C# Binary    C# Source    Introduced
                                               Compatible   Compatible   Compatible   
  -------------------------------------------- ------------ ------------ ------------ --------------------------------------------------------------------------
  **Control**                                                                          

  Method `grab_focus`{.docutils .literal} adds \|✔️\|       \|✔️ with    \|✔️ with    [GH-110250](https://github.com/godotengine/godot/pull/110250){.reference
  a new `hide_focus`{.docutils .literal}                    compat\|     compat\|     .external}
  optional parameter                                                                  

  Method `has_focus`{.docutils .literal} adds  \|✔️\|       \|✔️ with    \|✔️ with    [GH-110250](https://github.com/godotengine/godot/pull/110250){.reference
  a new `ignore_hidden_focus`{.docutils                     compat\|     compat\|     .external}
  .literal} optional parameter                                                        

  **FileDialog**                                                                       

  Method `add_filter`{.docutils .literal} adds \|✔️\|       \|✔️ with    \|✔️ with    [GH-111439](https://github.com/godotengine/godot/pull/111439){.reference
  a new `mime_type`{.docutils .literal}                     compat\|     compat\|     .external}
  optional parameter                                                                  

  **LineEdit**                                                                         

  Method `edit`{.docutils .literal} adds a new \|✔️\|       \|✔️ with    \|✔️ with    [GH-111117](https://github.com/godotengine/godot/pull/111117){.reference
  `hide_focus`{.docutils .literal} optional                 compat\|     compat\|     .external}
  parameter                                                                           

  **SplitContainer**                                                                   

  Method `clamp_split_offset`{.docutils        \|✔️\|       \|✔️ with    \|✔️ with    [GH-90411](https://github.com/godotengine/godot/pull/90411){.reference
  .literal} adds a new                                      compat\|     compat\|     .external}
  `priority_index`{.docutils .literal}                                                
  optional parameter                                                                  
  --------------------------------------------------------------------------------------------------------------------------------------------------------------
:::

::: {#networking .section}
## Networking

  --------------------------------------------------------------------------------------------------------------------------------------------------------------
  Change                                       GDScript     C# Binary    C# Source    Introduced
                                               Compatible   Compatible   Compatible   
  -------------------------------------------- ------------ ------------ ------------ --------------------------------------------------------------------------
  **StreamPeerTCP**                                                                    

  Method `disconnect_from_host`{.docutils      \|✔️\|       \|✔️\|       \|✔️\|       [GH-107954](https://github.com/godotengine/godot/pull/107954){.reference
  .literal} moved to base class                                                       .external}
  `StreamPeerSocket`{.docutils .literal}                                              

  Method `get_status`{.docutils .literal}      \|✔️\|       \|❌\|       \|✔️\|       [GH-107954](https://github.com/godotengine/godot/pull/107954){.reference
  moved to base class                                                                 .external}
  `StreamPeerSocket`{.docutils .literal}                                              

  Method `poll`{.docutils .literal} moved to   \|✔️\|       \|✔️\|       \|✔️\|       [GH-107954](https://github.com/godotengine/godot/pull/107954){.reference
  base class `StreamPeerSocket`{.docutils                                             .external}
  .literal}                                                                           

  **TCPServer**                                                                        

  Method `is_connection_available`{.docutils   \|✔️\|       \|✔️\|       \|✔️\|       [GH-107954](https://github.com/godotengine/godot/pull/107954){.reference
  .literal} moved to base class                                                       .external}
  `SocketServer`{.docutils .literal}                                                  

  Method `is_listening`{.docutils .literal}    \|✔️\|       \|✔️\|       \|✔️\|       [GH-107954](https://github.com/godotengine/godot/pull/107954){.reference
  moved to base class `SocketServer`{.docutils                                        .external}
  .literal}                                                                           

  Method `stop`{.docutils .literal} moved to   \|✔️\|       \|✔️\|       \|✔️\|       [GH-107954](https://github.com/godotengine/godot/pull/107954){.reference
  base class `SocketServer`{.docutils                                                 .external}
  .literal}                                                                           
  --------------------------------------------------------------------------------------------------------------------------------------------------------------
:::

:::: {#openxr .section}
## OpenXR

  ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------
  Change                                                       GDScript     C# Binary    C# Source    Introduced
                                                               Compatible   Compatible   Compatible   
  ------------------------------------------------------------ ------------ ------------ ------------ --------------------------------------------------------------------------
  **OpenXRExtensionWrapper**                                                                           

  Method `_get_requested_extensions`{.docutils .literal} adds  \|❌\|       \|❌\|       \|❌\|       [GH-109302](https://github.com/godotengine/godot/pull/109302){.reference
  a new `xr_version`{.docutils .literal} parameter                                                    .external}

  Method                                                       N/A          N/A          N/A          [GH-109302](https://github.com/godotengine/godot/pull/109302){.reference
  `_set_instance_create_info_and_get_next_pointer`{.docutils                                          .external}
  .literal} adds a new `xr_version`{.docutils .literal}                                               
  parameter                                                                                           
  ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------

::: {.admonition .note}
Note

The `OpenXRExtensionWrapper`{.docutils .literal} type is intended to be
subclassed from GDExtensions. The method
`_set_instance_create_info_and_get_next_pointer`{.docutils .literal} has
a `void*`{.docutils .literal} parameter so it\'s not exposed to
scripting.
:::
::::

::: {#editor .section}
## Editor

  -------------------------------------------------------------------------------------------------------------------------------------------------------------------
  Change                                            GDScript     C# Binary    C# Source    Introduced
                                                    Compatible   Compatible   Compatible   
  ------------------------------------------------- ------------ ------------ ------------ --------------------------------------------------------------------------
  **EditorExportPreset**                                                                    

  Method `get_script_export_mode`{.docutils         \|✔️\|       \|❌\|       \|❌\|       [GH-107167](https://github.com/godotengine/godot/pull/107167){.reference
  .literal} changes return type from                                                       .external}
  `int`{.docutils .literal} to                                                             
  `EditorExportPreset.ScriptExportMode`{.docutils                                          
  .literal}                                                                                

  **EditorFileDialog**                                                                      

  Method `add_filter`{.docutils .literal} moved to  \|✔️\|       \|✔️\|       \|✔️\|       [GH-111212](https://github.com/godotengine/godot/pull/111212){.reference
  base class `FileDialog`{.docutils .literal}                                              .external}

  Method `add_option`{.docutils .literal} moved to  \|✔️\|       \|✔️\|       \|✔️\|       [GH-111212](https://github.com/godotengine/godot/pull/111212){.reference
  base class `FileDialog`{.docutils .literal}                                              .external}

  Method `add_side_menu`{.docutils .literal}        \|❌ with    \|❌ with    \|❌ with    [GH-111162](https://github.com/godotengine/godot/pull/111162){.reference
  removed                                           stub\|       stub\|       stub\|       .external}

  Method `clear_filename_filter`{.docutils          \|✔️\|       \|✔️\|       \|✔️\|       [GH-111212](https://github.com/godotengine/godot/pull/111212){.reference
  .literal} moved to base class                                                            .external}
  `FileDialog`{.docutils .literal}                                                         

  Method `clear_filters`{.docutils .literal} moved  \|✔️\|       \|✔️\|       \|✔️\|       [GH-111212](https://github.com/godotengine/godot/pull/111212){.reference
  to base class `FileDialog`{.docutils .literal}                                           .external}

  Method `get_filename_filter`{.docutils .literal}  \|✔️\|       \|✔️\|       \|✔️\|       [GH-111212](https://github.com/godotengine/godot/pull/111212){.reference
  moved to base class `FileDialog`{.docutils                                               .external}
  .literal}                                                                                

  Method `get_line_edit`{.docutils .literal} moved  \|✔️\|       \|✔️\|       \|✔️\|       [GH-111212](https://github.com/godotengine/godot/pull/111212){.reference
  to base class `FileDialog`{.docutils .literal}                                           .external}

  Method `get_option_default`{.docutils .literal}   \|✔️\|       \|✔️\|       \|✔️\|       [GH-111212](https://github.com/godotengine/godot/pull/111212){.reference
  moved to base class `FileDialog`{.docutils                                               .external}
  .literal}                                                                                

  Method `get_option_name`{.docutils .literal}      \|✔️\|       \|✔️\|       \|✔️\|       [GH-111212](https://github.com/godotengine/godot/pull/111212){.reference
  moved to base class `FileDialog`{.docutils                                               .external}
  .literal}                                                                                

  Method `get_option_values`{.docutils .literal}    \|✔️\|       \|✔️\|       \|✔️\|       [GH-111212](https://github.com/godotengine/godot/pull/111212){.reference
  moved to base class `FileDialog`{.docutils                                               .external}
  .literal}                                                                                

  Method `get_selected_options`{.docutils .literal} \|✔️\|       \|✔️\|       \|✔️\|       [GH-111212](https://github.com/godotengine/godot/pull/111212){.reference
  moved to base class `FileDialog`{.docutils                                               .external}
  .literal}                                                                                

  Method `get_vbox`{.docutils .literal} moved to    \|✔️\|       \|✔️\|       \|✔️\|       [GH-111212](https://github.com/godotengine/godot/pull/111212){.reference
  base class `FileDialog`{.docutils .literal}                                              .external}

  Method `invalidate`{.docutils .literal} moved to  \|✔️\|       \|✔️\|       \|✔️\|       [GH-111212](https://github.com/godotengine/godot/pull/111212){.reference
  base class `FileDialog`{.docutils .literal}                                              .external}

  Method `popup_file_dialog`{.docutils .literal}    \|✔️\|       \|✔️\|       \|✔️\|       [GH-111212](https://github.com/godotengine/godot/pull/111212){.reference
  moved to base class `FileDialog`{.docutils                                               .external}
  .literal}                                                                                

  Method `set_filename_filter`{.docutils .literal}  \|✔️\|       \|✔️\|       \|✔️\|       [GH-111212](https://github.com/godotengine/godot/pull/111212){.reference
  moved to base class `FileDialog`{.docutils                                               .external}
  .literal}                                                                                

  Method `set_option_default`{.docutils .literal}   \|✔️\|       \|✔️\|       \|✔️\|       [GH-111212](https://github.com/godotengine/godot/pull/111212){.reference
  moved to base class `FileDialog`{.docutils                                               .external}
  .literal}                                                                                

  Method `set_option_name`{.docutils .literal}      \|✔️\|       \|✔️\|       \|✔️\|       [GH-111212](https://github.com/godotengine/godot/pull/111212){.reference
  moved to base class `FileDialog`{.docutils                                               .external}
  .literal}                                                                                

  Method `set_option_values`{.docutils .literal}    \|✔️\|       \|✔️\|       \|✔️\|       [GH-111212](https://github.com/godotengine/godot/pull/111212){.reference
  moved to base class `FileDialog`{.docutils                                               .external}
  .literal}                                                                                

  Property `access`{.docutils .literal} moved to    \|✔️\|       \|❌\|       \|✔️\|       [GH-111212](https://github.com/godotengine/godot/pull/111212){.reference
  base class `FileDialog`{.docutils .literal}                                              .external}

  Property `current_dir`{.docutils .literal} moved  \|✔️\|       \|✔️\|       \|✔️\|       [GH-111212](https://github.com/godotengine/godot/pull/111212){.reference
  to base class `FileDialog`{.docutils .literal}                                           .external}

  Property `current_file`{.docutils .literal} moved \|✔️\|       \|✔️\|       \|✔️\|       [GH-111212](https://github.com/godotengine/godot/pull/111212){.reference
  to base class `FileDialog`{.docutils .literal}                                           .external}

  Property `current_path`{.docutils .literal} moved \|✔️\|       \|✔️\|       \|✔️\|       [GH-111212](https://github.com/godotengine/godot/pull/111212){.reference
  to base class `FileDialog`{.docutils .literal}                                           .external}

  Property `display_mode`{.docutils .literal} moved \|✔️\|       \|❌\|       \|✔️\|       [GH-111212](https://github.com/godotengine/godot/pull/111212){.reference
  to base class `FileDialog`{.docutils .literal}                                           .external}

  Property `file_mode`{.docutils .literal} moved to \|✔️\|       \|❌\|       \|✔️\|       [GH-111212](https://github.com/godotengine/godot/pull/111212){.reference
  base class `FileDialog`{.docutils .literal}                                              .external}

  Property `filters`{.docutils .literal} moved to   \|✔️\|       \|✔️\|       \|✔️\|       [GH-111212](https://github.com/godotengine/godot/pull/111212){.reference
  base class `FileDialog`{.docutils .literal}                                              .external}

  Property `option_count`{.docutils .literal} moved \|✔️\|       \|✔️\|       \|✔️\|       [GH-111212](https://github.com/godotengine/godot/pull/111212){.reference
  to base class `FileDialog`{.docutils .literal}                                           .external}

  Property `show_hidden_files`{.docutils .literal}  \|✔️\|       \|✔️\|       \|✔️\|       [GH-111212](https://github.com/godotengine/godot/pull/111212){.reference
  moved to base class `FileDialog`{.docutils                                               .external}
  .literal}                                                                                

  Signal `dir_selected`{.docutils .literal} moved   \|✔️\|       \|❌\|       \|✔️\|       [GH-111212](https://github.com/godotengine/godot/pull/111212){.reference
  to base class `FileDialog`{.docutils .literal}                                           .external}

  Signal `filename_filter_changed`{.docutils        \|✔️\|       \|❌\|       \|✔️\|       [GH-111212](https://github.com/godotengine/godot/pull/111212){.reference
  .literal} moved to base class                                                            .external}
  `FileDialog`{.docutils .literal}                                                         

  Signal `file_selected`{.docutils .literal} moved  \|✔️\|       \|❌\|       \|✔️\|       [GH-111212](https://github.com/godotengine/godot/pull/111212){.reference
  to base class `FileDialog`{.docutils .literal}                                           .external}

  Signal `files_selected`{.docutils .literal} moved \|✔️\|       \|❌\|       \|✔️\|       [GH-111212](https://github.com/godotengine/godot/pull/111212){.reference
  to base class `FileDialog`{.docutils .literal}                                           .external}
  -------------------------------------------------------------------------------------------------------------------------------------------------------------------
:::
::::::::::::

:::::::::::: {#behavior-changes .section}
# Behavior changes

:::: {#android .section}
## Android

::: {.admonition .note}
Note

The source sets configuration for Android export templates has been
updated to match the default Android Studio project structure
([GH-110829](https://github.com/godotengine/godot/pull/110829){.reference
.external}). This affects the directory layout of the Android project:

- Files previously in `[Project `{.docutils
  .literal}[`root]/android/build/src/`{.docutils .literal}]{.pre} are
  now in `[Project `{.docutils
  .literal}[`root]/android/build/src/main/java/`{.docutils
  .literal}]{.pre}.
- Android manifest file and assets directory have been moved to
  `src/main/`{.docutils .literal} subdirectories.

For example, `GodotApp.java`{.docutils .literal} moved from
`src/com/godot/game/GodotApp.java`{.docutils .literal} to
`src/main/java/com/godot/game/GodotApp.java`{.docutils .literal}.
:::
::::

:::: {#core-1 .section}
## Core

::: {.admonition .note}
Note

The :ref:\`doc_tscn_file_format\` has changed in two ways in Godot 4.6:

- `load_steps`{.docutils .literal} is [no longer written in scene
  files](GH-103352){.reference .external}. This attribute wasn\'t used
  by the editor.
- [Unique node IDs](GH-106837){.reference .external} are now saved to
  scene files to help track nodes when they are moved or renamed. This
  makes scene refactoring significantly more robust.

The changes are backwards-compatible and forwards-compatible, which
means scenes saved in Godot 4.5 can still be loaded in Godot 4.6 and
vice-versa (notwithstanding other incompatible changes performed in the
scene itself).

As a result, when saving a scene that was last edited in Godot 4.5 in
Godot 4.6, significant diffs will occur in version control programs.
These diffs are expected.

As a reminder, you can upgrade all files in a project to the latest
format using :menu:\`Project \> Tools \> Upgrade Project Files\...\` in
the editor, then committing the changes to version control. This allows
you to avoid large diffs later on when editing scenes.
:::
::::

::::: {#rendering-1 .section}
## Rendering

::: {.admonition .note}
Note

The default blend mode for Glow is now Screen, which looks more correct
but is significantly brighter than the previous Soft Light mode
([GH-110671](https://github.com/godotengine/godot/pull/110671){.reference
.external}).

Several other glow defaults were changed to ensure the glow didn\'t
become too strong, but you will likely need to tweak glow properties in
Environment after upgrading.

In addition, glow\'s Soft Light blend mode now always behaves as it did
previously with `use_hdr_2d`{.docutils .literal}, regardless of the
Viewport\'s `use_hdr_2d`{.docutils .literal} setting
([GH-109971](https://github.com/godotengine/godot/pull/109971){.reference
.external}).

When using the Mobile renderer, the rewritten glow effect will look
significantly different to the previous one for performance reasons
([GH-110077](https://github.com/godotengine/godot/pull/110077){.reference
.external}). You may need to further adjust glow settings in Environment
to achieve a similar look to before.
:::

::: {.admonition .note}
Note

Volumetric fog blending has been changed to be more physically accurate
([GH-112494](https://github.com/godotengine/godot/pull/112494){.reference
.external}). This will cause volumetric fog to appear brighter in most
scenes.

To compensate for this, you will need to decrease volumetric fog density
or brightness in Environment, or decrease the **Volumetric Fog Energy**
property on specific lights.
:::
:::::

:::: {#navigation .section}
## Navigation

::: {.admonition .note}
Note

`AStar2D.get_point_path`{.docutils .literal},
`AStar3D.get_point_path`{.docutils .literal},
`AStarGrid2D.get_id_path`{.docutils .literal} and
`AStarGrid2D.get_point_path`{.docutils .literal} will now return an
empty path when `from_id`{.docutils .literal} is a disabled/solid point
([GH-113988](https://github.com/godotengine/godot/pull/113988){.reference
.external}).
:::
::::
::::::::::::

::::::::: {#changed-defaults .section}
# Changed defaults

The following default values have been changed. If your project relies
on the previous defaults, you may need to explicitly set them to the old
values.

::: {.admonition .note}
Note

The default rendering driver on Windows for **newly created** projects
is now :abbr:\`D3D12 (Direct3D 12)\`
([GH-113213](https://github.com/godotengine/godot/pull/113213){.reference
.external}). This can be changed in Project Settings under
`rendering/rendering_device/driver.windows`{.docutils .literal}.
:::

::: {.admonition .note}
Note

The default 3D physics engine for **newly created** projects is now Jolt
Physics
([GH-105737](https://github.com/godotengine/godot/pull/105737){.reference
.external}). This can be changed in Project Settings under
`physics/3d/physics_engine`{.docutils .literal}.
:::

:::: {#d-1 .section}
## 3D

  ------------------------------------------------------------------------------------------------------------------------------------------------------
  Member                                  Old Value          New Value        Introduced
  --------------------------------------- ------------------ ---------------- --------------------------------------------------------------------------
  **MeshInstance3D**                                                           

  Property `skeleton`{.docutils .literal} NodePath(\"..\")   NodePath(\"\")   [GH-112267](https://github.com/godotengine/godot/pull/112267){.reference
                                                                              .external}
  ------------------------------------------------------------------------------------------------------------------------------------------------------

::: {.admonition .note}
Note

The default value of `skeleton`{.docutils .literal} has changed. Enable
`animation/compatibility/default_parent_skeleton_in_mesh_instance_3d`{.docutils
.literal} in Project Settings if the old behavior is needed for
compatibility.
:::
::::

::: {#rendering-2 .section}
## Rendering

  -------------------------------------------------------------------------------------------------------------------------------------------------------------------------
  Member                                                               Old Value    New Value    Introduced
  -------------------------------------------------------------------- ------------ ------------ --------------------------------------------------------------------------
  **ProjectSettings**                                                                             

  Property                                                             8            7            [GH-107902](https://github.com/godotengine/godot/pull/107902){.reference
  `rendering/reflections/sky_reflections/roughness_layers`{.docutils                             .external}
  .literal}                                                                                      

  Property                                                             613          618          [GH-114043](https://github.com/godotengine/godot/pull/114043){.reference
  `rendering/rendering_device/d3d12/agility_sdk_version`{.docutils                               .external}
  .literal}                                                                                      

  **Environment**                                                                                 

  Property `glow_blend_mode`{.docutils .literal}                       2            1            [GH-110671](https://github.com/godotengine/godot/pull/110671){.reference
                                                                                                 .external}

  Property `glow_intensity`{.docutils .literal}                        0.8          0.3          [GH-110671](https://github.com/godotengine/godot/pull/110671){.reference
                                                                                                 .external}

  Property `glow_levels/2`{.docutils .literal}                         0.0          0.8          [GH-110671](https://github.com/godotengine/godot/pull/110671){.reference
                                                                                                 .external}

  Property `glow_levels/3`{.docutils .literal}                         1.0          0.4          [GH-110671](https://github.com/godotengine/godot/pull/110671){.reference
                                                                                                 .external}

  Property `glow_levels/4`{.docutils .literal}                         0.0          0.1          [GH-110671](https://github.com/godotengine/godot/pull/110671){.reference
                                                                                                 .external}

  Property `glow_levels/5`{.docutils .literal}                         1.0          0.0          [GH-110671](https://github.com/godotengine/godot/pull/110671){.reference
                                                                                                 .external}

  Property `ssr_depth_tolerance`{.docutils .literal}                   0.2          0.5          [GH-111210](https://github.com/godotengine/godot/pull/111210){.reference
                                                                                                 .external}
  -------------------------------------------------------------------------------------------------------------------------------------------------------------------------
:::

::: {#gui-nodes-1 .section}
## GUI nodes

  --------------------------------------------------------------------------------------------------------------------------------------------
  Property/Parameter                      Old Value    New Value    Introduced
  --------------------------------------- ------------ ------------ --------------------------------------------------------------------------
  **PopupMenu**                                                      

  Property                                0.3          0.2          [GH-110256](https://github.com/godotengine/godot/pull/110256){.reference
  `submenu_popup_delay`{.docutils                                   .external}
  .literal}                                                         

  **ResourceImporterCSVTranslation**                                 

  Property `compress`{.docutils .literal} true         1            [GH-112073](https://github.com/godotengine/godot/pull/112073){.reference
                                                                    .external}
  --------------------------------------------------------------------------------------------------------------------------------------------
:::
:::::::::
::::::::::::::::::::::::::::::
