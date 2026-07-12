:::::::: document
  ------------- ------
  github_url:   hide
  ------------- ------

::::::: {#visualshadernodefloatparameter .section}
[]{#class-visualshadernodefloatparameter}

# VisualShaderNodeFloatParameter

**Inherits:**
:ref:\`VisualShaderNodeParameter\<class_VisualShaderNodeParameter\>\`
**\<** :ref:\`VisualShaderNode\<class_VisualShaderNode\>\` **\<**
:ref:\`Resource\<class_Resource\>\` **\<**
:ref:\`RefCounted\<class_RefCounted\>\` **\<**
:ref:\`Object\<class_Object\>\`

A scalar float parameter to be used within the visual shader graph.

::: {#description .classref-introduction-group .section}
## Description

Translated to `uniform float`{.docutils .literal} in the shader
language.
:::

::: {#properties .classref-reftable-group .section}
## Properties

  ----------------------------------------------------------- ------------------------------------------------------------------------------------------------------- -----------------------------
  :ref:\`float\<class_float\>\`                               :ref:\`default_value\<class_VisualShaderNodeFloatParameter_property_default_value\>\`                   `0.0`{.docutils .literal}
  :ref:\`bool\<class_bool\>\`                                 :ref:\`default_value_enabled\<class_VisualShaderNodeFloatParameter_property_default_value_enabled\>\`   `false`{.docutils .literal}
  :ref:\`Hint\<enum_VisualShaderNodeFloatParameter_Hint\>\`   :ref:\`hint\<class_VisualShaderNodeFloatParameter_property_hint\>\`                                     `0`{.docutils .literal}
  :ref:\`float\<class_float\>\`                               :ref:\`max\<class_VisualShaderNodeFloatParameter_property_max\>\`                                       `1.0`{.docutils .literal}
  :ref:\`float\<class_float\>\`                               :ref:\`min\<class_VisualShaderNodeFloatParameter_property_min\>\`                                       `0.0`{.docutils .literal}
  :ref:\`float\<class_float\>\`                               :ref:\`step\<class_VisualShaderNodeFloatParameter_property_step\>\`                                     `0.1`{.docutils .literal}
  ----------------------------------------------------------- ------------------------------------------------------------------------------------------------------- -----------------------------
:::

------------------------------------------------------------------------

::: {#enumerations .classref-descriptions-group .section}
## Enumerations

enum **Hint**: :ref:\`🔗\<enum_VisualShaderNodeFloatParameter_Hint\>\`

:ref:\`Hint\<enum_VisualShaderNodeFloatParameter_Hint\>\` **HINT_NONE**
= `0`{.docutils .literal}

No hint used.

:ref:\`Hint\<enum_VisualShaderNodeFloatParameter_Hint\>\` **HINT_RANGE**
= `1`{.docutils .literal}

A range hint for scalar value, which limits possible input values
between
:ref:\`min\<class_VisualShaderNodeFloatParameter_property_min\>\` and
:ref:\`max\<class_VisualShaderNodeFloatParameter_property_max\>\`.
Translated to `hint_range(min, max)`{.docutils .literal} in shader code.

:ref:\`Hint\<enum_VisualShaderNodeFloatParameter_Hint\>\`
**HINT_RANGE_STEP** = `2`{.docutils .literal}

A range hint for scalar value with step, which limits possible input
values between
:ref:\`min\<class_VisualShaderNodeFloatParameter_property_min\>\` and
:ref:\`max\<class_VisualShaderNodeFloatParameter_property_max\>\`, with
a step (increment) of
:ref:\`step\<class_VisualShaderNodeFloatParameter_property_step\>\`).
Translated to `hint_range(min, max, step)`{.docutils .literal} in shader
code.

:ref:\`Hint\<enum_VisualShaderNodeFloatParameter_Hint\>\` **HINT_MAX** =
`3`{.docutils .literal}

Represents the size of the
:ref:\`Hint\<enum_VisualShaderNodeFloatParameter_Hint\>\` enum.
:::

------------------------------------------------------------------------

::: {#property-descriptions .classref-descriptions-group .section}
## Property Descriptions

:ref:\`float\<class_float\>\` **default_value** = `0.0`{.docutils
.literal}
:ref:\`🔗\<class_VisualShaderNodeFloatParameter_property_default_value\>\`

- \|void\| **set_default_value**(value: :ref:\`float\<class_float\>\`)
- :ref:\`float\<class_float\>\` **get_default_value**()

A default value to be assigned within the shader.

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **default_value_enabled** =
`false`{.docutils .literal}
:ref:\`🔗\<class_VisualShaderNodeFloatParameter_property_default_value_enabled\>\`

- \|void\| **set_default_value_enabled**(value:
  :ref:\`bool\<class_bool\>\`)
- :ref:\`bool\<class_bool\>\` **is_default_value_enabled**()

Enables usage of the
:ref:\`default_value\<class_VisualShaderNodeFloatParameter_property_default_value\>\`.

------------------------------------------------------------------------

:ref:\`Hint\<enum_VisualShaderNodeFloatParameter_Hint\>\` **hint** =
`0`{.docutils .literal}
:ref:\`🔗\<class_VisualShaderNodeFloatParameter_property_hint\>\`

- \|void\| **set_hint**(value:
  :ref:\`Hint\<enum_VisualShaderNodeFloatParameter_Hint\>\`)
- :ref:\`Hint\<enum_VisualShaderNodeFloatParameter_Hint\>\`
  **get_hint**()

A hint applied to the uniform, which controls the values it can take
when set through the Inspector.

------------------------------------------------------------------------

:ref:\`float\<class_float\>\` **max** = `1.0`{.docutils .literal}
:ref:\`🔗\<class_VisualShaderNodeFloatParameter_property_max\>\`

- \|void\| **set_max**(value: :ref:\`float\<class_float\>\`)
- :ref:\`float\<class_float\>\` **get_max**()

Minimum value for range hints. Used if
:ref:\`hint\<class_VisualShaderNodeFloatParameter_property_hint\>\` is
set to
:ref:\`HINT_RANGE\<class_VisualShaderNodeFloatParameter_constant_HINT_RANGE\>\`
or
:ref:\`HINT_RANGE_STEP\<class_VisualShaderNodeFloatParameter_constant_HINT_RANGE_STEP\>\`.

------------------------------------------------------------------------

:ref:\`float\<class_float\>\` **min** = `0.0`{.docutils .literal}
:ref:\`🔗\<class_VisualShaderNodeFloatParameter_property_min\>\`

- \|void\| **set_min**(value: :ref:\`float\<class_float\>\`)
- :ref:\`float\<class_float\>\` **get_min**()

Maximum value for range hints. Used if
:ref:\`hint\<class_VisualShaderNodeFloatParameter_property_hint\>\` is
set to
:ref:\`HINT_RANGE\<class_VisualShaderNodeFloatParameter_constant_HINT_RANGE\>\`
or
:ref:\`HINT_RANGE_STEP\<class_VisualShaderNodeFloatParameter_constant_HINT_RANGE_STEP\>\`.

------------------------------------------------------------------------

:ref:\`float\<class_float\>\` **step** = `0.1`{.docutils .literal}
:ref:\`🔗\<class_VisualShaderNodeFloatParameter_property_step\>\`

- \|void\| **set_step**(value: :ref:\`float\<class_float\>\`)
- :ref:\`float\<class_float\>\` **get_step**()

Step (increment) value for the range hint with step. Used if
:ref:\`hint\<class_VisualShaderNodeFloatParameter_property_hint\>\` is
set to
:ref:\`HINT_RANGE_STEP\<class_VisualShaderNodeFloatParameter_constant_HINT_RANGE_STEP\>\`.
:::
:::::::
::::::::
