::::: document
  ------------- ------
  github_url:   hide
  ------------- ------

:::: {#lightmapperrd .section}
[]{#class-lightmapperrd}

# LightmapperRD

**Inherits:** :ref:\`Lightmapper\<class_Lightmapper\>\` **\<**
:ref:\`RefCounted\<class_RefCounted\>\` **\<**
:ref:\`Object\<class_Object\>\`

The built-in GPU-based lightmapper for use with
:ref:\`LightmapGI\<class_LightmapGI\>\`.

::: {#description .classref-introduction-group .section}
## Description

LightmapperRD (\"RD\" stands for
:ref:\`RenderingDevice\<class_RenderingDevice\>\`) is the built-in
GPU-based lightmapper for use with
:ref:\`LightmapGI\<class_LightmapGI\>\`. On most dedicated GPUs, it can
bake lightmaps much faster than most CPU-based lightmappers.
LightmapperRD uses compute shaders to bake lightmaps, so it does not
require CUDA or OpenCL libraries to be installed to be usable.

**Note:** This lightmapper requires the GPU to support the
:ref:\`RenderingDevice\<class_RenderingDevice\>\` backend (Forward+ and
Mobile renderers). When using the Compatibility renderer, baking will
use a temporary :ref:\`RenderingDevice\<class_RenderingDevice\>\`.
Support for :ref:\`RenderingDevice\<class_RenderingDevice\>\` is not
required to *render* lightmaps that were already baked beforehand.
:::
::::
:::::
