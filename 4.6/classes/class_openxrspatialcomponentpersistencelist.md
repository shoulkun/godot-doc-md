::::::: document
  ------------- ------
  github_url:   hide
  ------------- ------

:::::: {#openxrspatialcomponentpersistencelist .section}
[]{#class-openxrspatialcomponentpersistencelist}

# OpenXRSpatialComponentPersistenceList

**Experimental:** This class may be changed or removed in future
versions.

**Inherits:**
:ref:\`OpenXRSpatialComponentData\<class_OpenXRSpatialComponentData\>\`
**\<** :ref:\`RefCounted\<class_RefCounted\>\` **\<**
:ref:\`Object\<class_Object\>\`

Object for storing the query persistence result data.

::: {#description .classref-introduction-group .section}
## Description

Object for storing the query persistence result data when calling
:ref:\`OpenXRSpatialEntityExtension.query_snapshot()\<class_OpenXRSpatialEntityExtension_method_query_snapshot\>\`.
:::

::: {#methods .classref-reftable-group .section}
## Methods

  --------------------------------- ------------------------------------------------------------------------------------------------------------------------------------------------------
  :ref:\`int\<class_int\>\`         :ref:\`get_persistent_state\<class_OpenXRSpatialComponentPersistenceList_method_get_persistent_state\>\`(index: :ref:\`int\<class_int\>\`) \|const\|
  :ref:\`String\<class_String\>\`   :ref:\`get_persistent_uuid\<class_OpenXRSpatialComponentPersistenceList_method_get_persistent_uuid\>\`(index: :ref:\`int\<class_int\>\`) \|const\|
  --------------------------------- ------------------------------------------------------------------------------------------------------------------------------------------------------
:::

------------------------------------------------------------------------

::: {#method-descriptions .classref-descriptions-group .section}
## Method Descriptions

:ref:\`int\<class_int\>\` **get_persistent_state**(index:
:ref:\`int\<class_int\>\`) \|const\|
:ref:\`🔗\<class_OpenXRSpatialComponentPersistenceList_method_get_persistent_state\>\`

Returns the persistent state (`XrSpatialPersistenceStateEXT`{.docutils
.literal}) for the entity at this `index`{.docutils .literal}.

------------------------------------------------------------------------

:ref:\`String\<class_String\>\` **get_persistent_uuid**(index:
:ref:\`int\<class_int\>\`) \|const\|
:ref:\`🔗\<class_OpenXRSpatialComponentPersistenceList_method_get_persistent_uuid\>\`

Returns the persistent uuid for the entity at this `index`{.docutils
.literal}.
:::
::::::
:::::::
