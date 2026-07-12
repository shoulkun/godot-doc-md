::::::: document
  ------------- ------
  github_url:   hide
  ------------- ------

:::::: {#rdpipelinespecializationconstant .section}
[]{#class-rdpipelinespecializationconstant}

# RDPipelineSpecializationConstant

**Inherits:** :ref:\`RefCounted\<class_RefCounted\>\` **\<**
:ref:\`Object\<class_Object\>\`

Pipeline specialization constant (used by
:ref:\`RenderingDevice\<class_RenderingDevice\>\`).

::: {#description .classref-introduction-group .section}
## Description

A *specialization constant* is a way to create additional variants of
shaders without actually increasing the number of shader versions that
are compiled. This allows improving performance by reducing the number
of shader versions and reducing `if`{.docutils .literal} branching,
while still allowing shaders to be flexible for different use cases.

This object is used by
:ref:\`RenderingDevice\<class_RenderingDevice\>\`.
:::

::: {#properties .classref-reftable-group .section}
## Properties

  ----------------------------------- ------------------------------------------------------------------------------------- -------------------------
  :ref:\`int\<class_int\>\`           :ref:\`constant_id\<class_RDPipelineSpecializationConstant_property_constant_id\>\`   `0`{.docutils .literal}
  :ref:\`Variant\<class_Variant\>\`   :ref:\`value\<class_RDPipelineSpecializationConstant_property_value\>\`                
  ----------------------------------- ------------------------------------------------------------------------------------- -------------------------
:::

------------------------------------------------------------------------

::: {#property-descriptions .classref-descriptions-group .section}
## Property Descriptions

:ref:\`int\<class_int\>\` **constant_id** = `0`{.docutils .literal}
:ref:\`🔗\<class_RDPipelineSpecializationConstant_property_constant_id\>\`

- \|void\| **set_constant_id**(value: :ref:\`int\<class_int\>\`)
- :ref:\`int\<class_int\>\` **get_constant_id**()

The identifier of the specialization constant. This is a value starting
from `0`{.docutils .literal} and that increments for every different
specialization constant for a given shader.

------------------------------------------------------------------------

:ref:\`Variant\<class_Variant\>\` **value**
:ref:\`🔗\<class_RDPipelineSpecializationConstant_property_value\>\`

- \|void\| **set_value**(value: :ref:\`Variant\<class_Variant\>\`)
- :ref:\`Variant\<class_Variant\>\` **get_value**()

The specialization constant\'s value. Only :ref:\`bool\<class_bool\>\`,
:ref:\`int\<class_int\>\` and :ref:\`float\<class_float\>\` types are
valid for specialization constants.
:::
::::::
:::::::
