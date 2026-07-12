::::::: document
  ------------- ------
  github_url:   hide
  ------------- ------

:::::: {#openxrspatialcomponentmesh3dlist .section}
[]{#class-openxrspatialcomponentmesh3dlist}

# OpenXRSpatialComponentMesh3DList

**Experimental:** This class may be changed or removed in future
versions.

**Inherits:**
:ref:\`OpenXRSpatialComponentData\<class_OpenXRSpatialComponentData\>\`
**\<** :ref:\`RefCounted\<class_RefCounted\>\` **\<**
:ref:\`Object\<class_Object\>\`

Object for storing the queries mesh3d result data.

::: {#description .classref-introduction-group .section}
## Description

Object for storing the queries 3d mesh result data when calling
:ref:\`OpenXRSpatialEntityExtension.query_snapshot()\<class_OpenXRSpatialEntityExtension_method_query_snapshot\>\`.
:::

::: {#methods .classref-reftable-group .section}
## Methods

  ------------------------------------------- -----------------------------------------------------------------------------------------------------------------------------------
  :ref:\`Mesh\<class_Mesh\>\`                 :ref:\`get_mesh\<class_OpenXRSpatialComponentMesh3DList_method_get_mesh\>\`(index: :ref:\`int\<class_int\>\`) \|const\|
  :ref:\`Transform3D\<class_Transform3D\>\`   :ref:\`get_transform\<class_OpenXRSpatialComponentMesh3DList_method_get_transform\>\`(index: :ref:\`int\<class_int\>\`) \|const\|
  ------------------------------------------- -----------------------------------------------------------------------------------------------------------------------------------
:::

------------------------------------------------------------------------

::: {#method-descriptions .classref-descriptions-group .section}
## Method Descriptions

:ref:\`Mesh\<class_Mesh\>\` **get_mesh**(index:
:ref:\`int\<class_int\>\`) \|const\|
:ref:\`🔗\<class_OpenXRSpatialComponentMesh3DList_method_get_mesh\>\`

Returns the mesh for the entity at this `index`{.docutils .literal}.

------------------------------------------------------------------------

:ref:\`Transform3D\<class_Transform3D\>\` **get_transform**(index:
:ref:\`int\<class_int\>\`) \|const\|
:ref:\`🔗\<class_OpenXRSpatialComponentMesh3DList_method_get_transform\>\`

Returns the transform for positioning our mesh for the entity at this
`index`{.docutils .literal}.
:::
::::::
:::::::
