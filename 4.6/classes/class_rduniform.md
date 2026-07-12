::::::::: document
  ------------- ------
  github_url:   hide
  ------------- ------

:::::::: {#rduniform .section}
[]{#class-rduniform}

# RDUniform

**Inherits:** :ref:\`RefCounted\<class_RefCounted\>\` **\<**
:ref:\`Object\<class_Object\>\`

Shader uniform (used by
:ref:\`RenderingDevice\<class_RenderingDevice\>\`).

::: {#description .classref-introduction-group .section}
## Description

This object is used by
:ref:\`RenderingDevice\<class_RenderingDevice\>\`.
:::

::: {#properties .classref-reftable-group .section}
## Properties

  ---------------------------------------------------------- ---------------------------------------------------------------- -------------------------
  :ref:\`int\<class_int\>\`                                  :ref:\`binding\<class_RDUniform_property_binding\>\`             `0`{.docutils .literal}
  :ref:\`UniformType\<enum_RenderingDevice_UniformType\>\`   :ref:\`uniform_type\<class_RDUniform_property_uniform_type\>\`   `3`{.docutils .literal}
  ---------------------------------------------------------- ---------------------------------------------------------------- -------------------------
:::

::: {#methods .classref-reftable-group .section}
## Methods

  ------------------------------------------------------------ ---------------------------------------------------------------------------------
  \|void\|                                                     :ref:\`add_id\<class_RDUniform_method_add_id\>\`(id: :ref:\`RID\<class_RID\>\`)
  \|void\|                                                     :ref:\`clear_ids\<class_RDUniform_method_clear_ids\>\`()
  :ref:\`Array\<class_Array\>\`\[:ref:\`RID\<class_RID\>\`\]   :ref:\`get_ids\<class_RDUniform_method_get_ids\>\`() \|const\|
  ------------------------------------------------------------ ---------------------------------------------------------------------------------
:::

------------------------------------------------------------------------

::: {#property-descriptions .classref-descriptions-group .section}
## Property Descriptions

:ref:\`int\<class_int\>\` **binding** = `0`{.docutils .literal}
:ref:\`🔗\<class_RDUniform_property_binding\>\`

- \|void\| **set_binding**(value: :ref:\`int\<class_int\>\`)
- :ref:\`int\<class_int\>\` **get_binding**()

The uniform\'s binding.

------------------------------------------------------------------------

:ref:\`UniformType\<enum_RenderingDevice_UniformType\>\`
**uniform_type** = `3`{.docutils .literal}
:ref:\`🔗\<class_RDUniform_property_uniform_type\>\`

- \|void\| **set_uniform_type**(value:
  :ref:\`UniformType\<enum_RenderingDevice_UniformType\>\`)
- :ref:\`UniformType\<enum_RenderingDevice_UniformType\>\`
  **get_uniform_type**()

The uniform\'s data type.
:::

------------------------------------------------------------------------

::: {#method-descriptions .classref-descriptions-group .section}
## Method Descriptions

\|void\| **add_id**(id: :ref:\`RID\<class_RID\>\`)
:ref:\`🔗\<class_RDUniform_method_add_id\>\`

Binds the given id to the uniform. The data associated with the id is
then used when the uniform is passed to a shader.

------------------------------------------------------------------------

\|void\| **clear_ids**() :ref:\`🔗\<class_RDUniform_method_clear_ids\>\`

Unbinds all ids currently bound to the uniform.

------------------------------------------------------------------------

:ref:\`Array\<class_Array\>\`\[:ref:\`RID\<class_RID\>\`\] **get_ids**()
\|const\| :ref:\`🔗\<class_RDUniform_method_get_ids\>\`

Returns an array of all ids currently bound to the uniform.
:::
::::::::
:::::::::
