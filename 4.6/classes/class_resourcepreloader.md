::::::: document
  ------------- ------
  github_url:   hide
  ------------- ------

:::::: {#resourcepreloader .section}
[]{#class-resourcepreloader}

# ResourcePreloader

**Inherits:** :ref:\`Node\<class_Node\>\` **\<**
:ref:\`Object\<class_Object\>\`

A node used to preload sub-resources inside a scene.

::: {#description .classref-introduction-group .section}
## Description

This node is used to preload sub-resources inside a scene, so when the
scene is loaded, all the resources are ready to use and can be retrieved
from the preloader. You can add the resources using the
ResourcePreloader tab when the node is selected.

GDScript has a simplified
:ref:\`@GDScript.preload()\<class_@GDScript_method_preload\>\` built-in
method which can be used in most situations, leaving the use of
**ResourcePreloader** for more advanced scenarios.
:::

::: {#methods .classref-reftable-group .section}
## Methods

  ------------------------------------------------------- -----------------------------------------------------------------------------------------------------------------------------------------------------------------------------
  \|void\|                                                :ref:\`add_resource\<class_ResourcePreloader_method_add_resource\>\`(name: :ref:\`StringName\<class_StringName\>\`, resource: :ref:\`Resource\<class_Resource\>\`)
  :ref:\`Resource\<class_Resource\>\`                     :ref:\`get_resource\<class_ResourcePreloader_method_get_resource\>\`(name: :ref:\`StringName\<class_StringName\>\`) \|const\|
  :ref:\`PackedStringArray\<class_PackedStringArray\>\`   :ref:\`get_resource_list\<class_ResourcePreloader_method_get_resource_list\>\`() \|const\|
  :ref:\`bool\<class_bool\>\`                             :ref:\`has_resource\<class_ResourcePreloader_method_has_resource\>\`(name: :ref:\`StringName\<class_StringName\>\`) \|const\|
  \|void\|                                                :ref:\`remove_resource\<class_ResourcePreloader_method_remove_resource\>\`(name: :ref:\`StringName\<class_StringName\>\`)
  \|void\|                                                :ref:\`rename_resource\<class_ResourcePreloader_method_rename_resource\>\`(name: :ref:\`StringName\<class_StringName\>\`, newname: :ref:\`StringName\<class_StringName\>\`)
  ------------------------------------------------------- -----------------------------------------------------------------------------------------------------------------------------------------------------------------------------
:::

------------------------------------------------------------------------

::: {#method-descriptions .classref-descriptions-group .section}
## Method Descriptions

\|void\| **add_resource**(name: :ref:\`StringName\<class_StringName\>\`,
resource: :ref:\`Resource\<class_Resource\>\`)
:ref:\`🔗\<class_ResourcePreloader_method_add_resource\>\`

Adds a resource to the preloader with the given `name`{.docutils
.literal}. If a resource with the given `name`{.docutils .literal}
already exists, the new resource will be renamed to \"`name`{.docutils
.literal} N\" where N is an incrementing number starting from 2.

------------------------------------------------------------------------

:ref:\`Resource\<class_Resource\>\` **get_resource**(name:
:ref:\`StringName\<class_StringName\>\`) \|const\|
:ref:\`🔗\<class_ResourcePreloader_method_get_resource\>\`

Returns the resource associated to `name`{.docutils .literal}.

------------------------------------------------------------------------

:ref:\`PackedStringArray\<class_PackedStringArray\>\`
**get_resource_list**() \|const\|
:ref:\`🔗\<class_ResourcePreloader_method_get_resource_list\>\`

Returns the list of resources inside the preloader.

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **has_resource**(name:
:ref:\`StringName\<class_StringName\>\`) \|const\|
:ref:\`🔗\<class_ResourcePreloader_method_has_resource\>\`

Returns `true`{.docutils .literal} if the preloader contains a resource
associated to `name`{.docutils .literal}.

------------------------------------------------------------------------

\|void\| **remove_resource**(name:
:ref:\`StringName\<class_StringName\>\`)
:ref:\`🔗\<class_ResourcePreloader_method_remove_resource\>\`

Removes the resource associated to `name`{.docutils .literal} from the
preloader.

------------------------------------------------------------------------

\|void\| **rename_resource**(name:
:ref:\`StringName\<class_StringName\>\`, newname:
:ref:\`StringName\<class_StringName\>\`)
:ref:\`🔗\<class_ResourcePreloader_method_rename_resource\>\`

Renames a resource inside the preloader from `name`{.docutils .literal}
to `newname`{.docutils .literal}.
:::
::::::
:::::::
