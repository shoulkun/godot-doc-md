:::::::::::::::::::::::::::::: {#upgrading-from-godot-4-4-to-godot-4-5 .document}
[]{#doc-upgrading-to-godot-4-5}

# Upgrading from Godot 4.4 to Godot 4.5 {#upgrading-from-godot-4.4-to-godot-4.5 .title}

For most games and apps made with 4.4 it should be relatively safe to
migrate to 4.5. This page intends to cover everything you need to pay
attention to when migrating your project.

::::::::::::: {#breaking-changes .section}
# Breaking changes

If you are migrating from 4.4 to 4.5, the breaking changes listed here
might affect you. Changes are grouped by areas/systems.

::: {.admonition .warning}
Warning

In order to support [new Google Play
requirements](https://android-developers.googleblog.com/2025/05/prepare-play-apps-for-devices-with-16kb-page-size.html){.reference
.external} Android now requires targeting .NET 9 when exporting C#
projects to Android, other platforms continue to use .NET 8 as the
minimum required version but newer versions are supported and
encouraged.

If you are using C# in your project and want to export to Android, you
will need to upgrade your project to .NET 9 (see [Upgrading to a new
.NET
version](https://learn.microsoft.com/en-us/dotnet/core/install/upgrade){.reference
.external} for instructions).
:::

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
  **JSONRPC**                                                                          

  Method `set_scope`{.docutils .literal}       \|❌\|       \|❌ with    \|❌ with    [GH-104890](https://github.com/godotengine/godot/pull/104890){.reference
  replaced by `set_method`{.docutils .literal}              stub\|       stub\|       .external}

  **Node**                                                                             

  Method `get_rpc_config`{.docutils .literal}  \|❌\|       \|✔️ with    \|✔️ with    [GH-106848](https://github.com/godotengine/godot/pull/106848){.reference
  renamed to `get_node_rpc_config`{.docutils                compat\|     compat\|     .external}
  .literal}                                                                           

  Method `set_name`{.docutils .literal}        \|✔️\|       \|✔️ with    \|✔️ with    [GH-76560](https://github.com/godotengine/godot/pull/76560){.reference
  changes `name`{.docutils .literal} parameter              compat\|     compat\|     .external}
  type from `String`{.docutils .literal} to                                           
  `StringName`{.docutils .literal}                                                    
  --------------------------------------------------------------------------------------------------------------------------------------------------------------
:::

:::: {#rendering .section}
## Rendering

  --------------------------------------------------------------------------------------------------------------------------------------------------------------------
  Change                                             GDScript     C# Binary    C# Source    Introduced
                                                     Compatible   Compatible   Compatible   
  -------------------------------------------------- ------------ ------------ ------------ --------------------------------------------------------------------------
  **DisplayServer**                                                                          

  Method `file_dialog_show`{.docutils .literal} adds \|✔️\|       \|✔️ with    \|✔️ with    [GH-98194](https://github.com/godotengine/godot/pull/98194){.reference
  a new `parent_window_id`{.docutils .literal}                    compat\|     compat\|     .external}
  optional parameter                                                                        

  Method `file_dialog_with_options_show`{.docutils   \|✔️\|       \|✔️ with    \|✔️ with    [GH-98194](https://github.com/godotengine/godot/pull/98194){.reference
  .literal} adds a new `parent_window_id`{.docutils               compat\|     compat\|     .external}
  .literal} optional parameter                                                              

  **RenderingDevice**                                                                        

  Method `texture_create_from_extension`{.docutils   \|✔️\|       \|✔️ with    \|✔️ with    [GH-105570](https://github.com/godotengine/godot/pull/105570){.reference
  .literal} adds a new `mipmaps`{.docutils .literal}              compat\|     compat\|     .external}
  optional parameter                                                                        

  **RenderingServer**                                                                        

  Method                                             \|❌\|       \|✔️ with    \|✔️ with    [GH-104269](https://github.com/godotengine/godot/pull/104269){.reference
  `instance_reset_physics_interpolation`{.docutils                compat\|     compat\|     .external}
  .literal} removed                                                                         

  Method `instance_set_interpolated`{.docutils       \|❌\|       \|✔️ with    \|✔️ with    [GH-104269](https://github.com/godotengine/godot/pull/104269){.reference
  .literal} removed                                               compat\|     compat\|     .external}
  --------------------------------------------------------------------------------------------------------------------------------------------------------------------

::: {.admonition .note}
Note

In C#, the enum `RenderingDevice.Features`{.docutils .literal} breaks
compatibility because of the way the bindings generator detects the enum
prefix. New members were added to the enum in
[GH-103941](https://github.com/godotengine/godot/pull/103941){.reference
.external} that caused the enum member `Address`{.docutils .literal} to
be renamed to `BufferDeviceAddress`{.docutils .literal}.
:::
::::

:::: {#gltf .section}
## GLTF

  ----------------------------------------------------------------------------------------------------------------------------------------------------------------
  Change                                         GDScript     C# Binary    C# Source    Introduced
                                                 Compatible   Compatible   Compatible   
  ---------------------------------------------- ------------ ------------ ------------ --------------------------------------------------------------------------
  **GLTFAccessor**                                                                       

  Property `byte_offset`{.docutils .literal}     \|✔️\|       \|❌\|       \|❌\|       [GH-106220](https://github.com/godotengine/godot/pull/106220){.reference
  changes type metadata from `int32`{.docutils                                          .external}
  .literal} to `int64`{.docutils .literal}                                              

  Property `component_type`{.docutils .literal}  \|✔️\|       \|❌\|       \|❌\|       [GH-106220](https://github.com/godotengine/godot/pull/106220){.reference
  changes type from `int`{.docutils .literal} to                                        .external}
  [`GLTFAccessor::GLTFComponentType`{.docutils                                          
  .literal}](.pre)                                                                      

  Property `count`{.docutils .literal} changes   \|✔️\|       \|❌\|       \|❌\|       [GH-106220](https://github.com/godotengine/godot/pull/106220){.reference
  type metadata from `int32`{.docutils .literal}                                        .external}
  to `int64`{.docutils .literal}                                                        

  Property `sparse_count`{.docutils .literal}    \|✔️\|       \|❌\|       \|❌\|       [GH-106220](https://github.com/godotengine/godot/pull/106220){.reference
  changes type metadata from `int32`{.docutils                                          .external}
  .literal} to `int64`{.docutils .literal}                                              

  Property                                       \|✔️\|       \|❌\|       \|❌\|       [GH-106220](https://github.com/godotengine/godot/pull/106220){.reference
  `sparse_indices_byte_offset`{.docutils                                                .external}
  .literal} changes type metadata from                                                  
  `int32`{.docutils .literal} to                                                        
  `int64`{.docutils .literal}                                                           

  Property                                       \|✔️\|       \|❌\|       \|❌\|       [GH-106220](https://github.com/godotengine/godot/pull/106220){.reference
  `sparse_indices_component_type`{.docutils                                             .external}
  .literal} changes type from `int`{.docutils                                           
  .literal} to                                                                          
  [`GLTFAccessor::GLTFComponentType`{.docutils                                          
  .literal}](.pre)                                                                      

  Property `sparse_values_byte_offset`{.docutils \|✔️\|       \|❌\|       \|❌\|       [GH-106220](https://github.com/godotengine/godot/pull/106220){.reference
  .literal} changes type metadata from                                                  .external}
  `int32`{.docutils .literal} to                                                        
  `int64`{.docutils .literal}                                                           

  **GLTFBufferView**                                                                     

  Property `byte_length`{.docutils .literal}     \|✔️\|       \|❌\|       \|❌\|       [GH-106220](https://github.com/godotengine/godot/pull/106220){.reference
  changes type metadata from `int32`{.docutils                                          .external}
  .literal} to `int64`{.docutils .literal}                                              

  Property `byte_offset`{.docutils .literal}     \|✔️\|       \|❌\|       \|❌\|       [GH-106220](https://github.com/godotengine/godot/pull/106220){.reference
  changes type metadata from `int32`{.docutils                                          .external}
  .literal} to `int64`{.docutils .literal}                                              

  Property `byte_stride`{.docutils .literal}     \|✔️\|       \|❌\|       \|❌\|       [GH-106220](https://github.com/godotengine/godot/pull/106220){.reference
  changes type metadata from `int32`{.docutils                                          .external}
  .literal} to `int64`{.docutils .literal}                                              
  ----------------------------------------------------------------------------------------------------------------------------------------------------------------

::: {.admonition .note}
Note

As a result of changing the type metadata, the C# bindings changed the
type from `int`{.docutils .literal} (32-bytes) to `long`{.docutils
.literal} (64-bytes).
:::
::::

::: {#text .section}
## Text

  --------------------------------------------------------------------------------------------------------------------------------------------------------------
  Change                                       GDScript     C# Binary    C# Source    Introduced
                                               Compatible   Compatible   Compatible   
  -------------------------------------------- ------------ ------------ ------------ --------------------------------------------------------------------------
  **CanvasItem**                                                                       

  Method `draw_char`{.docutils .literal} adds  \|✔️\|       \|✔️ with    \|✔️ with    [GH-104872](https://github.com/godotengine/godot/pull/104872){.reference
  a new `oversampling`{.docutils .literal}                  compat\|     compat\|     .external}
  optional parameter                                                                  

  Method `draw_char_outline`{.docutils         \|✔️\|       \|✔️ with    \|✔️ with    [GH-104872](https://github.com/godotengine/godot/pull/104872){.reference
  .literal} adds a new                                      compat\|     compat\|     .external}
  `oversampling`{.docutils .literal} optional                                         
  parameter                                                                           

  Method `draw_multiline_string`{.docutils     \|✔️\|       \|✔️ with    \|✔️ with    [GH-104872](https://github.com/godotengine/godot/pull/104872){.reference
  .literal} adds a new                                      compat\|     compat\|     .external}
  `oversampling`{.docutils .literal} optional                                         
  parameter                                                                           

  Method                                       \|✔️\|       \|✔️ with    \|✔️ with    [GH-104872](https://github.com/godotengine/godot/pull/104872){.reference
  `draw_multiline_string_outline`{.docutils                 compat\|     compat\|     .external}
  .literal} adds a new                                                                
  `oversampling`{.docutils .literal} optional                                         
  parameter                                                                           

  Method `draw_string`{.docutils .literal}     \|✔️\|       \|✔️ with    \|✔️ with    [GH-104872](https://github.com/godotengine/godot/pull/104872){.reference
  adds a new `oversampling`{.docutils                       compat\|     compat\|     .external}
  .literal} optional parameter                                                        

  Method `draw_string_outline`{.docutils       \|✔️\|       \|✔️ with    \|✔️ with    [GH-104872](https://github.com/godotengine/godot/pull/104872){.reference
  .literal} adds a new                                      compat\|     compat\|     .external}
  `oversampling`{.docutils .literal} optional                                         
  parameter                                                                           

  **Font**                                                                             

  Method `draw_char`{.docutils .literal} adds  \|✔️\|       \|✔️ with    \|✔️ with    [GH-104872](https://github.com/godotengine/godot/pull/104872){.reference
  a new `oversampling`{.docutils .literal}                  compat\|     compat\|     .external}
  optional parameter                                                                  

  Method `draw_char_outline`{.docutils         \|✔️\|       \|✔️ with    \|✔️ with    [GH-104872](https://github.com/godotengine/godot/pull/104872){.reference
  .literal} adds a new                                      compat\|     compat\|     .external}
  `oversampling`{.docutils .literal} optional                                         
  parameter                                                                           

  Method `draw_multiline_string`{.docutils     \|✔️\|       \|✔️ with    \|✔️ with    [GH-104872](https://github.com/godotengine/godot/pull/104872){.reference
  .literal} adds a new                                      compat\|     compat\|     .external}
  `oversampling`{.docutils .literal} optional                                         
  parameter                                                                           

  Method                                       \|✔️\|       \|✔️ with    \|✔️ with    [GH-104872](https://github.com/godotengine/godot/pull/104872){.reference
  `draw_multiline_string_outline`{.docutils                 compat\|     compat\|     .external}
  .literal} adds a new                                                                
  `oversampling`{.docutils .literal} optional                                         
  parameter                                                                           

  Method `draw_string`{.docutils .literal}     \|✔️\|       \|✔️ with    \|✔️ with    [GH-104872](https://github.com/godotengine/godot/pull/104872){.reference
  adds a new `oversampling`{.docutils                       compat\|     compat\|     .external}
  .literal} optional parameter                                                        

  Method `draw_string_outline`{.docutils       \|✔️\|       \|✔️ with    \|✔️ with    [GH-104872](https://github.com/godotengine/godot/pull/104872){.reference
  .literal} adds a new                                      compat\|     compat\|     .external}
  `oversampling`{.docutils .literal} optional                                         
  parameter                                                                           

  **RichTextLabel**                                                                    

  Method `add_image`{.docutils .literal} adds  \|✔️\|       \|✔️ with    \|✔️ with    [GH-76829](https://github.com/godotengine/godot/pull/76829){.reference
  a new `alt_text`{.docutils .literal}                      compat\|     compat\|     .external}
  optional parameter                                                                  

  Method `add_image`{.docutils .literal}       \|✔️\|       \|✔️ with    \|✔️ with    [GH-107347](https://github.com/godotengine/godot/pull/107347){.reference
  replaced `size_in_percent`{.docutils                      compat\|     compat\|     .external}
  .literal} parameter by                                                              
  `width_in_percent`{.docutils .literal} and                                          
  `height_in_percent`{.docutils .literal}                                             

  Method `push_strikethrough`{.docutils        \|✔️\|       \|✔️ with    \|✔️ with    [GH-106300](https://github.com/godotengine/godot/pull/106300){.reference
  .literal} adds optional `color`{.docutils                 compat\|     compat\|     .external}
  .literal} parameter                                                                 

  Method `push_table`{.docutils .literal} adds \|✔️\|       \|✔️ with    \|✔️ with    [GH-76829](https://github.com/godotengine/godot/pull/76829){.reference
  a new `name`{.docutils .literal} optional                 compat\|     compat\|     .external}
  parameter                                                                           

  Method `push_underline`{.docutils .literal}  \|✔️\|       \|✔️ with    \|✔️ with    [GH-106300](https://github.com/godotengine/godot/pull/106300){.reference
  adds optional `color`{.docutils .literal}                 compat\|     compat\|     .external}
  parameter                                                                           

  Method `update_image`{.docutils .literal}    \|✔️\|       \|✔️ with    \|✔️ with    [GH-107347](https://github.com/godotengine/godot/pull/107347){.reference
  replaced `size_in_percent`{.docutils                      compat\|     compat\|     .external}
  .literal} parameter by                                                              
  `width_in_percent`{.docutils .literal} and                                          
  `height_in_percent`{.docutils .literal}                                             

  **TextLine**                                                                         

  Method `draw`{.docutils .literal} adds a new \|✔️\|       \|✔️ with    \|✔️ with    [GH-104872](https://github.com/godotengine/godot/pull/104872){.reference
  `oversampling`{.docutils .literal} optional               compat\|     compat\|     .external}
  parameter                                                                           

  Method `draw_outline`{.docutils .literal}    \|✔️\|       \|✔️ with    \|✔️ with    [GH-104872](https://github.com/godotengine/godot/pull/104872){.reference
  adds a new `oversampling`{.docutils                       compat\|     compat\|     .external}
  .literal} optional parameter                                                        

  **TextParagraph**                                                                    

  Method `draw`{.docutils .literal} adds a new \|✔️\|       \|✔️ with    \|✔️ with    [GH-104872](https://github.com/godotengine/godot/pull/104872){.reference
  `oversampling`{.docutils .literal} optional               compat\|     compat\|     .external}
  parameter                                                                           

  Method `draw_dropcap`{.docutils .literal}    \|✔️\|       \|✔️ with    \|✔️ with    [GH-104872](https://github.com/godotengine/godot/pull/104872){.reference
  adds a new `oversampling`{.docutils                       compat\|     compat\|     .external}
  .literal} optional parameter                                                        

  Method `draw_dropcap_outline`{.docutils      \|✔️\|       \|✔️ with    \|✔️ with    [GH-104872](https://github.com/godotengine/godot/pull/104872){.reference
  .literal} adds a new                                      compat\|     compat\|     .external}
  `oversampling`{.docutils .literal} optional                                         
  parameter                                                                           

  Method `draw_line`{.docutils .literal} adds  \|✔️\|       \|✔️ with    \|✔️ with    [GH-104872](https://github.com/godotengine/godot/pull/104872){.reference
  a new `oversampling`{.docutils .literal}                  compat\|     compat\|     .external}
  optional parameter                                                                  

  Method `draw_line_outline`{.docutils         \|✔️\|       \|✔️ with    \|✔️ with    [GH-104872](https://github.com/godotengine/godot/pull/104872){.reference
  .literal} adds a new                                      compat\|     compat\|     .external}
  `oversampling`{.docutils .literal} optional                                         
  parameter                                                                           

  Method `draw_outline`{.docutils .literal}    \|✔️\|       \|✔️ with    \|✔️ with    [GH-104872](https://github.com/godotengine/godot/pull/104872){.reference
  adds a new `oversampling`{.docutils                       compat\|     compat\|     .external}
  .literal} optional parameter                                                        

  **TextServer**                                                                       

  Method `font_draw_glyph`{.docutils .literal} \|✔️\|       \|✔️ with    \|✔️ with    [GH-104872](https://github.com/godotengine/godot/pull/104872){.reference
  adds a new `oversampling`{.docutils                       compat\|     compat\|     .external}
  .literal} optional parameter                                                        

  Method `font_draw_glyph_outline`{.docutils   \|✔️\|       \|✔️ with    \|✔️ with    [GH-104872](https://github.com/godotengine/godot/pull/104872){.reference
  .literal} adds a new                                      compat\|     compat\|     .external}
  `oversampling`{.docutils .literal} optional                                         
  parameter                                                                           

  Method `shaped_text_draw`{.docutils          \|✔️\|       \|✔️ with    \|✔️ with    [GH-104872](https://github.com/godotengine/godot/pull/104872){.reference
  .literal} adds a new                                      compat\|     compat\|     .external}
  `oversampling`{.docutils .literal} optional                                         
  parameter                                                                           

  Method `shaped_text_draw_outline`{.docutils  \|✔️\|       \|✔️ with    \|✔️ with    [GH-104872](https://github.com/godotengine/godot/pull/104872){.reference
  .literal} adds a new                                      compat\|     compat\|     .external}
  `oversampling`{.docutils .literal} optional                                         
  parameter                                                                           

  **TreeItem**                                                                         

  Method `add_button`{.docutils .literal} adds \|✔️\|       \|✔️ with    \|✔️ with    [GH-76829](https://github.com/godotengine/godot/pull/76829){.reference
  a new `alt_text`{.docutils .literal}                      compat\|     compat\|     .external}
  optional parameter                                                                  

  **TextServerExtension**                                                              

  Method `_font_draw_glyph`{.docutils          \|❌\|       \|❌\|       \|❌\|       [GH-104872](https://github.com/godotengine/godot/pull/104872){.reference
  .literal} adds a new                                                                .external}
  `oversampling`{.docutils .literal} optional                                         
  parameter                                                                           

  Method `_font_draw_glyph_outline`{.docutils  \|❌\|       \|❌\|       \|❌\|       [GH-104872](https://github.com/godotengine/godot/pull/104872){.reference
  .literal} adds a new                                                                .external}
  `oversampling`{.docutils .literal} optional                                         
  parameter                                                                           

  Method `_shaped_text_draw`{.docutils         \|❌\|       \|❌\|       \|❌\|       [GH-104872](https://github.com/godotengine/godot/pull/104872){.reference
  .literal} adds a new                                                                .external}
  `oversampling`{.docutils .literal} optional                                         
  parameter                                                                           

  Method `_shaped_text_draw_outline`{.docutils \|❌\|       \|❌\|       \|❌\|       [GH-104872](https://github.com/godotengine/godot/pull/104872){.reference
  .literal} adds a new                                                                .external}
  `oversampling`{.docutils .literal} optional                                         
  parameter                                                                           
  --------------------------------------------------------------------------------------------------------------------------------------------------------------
:::

:::: {#xr .section}
## XR

  ---------------------------------------------------------------------------------------------------------------------------------------------------------------------
  Change                                              GDScript     C# Binary    C# Source    Introduced
                                                      Compatible   Compatible   Compatible   
  --------------------------------------------------- ------------ ------------ ------------ --------------------------------------------------------------------------
  **OpenXRAPIExtension**                                                                      

  Method                                              \|✔️\|       \|✔️ with    \|✔️ with    [GH-104087](https://github.com/godotengine/godot/pull/104087){.reference
  `register_composition_layer_provider`{.docutils                  compat\|     compat\|     .external}
  .literal} changes `extension`{.docutils .literal}                                          
  parameter type from                                                                        
  `OpenXRExtensionWrapperExtension`{.docutils                                                
  .literal} to `OpenXRExtensionWrapper`{.docutils                                            
  .literal}                                                                                  

  Method                                              \|✔️\|       \|✔️ with    \|✔️ with    [GH-104087](https://github.com/godotengine/godot/pull/104087){.reference
  `register_projection_views_extension`{.docutils                  compat\|     compat\|     .external}
  .literal} changes `extension`{.docutils .literal}                                          
  parameter type from                                                                        
  `OpenXRExtensionWrapperExtension`{.docutils                                                
  .literal} to `OpenXRExtensionWrapper`{.docutils                                            
  .literal}                                                                                  

  Method                                              \|✔️\|       \|✔️ with    \|✔️ with    [GH-104087](https://github.com/godotengine/godot/pull/104087){.reference
  `unregister_composition_layer_provider`{.docutils                compat\|     compat\|     .external}
  .literal} changes `extension`{.docutils .literal}                                          
  parameter type from                                                                        
  `OpenXRExtensionWrapperExtension`{.docutils                                                
  .literal} to `OpenXRExtensionWrapper`{.docutils                                            
  .literal}                                                                                  

  Method                                              \|✔️\|       \|✔️ with    \|✔️ with    [GH-104087](https://github.com/godotengine/godot/pull/104087){.reference
  `unregister_projection_views_extension`{.docutils                compat\|     compat\|     .external}
  .literal} changes `extension`{.docutils .literal}                                          
  parameter type from                                                                        
  `OpenXRExtensionWrapperExtension`{.docutils                                                
  .literal} to `OpenXRExtensionWrapper`{.docutils                                            
  .literal}                                                                                  

  **OpenXRBindingModifierEditor**                                                             

  Type `OpenXRBindingModifierEditor`{.docutils        \|❌\|       \|❌\|       \|❌\|       [GH-103869](https://github.com/godotengine/godot/pull/103869){.reference
  .literal} changed API type from Core to Editor                                             .external}

  **OpenXRInteractionProfileEditor**                                                          

  Type `OpenXRInteractionProfileEditor`{.docutils     \|❌\|       \|❌\|       \|❌\|       [GH-103869](https://github.com/godotengine/godot/pull/103869){.reference
  .literal} changed API type from Core to Editor                                             .external}

  **OpenXRInteractionProfileEditorBase**                                                      

  Type `OpenXRInteractionProfileEditorBase`{.docutils \|❌\|       \|❌\|       \|❌\|       [GH-103869](https://github.com/godotengine/godot/pull/103869){.reference
  .literal} changed API type from Core to Editor                                             .external}
  ---------------------------------------------------------------------------------------------------------------------------------------------------------------------

::: {.admonition .note}
Note

Classes `OpenXRBindingModifierEditor`{.docutils .literal},
`OpenXRInteractionProfileEditor`{.docutils .literal}, and
`OpenXRInteractionProfileEditorBase`{.docutils .literal} are only
available in the editor. Using them outside of the editor will result in
a compilation error.

In C#, this means the types are moved from the `GodotSharp`{.docutils
.literal} assembly to the `GodotSharpEditor`{.docutils .literal}
assembly. Make sure to wrap code that uses these types in a
`#if TOOLS`{.docutils .literal} block to ensure they are not included in
an exported game.

**This change was also backported to 4.4.1.**
:::
::::

::: {#editor-plugins .section}
## Editor plugins

  --------------------------------------------------------------------------------------------------------------------------------------------------------------
  Change                                       GDScript     C# Binary    C# Source    Introduced
                                               Compatible   Compatible   Compatible   
  -------------------------------------------- ------------ ------------ ------------ --------------------------------------------------------------------------
  **EditorExportPlatform**                                                             

  Method `get_forced_export_files`{.docutils   \|✔️\|       \|✔️ with    \|✔️ with    [GH-71542](https://github.com/godotengine/godot/pull/71542){.reference
  .literal} adds a new `preset`{.docutils                   compat\|     compat\|     .external}
  .literal} optional parameter                                                        

  **EditorUndoRedoManager**                                                            

  Method `create_action`{.docutils .literal}   \|✔️\|       \|✔️ with    \|✔️ with    [GH-106121](https://github.com/godotengine/godot/pull/106121){.reference
  adds a new `mark_unsaved`{.docutils                       compat\|     compat\|     .external}
  .literal} optional parameter                                                        

  **EditorExportPlatformExtension**                                                    

  Method `_get_option_icon`{.docutils          \|✔️\|       \|❌\|       \|❌\|       [GH-108825](https://github.com/godotengine/godot/pull/108825){.reference
  .literal} changes return type from                                                  .external}
  `ImageTexture`{.docutils .literal} to                                               
  `Texture2D`{.docutils .literal}                                                     
  --------------------------------------------------------------------------------------------------------------------------------------------------------------
:::
:::::::::::::

:::::::::::::::::: {#behavior-changes .section}
# Behavior changes

In 4.5, some behavior changes have been introduced, which might require
you to adjust your project.

::: {#tilemaplayer .section}
## TileMapLayer

:ref:\`TileMapLayer.get_coords_for_body_rid()
\<class_TileMapLayer_method_get_coords_for_body_rid\>\` will return
different values in 4.5 compared to 4.4, as TileMapLayer physics
chunking is enabled by default. Higher values of
:ref:\`TileMapLayer.physics_quadrant_size
\<class_TileMapLayer_property_physics_quadrant_size\>\` will make this
function less precise. To get the exact cell coordinates like in 4.4 and
prior versions, you need to set
:ref:\`TileMapLayer.physics_quadrant_size
\<class_TileMapLayer_property_physics_quadrant_size\>\` to `1`{.docutils
.literal}, which disables physics chunking.
:::

::: {#d-model-import .section}
## 3D Model Import

A fix has been made to the 3D model importers to correctly handle
non-joint nodes within a skeleton hierarchy
([GH-104184](https://github.com/godotengine/godot/pull/104184){.reference
.external}). To preserve compatibility, the default behavior is to
import existing files with the same behavior as before
([GH-107352](https://github.com/godotengine/godot/pull/107352){.reference
.external}). New `.gltf`{.docutils .literal}, `.glb`{.docutils
.literal}, `.blend`{.docutils .literal}, and `.fbx`{.docutils .literal}
files (without a corresponding `.import`{.docutils .literal} file) will
be imported with the new behavior. However, for existing files, if you
want to use the new behavior, you must change the \"Naming Version\"
option at the bottom of the Import dock:

![](../tutorials/img/gltf_naming_version.webp)
:::

:::::::: {#core-1 .section}
## Core

::: {.admonition .note}
Note

:ref:\`Resource.duplicate(true) \<class_Resource_method_duplicate\>\`
(which performs deep duplication) now only duplicates resources internal
to the resource file it\'s called on. In 4.4, this duplicated everything
instead, including external resources. If you were deep-duplicating a
resource that contained references to other external resources, those
external resources aren\'t duplicated anymore. You must call
:ref:\`Resource.duplicate_deep(DEEP_DUPLICATE_ALL)
\<class_Resource_method_duplicate_deep\>\` instead to keep the old
behavior.
:::

::: {.admonition .note}
Note

:ref:\`ProjectSettings.add_property_info()
\<class_ProjectSettings_method_add_property_info\>\` now prints a
warning when the dictionary parameter has missing keys or invalid keys.
Most importantly, it will now warn when a `usage`{.docutils .literal}
key is passed, as this key is not used. This was also the case before
4.5, but it was silently ignored instead. As a reminder, to set property
usage information correctly, you must use
:ref:\`ProjectSettings.set_as_basic()
\<class_ProjectSettings_method_set_as_basic\>\`,
:ref:\`ProjectSettings.set_restart_if_changed()
\<class_ProjectSettings_method_set_restart_if_changed\>\`, or
:ref:\`ProjectSettings.set_as_internal()
\<class_ProjectSettings_method_set_as_internal\>\` instead.
:::

::: {.admonition .note}
Note

In C#, `StringExtensions.PathJoin`{.docutils .literal} now avoids adding
an extra path separator when the original string is empty, or when the
appended path starts with a path separator
([GH-105281](https://github.com/godotengine/godot/pull/105281){.reference
.external}).
:::

::: {.admonition .note}
Note

In C#, `StringExtensions.GetExtension`{.docutils .literal} now returns
an empty string instead of the original string when the original string
does not contain an extension
([GH-108041](https://github.com/godotengine/godot/pull/108041){.reference
.external}).
:::

::: {.admonition .note}
Note

In C#, the `Quaternion(Vector3, Vector3)`{.docutils .literal}
constructor now correctly creates a quaternion representing the shortest
arc between the two input vectors. Previously, it would return incorrect
values for certain inputs
([GH-107618](https://github.com/godotengine/godot/pull/107618){.reference
.external}).
:::
::::::::

::::: {#navigation .section}
## Navigation

::: {.admonition .note}
Note

By default, the regions in a NavigationServer map now update
asynchronously using threads to improve performance. This can cause
additional delay in the update due to thread synchronisation. The
asynchronous region update can be toggled with the
`navigation/world/region_use_async_iterations`{.docutils .literal}
project setting.
:::

::: {.admonition .note}
Note

The merging of navmeshes in the NavigationServer has changed processing
order. Regions now merge and cache internal navmeshes first, then the
remaining free edges are merged by the navigation map. If a project had
navigation map synchronisation errors before, it might now have shifted
affected edges, making already existing errors in a layout more
noticeable in the pathfinding. The
`navigation/2d_or_3d/merge_rasterizer_cell_scale`{.docutils .literal}
project setting can be set to a lower value to increase the detail of
the rasterization grid (with 0.01 being the smallest cell size
possible). If edge merge errors still persist with the lowest possible
rasterization scale value, the error may be caused by overlap: two
navmeshes are stacked on top of each other, causing geometry conflict.
:::
:::::

:::: {#physics .section}
## Physics

::: {.admonition .note}
Note

When the 3D physics engine is set to Jolt Physics, you will now always
have overlaps between `Area3D`{.docutils .literal} and static bodies
reported by default, as the
`physics/jolt_physics_3d/simulation/areas_detect_static_bodies`{.docutils
.literal} project setting has been removed
([GH-105746](https://github.com/godotengine/godot/pull/105746){.reference
.external}). If you still want such overlaps to be ignored, you will
need to change the collision mask or layer of either the
`Area3D`{.docutils .literal} or the static body instead.
:::
::::

:::: {#text-1 .section}
## Text

::: {.admonition .note}
Note

In GDScript, calls to functions [`RichTextLabel::add_image`{.docutils
.literal}](.pre) and [`RichTextLabel::update_image`{.docutils
.literal}](.pre) will continue to work, but the
`size_in_percent`{.docutils .literal} argument will now be used as the
value for `width_in_percent`{.docutils .literal} and
`height_in_percent`{.docutils .literal} will default to
`false`{.docutils .literal}
([GH-107347](https://github.com/godotengine/godot/pull/107347){.reference
.external}). To restore the previous behavior, you can explicitly set
`height_in_percent`{.docutils .literal} to the same value you were
passing as `size_in_percent`{.docutils .literal}.
:::
::::
::::::::::::::::::
::::::::::::::::::::::::::::::
