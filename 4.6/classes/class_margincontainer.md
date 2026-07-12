:::::::: document
  ------------- ------
  github_url:   hide
  ------------- ------

::::::: {#margincontainer .section}
[]{#class-margincontainer}

# MarginContainer

**Inherits:** :ref:\`Container\<class_Container\>\` **\<**
:ref:\`Control\<class_Control\>\` **\<**
:ref:\`CanvasItem\<class_CanvasItem\>\` **\<**
:ref:\`Node\<class_Node\>\` **\<** :ref:\`Object\<class_Object\>\`

**Inherited By:** :ref:\`EditorDock\<class_EditorDock\>\`

A container that keeps a margin around its child controls.

::: {#description .classref-introduction-group .section}
## Description

**MarginContainer** adds an adjustable margin on each side of its child
controls. The margins are added around all children, not around each
individual one. To control the **MarginContainer**\'s margins, use the
`margin_*`{.docutils .literal} theme properties listed below.

**Note:** The margin sizes are theme overrides, not normal properties.
This is an example of how to change them in code:
:::

::: {#tutorials .classref-introduction-group .section}
## Tutorials

- :doc:\`Using Containers \<../tutorials/ui/gui_containers\>\`
:::

::: {#theme-properties .classref-reftable-group .section}
## Theme Properties

  --------------------------- ------------------------------------------------------------------------------ -------------------------
  :ref:\`int\<class_int\>\`   :ref:\`margin_bottom\<class_MarginContainer_theme_constant_margin_bottom\>\`   `0`{.docutils .literal}
  :ref:\`int\<class_int\>\`   :ref:\`margin_left\<class_MarginContainer_theme_constant_margin_left\>\`       `0`{.docutils .literal}
  :ref:\`int\<class_int\>\`   :ref:\`margin_right\<class_MarginContainer_theme_constant_margin_right\>\`     `0`{.docutils .literal}
  :ref:\`int\<class_int\>\`   :ref:\`margin_top\<class_MarginContainer_theme_constant_margin_top\>\`         `0`{.docutils .literal}
  --------------------------- ------------------------------------------------------------------------------ -------------------------
:::

------------------------------------------------------------------------

::: {#theme-property-descriptions .classref-descriptions-group .section}
## Theme Property Descriptions

:ref:\`int\<class_int\>\` **margin_bottom** = `0`{.docutils .literal}
:ref:\`🔗\<class_MarginContainer_theme_constant_margin_bottom\>\`

Offsets towards the inside direct children of the container by this
amount of pixels from the bottom.

------------------------------------------------------------------------

:ref:\`int\<class_int\>\` **margin_left** = `0`{.docutils .literal}
:ref:\`🔗\<class_MarginContainer_theme_constant_margin_left\>\`

Offsets towards the inside direct children of the container by this
amount of pixels from the left.

------------------------------------------------------------------------

:ref:\`int\<class_int\>\` **margin_right** = `0`{.docutils .literal}
:ref:\`🔗\<class_MarginContainer_theme_constant_margin_right\>\`

Offsets towards the inside direct children of the container by this
amount of pixels from the right.

------------------------------------------------------------------------

:ref:\`int\<class_int\>\` **margin_top** = `0`{.docutils .literal}
:ref:\`🔗\<class_MarginContainer_theme_constant_margin_top\>\`

Offsets towards the inside direct children of the container by this
amount of pixels from the top.
:::
:::::::
::::::::
