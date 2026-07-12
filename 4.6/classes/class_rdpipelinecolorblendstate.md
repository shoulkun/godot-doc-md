::::::: document
  ------------- ------
  github_url:   hide
  ------------- ------

:::::: {#rdpipelinecolorblendstate .section}
[]{#class-rdpipelinecolorblendstate}

# RDPipelineColorBlendState

**Inherits:** :ref:\`RefCounted\<class_RefCounted\>\` **\<**
:ref:\`Object\<class_Object\>\`

Pipeline color blend state (used by
:ref:\`RenderingDevice\<class_RenderingDevice\>\`).

::: {#description .classref-introduction-group .section}
## Description

This object is used by
:ref:\`RenderingDevice\<class_RenderingDevice\>\`.
:::

::: {#properties .classref-reftable-group .section}
## Properties

  ---------------------------------------------------------------------------------------------------------------------------- -------------------------------------------------------------------------------------- -----------------------------------------
  :ref:\`Array\<class_Array\>\`\[:ref:\`RDPipelineColorBlendStateAttachment\<class_RDPipelineColorBlendStateAttachment\>\`\]   :ref:\`attachments\<class_RDPipelineColorBlendState_property_attachments\>\`           `[]`{.docutils .literal}
  :ref:\`Color\<class_Color\>\`                                                                                                :ref:\`blend_constant\<class_RDPipelineColorBlendState_property_blend_constant\>\`     `Color(0, 0, 0, 1)`{.docutils .literal}
  :ref:\`bool\<class_bool\>\`                                                                                                  :ref:\`enable_logic_op\<class_RDPipelineColorBlendState_property_enable_logic_op\>\`   `false`{.docutils .literal}
  :ref:\`LogicOperation\<enum_RenderingDevice_LogicOperation\>\`                                                               :ref:\`logic_op\<class_RDPipelineColorBlendState_property_logic_op\>\`                 `0`{.docutils .literal}
  ---------------------------------------------------------------------------------------------------------------------------- -------------------------------------------------------------------------------------- -----------------------------------------
:::

------------------------------------------------------------------------

::: {#property-descriptions .classref-descriptions-group .section}
## Property Descriptions

:ref:\`Array\<class_Array\>\`\[:ref:\`RDPipelineColorBlendStateAttachment\<class_RDPipelineColorBlendStateAttachment\>\`\]
**attachments** = `[]`{.docutils .literal}
:ref:\`🔗\<class_RDPipelineColorBlendState_property_attachments\>\`

- \|void\| **set_attachments**(value:
  :ref:\`Array\<class_Array\>\`\[:ref:\`RDPipelineColorBlendStateAttachment\<class_RDPipelineColorBlendStateAttachment\>\`\])
- :ref:\`Array\<class_Array\>\`\[:ref:\`RDPipelineColorBlendStateAttachment\<class_RDPipelineColorBlendStateAttachment\>\`\]
  **get_attachments**()

The attachments that are blended together.

------------------------------------------------------------------------

:ref:\`Color\<class_Color\>\` **blend_constant** =
`Color(0, 0, 0, 1)`{.docutils .literal}
:ref:\`🔗\<class_RDPipelineColorBlendState_property_blend_constant\>\`

- \|void\| **set_blend_constant**(value: :ref:\`Color\<class_Color\>\`)
- :ref:\`Color\<class_Color\>\` **get_blend_constant**()

The constant color to blend with. See also
:ref:\`RenderingDevice.draw_list_set_blend_constants()\<class_RenderingDevice_method_draw_list_set_blend_constants\>\`.

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **enable_logic_op** = `false`{.docutils
.literal}
:ref:\`🔗\<class_RDPipelineColorBlendState_property_enable_logic_op\>\`

- \|void\| **set_enable_logic_op**(value: :ref:\`bool\<class_bool\>\`)
- :ref:\`bool\<class_bool\>\` **get_enable_logic_op**()

If `true`{.docutils .literal}, performs the logic operation defined in
:ref:\`logic_op\<class_RDPipelineColorBlendState_property_logic_op\>\`.

------------------------------------------------------------------------

:ref:\`LogicOperation\<enum_RenderingDevice_LogicOperation\>\`
**logic_op** = `0`{.docutils .literal}
:ref:\`🔗\<class_RDPipelineColorBlendState_property_logic_op\>\`

- \|void\| **set_logic_op**(value:
  :ref:\`LogicOperation\<enum_RenderingDevice_LogicOperation\>\`)
- :ref:\`LogicOperation\<enum_RenderingDevice_LogicOperation\>\`
  **get_logic_op**()

The logic operation to perform for blending. Only effective if
:ref:\`enable_logic_op\<class_RDPipelineColorBlendState_property_enable_logic_op\>\`
is `true`{.docutils .literal}.
:::
::::::
:::::::
