github_url
:   hide

# RDTextureView {#class_RDTextureView}

**Inherits:** [RefCounted](#class_RefCounted) **\<** [Object](#class_Object)

Texture view (used by [RenderingDevice](#class_RenderingDevice)).

## Description

This object is used by [RenderingDevice](#class_RenderingDevice).

## Properties

------------------------------------------------------------------------

## Property Descriptions

::: {#class_RDTextureView_property_format_override}
:::

[DataFormat](#enum_RenderingDevice_DataFormat) **format_override** = `232` [🔗](#class_RDTextureView_property_format_override)

- void (No return value.) **set_format_override**(value: [DataFormat](#enum_RenderingDevice_DataFormat))
- [DataFormat](#enum_RenderingDevice_DataFormat) **get_format_override**()

Optional override for the data format to return sampled values in. The corresponding [RDTextureFormat](#class_RDTextureFormat) must have had this added as a shareable format. The default value of [RenderingDevice.DATA_FORMAT_MAX](#class_RenderingDevice_constant_DATA_FORMAT_MAX) does not override the format.

------------------------------------------------------------------------

::: {#class_RDTextureView_property_swizzle_a}
:::

[TextureSwizzle](#enum_RenderingDevice_TextureSwizzle) **swizzle_a** = `6` [🔗](#class_RDTextureView_property_swizzle_a)

- void (No return value.) **set_swizzle_a**(value: [TextureSwizzle](#enum_RenderingDevice_TextureSwizzle))
- [TextureSwizzle](#enum_RenderingDevice_TextureSwizzle) **get_swizzle_a**()

The channel to sample when sampling the alpha channel.

------------------------------------------------------------------------

::: {#class_RDTextureView_property_swizzle_b}
:::

[TextureSwizzle](#enum_RenderingDevice_TextureSwizzle) **swizzle_b** = `5` [🔗](#class_RDTextureView_property_swizzle_b)

- void (No return value.) **set_swizzle_b**(value: [TextureSwizzle](#enum_RenderingDevice_TextureSwizzle))
- [TextureSwizzle](#enum_RenderingDevice_TextureSwizzle) **get_swizzle_b**()

The channel to sample when sampling the blue color channel.

------------------------------------------------------------------------

::: {#class_RDTextureView_property_swizzle_g}
:::

[TextureSwizzle](#enum_RenderingDevice_TextureSwizzle) **swizzle_g** = `4` [🔗](#class_RDTextureView_property_swizzle_g)

- void (No return value.) **set_swizzle_g**(value: [TextureSwizzle](#enum_RenderingDevice_TextureSwizzle))
- [TextureSwizzle](#enum_RenderingDevice_TextureSwizzle) **get_swizzle_g**()

The channel to sample when sampling the green color channel.

------------------------------------------------------------------------

::: {#class_RDTextureView_property_swizzle_r}
:::

[TextureSwizzle](#enum_RenderingDevice_TextureSwizzle) **swizzle_r** = `3` [🔗](#class_RDTextureView_property_swizzle_r)

- void (No return value.) **set_swizzle_r**(value: [TextureSwizzle](#enum_RenderingDevice_TextureSwizzle))
- [TextureSwizzle](#enum_RenderingDevice_TextureSwizzle) **get_swizzle_r**()

The channel to sample when sampling the red color channel.
