:::::::::: document
  ------------- ------
  github_url:   hide
  ------------- ------

::::::::: {#gltfcamera .section}
[]{#class-gltfcamera}

# GLTFCamera

**Inherits:** :ref:\`Resource\<class_Resource\>\` **\<**
:ref:\`RefCounted\<class_RefCounted\>\` **\<**
:ref:\`Object\<class_Object\>\`

Represents a glTF camera.

::: {#description .classref-introduction-group .section}
## Description

Represents a camera as defined by the base glTF spec.
:::

::: {#tutorials .classref-introduction-group .section}
## Tutorials

- :doc:\`Runtime file loading and saving
  \<../tutorials/io/runtime_file_loading_and_saving\>\`
- [glTF camera detailed
  specification](https://registry.khronos.org/glTF/specs/2.0/glTF-2.0.html#reference-camera){.reference
  .external}
- [glTF camera spec and example
  file](https://github.com/KhronosGroup/glTF-Tutorials/blob/master/gltfTutorial/gltfTutorial_015_SimpleCameras.md){.reference
  .external}
:::

::: {#properties .classref-reftable-group .section}
## Properties

  ------------------------------- --------------------------------------------------------------- ---------------------------------
  :ref:\`float\<class_float\>\`   :ref:\`depth_far\<class_GLTFCamera_property_depth_far\>\`       `4000.0`{.docutils .literal}
  :ref:\`float\<class_float\>\`   :ref:\`depth_near\<class_GLTFCamera_property_depth_near\>\`     `0.05`{.docutils .literal}
  :ref:\`float\<class_float\>\`   :ref:\`fov\<class_GLTFCamera_property_fov\>\`                   `1.3089969`{.docutils .literal}
  :ref:\`bool\<class_bool\>\`     :ref:\`perspective\<class_GLTFCamera_property_perspective\>\`   `true`{.docutils .literal}
  :ref:\`float\<class_float\>\`   :ref:\`size_mag\<class_GLTFCamera_property_size_mag\>\`         `0.5`{.docutils .literal}
  ------------------------------- --------------------------------------------------------------- ---------------------------------
:::

::: {#methods .classref-reftable-group .section}
## Methods

  ----------------------------------------- -------------------------------------------------------------------------------------------------------------------------------------
  :ref:\`GLTFCamera\<class_GLTFCamera\>\`   :ref:\`from_dictionary\<class_GLTFCamera_method_from_dictionary\>\`(dictionary: :ref:\`Dictionary\<class_Dictionary\>\`) \|static\|
  :ref:\`GLTFCamera\<class_GLTFCamera\>\`   :ref:\`from_node\<class_GLTFCamera_method_from_node\>\`(camera_node: :ref:\`Camera3D\<class_Camera3D\>\`) \|static\|
  :ref:\`Dictionary\<class_Dictionary\>\`   :ref:\`to_dictionary\<class_GLTFCamera_method_to_dictionary\>\`() \|const\|
  :ref:\`Camera3D\<class_Camera3D\>\`       :ref:\`to_node\<class_GLTFCamera_method_to_node\>\`() \|const\|
  ----------------------------------------- -------------------------------------------------------------------------------------------------------------------------------------
:::

------------------------------------------------------------------------

::: {#property-descriptions .classref-descriptions-group .section}
## Property Descriptions

:ref:\`float\<class_float\>\` **depth_far** = `4000.0`{.docutils
.literal} :ref:\`🔗\<class_GLTFCamera_property_depth_far\>\`

- \|void\| **set_depth_far**(value: :ref:\`float\<class_float\>\`)
- :ref:\`float\<class_float\>\` **get_depth_far**()

The distance to the far culling boundary for this camera relative to its
local Z axis, in meters. This maps to glTF\'s `zfar`{.docutils .literal}
property.

------------------------------------------------------------------------

:ref:\`float\<class_float\>\` **depth_near** = `0.05`{.docutils
.literal} :ref:\`🔗\<class_GLTFCamera_property_depth_near\>\`

- \|void\| **set_depth_near**(value: :ref:\`float\<class_float\>\`)
- :ref:\`float\<class_float\>\` **get_depth_near**()

The distance to the near culling boundary for this camera relative to
its local Z axis, in meters. This maps to glTF\'s `znear`{.docutils
.literal} property.

------------------------------------------------------------------------

:ref:\`float\<class_float\>\` **fov** = `1.3089969`{.docutils .literal}
:ref:\`🔗\<class_GLTFCamera_property_fov\>\`

- \|void\| **set_fov**(value: :ref:\`float\<class_float\>\`)
- :ref:\`float\<class_float\>\` **get_fov**()

The FOV of the camera. This class and glTF define the camera FOV in
radians, while Godot uses degrees. This maps to glTF\'s `yfov`{.docutils
.literal} property. This value is only used for perspective cameras,
when :ref:\`perspective\<class_GLTFCamera_property_perspective\>\` is
`true`{.docutils .literal}.

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **perspective** = `true`{.docutils .literal}
:ref:\`🔗\<class_GLTFCamera_property_perspective\>\`

- \|void\| **set_perspective**(value: :ref:\`bool\<class_bool\>\`)
- :ref:\`bool\<class_bool\>\` **get_perspective**()

If `true`{.docutils .literal}, the camera is in perspective mode.
Otherwise, the camera is in orthographic/orthogonal mode. This maps to
glTF\'s camera `type`{.docutils .literal} property. See
:ref:\`Camera3D.projection\<class_Camera3D_property_projection\>\` and
the glTF spec for more information.

------------------------------------------------------------------------

:ref:\`float\<class_float\>\` **size_mag** = `0.5`{.docutils .literal}
:ref:\`🔗\<class_GLTFCamera_property_size_mag\>\`

- \|void\| **set_size_mag**(value: :ref:\`float\<class_float\>\`)
- :ref:\`float\<class_float\>\` **get_size_mag**()

The size of the camera. This class and glTF define the camera size
magnitude as a radius in meters, while Godot defines it as a diameter in
meters. This maps to glTF\'s `ymag`{.docutils .literal} property. This
value is only used for orthographic/orthogonal cameras, when
:ref:\`perspective\<class_GLTFCamera_property_perspective\>\` is
`false`{.docutils .literal}.
:::

------------------------------------------------------------------------

::: {#method-descriptions .classref-descriptions-group .section}
## Method Descriptions

:ref:\`GLTFCamera\<class_GLTFCamera\>\` **from_dictionary**(dictionary:
:ref:\`Dictionary\<class_Dictionary\>\`) \|static\|
:ref:\`🔗\<class_GLTFCamera_method_from_dictionary\>\`

Creates a new GLTFCamera instance by parsing the given
:ref:\`Dictionary\<class_Dictionary\>\`.

------------------------------------------------------------------------

:ref:\`GLTFCamera\<class_GLTFCamera\>\` **from_node**(camera_node:
:ref:\`Camera3D\<class_Camera3D\>\`) \|static\|
:ref:\`🔗\<class_GLTFCamera_method_from_node\>\`

Create a new GLTFCamera instance from the given Godot
:ref:\`Camera3D\<class_Camera3D\>\` node.

------------------------------------------------------------------------

:ref:\`Dictionary\<class_Dictionary\>\` **to_dictionary**() \|const\|
:ref:\`🔗\<class_GLTFCamera_method_to_dictionary\>\`

Serializes this GLTFCamera instance into a
:ref:\`Dictionary\<class_Dictionary\>\`.

------------------------------------------------------------------------

:ref:\`Camera3D\<class_Camera3D\>\` **to_node**() \|const\|
:ref:\`🔗\<class_GLTFCamera_method_to_node\>\`

Converts this GLTFCamera instance into a Godot
:ref:\`Camera3D\<class_Camera3D\>\` node.
:::
:::::::::
::::::::::
