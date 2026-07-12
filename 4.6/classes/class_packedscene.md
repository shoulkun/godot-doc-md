::::::::: document
  ------------- ------
  github_url:   hide
  ------------- ------

:::::::: {#packedscene .section}
[]{#class-packedscene}

# PackedScene

**Inherits:** :ref:\`Resource\<class_Resource\>\` **\<**
:ref:\`RefCounted\<class_RefCounted\>\` **\<**
:ref:\`Object\<class_Object\>\`

An abstraction of a serialized scene.

::: {#description .classref-introduction-group .section}
## Description

A simplified interface to a scene file. Provides access to operations
and checks that can be performed on the scene resource itself.

Can be used to save a node to a file. When saving, the node as well as
all the nodes it owns get saved (see
:ref:\`Node.owner\<class_Node_property_owner\>\` property).

**Note:** The node doesn\'t need to own itself.

**Example:** Load a saved scene:

**Example:** Save a node with different owners. The following example
creates 3 objects: :ref:\`Node2D\<class_Node2D\>\` (`node`{.docutils
.literal}), :ref:\`RigidBody2D\<class_RigidBody2D\>\` (`body`{.docutils
.literal}) and :ref:\`CollisionObject2D\<class_CollisionObject2D\>\`
(`collision`{.docutils .literal}). `collision`{.docutils .literal} is a
child of `body`{.docutils .literal} which is a child of `node`{.docutils
.literal}. Only `body`{.docutils .literal} is owned by `node`{.docutils
.literal} and :ref:\`pack()\<class_PackedScene_method_pack\>\` will
therefore only save those two nodes, but not `collision`{.docutils
.literal}.
:::

::: {#tutorials .classref-introduction-group .section}
## Tutorials

- [2D Role Playing Game (RPG)
  Demo](https://godotengine.org/asset-library/asset/2729){.reference
  .external}
:::

::: {#methods .classref-reftable-group .section}
## Methods

  -------------------------------------------- ------------------------------------------------------------------------------------------------------------------------------------------------
  :ref:\`bool\<class_bool\>\`                  :ref:\`can_instantiate\<class_PackedScene_method_can_instantiate\>\`() \|const\|
  :ref:\`SceneState\<class_SceneState\>\`      :ref:\`get_state\<class_PackedScene_method_get_state\>\`() \|const\|
  :ref:\`Node\<class_Node\>\`                  :ref:\`instantiate\<class_PackedScene_method_instantiate\>\`(edit_state: :ref:\`GenEditState\<enum_PackedScene_GenEditState\>\` = 0) \|const\|
  :ref:\`Error\<enum_@GlobalScope_Error\>\`   :ref:\`pack\<class_PackedScene_method_pack\>\`(path: :ref:\`Node\<class_Node\>\`)
  -------------------------------------------- ------------------------------------------------------------------------------------------------------------------------------------------------
:::

------------------------------------------------------------------------

::: {#enumerations .classref-descriptions-group .section}
## Enumerations

enum **GenEditState**: :ref:\`🔗\<enum_PackedScene_GenEditState\>\`

:ref:\`GenEditState\<enum_PackedScene_GenEditState\>\`
**GEN_EDIT_STATE_DISABLED** = `0`{.docutils .literal}

If passed to
:ref:\`instantiate()\<class_PackedScene_method_instantiate\>\`, blocks
edits to the scene state.

:ref:\`GenEditState\<enum_PackedScene_GenEditState\>\`
**GEN_EDIT_STATE_INSTANCE** = `1`{.docutils .literal}

If passed to
:ref:\`instantiate()\<class_PackedScene_method_instantiate\>\`, provides
local scene resources to the local scene.

**Note:** Only available in editor builds.

:ref:\`GenEditState\<enum_PackedScene_GenEditState\>\`
**GEN_EDIT_STATE_MAIN** = `2`{.docutils .literal}

If passed to
:ref:\`instantiate()\<class_PackedScene_method_instantiate\>\`, provides
local scene resources to the local scene. Only the main scene should
receive the main edit state.

**Note:** Only available in editor builds.

:ref:\`GenEditState\<enum_PackedScene_GenEditState\>\`
**GEN_EDIT_STATE_MAIN_INHERITED** = `3`{.docutils .literal}

It\'s similar to
:ref:\`GEN_EDIT_STATE_MAIN\<class_PackedScene_constant_GEN_EDIT_STATE_MAIN\>\`,
but for the case where the scene is being instantiated to be the base of
another one.

**Note:** Only available in editor builds.
:::

------------------------------------------------------------------------

::: {#method-descriptions .classref-descriptions-group .section}
## Method Descriptions

:ref:\`bool\<class_bool\>\` **can_instantiate**() \|const\|
:ref:\`🔗\<class_PackedScene_method_can_instantiate\>\`

Returns `true`{.docutils .literal} if the scene file has nodes.

------------------------------------------------------------------------

:ref:\`SceneState\<class_SceneState\>\` **get_state**() \|const\|
:ref:\`🔗\<class_PackedScene_method_get_state\>\`

Returns the :ref:\`SceneState\<class_SceneState\>\` representing the
scene file contents.

------------------------------------------------------------------------

:ref:\`Node\<class_Node\>\` **instantiate**(edit_state:
:ref:\`GenEditState\<enum_PackedScene_GenEditState\>\` = 0) \|const\|
:ref:\`🔗\<class_PackedScene_method_instantiate\>\`

Instantiates the scene\'s node hierarchy. Triggers child scene
instantiation(s). Triggers a
:ref:\`Node.NOTIFICATION_SCENE_INSTANTIATED\<class_Node_constant_NOTIFICATION_SCENE_INSTANTIATED\>\`
notification on the root node.

------------------------------------------------------------------------

:ref:\`Error\<enum_@GlobalScope_Error\>\` **pack**(path:
:ref:\`Node\<class_Node\>\`)
:ref:\`🔗\<class_PackedScene_method_pack\>\`

Packs the `path`{.docutils .literal} node, and all owned sub-nodes, into
this **PackedScene**. Any existing data will be cleared. See
:ref:\`Node.owner\<class_Node_property_owner\>\`.
:::
::::::::
:::::::::
