::::::: document
  ------------- ------
  github_url:   hide
  ------------- ------

:::::: {#openxrspatialqueryresultdata .section}
[]{#class-openxrspatialqueryresultdata}

# OpenXRSpatialQueryResultData

**Experimental:** This class may be changed or removed in future
versions.

**Inherits:**
:ref:\`OpenXRSpatialComponentData\<class_OpenXRSpatialComponentData\>\`
**\<** :ref:\`RefCounted\<class_RefCounted\>\` **\<**
:ref:\`Object\<class_Object\>\`

Object for storing the main query result data.

::: {#description .classref-introduction-group .section}
## Description

Object for storing the main query result data when calling
:ref:\`OpenXRSpatialEntityExtension.query_snapshot()\<class_OpenXRSpatialEntityExtension_method_query_snapshot\>\`.
This must always be the first component requested.
:::

::: {#methods .classref-reftable-group .section}
## Methods

  ------------------------------------------------------------------------------------- -------------------------------------------------------------------------------------------------------------------------------------
  :ref:\`int\<class_int\>\`                                                             :ref:\`get_capacity\<class_OpenXRSpatialQueryResultData_method_get_capacity\>\`() \|const\|
  :ref:\`int\<class_int\>\`                                                             :ref:\`get_entity_id\<class_OpenXRSpatialQueryResultData_method_get_entity_id\>\`(index: :ref:\`int\<class_int\>\`) \|const\|
  :ref:\`EntityTrackingState\<enum_OpenXRSpatialEntityTracker_EntityTrackingState\>\`   :ref:\`get_entity_state\<class_OpenXRSpatialQueryResultData_method_get_entity_state\>\`(index: :ref:\`int\<class_int\>\`) \|const\|
  ------------------------------------------------------------------------------------- -------------------------------------------------------------------------------------------------------------------------------------
:::

------------------------------------------------------------------------

::: {#method-descriptions .classref-descriptions-group .section}
## Method Descriptions

:ref:\`int\<class_int\>\` **get_capacity**() \|const\|
:ref:\`🔗\<class_OpenXRSpatialQueryResultData_method_get_capacity\>\`

Returns the number of entities that were retrieved.

------------------------------------------------------------------------

:ref:\`int\<class_int\>\` **get_entity_id**(index:
:ref:\`int\<class_int\>\`) \|const\|
:ref:\`🔗\<class_OpenXRSpatialQueryResultData_method_get_entity_id\>\`

Returns the entity id (`XrSpatialEntityIdEXT`{.docutils .literal}) for
the entity at this `index`{.docutils .literal}.

------------------------------------------------------------------------

:ref:\`EntityTrackingState\<enum_OpenXRSpatialEntityTracker_EntityTrackingState\>\`
**get_entity_state**(index: :ref:\`int\<class_int\>\`) \|const\|
:ref:\`🔗\<class_OpenXRSpatialQueryResultData_method_get_entity_state\>\`

Returns the entity state for the entity at this `index`{.docutils
.literal}.
:::
::::::
:::::::
