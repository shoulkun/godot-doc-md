::::::::::: document
  ------------- ------
  github_url:   hide
  ------------- ------

:::::::::: {#light2d .section}
[]{#class-light2d}

# Light2D

**Inherits:** :ref:\`Node2D\<class_Node2D\>\` **\<**
:ref:\`CanvasItem\<class_CanvasItem\>\` **\<**
:ref:\`Node\<class_Node\>\` **\<** :ref:\`Object\<class_Object\>\`

**Inherited By:**
:ref:\`DirectionalLight2D\<class_DirectionalLight2D\>\`,
:ref:\`PointLight2D\<class_PointLight2D\>\`

Casts light in a 2D environment.

::: {#description .classref-introduction-group .section}
## Description

Casts light in a 2D environment. A light is defined as a color, an
energy value, a mode (see constants), and various other parameters
(range and shadows-related).
:::

::: {#tutorials .classref-introduction-group .section}
## Tutorials

- :doc:\`2D lights and shadows
  \<../tutorials/2d/2d_lights_and_shadows\>\`
:::

::: {#properties .classref-reftable-group .section}
## Properties

  ---------------------------------------------------- -------------------------------------------------------------------------------- -----------------------------------------
  :ref:\`BlendMode\<enum_Light2D_BlendMode\>\`         :ref:\`blend_mode\<class_Light2D_property_blend_mode\>\`                         `0`{.docutils .literal}
  :ref:\`Color\<class_Color\>\`                        :ref:\`color\<class_Light2D_property_color\>\`                                   `Color(1, 1, 1, 1)`{.docutils .literal}
  :ref:\`bool\<class_bool\>\`                          :ref:\`editor_only\<class_Light2D_property_editor_only\>\`                       `false`{.docutils .literal}
  :ref:\`bool\<class_bool\>\`                          :ref:\`enabled\<class_Light2D_property_enabled\>\`                               `true`{.docutils .literal}
  :ref:\`float\<class_float\>\`                        :ref:\`energy\<class_Light2D_property_energy\>\`                                 `1.0`{.docutils .literal}
  :ref:\`int\<class_int\>\`                            :ref:\`range_item_cull_mask\<class_Light2D_property_range_item_cull_mask\>\`     `1`{.docutils .literal}
  :ref:\`int\<class_int\>\`                            :ref:\`range_layer_max\<class_Light2D_property_range_layer_max\>\`               `0`{.docutils .literal}
  :ref:\`int\<class_int\>\`                            :ref:\`range_layer_min\<class_Light2D_property_range_layer_min\>\`               `0`{.docutils .literal}
  :ref:\`int\<class_int\>\`                            :ref:\`range_z_max\<class_Light2D_property_range_z_max\>\`                       `1024`{.docutils .literal}
  :ref:\`int\<class_int\>\`                            :ref:\`range_z_min\<class_Light2D_property_range_z_min\>\`                       [`-1024`{.docutils .literal}](.pre)
  :ref:\`Color\<class_Color\>\`                        :ref:\`shadow_color\<class_Light2D_property_shadow_color\>\`                     `Color(0, 0, 0, 0)`{.docutils .literal}
  :ref:\`bool\<class_bool\>\`                          :ref:\`shadow_enabled\<class_Light2D_property_shadow_enabled\>\`                 `false`{.docutils .literal}
  :ref:\`ShadowFilter\<enum_Light2D_ShadowFilter\>\`   :ref:\`shadow_filter\<class_Light2D_property_shadow_filter\>\`                   `0`{.docutils .literal}
  :ref:\`float\<class_float\>\`                        :ref:\`shadow_filter_smooth\<class_Light2D_property_shadow_filter_smooth\>\`     `0.0`{.docutils .literal}
  :ref:\`int\<class_int\>\`                            :ref:\`shadow_item_cull_mask\<class_Light2D_property_shadow_item_cull_mask\>\`   `1`{.docutils .literal}
  ---------------------------------------------------- -------------------------------------------------------------------------------- -----------------------------------------
:::

::: {#methods .classref-reftable-group .section}
## Methods

  ------------------------------- -----------------------------------------------------------------------------------------------
  :ref:\`float\<class_float\>\`   :ref:\`get_height\<class_Light2D_method_get_height\>\`() \|const\|
  \|void\|                        :ref:\`set_height\<class_Light2D_method_set_height\>\`(height: :ref:\`float\<class_float\>\`)
  ------------------------------- -----------------------------------------------------------------------------------------------
:::

------------------------------------------------------------------------

::: {#enumerations .classref-descriptions-group .section}
## Enumerations

enum **ShadowFilter**: :ref:\`🔗\<enum_Light2D_ShadowFilter\>\`

:ref:\`ShadowFilter\<enum_Light2D_ShadowFilter\>\`
**SHADOW_FILTER_NONE** = `0`{.docutils .literal}

No filter applies to the shadow map. This provides hard shadow edges and
is the fastest to render. See
:ref:\`shadow_filter\<class_Light2D_property_shadow_filter\>\`.

:ref:\`ShadowFilter\<enum_Light2D_ShadowFilter\>\`
**SHADOW_FILTER_PCF5** = `1`{.docutils .literal}

Percentage closer filtering (5 samples) applies to the shadow map. This
is slower compared to hard shadow rendering. See
:ref:\`shadow_filter\<class_Light2D_property_shadow_filter\>\`.

:ref:\`ShadowFilter\<enum_Light2D_ShadowFilter\>\`
**SHADOW_FILTER_PCF13** = `2`{.docutils .literal}

Percentage closer filtering (13 samples) applies to the shadow map. This
is the slowest shadow filtering mode, and should be used sparingly. See
:ref:\`shadow_filter\<class_Light2D_property_shadow_filter\>\`.

------------------------------------------------------------------------

enum **BlendMode**: :ref:\`🔗\<enum_Light2D_BlendMode\>\`

:ref:\`BlendMode\<enum_Light2D_BlendMode\>\` **BLEND_MODE_ADD** =
`0`{.docutils .literal}

Adds the value of pixels corresponding to the Light2D to the values of
pixels under it. This is the common behavior of a light.

:ref:\`BlendMode\<enum_Light2D_BlendMode\>\` **BLEND_MODE_SUB** =
`1`{.docutils .literal}

Subtracts the value of pixels corresponding to the Light2D to the values
of pixels under it, resulting in inversed light effect.

:ref:\`BlendMode\<enum_Light2D_BlendMode\>\` **BLEND_MODE_MIX** =
`2`{.docutils .literal}

Mix the value of pixels corresponding to the Light2D to the values of
pixels under it by linear interpolation.
:::

------------------------------------------------------------------------

::: {#property-descriptions .classref-descriptions-group .section}
## Property Descriptions

:ref:\`BlendMode\<enum_Light2D_BlendMode\>\` **blend_mode** =
`0`{.docutils .literal} :ref:\`🔗\<class_Light2D_property_blend_mode\>\`

- \|void\| **set_blend_mode**(value:
  :ref:\`BlendMode\<enum_Light2D_BlendMode\>\`)
- :ref:\`BlendMode\<enum_Light2D_BlendMode\>\` **get_blend_mode**()

The Light2D\'s blend mode.

------------------------------------------------------------------------

:ref:\`Color\<class_Color\>\` **color** = `Color(1, 1, 1, 1)`{.docutils
.literal} :ref:\`🔗\<class_Light2D_property_color\>\`

- \|void\| **set_color**(value: :ref:\`Color\<class_Color\>\`)
- :ref:\`Color\<class_Color\>\` **get_color**()

The Light2D\'s :ref:\`Color\<class_Color\>\`.

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **editor_only** = `false`{.docutils
.literal} :ref:\`🔗\<class_Light2D_property_editor_only\>\`

- \|void\| **set_editor_only**(value: :ref:\`bool\<class_bool\>\`)
- :ref:\`bool\<class_bool\>\` **is_editor_only**()

If `true`{.docutils .literal}, Light2D will only appear when editing the
scene.

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **enabled** = `true`{.docutils .literal}
:ref:\`🔗\<class_Light2D_property_enabled\>\`

- \|void\| **set_enabled**(value: :ref:\`bool\<class_bool\>\`)
- :ref:\`bool\<class_bool\>\` **is_enabled**()

If `true`{.docutils .literal}, Light2D will emit light.

------------------------------------------------------------------------

:ref:\`float\<class_float\>\` **energy** = `1.0`{.docutils .literal}
:ref:\`🔗\<class_Light2D_property_energy\>\`

- \|void\| **set_energy**(value: :ref:\`float\<class_float\>\`)
- :ref:\`float\<class_float\>\` **get_energy**()

The Light2D\'s energy value. The larger the value, the stronger the
light.

------------------------------------------------------------------------

:ref:\`int\<class_int\>\` **range_item_cull_mask** = `1`{.docutils
.literal} :ref:\`🔗\<class_Light2D_property_range_item_cull_mask\>\`

- \|void\| **set_item_cull_mask**(value: :ref:\`int\<class_int\>\`)
- :ref:\`int\<class_int\>\` **get_item_cull_mask**()

The layer mask. Only objects with a matching
:ref:\`CanvasItem.light_mask\<class_CanvasItem_property_light_mask\>\`
will be affected by the Light2D. See also
:ref:\`shadow_item_cull_mask\<class_Light2D_property_shadow_item_cull_mask\>\`,
which affects which objects can cast shadows.

**Note:**
:ref:\`range_item_cull_mask\<class_Light2D_property_range_item_cull_mask\>\`
is ignored by :ref:\`DirectionalLight2D\<class_DirectionalLight2D\>\`,
which will always light a 2D node regardless of the 2D node\'s
:ref:\`CanvasItem.light_mask\<class_CanvasItem_property_light_mask\>\`.

------------------------------------------------------------------------

:ref:\`int\<class_int\>\` **range_layer_max** = `0`{.docutils .literal}
:ref:\`🔗\<class_Light2D_property_range_layer_max\>\`

- \|void\| **set_layer_range_max**(value: :ref:\`int\<class_int\>\`)
- :ref:\`int\<class_int\>\` **get_layer_range_max**()

Maximum layer value of objects that are affected by the Light2D.

------------------------------------------------------------------------

:ref:\`int\<class_int\>\` **range_layer_min** = `0`{.docutils .literal}
:ref:\`🔗\<class_Light2D_property_range_layer_min\>\`

- \|void\| **set_layer_range_min**(value: :ref:\`int\<class_int\>\`)
- :ref:\`int\<class_int\>\` **get_layer_range_min**()

Minimum layer value of objects that are affected by the Light2D.

------------------------------------------------------------------------

:ref:\`int\<class_int\>\` **range_z_max** = `1024`{.docutils .literal}
:ref:\`🔗\<class_Light2D_property_range_z_max\>\`

- \|void\| **set_z_range_max**(value: :ref:\`int\<class_int\>\`)
- :ref:\`int\<class_int\>\` **get_z_range_max**()

Maximum `z`{.docutils .literal} value of objects that are affected by
the Light2D.

------------------------------------------------------------------------

:ref:\`int\<class_int\>\` **range_z_min** = [`-1024`{.docutils
.literal}](.pre) :ref:\`🔗\<class_Light2D_property_range_z_min\>\`

- \|void\| **set_z_range_min**(value: :ref:\`int\<class_int\>\`)
- :ref:\`int\<class_int\>\` **get_z_range_min**()

Minimum `z`{.docutils .literal} value of objects that are affected by
the Light2D.

------------------------------------------------------------------------

:ref:\`Color\<class_Color\>\` **shadow_color** =
`Color(0, 0, 0, 0)`{.docutils .literal}
:ref:\`🔗\<class_Light2D_property_shadow_color\>\`

- \|void\| **set_shadow_color**(value: :ref:\`Color\<class_Color\>\`)
- :ref:\`Color\<class_Color\>\` **get_shadow_color**()

:ref:\`Color\<class_Color\>\` of shadows cast by the Light2D.

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **shadow_enabled** = `false`{.docutils
.literal} :ref:\`🔗\<class_Light2D_property_shadow_enabled\>\`

- \|void\| **set_shadow_enabled**(value: :ref:\`bool\<class_bool\>\`)
- :ref:\`bool\<class_bool\>\` **is_shadow_enabled**()

If `true`{.docutils .literal}, the Light2D will cast shadows.

------------------------------------------------------------------------

:ref:\`ShadowFilter\<enum_Light2D_ShadowFilter\>\` **shadow_filter** =
`0`{.docutils .literal}
:ref:\`🔗\<class_Light2D_property_shadow_filter\>\`

- \|void\| **set_shadow_filter**(value:
  :ref:\`ShadowFilter\<enum_Light2D_ShadowFilter\>\`)
- :ref:\`ShadowFilter\<enum_Light2D_ShadowFilter\>\`
  **get_shadow_filter**()

Shadow filter type.

------------------------------------------------------------------------

:ref:\`float\<class_float\>\` **shadow_filter_smooth** = `0.0`{.docutils
.literal} :ref:\`🔗\<class_Light2D_property_shadow_filter_smooth\>\`

- \|void\| **set_shadow_smooth**(value: :ref:\`float\<class_float\>\`)
- :ref:\`float\<class_float\>\` **get_shadow_smooth**()

Smoothing value for shadows. Higher values will result in softer
shadows, at the cost of visible streaks that can appear in shadow
rendering.
:ref:\`shadow_filter_smooth\<class_Light2D_property_shadow_filter_smooth\>\`
only has an effect if
:ref:\`shadow_filter\<class_Light2D_property_shadow_filter\>\` is
:ref:\`SHADOW_FILTER_PCF5\<class_Light2D_constant_SHADOW_FILTER_PCF5\>\`
or
:ref:\`SHADOW_FILTER_PCF13\<class_Light2D_constant_SHADOW_FILTER_PCF13\>\`.

------------------------------------------------------------------------

:ref:\`int\<class_int\>\` **shadow_item_cull_mask** = `1`{.docutils
.literal} :ref:\`🔗\<class_Light2D_property_shadow_item_cull_mask\>\`

- \|void\| **set_item_shadow_cull_mask**(value:
  :ref:\`int\<class_int\>\`)
- :ref:\`int\<class_int\>\` **get_item_shadow_cull_mask**()

The shadow mask. Used with
:ref:\`LightOccluder2D\<class_LightOccluder2D\>\` to cast shadows. Only
occluders with a matching
:ref:\`CanvasItem.light_mask\<class_CanvasItem_property_light_mask\>\`
will cast shadows. See also
:ref:\`range_item_cull_mask\<class_Light2D_property_range_item_cull_mask\>\`,
which affects which objects can *receive* the light.
:::

------------------------------------------------------------------------

::: {#method-descriptions .classref-descriptions-group .section}
## Method Descriptions

:ref:\`float\<class_float\>\` **get_height**() \|const\|
:ref:\`🔗\<class_Light2D_method_get_height\>\`

Returns the light\'s height, which is used in 2D normal mapping. See
:ref:\`PointLight2D.height\<class_PointLight2D_property_height\>\` and
:ref:\`DirectionalLight2D.height\<class_DirectionalLight2D_property_height\>\`.

------------------------------------------------------------------------

\|void\| **set_height**(height: :ref:\`float\<class_float\>\`)
:ref:\`🔗\<class_Light2D_method_set_height\>\`

Sets the light\'s height, which is used in 2D normal mapping. See
:ref:\`PointLight2D.height\<class_PointLight2D_property_height\>\` and
:ref:\`DirectionalLight2D.height\<class_DirectionalLight2D_property_height\>\`.
:::
::::::::::
:::::::::::
