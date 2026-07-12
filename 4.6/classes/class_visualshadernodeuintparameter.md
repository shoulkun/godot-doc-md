::::::: document
  ------------- ------
  github_url:   hide
  ------------- ------

:::::: {#visualshadernodeuintparameter .section}
[]{#class-visualshadernodeuintparameter}

# VisualShaderNodeUIntParameter

**Inherits:**
:ref:\`VisualShaderNodeParameter\<class_VisualShaderNodeParameter\>\`
**\<** :ref:\`VisualShaderNode\<class_VisualShaderNode\>\` **\<**
:ref:\`Resource\<class_Resource\>\` **\<**
:ref:\`RefCounted\<class_RefCounted\>\` **\<**
:ref:\`Object\<class_Object\>\`

A visual shader node for shader parameter (uniform) of type unsigned
:ref:\`int\<class_int\>\`.

::: {#description .classref-introduction-group .section}
## Description

A :ref:\`VisualShaderNodeParameter\<class_VisualShaderNodeParameter\>\`
of type unsigned :ref:\`int\<class_int\>\`. Offers additional
customization for range of accepted values.
:::

::: {#properties .classref-reftable-group .section}
## Properties

  ----------------------------- ------------------------------------------------------------------------------------------------------ -----------------------------
  :ref:\`int\<class_int\>\`     :ref:\`default_value\<class_VisualShaderNodeUIntParameter_property_default_value\>\`                   `0`{.docutils .literal}
  :ref:\`bool\<class_bool\>\`   :ref:\`default_value_enabled\<class_VisualShaderNodeUIntParameter_property_default_value_enabled\>\`   `false`{.docutils .literal}
  ----------------------------- ------------------------------------------------------------------------------------------------------ -----------------------------
:::

------------------------------------------------------------------------

::: {#property-descriptions .classref-descriptions-group .section}
## Property Descriptions

:ref:\`int\<class_int\>\` **default_value** = `0`{.docutils .literal}
:ref:\`🔗\<class_VisualShaderNodeUIntParameter_property_default_value\>\`

- \|void\| **set_default_value**(value: :ref:\`int\<class_int\>\`)
- :ref:\`int\<class_int\>\` **get_default_value**()

Default value of this parameter, which will be used if not set
externally.
:ref:\`default_value_enabled\<class_VisualShaderNodeUIntParameter_property_default_value_enabled\>\`
must be enabled; defaults to `0`{.docutils .literal} otherwise.

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **default_value_enabled** =
`false`{.docutils .literal}
:ref:\`🔗\<class_VisualShaderNodeUIntParameter_property_default_value_enabled\>\`

- \|void\| **set_default_value_enabled**(value:
  :ref:\`bool\<class_bool\>\`)
- :ref:\`bool\<class_bool\>\` **is_default_value_enabled**()

If `true`{.docutils .literal}, the node will have a custom default
value.
:::
::::::
:::::::
