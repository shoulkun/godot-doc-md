:::::::: document
  ------------- ------
  github_url:   hide
  ------------- ------

::::::: {#rectangleshape2d .section}
[]{#class-rectangleshape2d}

# RectangleShape2D

**Inherits:** :ref:\`Shape2D\<class_Shape2D\>\` **\<**
:ref:\`Resource\<class_Resource\>\` **\<**
:ref:\`RefCounted\<class_RefCounted\>\` **\<**
:ref:\`Object\<class_Object\>\`

A 2D rectangle shape used for physics collision.

::: {#description .classref-introduction-group .section}
## Description

A 2D rectangle shape, intended for use in physics. Usually used to
provide a shape for a
:ref:\`CollisionShape2D\<class_CollisionShape2D\>\`.

**Performance:** **RectangleShape2D** is fast to check collisions
against. It is faster than
:ref:\`CapsuleShape2D\<class_CapsuleShape2D\>\`, but slower than
:ref:\`CircleShape2D\<class_CircleShape2D\>\`.
:::

::: {#tutorials .classref-introduction-group .section}
## Tutorials

- [2D Pong
  Demo](https://godotengine.org/asset-library/asset/2728){.reference
  .external}
- [2D Kinematic Character
  Demo](https://godotengine.org/asset-library/asset/2719){.reference
  .external}
:::

::: {#properties .classref-reftable-group .section}
## Properties

  ----------------------------------- ------------------------------------------------------- ---------------------------------------
  :ref:\`Vector2\<class_Vector2\>\`   :ref:\`size\<class_RectangleShape2D_property_size\>\`   `Vector2(20, 20)`{.docutils .literal}
  ----------------------------------- ------------------------------------------------------- ---------------------------------------
:::

------------------------------------------------------------------------

::: {#property-descriptions .classref-descriptions-group .section}
## Property Descriptions

:ref:\`Vector2\<class_Vector2\>\` **size** = `Vector2(20, 20)`{.docutils
.literal} :ref:\`🔗\<class_RectangleShape2D_property_size\>\`

- \|void\| **set_size**(value: :ref:\`Vector2\<class_Vector2\>\`)
- :ref:\`Vector2\<class_Vector2\>\` **get_size**()

The rectangle\'s width and height.
:::
:::::::
::::::::
