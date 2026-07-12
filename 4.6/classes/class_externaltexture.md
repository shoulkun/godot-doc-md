::::::::: document
  ------------- ------
  github_url:   hide
  ------------- ------

:::::::: {#externaltexture .section}
[]{#class-externaltexture}

# ExternalTexture

**Inherits:** :ref:\`Texture2D\<class_Texture2D\>\` **\<**
:ref:\`Texture\<class_Texture\>\` **\<**
:ref:\`Resource\<class_Resource\>\` **\<**
:ref:\`RefCounted\<class_RefCounted\>\` **\<**
:ref:\`Object\<class_Object\>\`

Texture which displays the content of an external buffer.

::: {#description .classref-introduction-group .section}
## Description

Displays the content of an external buffer provided by the platform.

Requires the
[OES_EGL_image_external](https://registry.khronos.org/OpenGL/extensions/OES/OES_EGL_image_external.txt){.reference
.external} extension (OpenGL) or
[VK_ANDROID_external_memory_android_hardware_buffer](https://registry.khronos.org/vulkan/specs/1.1-extensions/html/vkspec.html#VK_ANDROID_external_memory_android_hardware_buffer){.reference
.external} extension (Vulkan).

**Note:** This is currently only supported in Android builds.
:::

::: {#properties .classref-reftable-group .section}
## Properties

  ----------------------------------- ------------------------------------------------------ --------------------------------------------------------------------------------------------------------------
  :ref:\`bool\<class_bool\>\`         resource_local_to_scene                                `false`{.docutils .literal} (overrides :ref:\`Resource\<class_Resource_property_resource_local_to_scene\>\`)
  :ref:\`Vector2\<class_Vector2\>\`   :ref:\`size\<class_ExternalTexture_property_size\>\`   `Vector2(256, 256)`{.docutils .literal}
  ----------------------------------- ------------------------------------------------------ --------------------------------------------------------------------------------------------------------------
:::

::: {#methods .classref-reftable-group .section}
## Methods

  --------------------------- ---------------------------------------------------------------------------------------------------------------------------------------
  :ref:\`int\<class_int\>\`   :ref:\`get_external_texture_id\<class_ExternalTexture_method_get_external_texture_id\>\`() \|const\|
  \|void\|                    :ref:\`set_external_buffer_id\<class_ExternalTexture_method_set_external_buffer_id\>\`(external_buffer_id: :ref:\`int\<class_int\>\`)
  --------------------------- ---------------------------------------------------------------------------------------------------------------------------------------
:::

------------------------------------------------------------------------

::: {#property-descriptions .classref-descriptions-group .section}
## Property Descriptions

:ref:\`Vector2\<class_Vector2\>\` **size** =
`Vector2(256, 256)`{.docutils .literal}
:ref:\`🔗\<class_ExternalTexture_property_size\>\`

- \|void\| **set_size**(value: :ref:\`Vector2\<class_Vector2\>\`)
- :ref:\`Vector2\<class_Vector2\>\` **get_size**()

External texture size.
:::

------------------------------------------------------------------------

::: {#method-descriptions .classref-descriptions-group .section}
## Method Descriptions

:ref:\`int\<class_int\>\` **get_external_texture_id**() \|const\|
:ref:\`🔗\<class_ExternalTexture_method_get_external_texture_id\>\`

Returns the external texture ID.

Depending on your use case, you may need to pass this to platform APIs,
for example, when creating an
`android.graphics.SurfaceTexture`{.docutils .literal} on Android.

------------------------------------------------------------------------

\|void\| **set_external_buffer_id**(external_buffer_id:
:ref:\`int\<class_int\>\`)
:ref:\`🔗\<class_ExternalTexture_method_set_external_buffer_id\>\`

Sets the external buffer ID.

Depending on your use case, you may need to call this with data received
from a platform API, for example,
`SurfaceTexture.getHardwareBuffer()`{.docutils .literal} on Android.
:::
::::::::
:::::::::
