::::::::: document
  ------------- ------
  github_url:   hide
  ------------- ------

:::::::: {#imagetexture .section}
[]{#class-imagetexture}

# ImageTexture

**Inherits:** :ref:\`Texture2D\<class_Texture2D\>\` **\<**
:ref:\`Texture\<class_Texture\>\` **\<**
:ref:\`Resource\<class_Resource\>\` **\<**
:ref:\`RefCounted\<class_RefCounted\>\` **\<**
:ref:\`Object\<class_Object\>\`

A :ref:\`Texture2D\<class_Texture2D\>\` based on an
:ref:\`Image\<class_Image\>\`.

::: {#description .classref-introduction-group .section}
## Description

A :ref:\`Texture2D\<class_Texture2D\>\` based on an
:ref:\`Image\<class_Image\>\`. For an image to be displayed, an
**ImageTexture** has to be created from it using the
:ref:\`create_from_image()\<class_ImageTexture_method_create_from_image\>\`
method:

``` literal-block

var image = Image.load_from_file("res://icon.svg")
var texture = ImageTexture.create_from_image(image)
$Sprite2D.texture = texture
```

This way, textures can be created at run-time by loading images both
from within the editor and externally.

**Warning:** Prefer to load imported textures with
:ref:\`@GDScript.load()\<class_@GDScript_method_load\>\` over loading
them from within the filesystem dynamically with
:ref:\`Image.load()\<class_Image_method_load\>\`, as it may not work in
exported projects:

``` literal-block

var texture = load("res://icon.svg")
$Sprite2D.texture = texture
```

This is because images have to be imported as a
:ref:\`CompressedTexture2D\<class_CompressedTexture2D\>\` first to be
loaded with :ref:\`@GDScript.load()\<class_@GDScript_method_load\>\`.
If you\'d still like to load an image file just like any other
:ref:\`Resource\<class_Resource\>\`, import it as an
:ref:\`Image\<class_Image\>\` resource instead, and then load it
normally using the
:ref:\`@GDScript.load()\<class_@GDScript_method_load\>\` method.

**Note:** The image can be retrieved from an imported texture using the
:ref:\`Texture2D.get_image()\<class_Texture2D_method_get_image\>\`
method, which returns a copy of the image:

``` literal-block

var texture = load("res://icon.svg")
var image = texture.get_image()
```

An **ImageTexture** is not meant to be operated from within the editor
interface directly, and is mostly useful for rendering images on screen
dynamically via code. If you need to generate images procedurally from
within the editor, consider saving and importing images as custom
texture resources implementing a new
:ref:\`EditorImportPlugin\<class_EditorImportPlugin\>\`.

**Note:** The maximum texture size is 16384×16384 pixels due to graphics
hardware limitations.
:::

::: {#tutorials .classref-introduction-group .section}
## Tutorials

- :doc:\`Importing images
  \<../tutorials/assets_pipeline/importing_images\>\`
:::

::: {#properties .classref-reftable-group .section}
## Properties

  ----------------------------- ------------------------- --------------------------------------------------------------------------------------------------------------
  :ref:\`bool\<class_bool\>\`   resource_local_to_scene   `false`{.docutils .literal} (overrides :ref:\`Resource\<class_Resource_property_resource_local_to_scene\>\`)
  ----------------------------- ------------------------- --------------------------------------------------------------------------------------------------------------
:::

::: {#methods .classref-reftable-group .section}
## Methods

  --------------------------------------------- ----------------------------------------------------------------------------------------------------------------------------
  :ref:\`ImageTexture\<class_ImageTexture\>\`   :ref:\`create_from_image\<class_ImageTexture_method_create_from_image\>\`(image: :ref:\`Image\<class_Image\>\`) \|static\|
  :ref:\`Format\<enum_Image_Format\>\`          :ref:\`get_format\<class_ImageTexture_method_get_format\>\`() \|const\|
  \|void\|                                      :ref:\`set_image\<class_ImageTexture_method_set_image\>\`(image: :ref:\`Image\<class_Image\>\`)
  \|void\|                                      :ref:\`set_size_override\<class_ImageTexture_method_set_size_override\>\`(size: :ref:\`Vector2i\<class_Vector2i\>\`)
  \|void\|                                      :ref:\`update\<class_ImageTexture_method_update\>\`(image: :ref:\`Image\<class_Image\>\`)
  --------------------------------------------- ----------------------------------------------------------------------------------------------------------------------------
:::

------------------------------------------------------------------------

::: {#method-descriptions .classref-descriptions-group .section}
## Method Descriptions

:ref:\`ImageTexture\<class_ImageTexture\>\` **create_from_image**(image:
:ref:\`Image\<class_Image\>\`) \|static\|
:ref:\`🔗\<class_ImageTexture_method_create_from_image\>\`

Creates a new **ImageTexture** and initializes it by allocating and
setting the data from an :ref:\`Image\<class_Image\>\`.

------------------------------------------------------------------------

:ref:\`Format\<enum_Image_Format\>\` **get_format**() \|const\|
:ref:\`🔗\<class_ImageTexture_method_get_format\>\`

Returns the format of the texture.

------------------------------------------------------------------------

\|void\| **set_image**(image: :ref:\`Image\<class_Image\>\`)
:ref:\`🔗\<class_ImageTexture_method_set_image\>\`

Replaces the texture\'s data with a new :ref:\`Image\<class_Image\>\`.
This will re-allocate new memory for the texture.

If you want to update the image, but don\'t need to change its
parameters (format, size), use
:ref:\`update()\<class_ImageTexture_method_update\>\` instead for better
performance.

------------------------------------------------------------------------

\|void\| **set_size_override**(size:
:ref:\`Vector2i\<class_Vector2i\>\`)
:ref:\`🔗\<class_ImageTexture_method_set_size_override\>\`

Resizes the texture to the specified dimensions.

------------------------------------------------------------------------

\|void\| **update**(image: :ref:\`Image\<class_Image\>\`)
:ref:\`🔗\<class_ImageTexture_method_update\>\`

Replaces the texture\'s data with a new :ref:\`Image\<class_Image\>\`.

**Note:** The texture has to be created using
:ref:\`create_from_image()\<class_ImageTexture_method_create_from_image\>\`
or initialized first with the
:ref:\`set_image()\<class_ImageTexture_method_set_image\>\` method
before it can be updated. The new image dimensions, format, and mipmaps
configuration should match the existing texture\'s image configuration.

Use this method over
:ref:\`set_image()\<class_ImageTexture_method_set_image\>\` if you need
to update the texture frequently, which is faster than allocating
additional memory for a new texture each time.
:::
::::::::
:::::::::
