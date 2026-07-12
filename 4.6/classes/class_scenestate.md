:::::::: document
  ------------- ------
  github_url:   hide
  ------------- ------

::::::: {#scenestate .section}
[]{#class-scenestate}

# SceneState

**Inherits:** :ref:\`RefCounted\<class_RefCounted\>\` **\<**
:ref:\`Object\<class_Object\>\`

Provides access to a scene file\'s information.

::: {#description .classref-introduction-group .section}
## Description

Maintains a list of resources, nodes, exported and overridden
properties, and built-in scripts associated with a scene. They cannot be
modified from a **SceneState**, only accessed. Useful for peeking into
what a :ref:\`PackedScene\<class_PackedScene\>\` contains without
instantiating it.

This class cannot be instantiated directly, it is retrieved for a given
scene as the result of
:ref:\`PackedScene.get_state()\<class_PackedScene_method_get_state\>\`.
:::

::: {#methods .classref-reftable-group .section}
## Methods

  ------------------------------------------------------- --------------------------------------------------------------------------------------------------------------------------------------------------------------------
  :ref:\`SceneState\<class_SceneState\>\`                 :ref:\`get_base_scene_state\<class_SceneState_method_get_base_scene_state\>\`() \|const\|
  :ref:\`Array\<class_Array\>\`                           :ref:\`get_connection_binds\<class_SceneState_method_get_connection_binds\>\`(idx: :ref:\`int\<class_int\>\`) \|const\|
  :ref:\`int\<class_int\>\`                               :ref:\`get_connection_count\<class_SceneState_method_get_connection_count\>\`() \|const\|
  :ref:\`int\<class_int\>\`                               :ref:\`get_connection_flags\<class_SceneState_method_get_connection_flags\>\`(idx: :ref:\`int\<class_int\>\`) \|const\|
  :ref:\`StringName\<class_StringName\>\`                 :ref:\`get_connection_method\<class_SceneState_method_get_connection_method\>\`(idx: :ref:\`int\<class_int\>\`) \|const\|
  :ref:\`StringName\<class_StringName\>\`                 :ref:\`get_connection_signal\<class_SceneState_method_get_connection_signal\>\`(idx: :ref:\`int\<class_int\>\`) \|const\|
  :ref:\`NodePath\<class_NodePath\>\`                     :ref:\`get_connection_source\<class_SceneState_method_get_connection_source\>\`(idx: :ref:\`int\<class_int\>\`) \|const\|
  :ref:\`NodePath\<class_NodePath\>\`                     :ref:\`get_connection_target\<class_SceneState_method_get_connection_target\>\`(idx: :ref:\`int\<class_int\>\`) \|const\|
  :ref:\`int\<class_int\>\`                               :ref:\`get_connection_unbinds\<class_SceneState_method_get_connection_unbinds\>\`(idx: :ref:\`int\<class_int\>\`) \|const\|
  :ref:\`int\<class_int\>\`                               :ref:\`get_node_count\<class_SceneState_method_get_node_count\>\`() \|const\|
  :ref:\`PackedStringArray\<class_PackedStringArray\>\`   :ref:\`get_node_groups\<class_SceneState_method_get_node_groups\>\`(idx: :ref:\`int\<class_int\>\`) \|const\|
  :ref:\`int\<class_int\>\`                               :ref:\`get_node_index\<class_SceneState_method_get_node_index\>\`(idx: :ref:\`int\<class_int\>\`) \|const\|
  :ref:\`PackedScene\<class_PackedScene\>\`               :ref:\`get_node_instance\<class_SceneState_method_get_node_instance\>\`(idx: :ref:\`int\<class_int\>\`) \|const\|
  :ref:\`String\<class_String\>\`                         :ref:\`get_node_instance_placeholder\<class_SceneState_method_get_node_instance_placeholder\>\`(idx: :ref:\`int\<class_int\>\`) \|const\|
  :ref:\`StringName\<class_StringName\>\`                 :ref:\`get_node_name\<class_SceneState_method_get_node_name\>\`(idx: :ref:\`int\<class_int\>\`) \|const\|
  :ref:\`NodePath\<class_NodePath\>\`                     :ref:\`get_node_owner_path\<class_SceneState_method_get_node_owner_path\>\`(idx: :ref:\`int\<class_int\>\`) \|const\|
  :ref:\`NodePath\<class_NodePath\>\`                     :ref:\`get_node_path\<class_SceneState_method_get_node_path\>\`(idx: :ref:\`int\<class_int\>\`, for_parent: :ref:\`bool\<class_bool\>\` = false) \|const\|
  :ref:\`int\<class_int\>\`                               :ref:\`get_node_property_count\<class_SceneState_method_get_node_property_count\>\`(idx: :ref:\`int\<class_int\>\`) \|const\|
  :ref:\`StringName\<class_StringName\>\`                 :ref:\`get_node_property_name\<class_SceneState_method_get_node_property_name\>\`(idx: :ref:\`int\<class_int\>\`, prop_idx: :ref:\`int\<class_int\>\`) \|const\|
  :ref:\`Variant\<class_Variant\>\`                       :ref:\`get_node_property_value\<class_SceneState_method_get_node_property_value\>\`(idx: :ref:\`int\<class_int\>\`, prop_idx: :ref:\`int\<class_int\>\`) \|const\|
  :ref:\`StringName\<class_StringName\>\`                 :ref:\`get_node_type\<class_SceneState_method_get_node_type\>\`(idx: :ref:\`int\<class_int\>\`) \|const\|
  :ref:\`String\<class_String\>\`                         :ref:\`get_path\<class_SceneState_method_get_path\>\`() \|const\|
  :ref:\`bool\<class_bool\>\`                             :ref:\`is_node_instance_placeholder\<class_SceneState_method_is_node_instance_placeholder\>\`(idx: :ref:\`int\<class_int\>\`) \|const\|
  ------------------------------------------------------- --------------------------------------------------------------------------------------------------------------------------------------------------------------------
:::

------------------------------------------------------------------------

::: {#enumerations .classref-descriptions-group .section}
## Enumerations

enum **GenEditState**: :ref:\`🔗\<enum_SceneState_GenEditState\>\`

:ref:\`GenEditState\<enum_SceneState_GenEditState\>\`
**GEN_EDIT_STATE_DISABLED** = `0`{.docutils .literal}

If passed to
:ref:\`PackedScene.instantiate()\<class_PackedScene_method_instantiate\>\`,
blocks edits to the scene state.

:ref:\`GenEditState\<enum_SceneState_GenEditState\>\`
**GEN_EDIT_STATE_INSTANCE** = `1`{.docutils .literal}

If passed to
:ref:\`PackedScene.instantiate()\<class_PackedScene_method_instantiate\>\`,
provides inherited scene resources to the local scene.

**Note:** Only available in editor builds.

:ref:\`GenEditState\<enum_SceneState_GenEditState\>\`
**GEN_EDIT_STATE_MAIN** = `2`{.docutils .literal}

If passed to
:ref:\`PackedScene.instantiate()\<class_PackedScene_method_instantiate\>\`,
provides local scene resources to the local scene. Only the main scene
should receive the main edit state.

**Note:** Only available in editor builds.

:ref:\`GenEditState\<enum_SceneState_GenEditState\>\`
**GEN_EDIT_STATE_MAIN_INHERITED** = `3`{.docutils .literal}

If passed to
:ref:\`PackedScene.instantiate()\<class_PackedScene_method_instantiate\>\`,
it\'s similar to
:ref:\`GEN_EDIT_STATE_MAIN\<class_SceneState_constant_GEN_EDIT_STATE_MAIN\>\`,
but for the case where the scene is being instantiated to be the base of
another one.

**Note:** Only available in editor builds.
:::

------------------------------------------------------------------------

::: {#method-descriptions .classref-descriptions-group .section}
## Method Descriptions

:ref:\`SceneState\<class_SceneState\>\` **get_base_scene_state**()
\|const\| :ref:\`🔗\<class_SceneState_method_get_base_scene_state\>\`

Returns the **SceneState** of the scene that this scene inherits from,
or `null`{.docutils .literal} if it doesn\'t inherit from any scene.

------------------------------------------------------------------------

:ref:\`Array\<class_Array\>\` **get_connection_binds**(idx:
:ref:\`int\<class_int\>\`) \|const\|
:ref:\`🔗\<class_SceneState_method_get_connection_binds\>\`

Returns the list of bound parameters for the signal at `idx`{.docutils
.literal}.

------------------------------------------------------------------------

:ref:\`int\<class_int\>\` **get_connection_count**() \|const\|
:ref:\`🔗\<class_SceneState_method_get_connection_count\>\`

Returns the number of signal connections in the scene.

The `idx`{.docutils .literal} argument used to query connection metadata
in other `get_connection_*`{.docutils .literal} methods in the interval
`[0, get_connection_count() - 1]`{.docutils .literal}.

------------------------------------------------------------------------

:ref:\`int\<class_int\>\` **get_connection_flags**(idx:
:ref:\`int\<class_int\>\`) \|const\|
:ref:\`🔗\<class_SceneState_method_get_connection_flags\>\`

Returns the connection flags for the signal at `idx`{.docutils
.literal}. See :ref:\`ConnectFlags\<enum_Object_ConnectFlags\>\`
constants.

------------------------------------------------------------------------

:ref:\`StringName\<class_StringName\>\` **get_connection_method**(idx:
:ref:\`int\<class_int\>\`) \|const\|
:ref:\`🔗\<class_SceneState_method_get_connection_method\>\`

Returns the method connected to the signal at `idx`{.docutils .literal}.

------------------------------------------------------------------------

:ref:\`StringName\<class_StringName\>\` **get_connection_signal**(idx:
:ref:\`int\<class_int\>\`) \|const\|
:ref:\`🔗\<class_SceneState_method_get_connection_signal\>\`

Returns the name of the signal at `idx`{.docutils .literal}.

------------------------------------------------------------------------

:ref:\`NodePath\<class_NodePath\>\` **get_connection_source**(idx:
:ref:\`int\<class_int\>\`) \|const\|
:ref:\`🔗\<class_SceneState_method_get_connection_source\>\`

Returns the path to the node that owns the signal at `idx`{.docutils
.literal}, relative to the root node.

------------------------------------------------------------------------

:ref:\`NodePath\<class_NodePath\>\` **get_connection_target**(idx:
:ref:\`int\<class_int\>\`) \|const\|
:ref:\`🔗\<class_SceneState_method_get_connection_target\>\`

Returns the path to the node that owns the method connected to the
signal at `idx`{.docutils .literal}, relative to the root node.

------------------------------------------------------------------------

:ref:\`int\<class_int\>\` **get_connection_unbinds**(idx:
:ref:\`int\<class_int\>\`) \|const\|
:ref:\`🔗\<class_SceneState_method_get_connection_unbinds\>\`

Returns the number of unbound parameters for the signal at
`idx`{.docutils .literal}.

------------------------------------------------------------------------

:ref:\`int\<class_int\>\` **get_node_count**() \|const\|
:ref:\`🔗\<class_SceneState_method_get_node_count\>\`

Returns the number of nodes in the scene.

The `idx`{.docutils .literal} argument used to query node data in other
`get_node_*`{.docutils .literal} methods in the interval
`[0, get_node_count() - 1]`{.docutils .literal}.

------------------------------------------------------------------------

:ref:\`PackedStringArray\<class_PackedStringArray\>\`
**get_node_groups**(idx: :ref:\`int\<class_int\>\`) \|const\|
:ref:\`🔗\<class_SceneState_method_get_node_groups\>\`

Returns the list of group names associated with the node at
`idx`{.docutils .literal}.

------------------------------------------------------------------------

:ref:\`int\<class_int\>\` **get_node_index**(idx:
:ref:\`int\<class_int\>\`) \|const\|
:ref:\`🔗\<class_SceneState_method_get_node_index\>\`

Returns the node\'s index, which is its position relative to its
siblings. This is only relevant and saved in scenes for cases where new
nodes are added to an instantiated or inherited scene among siblings
from the base scene. Despite the name, this index is not related to the
`idx`{.docutils .literal} argument used here and in other methods.

------------------------------------------------------------------------

:ref:\`PackedScene\<class_PackedScene\>\` **get_node_instance**(idx:
:ref:\`int\<class_int\>\`) \|const\|
:ref:\`🔗\<class_SceneState_method_get_node_instance\>\`

Returns a :ref:\`PackedScene\<class_PackedScene\>\` for the node at
`idx`{.docutils .literal} (i.e. the whole branch starting at this node,
with its child nodes and resources), or `null`{.docutils .literal} if
the node is not an instance.

------------------------------------------------------------------------

:ref:\`String\<class_String\>\` **get_node_instance_placeholder**(idx:
:ref:\`int\<class_int\>\`) \|const\|
:ref:\`🔗\<class_SceneState_method_get_node_instance_placeholder\>\`

Returns the path to the represented scene file if the node at
`idx`{.docutils .literal} is an
:ref:\`InstancePlaceholder\<class_InstancePlaceholder\>\`.

------------------------------------------------------------------------

:ref:\`StringName\<class_StringName\>\` **get_node_name**(idx:
:ref:\`int\<class_int\>\`) \|const\|
:ref:\`🔗\<class_SceneState_method_get_node_name\>\`

Returns the name of the node at `idx`{.docutils .literal}.

------------------------------------------------------------------------

:ref:\`NodePath\<class_NodePath\>\` **get_node_owner_path**(idx:
:ref:\`int\<class_int\>\`) \|const\|
:ref:\`🔗\<class_SceneState_method_get_node_owner_path\>\`

Returns the path to the owner of the node at `idx`{.docutils .literal},
relative to the root node.

------------------------------------------------------------------------

:ref:\`NodePath\<class_NodePath\>\` **get_node_path**(idx:
:ref:\`int\<class_int\>\`, for_parent: :ref:\`bool\<class_bool\>\` =
false) \|const\| :ref:\`🔗\<class_SceneState_method_get_node_path\>\`

Returns the path to the node at `idx`{.docutils .literal}.

If `for_parent`{.docutils .literal} is `true`{.docutils .literal},
returns the path of the `idx`{.docutils .literal} node\'s parent
instead.

------------------------------------------------------------------------

:ref:\`int\<class_int\>\` **get_node_property_count**(idx:
:ref:\`int\<class_int\>\`) \|const\|
:ref:\`🔗\<class_SceneState_method_get_node_property_count\>\`

Returns the number of exported or overridden properties for the node at
`idx`{.docutils .literal}.

The `prop_idx`{.docutils .literal} argument used to query node property
data in other `get_node_property_*`{.docutils .literal} methods in the
interval `[0, get_node_property_count() - 1]`{.docutils .literal}.

------------------------------------------------------------------------

:ref:\`StringName\<class_StringName\>\` **get_node_property_name**(idx:
:ref:\`int\<class_int\>\`, prop_idx: :ref:\`int\<class_int\>\`)
\|const\| :ref:\`🔗\<class_SceneState_method_get_node_property_name\>\`

Returns the name of the property at `prop_idx`{.docutils .literal} for
the node at `idx`{.docutils .literal}.

------------------------------------------------------------------------

:ref:\`Variant\<class_Variant\>\` **get_node_property_value**(idx:
:ref:\`int\<class_int\>\`, prop_idx: :ref:\`int\<class_int\>\`)
\|const\| :ref:\`🔗\<class_SceneState_method_get_node_property_value\>\`

Returns the value of the property at `prop_idx`{.docutils .literal} for
the node at `idx`{.docutils .literal}.

------------------------------------------------------------------------

:ref:\`StringName\<class_StringName\>\` **get_node_type**(idx:
:ref:\`int\<class_int\>\`) \|const\|
:ref:\`🔗\<class_SceneState_method_get_node_type\>\`

Returns the type of the node at `idx`{.docutils .literal}.

------------------------------------------------------------------------

:ref:\`String\<class_String\>\` **get_path**() \|const\|
:ref:\`🔗\<class_SceneState_method_get_path\>\`

Returns the resource path to the represented
:ref:\`PackedScene\<class_PackedScene\>\`.

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **is_node_instance_placeholder**(idx:
:ref:\`int\<class_int\>\`) \|const\|
:ref:\`🔗\<class_SceneState_method_is_node_instance_placeholder\>\`

Returns `true`{.docutils .literal} if the node at `idx`{.docutils
.literal} is an
:ref:\`InstancePlaceholder\<class_InstancePlaceholder\>\`.
:::
:::::::
::::::::
