github_url
:   hide

::: {.meta keywords="switch, toggle"}
:::

# CheckButton {#class_CheckButton}

**Inherits:** [Button](#class_Button) **\<** [BaseButton](#class_BaseButton) **\<** [Control](#class_Control) **\<** [CanvasItem](#class_CanvasItem) **\<** [Node](#class_Node) **\<** [Object](#class_Object)

A button that represents a binary choice.

## Description

**CheckButton** is a toggle button displayed as a check field. It\'s similar to [CheckBox](#class_CheckBox) in functionality, but it has a different appearance. To follow established UX patterns, it\'s recommended to use **CheckButton** when toggling it has an **immediate** effect on something. For example, it can be used when pressing it shows or hides advanced settings, without asking the user to confirm this action.

See also [BaseButton](#class_BaseButton) which contains common properties and methods associated with this node.

## Properties

## Theme Properties

------------------------------------------------------------------------

## Theme Property Descriptions

::: {#class_CheckButton_theme_color_button_checked_color}
:::

[Color](#class_Color) **button_checked_color** = `Color(1, 1, 1, 1)` [🔗](#class_CheckButton_theme_color_button_checked_color)

The color of the checked icon when the checkbox is pressed.

------------------------------------------------------------------------

::: {#class_CheckButton_theme_color_button_unchecked_color}
:::

[Color](#class_Color) **button_unchecked_color** = `Color(1, 1, 1, 1)` [🔗](#class_CheckButton_theme_color_button_unchecked_color)

The color of the unchecked icon when the checkbox is not pressed.

------------------------------------------------------------------------

::: {#class_CheckButton_theme_constant_check_v_offset}
:::

[int](#class_int) **check_v_offset** = `0` [🔗](#class_CheckButton_theme_constant_check_v_offset)

The vertical offset used when rendering the toggle icons (in pixels).

------------------------------------------------------------------------

::: {#class_CheckButton_theme_icon_checked}
:::

[Texture2D](#class_Texture2D) **checked** [🔗](#class_CheckButton_theme_icon_checked)

The icon to display when the **CheckButton** is checked (for left-to-right layouts).

------------------------------------------------------------------------

::: {#class_CheckButton_theme_icon_checked_disabled}
:::

[Texture2D](#class_Texture2D) **checked_disabled** [🔗](#class_CheckButton_theme_icon_checked_disabled)

The icon to display when the **CheckButton** is checked and disabled (for left-to-right layouts).

------------------------------------------------------------------------

::: {#class_CheckButton_theme_icon_checked_disabled_mirrored}
:::

[Texture2D](#class_Texture2D) **checked_disabled_mirrored** [🔗](#class_CheckButton_theme_icon_checked_disabled_mirrored)

The icon to display when the **CheckButton** is checked and disabled (for right-to-left layouts).

------------------------------------------------------------------------

::: {#class_CheckButton_theme_icon_checked_mirrored}
:::

[Texture2D](#class_Texture2D) **checked_mirrored** [🔗](#class_CheckButton_theme_icon_checked_mirrored)

The icon to display when the **CheckButton** is checked (for right-to-left layouts).

------------------------------------------------------------------------

::: {#class_CheckButton_theme_icon_unchecked}
:::

[Texture2D](#class_Texture2D) **unchecked** [🔗](#class_CheckButton_theme_icon_unchecked)

The icon to display when the **CheckButton** is unchecked (for left-to-right layouts).

------------------------------------------------------------------------

::: {#class_CheckButton_theme_icon_unchecked_disabled}
:::

[Texture2D](#class_Texture2D) **unchecked_disabled** [🔗](#class_CheckButton_theme_icon_unchecked_disabled)

The icon to display when the **CheckButton** is unchecked and disabled (for left-to-right layouts).

------------------------------------------------------------------------

::: {#class_CheckButton_theme_icon_unchecked_disabled_mirrored}
:::

[Texture2D](#class_Texture2D) **unchecked_disabled_mirrored** [🔗](#class_CheckButton_theme_icon_unchecked_disabled_mirrored)

The icon to display when the **CheckButton** is unchecked and disabled (for right-to-left layouts).

------------------------------------------------------------------------

::: {#class_CheckButton_theme_icon_unchecked_mirrored}
:::

[Texture2D](#class_Texture2D) **unchecked_mirrored** [🔗](#class_CheckButton_theme_icon_unchecked_mirrored)

The icon to display when the **CheckButton** is unchecked (for right-to-left layouts).
