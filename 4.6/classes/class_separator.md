::::::: document
  ------------- ------
  github_url:   hide
  ------------- ------

:::::: {#separator .section}
[]{#class-separator}

# Separator

**Inherits:** :ref:\`Control\<class_Control\>\` **\<**
:ref:\`CanvasItem\<class_CanvasItem\>\` **\<**
:ref:\`Node\<class_Node\>\` **\<** :ref:\`Object\<class_Object\>\`

**Inherited By:** :ref:\`HSeparator\<class_HSeparator\>\`,
:ref:\`VSeparator\<class_VSeparator\>\`

Abstract base class for separators.

::: {#description .classref-introduction-group .section}
## Description

Abstract base class for separators, used for separating other controls.
**Separator**s are purely visual and normally drawn as a
:ref:\`StyleBoxLine\<class_StyleBoxLine\>\`.
:::

::: {#theme-properties .classref-reftable-group .section}
## Theme Properties

  ------------------------------------- ------------------------------------------------------------------ -------------------------
  :ref:\`int\<class_int\>\`             :ref:\`separation\<class_Separator_theme_constant_separation\>\`   `0`{.docutils .literal}
  :ref:\`StyleBox\<class_StyleBox\>\`   :ref:\`separator\<class_Separator_theme_style_separator\>\`         
  ------------------------------------- ------------------------------------------------------------------ -------------------------
:::

------------------------------------------------------------------------

::: {#theme-property-descriptions .classref-descriptions-group .section}
## Theme Property Descriptions

:ref:\`int\<class_int\>\` **separation** = `0`{.docutils .literal}
:ref:\`🔗\<class_Separator_theme_constant_separation\>\`

The size of the area covered by the separator. Effectively works like a
minimum width/height.

------------------------------------------------------------------------

:ref:\`StyleBox\<class_StyleBox\>\` **separator**
:ref:\`🔗\<class_Separator_theme_style_separator\>\`

The style for the separator line. Works best with
:ref:\`StyleBoxLine\<class_StyleBoxLine\>\` (remember to enable
:ref:\`StyleBoxLine.vertical\<class_StyleBoxLine_property_vertical\>\`
for :ref:\`VSeparator\<class_VSeparator\>\`).
:::
::::::
:::::::
