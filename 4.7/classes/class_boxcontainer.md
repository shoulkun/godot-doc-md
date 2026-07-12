github_url
:   hide

# BoxContainer {#class_BoxContainer}

**Inherits:** [Container](#class_Container) **\<** [Control](#class_Control) **\<** [CanvasItem](#class_CanvasItem) **\<** [Node](#class_Node) **\<** [Object](#class_Object)

**Inherited By:** [HBoxContainer](#class_HBoxContainer), [VBoxContainer](#class_VBoxContainer)

A container that arranges its child controls horizontally or vertically.

## Description

A container that arranges its child controls horizontally or vertically, rearranging them automatically when their minimum size changes.

## Tutorials

- [Using Containers](tutorials/ui/gui_containers.md)

## Properties

## Methods

## Theme Properties

------------------------------------------------------------------------

## Enumerations

::: {#enum_BoxContainer_AlignmentMode}
:::

enum **AlignmentMode**: [🔗](#enum_BoxContainer_AlignmentMode)

::: {#class_BoxContainer_constant_ALIGNMENT_BEGIN}
:::

[AlignmentMode](#enum_BoxContainer_AlignmentMode) **ALIGNMENT_BEGIN** = `0`

The child controls will be arranged at the beginning of the container, i.e. top if orientation is vertical, left if orientation is horizontal (right for RTL layout).

::: {#class_BoxContainer_constant_ALIGNMENT_CENTER}
:::

[AlignmentMode](#enum_BoxContainer_AlignmentMode) **ALIGNMENT_CENTER** = `1`

The child controls will be centered in the container.

::: {#class_BoxContainer_constant_ALIGNMENT_END}
:::

[AlignmentMode](#enum_BoxContainer_AlignmentMode) **ALIGNMENT_END** = `2`

The child controls will be arranged at the end of the container, i.e. bottom if orientation is vertical, right if orientation is horizontal (left for RTL layout).

------------------------------------------------------------------------

## Property Descriptions

::: {#class_BoxContainer_property_alignment}
:::

[AlignmentMode](#enum_BoxContainer_AlignmentMode) **alignment** = `0` [🔗](#class_BoxContainer_property_alignment)

- void (No return value.) **set_alignment**(value: [AlignmentMode](#enum_BoxContainer_AlignmentMode))
- [AlignmentMode](#enum_BoxContainer_AlignmentMode) **get_alignment**()

The alignment of the container\'s children (must be one of [ALIGNMENT_BEGIN](#class_BoxContainer_constant_ALIGNMENT_BEGIN), [ALIGNMENT_CENTER](#class_BoxContainer_constant_ALIGNMENT_CENTER), or [ALIGNMENT_END](#class_BoxContainer_constant_ALIGNMENT_END)).

------------------------------------------------------------------------

::: {#class_BoxContainer_property_vertical}
:::

[bool](#class_bool) **vertical** = `false` [🔗](#class_BoxContainer_property_vertical)

- void (No return value.) **set_vertical**(value: [bool](#class_bool))
- [bool](#class_bool) **is_vertical**()

If `true`, the **BoxContainer** will arrange its children vertically, rather than horizontally.

Can\'t be changed when using [HBoxContainer](#class_HBoxContainer) and [VBoxContainer](#class_VBoxContainer).

------------------------------------------------------------------------

## Method Descriptions

::: {#class_BoxContainer_method_add_spacer}
:::

[Control](#class_Control) **add_spacer**(begin: [bool](#class_bool)) [🔗](#class_BoxContainer_method_add_spacer)

Adds a [Control](#class_Control) node to the box as a spacer. If `begin` is `true`, it will insert the [Control](#class_Control) node in front of all other children.

------------------------------------------------------------------------

## Theme Property Descriptions

::: {#class_BoxContainer_theme_constant_separation}
:::

[int](#class_int) **separation** = `4` [🔗](#class_BoxContainer_theme_constant_separation)

The space between the **BoxContainer**\'s elements, in pixels.
