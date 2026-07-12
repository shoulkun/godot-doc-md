github_url
:   hide

# RDTextureFormat {#class_RDTextureFormat}

**Inherits:** [RefCounted](#class_RefCounted) **\<** [Object](#class_Object)

Texture format (used by [RenderingDevice](#class_RenderingDevice)).

## Description

This object is used by [RenderingDevice](#class_RenderingDevice).

## Properties

## Methods

------------------------------------------------------------------------

## Property Descriptions

::: {#class_RDTextureFormat_property_array_layers}
:::

[int](#class_int) **array_layers** = `1` [🔗](#class_RDTextureFormat_property_array_layers)

- void (No return value.) **set_array_layers**(value: [int](#class_int))
- [int](#class_int) **get_array_layers**()

The number of layers in the texture. Only relevant for 2D texture arrays.

------------------------------------------------------------------------

::: {#class_RDTextureFormat_property_depth}
:::

[int](#class_int) **depth** = `1` [🔗](#class_RDTextureFormat_property_depth)

- void (No return value.) **set_depth**(value: [int](#class_int))
- [int](#class_int) **get_depth**()

The texture\'s depth (in pixels). This is always `1` for 2D textures.

------------------------------------------------------------------------

::: {#class_RDTextureFormat_property_format}
:::

[DataFormat](#enum_RenderingDevice_DataFormat) **format** = `8` [🔗](#class_RDTextureFormat_property_format)

- void (No return value.) **set_format**(value: [DataFormat](#enum_RenderingDevice_DataFormat))
- [DataFormat](#enum_RenderingDevice_DataFormat) **get_format**()

The texture\'s pixel data format.

------------------------------------------------------------------------

::: {#class_RDTextureFormat_property_height}
:::

[int](#class_int) **height** = `1` [🔗](#class_RDTextureFormat_property_height)

- void (No return value.) **set_height**(value: [int](#class_int))
- [int](#class_int) **get_height**()

The texture\'s height (in pixels).

------------------------------------------------------------------------

::: {#class_RDTextureFormat_property_is_discardable}
:::

[bool](#class_bool) **is_discardable** = `false` [🔗](#class_RDTextureFormat_property_is_discardable)

- void (No return value.) **set_is_discardable**(value: [bool](#class_bool))
- [bool](#class_bool) **get_is_discardable**()

If a texture is discardable, its contents do not need to be preserved between frames. This flag is only relevant when the texture is used as target in a draw list.

This information is used by [RenderingDevice](#class_RenderingDevice) to figure out if a texture\'s contents can be discarded, eliminating unnecessary writes to memory and boosting performance.

------------------------------------------------------------------------

::: {#class_RDTextureFormat_property_is_resolve_buffer}
:::

[bool](#class_bool) **is_resolve_buffer** = `false` [🔗](#class_RDTextureFormat_property_is_resolve_buffer)

- void (No return value.) **set_is_resolve_buffer**(value: [bool](#class_bool))
- [bool](#class_bool) **get_is_resolve_buffer**()

The texture will be used as the destination of a resolve operation.

------------------------------------------------------------------------

::: {#class_RDTextureFormat_property_mipmaps}
:::

[int](#class_int) **mipmaps** = `1` [🔗](#class_RDTextureFormat_property_mipmaps)

- void (No return value.) **set_mipmaps**(value: [int](#class_int))
- [int](#class_int) **get_mipmaps**()

The number of mipmaps available in the texture.

------------------------------------------------------------------------

::: {#class_RDTextureFormat_property_samples}
:::

[TextureSamples](#enum_RenderingDevice_TextureSamples) **samples** = `0` [🔗](#class_RDTextureFormat_property_samples)

- void (No return value.) **set_samples**(value: [TextureSamples](#enum_RenderingDevice_TextureSamples))
- [TextureSamples](#enum_RenderingDevice_TextureSamples) **get_samples**()

The number of samples used when sampling the texture.

------------------------------------------------------------------------

::: {#class_RDTextureFormat_property_texture_type}
:::

[TextureType](#enum_RenderingDevice_TextureType) **texture_type** = `1` [🔗](#class_RDTextureFormat_property_texture_type)

- void (No return value.) **set_texture_type**(value: [TextureType](#enum_RenderingDevice_TextureType))
- [TextureType](#enum_RenderingDevice_TextureType) **get_texture_type**()

The texture type.

------------------------------------------------------------------------

::: {#class_RDTextureFormat_property_usage_bits}
:::

BitField (This value is an integer composed as a bitmask of the following flags.)\[[TextureUsageBits](#enum_RenderingDevice_TextureUsageBits)\] **usage_bits** = `0` [🔗](#class_RDTextureFormat_property_usage_bits)

- void (No return value.) **set_usage_bits**(value: BitField (This value is an integer composed as a bitmask of the following flags.)\[[TextureUsageBits](#enum_RenderingDevice_TextureUsageBits)\])
- BitField (This value is an integer composed as a bitmask of the following flags.)\[[TextureUsageBits](#enum_RenderingDevice_TextureUsageBits)\] **get_usage_bits**()

The texture\'s usage bits, which determine what can be done using the texture.

------------------------------------------------------------------------

::: {#class_RDTextureFormat_property_width}
:::

[int](#class_int) **width** = `1` [🔗](#class_RDTextureFormat_property_width)

- void (No return value.) **set_width**(value: [int](#class_int))
- [int](#class_int) **get_width**()

The texture\'s width (in pixels).

------------------------------------------------------------------------

## Method Descriptions

::: {#class_RDTextureFormat_method_add_shareable_format}
:::

void (No return value.) **add_shareable_format**(format: [DataFormat](#enum_RenderingDevice_DataFormat)) [🔗](#class_RDTextureFormat_method_add_shareable_format)

Adds `format` as a valid format for the corresponding [RDTextureView](#class_RDTextureView)\'s [RDTextureView.format_override](#class_RDTextureView_property_format_override) property. If any format is added as shareable, then the main [format](#class_RDTextureFormat_property_format) must also be added.

------------------------------------------------------------------------

::: {#class_RDTextureFormat_method_remove_shareable_format}
:::

void (No return value.) **remove_shareable_format**(format: [DataFormat](#enum_RenderingDevice_DataFormat)) [🔗](#class_RDTextureFormat_method_remove_shareable_format)

Removes `format` from the list of valid formats that the corresponding [RDTextureView](#class_RDTextureView)\'s [RDTextureView.format_override](#class_RDTextureView_property_format_override) property can be set to.
