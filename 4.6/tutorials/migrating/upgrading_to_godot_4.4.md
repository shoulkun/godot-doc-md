:::::::::::::::::::::: {#upgrading-from-godot-4-3-to-godot-4-4 .document}
[]{#doc-upgrading-to-godot-4-4}

# Upgrading from Godot 4.3 to Godot 4.4 {#upgrading-from-godot-4.3-to-godot-4.4 .title}

For most games and apps made with 4.3 it should be relatively safe to
migrate to 4.4. This page intends to cover everything you need to pay
attention to when migrating your project.

:::::::::::: {#breaking-changes .section}
# Breaking changes

If you are migrating from 4.3 to 4.4, the breaking changes listed here
might affect you. Changes are grouped by areas/systems.

This article indicates whether each breaking change affects GDScript and
whether the C# breaking change is *binary compatible* or *source
compatible*:

- **Binary compatible** - Existing binaries will load and execute
  successfully without recompilation, and the run-time behavior won\'t
  change.
- **Source compatible** - Source code will compile successfully without
  changes when upgrading Godot.

:::: {#core .section}
## Core

  ------------------------------------------------------------------------------------------------------------------------------------------------------------
  Change                                       GDScript     C# Binary    C# Source    Introduced
                                               Compatible   Compatible   Compatible   
  -------------------------------------------- ------------ ------------ ------------ ------------------------------------------------------------------------
  **FileAccess**                                                                       

  Method `open_encrypted`{.docutils .literal}  \|✔️\|       \|✔️ with    \|✔️ with    [GH-98918](https://github.com/godotengine/godot/pull/98918){.reference
  adds a new `iv`{.docutils .literal} optional              compat\|     compat\|     .external}
  parameter                                                                           

  Method `store_8`{.docutils .literal} changes \|✔️\|       \|❌\|       \|✔️\|       [GH-78289](https://github.com/godotengine/godot/pull/78289){.reference
  return type from `void`{.docutils .literal}                                         .external}
  to `bool`{.docutils .literal}                                                       

  Method `store_16`{.docutils .literal}        \|✔️\|       \|❌\|       \|✔️\|       [GH-78289](https://github.com/godotengine/godot/pull/78289){.reference
  changes return type from `void`{.docutils                                           .external}
  .literal} to `bool`{.docutils .literal}                                             

  Method `store_32`{.docutils .literal}        \|✔️\|       \|❌\|       \|✔️\|       [GH-78289](https://github.com/godotengine/godot/pull/78289){.reference
  changes return type from `void`{.docutils                                           .external}
  .literal} to `bool`{.docutils .literal}                                             

  Method `store_64`{.docutils .literal}        \|✔️\|       \|❌\|       \|✔️\|       [GH-78289](https://github.com/godotengine/godot/pull/78289){.reference
  changes return type from `void`{.docutils                                           .external}
  .literal} to `bool`{.docutils .literal}                                             

  Method `store_buffer`{.docutils .literal}    \|✔️\|       \|❌\|       \|✔️\|       [GH-78289](https://github.com/godotengine/godot/pull/78289){.reference
  changes return type from `void`{.docutils                                           .external}
  .literal} to `bool`{.docutils .literal}                                             

  Method `store_csv_line`{.docutils .literal}  \|✔️\|       \|❌\|       \|✔️\|       [GH-78289](https://github.com/godotengine/godot/pull/78289){.reference
  changes return type from `void`{.docutils                                           .external}
  .literal} to `bool`{.docutils .literal}                                             

  Method `store_double`{.docutils .literal}    \|✔️\|       \|❌\|       \|✔️\|       [GH-78289](https://github.com/godotengine/godot/pull/78289){.reference
  changes return type from `void`{.docutils                                           .external}
  .literal} to `bool`{.docutils .literal}                                             

  Method `store_float`{.docutils .literal}     \|✔️\|       \|❌\|       \|✔️\|       [GH-78289](https://github.com/godotengine/godot/pull/78289){.reference
  changes return type from `void`{.docutils                                           .external}
  .literal} to `bool`{.docutils .literal}                                             

  Method `store_half`{.docutils .literal}      \|✔️\|       \|❌\|       \|✔️\|       [GH-78289](https://github.com/godotengine/godot/pull/78289){.reference
  changes return type from `void`{.docutils                                           .external}
  .literal} to `bool`{.docutils .literal}                                             

  Method `store_line`{.docutils .literal}      \|✔️\|       \|❌\|       \|✔️\|       [GH-78289](https://github.com/godotengine/godot/pull/78289){.reference
  changes return type from `void`{.docutils                                           .external}
  .literal} to `bool`{.docutils .literal}                                             

  Method `store_pascal_string`{.docutils       \|✔️\|       \|❌\|       \|✔️\|       [GH-78289](https://github.com/godotengine/godot/pull/78289){.reference
  .literal} changes return type from                                                  .external}
  `void`{.docutils .literal} to                                                       
  `bool`{.docutils .literal}                                                          

  Method `store_real`{.docutils .literal}      \|✔️\|       \|❌\|       \|✔️\|       [GH-78289](https://github.com/godotengine/godot/pull/78289){.reference
  changes return type from `void`{.docutils                                           .external}
  .literal} to `bool`{.docutils .literal}                                             

  Method `store_string`{.docutils .literal}    \|✔️\|       \|❌\|       \|✔️\|       [GH-78289](https://github.com/godotengine/godot/pull/78289){.reference
  changes return type from `void`{.docutils                                           .external}
  .literal} to `bool`{.docutils .literal}                                             

  Method `store_var`{.docutils .literal}       \|✔️\|       \|❌\|       \|✔️\|       [GH-78289](https://github.com/godotengine/godot/pull/78289){.reference
  changes return type from `void`{.docutils                                           .external}
  .literal} to `bool`{.docutils .literal}                                             

  **OS**                                                                               

  Method `execute_with_pipe`{.docutils         \|✔️\|       \|✔️ with    \|✔️ with    [GH-94434](https://github.com/godotengine/godot/pull/94434){.reference
  .literal} adds a new `blocking`{.docutils                 compat\|     compat\|     .external}
  .literal} optional parameter                                                        

  Method `read_string_from_stdin`{.docutils    \|❌\|       \|✔️ with    \|✔️ with    [GH-91201](https://github.com/godotengine/godot/pull/91201){.reference
  .literal} adds a new `buffer_size`{.docutils              compat\|     compat\|     .external}
  .literal} parameter                                                                 
  [\[1\]](#f1){#footnote-reference-1                                                  
  .footnote-reference}                                                                

  **RegEx**                                                                            

  Method `compile`{.docutils .literal} adds a  \|✔️\|       \|✔️ with    \|✔️ with    [GH-95212](https://github.com/godotengine/godot/pull/95212){.reference
  new `show_error`{.docutils .literal}                      compat\|     compat\|     .external}
  optional parameter                                                                  

  Method `create_from_string`{.docutils        \|✔️\|       \|✔️ with    \|✔️ with    [GH-95212](https://github.com/godotengine/godot/pull/95212){.reference
  .literal} adds a new `show_error`{.docutils               compat\|     compat\|     .external}
  .literal} optional parameter                                                        

  **Semaphore**                                                                        

  Method `post`{.docutils .literal} adds a new \|✔️\|       \|✔️ with    \|✔️ with    [GH-93605](https://github.com/godotengine/godot/pull/93605){.reference
  `count`{.docutils .literal} optional                      compat\|     compat\|     .external}
  parameter                                                                           

  **TranslationServer**                                                                

  Method `standardize_locale`{.docutils        \|✔️\|       \|✔️ with    \|✔️ with    [GH-98972](https://github.com/godotengine/godot/pull/98972){.reference
  .literal} adds a new                                      compat\|     compat\|     .external}
  `add_defaults`{.docutils .literal} optional                                         
  parameter                                                                           
  ------------------------------------------------------------------------------------------------------------------------------------------------------------

**Export annotations**

::: {.admonition .warning}
Warning

The behavior of `@export_file`{.docutils .literal} changed in Godot 4.4.
When assigning a new value from the Inspector, the path is now stored
and returned as a [`uid://`{.docutils .literal}](.pre) reference instead
of the traditional [`res://`{.docutils .literal}](.pre)
path([GH-97912](https://github.com/godotengine/godot/pull/97912){.reference
.external}). This is a **breaking change** and may cause issues if
you\'re expecting [`res://`{.docutils .literal}](.pre)-based paths in
scripts or serialized files.

For example, exported arrays of files may now contain a mix of
[`uid://`{.docutils .literal}](.pre) and [`res://`{.docutils
.literal}](.pre) paths, especially if they were partially edited in the
Inspector.

In 4.4, the only way to retain the [`res://`{.docutils .literal}](.pre)
format is to **manually edit** the .tscn or .tres files in a text
editor. Starting in Godot 4.5, a new annotation
`@export_file_path`{.docutils .literal} can be used to explicitly retain
the old behavior and export raw [`res://`{.docutils .literal}](.pre)
paths.
:::

  --------------------------------------------- -----------------------------------------------------------
  [\[1\]](#footnote-reference-1){.fn-backref}   Default buffer size in 4.3 is `1024`{.docutils .literal}.
  --------------------------------------------- -----------------------------------------------------------
::::

::: {#gui-nodes .section}
## GUI nodes

  --------------------------------------------------------------------------------------------------------------------------------------------------------------
  Change                                       GDScript     C# Binary    C# Source    Introduced
                                               Compatible   Compatible   Compatible   
  -------------------------------------------- ------------ ------------ ------------ --------------------------------------------------------------------------
  **RichTextLabel**                                                                    

  Method `push_meta`{.docutils .literal} adds  \|✔️\|       \|✔️ with    \|✔️ with    [GH-99481](https://github.com/godotengine/godot/pull/99481){.reference
  a new `tooltip`{.docutils .literal} optional              compat\|     compat\|     .external}
  parameter                                                                           

  Method `set_table_column_expand`{.docutils   \|✔️\|       \|✔️ with    \|✔️ with    [GH-101482](https://github.com/godotengine/godot/pull/101482){.reference
  .literal} adds a new `shrink`{.docutils                   compat\|     compat\|     .external}
  .literal} optional parameter                                                        

  **GraphEdit**                                                                        

  Method `connect_node`{.docutils .literal}    \|✔️\|       \|✔️ with    \|✔️ with    [GH-97449](https://github.com/godotengine/godot/pull/97449){.reference
  adds a new `keep_alive`{.docutils .literal}               compat\|     compat\|     .external}
  optional parameter                                                                  

  Signal `frame_rect_changed`{.docutils        \|❌\|       \|❌\|       \|❌\|       [GH-102796](https://github.com/godotengine/godot/pull/102796){.reference
  .literal} changes `new_rect`{.docutils                                              .external}
  .literal} parameter type from                                                       
  `Vector2`{.docutils .literal} to                                                    
  `Rect2`{.docutils .literal}                                                         
  --------------------------------------------------------------------------------------------------------------------------------------------------------------
:::

::: {#physics .section}
## Physics

  ------------------------------------------------------------------------------------------------------------------------------------------------------------
  Change                                       GDScript     C# Binary    C# Source    Introduced
                                               Compatible   Compatible   Compatible   
  -------------------------------------------- ------------ ------------ ------------ ------------------------------------------------------------------------
  **SoftBody3D**                                                                       

  Method `set_point_pinned`{.docutils          \|✔️\|       \|✔️ with    \|✔️ with    [GH-94684](https://github.com/godotengine/godot/pull/94684){.reference
  .literal} adds a new `insert_at`{.docutils                compat\|     compat\|     .external}
  .literal} optional parameter                                                        
  ------------------------------------------------------------------------------------------------------------------------------------------------------------
:::

:::: {#rendering .section}
## Rendering

  --------------------------------------------------------------------------------------------------------------------------------------------------------------
  Change                                       GDScript     C# Binary    C# Source    Introduced
                                               Compatible   Compatible   Compatible   
  -------------------------------------------- ------------ ------------ ------------ --------------------------------------------------------------------------
  **CPUParticles2D**                                                                   

  Method `restart`{.docutils .literal} adds a  \|✔️\|       \|✔️ with    \|✔️ with    [GH-92089](https://github.com/godotengine/godot/pull/92089){.reference
  new `keep_seed`{.docutils .literal} optional              compat\|     compat\|     .external}
  parameter                                                                           

  **CPUParticles3D**                                                                   

  Method `restart`{.docutils .literal} adds a  \|✔️\|       \|✔️ with    \|✔️ with    [GH-92089](https://github.com/godotengine/godot/pull/92089){.reference
  new `keep_seed`{.docutils .literal} optional              compat\|     compat\|     .external}
  parameter                                                                           

  **GPUParticles2D**                                                                   

  Method `restart`{.docutils .literal} adds a  \|✔️\|       \|✔️ with    \|✔️ with    [GH-92089](https://github.com/godotengine/godot/pull/92089){.reference
  new `keep_seed`{.docutils .literal} optional              compat\|     compat\|     .external}
  parameter                                                                           

  **GPUParticles3D**                                                                   

  Method `restart`{.docutils .literal} adds a  \|✔️\|       \|✔️ with    \|✔️ with    [GH-92089](https://github.com/godotengine/godot/pull/92089){.reference
  new `keep_seed`{.docutils .literal} optional              compat\|     compat\|     .external}
  parameter                                                                           

  **RenderingDevice**                                                                  

  Method `draw_list_begin`{.docutils .literal} \|✔️\|       \|✔️ with    \|✔️ with    [GH-90993](https://github.com/godotengine/godot/pull/90993){.reference
  adds a new `breadcrumb`{.docutils .literal}               compat\|     compat\|     .external}
  optional parameter                                                                  

  Method `draw_list_begin`{.docutils .literal} \|❌\|       \|✔️ with    \|✔️ with    [GH-98670](https://github.com/godotengine/godot/pull/98670){.reference
  removes many parameters                                   compat\|     compat\|     .external}

  Method `index_buffer_create`{.docutils       \|✔️\|       \|✔️ with    \|✔️ with    [GH-100062](https://github.com/godotengine/godot/pull/100062){.reference
  .literal} adds a new                                      compat\|     compat\|     .external}
  `enable_device_address`{.docutils .literal}                                         
  optional parameter                                                                  

  Method `uniform_buffer_create`{.docutils     \|✔️\|       \|✔️ with    \|✔️ with    [GH-100062](https://github.com/godotengine/godot/pull/100062){.reference
  .literal} adds a new                                      compat\|     compat\|     .external}
  `enable_device_address`{.docutils .literal}                                         
  optional parameter                                                                  

  Method `vertex_buffer_create`{.docutils      \|✔️\|       \|✔️ with    \|✔️ with    [GH-100062](https://github.com/godotengine/godot/pull/100062){.reference
  .literal} adds a new                                      compat\|     compat\|     .external}
  `enable_device_address`{.docutils .literal}                                         
  optional parameter                                                                  

  **RenderingServer**                                                                  

  Method `multimesh_allocate_data`{.docutils   \|✔️\|       \|✔️ with    \|✔️ with    [GH-99455](https://github.com/godotengine/godot/pull/99455){.reference
  .literal} adds a new                                      compat\|     compat\|     .external}
  `use_indirect`{.docutils .literal} optional                                         
  parameter                                                                           

  **Shader**                                                                           

  Method                                       \|✔️\|       \|❌\|       \|❌\|       [GH-95126](https://github.com/godotengine/godot/pull/95126){.reference
  `get_default_texture_parameter`{.docutils                                           .external}
  .literal} changes return type from                                                  
  `Texture2D`{.docutils .literal} to                                                  
  `Texture`{.docutils .literal}                                                       

  Method                                       \|✔️\|       \|❌\|       \|✔️\|       [GH-95126](https://github.com/godotengine/godot/pull/95126){.reference
  `set_default_texture_parameter`{.docutils                                           .external}
  .literal} changes `texture`{.docutils                                               
  .literal} parameter type from                                                       
  `Texture2D`{.docutils .literal} to                                                  
  `Texture`{.docutils .literal}                                                       

  **VisualShaderNodeCubemap**                                                          

  Property `cube_map`{.docutils .literal}      \|✔️\|       \|❌\|       \|❌\|       [GH-95126](https://github.com/godotengine/godot/pull/95126){.reference
  changes type from `Cubemap`{.docutils                                               .external}
  .literal} to `TextureLayered`{.docutils                                             
  .literal}                                                                           

  **VisualShaderNodeTexture2DArray**                                                   

  Property `texture_array`{.docutils .literal} \|✔️\|       \|❌\|       \|❌\|       [GH-95126](https://github.com/godotengine/godot/pull/95126){.reference
  changes type from `Texture2DArray`{.docutils                                        .external}
  .literal} to `TextureLayered`{.docutils                                             
  .literal}                                                                           
  --------------------------------------------------------------------------------------------------------------------------------------------------------------

::: {.admonition .note}
Note

In C#, the enum `RenderingDevice.StorageBufferUsage`{.docutils .literal}
breaks compatibility because of the way the bindings generator detects
the enum prefix. New members where added in
[GH-100062](https://github.com/godotengine/godot/pull/100062){.reference
.external} to the enum that caused the enum members to be renamed.
:::
::::

::: {#navigation .section}
## Navigation

  --------------------------------------------------------------------------------------------------------------------------------------------------------------
  Change                                       GDScript     C# Binary    C# Source    Introduced
                                               Compatible   Compatible   Compatible   
  -------------------------------------------- ------------ ------------ ------------ --------------------------------------------------------------------------
  **NavigationServer2D**                                                               

  Method `query_path`{.docutils .literal} adds \|✔️\|       \|✔️ with    \|✔️ with    [GH-100129](https://github.com/godotengine/godot/pull/100129){.reference
  a new `callback`{.docutils .literal}                      compat\|     compat\|     .external}
  optional parameter                                                                  

  **NavigationServer3D**                                                               

  Method `query_path`{.docutils .literal} adds \|✔️\|       \|✔️ with    \|✔️ with    [GH-100129](https://github.com/godotengine/godot/pull/100129){.reference
  a new `callback`{.docutils .literal}                      compat\|     compat\|     .external}
  optional parameter                                                                  
  --------------------------------------------------------------------------------------------------------------------------------------------------------------
:::

:::: {#editor-plugins .section}
## Editor plugins

  --------------------------------------------------------------------------------------------------------------------------------------------------------------
  Change                                       GDScript     C# Binary    C# Source    Introduced
                                               Compatible   Compatible   Compatible   
  -------------------------------------------- ------------ ------------ ------------ --------------------------------------------------------------------------
  **EditorInterface**                                                                  

  Method `open_scene_from_path`{.docutils      \|✔️\|       \|✔️ with    \|✔️ with    [GH-90057](https://github.com/godotengine/godot/pull/90057){.reference
  .literal} adds a new                                      compat\|     compat\|     .external}
  `set_inherited`{.docutils .literal} optional                                        
  parameter                                                                           

  Method `popup_node_selector`{.docutils       \|✔️\|       \|✔️ with    \|✔️ with    [GH-94323](https://github.com/godotengine/godot/pull/94323){.reference
  .literal} adds a new                                      compat\|     compat\|     .external}
  `current_value`{.docutils .literal} optional                                        
  parameter                                                                           

  Method `popup_property_selector`{.docutils   \|✔️\|       \|✔️ with    \|✔️ with    [GH-94323](https://github.com/godotengine/godot/pull/94323){.reference
  .literal} adds a new                                      compat\|     compat\|     .external}
  `current_value`{.docutils .literal} optional                                        
  parameter                                                                           

  **EditorSceneFormatImporter**                                                        

  Method `_get_import_flags`{.docutils         \|❌\|       \|❌\|       \|❌\|       [GH-101531](https://github.com/godotengine/godot/pull/101531){.reference
  .literal} removed                                                                   .external}

  **EditorTranslationParserPlugin**                                                    

  Method `_parse_file`{.docutils .literal}     \|❌\|       \|❌\|       \|❌\|       [GH-99297](https://github.com/godotengine/godot/pull/99297){.reference
  changes return type to `Array`{.docutils                                            .external}
  .literal} and removes `msgids`{.docutils                                            
  .literal} and                                                                       
  `msgids_context_plural`{.docutils .literal}                                         
  parameters                                                                          
  --------------------------------------------------------------------------------------------------------------------------------------------------------------

::: {.admonition .note}
Note

The method `_get_import_flags`{.docutils .literal} was never used by the
engine. It was removed despite the compatibility breakage as there\'s no
way for users to rely on this affecting engine behavior.
:::
::::
::::::::::::

::::::::::: {#behavior-changes .section}
# Behavior changes

:::: {#core-1 .section}
## Core

::: {.admonition .note}
Note

The `Curve`{.docutils .literal} resource now enforces its value range,
so `min_value`{.docutils .literal} and `max_value`{.docutils .literal}
need to be changed if any of the points fall outside of the default
`[0, 1]`{.docutils .literal} range.
:::
::::

:::: {#rendering-1 .section}
## Rendering

::: {.admonition .note}
Note

The `VisualShaderNodeVec4Constant`{.docutils .literal} shader node had
its input type changed to `Vector4`{.docutils .literal}. Users need to
recreate the values in their constants.
:::
::::

:::: {#csg .section}
## CSG

::: {.admonition .note}
Note

The CSG implementation now uses Emmett Lalish\'s
[Manifold](https://github.com/elalish/manifold){.reference .external}
library
([GH-94321](https://github.com/godotengine/godot/pull/94321){.reference
.external}). The new implementation is more consistent with manifold
definitions and fixes a number of bugs and stability issues. As a
result, non-manifold meshes are no longer supported. You can use
`MeshInstance3D`{.docutils .literal} for rendering non-manifold
geometry, such as quads or planes.
:::
::::

:::: {#android .section}
## Android

::: {.admonition .note}
Note

Android sensor events are no longer enabled by default
([GH-94799](https://github.com/godotengine/godot/pull/94799){.reference
.external}). Projects that use sensor events can enable them as needed
in Project Settings under **Input Devices \> Sensors**.
:::
::::
:::::::::::
::::::::::::::::::::::
