::::: document
  ------------- ------
  github_url:   hide
  ------------- ------

:::: {#openxrvisibilitymask .section}
[]{#class-openxrvisibilitymask}

# OpenXRVisibilityMask

**Inherits:** :ref:\`VisualInstance3D\<class_VisualInstance3D\>\` **\<**
:ref:\`Node3D\<class_Node3D\>\` **\<** :ref:\`Node\<class_Node\>\`
**\<** :ref:\`Object\<class_Object\>\`

Draws a stereo correct visibility mask.

::: {#description .classref-introduction-group .section}
## Description

The visibility mask allows us to black out the part of the render result
that is invisible due to lens distortion.

As this is rendered first, it prevents fragments with expensive lighting
calculations to be processed as they are discarded through z-checking.
:::
::::
:::::
