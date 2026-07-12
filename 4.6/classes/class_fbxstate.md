::::::: document
  ------------- ------
  github_url:   hide
  ------------- ------

:::::: {#fbxstate .section}
[]{#class-fbxstate}

# FBXState

**Experimental:** This class may be changed or removed in future
versions.

**Inherits:** :ref:\`GLTFState\<class_GLTFState\>\` **\<**
:ref:\`Resource\<class_Resource\>\` **\<**
:ref:\`RefCounted\<class_RefCounted\>\` **\<**
:ref:\`Object\<class_Object\>\`

::: {#description .classref-introduction-group .section}
## Description

The FBXState handles the state data imported from FBX files.
:::

::: {#properties .classref-reftable-group .section}
## Properties

  ----------------------------- --------------------------------------------------------------------------------------------- -----------------------------
  :ref:\`bool\<class_bool\>\`   :ref:\`allow_geometry_helper_nodes\<class_FBXState_property_allow_geometry_helper_nodes\>\`   `false`{.docutils .literal}
  ----------------------------- --------------------------------------------------------------------------------------------- -----------------------------
:::

------------------------------------------------------------------------

::: {#property-descriptions .classref-descriptions-group .section}
## Property Descriptions

:ref:\`bool\<class_bool\>\` **allow_geometry_helper_nodes** =
`false`{.docutils .literal}
:ref:\`🔗\<class_FBXState_property_allow_geometry_helper_nodes\>\`

- \|void\| **set_allow_geometry_helper_nodes**(value:
  :ref:\`bool\<class_bool\>\`)
- :ref:\`bool\<class_bool\>\` **get_allow_geometry_helper_nodes**()

If `true`{.docutils .literal}, the import process used auxiliary nodes
called geometry helper nodes. These nodes help preserve the pivots and
transformations of the original 3D model during import.
:::
::::::
:::::::
