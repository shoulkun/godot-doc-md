::::::: document
  ------------- ------
  github_url:   hide
  ------------- ------

:::::: {#path2d .section}
[]{#class-path2d}

# Path2D

**Inherits:** :ref:\`Node2D\<class_Node2D\>\` **\<**
:ref:\`CanvasItem\<class_CanvasItem\>\` **\<**
:ref:\`Node\<class_Node\>\` **\<** :ref:\`Object\<class_Object\>\`

Contains a :ref:\`Curve2D\<class_Curve2D\>\` path for
:ref:\`PathFollow2D\<class_PathFollow2D\>\` nodes to follow.

::: {#description .classref-introduction-group .section}
## Description

Can have :ref:\`PathFollow2D\<class_PathFollow2D\>\` child nodes moving
along the :ref:\`Curve2D\<class_Curve2D\>\`. See
:ref:\`PathFollow2D\<class_PathFollow2D\>\` for more information on
usage.

**Note:** The path is considered as relative to the moved nodes
(children of :ref:\`PathFollow2D\<class_PathFollow2D\>\`). As such, the
curve should usually start with a zero vector (`(0, 0)`{.docutils
.literal}).
:::

::: {#properties .classref-reftable-group .section}
## Properties

  ----------------------------------- -----------------------------------------------
  :ref:\`Curve2D\<class_Curve2D\>\`   :ref:\`curve\<class_Path2D_property_curve\>\`
  ----------------------------------- -----------------------------------------------
:::

------------------------------------------------------------------------

::: {#property-descriptions .classref-descriptions-group .section}
## Property Descriptions

:ref:\`Curve2D\<class_Curve2D\>\` **curve**
:ref:\`🔗\<class_Path2D_property_curve\>\`

- \|void\| **set_curve**(value: :ref:\`Curve2D\<class_Curve2D\>\`)
- :ref:\`Curve2D\<class_Curve2D\>\` **get_curve**()

A :ref:\`Curve2D\<class_Curve2D\>\` describing the path.
:::
::::::
:::::::
