:::::::: document
  ------------- ------
  github_url:   hide
  ------------- ------

::::::: {#gltfspecgloss .section}
[]{#class-gltfspecgloss}

# GLTFSpecGloss

**Inherits:** :ref:\`Resource\<class_Resource\>\` **\<**
:ref:\`RefCounted\<class_RefCounted\>\` **\<**
:ref:\`Object\<class_Object\>\`

Archived glTF extension for specular/glossy materials.

::: {#description .classref-introduction-group .section}
## Description

KHR_materials_pbrSpecularGlossiness is an archived glTF extension. This
means that it is deprecated and not recommended for new files. However,
it is still supported for loading old files.
:::

::: {#tutorials .classref-introduction-group .section}
## Tutorials

- :doc:\`Runtime file loading and saving
  \<../tutorials/io/runtime_file_loading_and_saving\>\`
- [KHR_materials_pbrSpecularGlossiness glTF extension
  spec](https://github.com/KhronosGroup/glTF/blob/main/extensions/2.0/Archived/KHR_materials_pbrSpecularGlossiness){.reference
  .external}
:::

::: {#properties .classref-reftable-group .section}
## Properties

  ------------------------------- -------------------------------------------------------------------------- -----------------------------------------
  :ref:\`Color\<class_Color\>\`   :ref:\`diffuse_factor\<class_GLTFSpecGloss_property_diffuse_factor\>\`     `Color(1, 1, 1, 1)`{.docutils .literal}
  :ref:\`Image\<class_Image\>\`   :ref:\`diffuse_img\<class_GLTFSpecGloss_property_diffuse_img\>\`            
  :ref:\`float\<class_float\>\`   :ref:\`gloss_factor\<class_GLTFSpecGloss_property_gloss_factor\>\`         `1.0`{.docutils .literal}
  :ref:\`Image\<class_Image\>\`   :ref:\`spec_gloss_img\<class_GLTFSpecGloss_property_spec_gloss_img\>\`      
  :ref:\`Color\<class_Color\>\`   :ref:\`specular_factor\<class_GLTFSpecGloss_property_specular_factor\>\`   `Color(1, 1, 1, 1)`{.docutils .literal}
  ------------------------------- -------------------------------------------------------------------------- -----------------------------------------
:::

------------------------------------------------------------------------

::: {#property-descriptions .classref-descriptions-group .section}
## Property Descriptions

:ref:\`Color\<class_Color\>\` **diffuse_factor** =
`Color(1, 1, 1, 1)`{.docutils .literal}
:ref:\`🔗\<class_GLTFSpecGloss_property_diffuse_factor\>\`

- \|void\| **set_diffuse_factor**(value: :ref:\`Color\<class_Color\>\`)
- :ref:\`Color\<class_Color\>\` **get_diffuse_factor**()

The reflected diffuse factor of the material.

------------------------------------------------------------------------

:ref:\`Image\<class_Image\>\` **diffuse_img**
:ref:\`🔗\<class_GLTFSpecGloss_property_diffuse_img\>\`

- \|void\| **set_diffuse_img**(value: :ref:\`Image\<class_Image\>\`)
- :ref:\`Image\<class_Image\>\` **get_diffuse_img**()

The diffuse texture.

------------------------------------------------------------------------

:ref:\`float\<class_float\>\` **gloss_factor** = `1.0`{.docutils
.literal} :ref:\`🔗\<class_GLTFSpecGloss_property_gloss_factor\>\`

- \|void\| **set_gloss_factor**(value: :ref:\`float\<class_float\>\`)
- :ref:\`float\<class_float\>\` **get_gloss_factor**()

The glossiness or smoothness of the material.

------------------------------------------------------------------------

:ref:\`Image\<class_Image\>\` **spec_gloss_img**
:ref:\`🔗\<class_GLTFSpecGloss_property_spec_gloss_img\>\`

- \|void\| **set_spec_gloss_img**(value: :ref:\`Image\<class_Image\>\`)
- :ref:\`Image\<class_Image\>\` **get_spec_gloss_img**()

The specular-glossiness texture.

------------------------------------------------------------------------

:ref:\`Color\<class_Color\>\` **specular_factor** =
`Color(1, 1, 1, 1)`{.docutils .literal}
:ref:\`🔗\<class_GLTFSpecGloss_property_specular_factor\>\`

- \|void\| **set_specular_factor**(value: :ref:\`Color\<class_Color\>\`)
- :ref:\`Color\<class_Color\>\` **get_specular_factor**()

The specular RGB color of the material. The alpha channel is unused.
:::
:::::::
::::::::
