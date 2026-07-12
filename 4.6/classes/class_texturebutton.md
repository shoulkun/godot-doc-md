::::::::: document
  ------------- ------
  github_url:   hide
  ------------- ------

:::::::: {#texturebutton .section}
[]{#class-texturebutton}

# TextureButton

**Inherits:** :ref:\`BaseButton\<class_BaseButton\>\` **\<**
:ref:\`Control\<class_Control\>\` **\<**
:ref:\`CanvasItem\<class_CanvasItem\>\` **\<**
:ref:\`Node\<class_Node\>\` **\<** :ref:\`Object\<class_Object\>\`

Texture-based button. Supports Pressed, Hover, Disabled and Focused
states.

::: {#description .classref-introduction-group .section}
## Description

**TextureButton** has the same functionality as
:ref:\`Button\<class_Button\>\`, except it uses sprites instead of
Godot\'s :ref:\`Theme\<class_Theme\>\` resource. It is faster to create,
but it doesn\'t support localization like more complex
:ref:\`Control\<class_Control\>\`s.

See also :ref:\`BaseButton\<class_BaseButton\>\` which contains common
properties and methods associated with this node.

**Note:** Setting a texture for the \"normal\" state
(:ref:\`texture_normal\<class_TextureButton_property_texture_normal\>\`)
is recommended. If
:ref:\`texture_normal\<class_TextureButton_property_texture_normal\>\`
is not set, the **TextureButton** will still receive input events and be
clickable, but the user will not be able to see it unless they activate
another one of its states with a texture assigned (e.g., hover over it
to show
:ref:\`texture_hover\<class_TextureButton_property_texture_hover\>\`).
:::

::: {#tutorials .classref-introduction-group .section}
## Tutorials

- [3D Voxel
  Demo](https://godotengine.org/asset-library/asset/2755){.reference
  .external}
:::

::: {#properties .classref-reftable-group .section}
## Properties

  -------------------------------------------------------- ---------------------------------------------------------------------------------- -----------------------------
  :ref:\`bool\<class_bool\>\`                              :ref:\`flip_h\<class_TextureButton_property_flip_h\>\`                             `false`{.docutils .literal}
  :ref:\`bool\<class_bool\>\`                              :ref:\`flip_v\<class_TextureButton_property_flip_v\>\`                             `false`{.docutils .literal}
  :ref:\`bool\<class_bool\>\`                              :ref:\`ignore_texture_size\<class_TextureButton_property_ignore_texture_size\>\`   `false`{.docutils .literal}
  :ref:\`StretchMode\<enum_TextureButton_StretchMode\>\`   :ref:\`stretch_mode\<class_TextureButton_property_stretch_mode\>\`                 `2`{.docutils .literal}
  :ref:\`BitMap\<class_BitMap\>\`                          :ref:\`texture_click_mask\<class_TextureButton_property_texture_click_mask\>\`      
  :ref:\`Texture2D\<class_Texture2D\>\`                    :ref:\`texture_disabled\<class_TextureButton_property_texture_disabled\>\`          
  :ref:\`Texture2D\<class_Texture2D\>\`                    :ref:\`texture_focused\<class_TextureButton_property_texture_focused\>\`            
  :ref:\`Texture2D\<class_Texture2D\>\`                    :ref:\`texture_hover\<class_TextureButton_property_texture_hover\>\`                
  :ref:\`Texture2D\<class_Texture2D\>\`                    :ref:\`texture_normal\<class_TextureButton_property_texture_normal\>\`              
  :ref:\`Texture2D\<class_Texture2D\>\`                    :ref:\`texture_pressed\<class_TextureButton_property_texture_pressed\>\`            
  -------------------------------------------------------- ---------------------------------------------------------------------------------- -----------------------------
:::

------------------------------------------------------------------------

::: {#enumerations .classref-descriptions-group .section}
## Enumerations

enum **StretchMode**: :ref:\`🔗\<enum_TextureButton_StretchMode\>\`

:ref:\`StretchMode\<enum_TextureButton_StretchMode\>\` **STRETCH_SCALE**
= `0`{.docutils .literal}

Scale to fit the node\'s bounding rectangle.

:ref:\`StretchMode\<enum_TextureButton_StretchMode\>\` **STRETCH_TILE**
= `1`{.docutils .literal}

Tile inside the node\'s bounding rectangle.

:ref:\`StretchMode\<enum_TextureButton_StretchMode\>\` **STRETCH_KEEP**
= `2`{.docutils .literal}

The texture keeps its original size and stays in the bounding
rectangle\'s top-left corner.

:ref:\`StretchMode\<enum_TextureButton_StretchMode\>\`
**STRETCH_KEEP_CENTERED** = `3`{.docutils .literal}

The texture keeps its original size and stays centered in the node\'s
bounding rectangle.

:ref:\`StretchMode\<enum_TextureButton_StretchMode\>\`
**STRETCH_KEEP_ASPECT** = `4`{.docutils .literal}

Scale the texture to fit the node\'s bounding rectangle, but maintain
the texture\'s aspect ratio.

:ref:\`StretchMode\<enum_TextureButton_StretchMode\>\`
**STRETCH_KEEP_ASPECT_CENTERED** = `5`{.docutils .literal}

Scale the texture to fit the node\'s bounding rectangle, center it, and
maintain its aspect ratio.

:ref:\`StretchMode\<enum_TextureButton_StretchMode\>\`
**STRETCH_KEEP_ASPECT_COVERED** = `6`{.docutils .literal}

Scale the texture so that the shorter side fits the bounding rectangle.
The other side clips to the node\'s limits.
:::

------------------------------------------------------------------------

::: {#property-descriptions .classref-descriptions-group .section}
## Property Descriptions

:ref:\`bool\<class_bool\>\` **flip_h** = `false`{.docutils .literal}
:ref:\`🔗\<class_TextureButton_property_flip_h\>\`

- \|void\| **set_flip_h**(value: :ref:\`bool\<class_bool\>\`)
- :ref:\`bool\<class_bool\>\` **is_flipped_h**()

If `true`{.docutils .literal}, texture is flipped horizontally.

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **flip_v** = `false`{.docutils .literal}
:ref:\`🔗\<class_TextureButton_property_flip_v\>\`

- \|void\| **set_flip_v**(value: :ref:\`bool\<class_bool\>\`)
- :ref:\`bool\<class_bool\>\` **is_flipped_v**()

If `true`{.docutils .literal}, texture is flipped vertically.

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **ignore_texture_size** = `false`{.docutils
.literal}
:ref:\`🔗\<class_TextureButton_property_ignore_texture_size\>\`

- \|void\| **set_ignore_texture_size**(value:
  :ref:\`bool\<class_bool\>\`)
- :ref:\`bool\<class_bool\>\` **get_ignore_texture_size**()

If `true`{.docutils .literal}, the size of the texture won\'t be
considered for minimum size calculation, so the **TextureButton** can be
shrunk down past the texture size.

------------------------------------------------------------------------

:ref:\`StretchMode\<enum_TextureButton_StretchMode\>\` **stretch_mode**
= `2`{.docutils .literal}
:ref:\`🔗\<class_TextureButton_property_stretch_mode\>\`

- \|void\| **set_stretch_mode**(value:
  :ref:\`StretchMode\<enum_TextureButton_StretchMode\>\`)
- :ref:\`StretchMode\<enum_TextureButton_StretchMode\>\`
  **get_stretch_mode**()

Controls the texture\'s behavior when you resize the node\'s bounding
rectangle. See the
:ref:\`StretchMode\<enum_TextureButton_StretchMode\>\` constants for
available options.

------------------------------------------------------------------------

:ref:\`BitMap\<class_BitMap\>\` **texture_click_mask**
:ref:\`🔗\<class_TextureButton_property_texture_click_mask\>\`

- \|void\| **set_click_mask**(value: :ref:\`BitMap\<class_BitMap\>\`)
- :ref:\`BitMap\<class_BitMap\>\` **get_click_mask**()

Pure black and white :ref:\`BitMap\<class_BitMap\>\` image to use for
click detection. On the mask, white pixels represent the button\'s
clickable area. Use it to create buttons with curved shapes.

------------------------------------------------------------------------

:ref:\`Texture2D\<class_Texture2D\>\` **texture_disabled**
:ref:\`🔗\<class_TextureButton_property_texture_disabled\>\`

- \|void\| **set_texture_disabled**(value:
  :ref:\`Texture2D\<class_Texture2D\>\`)
- :ref:\`Texture2D\<class_Texture2D\>\` **get_texture_disabled**()

Texture to display when the node is disabled. See
:ref:\`BaseButton.disabled\<class_BaseButton_property_disabled\>\`. If
not assigned, the **TextureButton** displays
:ref:\`texture_normal\<class_TextureButton_property_texture_normal\>\`
instead.

------------------------------------------------------------------------

:ref:\`Texture2D\<class_Texture2D\>\` **texture_focused**
:ref:\`🔗\<class_TextureButton_property_texture_focused\>\`

- \|void\| **set_texture_focused**(value:
  :ref:\`Texture2D\<class_Texture2D\>\`)
- :ref:\`Texture2D\<class_Texture2D\>\` **get_texture_focused**()

Texture to *overlay on the base texture* when the node has mouse or
keyboard focus. Because
:ref:\`texture_focused\<class_TextureButton_property_texture_focused\>\`
is displayed on top of the base texture, a partially transparent texture
should be used to ensure the base texture remains visible. A texture
that represents an outline or an underline works well for this purpose.
To disable the focus visual effect, assign a fully transparent texture
of any size. Note that disabling the focus visual effect will harm
keyboard/controller navigation usability, so this is not recommended for
accessibility reasons.

------------------------------------------------------------------------

:ref:\`Texture2D\<class_Texture2D\>\` **texture_hover**
:ref:\`🔗\<class_TextureButton_property_texture_hover\>\`

- \|void\| **set_texture_hover**(value:
  :ref:\`Texture2D\<class_Texture2D\>\`)
- :ref:\`Texture2D\<class_Texture2D\>\` **get_texture_hover**()

Texture to display when the mouse hovers over the node. If not assigned,
the **TextureButton** displays
:ref:\`texture_normal\<class_TextureButton_property_texture_normal\>\`
instead when hovered over.

------------------------------------------------------------------------

:ref:\`Texture2D\<class_Texture2D\>\` **texture_normal**
:ref:\`🔗\<class_TextureButton_property_texture_normal\>\`

- \|void\| **set_texture_normal**(value:
  :ref:\`Texture2D\<class_Texture2D\>\`)
- :ref:\`Texture2D\<class_Texture2D\>\` **get_texture_normal**()

Texture to display by default, when the node is **not** in the disabled,
hover or pressed state. This texture is still displayed in the focused
state, with
:ref:\`texture_focused\<class_TextureButton_property_texture_focused\>\`
drawn on top.

------------------------------------------------------------------------

:ref:\`Texture2D\<class_Texture2D\>\` **texture_pressed**
:ref:\`🔗\<class_TextureButton_property_texture_pressed\>\`

- \|void\| **set_texture_pressed**(value:
  :ref:\`Texture2D\<class_Texture2D\>\`)
- :ref:\`Texture2D\<class_Texture2D\>\` **get_texture_pressed**()

Texture to display on mouse down over the node, if the node has keyboard
focus and the player presses the Enter key or if the player presses the
:ref:\`BaseButton.shortcut\<class_BaseButton_property_shortcut\>\` key.
If not assigned, the **TextureButton** displays
:ref:\`texture_hover\<class_TextureButton_property_texture_hover\>\`
instead when pressed.
:::
::::::::
:::::::::
