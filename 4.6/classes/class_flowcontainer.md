::::::::::::: document
  ------------- ------
  github_url:   hide
  ------------- ------

:::::::::::: {#flowcontainer .section}
[]{#class-flowcontainer}

# FlowContainer

**Inherits:** :ref:\`Container\<class_Container\>\` **\<**
:ref:\`Control\<class_Control\>\` **\<**
:ref:\`CanvasItem\<class_CanvasItem\>\` **\<**
:ref:\`Node\<class_Node\>\` **\<** :ref:\`Object\<class_Object\>\`

**Inherited By:** :ref:\`HFlowContainer\<class_HFlowContainer\>\`,
:ref:\`VFlowContainer\<class_VFlowContainer\>\`

A container that arranges its child controls horizontally or vertically
and wraps them around at the borders.

::: {#description .classref-introduction-group .section}
## Description

A container that arranges its child controls horizontally or vertically
and wraps them around at the borders. This is similar to how text in a
book wraps around when no more words can fit on a line.
:::

::: {#tutorials .classref-introduction-group .section}
## Tutorials

- :doc:\`Using Containers \<../tutorials/ui/gui_containers\>\`
:::

::: {#properties .classref-reftable-group .section}
## Properties

  ---------------------------------------------------------------------------- ---------------------------------------------------------------------------------- -----------------------------
  :ref:\`AlignmentMode\<enum_FlowContainer_AlignmentMode\>\`                   :ref:\`alignment\<class_FlowContainer_property_alignment\>\`                       `0`{.docutils .literal}
  :ref:\`LastWrapAlignmentMode\<enum_FlowContainer_LastWrapAlignmentMode\>\`   :ref:\`last_wrap_alignment\<class_FlowContainer_property_last_wrap_alignment\>\`   `0`{.docutils .literal}
  :ref:\`bool\<class_bool\>\`                                                  :ref:\`reverse_fill\<class_FlowContainer_property_reverse_fill\>\`                 `false`{.docutils .literal}
  :ref:\`bool\<class_bool\>\`                                                  :ref:\`vertical\<class_FlowContainer_property_vertical\>\`                         `false`{.docutils .literal}
  ---------------------------------------------------------------------------- ---------------------------------------------------------------------------------- -----------------------------
:::

::: {#methods .classref-reftable-group .section}
## Methods

  --------------------------- ----------------------------------------------------------------------------------
  :ref:\`int\<class_int\>\`   :ref:\`get_line_count\<class_FlowContainer_method_get_line_count\>\`() \|const\|
  --------------------------- ----------------------------------------------------------------------------------
:::

::: {#theme-properties .classref-reftable-group .section}
## Theme Properties

  --------------------------- -------------------------------------------------------------------------- -------------------------
  :ref:\`int\<class_int\>\`   :ref:\`h_separation\<class_FlowContainer_theme_constant_h_separation\>\`   `4`{.docutils .literal}
  :ref:\`int\<class_int\>\`   :ref:\`v_separation\<class_FlowContainer_theme_constant_v_separation\>\`   `4`{.docutils .literal}
  --------------------------- -------------------------------------------------------------------------- -------------------------
:::

------------------------------------------------------------------------

::: {#enumerations .classref-descriptions-group .section}
## Enumerations

enum **AlignmentMode**: :ref:\`🔗\<enum_FlowContainer_AlignmentMode\>\`

:ref:\`AlignmentMode\<enum_FlowContainer_AlignmentMode\>\`
**ALIGNMENT_BEGIN** = `0`{.docutils .literal}

The child controls will be arranged at the beginning of the container,
i.e. top if orientation is vertical, left if orientation is horizontal
(right for RTL layout).

:ref:\`AlignmentMode\<enum_FlowContainer_AlignmentMode\>\`
**ALIGNMENT_CENTER** = `1`{.docutils .literal}

The child controls will be centered in the container.

:ref:\`AlignmentMode\<enum_FlowContainer_AlignmentMode\>\`
**ALIGNMENT_END** = `2`{.docutils .literal}

The child controls will be arranged at the end of the container, i.e.
bottom if orientation is vertical, right if orientation is horizontal
(left for RTL layout).

------------------------------------------------------------------------

enum **LastWrapAlignmentMode**:
:ref:\`🔗\<enum_FlowContainer_LastWrapAlignmentMode\>\`

:ref:\`LastWrapAlignmentMode\<enum_FlowContainer_LastWrapAlignmentMode\>\`
**LAST_WRAP_ALIGNMENT_INHERIT** = `0`{.docutils .literal}

The last partially filled row or column will wrap aligned to the
previous row or column in accordance with
:ref:\`alignment\<class_FlowContainer_property_alignment\>\`.

:ref:\`LastWrapAlignmentMode\<enum_FlowContainer_LastWrapAlignmentMode\>\`
**LAST_WRAP_ALIGNMENT_BEGIN** = `1`{.docutils .literal}

The last partially filled row or column will wrap aligned to the
beginning of the previous row or column.

:ref:\`LastWrapAlignmentMode\<enum_FlowContainer_LastWrapAlignmentMode\>\`
**LAST_WRAP_ALIGNMENT_CENTER** = `2`{.docutils .literal}

The last partially filled row or column will wrap aligned to the center
of the previous row or column.

:ref:\`LastWrapAlignmentMode\<enum_FlowContainer_LastWrapAlignmentMode\>\`
**LAST_WRAP_ALIGNMENT_END** = `3`{.docutils .literal}

The last partially filled row or column will wrap aligned to the end of
the previous row or column.
:::

------------------------------------------------------------------------

::: {#property-descriptions .classref-descriptions-group .section}
## Property Descriptions

:ref:\`AlignmentMode\<enum_FlowContainer_AlignmentMode\>\` **alignment**
= `0`{.docutils .literal}
:ref:\`🔗\<class_FlowContainer_property_alignment\>\`

- \|void\| **set_alignment**(value:
  :ref:\`AlignmentMode\<enum_FlowContainer_AlignmentMode\>\`)
- :ref:\`AlignmentMode\<enum_FlowContainer_AlignmentMode\>\`
  **get_alignment**()

The alignment of the container\'s children (must be one of
:ref:\`ALIGNMENT_BEGIN\<class_FlowContainer_constant_ALIGNMENT_BEGIN\>\`,
:ref:\`ALIGNMENT_CENTER\<class_FlowContainer_constant_ALIGNMENT_CENTER\>\`,
or
:ref:\`ALIGNMENT_END\<class_FlowContainer_constant_ALIGNMENT_END\>\`).

------------------------------------------------------------------------

:ref:\`LastWrapAlignmentMode\<enum_FlowContainer_LastWrapAlignmentMode\>\`
**last_wrap_alignment** = `0`{.docutils .literal}
:ref:\`🔗\<class_FlowContainer_property_last_wrap_alignment\>\`

- \|void\| **set_last_wrap_alignment**(value:
  :ref:\`LastWrapAlignmentMode\<enum_FlowContainer_LastWrapAlignmentMode\>\`)
- :ref:\`LastWrapAlignmentMode\<enum_FlowContainer_LastWrapAlignmentMode\>\`
  **get_last_wrap_alignment**()

The wrap behavior of the last, partially filled row or column (must be
one of
:ref:\`LAST_WRAP_ALIGNMENT_INHERIT\<class_FlowContainer_constant_LAST_WRAP_ALIGNMENT_INHERIT\>\`,
:ref:\`LAST_WRAP_ALIGNMENT_BEGIN\<class_FlowContainer_constant_LAST_WRAP_ALIGNMENT_BEGIN\>\`,
:ref:\`LAST_WRAP_ALIGNMENT_CENTER\<class_FlowContainer_constant_LAST_WRAP_ALIGNMENT_CENTER\>\`,
or
:ref:\`LAST_WRAP_ALIGNMENT_END\<class_FlowContainer_constant_LAST_WRAP_ALIGNMENT_END\>\`).

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **reverse_fill** = `false`{.docutils
.literal} :ref:\`🔗\<class_FlowContainer_property_reverse_fill\>\`

- \|void\| **set_reverse_fill**(value: :ref:\`bool\<class_bool\>\`)
- :ref:\`bool\<class_bool\>\` **is_reverse_fill**()

If `true`{.docutils .literal}, reverses fill direction. Horizontal
**FlowContainer**s will fill rows bottom to top, vertical
**FlowContainer**s will fill columns right to left.

When using a vertical **FlowContainer** with a right to left
:ref:\`Control.layout_direction\<class_Control_property_layout_direction\>\`,
columns will fill left to right instead.

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **vertical** = `false`{.docutils .literal}
:ref:\`🔗\<class_FlowContainer_property_vertical\>\`

- \|void\| **set_vertical**(value: :ref:\`bool\<class_bool\>\`)
- :ref:\`bool\<class_bool\>\` **is_vertical**()

If `true`{.docutils .literal}, the **FlowContainer** will arrange its
children vertically, rather than horizontally.

Can\'t be changed when using
:ref:\`HFlowContainer\<class_HFlowContainer\>\` and
:ref:\`VFlowContainer\<class_VFlowContainer\>\`.
:::

------------------------------------------------------------------------

::: {#method-descriptions .classref-descriptions-group .section}
## Method Descriptions

:ref:\`int\<class_int\>\` **get_line_count**() \|const\|
:ref:\`🔗\<class_FlowContainer_method_get_line_count\>\`

Returns the current line count.
:::

------------------------------------------------------------------------

::: {#theme-property-descriptions .classref-descriptions-group .section}
## Theme Property Descriptions

:ref:\`int\<class_int\>\` **h_separation** = `4`{.docutils .literal}
:ref:\`🔗\<class_FlowContainer_theme_constant_h_separation\>\`

The horizontal separation of child nodes.

------------------------------------------------------------------------

:ref:\`int\<class_int\>\` **v_separation** = `4`{.docutils .literal}
:ref:\`🔗\<class_FlowContainer_theme_constant_v_separation\>\`

The vertical separation of child nodes.
:::
::::::::::::
:::::::::::::
