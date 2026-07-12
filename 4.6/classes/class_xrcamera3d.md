::::::: document
  ------------- ------
  github_url:   hide
  ------------- ------

:::::: {#xrcamera3d .section}
[]{#class-xrcamera3d}

# XRCamera3D

**Inherits:** :ref:\`Camera3D\<class_Camera3D\>\` **\<**
:ref:\`Node3D\<class_Node3D\>\` **\<** :ref:\`Node\<class_Node\>\`
**\<** :ref:\`Object\<class_Object\>\`

A camera node with a few overrules for AR/VR applied, such as location
tracking.

::: {#description .classref-introduction-group .section}
## Description

This is a helper 3D node for our camera. Note that, if stereoscopic
rendering is applicable (VR-HMD), most of the camera properties are
ignored, as the HMD information overrides them. The only properties that
can be trusted are the near and far planes.

The position and orientation of this node is automatically updated by
the XR Server to represent the location of the HMD if such tracking is
available and can thus be used by game logic. Note that, in contrast to
the XR Controller, the render thread has access to the most up-to-date
tracking data of the HMD and the location of the XRCamera3D can lag a
few milliseconds behind what is used for rendering as a result.
:::

::: {#tutorials .classref-introduction-group .section}
## Tutorials

- :doc:\`XR documentation index \<../tutorials/xr/index\>\`
:::

::: {#properties .classref-reftable-group .section}
## Properties

  ------------------------------------------------------------------------- ---------------------------- -----------------------------------------------------------------------------------------------------
  :ref:\`PhysicsInterpolationMode\<enum_Node_PhysicsInterpolationMode\>\`   physics_interpolation_mode   `2`{.docutils .literal} (overrides :ref:\`Node\<class_Node_property_physics_interpolation_mode\>\`)
  ------------------------------------------------------------------------- ---------------------------- -----------------------------------------------------------------------------------------------------
:::
::::::
:::::::
