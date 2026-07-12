:::::::: document
  ------------- ------
  github_url:   hide
  ------------- ------

::::::: {#xranchor3d .section}
[]{#class-xranchor3d}

# XRAnchor3D

**Inherits:** :ref:\`XRNode3D\<class_XRNode3D\>\` **\<**
:ref:\`Node3D\<class_Node3D\>\` **\<** :ref:\`Node\<class_Node\>\`
**\<** :ref:\`Object\<class_Object\>\`

An anchor point in AR space.

::: {#description .classref-introduction-group .section}
## Description

The **XRAnchor3D** point is an :ref:\`XRNode3D\<class_XRNode3D\>\` that
maps a real world location identified by the AR platform to a position
within the game world. For example, as long as plane detection in ARKit
is on, ARKit will identify and update the position of planes (tables,
floors, etc.) and create anchors for them.

This node is mapped to one of the anchors through its unique ID. When
you receive a signal that a new anchor is available, you should add this
node to your scene for that anchor. You can predefine nodes and set the
ID; the nodes will simply remain on `(0, 0, 0)`{.docutils .literal}
until a plane is recognized.

Keep in mind that, as long as plane detection is enabled, the size,
placing and orientation of an anchor will be updated as the detection
logic learns more about the real world out there especially if only part
of the surface is in view.
:::

::: {#tutorials .classref-introduction-group .section}
## Tutorials

- :doc:\`XR documentation index \<../tutorials/xr/index\>\`
:::

::: {#methods .classref-reftable-group .section}
## Methods

  ----------------------------------- ---------------------------------------------------------------------
  :ref:\`Plane\<class_Plane\>\`       :ref:\`get_plane\<class_XRAnchor3D_method_get_plane\>\`() \|const\|
  :ref:\`Vector3\<class_Vector3\>\`   :ref:\`get_size\<class_XRAnchor3D_method_get_size\>\`() \|const\|
  ----------------------------------- ---------------------------------------------------------------------
:::

------------------------------------------------------------------------

::: {#method-descriptions .classref-descriptions-group .section}
## Method Descriptions

:ref:\`Plane\<class_Plane\>\` **get_plane**() \|const\|
:ref:\`🔗\<class_XRAnchor3D_method_get_plane\>\`

Returns a plane aligned with our anchor; handy for intersection testing.

------------------------------------------------------------------------

:ref:\`Vector3\<class_Vector3\>\` **get_size**() \|const\|
:ref:\`🔗\<class_XRAnchor3D_method_get_size\>\`

Returns the estimated size of the plane that was detected. Say when the
anchor relates to a table in the real world, this is the estimated size
of the surface of that table.
:::
:::::::
::::::::
