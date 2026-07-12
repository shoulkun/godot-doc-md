:::::::::::: {#particle-shaders .document}
[]{#doc-particle-shader}

# Particle shaders {#particle-shaders .title}

Particle shaders are a special type of shader that runs before the
object is drawn. They are used for calculating material properties such
as color, position, and rotation. They can be drawn with any regular
material for CanvasItem or Spatial, depending on whether they are 2D or
3D.

Particle shaders are unique because they are not used to draw the object
itself; they are used to calculate particle properties, which are then
used by a :ref:\`CanvasItem\<doc_canvas_item_shader\>\` or
:ref:\`Spatial\<doc_spatial_shader\>\` shader. They contain two
processor functions: `start()`{.docutils .literal} and
`process()`{.docutils .literal}.

Unlike other shader types, particle shaders keep the data that was
output the previous frame. Therefore, particle shaders can be used for
complex effects that take place over multiple frames.

::: {.admonition .note}
Note

Particle shaders are only available with GPU-based particle nodes
(:ref:\`class_GPUParticles2D\` and :ref:\`class_GPUParticles3D\`).

CPU-based particle nodes (:ref:\`class_CPUParticles2D\` and
:ref:\`class_CPUParticles3D\`) are *rendered* on the GPU (which means
they can use custom CanvasItem or Spatial shaders), but their motion is
*simulated* on the CPU.
:::

::: {#render-modes .section}
# Render modes

  -----------------------------------------------------------------------
  Render mode                Description
  -------------------------- --------------------------------------------
  **keep_data**              Do not clear previous data on restart.

  **disable_force**          Disable attractor force.

  **disable_velocity**       Ignore `VELOCITY`{.docutils .literal} value.

  **collision_use_scale**    Scale the particle\'s size for collisions.
  -----------------------------------------------------------------------
:::

::: {#built-ins .section}
# Built-ins

Values marked as `in`{.docutils .literal} are read-only. Values marked
as `out`{.docutils .literal} can optionally be written to and will not
necessarily contain sensible values. Values marked as `inout`{.docutils
.literal} provide a sensible default value, and can optionally be
written to. Samplers cannot be written to so they are not marked.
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

:::: {#start-and-process-built-ins .section}
# Start and Process built-ins

These properties can be accessed from both the `start()`{.docutils
.literal} and `process()`{.docutils .literal} functions.

  -------------------------------------------------------------------------------------------------
  Function                  Description
  ------------------------- -----------------------------------------------------------------------
  in float **LIFETIME**     Particle lifetime.

  in float **DELTA**        Delta process time.

  in uint **NUMBER**        Unique number since emission start.

  in uint **INDEX**         Particle index (from total particles).

  in mat4                   Emitter transform (used for non-local systems).
  **EMISSION_TRANSFORM**    

  in uint **RANDOM_SEED**   Random seed used as base for random.

  inout bool **ACTIVE**     `true`{.docutils .literal} when the particle is active, can be set to
                            `false`{.docutils .literal}.

  inout vec4 **COLOR**      Particle color, can be written to and accessed in the mesh\'s vertex
                            function.

  inout vec3 **VELOCITY**   Particle velocity, can be modified.

  inout mat4 **TRANSFORM**  Particle transform.

  inout vec4 **CUSTOM**     Custom particle data. Accessible from the mesh\'s shader as
                            `INSTANCE_CUSTOM`{.docutils .literal}.

  inout float **MASS**      Particle mass, intended to be used with attractors. `1.0`{.docutils
                            .literal} by default.

  in vec4 **USERDATAX**     Vector that enables the integration of supplementary user-defined data
                            into the particle process shader. `USERDATAX`{.docutils .literal} are
                            six built-ins identified by number, `X`{.docutils .literal} can be
                            numbers between 1 and 6, for example `USERDATA3`{.docutils .literal}.

  in uint                   A flag for the last argument of the `emit_subparticle()`{.docutils
  **FLAG_EMIT_POSITION**    .literal} function to assign a position to a new particle\'s transform.

  in uint                   A flag for the last argument of the `emit_subparticle()`{.docutils
  **FLAG_EMIT_ROT_SCALE**   .literal} function to assign a rotation and scale to a new particle\'s
                            transform.

  in uint                   A flag for the last argument of the `emit_subparticle()`{.docutils
  **FLAG_EMIT_VELOCITY**    .literal} function to assign a velocity to a new particle.

  in uint                   A flag for the last argument of the `emit_subparticle()`{.docutils
  **FLAG_EMIT_COLOR**       .literal} function to assign a color to a new particle.

  in uint                   A flag for the last argument of the `emit_subparticle()`{.docutils
  **FLAG_EMIT_CUSTOM**      .literal} function to assign a custom data vector to a new particle.

  in vec3                   Velocity of the :ref:\`Particles2D\<class_GPUParticles2D\>\`
  **EMITTER_VELOCITY**      (:ref:\`3D\<class_GPUParticles3D\>\`) node.

  in float                  Value of the
  **INTERPOLATE_TO_END**    :ref:\`interp_to_end\<class_GPUParticles2D_property_interp_to_end\>\`
                            (:ref:\`3D\<class_GPUParticles3D_property_interp_to_end\>\`) property
                            of the Particles node.

  in uint **AMOUNT_RATIO**  Value of the
                            :ref:\`amount_ratio\<class_GPUParticles2D_property_amount_ratio\>\`
                            (:ref:\`3D\<class_GPUParticles3D_property_amount_ratio\>\`) property of
                            the Particles node.
  -------------------------------------------------------------------------------------------------

::: {.admonition .note}
Note

In order to use the `COLOR`{.docutils .literal} variable in a
StandardMaterial3D, set `vertex_color_use_as_albedo`{.docutils .literal}
to `true`{.docutils .literal}. In a ShaderMaterial, access it with the
`COLOR`{.docutils .literal} variable.
:::
::::

::: {#start-built-ins .section}
# Start built-ins

  ------------------------------------------------------------------------------------
  Built-in                Description
  ----------------------- ------------------------------------------------------------
  in bool                 `true`{.docutils .literal} if particle is restarted, or
  **RESTART_POSITION**    emitted without a custom position (i.e. this particle was
                          created by `emit_subparticle()`{.docutils .literal} without
                          the `FLAG_EMIT_POSITION`{.docutils .literal} flag).

  in bool                 `true`{.docutils .literal} if particle is restarted, or
  **RESTART_ROT_SCALE**   emitted without a custom rotation or scale (i.e. this
                          particle was created by `emit_subparticle()`{.docutils
                          .literal} without the `FLAG_EMIT_ROT_SCALE`{.docutils
                          .literal} flag).

  in bool                 `true`{.docutils .literal} if particle is restarted, or
  **RESTART_VELOCITY**    emitted without a custom velocity (i.e. this particle was
                          created by `emit_subparticle()`{.docutils .literal} without
                          the `FLAG_EMIT_VELOCITY`{.docutils .literal} flag).

  in bool                 `true`{.docutils .literal} if particle is restarted, or
  **RESTART_COLOR**       emitted without a custom color (i.e. this particle was
                          created by `emit_subparticle()`{.docutils .literal} without
                          the `FLAG_EMIT_COLOR`{.docutils .literal} flag).

  in bool                 `true`{.docutils .literal} if particle is restarted, or
  **RESTART_CUSTOM**      emitted without a custom property (i.e. this particle was
                          created by `emit_subparticle()`{.docutils .literal} without
                          the `FLAG_EMIT_CUSTOM`{.docutils .literal} flag).
  ------------------------------------------------------------------------------------
:::

::: {#process-built-ins .section}
# Process built-ins

  ---------------------------------------------------------------------------
  Built-in               Description
  ---------------------- ----------------------------------------------------
  in bool **RESTART**    `true`{.docutils .literal} if the current process
                         frame is the first for the particle.

  in bool **COLLIDED**   `true`{.docutils .literal} when the particle has
                         collided with a particle collider.

  in vec3                A normal of the last collision. If there is no
  **COLLISION_NORMAL**   collision detected it is equal to
                         `(0.0, 0.0, 0.0)`{.docutils .literal}.

  in float               A length of the normal of the last collision. If
  **COLLISION_DEPTH**    there is no collision detected it is equal to
                         `0.0`{.docutils .literal}.

  in vec3                A combined force of the attractors at the moment on
  **ATTRACTOR_FORCE**    that particle.
  ---------------------------------------------------------------------------
:::

::: {#process-functions .section}
# Process functions

`emit_subparticle()`{.docutils .literal} is currently the only custom
function supported by particle shaders. It allows users to add a new
particle with specified parameters from a sub-emitter. The newly created
particle will only use the properties that match the `flags`{.docutils
.literal} parameter. For example, the following code will emit a
particle with a specified position, velocity, and color, but unspecified
rotation, scale, and custom value:

``` {.code .glsl .literal-block}

mat4 custom_transform = mat4(1.0);
custom_transform[3].xyz = vec3(10.5, 0.0, 4.0);
emit_subparticle(custom_transform, vec3(1.0, 0.5, 1.0), vec4(1.0, 0.0, 0.0, 1.0), vec4(1.0), FLAG_EMIT_POSITION | FLAG_EMIT_VELOCITY | FLAG_EMIT_COLOR);
```

  -----------------------------------------------------------------------
  Function                                           Description
  -------------------------------------------------- --------------------
  bool **emit_subparticle** (mat4 xform, vec3        Emits a particle
  velocity, vec4 color, vec4 custom, uint flags)     from a sub-emitter.

  -----------------------------------------------------------------------
:::
::::::::::::
