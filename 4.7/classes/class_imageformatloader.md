github_url
:   hide

# ImageFormatLoader {#class_ImageFormatLoader}

**Inherits:** [RefCounted](#class_RefCounted) **\<** [Object](#class_Object)

**Inherited By:** [ImageFormatLoaderExtension](#class_ImageFormatLoaderExtension)

Base class to add support for specific image formats.

## Description

The engine supports multiple image formats out of the box (PNG, SVG, JPEG, WebP to name a few), but you can choose to implement support for additional image formats by extending [ImageFormatLoaderExtension](#class_ImageFormatLoaderExtension).

------------------------------------------------------------------------

## Enumerations

::: {#enum_ImageFormatLoader_LoaderFlags}
:::

flags **LoaderFlags**: [🔗](#enum_ImageFormatLoader_LoaderFlags)

::: {#class_ImageFormatLoader_constant_FLAG_NONE}
:::

[LoaderFlags](#enum_ImageFormatLoader_LoaderFlags) **FLAG_NONE** = `0`

Default loading behavior. No processing is applied to the image.

::: {#class_ImageFormatLoader_constant_FLAG_FORCE_LINEAR}
:::

[LoaderFlags](#enum_ImageFormatLoader_LoaderFlags) **FLAG_FORCE_LINEAR** = `1`

If set, the image is converted from sRGB to linear encoding.

::: {#class_ImageFormatLoader_constant_FLAG_CONVERT_COLORS}
:::

[LoaderFlags](#enum_ImageFormatLoader_LoaderFlags) **FLAG_CONVERT_COLORS** = `2`

If set, a predefined color map is applied to the image. Used when [ResourceImporterTexture.editor/convert_colors_with_editor_theme](#class_ResourceImporterTexture_property_editor/convert_colors_with_editor_theme) is `true`.
