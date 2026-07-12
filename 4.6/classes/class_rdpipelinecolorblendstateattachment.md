::::::::: document
  ------------- ------
  github_url:   hide
  ------------- ------

:::::::: {#rdpipelinecolorblendstateattachment .section}
[]{#class-rdpipelinecolorblendstateattachment}

# RDPipelineColorBlendStateAttachment

**Inherits:** :ref:\`RefCounted\<class_RefCounted\>\` **\<**
:ref:\`Object\<class_Object\>\`

Pipeline color blend state attachment (used by
:ref:\`RenderingDevice\<class_RenderingDevice\>\`).

::: {#description .classref-introduction-group .section}
## Description

Controls how blending between source and destination fragments is
performed when using :ref:\`RenderingDevice\<class_RenderingDevice\>\`.

For reference, this is how common user-facing blend modes are
implemented in Godot\'s 2D renderer:

**Mix:**

``` literal-block

var attachment = RDPipelineColorBlendStateAttachment.new()
attachment.enable_blend = true
attachment.color_blend_op = RenderingDevice.BLEND_OP_ADD
attachment.src_color_blend_factor = RenderingDevice.BLEND_FACTOR_SRC_ALPHA
attachment.dst_color_blend_factor = RenderingDevice.BLEND_FACTOR_ONE_MINUS_SRC_ALPHA
attachment.alpha_blend_op = RenderingDevice.BLEND_OP_ADD
attachment.src_alpha_blend_factor = RenderingDevice.BLEND_FACTOR_ONE
attachment.dst_alpha_blend_factor = RenderingDevice.BLEND_FACTOR_ONE_MINUS_SRC_ALPHA
```

**Add:**

``` literal-block

var attachment = RDPipelineColorBlendStateAttachment.new()
attachment.enable_blend = true
attachment.alpha_blend_op = RenderingDevice.BLEND_OP_ADD
attachment.color_blend_op = RenderingDevice.BLEND_OP_ADD
attachment.src_color_blend_factor = RenderingDevice.BLEND_FACTOR_SRC_ALPHA
attachment.dst_color_blend_factor = RenderingDevice.BLEND_FACTOR_ONE
attachment.src_alpha_blend_factor = RenderingDevice.BLEND_FACTOR_SRC_ALPHA
attachment.dst_alpha_blend_factor = RenderingDevice.BLEND_FACTOR_ONE
```

**Subtract:**

``` literal-block

var attachment = RDPipelineColorBlendStateAttachment.new()
attachment.enable_blend = true
attachment.alpha_blend_op = RenderingDevice.BLEND_OP_REVERSE_SUBTRACT
attachment.color_blend_op = RenderingDevice.BLEND_OP_REVERSE_SUBTRACT
attachment.src_color_blend_factor = RenderingDevice.BLEND_FACTOR_SRC_ALPHA
attachment.dst_color_blend_factor = RenderingDevice.BLEND_FACTOR_ONE
attachment.src_alpha_blend_factor = RenderingDevice.BLEND_FACTOR_SRC_ALPHA
attachment.dst_alpha_blend_factor = RenderingDevice.BLEND_FACTOR_ONE
```

**Multiply:**

``` literal-block

var attachment = RDPipelineColorBlendStateAttachment.new()
attachment.enable_blend = true
attachment.alpha_blend_op = RenderingDevice.BLEND_OP_ADD
attachment.color_blend_op = RenderingDevice.BLEND_OP_ADD
attachment.src_color_blend_factor = RenderingDevice.BLEND_FACTOR_DST_COLOR
attachment.dst_color_blend_factor = RenderingDevice.BLEND_FACTOR_ZERO
attachment.src_alpha_blend_factor = RenderingDevice.BLEND_FACTOR_DST_ALPHA
attachment.dst_alpha_blend_factor = RenderingDevice.BLEND_FACTOR_ZERO
```

**Pre-multiplied alpha:**

``` literal-block

var attachment = RDPipelineColorBlendStateAttachment.new()
attachment.enable_blend = true
attachment.alpha_blend_op = RenderingDevice.BLEND_OP_ADD
attachment.color_blend_op = RenderingDevice.BLEND_OP_ADD
attachment.src_color_blend_factor = RenderingDevice.BLEND_FACTOR_ONE
attachment.dst_color_blend_factor = RenderingDevice.BLEND_FACTOR_ONE_MINUS_SRC_ALPHA
attachment.src_alpha_blend_factor = RenderingDevice.BLEND_FACTOR_ONE
attachment.dst_alpha_blend_factor = RenderingDevice.BLEND_FACTOR_ONE_MINUS_SRC_ALPHA
```
:::

::: {#properties .classref-reftable-group .section}
## Properties

  ---------------------------------------------------------------- -------------------------------------------------------------------------------------------------------------- -----------------------------
  :ref:\`BlendOperation\<enum_RenderingDevice_BlendOperation\>\`   :ref:\`alpha_blend_op\<class_RDPipelineColorBlendStateAttachment_property_alpha_blend_op\>\`                   `0`{.docutils .literal}
  :ref:\`BlendOperation\<enum_RenderingDevice_BlendOperation\>\`   :ref:\`color_blend_op\<class_RDPipelineColorBlendStateAttachment_property_color_blend_op\>\`                   `0`{.docutils .literal}
  :ref:\`BlendFactor\<enum_RenderingDevice_BlendFactor\>\`         :ref:\`dst_alpha_blend_factor\<class_RDPipelineColorBlendStateAttachment_property_dst_alpha_blend_factor\>\`   `0`{.docutils .literal}
  :ref:\`BlendFactor\<enum_RenderingDevice_BlendFactor\>\`         :ref:\`dst_color_blend_factor\<class_RDPipelineColorBlendStateAttachment_property_dst_color_blend_factor\>\`   `0`{.docutils .literal}
  :ref:\`bool\<class_bool\>\`                                      :ref:\`enable_blend\<class_RDPipelineColorBlendStateAttachment_property_enable_blend\>\`                       `false`{.docutils .literal}
  :ref:\`BlendFactor\<enum_RenderingDevice_BlendFactor\>\`         :ref:\`src_alpha_blend_factor\<class_RDPipelineColorBlendStateAttachment_property_src_alpha_blend_factor\>\`   `0`{.docutils .literal}
  :ref:\`BlendFactor\<enum_RenderingDevice_BlendFactor\>\`         :ref:\`src_color_blend_factor\<class_RDPipelineColorBlendStateAttachment_property_src_color_blend_factor\>\`   `0`{.docutils .literal}
  :ref:\`bool\<class_bool\>\`                                      :ref:\`write_a\<class_RDPipelineColorBlendStateAttachment_property_write_a\>\`                                 `true`{.docutils .literal}
  :ref:\`bool\<class_bool\>\`                                      :ref:\`write_b\<class_RDPipelineColorBlendStateAttachment_property_write_b\>\`                                 `true`{.docutils .literal}
  :ref:\`bool\<class_bool\>\`                                      :ref:\`write_g\<class_RDPipelineColorBlendStateAttachment_property_write_g\>\`                                 `true`{.docutils .literal}
  :ref:\`bool\<class_bool\>\`                                      :ref:\`write_r\<class_RDPipelineColorBlendStateAttachment_property_write_r\>\`                                 `true`{.docutils .literal}
  ---------------------------------------------------------------- -------------------------------------------------------------------------------------------------------------- -----------------------------
:::

::: {#methods .classref-reftable-group .section}
## Methods

  ---------- --------------------------------------------------------------------------------------
  \|void\|   :ref:\`set_as_mix\<class_RDPipelineColorBlendStateAttachment_method_set_as_mix\>\`()
  ---------- --------------------------------------------------------------------------------------
:::

------------------------------------------------------------------------

::: {#property-descriptions .classref-descriptions-group .section}
## Property Descriptions

:ref:\`BlendOperation\<enum_RenderingDevice_BlendOperation\>\`
**alpha_blend_op** = `0`{.docutils .literal}
:ref:\`🔗\<class_RDPipelineColorBlendStateAttachment_property_alpha_blend_op\>\`

- \|void\| **set_alpha_blend_op**(value:
  :ref:\`BlendOperation\<enum_RenderingDevice_BlendOperation\>\`)
- :ref:\`BlendOperation\<enum_RenderingDevice_BlendOperation\>\`
  **get_alpha_blend_op**()

The blend mode to use for the alpha channel.

------------------------------------------------------------------------

:ref:\`BlendOperation\<enum_RenderingDevice_BlendOperation\>\`
**color_blend_op** = `0`{.docutils .literal}
:ref:\`🔗\<class_RDPipelineColorBlendStateAttachment_property_color_blend_op\>\`

- \|void\| **set_color_blend_op**(value:
  :ref:\`BlendOperation\<enum_RenderingDevice_BlendOperation\>\`)
- :ref:\`BlendOperation\<enum_RenderingDevice_BlendOperation\>\`
  **get_color_blend_op**()

The blend mode to use for the red/green/blue color channels.

------------------------------------------------------------------------

:ref:\`BlendFactor\<enum_RenderingDevice_BlendFactor\>\`
**dst_alpha_blend_factor** = `0`{.docutils .literal}
:ref:\`🔗\<class_RDPipelineColorBlendStateAttachment_property_dst_alpha_blend_factor\>\`

- \|void\| **set_dst_alpha_blend_factor**(value:
  :ref:\`BlendFactor\<enum_RenderingDevice_BlendFactor\>\`)
- :ref:\`BlendFactor\<enum_RenderingDevice_BlendFactor\>\`
  **get_dst_alpha_blend_factor**()

Controls how the blend factor for the alpha channel is determined based
on the destination\'s fragments.

------------------------------------------------------------------------

:ref:\`BlendFactor\<enum_RenderingDevice_BlendFactor\>\`
**dst_color_blend_factor** = `0`{.docutils .literal}
:ref:\`🔗\<class_RDPipelineColorBlendStateAttachment_property_dst_color_blend_factor\>\`

- \|void\| **set_dst_color_blend_factor**(value:
  :ref:\`BlendFactor\<enum_RenderingDevice_BlendFactor\>\`)
- :ref:\`BlendFactor\<enum_RenderingDevice_BlendFactor\>\`
  **get_dst_color_blend_factor**()

Controls how the blend factor for the color channels is determined based
on the destination\'s fragments.

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **enable_blend** = `false`{.docutils
.literal}
:ref:\`🔗\<class_RDPipelineColorBlendStateAttachment_property_enable_blend\>\`

- \|void\| **set_enable_blend**(value: :ref:\`bool\<class_bool\>\`)
- :ref:\`bool\<class_bool\>\` **get_enable_blend**()

If `true`{.docutils .literal}, performs blending between the source and
destination according to the factors defined in
:ref:\`src_color_blend_factor\<class_RDPipelineColorBlendStateAttachment_property_src_color_blend_factor\>\`,
:ref:\`dst_color_blend_factor\<class_RDPipelineColorBlendStateAttachment_property_dst_color_blend_factor\>\`,
:ref:\`src_alpha_blend_factor\<class_RDPipelineColorBlendStateAttachment_property_src_alpha_blend_factor\>\`
and
:ref:\`dst_alpha_blend_factor\<class_RDPipelineColorBlendStateAttachment_property_dst_alpha_blend_factor\>\`.
The blend modes
:ref:\`color_blend_op\<class_RDPipelineColorBlendStateAttachment_property_color_blend_op\>\`
and
:ref:\`alpha_blend_op\<class_RDPipelineColorBlendStateAttachment_property_alpha_blend_op\>\`
are also taken into account, with
:ref:\`write_r\<class_RDPipelineColorBlendStateAttachment_property_write_r\>\`,
:ref:\`write_g\<class_RDPipelineColorBlendStateAttachment_property_write_g\>\`,
:ref:\`write_b\<class_RDPipelineColorBlendStateAttachment_property_write_b\>\`
and
:ref:\`write_a\<class_RDPipelineColorBlendStateAttachment_property_write_a\>\`
controlling the output.

------------------------------------------------------------------------

:ref:\`BlendFactor\<enum_RenderingDevice_BlendFactor\>\`
**src_alpha_blend_factor** = `0`{.docutils .literal}
:ref:\`🔗\<class_RDPipelineColorBlendStateAttachment_property_src_alpha_blend_factor\>\`

- \|void\| **set_src_alpha_blend_factor**(value:
  :ref:\`BlendFactor\<enum_RenderingDevice_BlendFactor\>\`)
- :ref:\`BlendFactor\<enum_RenderingDevice_BlendFactor\>\`
  **get_src_alpha_blend_factor**()

Controls how the blend factor for the alpha channel is determined based
on the source\'s fragments.

------------------------------------------------------------------------

:ref:\`BlendFactor\<enum_RenderingDevice_BlendFactor\>\`
**src_color_blend_factor** = `0`{.docutils .literal}
:ref:\`🔗\<class_RDPipelineColorBlendStateAttachment_property_src_color_blend_factor\>\`

- \|void\| **set_src_color_blend_factor**(value:
  :ref:\`BlendFactor\<enum_RenderingDevice_BlendFactor\>\`)
- :ref:\`BlendFactor\<enum_RenderingDevice_BlendFactor\>\`
  **get_src_color_blend_factor**()

Controls how the blend factor for the color channels is determined based
on the source\'s fragments.

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **write_a** = `true`{.docutils .literal}
:ref:\`🔗\<class_RDPipelineColorBlendStateAttachment_property_write_a\>\`

- \|void\| **set_write_a**(value: :ref:\`bool\<class_bool\>\`)
- :ref:\`bool\<class_bool\>\` **get_write_a**()

If `true`{.docutils .literal}, writes the new alpha channel to the final
result.

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **write_b** = `true`{.docutils .literal}
:ref:\`🔗\<class_RDPipelineColorBlendStateAttachment_property_write_b\>\`

- \|void\| **set_write_b**(value: :ref:\`bool\<class_bool\>\`)
- :ref:\`bool\<class_bool\>\` **get_write_b**()

If `true`{.docutils .literal}, writes the new blue color channel to the
final result.

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **write_g** = `true`{.docutils .literal}
:ref:\`🔗\<class_RDPipelineColorBlendStateAttachment_property_write_g\>\`

- \|void\| **set_write_g**(value: :ref:\`bool\<class_bool\>\`)
- :ref:\`bool\<class_bool\>\` **get_write_g**()

If `true`{.docutils .literal}, writes the new green color channel to the
final result.

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **write_r** = `true`{.docutils .literal}
:ref:\`🔗\<class_RDPipelineColorBlendStateAttachment_property_write_r\>\`

- \|void\| **set_write_r**(value: :ref:\`bool\<class_bool\>\`)
- :ref:\`bool\<class_bool\>\` **get_write_r**()

If `true`{.docutils .literal}, writes the new red color channel to the
final result.
:::

------------------------------------------------------------------------

::: {#method-descriptions .classref-descriptions-group .section}
## Method Descriptions

\|void\| **set_as_mix**()
:ref:\`🔗\<class_RDPipelineColorBlendStateAttachment_method_set_as_mix\>\`

Convenience method to perform standard mix blending with straight
(non-premultiplied) alpha. This sets
:ref:\`enable_blend\<class_RDPipelineColorBlendStateAttachment_property_enable_blend\>\`
to `true`{.docutils .literal},
:ref:\`src_color_blend_factor\<class_RDPipelineColorBlendStateAttachment_property_src_color_blend_factor\>\`
to
:ref:\`RenderingDevice.BLEND_FACTOR_SRC_ALPHA\<class_RenderingDevice_constant_BLEND_FACTOR_SRC_ALPHA\>\`,
:ref:\`dst_color_blend_factor\<class_RDPipelineColorBlendStateAttachment_property_dst_color_blend_factor\>\`
to
:ref:\`RenderingDevice.BLEND_FACTOR_ONE_MINUS_SRC_ALPHA\<class_RenderingDevice_constant_BLEND_FACTOR_ONE_MINUS_SRC_ALPHA\>\`,
:ref:\`src_alpha_blend_factor\<class_RDPipelineColorBlendStateAttachment_property_src_alpha_blend_factor\>\`
to
:ref:\`RenderingDevice.BLEND_FACTOR_SRC_ALPHA\<class_RenderingDevice_constant_BLEND_FACTOR_SRC_ALPHA\>\`
and
:ref:\`dst_alpha_blend_factor\<class_RDPipelineColorBlendStateAttachment_property_dst_alpha_blend_factor\>\`
to
:ref:\`RenderingDevice.BLEND_FACTOR_ONE_MINUS_SRC_ALPHA\<class_RenderingDevice_constant_BLEND_FACTOR_ONE_MINUS_SRC_ALPHA\>\`.
:::
::::::::
:::::::::
