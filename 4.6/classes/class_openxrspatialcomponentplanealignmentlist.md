:::::::: document
  ------------- ------
  github_url:   hide
  ------------- ------

::::::: {#openxrspatialcomponentplanealignmentlist .section}
[]{#class-openxrspatialcomponentplanealignmentlist}

# OpenXRSpatialComponentPlaneAlignmentList

**Experimental:** This class may be changed or removed in future
versions.

**Inherits:**
:ref:\`OpenXRSpatialComponentData\<class_OpenXRSpatialComponentData\>\`
**\<** :ref:\`RefCounted\<class_RefCounted\>\` **\<**
:ref:\`Object\<class_Object\>\`

Object for storing the queries plane alignment result data.

::: {#description .classref-introduction-group .section}
## Description

Object for storing the queries plane alignment result data when calling
:ref:\`OpenXRSpatialEntityExtension.query_snapshot()\<class_OpenXRSpatialEntityExtension_method_query_snapshot\>\`.
:::

::: {#methods .classref-reftable-group .section}
## Methods

  ----------------------------------------------------------------------------------------- -------------------------------------------------------------------------------------------------------------------------------------------------------
  :ref:\`PlaneAlignment\<enum_OpenXRSpatialComponentPlaneAlignmentList_PlaneAlignment\>\`   :ref:\`get_plane_alignment\<class_OpenXRSpatialComponentPlaneAlignmentList_method_get_plane_alignment\>\`(index: :ref:\`int\<class_int\>\`) \|const\|
  ----------------------------------------------------------------------------------------- -------------------------------------------------------------------------------------------------------------------------------------------------------
:::

------------------------------------------------------------------------

::: {#enumerations .classref-descriptions-group .section}
## Enumerations

enum **PlaneAlignment**:
:ref:\`🔗\<enum_OpenXRSpatialComponentPlaneAlignmentList_PlaneAlignment\>\`

:ref:\`PlaneAlignment\<enum_OpenXRSpatialComponentPlaneAlignmentList_PlaneAlignment\>\`
**PLANE_ALIGNMENT_HORIZONTAL_UPWARD** = `0`{.docutils .literal}

Plane is facing upward.

:ref:\`PlaneAlignment\<enum_OpenXRSpatialComponentPlaneAlignmentList_PlaneAlignment\>\`
**PLANE_ALIGNMENT_HORIZONTAL_DOWNWARD** = `1`{.docutils .literal}

Plane is facing downwards.

:ref:\`PlaneAlignment\<enum_OpenXRSpatialComponentPlaneAlignmentList_PlaneAlignment\>\`
**PLANE_ALIGNMENT_VERTICAL** = `2`{.docutils .literal}

Plane is vertically aligned.

:ref:\`PlaneAlignment\<enum_OpenXRSpatialComponentPlaneAlignmentList_PlaneAlignment\>\`
**PLANE_ALIGNMENT_ARBITRARY** = `3`{.docutils .literal}

Plane has an arbitrary alignment.
:::

------------------------------------------------------------------------

::: {#method-descriptions .classref-descriptions-group .section}
## Method Descriptions

:ref:\`PlaneAlignment\<enum_OpenXRSpatialComponentPlaneAlignmentList_PlaneAlignment\>\`
**get_plane_alignment**(index: :ref:\`int\<class_int\>\`) \|const\|
:ref:\`🔗\<class_OpenXRSpatialComponentPlaneAlignmentList_method_get_plane_alignment\>\`

Returns the plane alignment for the parent entity at this
`index`{.docutils .literal}.
:::
:::::::
::::::::
