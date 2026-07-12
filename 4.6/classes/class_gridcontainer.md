:::::::::: document
  ------------- ------
  github_url:   hide
  ------------- ------

::::::::: {#gridcontainer .section}
[]{#class-gridcontainer}

# GridContainer

**Inherits:** :ref:\`Container\<class_Container\>\` **\<**
:ref:\`Control\<class_Control\>\` **\<**
:ref:\`CanvasItem\<class_CanvasItem\>\` **\<**
:ref:\`Node\<class_Node\>\` **\<** :ref:\`Object\<class_Object\>\`

A container that arranges its child controls in a grid layout.

::: {#description .classref-introduction-group .section}
## Description

**GridContainer** arranges its child controls in a grid layout. The
number of columns is specified by the
:ref:\`columns\<class_GridContainer_property_columns\>\` property,
whereas the number of rows depends on how many are needed for the child
controls. The number of rows and columns is preserved for every size of
the container.

**Note:** **GridContainer** only works with child nodes inheriting from
:ref:\`Control\<class_Control\>\`. It won\'t rearrange child nodes
inheriting from :ref:\`Node2D\<class_Node2D\>\`.
:::

::: {#tutorials .classref-introduction-group .section}
## Tutorials

- :doc:\`Using Containers \<../tutorials/ui/gui_containers\>\`
- [Operating System Testing
  Demo](https://godotengine.org/asset-library/asset/2789){.reference
  .external}
:::

::: {#properties .classref-reftable-group .section}
## Properties

  --------------------------- ---------------------------------------------------------- -------------------------
  :ref:\`int\<class_int\>\`   :ref:\`columns\<class_GridContainer_property_columns\>\`   `1`{.docutils .literal}
  --------------------------- ---------------------------------------------------------- -------------------------
:::

::: {#theme-properties .classref-reftable-group .section}
## Theme Properties

  --------------------------- -------------------------------------------------------------------------- -------------------------
  :ref:\`int\<class_int\>\`   :ref:\`h_separation\<class_GridContainer_theme_constant_h_separation\>\`   `4`{.docutils .literal}
  :ref:\`int\<class_int\>\`   :ref:\`v_separation\<class_GridContainer_theme_constant_v_separation\>\`   `4`{.docutils .literal}
  --------------------------- -------------------------------------------------------------------------- -------------------------
:::

------------------------------------------------------------------------

::: {#property-descriptions .classref-descriptions-group .section}
## Property Descriptions

:ref:\`int\<class_int\>\` **columns** = `1`{.docutils .literal}
:ref:\`🔗\<class_GridContainer_property_columns\>\`

- \|void\| **set_columns**(value: :ref:\`int\<class_int\>\`)
- :ref:\`int\<class_int\>\` **get_columns**()

The number of columns in the **GridContainer**. If modified,
**GridContainer** reorders its Control-derived children to accommodate
the new layout.
:::

------------------------------------------------------------------------

::: {#theme-property-descriptions .classref-descriptions-group .section}
## Theme Property Descriptions

:ref:\`int\<class_int\>\` **h_separation** = `4`{.docutils .literal}
:ref:\`🔗\<class_GridContainer_theme_constant_h_separation\>\`

The horizontal separation of child nodes.

------------------------------------------------------------------------

:ref:\`int\<class_int\>\` **v_separation** = `4`{.docutils .literal}
:ref:\`🔗\<class_GridContainer_theme_constant_v_separation\>\`

The vertical separation of child nodes.
:::
:::::::::
::::::::::
