:::::::: document
  ------------- ------
  github_url:   hide
  ------------- ------

::::::: {#worldenvironment .section}
[]{#class-worldenvironment}

# WorldEnvironment

**Inherits:** :ref:\`Node\<class_Node\>\` **\<**
:ref:\`Object\<class_Object\>\`

Default environment properties for the entire scene (post-processing
effects, lighting and background settings).

::: {#description .classref-introduction-group .section}
## Description

The **WorldEnvironment** node is used to configure the default
:ref:\`Environment\<class_Environment\>\` for the scene.

The parameters defined in the **WorldEnvironment** can be overridden by
an :ref:\`Environment\<class_Environment\>\` node set on the current
:ref:\`Camera3D\<class_Camera3D\>\`. Additionally, only one
**WorldEnvironment** may be instantiated in a given scene at a time.

The **WorldEnvironment** allows the user to specify default lighting
parameters (e.g. ambient lighting), various post-processing effects
(e.g. SSAO, DOF, Tonemapping), and how to draw the background (e.g.
solid color, skybox). Usually, these are added in order to improve the
realism/color balance of the scene.
:::

::: {#tutorials .classref-introduction-group .section}
## Tutorials

- :doc:\`Environment and post-processing
  \<../tutorials/3d/environment_and_post_processing\>\`
- [3D Material Testers
  Demo](https://godotengine.org/asset-library/asset/2742){.reference
  .external}
- [Third Person Shooter (TPS)
  Demo](https://godotengine.org/asset-library/asset/2710){.reference
  .external}
:::

::: {#properties .classref-reftable-group .section}
## Properties

  ----------------------------------------------------- ---------------------------------------------------------------------------------
  :ref:\`CameraAttributes\<class_CameraAttributes\>\`   :ref:\`camera_attributes\<class_WorldEnvironment_property_camera_attributes\>\`
  :ref:\`Compositor\<class_Compositor\>\`               :ref:\`compositor\<class_WorldEnvironment_property_compositor\>\`
  :ref:\`Environment\<class_Environment\>\`             :ref:\`environment\<class_WorldEnvironment_property_environment\>\`
  ----------------------------------------------------- ---------------------------------------------------------------------------------
:::

------------------------------------------------------------------------

::: {#property-descriptions .classref-descriptions-group .section}
## Property Descriptions

:ref:\`CameraAttributes\<class_CameraAttributes\>\`
**camera_attributes**
:ref:\`🔗\<class_WorldEnvironment_property_camera_attributes\>\`

- \|void\| **set_camera_attributes**(value:
  :ref:\`CameraAttributes\<class_CameraAttributes\>\`)
- :ref:\`CameraAttributes\<class_CameraAttributes\>\`
  **get_camera_attributes**()

The default :ref:\`CameraAttributes\<class_CameraAttributes\>\` resource
to use if none set on the :ref:\`Camera3D\<class_Camera3D\>\`.

------------------------------------------------------------------------

:ref:\`Compositor\<class_Compositor\>\` **compositor**
:ref:\`🔗\<class_WorldEnvironment_property_compositor\>\`

- \|void\| **set_compositor**(value:
  :ref:\`Compositor\<class_Compositor\>\`)
- :ref:\`Compositor\<class_Compositor\>\` **get_compositor**()

The default :ref:\`Compositor\<class_Compositor\>\` resource to use if
none set on the :ref:\`Camera3D\<class_Camera3D\>\`.

------------------------------------------------------------------------

:ref:\`Environment\<class_Environment\>\` **environment**
:ref:\`🔗\<class_WorldEnvironment_property_environment\>\`

- \|void\| **set_environment**(value:
  :ref:\`Environment\<class_Environment\>\`)
- :ref:\`Environment\<class_Environment\>\` **get_environment**()

The :ref:\`Environment\<class_Environment\>\` resource used by this
**WorldEnvironment**, defining the default properties.
:::
:::::::
::::::::
