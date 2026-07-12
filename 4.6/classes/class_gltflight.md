:::::::::::: document
  ------------- ------
  github_url:   hide
  ------------- ------

::::::::::: {#gltflight .section}
[]{#class-gltflight}

# GLTFLight

**Inherits:** :ref:\`Resource\<class_Resource\>\` **\<**
:ref:\`RefCounted\<class_RefCounted\>\` **\<**
:ref:\`Object\<class_Object\>\`

Represents a glTF light.

::: {#description .classref-introduction-group .section}
## Description

Represents a light as defined by the `KHR_lights_punctual`{.docutils
.literal} glTF extension.
:::

::: {#tutorials .classref-introduction-group .section}
## Tutorials

- :doc:\`Runtime file loading and saving
  \<../tutorials/io/runtime_file_loading_and_saving\>\`
- [KHR_lights_punctual glTF extension
  spec](https://github.com/KhronosGroup/glTF/blob/main/extensions/2.0/Khronos/KHR_lights_punctual){.reference
  .external}
:::

::: {#properties .classref-reftable-group .section}
## Properties

  --------------------------------- ------------------------------------------------------------------------ -----------------------------------------
  :ref:\`Color\<class_Color\>\`     :ref:\`color\<class_GLTFLight_property_color\>\`                         `Color(1, 1, 1, 1)`{.docutils .literal}
  :ref:\`float\<class_float\>\`     :ref:\`inner_cone_angle\<class_GLTFLight_property_inner_cone_angle\>\`   `0.0`{.docutils .literal}
  :ref:\`float\<class_float\>\`     :ref:\`intensity\<class_GLTFLight_property_intensity\>\`                 `1.0`{.docutils .literal}
  :ref:\`String\<class_String\>\`   :ref:\`light_type\<class_GLTFLight_property_light_type\>\`               `""`{.docutils .literal}
  :ref:\`float\<class_float\>\`     :ref:\`outer_cone_angle\<class_GLTFLight_property_outer_cone_angle\>\`   `0.7853982`{.docutils .literal}
  :ref:\`float\<class_float\>\`     :ref:\`range\<class_GLTFLight_property_range\>\`                         `inf`{.docutils .literal}
  --------------------------------- ------------------------------------------------------------------------ -----------------------------------------
:::

::: {#methods .classref-reftable-group .section}
## Methods

  ----------------------------------------- -----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------
  :ref:\`GLTFLight\<class_GLTFLight\>\`     :ref:\`from_dictionary\<class_GLTFLight_method_from_dictionary\>\`(dictionary: :ref:\`Dictionary\<class_Dictionary\>\`) \|static\|
  :ref:\`GLTFLight\<class_GLTFLight\>\`     :ref:\`from_node\<class_GLTFLight_method_from_node\>\`(light_node: :ref:\`Light3D\<class_Light3D\>\`) \|static\|
  :ref:\`Variant\<class_Variant\>\`         :ref:\`get_additional_data\<class_GLTFLight_method_get_additional_data\>\`(extension_name: :ref:\`StringName\<class_StringName\>\`)
  \|void\|                                  :ref:\`set_additional_data\<class_GLTFLight_method_set_additional_data\>\`(extension_name: :ref:\`StringName\<class_StringName\>\`, additional_data: :ref:\`Variant\<class_Variant\>\`)
  :ref:\`Dictionary\<class_Dictionary\>\`   :ref:\`to_dictionary\<class_GLTFLight_method_to_dictionary\>\`() \|const\|
  :ref:\`Light3D\<class_Light3D\>\`         :ref:\`to_node\<class_GLTFLight_method_to_node\>\`() \|const\|
  ----------------------------------------- -----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------
:::

------------------------------------------------------------------------

::: {#property-descriptions .classref-descriptions-group .section}
## Property Descriptions

:ref:\`Color\<class_Color\>\` **color** = `Color(1, 1, 1, 1)`{.docutils
.literal} :ref:\`🔗\<class_GLTFLight_property_color\>\`

- \|void\| **set_color**(value: :ref:\`Color\<class_Color\>\`)
- :ref:\`Color\<class_Color\>\` **get_color**()

The :ref:\`Color\<class_Color\>\` of the light in linear space. Defaults
to white. A black color causes the light to have no effect.

This value is linear to match glTF, but will be converted to nonlinear
sRGB when creating a Godot :ref:\`Light3D\<class_Light3D\>\` node upon
import, or converted to linear when exporting a Godot
:ref:\`Light3D\<class_Light3D\>\` to glTF.

------------------------------------------------------------------------

:ref:\`float\<class_float\>\` **inner_cone_angle** = `0.0`{.docutils
.literal} :ref:\`🔗\<class_GLTFLight_property_inner_cone_angle\>\`

- \|void\| **set_inner_cone_angle**(value:
  :ref:\`float\<class_float\>\`)
- :ref:\`float\<class_float\>\` **get_inner_cone_angle**()

The inner angle of the cone in a spotlight. Must be less than or equal
to the outer cone angle.

Within this angle, the light is at full brightness. Between the inner
and outer cone angles, there is a transition from full brightness to
zero brightness. When creating a Godot
:ref:\`SpotLight3D\<class_SpotLight3D\>\`, the ratio between the inner
and outer cone angles is used to calculate the attenuation of the light.

------------------------------------------------------------------------

:ref:\`float\<class_float\>\` **intensity** = `1.0`{.docutils .literal}
:ref:\`🔗\<class_GLTFLight_property_intensity\>\`

- \|void\| **set_intensity**(value: :ref:\`float\<class_float\>\`)
- :ref:\`float\<class_float\>\` **get_intensity**()

The intensity of the light. This is expressed in candelas (lumens per
steradian) for point and spot lights, and lux (lumens per m²) for
directional lights. When creating a Godot light, this value is converted
to a unitless multiplier.

------------------------------------------------------------------------

:ref:\`String\<class_String\>\` **light_type** = `""`{.docutils
.literal} :ref:\`🔗\<class_GLTFLight_property_light_type\>\`

- \|void\| **set_light_type**(value: :ref:\`String\<class_String\>\`)
- :ref:\`String\<class_String\>\` **get_light_type**()

The type of the light. The values accepted by Godot are \"point\",
\"spot\", and \"directional\", which correspond to Godot\'s
:ref:\`OmniLight3D\<class_OmniLight3D\>\`,
:ref:\`SpotLight3D\<class_SpotLight3D\>\`, and
:ref:\`DirectionalLight3D\<class_DirectionalLight3D\>\` respectively.

------------------------------------------------------------------------

:ref:\`float\<class_float\>\` **outer_cone_angle** =
`0.7853982`{.docutils .literal}
:ref:\`🔗\<class_GLTFLight_property_outer_cone_angle\>\`

- \|void\| **set_outer_cone_angle**(value:
  :ref:\`float\<class_float\>\`)
- :ref:\`float\<class_float\>\` **get_outer_cone_angle**()

The outer angle of the cone in a spotlight. Must be greater than or
equal to the inner angle.

At this angle, the light drops off to zero brightness. Between the inner
and outer cone angles, there is a transition from full brightness to
zero brightness. If this angle is a half turn, then the spotlight emits
in all directions. When creating a Godot
:ref:\`SpotLight3D\<class_SpotLight3D\>\`, the outer cone angle is used
as the angle of the spotlight.

------------------------------------------------------------------------

:ref:\`float\<class_float\>\` **range** = `inf`{.docutils .literal}
:ref:\`🔗\<class_GLTFLight_property_range\>\`

- \|void\| **set_range**(value: :ref:\`float\<class_float\>\`)
- :ref:\`float\<class_float\>\` **get_range**()

The range of the light, beyond which the light has no effect. glTF
lights with no range defined behave like physical lights (which have
infinite range). When creating a Godot light, the range is clamped to
`4096.0`{.docutils .literal}.
:::

------------------------------------------------------------------------

::::: {#method-descriptions .classref-descriptions-group .section}
## Method Descriptions

:ref:\`GLTFLight\<class_GLTFLight\>\` **from_dictionary**(dictionary:
:ref:\`Dictionary\<class_Dictionary\>\`) \|static\|
:ref:\`🔗\<class_GLTFLight_method_from_dictionary\>\`

Creates a new GLTFLight instance by parsing the given
:ref:\`Dictionary\<class_Dictionary\>\`.

------------------------------------------------------------------------

:ref:\`GLTFLight\<class_GLTFLight\>\` **from_node**(light_node:
:ref:\`Light3D\<class_Light3D\>\`) \|static\|
:ref:\`🔗\<class_GLTFLight_method_from_node\>\`

Create a new GLTFLight instance from the given Godot
:ref:\`Light3D\<class_Light3D\>\` node.

------------------------------------------------------------------------

:ref:\`Variant\<class_Variant\>\`
**get_additional_data**(extension_name:
:ref:\`StringName\<class_StringName\>\`)
:ref:\`🔗\<class_GLTFLight_method_get_additional_data\>\`

::: {.contribute .docutils .container}
There is currently no description for this method. Please help us by
[contributing
one](https://contributing.godotengine.org/en/latest/documentation/class_reference.html){.reference
.external}!
:::

------------------------------------------------------------------------

\|void\| **set_additional_data**(extension_name:
:ref:\`StringName\<class_StringName\>\`, additional_data:
:ref:\`Variant\<class_Variant\>\`)
:ref:\`🔗\<class_GLTFLight_method_set_additional_data\>\`

::: {.contribute .docutils .container}
There is currently no description for this method. Please help us by
[contributing
one](https://contributing.godotengine.org/en/latest/documentation/class_reference.html){.reference
.external}!
:::

------------------------------------------------------------------------

:ref:\`Dictionary\<class_Dictionary\>\` **to_dictionary**() \|const\|
:ref:\`🔗\<class_GLTFLight_method_to_dictionary\>\`

Serializes this GLTFLight instance into a
:ref:\`Dictionary\<class_Dictionary\>\`.

------------------------------------------------------------------------

:ref:\`Light3D\<class_Light3D\>\` **to_node**() \|const\|
:ref:\`🔗\<class_GLTFLight_method_to_node\>\`

Converts this GLTFLight instance into a Godot
:ref:\`Light3D\<class_Light3D\>\` node.
:::::
:::::::::::
::::::::::::
