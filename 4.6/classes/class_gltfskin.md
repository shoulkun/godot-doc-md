::::::::::::::::::::::: document
  ------------- ------
  github_url:   hide
  ------------- ------

:::::::::::::::::::::: {#gltfskin .section}
[]{#class-gltfskin}

# GLTFSkin

**Inherits:** :ref:\`Resource\<class_Resource\>\` **\<**
:ref:\`RefCounted\<class_RefCounted\>\` **\<**
:ref:\`Object\<class_Object\>\`

::: {.contribute .docutils .container}
There is currently no description for this class. Please help us by
[contributing
one](https://contributing.godotengine.org/en/latest/documentation/class_reference.html){.reference
.external}!
:::

::: {#tutorials .classref-introduction-group .section}
## Tutorials

- :doc:\`Runtime file loading and saving
  \<../tutorials/io/runtime_file_loading_and_saving\>\`
:::

::: {#properties .classref-reftable-group .section}
## Properties

  ----------------------------------------------------- --------------------------------------------------------------------- ------------------------------------------
  :ref:\`Skin\<class_Skin\>\`                           :ref:\`godot_skin\<class_GLTFSkin_property_godot_skin\>\`              
  :ref:\`PackedInt32Array\<class_PackedInt32Array\>\`   :ref:\`joints\<class_GLTFSkin_property_joints\>\`                     `PackedInt32Array()`{.docutils .literal}
  :ref:\`PackedInt32Array\<class_PackedInt32Array\>\`   :ref:\`joints_original\<class_GLTFSkin_property_joints_original\>\`   `PackedInt32Array()`{.docutils .literal}
  :ref:\`PackedInt32Array\<class_PackedInt32Array\>\`   :ref:\`non_joints\<class_GLTFSkin_property_non_joints\>\`             `PackedInt32Array()`{.docutils .literal}
  :ref:\`PackedInt32Array\<class_PackedInt32Array\>\`   :ref:\`roots\<class_GLTFSkin_property_roots\>\`                       `PackedInt32Array()`{.docutils .literal}
  :ref:\`int\<class_int\>\`                             :ref:\`skeleton\<class_GLTFSkin_property_skeleton\>\`                 [`-1`{.docutils .literal}](.pre)
  :ref:\`int\<class_int\>\`                             :ref:\`skin_root\<class_GLTFSkin_property_skin_root\>\`               [`-1`{.docutils .literal}](.pre)
  ----------------------------------------------------- --------------------------------------------------------------------- ------------------------------------------
:::

::: {#methods .classref-reftable-group .section}
## Methods

  ---------------------------------------------------------------------------- ------------------------------------------------------------------------------------------------------------------------------------------------------------------
  :ref:\`Array\<class_Array\>\`\[:ref:\`Transform3D\<class_Transform3D\>\`\]   :ref:\`get_inverse_binds\<class_GLTFSkin_method_get_inverse_binds\>\`()
  :ref:\`Dictionary\<class_Dictionary\>\`                                      :ref:\`get_joint_i_to_bone_i\<class_GLTFSkin_method_get_joint_i_to_bone_i\>\`()
  :ref:\`Dictionary\<class_Dictionary\>\`                                      :ref:\`get_joint_i_to_name\<class_GLTFSkin_method_get_joint_i_to_name\>\`()
  \|void\|                                                                     :ref:\`set_inverse_binds\<class_GLTFSkin_method_set_inverse_binds\>\`(inverse_binds: :ref:\`Array\<class_Array\>\`\[:ref:\`Transform3D\<class_Transform3D\>\`\])
  \|void\|                                                                     :ref:\`set_joint_i_to_bone_i\<class_GLTFSkin_method_set_joint_i_to_bone_i\>\`(joint_i_to_bone_i: :ref:\`Dictionary\<class_Dictionary\>\`)
  \|void\|                                                                     :ref:\`set_joint_i_to_name\<class_GLTFSkin_method_set_joint_i_to_name\>\`(joint_i_to_name: :ref:\`Dictionary\<class_Dictionary\>\`)
  ---------------------------------------------------------------------------- ------------------------------------------------------------------------------------------------------------------------------------------------------------------
:::

------------------------------------------------------------------------

:::::::::: {#property-descriptions .classref-descriptions-group .section}
## Property Descriptions

:ref:\`Skin\<class_Skin\>\` **godot_skin**
:ref:\`🔗\<class_GLTFSkin_property_godot_skin\>\`

- \|void\| **set_godot_skin**(value: :ref:\`Skin\<class_Skin\>\`)
- :ref:\`Skin\<class_Skin\>\` **get_godot_skin**()

::: {.contribute .docutils .container}
There is currently no description for this property. Please help us by
[contributing
one](https://contributing.godotengine.org/en/latest/documentation/class_reference.html){.reference
.external}!
:::

------------------------------------------------------------------------

:ref:\`PackedInt32Array\<class_PackedInt32Array\>\` **joints** =
`PackedInt32Array()`{.docutils .literal}
:ref:\`🔗\<class_GLTFSkin_property_joints\>\`

- \|void\| **set_joints**(value:
  :ref:\`PackedInt32Array\<class_PackedInt32Array\>\`)
- :ref:\`PackedInt32Array\<class_PackedInt32Array\>\` **get_joints**()

::: {.contribute .docutils .container}
There is currently no description for this property. Please help us by
[contributing
one](https://contributing.godotengine.org/en/latest/documentation/class_reference.html){.reference
.external}!
:::

**Note:** The returned array is *copied* and any changes to it will not
update the original property value. See
:ref:\`PackedInt32Array\<class_PackedInt32Array\>\` for more details.

------------------------------------------------------------------------

:ref:\`PackedInt32Array\<class_PackedInt32Array\>\` **joints_original**
= `PackedInt32Array()`{.docutils .literal}
:ref:\`🔗\<class_GLTFSkin_property_joints_original\>\`

- \|void\| **set_joints_original**(value:
  :ref:\`PackedInt32Array\<class_PackedInt32Array\>\`)
- :ref:\`PackedInt32Array\<class_PackedInt32Array\>\`
  **get_joints_original**()

::: {.contribute .docutils .container}
There is currently no description for this property. Please help us by
[contributing
one](https://contributing.godotengine.org/en/latest/documentation/class_reference.html){.reference
.external}!
:::

**Note:** The returned array is *copied* and any changes to it will not
update the original property value. See
:ref:\`PackedInt32Array\<class_PackedInt32Array\>\` for more details.

------------------------------------------------------------------------

:ref:\`PackedInt32Array\<class_PackedInt32Array\>\` **non_joints** =
`PackedInt32Array()`{.docutils .literal}
:ref:\`🔗\<class_GLTFSkin_property_non_joints\>\`

- \|void\| **set_non_joints**(value:
  :ref:\`PackedInt32Array\<class_PackedInt32Array\>\`)
- :ref:\`PackedInt32Array\<class_PackedInt32Array\>\`
  **get_non_joints**()

::: {.contribute .docutils .container}
There is currently no description for this property. Please help us by
[contributing
one](https://contributing.godotengine.org/en/latest/documentation/class_reference.html){.reference
.external}!
:::

**Note:** The returned array is *copied* and any changes to it will not
update the original property value. See
:ref:\`PackedInt32Array\<class_PackedInt32Array\>\` for more details.

------------------------------------------------------------------------

:ref:\`PackedInt32Array\<class_PackedInt32Array\>\` **roots** =
`PackedInt32Array()`{.docutils .literal}
:ref:\`🔗\<class_GLTFSkin_property_roots\>\`

- \|void\| **set_roots**(value:
  :ref:\`PackedInt32Array\<class_PackedInt32Array\>\`)
- :ref:\`PackedInt32Array\<class_PackedInt32Array\>\` **get_roots**()

::: {.contribute .docutils .container}
There is currently no description for this property. Please help us by
[contributing
one](https://contributing.godotengine.org/en/latest/documentation/class_reference.html){.reference
.external}!
:::

**Note:** The returned array is *copied* and any changes to it will not
update the original property value. See
:ref:\`PackedInt32Array\<class_PackedInt32Array\>\` for more details.

------------------------------------------------------------------------

:ref:\`int\<class_int\>\` **skeleton** = [`-1`{.docutils
.literal}](.pre) :ref:\`🔗\<class_GLTFSkin_property_skeleton\>\`

- \|void\| **set_skeleton**(value: :ref:\`int\<class_int\>\`)
- :ref:\`int\<class_int\>\` **get_skeleton**()

::: {.contribute .docutils .container}
There is currently no description for this property. Please help us by
[contributing
one](https://contributing.godotengine.org/en/latest/documentation/class_reference.html){.reference
.external}!
:::

------------------------------------------------------------------------

:ref:\`int\<class_int\>\` **skin_root** = [`-1`{.docutils
.literal}](.pre) :ref:\`🔗\<class_GLTFSkin_property_skin_root\>\`

- \|void\| **set_skin_root**(value: :ref:\`int\<class_int\>\`)
- :ref:\`int\<class_int\>\` **get_skin_root**()

::: {.contribute .docutils .container}
There is currently no description for this property. Please help us by
[contributing
one](https://contributing.godotengine.org/en/latest/documentation/class_reference.html){.reference
.external}!
:::
::::::::::

------------------------------------------------------------------------

::::::::: {#method-descriptions .classref-descriptions-group .section}
## Method Descriptions

:ref:\`Array\<class_Array\>\`\[:ref:\`Transform3D\<class_Transform3D\>\`\]
**get_inverse_binds**()
:ref:\`🔗\<class_GLTFSkin_method_get_inverse_binds\>\`

::: {.contribute .docutils .container}
There is currently no description for this method. Please help us by
[contributing
one](https://contributing.godotengine.org/en/latest/documentation/class_reference.html){.reference
.external}!
:::

------------------------------------------------------------------------

:ref:\`Dictionary\<class_Dictionary\>\` **get_joint_i_to_bone_i**()
:ref:\`🔗\<class_GLTFSkin_method_get_joint_i_to_bone_i\>\`

::: {.contribute .docutils .container}
There is currently no description for this method. Please help us by
[contributing
one](https://contributing.godotengine.org/en/latest/documentation/class_reference.html){.reference
.external}!
:::

------------------------------------------------------------------------

:ref:\`Dictionary\<class_Dictionary\>\` **get_joint_i_to_name**()
:ref:\`🔗\<class_GLTFSkin_method_get_joint_i_to_name\>\`

::: {.contribute .docutils .container}
There is currently no description for this method. Please help us by
[contributing
one](https://contributing.godotengine.org/en/latest/documentation/class_reference.html){.reference
.external}!
:::

------------------------------------------------------------------------

\|void\| **set_inverse_binds**(inverse_binds:
:ref:\`Array\<class_Array\>\`\[:ref:\`Transform3D\<class_Transform3D\>\`\])
:ref:\`🔗\<class_GLTFSkin_method_set_inverse_binds\>\`

::: {.contribute .docutils .container}
There is currently no description for this method. Please help us by
[contributing
one](https://contributing.godotengine.org/en/latest/documentation/class_reference.html){.reference
.external}!
:::

------------------------------------------------------------------------

\|void\| **set_joint_i_to_bone_i**(joint_i_to_bone_i:
:ref:\`Dictionary\<class_Dictionary\>\`)
:ref:\`🔗\<class_GLTFSkin_method_set_joint_i_to_bone_i\>\`

::: {.contribute .docutils .container}
There is currently no description for this method. Please help us by
[contributing
one](https://contributing.godotengine.org/en/latest/documentation/class_reference.html){.reference
.external}!
:::

------------------------------------------------------------------------

\|void\| **set_joint_i_to_name**(joint_i_to_name:
:ref:\`Dictionary\<class_Dictionary\>\`)
:ref:\`🔗\<class_GLTFSkin_method_set_joint_i_to_name\>\`

::: {.contribute .docutils .container}
There is currently no description for this method. Please help us by
[contributing
one](https://contributing.godotengine.org/en/latest/documentation/class_reference.html){.reference
.external}!
:::
:::::::::
::::::::::::::::::::::
:::::::::::::::::::::::
