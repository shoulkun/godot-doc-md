:::::::: document
  ------------- ------
  github_url:   hide
  ------------- ------

::::::: {#shaderinclude .section}
[]{#class-shaderinclude}

# ShaderInclude

**Inherits:** :ref:\`Resource\<class_Resource\>\` **\<**
:ref:\`RefCounted\<class_RefCounted\>\` **\<**
:ref:\`Object\<class_Object\>\`

A snippet of shader code to be included in a
:ref:\`Shader\<class_Shader\>\` with `#include`{.docutils .literal}.

::: {#description .classref-introduction-group .section}
## Description

A shader include file, saved with the `.gdshaderinc`{.docutils .literal}
extension. This class allows you to define a custom shader snippet that
can be included in a :ref:\`Shader\<class_Shader\>\` by using the
preprocessor directive `#include`{.docutils .literal}, followed by the
file path (e.g. `#include `{.docutils
.literal}[`"res://shader_lib.gdshaderinc"`{.docutils .literal}](.pre)).
The snippet doesn\'t have to be a valid shader on its own.
:::

::: {#tutorials .classref-introduction-group .section}
## Tutorials

- :doc:\`Shader preprocessor
  \<../tutorials/shaders/shader_reference/shader_preprocessor\>\`
:::

::: {#properties .classref-reftable-group .section}
## Properties

  --------------------------------- ---------------------------------------------------- --------------------------
  :ref:\`String\<class_String\>\`   :ref:\`code\<class_ShaderInclude_property_code\>\`   `""`{.docutils .literal}
  --------------------------------- ---------------------------------------------------- --------------------------
:::

------------------------------------------------------------------------

::: {#property-descriptions .classref-descriptions-group .section}
## Property Descriptions

:ref:\`String\<class_String\>\` **code** = `""`{.docutils .literal}
:ref:\`🔗\<class_ShaderInclude_property_code\>\`

- \|void\| **set_code**(value: :ref:\`String\<class_String\>\`)
- :ref:\`String\<class_String\>\` **get_code**()

Returns the code of the shader include file. The returned text is what
the user has written, not the full generated code used internally.
:::
:::::::
::::::::
