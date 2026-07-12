:::::::: document
  ------------- ------
  github_url:   hide
  ------------- ------

::::::: {#visualshadernodebillboard .section}
[]{#class-visualshadernodebillboard}

# VisualShaderNodeBillboard

**Inherits:** :ref:\`VisualShaderNode\<class_VisualShaderNode\>\` **\<**
:ref:\`Resource\<class_Resource\>\` **\<**
:ref:\`RefCounted\<class_RefCounted\>\` **\<**
:ref:\`Object\<class_Object\>\`

A node that controls how the object faces the camera to be used within
the visual shader graph.

::: {#description .classref-introduction-group .section}
## Description

The output port of this node needs to be connected to
`Model View Matrix`{.docutils .literal} port of
:ref:\`VisualShaderNodeOutput\<class_VisualShaderNodeOutput\>\`.
:::

::: {#properties .classref-reftable-group .section}
## Properties

  ------------------------------------------------------------------------ ------------------------------------------------------------------------------------ -----------------------------
  :ref:\`BillboardType\<enum_VisualShaderNodeBillboard_BillboardType\>\`   :ref:\`billboard_type\<class_VisualShaderNodeBillboard_property_billboard_type\>\`   `1`{.docutils .literal}
  :ref:\`bool\<class_bool\>\`                                              :ref:\`keep_scale\<class_VisualShaderNodeBillboard_property_keep_scale\>\`           `false`{.docutils .literal}
  ------------------------------------------------------------------------ ------------------------------------------------------------------------------------ -----------------------------
:::

------------------------------------------------------------------------

::: {#enumerations .classref-descriptions-group .section}
## Enumerations

enum **BillboardType**:
:ref:\`🔗\<enum_VisualShaderNodeBillboard_BillboardType\>\`

:ref:\`BillboardType\<enum_VisualShaderNodeBillboard_BillboardType\>\`
**BILLBOARD_TYPE_DISABLED** = `0`{.docutils .literal}

Billboarding is disabled and the node does nothing.

:ref:\`BillboardType\<enum_VisualShaderNodeBillboard_BillboardType\>\`
**BILLBOARD_TYPE_ENABLED** = `1`{.docutils .literal}

A standard billboarding algorithm is enabled.

:ref:\`BillboardType\<enum_VisualShaderNodeBillboard_BillboardType\>\`
**BILLBOARD_TYPE_FIXED_Y** = `2`{.docutils .literal}

A billboarding algorithm to rotate around Y-axis is enabled.

:ref:\`BillboardType\<enum_VisualShaderNodeBillboard_BillboardType\>\`
**BILLBOARD_TYPE_PARTICLES** = `3`{.docutils .literal}

A billboarding algorithm designed to use on particles is enabled.

:ref:\`BillboardType\<enum_VisualShaderNodeBillboard_BillboardType\>\`
**BILLBOARD_TYPE_MAX** = `4`{.docutils .literal}

Represents the size of the
:ref:\`BillboardType\<enum_VisualShaderNodeBillboard_BillboardType\>\`
enum.
:::

------------------------------------------------------------------------

::: {#property-descriptions .classref-descriptions-group .section}
## Property Descriptions

:ref:\`BillboardType\<enum_VisualShaderNodeBillboard_BillboardType\>\`
**billboard_type** = `1`{.docutils .literal}
:ref:\`🔗\<class_VisualShaderNodeBillboard_property_billboard_type\>\`

- \|void\| **set_billboard_type**(value:
  :ref:\`BillboardType\<enum_VisualShaderNodeBillboard_BillboardType\>\`)
- :ref:\`BillboardType\<enum_VisualShaderNodeBillboard_BillboardType\>\`
  **get_billboard_type**()

Controls how the object faces the camera.

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **keep_scale** = `false`{.docutils .literal}
:ref:\`🔗\<class_VisualShaderNodeBillboard_property_keep_scale\>\`

- \|void\| **set_keep_scale_enabled**(value:
  :ref:\`bool\<class_bool\>\`)
- :ref:\`bool\<class_bool\>\` **is_keep_scale_enabled**()

If `true`{.docutils .literal}, the shader will keep the scale set for
the mesh. Otherwise, the scale is lost when billboarding.
:::
:::::::
::::::::
