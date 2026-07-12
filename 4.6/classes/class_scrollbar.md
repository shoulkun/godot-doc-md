:::::::::: document
  ------------- ------
  github_url:   hide
  ------------- ------

::::::::: {#scrollbar .section}
[]{#class-scrollbar}

# ScrollBar

**Inherits:** :ref:\`Range\<class_Range\>\` **\<**
:ref:\`Control\<class_Control\>\` **\<**
:ref:\`CanvasItem\<class_CanvasItem\>\` **\<**
:ref:\`Node\<class_Node\>\` **\<** :ref:\`Object\<class_Object\>\`

**Inherited By:** :ref:\`HScrollBar\<class_HScrollBar\>\`,
:ref:\`VScrollBar\<class_VScrollBar\>\`

Abstract base class for scrollbars.

::: {#description .classref-introduction-group .section}
## Description

Abstract base class for scrollbars, typically used to navigate through
content that extends beyond the visible area of a control. Scrollbars
are :ref:\`Range\<class_Range\>\`-based controls.
:::

::: {#properties .classref-reftable-group .section}
## Properties

  ---------------------------------------------- -------------------------------------------------------------- -------------------------------------------------------------------------------------------
  :ref:\`float\<class_float\>\`                  :ref:\`custom_step\<class_ScrollBar_property_custom_step\>\`   [`-1.0`{.docutils .literal}](.pre)
  :ref:\`FocusMode\<enum_Control_FocusMode\>\`   focus_mode                                                     `3`{.docutils .literal} (overrides :ref:\`Control\<class_Control_property_focus_mode\>\`)
  :ref:\`float\<class_float\>\`                  step                                                           `0.0`{.docutils .literal} (overrides :ref:\`Range\<class_Range_property_step\>\`)
  ---------------------------------------------- -------------------------------------------------------------- -------------------------------------------------------------------------------------------
:::

::: {#theme-properties .classref-reftable-group .section}
## Theme Properties

  --------------------------------------- --------------------------------------------------------------------------------
  :ref:\`Texture2D\<class_Texture2D\>\`   :ref:\`decrement\<class_ScrollBar_theme_icon_decrement\>\`
  :ref:\`Texture2D\<class_Texture2D\>\`   :ref:\`decrement_highlight\<class_ScrollBar_theme_icon_decrement_highlight\>\`
  :ref:\`Texture2D\<class_Texture2D\>\`   :ref:\`decrement_pressed\<class_ScrollBar_theme_icon_decrement_pressed\>\`
  :ref:\`Texture2D\<class_Texture2D\>\`   :ref:\`increment\<class_ScrollBar_theme_icon_increment\>\`
  :ref:\`Texture2D\<class_Texture2D\>\`   :ref:\`increment_highlight\<class_ScrollBar_theme_icon_increment_highlight\>\`
  :ref:\`Texture2D\<class_Texture2D\>\`   :ref:\`increment_pressed\<class_ScrollBar_theme_icon_increment_pressed\>\`
  :ref:\`StyleBox\<class_StyleBox\>\`     :ref:\`grabber\<class_ScrollBar_theme_style_grabber\>\`
  :ref:\`StyleBox\<class_StyleBox\>\`     :ref:\`grabber_highlight\<class_ScrollBar_theme_style_grabber_highlight\>\`
  :ref:\`StyleBox\<class_StyleBox\>\`     :ref:\`grabber_pressed\<class_ScrollBar_theme_style_grabber_pressed\>\`
  :ref:\`StyleBox\<class_StyleBox\>\`     :ref:\`scroll\<class_ScrollBar_theme_style_scroll\>\`
  :ref:\`StyleBox\<class_StyleBox\>\`     :ref:\`scroll_focus\<class_ScrollBar_theme_style_scroll_focus\>\`
  --------------------------------------- --------------------------------------------------------------------------------
:::

------------------------------------------------------------------------

::: {#signals .classref-descriptions-group .section}
## Signals

**scrolling**() :ref:\`🔗\<class_ScrollBar_signal_scrolling\>\`

Emitted when the scrollbar is being scrolled.
:::

------------------------------------------------------------------------

::: {#property-descriptions .classref-descriptions-group .section}
## Property Descriptions

:ref:\`float\<class_float\>\` **custom_step** = [`-1.0`{.docutils
.literal}](.pre) :ref:\`🔗\<class_ScrollBar_property_custom_step\>\`

- \|void\| **set_custom_step**(value: :ref:\`float\<class_float\>\`)
- :ref:\`float\<class_float\>\` **get_custom_step**()

Overrides the step used when clicking increment and decrement buttons or
when using arrow keys when the **ScrollBar** is focused.
:::

------------------------------------------------------------------------

::: {#theme-property-descriptions .classref-descriptions-group .section}
## Theme Property Descriptions

:ref:\`Texture2D\<class_Texture2D\>\` **decrement**
:ref:\`🔗\<class_ScrollBar_theme_icon_decrement\>\`

Icon used as a button to scroll the **ScrollBar** left/up. Supports
custom step using the
:ref:\`custom_step\<class_ScrollBar_property_custom_step\>\` property.

------------------------------------------------------------------------

:ref:\`Texture2D\<class_Texture2D\>\` **decrement_highlight**
:ref:\`🔗\<class_ScrollBar_theme_icon_decrement_highlight\>\`

Displayed when the mouse cursor hovers over the decrement button.

------------------------------------------------------------------------

:ref:\`Texture2D\<class_Texture2D\>\` **decrement_pressed**
:ref:\`🔗\<class_ScrollBar_theme_icon_decrement_pressed\>\`

Displayed when the decrement button is being pressed.

------------------------------------------------------------------------

:ref:\`Texture2D\<class_Texture2D\>\` **increment**
:ref:\`🔗\<class_ScrollBar_theme_icon_increment\>\`

Icon used as a button to scroll the **ScrollBar** right/down. Supports
custom step using the
:ref:\`custom_step\<class_ScrollBar_property_custom_step\>\` property.

------------------------------------------------------------------------

:ref:\`Texture2D\<class_Texture2D\>\` **increment_highlight**
:ref:\`🔗\<class_ScrollBar_theme_icon_increment_highlight\>\`

Displayed when the mouse cursor hovers over the increment button.

------------------------------------------------------------------------

:ref:\`Texture2D\<class_Texture2D\>\` **increment_pressed**
:ref:\`🔗\<class_ScrollBar_theme_icon_increment_pressed\>\`

Displayed when the increment button is being pressed.

------------------------------------------------------------------------

:ref:\`StyleBox\<class_StyleBox\>\` **grabber**
:ref:\`🔗\<class_ScrollBar_theme_style_grabber\>\`

Used as texture for the grabber, the draggable element representing
current scroll.

------------------------------------------------------------------------

:ref:\`StyleBox\<class_StyleBox\>\` **grabber_highlight**
:ref:\`🔗\<class_ScrollBar_theme_style_grabber_highlight\>\`

Used when the mouse hovers over the grabber.

------------------------------------------------------------------------

:ref:\`StyleBox\<class_StyleBox\>\` **grabber_pressed**
:ref:\`🔗\<class_ScrollBar_theme_style_grabber_pressed\>\`

Used when the grabber is being dragged.

------------------------------------------------------------------------

:ref:\`StyleBox\<class_StyleBox\>\` **scroll**
:ref:\`🔗\<class_ScrollBar_theme_style_scroll\>\`

Used as background of this **ScrollBar**.

------------------------------------------------------------------------

:ref:\`StyleBox\<class_StyleBox\>\` **scroll_focus**
:ref:\`🔗\<class_ScrollBar_theme_style_scroll_focus\>\`

Used as background when the **ScrollBar** has the GUI focus.
:::
:::::::::
::::::::::
