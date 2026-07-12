:::::::: document
  ------------- ------
  github_url:   hide
  ------------- ------

::::::: {#xrorigin3d .section}
[]{#class-xrorigin3d}

# XROrigin3D

**Inherits:** :ref:\`Node3D\<class_Node3D\>\` **\<**
:ref:\`Node\<class_Node\>\` **\<** :ref:\`Object\<class_Object\>\`

The origin point in AR/VR.

::: {#description .classref-introduction-group .section}
## Description

This is a special node within the AR/VR system that maps the physical
location of the center of our tracking space to the virtual location
within our game world.

Multiple origin points can be added to the scene tree, but only one can
used at a time. All the :ref:\`XRCamera3D\<class_XRCamera3D\>\`,
:ref:\`XRController3D\<class_XRController3D\>\`, and
:ref:\`XRAnchor3D\<class_XRAnchor3D\>\` nodes should be direct children
of this node for spatial tracking to work correctly.

It is the position of this node that you update when your character
needs to move through your game world while we\'re not moving in the
real world. Movement in the real world is always in relation to this
origin point.

For example, if your character is driving a car, the **XROrigin3D** node
should be a child node of this car. Or, if you\'re implementing a
teleport system to move your character, you should change the position
of this node.
:::

::: {#tutorials .classref-introduction-group .section}
## Tutorials

- :doc:\`XR documentation index \<../tutorials/xr/index\>\`
:::

::: {#properties .classref-reftable-group .section}
## Properties

  ------------------------------- --------------------------------------------------------------- -----------------------------
  :ref:\`bool\<class_bool\>\`     :ref:\`current\<class_XROrigin3D_property_current\>\`           `false`{.docutils .literal}
  :ref:\`float\<class_float\>\`   :ref:\`world_scale\<class_XROrigin3D_property_world_scale\>\`   `1.0`{.docutils .literal}
  ------------------------------- --------------------------------------------------------------- -----------------------------
:::

------------------------------------------------------------------------

::: {#property-descriptions .classref-descriptions-group .section}
## Property Descriptions

:ref:\`bool\<class_bool\>\` **current** = `false`{.docutils .literal}
:ref:\`🔗\<class_XROrigin3D_property_current\>\`

- \|void\| **set_current**(value: :ref:\`bool\<class_bool\>\`)
- :ref:\`bool\<class_bool\>\` **is_current**()

If `true`{.docutils .literal}, this origin node is currently being used
by the :ref:\`XRServer\<class_XRServer\>\`. Only one origin point can be
used at a time.

------------------------------------------------------------------------

:ref:\`float\<class_float\>\` **world_scale** = `1.0`{.docutils
.literal} :ref:\`🔗\<class_XROrigin3D_property_world_scale\>\`

- \|void\| **set_world_scale**(value: :ref:\`float\<class_float\>\`)
- :ref:\`float\<class_float\>\` **get_world_scale**()

The scale of the game world compared to the real world. This is the same
as :ref:\`XRServer.world_scale\<class_XRServer_property_world_scale\>\`.
By default, most AR/VR platforms assume that 1 game unit corresponds to
1 real world meter.
:::
:::::::
::::::::
