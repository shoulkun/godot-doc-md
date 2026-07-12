::::::::: document
  ------------- ------
  github_url:   hide
  ------------- ------

:::::::: {#remotetransform2d .section}
[]{#class-remotetransform2d}

# RemoteTransform2D

**Inherits:** :ref:\`Node2D\<class_Node2D\>\` **\<**
:ref:\`CanvasItem\<class_CanvasItem\>\` **\<**
:ref:\`Node\<class_Node\>\` **\<** :ref:\`Object\<class_Object\>\`

RemoteTransform2D pushes its own
:ref:\`Transform2D\<class_Transform2D\>\` to another
:ref:\`Node2D\<class_Node2D\>\` derived node in the scene.

::: {#description .classref-introduction-group .section}
## Description

RemoteTransform2D pushes its own
:ref:\`Transform2D\<class_Transform2D\>\` to another
:ref:\`Node2D\<class_Node2D\>\` derived node (called the remote node) in
the scene.

It can be set to update another node\'s position, rotation and/or scale.
It can use either global or local coordinates.
:::

::: {#properties .classref-reftable-group .section}
## Properties

  ------------------------------------- -------------------------------------------------------------------------------------------- --------------------------------------------
  :ref:\`NodePath\<class_NodePath\>\`   :ref:\`remote_path\<class_RemoteTransform2D_property_remote_path\>\`                         [`NodePath("")`{.docutils .literal}](.pre)
  :ref:\`bool\<class_bool\>\`           :ref:\`update_position\<class_RemoteTransform2D_property_update_position\>\`                 `true`{.docutils .literal}
  :ref:\`bool\<class_bool\>\`           :ref:\`update_rotation\<class_RemoteTransform2D_property_update_rotation\>\`                 `true`{.docutils .literal}
  :ref:\`bool\<class_bool\>\`           :ref:\`update_scale\<class_RemoteTransform2D_property_update_scale\>\`                       `true`{.docutils .literal}
  :ref:\`bool\<class_bool\>\`           :ref:\`use_global_coordinates\<class_RemoteTransform2D_property_use_global_coordinates\>\`   `true`{.docutils .literal}
  ------------------------------------- -------------------------------------------------------------------------------------------- --------------------------------------------
:::

::: {#methods .classref-reftable-group .section}
## Methods

  ---------- ------------------------------------------------------------------------------------
  \|void\|   :ref:\`force_update_cache\<class_RemoteTransform2D_method_force_update_cache\>\`()
  ---------- ------------------------------------------------------------------------------------
:::

------------------------------------------------------------------------

::: {#property-descriptions .classref-descriptions-group .section}
## Property Descriptions

:ref:\`NodePath\<class_NodePath\>\` **remote_path** =
[`NodePath("")`{.docutils .literal}](.pre)
:ref:\`🔗\<class_RemoteTransform2D_property_remote_path\>\`

- \|void\| **set_remote_node**(value:
  :ref:\`NodePath\<class_NodePath\>\`)
- :ref:\`NodePath\<class_NodePath\>\` **get_remote_node**()

The :ref:\`NodePath\<class_NodePath\>\` to the remote node, relative to
the RemoteTransform2D\'s position in the scene.

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **update_position** = `true`{.docutils
.literal}
:ref:\`🔗\<class_RemoteTransform2D_property_update_position\>\`

- \|void\| **set_update_position**(value: :ref:\`bool\<class_bool\>\`)
- :ref:\`bool\<class_bool\>\` **get_update_position**()

If `true`{.docutils .literal}, the remote node\'s position is updated.

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **update_rotation** = `true`{.docutils
.literal}
:ref:\`🔗\<class_RemoteTransform2D_property_update_rotation\>\`

- \|void\| **set_update_rotation**(value: :ref:\`bool\<class_bool\>\`)
- :ref:\`bool\<class_bool\>\` **get_update_rotation**()

If `true`{.docutils .literal}, the remote node\'s rotation is updated.

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **update_scale** = `true`{.docutils
.literal} :ref:\`🔗\<class_RemoteTransform2D_property_update_scale\>\`

- \|void\| **set_update_scale**(value: :ref:\`bool\<class_bool\>\`)
- :ref:\`bool\<class_bool\>\` **get_update_scale**()

If `true`{.docutils .literal}, the remote node\'s scale is updated.

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **use_global_coordinates** =
`true`{.docutils .literal}
:ref:\`🔗\<class_RemoteTransform2D_property_use_global_coordinates\>\`

- \|void\| **set_use_global_coordinates**(value:
  :ref:\`bool\<class_bool\>\`)
- :ref:\`bool\<class_bool\>\` **get_use_global_coordinates**()

If `true`{.docutils .literal}, global coordinates are used. If
`false`{.docutils .literal}, local coordinates are used.
:::

------------------------------------------------------------------------

::: {#method-descriptions .classref-descriptions-group .section}
## Method Descriptions

\|void\| **force_update_cache**()
:ref:\`🔗\<class_RemoteTransform2D_method_force_update_cache\>\`

**RemoteTransform2D** caches the remote node. It may not notice if the
remote node disappears;
:ref:\`force_update_cache()\<class_RemoteTransform2D_method_force_update_cache\>\`
forces it to update the cache again.
:::
::::::::
:::::::::
