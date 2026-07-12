:::::::: document
  ------------- ------
  github_url:   hide
  ------------- ------

::::::: {#visualshadernodeintparameter .section}
[]{#class-visualshadernodeintparameter}

# VisualShaderNodeIntParameter

**Inherits:**
:ref:\`VisualShaderNodeParameter\<class_VisualShaderNodeParameter\>\`
**\<** :ref:\`VisualShaderNode\<class_VisualShaderNode\>\` **\<**
:ref:\`Resource\<class_Resource\>\` **\<**
:ref:\`RefCounted\<class_RefCounted\>\` **\<**
:ref:\`Object\<class_Object\>\`

A visual shader node for shader parameter (uniform) of type
:ref:\`int\<class_int\>\`.

::: {#description .classref-introduction-group .section}
## Description

A :ref:\`VisualShaderNodeParameter\<class_VisualShaderNodeParameter\>\`
of type :ref:\`int\<class_int\>\`. Offers additional customization for
range of accepted values.
:::

::: {#properties .classref-reftable-group .section}
## Properties

  --------------------------------------------------------- ----------------------------------------------------------------------------------------------------- -------------------------------------------
  :ref:\`int\<class_int\>\`                                 :ref:\`default_value\<class_VisualShaderNodeIntParameter_property_default_value\>\`                   `0`{.docutils .literal}
  :ref:\`bool\<class_bool\>\`                               :ref:\`default_value_enabled\<class_VisualShaderNodeIntParameter_property_default_value_enabled\>\`   `false`{.docutils .literal}
  :ref:\`PackedStringArray\<class_PackedStringArray\>\`     :ref:\`enum_names\<class_VisualShaderNodeIntParameter_property_enum_names\>\`                         `PackedStringArray()`{.docutils .literal}
  :ref:\`Hint\<enum_VisualShaderNodeIntParameter_Hint\>\`   :ref:\`hint\<class_VisualShaderNodeIntParameter_property_hint\>\`                                     `0`{.docutils .literal}
  :ref:\`int\<class_int\>\`                                 :ref:\`max\<class_VisualShaderNodeIntParameter_property_max\>\`                                       `100`{.docutils .literal}
  :ref:\`int\<class_int\>\`                                 :ref:\`min\<class_VisualShaderNodeIntParameter_property_min\>\`                                       `0`{.docutils .literal}
  :ref:\`int\<class_int\>\`                                 :ref:\`step\<class_VisualShaderNodeIntParameter_property_step\>\`                                     `1`{.docutils .literal}
  --------------------------------------------------------- ----------------------------------------------------------------------------------------------------- -------------------------------------------
:::

------------------------------------------------------------------------

::: {#enumerations .classref-descriptions-group .section}
## Enumerations

enum **Hint**: :ref:\`🔗\<enum_VisualShaderNodeIntParameter_Hint\>\`

:ref:\`Hint\<enum_VisualShaderNodeIntParameter_Hint\>\` **HINT_NONE** =
`0`{.docutils .literal}

The parameter will not constrain its value.

:ref:\`Hint\<enum_VisualShaderNodeIntParameter_Hint\>\` **HINT_RANGE** =
`1`{.docutils .literal}

The parameter\'s value must be within the specified
:ref:\`min\<class_VisualShaderNodeIntParameter_property_min\>\`/:ref:\`max\<class_VisualShaderNodeIntParameter_property_max\>\`
range.

:ref:\`Hint\<enum_VisualShaderNodeIntParameter_Hint\>\`
**HINT_RANGE_STEP** = `2`{.docutils .literal}

The parameter\'s value must be within the specified range, with the
given :ref:\`step\<class_VisualShaderNodeIntParameter_property_step\>\`
between values.

:ref:\`Hint\<enum_VisualShaderNodeIntParameter_Hint\>\` **HINT_ENUM** =
`3`{.docutils .literal}

The parameter uses an enum to associate preset values to names in the
editor.

:ref:\`Hint\<enum_VisualShaderNodeIntParameter_Hint\>\` **HINT_MAX** =
`4`{.docutils .literal}

Represents the size of the
:ref:\`Hint\<enum_VisualShaderNodeIntParameter_Hint\>\` enum.
:::

------------------------------------------------------------------------

::: {#property-descriptions .classref-descriptions-group .section}
## Property Descriptions

:ref:\`int\<class_int\>\` **default_value** = `0`{.docutils .literal}
:ref:\`🔗\<class_VisualShaderNodeIntParameter_property_default_value\>\`

- \|void\| **set_default_value**(value: :ref:\`int\<class_int\>\`)
- :ref:\`int\<class_int\>\` **get_default_value**()

Default value of this parameter, which will be used if not set
externally.
:ref:\`default_value_enabled\<class_VisualShaderNodeIntParameter_property_default_value_enabled\>\`
must be enabled; defaults to `0`{.docutils .literal} otherwise.

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **default_value_enabled** =
`false`{.docutils .literal}
:ref:\`🔗\<class_VisualShaderNodeIntParameter_property_default_value_enabled\>\`

- \|void\| **set_default_value_enabled**(value:
  :ref:\`bool\<class_bool\>\`)
- :ref:\`bool\<class_bool\>\` **is_default_value_enabled**()

If `true`{.docutils .literal}, the node will have a custom default
value.

------------------------------------------------------------------------

:ref:\`PackedStringArray\<class_PackedStringArray\>\` **enum_names** =
`PackedStringArray()`{.docutils .literal}
:ref:\`🔗\<class_VisualShaderNodeIntParameter_property_enum_names\>\`

- \|void\| **set_enum_names**(value:
  :ref:\`PackedStringArray\<class_PackedStringArray\>\`)
- :ref:\`PackedStringArray\<class_PackedStringArray\>\`
  **get_enum_names**()

The names used for the enum select in the editor.
:ref:\`hint\<class_VisualShaderNodeIntParameter_property_hint\>\` must
be
:ref:\`HINT_ENUM\<class_VisualShaderNodeIntParameter_constant_HINT_ENUM\>\`
for this to take effect.

**Note:** The returned array is *copied* and any changes to it will not
update the original property value. See
:ref:\`PackedStringArray\<class_PackedStringArray\>\` for more details.

------------------------------------------------------------------------

:ref:\`Hint\<enum_VisualShaderNodeIntParameter_Hint\>\` **hint** =
`0`{.docutils .literal}
:ref:\`🔗\<class_VisualShaderNodeIntParameter_property_hint\>\`

- \|void\| **set_hint**(value:
  :ref:\`Hint\<enum_VisualShaderNodeIntParameter_Hint\>\`)
- :ref:\`Hint\<enum_VisualShaderNodeIntParameter_Hint\>\` **get_hint**()

Range hint of this node. Use it to customize valid parameter range.

------------------------------------------------------------------------

:ref:\`int\<class_int\>\` **max** = `100`{.docutils .literal}
:ref:\`🔗\<class_VisualShaderNodeIntParameter_property_max\>\`

- \|void\| **set_max**(value: :ref:\`int\<class_int\>\`)
- :ref:\`int\<class_int\>\` **get_max**()

The maximum value this parameter can take.
:ref:\`hint\<class_VisualShaderNodeIntParameter_property_hint\>\` must
be either
:ref:\`HINT_RANGE\<class_VisualShaderNodeIntParameter_constant_HINT_RANGE\>\`
or
:ref:\`HINT_RANGE_STEP\<class_VisualShaderNodeIntParameter_constant_HINT_RANGE_STEP\>\`
for this to take effect.

------------------------------------------------------------------------

:ref:\`int\<class_int\>\` **min** = `0`{.docutils .literal}
:ref:\`🔗\<class_VisualShaderNodeIntParameter_property_min\>\`

- \|void\| **set_min**(value: :ref:\`int\<class_int\>\`)
- :ref:\`int\<class_int\>\` **get_min**()

The minimum value this parameter can take.
:ref:\`hint\<class_VisualShaderNodeIntParameter_property_hint\>\` must
be either
:ref:\`HINT_RANGE\<class_VisualShaderNodeIntParameter_constant_HINT_RANGE\>\`
or
:ref:\`HINT_RANGE_STEP\<class_VisualShaderNodeIntParameter_constant_HINT_RANGE_STEP\>\`
for this to take effect.

------------------------------------------------------------------------

:ref:\`int\<class_int\>\` **step** = `1`{.docutils .literal}
:ref:\`🔗\<class_VisualShaderNodeIntParameter_property_step\>\`

- \|void\| **set_step**(value: :ref:\`int\<class_int\>\`)
- :ref:\`int\<class_int\>\` **get_step**()

The step between parameter\'s values. Forces the parameter to be a
multiple of the given value.
:ref:\`hint\<class_VisualShaderNodeIntParameter_property_hint\>\` must
be
:ref:\`HINT_RANGE_STEP\<class_VisualShaderNodeIntParameter_constant_HINT_RANGE_STEP\>\`
for this to take effect.
:::
:::::::
::::::::
