:::::::: document
  ------------- ------
  github_url:   hide
  ------------- ------

::::::: {#visualshadernodecolorop .section}
[]{#class-visualshadernodecolorop}

# VisualShaderNodeColorOp

**Inherits:** :ref:\`VisualShaderNode\<class_VisualShaderNode\>\` **\<**
:ref:\`Resource\<class_Resource\>\` **\<**
:ref:\`RefCounted\<class_RefCounted\>\` **\<**
:ref:\`Object\<class_Object\>\`

A :ref:\`Color\<class_Color\>\` operator to be used within the visual
shader graph.

::: {#description .classref-introduction-group .section}
## Description

Applies
:ref:\`operator\<class_VisualShaderNodeColorOp_property_operator\>\` to
two color inputs.
:::

::: {#properties .classref-reftable-group .section}
## Properties

  ------------------------------------------------------------ ---------------------------------------------------------------------- -------------------------
  :ref:\`Operator\<enum_VisualShaderNodeColorOp_Operator\>\`   :ref:\`operator\<class_VisualShaderNodeColorOp_property_operator\>\`   `0`{.docutils .literal}
  ------------------------------------------------------------ ---------------------------------------------------------------------- -------------------------
:::

------------------------------------------------------------------------

::: {#enumerations .classref-descriptions-group .section}
## Enumerations

enum **Operator**: :ref:\`🔗\<enum_VisualShaderNodeColorOp_Operator\>\`

:ref:\`Operator\<enum_VisualShaderNodeColorOp_Operator\>\` **OP_SCREEN**
= `0`{.docutils .literal}

Produce a screen effect with the following formula:

``` literal-block

result = vec3(1.0) - (vec3(1.0) - a) * (vec3(1.0) - b);
```

:ref:\`Operator\<enum_VisualShaderNodeColorOp_Operator\>\`
**OP_DIFFERENCE** = `1`{.docutils .literal}

Produce a difference effect with the following formula:

``` literal-block

result = abs(a - b);
```

:ref:\`Operator\<enum_VisualShaderNodeColorOp_Operator\>\` **OP_DARKEN**
= `2`{.docutils .literal}

Produce a darken effect with the following formula:

``` literal-block

result = min(a, b);
```

:ref:\`Operator\<enum_VisualShaderNodeColorOp_Operator\>\`
**OP_LIGHTEN** = `3`{.docutils .literal}

Produce a lighten effect with the following formula:

``` literal-block

result = max(a, b);
```

:ref:\`Operator\<enum_VisualShaderNodeColorOp_Operator\>\`
**OP_OVERLAY** = `4`{.docutils .literal}

Produce an overlay effect with the following formula:

``` literal-block

for (int i = 0; i < 3; i++) {
    float base = a[i];
    float blend = b[i];
    if (base < 0.5) {
        result[i] = 2.0 * base * blend;
    } else {
        result[i] = 1.0 - 2.0 * (1.0 - blend) * (1.0 - base);
    }
}
```

:ref:\`Operator\<enum_VisualShaderNodeColorOp_Operator\>\` **OP_DODGE**
= `5`{.docutils .literal}

Produce a dodge effect with the following formula:

``` literal-block

result = a / (vec3(1.0) - b);
```

:ref:\`Operator\<enum_VisualShaderNodeColorOp_Operator\>\` **OP_BURN** =
`6`{.docutils .literal}

Produce a burn effect with the following formula:

``` literal-block

result = vec3(1.0) - (vec3(1.0) - a) / b;
```

:ref:\`Operator\<enum_VisualShaderNodeColorOp_Operator\>\`
**OP_SOFT_LIGHT** = `7`{.docutils .literal}

Produce a soft light effect with the following formula:

``` literal-block

for (int i = 0; i < 3; i++) {
    float base = a[i];
    float blend = b[i];
    if (base < 0.5) {
        result[i] = base * (blend + 0.5);
    } else {
        result[i] = 1.0 - (1.0 - base) * (1.0 - (blend - 0.5));
    }
}
```

:ref:\`Operator\<enum_VisualShaderNodeColorOp_Operator\>\`
**OP_HARD_LIGHT** = `8`{.docutils .literal}

Produce a hard light effect with the following formula:

``` literal-block

for (int i = 0; i < 3; i++) {
    float base = a[i];
    float blend = b[i];
    if (base < 0.5) {
        result[i] = base * (2.0 * blend);
    } else {
        result[i] = 1.0 - (1.0 - base) * (1.0 - 2.0 * (blend - 0.5));
    }
}
```

:ref:\`Operator\<enum_VisualShaderNodeColorOp_Operator\>\` **OP_MAX** =
`9`{.docutils .literal}

Represents the size of the
:ref:\`Operator\<enum_VisualShaderNodeColorOp_Operator\>\` enum.
:::

------------------------------------------------------------------------

::: {#property-descriptions .classref-descriptions-group .section}
## Property Descriptions

:ref:\`Operator\<enum_VisualShaderNodeColorOp_Operator\>\` **operator**
= `0`{.docutils .literal}
:ref:\`🔗\<class_VisualShaderNodeColorOp_property_operator\>\`

- \|void\| **set_operator**(value:
  :ref:\`Operator\<enum_VisualShaderNodeColorOp_Operator\>\`)
- :ref:\`Operator\<enum_VisualShaderNodeColorOp_Operator\>\`
  **get_operator**()

An operator to be applied to the inputs.
:::
:::::::
::::::::
