::::::: document
  ------------- ------
  github_url:   hide
  ------------- ------

:::::: {#meshtexture .section}
[]{#class-meshtexture}

# MeshTexture

**Inherits:** :ref:\`Texture2D\<class_Texture2D\>\` **\<**
:ref:\`Texture\<class_Texture\>\` **\<**
:ref:\`Resource\<class_Resource\>\` **\<**
:ref:\`RefCounted\<class_RefCounted\>\` **\<**
:ref:\`Object\<class_Object\>\`

Simple texture that uses a mesh to draw itself.

::: {#description .classref-introduction-group .section}
## Description

Simple texture that uses a mesh to draw itself. It\'s limited because
flags can\'t be changed and region drawing is not supported.
:::

::: {#properties .classref-reftable-group .section}
## Properties

  --------------------------------------- ------------------------------------------------------------------ --------------------------------------------------------------------------------------------------------------
  :ref:\`Texture2D\<class_Texture2D\>\`   :ref:\`base_texture\<class_MeshTexture_property_base_texture\>\`    
  :ref:\`Vector2\<class_Vector2\>\`       :ref:\`image_size\<class_MeshTexture_property_image_size\>\`       `Vector2(0, 0)`{.docutils .literal}
  :ref:\`Mesh\<class_Mesh\>\`             :ref:\`mesh\<class_MeshTexture_property_mesh\>\`                    
  :ref:\`bool\<class_bool\>\`             resource_local_to_scene                                            `false`{.docutils .literal} (overrides :ref:\`Resource\<class_Resource_property_resource_local_to_scene\>\`)
  --------------------------------------- ------------------------------------------------------------------ --------------------------------------------------------------------------------------------------------------
:::

------------------------------------------------------------------------

::: {#property-descriptions .classref-descriptions-group .section}
## Property Descriptions

:ref:\`Texture2D\<class_Texture2D\>\` **base_texture**
:ref:\`🔗\<class_MeshTexture_property_base_texture\>\`

- \|void\| **set_base_texture**(value:
  :ref:\`Texture2D\<class_Texture2D\>\`)
- :ref:\`Texture2D\<class_Texture2D\>\` **get_base_texture**()

Sets the base texture that the Mesh will use to draw.

------------------------------------------------------------------------

:ref:\`Vector2\<class_Vector2\>\` **image_size** =
`Vector2(0, 0)`{.docutils .literal}
:ref:\`🔗\<class_MeshTexture_property_image_size\>\`

- \|void\| **set_image_size**(value: :ref:\`Vector2\<class_Vector2\>\`)
- :ref:\`Vector2\<class_Vector2\>\` **get_image_size**()

Sets the size of the image, needed for reference.

------------------------------------------------------------------------

:ref:\`Mesh\<class_Mesh\>\` **mesh**
:ref:\`🔗\<class_MeshTexture_property_mesh\>\`

- \|void\| **set_mesh**(value: :ref:\`Mesh\<class_Mesh\>\`)
- :ref:\`Mesh\<class_Mesh\>\` **get_mesh**()

Sets the mesh used to draw. It must be a mesh using 2D vertices.
:::
::::::
:::::::
