::::::::: document
  ------------- ------
  github_url:   hide
  ------------- ------

:::::::: {#aspectratiocontainer .section}
[]{#class-aspectratiocontainer}

# AspectRatioContainer

**Inherits:** :ref:\`Container\<class_Container\>\` **\<**
:ref:\`Control\<class_Control\>\` **\<**
:ref:\`CanvasItem\<class_CanvasItem\>\` **\<**
:ref:\`Node\<class_Node\>\` **\<** :ref:\`Object\<class_Object\>\`

A container that preserves the proportions of its child controls.

::: {#description .classref-introduction-group .section}
## Description

A container type that arranges its child controls in a way that
preserves their proportions automatically when the container is resized.
Useful when a container has a dynamic size and the child nodes must
adjust their sizes accordingly without losing their aspect ratios.
:::

::: {#tutorials .classref-introduction-group .section}
## Tutorials

- :doc:\`Using Containers \<../tutorials/ui/gui_containers\>\`
:::

::: {#properties .classref-reftable-group .section}
## Properties

  ------------------------------------------------------------------- ------------------------------------------------------------------------------------------- ---------------------------
  :ref:\`AlignmentMode\<enum_AspectRatioContainer_AlignmentMode\>\`   :ref:\`alignment_horizontal\<class_AspectRatioContainer_property_alignment_horizontal\>\`   `1`{.docutils .literal}
  :ref:\`AlignmentMode\<enum_AspectRatioContainer_AlignmentMode\>\`   :ref:\`alignment_vertical\<class_AspectRatioContainer_property_alignment_vertical\>\`       `1`{.docutils .literal}
  :ref:\`float\<class_float\>\`                                       :ref:\`ratio\<class_AspectRatioContainer_property_ratio\>\`                                 `1.0`{.docutils .literal}
  :ref:\`StretchMode\<enum_AspectRatioContainer_StretchMode\>\`       :ref:\`stretch_mode\<class_AspectRatioContainer_property_stretch_mode\>\`                   `2`{.docutils .literal}
  ------------------------------------------------------------------- ------------------------------------------------------------------------------------------- ---------------------------
:::

------------------------------------------------------------------------

::: {#enumerations .classref-descriptions-group .section}
## Enumerations

enum **StretchMode**:
:ref:\`🔗\<enum_AspectRatioContainer_StretchMode\>\`

:ref:\`StretchMode\<enum_AspectRatioContainer_StretchMode\>\`
**STRETCH_WIDTH_CONTROLS_HEIGHT** = `0`{.docutils .literal}

The height of child controls is automatically adjusted based on the
width of the container.

:ref:\`StretchMode\<enum_AspectRatioContainer_StretchMode\>\`
**STRETCH_HEIGHT_CONTROLS_WIDTH** = `1`{.docutils .literal}

The width of child controls is automatically adjusted based on the
height of the container.

:ref:\`StretchMode\<enum_AspectRatioContainer_StretchMode\>\`
**STRETCH_FIT** = `2`{.docutils .literal}

The bounding rectangle of child controls is automatically adjusted to
fit inside the container while keeping the aspect ratio.

:ref:\`StretchMode\<enum_AspectRatioContainer_StretchMode\>\`
**STRETCH_COVER** = `3`{.docutils .literal}

The width and height of child controls is automatically adjusted to make
their bounding rectangle cover the entire area of the container while
keeping the aspect ratio.

When the bounding rectangle of child controls exceed the container\'s
size and
:ref:\`Control.clip_contents\<class_Control_property_clip_contents\>\`
is enabled, this allows to show only the container\'s area restricted by
its own bounding rectangle.

------------------------------------------------------------------------

enum **AlignmentMode**:
:ref:\`🔗\<enum_AspectRatioContainer_AlignmentMode\>\`

:ref:\`AlignmentMode\<enum_AspectRatioContainer_AlignmentMode\>\`
**ALIGNMENT_BEGIN** = `0`{.docutils .literal}

Aligns child controls with the beginning (left or top) of the container.

:ref:\`AlignmentMode\<enum_AspectRatioContainer_AlignmentMode\>\`
**ALIGNMENT_CENTER** = `1`{.docutils .literal}

Aligns child controls with the center of the container.

:ref:\`AlignmentMode\<enum_AspectRatioContainer_AlignmentMode\>\`
**ALIGNMENT_END** = `2`{.docutils .literal}

Aligns child controls with the end (right or bottom) of the container.
:::

------------------------------------------------------------------------

::: {#property-descriptions .classref-descriptions-group .section}
## Property Descriptions

:ref:\`AlignmentMode\<enum_AspectRatioContainer_AlignmentMode\>\`
**alignment_horizontal** = `1`{.docutils .literal}
:ref:\`🔗\<class_AspectRatioContainer_property_alignment_horizontal\>\`

- \|void\| **set_alignment_horizontal**(value:
  :ref:\`AlignmentMode\<enum_AspectRatioContainer_AlignmentMode\>\`)
- :ref:\`AlignmentMode\<enum_AspectRatioContainer_AlignmentMode\>\`
  **get_alignment_horizontal**()

Specifies the horizontal relative position of child controls.

------------------------------------------------------------------------

:ref:\`AlignmentMode\<enum_AspectRatioContainer_AlignmentMode\>\`
**alignment_vertical** = `1`{.docutils .literal}
:ref:\`🔗\<class_AspectRatioContainer_property_alignment_vertical\>\`

- \|void\| **set_alignment_vertical**(value:
  :ref:\`AlignmentMode\<enum_AspectRatioContainer_AlignmentMode\>\`)
- :ref:\`AlignmentMode\<enum_AspectRatioContainer_AlignmentMode\>\`
  **get_alignment_vertical**()

Specifies the vertical relative position of child controls.

------------------------------------------------------------------------

:ref:\`float\<class_float\>\` **ratio** = `1.0`{.docutils .literal}
:ref:\`🔗\<class_AspectRatioContainer_property_ratio\>\`

- \|void\| **set_ratio**(value: :ref:\`float\<class_float\>\`)
- :ref:\`float\<class_float\>\` **get_ratio**()

The aspect ratio to enforce on child controls. This is the width divided
by the height. The ratio depends on the
:ref:\`stretch_mode\<class_AspectRatioContainer_property_stretch_mode\>\`.

------------------------------------------------------------------------

:ref:\`StretchMode\<enum_AspectRatioContainer_StretchMode\>\`
**stretch_mode** = `2`{.docutils .literal}
:ref:\`🔗\<class_AspectRatioContainer_property_stretch_mode\>\`

- \|void\| **set_stretch_mode**(value:
  :ref:\`StretchMode\<enum_AspectRatioContainer_StretchMode\>\`)
- :ref:\`StretchMode\<enum_AspectRatioContainer_StretchMode\>\`
  **get_stretch_mode**()

The stretch mode used to align child controls.
:::
::::::::
:::::::::
