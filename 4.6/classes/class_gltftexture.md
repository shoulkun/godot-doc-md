::::::: document
  ------------- ------
  github_url:   hide
  ------------- ------

:::::: {#gltftexture .section}
[]{#class-gltftexture}

# GLTFTexture

**Inherits:** :ref:\`Resource\<class_Resource\>\` **\<**
:ref:\`RefCounted\<class_RefCounted\>\` **\<**
:ref:\`Object\<class_Object\>\`

GLTFTexture represents a texture in a glTF file.

::: {#tutorials .classref-introduction-group .section}
## Tutorials

- :doc:\`Runtime file loading and saving
  \<../tutorials/io/runtime_file_loading_and_saving\>\`
:::

::: {#properties .classref-reftable-group .section}
## Properties

  --------------------------- ------------------------------------------------------------ ----------------------------------
  :ref:\`int\<class_int\>\`   :ref:\`sampler\<class_GLTFTexture_property_sampler\>\`       [`-1`{.docutils .literal}](.pre)
  :ref:\`int\<class_int\>\`   :ref:\`src_image\<class_GLTFTexture_property_src_image\>\`   [`-1`{.docutils .literal}](.pre)
  --------------------------- ------------------------------------------------------------ ----------------------------------
:::

------------------------------------------------------------------------

::: {#property-descriptions .classref-descriptions-group .section}
## Property Descriptions

:ref:\`int\<class_int\>\` **sampler** = [`-1`{.docutils .literal}](.pre)
:ref:\`🔗\<class_GLTFTexture_property_sampler\>\`

- \|void\| **set_sampler**(value: :ref:\`int\<class_int\>\`)
- :ref:\`int\<class_int\>\` **get_sampler**()

ID of the texture sampler to use when sampling the image. If -1, then
the default texture sampler is used (linear filtering, and repeat
wrapping in both axes).

------------------------------------------------------------------------

:ref:\`int\<class_int\>\` **src_image** = [`-1`{.docutils
.literal}](.pre) :ref:\`🔗\<class_GLTFTexture_property_src_image\>\`

- \|void\| **set_src_image**(value: :ref:\`int\<class_int\>\`)
- :ref:\`int\<class_int\>\` **get_src_image**()

The index of the image associated with this texture, see
:ref:\`GLTFState.get_images()\<class_GLTFState_method_get_images\>\`. If
-1, then this texture does not have an image assigned.
:::
::::::
:::::::
