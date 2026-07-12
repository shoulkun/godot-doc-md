:::::::: document
  ------------- ------
  github_url:   hide
  ------------- ------

::::::: {#compositor .section}
[]{#class-compositor}

# Compositor

**Experimental:** More customization of the rendering pipeline will be
added in the future.

**Inherits:** :ref:\`Resource\<class_Resource\>\` **\<**
:ref:\`RefCounted\<class_RefCounted\>\` **\<**
:ref:\`Object\<class_Object\>\`

Stores attributes used to customize how a Viewport is rendered.

::: {#description .classref-introduction-group .section}
## Description

The compositor resource stores attributes used to customize how a
:ref:\`Viewport\<class_Viewport\>\` is rendered.
:::

::: {#tutorials .classref-introduction-group .section}
## Tutorials

- :doc:\`The Compositor \<../tutorials/rendering/compositor\>\`
:::

::: {#properties .classref-reftable-group .section}
## Properties

  -------------------------------------------------------------------------------------- ----------------------------------------------------------------------------- --------------------------
  :ref:\`Array\<class_Array\>\`\[:ref:\`CompositorEffect\<class_CompositorEffect\>\`\]   :ref:\`compositor_effects\<class_Compositor_property_compositor_effects\>\`   `[]`{.docutils .literal}
  -------------------------------------------------------------------------------------- ----------------------------------------------------------------------------- --------------------------
:::

------------------------------------------------------------------------

::: {#property-descriptions .classref-descriptions-group .section}
## Property Descriptions

:ref:\`Array\<class_Array\>\`\[:ref:\`CompositorEffect\<class_CompositorEffect\>\`\]
**compositor_effects** = `[]`{.docutils .literal}
:ref:\`🔗\<class_Compositor_property_compositor_effects\>\`

- \|void\| **set_compositor_effects**(value:
  :ref:\`Array\<class_Array\>\`\[:ref:\`CompositorEffect\<class_CompositorEffect\>\`\])
- :ref:\`Array\<class_Array\>\`\[:ref:\`CompositorEffect\<class_CompositorEffect\>\`\]
  **get_compositor_effects**()

The custom :ref:\`CompositorEffect\<class_CompositorEffect\>\`s that are
applied during rendering of viewports using this compositor.
:::
:::::::
::::::::
