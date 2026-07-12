::::::: document
  ------------- ------
  github_url:   hide
  ------------- ------

:::::: {#rdpipelinemultisamplestate .section}
[]{#class-rdpipelinemultisamplestate}

# RDPipelineMultisampleState

**Inherits:** :ref:\`RefCounted\<class_RefCounted\>\` **\<**
:ref:\`Object\<class_Object\>\`

Pipeline multisample state (used by
:ref:\`RenderingDevice\<class_RenderingDevice\>\`).

::: {#description .classref-introduction-group .section}
## Description

**RDPipelineMultisampleState** is used to control how multisample or
supersample antialiasing is being performed when rendering using
:ref:\`RenderingDevice\<class_RenderingDevice\>\`.
:::

::: {#properties .classref-reftable-group .section}
## Properties

  ---------------------------------------------------------------- --------------------------------------------------------------------------------------------------------- -----------------------------
  :ref:\`bool\<class_bool\>\`                                      :ref:\`enable_alpha_to_coverage\<class_RDPipelineMultisampleState_property_enable_alpha_to_coverage\>\`   `false`{.docutils .literal}
  :ref:\`bool\<class_bool\>\`                                      :ref:\`enable_alpha_to_one\<class_RDPipelineMultisampleState_property_enable_alpha_to_one\>\`             `false`{.docutils .literal}
  :ref:\`bool\<class_bool\>\`                                      :ref:\`enable_sample_shading\<class_RDPipelineMultisampleState_property_enable_sample_shading\>\`         `false`{.docutils .literal}
  :ref:\`float\<class_float\>\`                                    :ref:\`min_sample_shading\<class_RDPipelineMultisampleState_property_min_sample_shading\>\`               `0.0`{.docutils .literal}
  :ref:\`TextureSamples\<enum_RenderingDevice_TextureSamples\>\`   :ref:\`sample_count\<class_RDPipelineMultisampleState_property_sample_count\>\`                           `0`{.docutils .literal}
  :ref:\`Array\<class_Array\>\`\[:ref:\`int\<class_int\>\`\]       :ref:\`sample_masks\<class_RDPipelineMultisampleState_property_sample_masks\>\`                           `[]`{.docutils .literal}
  ---------------------------------------------------------------- --------------------------------------------------------------------------------------------------------- -----------------------------
:::

------------------------------------------------------------------------

::: {#property-descriptions .classref-descriptions-group .section}
## Property Descriptions

:ref:\`bool\<class_bool\>\` **enable_alpha_to_coverage** =
`false`{.docutils .literal}
:ref:\`🔗\<class_RDPipelineMultisampleState_property_enable_alpha_to_coverage\>\`

- \|void\| **set_enable_alpha_to_coverage**(value:
  :ref:\`bool\<class_bool\>\`)
- :ref:\`bool\<class_bool\>\` **get_enable_alpha_to_coverage**()

If `true`{.docutils .literal}, alpha to coverage is enabled. This
generates a temporary coverage value based on the alpha component of the
fragment\'s first color output. This allows alpha transparency to make
use of multisample antialiasing.

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **enable_alpha_to_one** = `false`{.docutils
.literal}
:ref:\`🔗\<class_RDPipelineMultisampleState_property_enable_alpha_to_one\>\`

- \|void\| **set_enable_alpha_to_one**(value:
  :ref:\`bool\<class_bool\>\`)
- :ref:\`bool\<class_bool\>\` **get_enable_alpha_to_one**()

If `true`{.docutils .literal}, alpha is forced to either `0.0`{.docutils
.literal} or `1.0`{.docutils .literal}. This allows hardening the edges
of antialiased alpha transparencies. Only relevant if
:ref:\`enable_alpha_to_coverage\<class_RDPipelineMultisampleState_property_enable_alpha_to_coverage\>\`
is `true`{.docutils .literal}.

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **enable_sample_shading** =
`false`{.docutils .literal}
:ref:\`🔗\<class_RDPipelineMultisampleState_property_enable_sample_shading\>\`

- \|void\| **set_enable_sample_shading**(value:
  :ref:\`bool\<class_bool\>\`)
- :ref:\`bool\<class_bool\>\` **get_enable_sample_shading**()

If `true`{.docutils .literal}, enables per-sample shading which replaces
MSAA by SSAA. This provides higher quality antialiasing that works with
transparent (alpha scissor) edges. This has a very high performance
cost. See also
:ref:\`min_sample_shading\<class_RDPipelineMultisampleState_property_min_sample_shading\>\`.
See the [per-sample shading Vulkan
documentation](https://registry.khronos.org/vulkan/specs/1.3-extensions/html/vkspec.html#primsrast-sampleshading){.reference
.external} for more details.

------------------------------------------------------------------------

:ref:\`float\<class_float\>\` **min_sample_shading** = `0.0`{.docutils
.literal}
:ref:\`🔗\<class_RDPipelineMultisampleState_property_min_sample_shading\>\`

- \|void\| **set_min_sample_shading**(value:
  :ref:\`float\<class_float\>\`)
- :ref:\`float\<class_float\>\` **get_min_sample_shading**()

The multiplier of
:ref:\`sample_count\<class_RDPipelineMultisampleState_property_sample_count\>\`
that determines how many samples are performed for each fragment. Must
be between `0.0`{.docutils .literal} and `1.0`{.docutils .literal}
(inclusive). Only effective if
:ref:\`enable_sample_shading\<class_RDPipelineMultisampleState_property_enable_sample_shading\>\`
is `true`{.docutils .literal}. If
:ref:\`min_sample_shading\<class_RDPipelineMultisampleState_property_min_sample_shading\>\`
is `1.0`{.docutils .literal}, fragment invocation must only read from
the coverage index sample. Tile image access must not be used if
:ref:\`enable_sample_shading\<class_RDPipelineMultisampleState_property_enable_sample_shading\>\`
is *not* `1.0`{.docutils .literal}.

------------------------------------------------------------------------

:ref:\`TextureSamples\<enum_RenderingDevice_TextureSamples\>\`
**sample_count** = `0`{.docutils .literal}
:ref:\`🔗\<class_RDPipelineMultisampleState_property_sample_count\>\`

- \|void\| **set_sample_count**(value:
  :ref:\`TextureSamples\<enum_RenderingDevice_TextureSamples\>\`)
- :ref:\`TextureSamples\<enum_RenderingDevice_TextureSamples\>\`
  **get_sample_count**()

The number of MSAA samples (or SSAA samples if
:ref:\`enable_sample_shading\<class_RDPipelineMultisampleState_property_enable_sample_shading\>\`
is `true`{.docutils .literal}) to perform. Higher values result in
better antialiasing, at the cost of performance.

------------------------------------------------------------------------

:ref:\`Array\<class_Array\>\`\[:ref:\`int\<class_int\>\`\]
**sample_masks** = `[]`{.docutils .literal}
:ref:\`🔗\<class_RDPipelineMultisampleState_property_sample_masks\>\`

- \|void\| **set_sample_masks**(value:
  :ref:\`Array\<class_Array\>\`\[:ref:\`int\<class_int\>\`\])
- :ref:\`Array\<class_Array\>\`\[:ref:\`int\<class_int\>\`\]
  **get_sample_masks**()

The sample mask array. See the [sample mask Vulkan
documentation](https://registry.khronos.org/vulkan/specs/1.3-extensions/html/vkspec.html#fragops-samplemask){.reference
.external} for more details.
:::
::::::
:::::::
