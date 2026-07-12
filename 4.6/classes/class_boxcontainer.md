::::::::::::: document
  ------------- ------
  github_url:   hide
  ------------- ------

:::::::::::: {#boxcontainer .section}
[]{#class-boxcontainer}

# BoxContainer

**Inherits:** :ref:\`Container\<class_Container\>\` **\<**
:ref:\`Control\<class_Control\>\` **\<**
:ref:\`CanvasItem\<class_CanvasItem\>\` **\<**
:ref:\`Node\<class_Node\>\` **\<** :ref:\`Object\<class_Object\>\`

**Inherited By:** :ref:\`HBoxContainer\<class_HBoxContainer\>\`,
:ref:\`VBoxContainer\<class_VBoxContainer\>\`

A container that arranges its child controls horizontally or vertically.

::: {#description .classref-introduction-group .section}
## Description

A container that arranges its child controls horizontally or vertically,
rearranging them automatically when their minimum size changes.
:::

::: {#tutorials .classref-introduction-group .section}
## Tutorials

- :doc:\`Using Containers \<../tutorials/ui/gui_containers\>\`
:::

::: {#properties .classref-reftable-group .section}
## Properties

  ----------------------------------------------------------- ------------------------------------------------------------- -----------------------------
  :ref:\`AlignmentMode\<enum_BoxContainer_AlignmentMode\>\`   :ref:\`alignment\<class_BoxContainer_property_alignment\>\`   `0`{.docutils .literal}
  :ref:\`bool\<class_bool\>\`                                 :ref:\`vertical\<class_BoxContainer_property_vertical\>\`     `false`{.docutils .literal}
  ----------------------------------------------------------- ------------------------------------------------------------- -----------------------------
:::

::: {#methods .classref-reftable-group .section}
## Methods

  ----------------------------------- -------------------------------------------------------------------------------------------------
  :ref:\`Control\<class_Control\>\`   :ref:\`add_spacer\<class_BoxContainer_method_add_spacer\>\`(begin: :ref:\`bool\<class_bool\>\`)
  ----------------------------------- -------------------------------------------------------------------------------------------------
:::

::: {#theme-properties .classref-reftable-group .section}
## Theme Properties

  --------------------------- --------------------------------------------------------------------- -------------------------
  :ref:\`int\<class_int\>\`   :ref:\`separation\<class_BoxContainer_theme_constant_separation\>\`   `4`{.docutils .literal}
  --------------------------- --------------------------------------------------------------------- -------------------------
:::

------------------------------------------------------------------------

::: {#enumerations .classref-descriptions-group .section}
## Enumerations

enum **AlignmentMode**: :ref:\`🔗\<enum_BoxContainer_AlignmentMode\>\`

:ref:\`AlignmentMode\<enum_BoxContainer_AlignmentMode\>\`
**ALIGNMENT_BEGIN** = `0`{.docutils .literal}

The child controls will be arranged at the beginning of the container,
i.e. top if orientation is vertical, left if orientation is horizontal
(right for RTL layout).

:ref:\`AlignmentMode\<enum_BoxContainer_AlignmentMode\>\`
**ALIGNMENT_CENTER** = `1`{.docutils .literal}

The child controls will be centered in the container.

:ref:\`AlignmentMode\<enum_BoxContainer_AlignmentMode\>\`
**ALIGNMENT_END** = `2`{.docutils .literal}

The child controls will be arranged at the end of the container, i.e.
bottom if orientation is vertical, right if orientation is horizontal
(left for RTL layout).
:::

------------------------------------------------------------------------

::: {#property-descriptions .classref-descriptions-group .section}
## Property Descriptions

:ref:\`AlignmentMode\<enum_BoxContainer_AlignmentMode\>\` **alignment**
= `0`{.docutils .literal}
:ref:\`🔗\<class_BoxContainer_property_alignment\>\`

- \|void\| **set_alignment**(value:
  :ref:\`AlignmentMode\<enum_BoxContainer_AlignmentMode\>\`)
- :ref:\`AlignmentMode\<enum_BoxContainer_AlignmentMode\>\`
  **get_alignment**()

The alignment of the container\'s children (must be one of
:ref:\`ALIGNMENT_BEGIN\<class_BoxContainer_constant_ALIGNMENT_BEGIN\>\`,
:ref:\`ALIGNMENT_CENTER\<class_BoxContainer_constant_ALIGNMENT_CENTER\>\`,
or :ref:\`ALIGNMENT_END\<class_BoxContainer_constant_ALIGNMENT_END\>\`).

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **vertical** = `false`{.docutils .literal}
:ref:\`🔗\<class_BoxContainer_property_vertical\>\`

- \|void\| **set_vertical**(value: :ref:\`bool\<class_bool\>\`)
- :ref:\`bool\<class_bool\>\` **is_vertical**()

If `true`{.docutils .literal}, the **BoxContainer** will arrange its
children vertically, rather than horizontally.

Can\'t be changed when using
:ref:\`HBoxContainer\<class_HBoxContainer\>\` and
:ref:\`VBoxContainer\<class_VBoxContainer\>\`.
:::

------------------------------------------------------------------------

::: {#method-descriptions .classref-descriptions-group .section}
## Method Descriptions

:ref:\`Control\<class_Control\>\` **add_spacer**(begin:
:ref:\`bool\<class_bool\>\`)
:ref:\`🔗\<class_BoxContainer_method_add_spacer\>\`

Adds a :ref:\`Control\<class_Control\>\` node to the box as a spacer. If
`begin`{.docutils .literal} is `true`{.docutils .literal}, it will
insert the :ref:\`Control\<class_Control\>\` node in front of all other
children.
:::

------------------------------------------------------------------------

::: {#theme-property-descriptions .classref-descriptions-group .section}
## Theme Property Descriptions

:ref:\`int\<class_int\>\` **separation** = `4`{.docutils .literal}
:ref:\`🔗\<class_BoxContainer_theme_constant_separation\>\`

The space between the **BoxContainer**\'s elements, in pixels.
:::
::::::::::::
:::::::::::::
