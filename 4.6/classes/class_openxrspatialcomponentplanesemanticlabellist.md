:::::::: document
  ------------- ------
  github_url:   hide
  ------------- ------

::::::: {#openxrspatialcomponentplanesemanticlabellist .section}
[]{#class-openxrspatialcomponentplanesemanticlabellist}

# OpenXRSpatialComponentPlaneSemanticLabelList

**Experimental:** This class may be changed or removed in future
versions.

**Inherits:**
:ref:\`OpenXRSpatialComponentData\<class_OpenXRSpatialComponentData\>\`
**\<** :ref:\`RefCounted\<class_RefCounted\>\` **\<**
:ref:\`Object\<class_Object\>\`

Object for storing the queries plane semantic label result data.

::: {#description .classref-introduction-group .section}
## Description

Object for storing the queries plane semantic label result data when
calling
:ref:\`OpenXRSpatialEntityExtension.query_snapshot()\<class_OpenXRSpatialEntityExtension_method_query_snapshot\>\`.
:::

::: {#methods .classref-reftable-group .section}
## Methods

  ----------------------------------------------------------------------------------------------------- ---------------------------------------------------------------------------------------------------------------------------------------------------------------------
  :ref:\`PlaneSemanticLabel\<enum_OpenXRSpatialComponentPlaneSemanticLabelList_PlaneSemanticLabel\>\`   :ref:\`get_plane_semantic_label\<class_OpenXRSpatialComponentPlaneSemanticLabelList_method_get_plane_semantic_label\>\`(index: :ref:\`int\<class_int\>\`) \|const\|
  ----------------------------------------------------------------------------------------------------- ---------------------------------------------------------------------------------------------------------------------------------------------------------------------
:::

------------------------------------------------------------------------

::: {#enumerations .classref-descriptions-group .section}
## Enumerations

enum **PlaneSemanticLabel**:
:ref:\`🔗\<enum_OpenXRSpatialComponentPlaneSemanticLabelList_PlaneSemanticLabel\>\`

:ref:\`PlaneSemanticLabel\<enum_OpenXRSpatialComponentPlaneSemanticLabelList_PlaneSemanticLabel\>\`
**PLANE_SEMANTIC_LABEL_UNCATEGORIZED** = `1`{.docutils .literal}

Uncategorized plane.

:ref:\`PlaneSemanticLabel\<enum_OpenXRSpatialComponentPlaneSemanticLabelList_PlaneSemanticLabel\>\`
**PLANE_SEMANTIC_LABEL_FLOOR** = `2`{.docutils .literal}

Plane represents a floor.

:ref:\`PlaneSemanticLabel\<enum_OpenXRSpatialComponentPlaneSemanticLabelList_PlaneSemanticLabel\>\`
**PLANE_SEMANTIC_LABEL_WALL** = `3`{.docutils .literal}

Plane represents a wall.

:ref:\`PlaneSemanticLabel\<enum_OpenXRSpatialComponentPlaneSemanticLabelList_PlaneSemanticLabel\>\`
**PLANE_SEMANTIC_LABEL_CEILING** = `4`{.docutils .literal}

Plane represents a ceiling.

:ref:\`PlaneSemanticLabel\<enum_OpenXRSpatialComponentPlaneSemanticLabelList_PlaneSemanticLabel\>\`
**PLANE_SEMANTIC_LABEL_TABLE** = `5`{.docutils .literal}

Plane represents the surface of a table.
:::

------------------------------------------------------------------------

::: {#method-descriptions .classref-descriptions-group .section}
## Method Descriptions

:ref:\`PlaneSemanticLabel\<enum_OpenXRSpatialComponentPlaneSemanticLabelList_PlaneSemanticLabel\>\`
**get_plane_semantic_label**(index: :ref:\`int\<class_int\>\`) \|const\|
:ref:\`🔗\<class_OpenXRSpatialComponentPlaneSemanticLabelList_method_get_plane_semantic_label\>\`

Returns the plane semantic label for the parent entity at this
`index`{.docutils .literal}.
:::
:::::::
::::::::
