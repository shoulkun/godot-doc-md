::::::::::: document
  ------------- ------
  github_url:   hide
  ------------- ------

:::::::::: {#shader .section}
[]{#class-shader}

# Shader

**Inherits:** :ref:\`Resource\<class_Resource\>\` **\<**
:ref:\`RefCounted\<class_RefCounted\>\` **\<**
:ref:\`Object\<class_Object\>\`

**Inherited By:** :ref:\`VisualShader\<class_VisualShader\>\`

A shader implemented in the Godot shading language.

::: {#description .classref-introduction-group .section}
## Description

A custom shader program implemented in the Godot shading language, saved
with the `.gdshader`{.docutils .literal} extension.

This class is used by a :ref:\`ShaderMaterial\<class_ShaderMaterial\>\`
and allows you to write your own custom behavior for rendering visual
items or updating particle information. For a detailed explanation and
usage, please see the tutorials linked below.
:::

::: {#tutorials .classref-introduction-group .section}
## Tutorials

- :doc:\`Shaders documentation index \<../tutorials/shaders/index\>\`
:::

::: {#properties .classref-reftable-group .section}
## Properties

  --------------------------------- --------------------------------------------- --------------------------
  :ref:\`String\<class_String\>\`   :ref:\`code\<class_Shader_property_code\>\`   `""`{.docutils .literal}
  --------------------------------- --------------------------------------------- --------------------------
:::

::: {#methods .classref-reftable-group .section}
## Methods

  ----------------------------------- ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------
  :ref:\`Texture\<class_Texture\>\`   :ref:\`get_default_texture_parameter\<class_Shader_method_get_default_texture_parameter\>\`(name: :ref:\`StringName\<class_StringName\>\`, index: :ref:\`int\<class_int\>\` = 0) \|const\|
  :ref:\`Mode\<enum_Shader_Mode\>\`   :ref:\`get_mode\<class_Shader_method_get_mode\>\`() \|const\|
  :ref:\`Array\<class_Array\>\`       :ref:\`get_shader_uniform_list\<class_Shader_method_get_shader_uniform_list\>\`(get_groups: :ref:\`bool\<class_bool\>\` = false)
  \|void\|                            :ref:\`inspect_native_shader_code\<class_Shader_method_inspect_native_shader_code\>\`()
  \|void\|                            :ref:\`set_default_texture_parameter\<class_Shader_method_set_default_texture_parameter\>\`(name: :ref:\`StringName\<class_StringName\>\`, texture: :ref:\`Texture\<class_Texture\>\`, index: :ref:\`int\<class_int\>\` = 0)
  ----------------------------------- ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------
:::

------------------------------------------------------------------------

::: {#enumerations .classref-descriptions-group .section}
## Enumerations

enum **Mode**: :ref:\`🔗\<enum_Shader_Mode\>\`

:ref:\`Mode\<enum_Shader_Mode\>\` **MODE_SPATIAL** = `0`{.docutils
.literal}

Mode used to draw all 3D objects.

:ref:\`Mode\<enum_Shader_Mode\>\` **MODE_CANVAS_ITEM** = `1`{.docutils
.literal}

Mode used to draw all 2D objects.

:ref:\`Mode\<enum_Shader_Mode\>\` **MODE_PARTICLES** = `2`{.docutils
.literal}

Mode used to calculate particle information on a per-particle basis. Not
used for drawing.

:ref:\`Mode\<enum_Shader_Mode\>\` **MODE_SKY** = `3`{.docutils .literal}

Mode used for drawing skies. Only works with shaders attached to
:ref:\`Sky\<class_Sky\>\` objects.

:ref:\`Mode\<enum_Shader_Mode\>\` **MODE_FOG** = `4`{.docutils .literal}

Mode used for setting the color and density of volumetric fog effect.
:::

------------------------------------------------------------------------

::: {#property-descriptions .classref-descriptions-group .section}
## Property Descriptions

:ref:\`String\<class_String\>\` **code** = `""`{.docutils .literal}
:ref:\`🔗\<class_Shader_property_code\>\`

- \|void\| **set_code**(value: :ref:\`String\<class_String\>\`)
- :ref:\`String\<class_String\>\` **get_code**()

Returns the shader\'s code as the user has written it, not the full
generated code used internally.
:::

------------------------------------------------------------------------

::: {#method-descriptions .classref-descriptions-group .section}
## Method Descriptions

:ref:\`Texture\<class_Texture\>\`
**get_default_texture_parameter**(name:
:ref:\`StringName\<class_StringName\>\`, index:
:ref:\`int\<class_int\>\` = 0) \|const\|
:ref:\`🔗\<class_Shader_method_get_default_texture_parameter\>\`

Returns the texture that is set as default for the specified parameter.

**Note:** `name`{.docutils .literal} must match the name of the uniform
in the code exactly.

**Note:** If the sampler array is used use `index`{.docutils .literal}
to access the specified texture.

------------------------------------------------------------------------

:ref:\`Mode\<enum_Shader_Mode\>\` **get_mode**() \|const\|
:ref:\`🔗\<class_Shader_method_get_mode\>\`

Returns the shader mode for the shader.

------------------------------------------------------------------------

:ref:\`Array\<class_Array\>\` **get_shader_uniform_list**(get_groups:
:ref:\`bool\<class_bool\>\` = false)
:ref:\`🔗\<class_Shader_method_get_shader_uniform_list\>\`

Returns the list of shader uniforms that can be assigned to a
:ref:\`ShaderMaterial\<class_ShaderMaterial\>\`, for use with
:ref:\`ShaderMaterial.set_shader_parameter()\<class_ShaderMaterial_method_set_shader_parameter\>\`
and
:ref:\`ShaderMaterial.get_shader_parameter()\<class_ShaderMaterial_method_get_shader_parameter\>\`.
The parameters returned are contained in dictionaries in a similar
format to the ones returned by
:ref:\`Object.get_property_list()\<class_Object_method_get_property_list\>\`.

If argument `get_groups`{.docutils .literal} is `true`{.docutils
.literal}, parameter grouping hints are also included in the list.

------------------------------------------------------------------------

\|void\| **inspect_native_shader_code**()
:ref:\`🔗\<class_Shader_method_inspect_native_shader_code\>\`

Only available when running in the editor. Opens a popup that visualizes
the generated shader code, including all variants and internal shader
code. See also
:ref:\`Material.inspect_native_shader_code()\<class_Material_method_inspect_native_shader_code\>\`.

------------------------------------------------------------------------

\|void\| **set_default_texture_parameter**(name:
:ref:\`StringName\<class_StringName\>\`, texture:
:ref:\`Texture\<class_Texture\>\`, index: :ref:\`int\<class_int\>\` = 0)
:ref:\`🔗\<class_Shader_method_set_default_texture_parameter\>\`

Sets the default texture to be used with a texture uniform. The default
is used if a texture is not set in the
:ref:\`ShaderMaterial\<class_ShaderMaterial\>\`.

**Note:** `name`{.docutils .literal} must match the name of the uniform
in the code exactly.

**Note:** If the sampler array is used use `index`{.docutils .literal}
to access the specified texture.
:::
::::::::::
:::::::::::
