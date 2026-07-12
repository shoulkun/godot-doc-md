:::::::: document
  ------------- ------
  github_url:   hide
  ------------- ------

::::::: {#viewporttexture .section}
[]{#class-viewporttexture}

# ViewportTexture

**Inherits:** :ref:\`Texture2D\<class_Texture2D\>\` **\<**
:ref:\`Texture\<class_Texture\>\` **\<**
:ref:\`Resource\<class_Resource\>\` **\<**
:ref:\`RefCounted\<class_RefCounted\>\` **\<**
:ref:\`Object\<class_Object\>\`

Provides the content of a :ref:\`Viewport\<class_Viewport\>\` as a
dynamic texture.

::: {#description .classref-introduction-group .section}
## Description

A **ViewportTexture** provides the content of a
:ref:\`Viewport\<class_Viewport\>\` as a dynamic
:ref:\`Texture2D\<class_Texture2D\>\`. This can be used to combine the
rendering of :ref:\`Control\<class_Control\>\`,
:ref:\`Node2D\<class_Node2D\>\` and :ref:\`Node3D\<class_Node3D\>\`
nodes. For example, you can use this texture to display a 3D scene
inside a :ref:\`TextureRect\<class_TextureRect\>\`, or a 2D overlay in a
:ref:\`Sprite3D\<class_Sprite3D\>\`.

To get a **ViewportTexture** in code, use the
:ref:\`Viewport.get_texture()\<class_Viewport_method_get_texture\>\`
method on the target viewport.

**Note:** A **ViewportTexture** is always local to its scene (see
:ref:\`Resource.resource_local_to_scene\<class_Resource_property_resource_local_to_scene\>\`).
If the scene root is not ready, it may return incorrect data (see
:ref:\`Node.ready\<class_Node_signal_ready\>\`).

**Note:** Instantiating scenes containing a high-resolution
**ViewportTexture** may cause noticeable stutter.

**Note:** When using a :ref:\`Viewport\<class_Viewport\>\` with
:ref:\`Viewport.use_hdr_2d\<class_Viewport_property_use_hdr_2d\>\` set
to `true`{.docutils .literal}, the returned texture will be an HDR image
that uses linear encoding. This may look darker than normal when
displayed directly on screen. To convert to nonlinear sRGB encoding, you
can do the following:

``` literal-block

img.convert(Image.FORMAT_RGBA8)
img.linear_to_srgb()
```

**Note:** Some nodes such as :ref:\`Decal\<class_Decal\>\`,
:ref:\`Light3D\<class_Light3D\>\`, and
:ref:\`PointLight2D\<class_PointLight2D\>\` do not support using
**ViewportTexture** directly. To use texture data from a
**ViewportTexture** in these nodes, you need to create an
:ref:\`ImageTexture\<class_ImageTexture\>\` by calling
:ref:\`Texture2D.get_image()\<class_Texture2D_method_get_image\>\` on
the **ViewportTexture** and passing the result to
:ref:\`ImageTexture.create_from_image()\<class_ImageTexture_method_create_from_image\>\`.
This conversion is a slow operation, so it should not be performed every
frame.
:::

::: {#tutorials .classref-introduction-group .section}
## Tutorials

- [GUI in 3D Viewport
  Demo](https://godotengine.org/asset-library/asset/2807){.reference
  .external}
- [3D in 2D Viewport
  Demo](https://godotengine.org/asset-library/asset/2804){.reference
  .external}
- [2D in 3D Viewport
  Demo](https://godotengine.org/asset-library/asset/2803){.reference
  .external}
- [3D Resolution Scaling
  Demo](https://godotengine.org/asset-library/asset/2805){.reference
  .external}
:::

::: {#properties .classref-reftable-group .section}
## Properties

  ------------------------------------- ------------------------------------------------------------------------ --------------------------------------------
  :ref:\`NodePath\<class_NodePath\>\`   :ref:\`viewport_path\<class_ViewportTexture_property_viewport_path\>\`   [`NodePath("")`{.docutils .literal}](.pre)
  ------------------------------------- ------------------------------------------------------------------------ --------------------------------------------
:::

------------------------------------------------------------------------

::: {#property-descriptions .classref-descriptions-group .section}
## Property Descriptions

:ref:\`NodePath\<class_NodePath\>\` **viewport_path** =
[`NodePath("")`{.docutils .literal}](.pre)
:ref:\`🔗\<class_ViewportTexture_property_viewport_path\>\`

- \|void\| **set_viewport_path_in_scene**(value:
  :ref:\`NodePath\<class_NodePath\>\`)
- :ref:\`NodePath\<class_NodePath\>\` **get_viewport_path_in_scene**()

The path to the :ref:\`Viewport\<class_Viewport\>\` node to display.
This is relative to the local scene root (see
:ref:\`Resource.get_local_scene()\<class_Resource_method_get_local_scene\>\`),
**not** to the nodes that use this texture.

**Note:** In the editor, this path is automatically updated when the
target viewport or one of its ancestors is renamed or moved. At runtime,
this path may not automatically update if the scene root cannot be
found.
:::
:::::::
::::::::
