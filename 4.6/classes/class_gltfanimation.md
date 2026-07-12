::::::::::: document
  ------------- ------
  github_url:   hide
  ------------- ------

:::::::::: {#gltfanimation .section}
[]{#class-gltfanimation}

# GLTFAnimation

**Inherits:** :ref:\`Resource\<class_Resource\>\` **\<**
:ref:\`RefCounted\<class_RefCounted\>\` **\<**
:ref:\`Object\<class_Object\>\`

::: {.contribute .docutils .container}
There is currently no description for this class. Please help us by
[contributing
one](https://contributing.godotengine.org/en/latest/documentation/class_reference.html){.reference
.external}!
:::

::: {#tutorials .classref-introduction-group .section}
## Tutorials

- :doc:\`Runtime file loading and saving
  \<../tutorials/io/runtime_file_loading_and_saving\>\`
:::

::: {#properties .classref-reftable-group .section}
## Properties

  --------------------------------- ---------------------------------------------------------------------- -----------------------------
  :ref:\`bool\<class_bool\>\`       :ref:\`loop\<class_GLTFAnimation_property_loop\>\`                     `false`{.docutils .literal}
  :ref:\`String\<class_String\>\`   :ref:\`original_name\<class_GLTFAnimation_property_original_name\>\`   `""`{.docutils .literal}
  --------------------------------- ---------------------------------------------------------------------- -----------------------------
:::

::: {#methods .classref-reftable-group .section}
## Methods

  ----------------------------------- ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------
  :ref:\`Variant\<class_Variant\>\`   :ref:\`get_additional_data\<class_GLTFAnimation_method_get_additional_data\>\`(extension_name: :ref:\`StringName\<class_StringName\>\`)
  \|void\|                            :ref:\`set_additional_data\<class_GLTFAnimation_method_set_additional_data\>\`(extension_name: :ref:\`StringName\<class_StringName\>\`, additional_data: :ref:\`Variant\<class_Variant\>\`)
  ----------------------------------- ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------
:::

------------------------------------------------------------------------

:::: {#property-descriptions .classref-descriptions-group .section}
## Property Descriptions

:ref:\`bool\<class_bool\>\` **loop** = `false`{.docutils .literal}
:ref:\`🔗\<class_GLTFAnimation_property_loop\>\`

- \|void\| **set_loop**(value: :ref:\`bool\<class_bool\>\`)
- :ref:\`bool\<class_bool\>\` **get_loop**()

::: {.contribute .docutils .container}
There is currently no description for this property. Please help us by
[contributing
one](https://contributing.godotengine.org/en/latest/documentation/class_reference.html){.reference
.external}!
:::

------------------------------------------------------------------------

:ref:\`String\<class_String\>\` **original_name** = `""`{.docutils
.literal} :ref:\`🔗\<class_GLTFAnimation_property_original_name\>\`

- \|void\| **set_original_name**(value: :ref:\`String\<class_String\>\`)
- :ref:\`String\<class_String\>\` **get_original_name**()

The original name of the animation.
::::

------------------------------------------------------------------------

::: {#method-descriptions .classref-descriptions-group .section}
## Method Descriptions

:ref:\`Variant\<class_Variant\>\`
**get_additional_data**(extension_name:
:ref:\`StringName\<class_StringName\>\`)
:ref:\`🔗\<class_GLTFAnimation_method_get_additional_data\>\`

Gets additional arbitrary data in this **GLTFAnimation** instance. This
can be used to keep per-node state data in
:ref:\`GLTFDocumentExtension\<class_GLTFDocumentExtension\>\` classes,
which is important because they are stateless.

The argument should be the
:ref:\`GLTFDocumentExtension\<class_GLTFDocumentExtension\>\` name (does
not have to match the extension name in the glTF file), and the return
value can be anything you set. If nothing was set, the return value is
`null`{.docutils .literal}.

------------------------------------------------------------------------

\|void\| **set_additional_data**(extension_name:
:ref:\`StringName\<class_StringName\>\`, additional_data:
:ref:\`Variant\<class_Variant\>\`)
:ref:\`🔗\<class_GLTFAnimation_method_set_additional_data\>\`

Sets additional arbitrary data in this **GLTFAnimation** instance. This
can be used to keep per-node state data in
:ref:\`GLTFDocumentExtension\<class_GLTFDocumentExtension\>\` classes,
which is important because they are stateless.

The first argument should be the
:ref:\`GLTFDocumentExtension\<class_GLTFDocumentExtension\>\` name (does
not have to match the extension name in the glTF file), and the second
argument can be anything you want.
:::
::::::::::
:::::::::::
