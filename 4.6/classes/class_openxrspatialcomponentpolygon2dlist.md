::::::: document
  ------------- ------
  github_url:   hide
  ------------- ------

:::::: {#openxrspatialcomponentpolygon2dlist .section}
[]{#class-openxrspatialcomponentpolygon2dlist}

# OpenXRSpatialComponentPolygon2DList

**Experimental:** This class may be changed or removed in future
versions.

**Inherits:**
:ref:\`OpenXRSpatialComponentData\<class_OpenXRSpatialComponentData\>\`
**\<** :ref:\`RefCounted\<class_RefCounted\>\` **\<**
:ref:\`Object\<class_Object\>\`

Object for storing the queries polygon2d result data.

::: {#description .classref-introduction-group .section}
## Description

Object for storing the queries 2D polygon result data when calling
:ref:\`OpenXRSpatialEntityExtension.query_snapshot()\<class_OpenXRSpatialEntityExtension_method_query_snapshot\>\`.
:::

::: {#methods .classref-reftable-group .section}
## Methods

  --------------------------------------------------------- -------------------------------------------------------------------------------------------------------------------------------------------------------------------------
  :ref:\`Transform3D\<class_Transform3D\>\`                 :ref:\`get_transform\<class_OpenXRSpatialComponentPolygon2DList_method_get_transform\>\`(index: :ref:\`int\<class_int\>\`) \|const\|
  :ref:\`PackedVector2Array\<class_PackedVector2Array\>\`   :ref:\`get_vertices\<class_OpenXRSpatialComponentPolygon2DList_method_get_vertices\>\`(snapshot: :ref:\`RID\<class_RID\>\`, index: :ref:\`int\<class_int\>\`) \|const\|
  --------------------------------------------------------- -------------------------------------------------------------------------------------------------------------------------------------------------------------------------
:::

------------------------------------------------------------------------

::: {#method-descriptions .classref-descriptions-group .section}
## Method Descriptions

:ref:\`Transform3D\<class_Transform3D\>\` **get_transform**(index:
:ref:\`int\<class_int\>\`) \|const\|
:ref:\`🔗\<class_OpenXRSpatialComponentPolygon2DList_method_get_transform\>\`

Returns the transform for positioning our polygon for the entity at this
`index`{.docutils .literal}.

------------------------------------------------------------------------

:ref:\`PackedVector2Array\<class_PackedVector2Array\>\`
**get_vertices**(snapshot: :ref:\`RID\<class_RID\>\`, index:
:ref:\`int\<class_int\>\`) \|const\|
:ref:\`🔗\<class_OpenXRSpatialComponentPolygon2DList_method_get_vertices\>\`

Returns the polygon vertices for the entity at this `index`{.docutils
.literal}.
:::
::::::
:::::::
