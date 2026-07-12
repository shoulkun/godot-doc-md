:::::::: document
  ------------- ------
  github_url:   hide
  ------------- ------

::::::: {#visualshadernodecolorfunc .section}
[]{#class-visualshadernodecolorfunc}

# VisualShaderNodeColorFunc

**Inherits:** :ref:\`VisualShaderNode\<class_VisualShaderNode\>\` **\<**
:ref:\`Resource\<class_Resource\>\` **\<**
:ref:\`RefCounted\<class_RefCounted\>\` **\<**
:ref:\`Object\<class_Object\>\`

A :ref:\`Color\<class_Color\>\` function to be used within the visual
shader graph.

::: {#description .classref-introduction-group .section}
## Description

Accept a :ref:\`Color\<class_Color\>\` to the input port and transform
it according to
:ref:\`function\<class_VisualShaderNodeColorFunc_property_function\>\`.
:::

::: {#properties .classref-reftable-group .section}
## Properties

  -------------------------------------------------------------- ------------------------------------------------------------------------ -------------------------
  :ref:\`Function\<enum_VisualShaderNodeColorFunc_Function\>\`   :ref:\`function\<class_VisualShaderNodeColorFunc_property_function\>\`   `0`{.docutils .literal}
  -------------------------------------------------------------- ------------------------------------------------------------------------ -------------------------
:::

------------------------------------------------------------------------

::: {#enumerations .classref-descriptions-group .section}
## Enumerations

enum **Function**:
:ref:\`🔗\<enum_VisualShaderNodeColorFunc_Function\>\`

:ref:\`Function\<enum_VisualShaderNodeColorFunc_Function\>\`
**FUNC_GRAYSCALE** = `0`{.docutils .literal}

Converts the color to grayscale using the following formula:

``` literal-block

vec3 c = input;
float max1 = max(c.r, c.g);
float max2 = max(max1, c.b);
float max3 = max(max1, max2);
return vec3(max3, max3, max3);
```

:ref:\`Function\<enum_VisualShaderNodeColorFunc_Function\>\`
**FUNC_HSV2RGB** = `1`{.docutils .literal}

Converts HSV vector to RGB equivalent.

:ref:\`Function\<enum_VisualShaderNodeColorFunc_Function\>\`
**FUNC_RGB2HSV** = `2`{.docutils .literal}

Converts RGB vector to HSV equivalent.

:ref:\`Function\<enum_VisualShaderNodeColorFunc_Function\>\`
**FUNC_SEPIA** = `3`{.docutils .literal}

Applies sepia tone effect using the following formula:

``` literal-block

vec3 c = input;
float r = (c.r * 0.393) + (c.g * 0.769) + (c.b * 0.189);
float g = (c.r * 0.349) + (c.g * 0.686) + (c.b * 0.168);
float b = (c.r * 0.272) + (c.g * 0.534) + (c.b * 0.131);
return vec3(r, g, b);
```

:ref:\`Function\<enum_VisualShaderNodeColorFunc_Function\>\`
**FUNC_LINEAR_TO_SRGB** = `4`{.docutils .literal}

Converts color from linear encoding to nonlinear sRGB encoding using the
following formula:

``` literal-block

vec3 c = clamp(c, vec3(0.0), vec3(1.0));
const vec3 a = vec3(0.055f);
return mix((vec3(1.0f) + a) * pow(c.rgb, vec3(1.0f / 2.4f)) - a, 12.92f * c.rgb, lessThan(c.rgb, vec3(0.0031308f)));
```

The Compatibility renderer uses a simpler formula:

``` literal-block

vec3 c = input;
return max(vec3(1.055) * pow(c, vec3(0.416666667)) - vec3(0.055), vec3(0.0));
```

:ref:\`Function\<enum_VisualShaderNodeColorFunc_Function\>\`
**FUNC_SRGB_TO_LINEAR** = `5`{.docutils .literal}

Converts color from nonlinear sRGB encoding to linear encoding using the
following formula:

``` literal-block

vec3 c = input;
return mix(pow((c.rgb + vec3(0.055)) * (1.0 / (1.0 + 0.055)), vec3(2.4)), c.rgb * (1.0 / 12.92), lessThan(c.rgb, vec3(0.04045)));
```

The Compatibility renderer uses a simpler formula:

``` literal-block

vec3 c = input;
return c * (c * (c * 0.305306011 + 0.682171111) + 0.012522878);
```

:ref:\`Function\<enum_VisualShaderNodeColorFunc_Function\>\`
**FUNC_MAX** = `6`{.docutils .literal}

Represents the size of the
:ref:\`Function\<enum_VisualShaderNodeColorFunc_Function\>\` enum.
:::

------------------------------------------------------------------------

::: {#property-descriptions .classref-descriptions-group .section}
## Property Descriptions

:ref:\`Function\<enum_VisualShaderNodeColorFunc_Function\>\`
**function** = `0`{.docutils .literal}
:ref:\`🔗\<class_VisualShaderNodeColorFunc_property_function\>\`

- \|void\| **set_function**(value:
  :ref:\`Function\<enum_VisualShaderNodeColorFunc_Function\>\`)
- :ref:\`Function\<enum_VisualShaderNodeColorFunc_Function\>\`
  **get_function**()

A function to be applied to the input color.
:::
:::::::
::::::::
