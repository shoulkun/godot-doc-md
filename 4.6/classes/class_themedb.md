:::::::::: document
  ------------- ------
  github_url:   hide
  ------------- ------

::::::::: {#themedb .section}
[]{#class-themedb}

# ThemeDB

**Inherits:** :ref:\`Object\<class_Object\>\`

A singleton that provides access to static information about
:ref:\`Theme\<class_Theme\>\` resources used by the engine and by your
project.

::: {#description .classref-introduction-group .section}
## Description

This singleton provides access to static information about
:ref:\`Theme\<class_Theme\>\` resources used by the engine and by your
projects. You can fetch the default engine theme, as well as your
project configured theme.

**ThemeDB** also contains fallback values for theme properties.
:::

::: {#properties .classref-reftable-group .section}
## Properties

  --------------------------------------- ---------------------------------------------------------------------------- ---------------------------
  :ref:\`float\<class_float\>\`           :ref:\`fallback_base_scale\<class_ThemeDB_property_fallback_base_scale\>\`   `1.0`{.docutils .literal}
  :ref:\`Font\<class_Font\>\`             :ref:\`fallback_font\<class_ThemeDB_property_fallback_font\>\`                
  :ref:\`int\<class_int\>\`               :ref:\`fallback_font_size\<class_ThemeDB_property_fallback_font_size\>\`     `16`{.docutils .literal}
  :ref:\`Texture2D\<class_Texture2D\>\`   :ref:\`fallback_icon\<class_ThemeDB_property_fallback_icon\>\`                
  :ref:\`StyleBox\<class_StyleBox\>\`     :ref:\`fallback_stylebox\<class_ThemeDB_property_fallback_stylebox\>\`        
  --------------------------------------- ---------------------------------------------------------------------------- ---------------------------
:::

::: {#methods .classref-reftable-group .section}
## Methods

  ------------------------------- ------------------------------------------------------------------------
  :ref:\`Theme\<class_Theme\>\`   :ref:\`get_default_theme\<class_ThemeDB_method_get_default_theme\>\`()
  :ref:\`Theme\<class_Theme\>\`   :ref:\`get_project_theme\<class_ThemeDB_method_get_project_theme\>\`()
  ------------------------------- ------------------------------------------------------------------------
:::

------------------------------------------------------------------------

::: {#signals .classref-descriptions-group .section}
## Signals

**fallback_changed**()
:ref:\`🔗\<class_ThemeDB_signal_fallback_changed\>\`

Emitted when one of the fallback values had been changed. Use it to
refresh the look of controls that may rely on the fallback theme items.
:::

------------------------------------------------------------------------

::: {#property-descriptions .classref-descriptions-group .section}
## Property Descriptions

:ref:\`float\<class_float\>\` **fallback_base_scale** = `1.0`{.docutils
.literal} :ref:\`🔗\<class_ThemeDB_property_fallback_base_scale\>\`

- \|void\| **set_fallback_base_scale**(value:
  :ref:\`float\<class_float\>\`)
- :ref:\`float\<class_float\>\` **get_fallback_base_scale**()

The fallback base scale factor of every
:ref:\`Control\<class_Control\>\` node and :ref:\`Theme\<class_Theme\>\`
resource. Used when no other value is available to the control.

See also
:ref:\`Theme.default_base_scale\<class_Theme_property_default_base_scale\>\`.

------------------------------------------------------------------------

:ref:\`Font\<class_Font\>\` **fallback_font**
:ref:\`🔗\<class_ThemeDB_property_fallback_font\>\`

- \|void\| **set_fallback_font**(value: :ref:\`Font\<class_Font\>\`)
- :ref:\`Font\<class_Font\>\` **get_fallback_font**()

The fallback font of every :ref:\`Control\<class_Control\>\` node and
:ref:\`Theme\<class_Theme\>\` resource. Used when no other value is
available to the control.

See also
:ref:\`Theme.default_font\<class_Theme_property_default_font\>\`.

------------------------------------------------------------------------

:ref:\`int\<class_int\>\` **fallback_font_size** = `16`{.docutils
.literal} :ref:\`🔗\<class_ThemeDB_property_fallback_font_size\>\`

- \|void\| **set_fallback_font_size**(value: :ref:\`int\<class_int\>\`)
- :ref:\`int\<class_int\>\` **get_fallback_font_size**()

The fallback font size of every :ref:\`Control\<class_Control\>\` node
and :ref:\`Theme\<class_Theme\>\` resource. Used when no other value is
available to the control.

See also
:ref:\`Theme.default_font_size\<class_Theme_property_default_font_size\>\`.

------------------------------------------------------------------------

:ref:\`Texture2D\<class_Texture2D\>\` **fallback_icon**
:ref:\`🔗\<class_ThemeDB_property_fallback_icon\>\`

- \|void\| **set_fallback_icon**(value:
  :ref:\`Texture2D\<class_Texture2D\>\`)
- :ref:\`Texture2D\<class_Texture2D\>\` **get_fallback_icon**()

The fallback icon of every :ref:\`Control\<class_Control\>\` node and
:ref:\`Theme\<class_Theme\>\` resource. Used when no other value is
available to the control.

------------------------------------------------------------------------

:ref:\`StyleBox\<class_StyleBox\>\` **fallback_stylebox**
:ref:\`🔗\<class_ThemeDB_property_fallback_stylebox\>\`

- \|void\| **set_fallback_stylebox**(value:
  :ref:\`StyleBox\<class_StyleBox\>\`)
- :ref:\`StyleBox\<class_StyleBox\>\` **get_fallback_stylebox**()

The fallback stylebox of every :ref:\`Control\<class_Control\>\` node
and :ref:\`Theme\<class_Theme\>\` resource. Used when no other value is
available to the control.
:::

------------------------------------------------------------------------

::: {#method-descriptions .classref-descriptions-group .section}
## Method Descriptions

:ref:\`Theme\<class_Theme\>\` **get_default_theme**()
:ref:\`🔗\<class_ThemeDB_method_get_default_theme\>\`

Returns a reference to the default engine :ref:\`Theme\<class_Theme\>\`.
This theme resource is responsible for the out-of-the-box look of
:ref:\`Control\<class_Control\>\` nodes and cannot be overridden.

------------------------------------------------------------------------

:ref:\`Theme\<class_Theme\>\` **get_project_theme**()
:ref:\`🔗\<class_ThemeDB_method_get_project_theme\>\`

Returns a reference to the custom project :ref:\`Theme\<class_Theme\>\`.
This theme resources allows to override the default engine theme for
every control node in the project.

To set the project theme, see
:ref:\`ProjectSettings.gui/theme/custom\<class_ProjectSettings_property_gui/theme/custom\>\`.
:::
:::::::::
::::::::::
