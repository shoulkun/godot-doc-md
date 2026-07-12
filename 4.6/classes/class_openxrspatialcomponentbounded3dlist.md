::::::: document
  ------------- ------
  github_url:   hide
  ------------- ------

:::::: {#openxrspatialcomponentbounded3dlist .section}
[]{#class-openxrspatialcomponentbounded3dlist}

# OpenXRSpatialComponentBounded3DList

**Experimental:** This class may be changed or removed in future
versions.

**Inherits:**
:ref:\`OpenXRSpatialComponentData\<class_OpenXRSpatialComponentData\>\`
**\<** :ref:\`RefCounted\<class_RefCounted\>\` **\<**
:ref:\`Object\<class_Object\>\`

Object for storing the queries bounded3d result data.

::: {#description .classref-introduction-group .section}
## Description

Object for storing the queries 3d bounding box result data when calling
:ref:\`OpenXRSpatialEntityExtension.query_snapshot()\<class_OpenXRSpatialEntityExtension_method_query_snapshot\>\`.
:::

::: {#methods .classref-reftable-group .section}
## Methods

  ------------------------------------------- ------------------------------------------------------------------------------------------------------------------------------------------
  :ref:\`Transform3D\<class_Transform3D\>\`   :ref:\`get_center_pose\<class_OpenXRSpatialComponentBounded3DList_method_get_center_pose\>\`(index: :ref:\`int\<class_int\>\`) \|const\|
  :ref:\`Vector3\<class_Vector3\>\`           :ref:\`get_size\<class_OpenXRSpatialComponentBounded3DList_method_get_size\>\`(index: :ref:\`int\<class_int\>\`) \|const\|
  ------------------------------------------- ------------------------------------------------------------------------------------------------------------------------------------------
:::

------------------------------------------------------------------------

::: {#method-descriptions .classref-descriptions-group .section}
## Method Descriptions

:ref:\`Transform3D\<class_Transform3D\>\` **get_center_pose**(index:
:ref:\`int\<class_int\>\`) \|const\|
:ref:\`🔗\<class_OpenXRSpatialComponentBounded3DList_method_get_center_pose\>\`

Returns the center of our bounding box for the entity at this
`index`{.docutils .literal}.

------------------------------------------------------------------------

:ref:\`Vector3\<class_Vector3\>\` **get_size**(index:
:ref:\`int\<class_int\>\`) \|const\|
:ref:\`🔗\<class_OpenXRSpatialComponentBounded3DList_method_get_size\>\`

Returns the size of our bounding box for the entity at this
`index`{.docutils .literal}.
:::
::::::
:::::::
