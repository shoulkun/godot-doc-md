::::::: document
  ------------- ------
  github_url:   hide
  ------------- ------

:::::: {#renderscenebuffers .section}
[]{#class-renderscenebuffers}

# RenderSceneBuffers

**Inherits:** :ref:\`RefCounted\<class_RefCounted\>\` **\<**
:ref:\`Object\<class_Object\>\`

**Inherited By:**
:ref:\`RenderSceneBuffersExtension\<class_RenderSceneBuffersExtension\>\`,
:ref:\`RenderSceneBuffersRD\<class_RenderSceneBuffersRD\>\`

Abstract scene buffers object, created for each viewport for which 3D
rendering is done.

::: {#description .classref-introduction-group .section}
## Description

Abstract scene buffers object, created for each viewport for which 3D
rendering is done. It manages any additional buffers used during
rendering and will discard buffers when the viewport is resized. See
also :ref:\`RenderSceneBuffersRD\<class_RenderSceneBuffersRD\>\`.

**Note:** This is an internal rendering server object. Do not
instantiate this class from a script.
:::

::: {#methods .classref-reftable-group .section}
## Methods

  ---------- ------------------------------------------------------------------------------------------------------------------------------------------------------------
  \|void\|   :ref:\`configure\<class_RenderSceneBuffers_method_configure\>\`(config: :ref:\`RenderSceneBuffersConfiguration\<class_RenderSceneBuffersConfiguration\>\`)
  ---------- ------------------------------------------------------------------------------------------------------------------------------------------------------------
:::

------------------------------------------------------------------------

::: {#method-descriptions .classref-descriptions-group .section}
## Method Descriptions

\|void\| **configure**(config:
:ref:\`RenderSceneBuffersConfiguration\<class_RenderSceneBuffersConfiguration\>\`)
:ref:\`🔗\<class_RenderSceneBuffers_method_configure\>\`

This method is called by the rendering server when the associated
viewport\'s configuration is changed. It will discard the old buffers
and recreate the internal buffers used.
:::
::::::
:::::::
