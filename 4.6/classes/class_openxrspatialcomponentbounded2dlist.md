::::::: document
  ------------- ------
  github_url:   hide
  ------------- ------

:::::: {#openxrspatialcomponentbounded2dlist .section}
[]{#class-openxrspatialcomponentbounded2dlist}

# OpenXRSpatialComponentBounded2DList

**Experimental:** This class may be changed or removed in future
versions.

**Inherits:**
:ref:\`OpenXRSpatialComponentData\<class_OpenXRSpatialComponentData\>\`
**\<** :ref:\`RefCounted\<class_RefCounted\>\` **\<**
:ref:\`Object\<class_Object\>\`

Object for storing the queries bounded2d result data.

::: {#description .classref-introduction-group .section}
## Description

Object for storing the queries 2D bounding rectangle result data when
calling
:ref:\`OpenXRSpatialEntityExtension.query_snapshot()\<class_OpenXRSpatialEntityExtension_method_query_snapshot\>\`.
:::

::: {#methods .classref-reftable-group .section}
## Methods

  ------------------------------------------- ------------------------------------------------------------------------------------------------------------------------------------------
  :ref:\`Transform3D\<class_Transform3D\>\`   :ref:\`get_center_pose\<class_OpenXRSpatialComponentBounded2DList_method_get_center_pose\>\`(index: :ref:\`int\<class_int\>\`) \|const\|
  :ref:\`Vector2\<class_Vector2\>\`           :ref:\`get_size\<class_OpenXRSpatialComponentBounded2DList_method_get_size\>\`(index: :ref:\`int\<class_int\>\`) \|const\|
  ------------------------------------------- ------------------------------------------------------------------------------------------------------------------------------------------
:::

------------------------------------------------------------------------

::: {#method-descriptions .classref-descriptions-group .section}
## Method Descriptions

:ref:\`Transform3D\<class_Transform3D\>\` **get_center_pose**(index:
:ref:\`int\<class_int\>\`) \|const\|
:ref:\`🔗\<class_OpenXRSpatialComponentBounded2DList_method_get_center_pose\>\`

Returns the center of our bounding rectangle for the entity at this
`index`{.docutils .literal}.

------------------------------------------------------------------------

:ref:\`Vector2\<class_Vector2\>\` **get_size**(index:
:ref:\`int\<class_int\>\`) \|const\|
:ref:\`🔗\<class_OpenXRSpatialComponentBounded2DList_method_get_size\>\`

Returns the size of our bounding rectangle for the entity at this
`index`{.docutils .literal}.
:::
::::::
:::::::
