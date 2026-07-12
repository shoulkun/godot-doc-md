::::::: document
  ------------- ------
  github_url:   hide
  ------------- ------

:::::: {#rdpipelinerasterizationstate .section}
[]{#class-rdpipelinerasterizationstate}

# RDPipelineRasterizationState

**Inherits:** :ref:\`RefCounted\<class_RefCounted\>\` **\<**
:ref:\`Object\<class_Object\>\`

Pipeline rasterization state (used by
:ref:\`RenderingDevice\<class_RenderingDevice\>\`).

::: {#description .classref-introduction-group .section}
## Description

This object is used by
:ref:\`RenderingDevice\<class_RenderingDevice\>\`.
:::

::: {#properties .classref-reftable-group .section}
## Properties

  -------------------------------------------------------------------- --------------------------------------------------------------------------------------------------------------- -----------------------------
  :ref:\`PolygonCullMode\<enum_RenderingDevice_PolygonCullMode\>\`     :ref:\`cull_mode\<class_RDPipelineRasterizationState_property_cull_mode\>\`                                     `0`{.docutils .literal}
  :ref:\`float\<class_float\>\`                                        :ref:\`depth_bias_clamp\<class_RDPipelineRasterizationState_property_depth_bias_clamp\>\`                       `0.0`{.docutils .literal}
  :ref:\`float\<class_float\>\`                                        :ref:\`depth_bias_constant_factor\<class_RDPipelineRasterizationState_property_depth_bias_constant_factor\>\`   `0.0`{.docutils .literal}
  :ref:\`bool\<class_bool\>\`                                          :ref:\`depth_bias_enabled\<class_RDPipelineRasterizationState_property_depth_bias_enabled\>\`                   `false`{.docutils .literal}
  :ref:\`float\<class_float\>\`                                        :ref:\`depth_bias_slope_factor\<class_RDPipelineRasterizationState_property_depth_bias_slope_factor\>\`         `0.0`{.docutils .literal}
  :ref:\`bool\<class_bool\>\`                                          :ref:\`discard_primitives\<class_RDPipelineRasterizationState_property_discard_primitives\>\`                   `false`{.docutils .literal}
  :ref:\`bool\<class_bool\>\`                                          :ref:\`enable_depth_clamp\<class_RDPipelineRasterizationState_property_enable_depth_clamp\>\`                   `false`{.docutils .literal}
  :ref:\`PolygonFrontFace\<enum_RenderingDevice_PolygonFrontFace\>\`   :ref:\`front_face\<class_RDPipelineRasterizationState_property_front_face\>\`                                   `0`{.docutils .literal}
  :ref:\`float\<class_float\>\`                                        :ref:\`line_width\<class_RDPipelineRasterizationState_property_line_width\>\`                                   `1.0`{.docutils .literal}
  :ref:\`int\<class_int\>\`                                            :ref:\`patch_control_points\<class_RDPipelineRasterizationState_property_patch_control_points\>\`               `1`{.docutils .literal}
  :ref:\`bool\<class_bool\>\`                                          :ref:\`wireframe\<class_RDPipelineRasterizationState_property_wireframe\>\`                                     `false`{.docutils .literal}
  -------------------------------------------------------------------- --------------------------------------------------------------------------------------------------------------- -----------------------------
:::

------------------------------------------------------------------------

::: {#property-descriptions .classref-descriptions-group .section}
## Property Descriptions

:ref:\`PolygonCullMode\<enum_RenderingDevice_PolygonCullMode\>\`
**cull_mode** = `0`{.docutils .literal}
:ref:\`🔗\<class_RDPipelineRasterizationState_property_cull_mode\>\`

- \|void\| **set_cull_mode**(value:
  :ref:\`PolygonCullMode\<enum_RenderingDevice_PolygonCullMode\>\`)
- :ref:\`PolygonCullMode\<enum_RenderingDevice_PolygonCullMode\>\`
  **get_cull_mode**()

The cull mode to use when drawing polygons, which determines whether
front faces or backfaces are hidden.

------------------------------------------------------------------------

:ref:\`float\<class_float\>\` **depth_bias_clamp** = `0.0`{.docutils
.literal}
:ref:\`🔗\<class_RDPipelineRasterizationState_property_depth_bias_clamp\>\`

- \|void\| **set_depth_bias_clamp**(value:
  :ref:\`float\<class_float\>\`)
- :ref:\`float\<class_float\>\` **get_depth_bias_clamp**()

A limit for how much each depth value can be offset. If negative, it
serves as a minimum value, but if positive, it serves as a maximum
value.

------------------------------------------------------------------------

:ref:\`float\<class_float\>\` **depth_bias_constant_factor** =
`0.0`{.docutils .literal}
:ref:\`🔗\<class_RDPipelineRasterizationState_property_depth_bias_constant_factor\>\`

- \|void\| **set_depth_bias_constant_factor**(value:
  :ref:\`float\<class_float\>\`)
- :ref:\`float\<class_float\>\` **get_depth_bias_constant_factor**()

A constant offset added to each depth value. Applied after
:ref:\`depth_bias_slope_factor\<class_RDPipelineRasterizationState_property_depth_bias_slope_factor\>\`.

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **depth_bias_enabled** = `false`{.docutils
.literal}
:ref:\`🔗\<class_RDPipelineRasterizationState_property_depth_bias_enabled\>\`

- \|void\| **set_depth_bias_enabled**(value:
  :ref:\`bool\<class_bool\>\`)
- :ref:\`bool\<class_bool\>\` **get_depth_bias_enabled**()

If `true`{.docutils .literal}, each generated depth value will by offset
by some amount. The specific amount is generated per polygon based on
the values of
:ref:\`depth_bias_slope_factor\<class_RDPipelineRasterizationState_property_depth_bias_slope_factor\>\`
and
:ref:\`depth_bias_constant_factor\<class_RDPipelineRasterizationState_property_depth_bias_constant_factor\>\`.

------------------------------------------------------------------------

:ref:\`float\<class_float\>\` **depth_bias_slope_factor** =
`0.0`{.docutils .literal}
:ref:\`🔗\<class_RDPipelineRasterizationState_property_depth_bias_slope_factor\>\`

- \|void\| **set_depth_bias_slope_factor**(value:
  :ref:\`float\<class_float\>\`)
- :ref:\`float\<class_float\>\` **get_depth_bias_slope_factor**()

A constant scale applied to the slope of each polygons\' depth. Applied
before
:ref:\`depth_bias_constant_factor\<class_RDPipelineRasterizationState_property_depth_bias_constant_factor\>\`.

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **discard_primitives** = `false`{.docutils
.literal}
:ref:\`🔗\<class_RDPipelineRasterizationState_property_discard_primitives\>\`

- \|void\| **set_discard_primitives**(value:
  :ref:\`bool\<class_bool\>\`)
- :ref:\`bool\<class_bool\>\` **get_discard_primitives**()

If `true`{.docutils .literal}, primitives are discarded immediately
before the rasterization stage.

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **enable_depth_clamp** = `false`{.docutils
.literal}
:ref:\`🔗\<class_RDPipelineRasterizationState_property_enable_depth_clamp\>\`

- \|void\| **set_enable_depth_clamp**(value:
  :ref:\`bool\<class_bool\>\`)
- :ref:\`bool\<class_bool\>\` **get_enable_depth_clamp**()

If `true`{.docutils .literal}, clamps depth values according to the
minimum and maximum depth of the associated viewport.

------------------------------------------------------------------------

:ref:\`PolygonFrontFace\<enum_RenderingDevice_PolygonFrontFace\>\`
**front_face** = `0`{.docutils .literal}
:ref:\`🔗\<class_RDPipelineRasterizationState_property_front_face\>\`

- \|void\| **set_front_face**(value:
  :ref:\`PolygonFrontFace\<enum_RenderingDevice_PolygonFrontFace\>\`)
- :ref:\`PolygonFrontFace\<enum_RenderingDevice_PolygonFrontFace\>\`
  **get_front_face**()

The winding order to use to determine which face of a triangle is
considered its front face.

------------------------------------------------------------------------

:ref:\`float\<class_float\>\` **line_width** = `1.0`{.docutils .literal}
:ref:\`🔗\<class_RDPipelineRasterizationState_property_line_width\>\`

- \|void\| **set_line_width**(value: :ref:\`float\<class_float\>\`)
- :ref:\`float\<class_float\>\` **get_line_width**()

The line width to use when drawing lines (in pixels). Thick lines may
not be supported on all hardware.

------------------------------------------------------------------------

:ref:\`int\<class_int\>\` **patch_control_points** = `1`{.docutils
.literal}
:ref:\`🔗\<class_RDPipelineRasterizationState_property_patch_control_points\>\`

- \|void\| **set_patch_control_points**(value:
  :ref:\`int\<class_int\>\`)
- :ref:\`int\<class_int\>\` **get_patch_control_points**()

The number of control points to use when drawing a patch with
tessellation enabled. Higher values result in higher quality at the cost
of performance.

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **wireframe** = `false`{.docutils .literal}
:ref:\`🔗\<class_RDPipelineRasterizationState_property_wireframe\>\`

- \|void\| **set_wireframe**(value: :ref:\`bool\<class_bool\>\`)
- :ref:\`bool\<class_bool\>\` **get_wireframe**()

If `true`{.docutils .literal}, performs wireframe rendering for
triangles instead of flat or textured rendering.
:::
::::::
:::::::
