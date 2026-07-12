::::::: document
  ------------- ------
  github_url:   hide
  ------------- ------

:::::: {#framebuffercacherd .section}
[]{#class-framebuffercacherd}

# FramebufferCacheRD

**Inherits:** :ref:\`Object\<class_Object\>\`

Framebuffer cache manager for Rendering Device based renderers.

::: {#description .classref-introduction-group .section}
## Description

Framebuffer cache manager for
:ref:\`RenderingDevice\<class_RenderingDevice\>\`-based renderers.
Provides a way to create a framebuffer and reuse it in subsequent calls
for as long as the used textures exists. Framebuffers will automatically
be cleaned up when dependent objects are freed.
:::

::: {#methods .classref-reftable-group .section}
## Methods

  --------------------------- --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------
  :ref:\`RID\<class_RID\>\`   :ref:\`get_cache_multipass\<class_FramebufferCacheRD_method_get_cache_multipass\>\`(textures: :ref:\`Array\<class_Array\>\`\[:ref:\`RID\<class_RID\>\`\], passes: :ref:\`Array\<class_Array\>\`\[:ref:\`RDFramebufferPass\<class_RDFramebufferPass\>\`\], views: :ref:\`int\<class_int\>\`) \|static\|
  --------------------------- --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------
:::

------------------------------------------------------------------------

::: {#method-descriptions .classref-descriptions-group .section}
## Method Descriptions

:ref:\`RID\<class_RID\>\` **get_cache_multipass**(textures:
:ref:\`Array\<class_Array\>\`\[:ref:\`RID\<class_RID\>\`\], passes:
:ref:\`Array\<class_Array\>\`\[:ref:\`RDFramebufferPass\<class_RDFramebufferPass\>\`\],
views: :ref:\`int\<class_int\>\`) \|static\|
:ref:\`🔗\<class_FramebufferCacheRD_method_get_cache_multipass\>\`

Creates, or obtains a cached, framebuffer. `textures`{.docutils
.literal} lists textures accessed. `passes`{.docutils .literal} defines
the subpasses and texture allocation, if left empty a single pass is
created and textures are allocated depending on their usage flags.
`views`{.docutils .literal} defines the number of views used when
rendering.
:::
::::::
:::::::
