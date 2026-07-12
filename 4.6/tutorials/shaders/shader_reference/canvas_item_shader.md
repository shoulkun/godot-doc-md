:::::::::::: {#canvasitem-shaders .document}
[]{#doc-canvas-item-shader}

# CanvasItem shaders {#canvasitem-shaders .title}

CanvasItem shaders are used to draw all 2D elements in Godot. These
include all nodes that inherit from CanvasItems, and all GUI elements.

CanvasItem shaders contain fewer built-in variables and functionality
than :ref:\`Spatial shaders\<doc_spatial_shader\>\`, but they maintain
the same basic structure with vertex, fragment, and light processor
functions.

::: {#render-modes .section}
# Render modes

  ----------------------------------------------------------------------------
  Render mode                 Description
  --------------------------- ------------------------------------------------
  **blend_mix**               Mix blend mode (alpha is transparency), default.

  **blend_add**               Additive blend mode.

  **blend_sub**               Subtractive blend mode.

  **blend_mul**               Multiplicative blend mode.

  **blend_premul_alpha**      Pre-multiplied alpha blend mode.

  **blend_disabled**          Disable blending, values (including alpha) are
                              written as-is.

  **unshaded**                Result is just albedo. No lighting/shading
                              happens in material.

  **light_only**              Only draw in the light pass.

  **skip_vertex_transform**   `VERTEX`{.docutils .literal} needs to be
                              transformed manually in the `vertex()`{.docutils
                              .literal} function.

  **world_vertex_coords**     `VERTEX`{.docutils .literal} is modified in
                              world coordinates instead of local.
  ----------------------------------------------------------------------------
:::

::: {#built-ins .section}
# Built-ins

Values marked as `in`{.docutils .literal} are read-only. Values marked
as `out`{.docutils .literal} can optionally be written to and will not
necessarily contain sensible values. Values marked as `inout`{.docutils
.literal} provide a sensible default value, and can optionally be
written to. Samplers cannot be written to so they are not marked.

Not all built-ins are available in all processing functions. To access a
vertex built-in from the `fragment()`{.docutils .literal} function, you
can use a :ref:\`varying \<doc_shading_language_varyings\>\`. The same
applies for accessing fragment built-ins from the `light()`{.docutils
.literal} function.
:::

::: {#global-built-ins .section}
# Global built-ins

Global built-ins are available everywhere, including custom functions.

  ----------------------------------------------------------------------------------------------------------
  Built-in    Description
  ----------- ----------------------------------------------------------------------------------------------
  in float    Global time since the engine has started, in seconds. It repeats after every `3,600`{.docutils
  **TIME**    .literal} seconds (which can be changed with the
              :ref:\`rollover\<class_ProjectSettings_property_rendering/limits/time/time_rollover_secs\>\`
              setting). It\'s affected by :ref:\`time_scale\<class_Engine_property_time_scale\>\` but not by
              pausing. If you need a `TIME`{.docutils .literal} variable that is not affected by time scale,
              add your own :ref:\`global shader uniform\<doc_shading_language_global_uniforms\>\` and update
              it each frame.

  in float    A `PI`{.docutils .literal} constant (`3.141592`{.docutils .literal}). The ratio of a circle\'s
  **PI**      circumference to its diameter and the number of radians in a half turn.

  in float    A `TAU`{.docutils .literal} constant (`6.283185`{.docutils .literal}). Equivalent to
  **TAU**     `PI * 2`{.docutils .literal} and the number of radians in a full turn.

  in float    An `E`{.docutils .literal} constant (`2.718281`{.docutils .literal}). Euler\'s number, the
  **E**       base of the natural logarithm.
  ----------------------------------------------------------------------------------------------------------
:::

::: {#vertex-built-ins .section}
# Vertex built-ins

Vertex data (`VERTEX`{.docutils .literal}) is presented in local space
(pixel coordinates, relative to the Node2D\'s origin). If not written
to, these values will not be modified and be passed through as they
came.

The user can disable the built-in model to world transform (world to
screen and projection will still happen later) and do it manually with
the following code:

``` {.code .glsl .literal-block}

shader_type canvas_item;
render_mode skip_vertex_transform;

void vertex() {

    VERTEX = (MODEL_MATRIX * vec4(VERTEX, 0.0, 1.0)).xy;
}
```

Other built-ins, such as `UV`{.docutils .literal} and `COLOR`{.docutils
.literal}, are also passed through to the `fragment()`{.docutils
.literal} function if not modified.

For instancing, the `INSTANCE_CUSTOM`{.docutils .literal} variable
contains the instance custom data. When using particles, this
information is usually:

- **x**: Rotation angle in radians.
- **y**: Phase during lifetime (`0.0`{.docutils .literal} to
  `1.0`{.docutils .literal}).
- **z**: Animation frame.

  ---------------------------------------------------------------------------------------------
  Built-in                 Description
  ------------------------ --------------------------------------------------------------------
  in mat4 **MODEL_MATRIX** Local space to world space transform. World space is the coordinates
                           you normally use in the editor.

  in mat4                  World space to canvas space transform. In canvas space the origin is
  **CANVAS_MATRIX**        the upper-left corner of the screen and coordinates range from
                           `(0.0, 0.0)`{.docutils .literal} to viewport size.

  in mat4                  Canvas space to clip space transform. In clip space coordinates
  **SCREEN_MATRIX**        range from [`(-1.0,`{.docutils .literal}](.pre)` `{.docutils
                           .literal}[`-1.0)`{.docutils .literal}](.pre) to
                           `(1.0, 1.0).`{.docutils .literal}

  in int **INSTANCE_ID**   Instance ID for instancing.

  in vec4                  Instance custom data.
  **INSTANCE_CUSTOM**      

  in bool                  Always `false`{.docutils .literal}.
  **AT_LIGHT_PASS**        

  in vec2                  Normalized pixel size of the default 2D texture. For a Sprite2D with
  **TEXTURE_PIXEL_SIZE**   a texture of size 64x32px, **TEXTURE_PIXEL_SIZE** =
                           `vec2(1.0/64.0, 1.0/32.0)`{.docutils .literal}

  inout vec2 **VERTEX**    Vertex position, in local space.

  in int **VERTEX_ID**     The index of the current vertex in the vertex buffer.

  inout vec2 **UV**        Normalized texture coordinates. Range from `0.0`{.docutils .literal}
                           to `1.0`{.docutils .literal}.

  inout vec4 **COLOR**     Color from vertex primitive multiplied by the CanvasItem\'s
                           :ref:\`modulate\<class_CanvasItem_property_modulate\>\` multiplied
                           by CanvasItem\'s
                           :ref:\`self_modulate\<class_CanvasItem_property_self_modulate\>\`.

  inout float              Point size for point drawing.
  **POINT_SIZE**           

  in vec4 **CUSTOM0**      Custom value from vertex primitive.

  in vec4 **CUSTOM1**      Custom value from vertex primitive.
  ---------------------------------------------------------------------------------------------
:::

::::: {#fragment-built-ins .section}
# Fragment built-ins

::: {#color-and-texture .section}
## COLOR and TEXTURE

The built-in variable `COLOR`{.docutils .literal} is used for a few
things:

> - In the `vertex()`{.docutils .literal} function, `COLOR`{.docutils
>   .literal} contains the color from the vertex primitive multiplied by
>   the CanvasItem\'s
>   :ref:\`modulate\<class_CanvasItem_property_modulate\>\` multiplied
>   by the CanvasItem\'s
>   :ref:\`self_modulate\<class_CanvasItem_property_self_modulate\>\`.
> - In the `fragment()`{.docutils .literal} function, the input value
>   `COLOR`{.docutils .literal} is that same value multiplied by the
>   color from the default `TEXTURE`{.docutils .literal} (if present).
> - In the `fragment()`{.docutils .literal} function, `COLOR`{.docutils
>   .literal} is also the final output.

Certain nodes (for example, :ref:\`Sprite2D \<class_Sprite2D\>\`)
display a texture by default, for example :ref:\`texture
\<class_Sprite2D_property_texture\>\`. When using a custom
`fragment()`{.docutils .literal} function, you have a few options on how
to sample this texture.

To read only the contents of the default texture, ignoring the vertex
`COLOR`{.docutils .literal}:

``` {.code .glsl .literal-block}

void fragment() {
  COLOR = texture(TEXTURE, UV);
}
```

To read the contents of the default texture multiplied by vertex
`COLOR`{.docutils .literal}:

``` {.code .glsl .literal-block}

void fragment() {
  // Equivalent to an empty fragment() function, since COLOR is also the output variable.
  COLOR = COLOR;
}
```

To read only the vertex `COLOR`{.docutils .literal} in
`fragment()`{.docutils .literal}, ignoring the main texture, you must
pass `COLOR`{.docutils .literal} as a varying, then read it in
`fragment()`{.docutils .literal}:

``` {.code .glsl .literal-block}

varying vec4 vertex_color;
void vertex() {
  vertex_color = COLOR;
}
void fragment() {
  COLOR = vertex_color;
}
```
:::

::: {#normal .section}
## NORMAL

Similarly, if a normal map is used in the :ref:\`CanvasTexture
\<class_CanvasTexture\>\`, Godot uses it by default and assigns its
value to the built-in `NORMAL`{.docutils .literal} variable. If you are
using a normal map meant for use in 3D, it will appear inverted. In
order to use it in your shader, you must assign it to the
`NORMAL_MAP`{.docutils .literal} property. Godot will handle converting
it for use in 2D and overwriting `NORMAL`{.docutils .literal}.

``` {.code .glsl .literal-block}

NORMAL_MAP = texture(NORMAL_TEXTURE, UV).rgb;
```

  --------------------------------------------------------------------------
  Built-in                         Description
  -------------------------------- -----------------------------------------
  in vec4 **FRAGCOORD**            Coordinate of pixel center. In screen
                                   space. `xy`{.docutils .literal} specifies
                                   position in viewport. Upper-left of the
                                   viewport is the origin,
                                   `(0.0, 0.0)`{.docutils .literal}.

  in vec2 **SCREEN_PIXEL_SIZE**    Size of individual pixels. Equal to the
                                   inverse of resolution.

  in vec4 **REGION_RECT**          Visible area of the sprite region in
                                   format `(x, y, width, height)`{.docutils
                                   .literal}. Varies according to
                                   Sprite2D\'s `region_enabled`{.docutils
                                   .literal} property.

  in vec2 **POINT_COORD**          Coordinate for drawing points.

  sampler2D **TEXTURE**            Default 2D texture.

  in vec2 **TEXTURE_PIXEL_SIZE**   Normalized pixel size of the default 2D
                                   texture. For a Sprite2D with a texture of
                                   size 64x32px,
                                   `TEXTURE_PIXEL_SIZE`{.docutils .literal}
                                   = `vec2(1/64, 1/32)`{.docutils .literal}

  in bool **AT_LIGHT_PASS**        Always `false`{.docutils .literal}.

  sampler2D                        Specular shininess texture of this
  **SPECULAR_SHININESS_TEXTURE**   object.

  in vec4 **SPECULAR_SHININESS**   Specular shininess color, as sampled from
                                   the texture.

  in vec2 **UV**                   UV from the `vertex()`{.docutils
                                   .literal} function. For a Sprite2D with
                                   region enabled, this will sample the
                                   entire texture. Use
                                   `REGION_RECT`{.docutils .literal} instead
                                   to sample only the region defined in the
                                   Sprite2D\'s properties.

  in vec2 **SCREEN_UV**            Screen UV coordinate for the current
                                   pixel.

  sampler2D **SCREEN_TEXTURE**     Removed in Godot 4. Use a
                                   `sampler2D`{.docutils .literal} with
                                   `hint_screen_texture`{.docutils .literal}
                                   instead.

  inout vec3 **NORMAL**            Normal read from
                                   `NORMAL_TEXTURE`{.docutils .literal}.
                                   Writable.

  sampler2D **NORMAL_TEXTURE**     Default 2D normal texture.

  out vec3 **NORMAL_MAP**          Configures normal maps meant for 3D for
                                   use in 2D. If used, overrides
                                   `NORMAL`{.docutils .literal}.

  out float **NORMAL_MAP_DEPTH**   Normal map depth for scaling.

  inout vec2 **VERTEX**            Pixel position in screen space.

  inout vec2 **SHADOW_VERTEX**     Same as `VERTEX`{.docutils .literal} but
                                   can be written to alter shadows.

  inout vec3 **LIGHT_VERTEX**      Same as `VERTEX`{.docutils .literal} but
                                   can be written to alter lighting. Z
                                   component represents height.

  inout vec4 **COLOR**             `COLOR`{.docutils .literal} from the
                                   `vertex()`{.docutils .literal} function
                                   multiplied by the `TEXTURE`{.docutils
                                   .literal} color. Also output color value.
  --------------------------------------------------------------------------
:::
:::::

::: {#light-built-ins .section}
# Light built-ins

Light processor functions work differently in Godot 4.x than they did in
Godot 3.x. In Godot 4.x all lighting is done during the regular draw
pass. In other words, Godot no longer draws the object again for each
light.

Use the `unshaded`{.docutils .literal} render mode if you do not want
the `light()`{.docutils .literal} function to run. Use the
`light_only`{.docutils .literal} render mode if you only want to see the
impact of lighting on an object; this can be useful when you only want
the object visible where it is covered by light.

If you define a `light()`{.docutils .literal} function it will replace
the built-in light function, even if your light function is empty.

Below is an example of a light shader that takes a CanvasItem\'s normal
map into account:

``` {.code .glsl .literal-block}

void light() {
  float cNdotL = max(0.0, dot(NORMAL, LIGHT_DIRECTION));
  LIGHT = vec4(LIGHT_COLOR.rgb * COLOR.rgb * LIGHT_ENERGY * cNdotL, LIGHT_COLOR.a);
}
```

  -------------------------------------------------------------------------------------
  Built-in                   Description
  -------------------------- ----------------------------------------------------------
  in vec4 **FRAGCOORD**      Coordinate of pixel center. In screen space.
                             `xy`{.docutils .literal} specifies position in viewport.
                             Upper-left of the viewport is the origin,
                             `(0.0, 0.0)`{.docutils .literal}.

  in vec3 **NORMAL**         Input normal.

  in vec4 **COLOR**          Input color. This is the output of the
                             `fragment()`{.docutils .literal} function.

  in vec2 **UV**             UV from the `vertex()`{.docutils .literal} function,
                             equivalent to the UV in the `fragment()`{.docutils
                             .literal} function.

  sampler2D **TEXTURE**      Current texture in use for the CanvasItem.

  in vec2                    Normalized pixel size of `TEXTURE`{.docutils .literal}.
  **TEXTURE_PIXEL_SIZE**     For a Sprite2D with a `TEXTURE`{.docutils .literal} of
                             size `64x32`{.docutils .literal} pixels,
                             **TEXTURE_PIXEL_SIZE** = `vec2(1/64, 1/32)`{.docutils
                             .literal}

  in vec2 **SCREEN_UV**      Screen UV coordinate for the current pixel.

  in vec2 **POINT_COORD**    UV for Point Sprite.

  in vec4 **LIGHT_COLOR**    :ref:\`Color\<class_Light2D_property_color\>\` of the
                             :ref:\`class_Light2D\`. If the light is a
                             :ref:\`class_PointLight2D\`, multiplied by the light\'s
                             :ref:\`texture\<class_PointLight2D_property_texture\>\`.

  in float **LIGHT_ENERGY**  :ref:\`Energy
                             multiplier\<class_Light2D_property_energy\>\` of the
                             :ref:\`class_Light2D\`.

  in vec3 **LIGHT_POSITION** Position of the :ref:\`class_Light2D\` in screen space. If
                             using a :ref:\`class_DirectionalLight2D\` this is always
                             `(0.0, 0.0, 0.0)`{.docutils .literal}.

  in vec3                    Direction of the :ref:\`class_Light2D\` in screen space.
  **LIGHT_DIRECTION**        

  in bool                    `true`{.docutils .literal} if this pass is a
  **LIGHT_IS_DIRECTIONAL**   :ref:\`class_DirectionalLight2D\`.

  in vec3 **LIGHT_VERTEX**   Pixel position, in screen space as modified in the
                             `fragment()`{.docutils .literal} function.

  inout vec4 **LIGHT**       Output color for this :ref:\`class_Light2D\`.

  in vec4                    Specular shininess, as set in the object\'s texture.
  **SPECULAR_SHININESS**     

  out vec4                   Multiply shadows cast at this point by this color.
  **SHADOW_MODULATE**        
  -------------------------------------------------------------------------------------
:::

::: {#sdf-functions .section}
# SDF functions

There are a few additional functions implemented to sample an
automatically generated Signed Distance Field texture. These functions
are available in the `fragment()`{.docutils .literal} and
`light()`{.docutils .literal} functions of CanvasItem shaders. Custom
functions may also use them as long as they are called from supported
functions.

The signed distance field is generated from
:ref:\`class_LightOccluder2D\` nodes present in the scene with the **SDF
Collision** property enabled (which is the default). See the :ref:\`2D
lights and shadows \<doc_2d_lights_and_shadows_setting_up_shadows\>\`
documentation for more information.

  -----------------------------------------------------------------------
  Function                             Description
  ------------------------------------ ----------------------------------
  float **texture_sdf** (vec2 sdf_pos) Performs an SDF texture lookup.

  vec2 **texture_sdf_normal** (vec2    Calculates a normal from the SDF
  sdf_pos)                             texture.

  vec2 **sdf_to_screen_uv** (vec2      Converts an SDF to screen UV.
  sdf_pos)                             

  vec2 **screen_uv_to_sdf** (vec2 uv)  Converts screen UV to an SDF.
  -----------------------------------------------------------------------
:::
::::::::::::
