::::::: document
  ------------- ------
  github_url:   hide
  ------------- ------

:::::: {#openxrspatialcomponentmesh2dlist .section}
[]{#class-openxrspatialcomponentmesh2dlist}

# OpenXRSpatialComponentMesh2DList

**Experimental:** This class may be changed or removed in future
versions.

**Inherits:**
:ref:\`OpenXRSpatialComponentData\<class_OpenXRSpatialComponentData\>\`
**\<** :ref:\`RefCounted\<class_RefCounted\>\` **\<**
:ref:\`Object\<class_Object\>\`

Object for storing the queries mesh2d result data.

::: {#description .classref-introduction-group .section}
## Description

Object for storing the queries 2D mesh result data when calling
:ref:\`OpenXRSpatialEntityExtension.query_snapshot()\<class_OpenXRSpatialEntityExtension_method_query_snapshot\>\`.
:::

::: {#methods .classref-reftable-group .section}
## Methods

  --------------------------------------------------------- ----------------------------------------------------------------------------------------------------------------------------------------------------------------------
  :ref:\`PackedInt32Array\<class_PackedInt32Array\>\`       :ref:\`get_indices\<class_OpenXRSpatialComponentMesh2DList_method_get_indices\>\`(snapshot: :ref:\`RID\<class_RID\>\`, index: :ref:\`int\<class_int\>\`) \|const\|
  :ref:\`Transform3D\<class_Transform3D\>\`                 :ref:\`get_transform\<class_OpenXRSpatialComponentMesh2DList_method_get_transform\>\`(index: :ref:\`int\<class_int\>\`) \|const\|
  :ref:\`PackedVector2Array\<class_PackedVector2Array\>\`   :ref:\`get_vertices\<class_OpenXRSpatialComponentMesh2DList_method_get_vertices\>\`(snapshot: :ref:\`RID\<class_RID\>\`, index: :ref:\`int\<class_int\>\`) \|const\|
  --------------------------------------------------------- ----------------------------------------------------------------------------------------------------------------------------------------------------------------------
:::

------------------------------------------------------------------------

::: {#method-descriptions .classref-descriptions-group .section}
## Method Descriptions

:ref:\`PackedInt32Array\<class_PackedInt32Array\>\`
**get_indices**(snapshot: :ref:\`RID\<class_RID\>\`, index:
:ref:\`int\<class_int\>\`) \|const\|
:ref:\`🔗\<class_OpenXRSpatialComponentMesh2DList_method_get_indices\>\`

Returns the mesh indices for the entity at this `index`{.docutils
.literal}.

------------------------------------------------------------------------

:ref:\`Transform3D\<class_Transform3D\>\` **get_transform**(index:
:ref:\`int\<class_int\>\`) \|const\|
:ref:\`🔗\<class_OpenXRSpatialComponentMesh2DList_method_get_transform\>\`

Returns the transform for positioning our mesh for the entity at this
`index`{.docutils .literal}.

------------------------------------------------------------------------

:ref:\`PackedVector2Array\<class_PackedVector2Array\>\`
**get_vertices**(snapshot: :ref:\`RID\<class_RID\>\`, index:
:ref:\`int\<class_int\>\`) \|const\|
:ref:\`🔗\<class_OpenXRSpatialComponentMesh2DList_method_get_vertices\>\`

Returns the mesh vertices for the entity at this `index`{.docutils
.literal}.
:::
::::::
:::::::
