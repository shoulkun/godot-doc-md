::::::: document
  ------------- ------
  github_url:   hide
  ------------- ------

:::::: {#uniformsetcacherd .section}
[]{#class-uniformsetcacherd}

# UniformSetCacheRD

**Inherits:** :ref:\`Object\<class_Object\>\`

Uniform set cache manager for Rendering Device based renderers.

::: {#description .classref-introduction-group .section}
## Description

Uniform set cache manager for
:ref:\`RenderingDevice\<class_RenderingDevice\>\`-based renderers.
Provides a way to create a uniform set and reuse it in subsequent calls
for as long as the uniform set exists. Uniform set will automatically be
cleaned up when dependent objects are freed.
:::

::: {#methods .classref-reftable-group .section}
## Methods

  --------------------------- --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------
  :ref:\`RID\<class_RID\>\`   :ref:\`get_cache\<class_UniformSetCacheRD_method_get_cache\>\`(shader: :ref:\`RID\<class_RID\>\`, set: :ref:\`int\<class_int\>\`, uniforms: :ref:\`Array\<class_Array\>\`\[:ref:\`RDUniform\<class_RDUniform\>\`\]) \|static\|
  --------------------------- --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------
:::

------------------------------------------------------------------------

::: {#method-descriptions .classref-descriptions-group .section}
## Method Descriptions

:ref:\`RID\<class_RID\>\` **get_cache**(shader:
:ref:\`RID\<class_RID\>\`, set: :ref:\`int\<class_int\>\`, uniforms:
:ref:\`Array\<class_Array\>\`\[:ref:\`RDUniform\<class_RDUniform\>\`\])
\|static\| :ref:\`🔗\<class_UniformSetCacheRD_method_get_cache\>\`

Creates/returns a cached uniform set based on the provided uniforms for
a given shader.
:::
::::::
:::::::
