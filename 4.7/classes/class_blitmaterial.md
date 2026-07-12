github_url
:   hide

# BlitMaterial {#class_BlitMaterial}

**Inherits:** [Material](#class_Material) **\<** [Resource](#class_Resource) **\<** [RefCounted](#class_RefCounted) **\<** [Object](#class_Object)

A material that processes blit calls to a DrawableTexture.

## Description

A material resource that can be used by DrawableTextures when processing blit calls to draw.

## Properties

------------------------------------------------------------------------

## Enumerations

::: {#enum_BlitMaterial_BlendMode}
:::

enum **BlendMode**: [🔗](#enum_BlitMaterial_BlendMode)

::: {#class_BlitMaterial_constant_BLEND_MODE_MIX}
:::

[BlendMode](#enum_BlitMaterial_BlendMode) **BLEND_MODE_MIX** = `0`

Mix blending mode. Colors are assumed to be independent of the alpha (opacity) value.

::: {#class_BlitMaterial_constant_BLEND_MODE_ADD}
:::

[BlendMode](#enum_BlitMaterial_BlendMode) **BLEND_MODE_ADD** = `1`

Additive blending mode.

::: {#class_BlitMaterial_constant_BLEND_MODE_SUB}
:::

[BlendMode](#enum_BlitMaterial_BlendMode) **BLEND_MODE_SUB** = `2`

Subtractive blending mode.

::: {#class_BlitMaterial_constant_BLEND_MODE_MUL}
:::

[BlendMode](#enum_BlitMaterial_BlendMode) **BLEND_MODE_MUL** = `3`

Multiplicative blending mode.

::: {#class_BlitMaterial_constant_BLEND_MODE_DISABLED}
:::

[BlendMode](#enum_BlitMaterial_BlendMode) **BLEND_MODE_DISABLED** = `4`

No blending mode, direct color copy.

------------------------------------------------------------------------

## Property Descriptions

::: {#class_BlitMaterial_property_blend_mode}
:::

[BlendMode](#enum_BlitMaterial_BlendMode) **blend_mode** = `0` [🔗](#class_BlitMaterial_property_blend_mode)

- void (No return value.) **set_blend_mode**(value: [BlendMode](#enum_BlitMaterial_BlendMode))
- [BlendMode](#enum_BlitMaterial_BlendMode) **get_blend_mode**()

The manner in which the newly blitted texture is blended with the original DrawableTexture.
