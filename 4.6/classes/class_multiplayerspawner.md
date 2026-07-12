:::::::::: document
  ------------- ------
  github_url:   hide
  ------------- ------

::::::::: {#multiplayerspawner .section}
[]{#class-multiplayerspawner}

# MultiplayerSpawner

**Inherits:** :ref:\`Node\<class_Node\>\` **\<**
:ref:\`Object\<class_Object\>\`

Automatically replicates spawnable nodes from the authority to other
multiplayer peers.

::: {#description .classref-introduction-group .section}
## Description

Spawnable scenes can be configured in the editor or through code (see
:ref:\`add_spawnable_scene()\<class_MultiplayerSpawner_method_add_spawnable_scene\>\`).

Also supports custom node spawns through
:ref:\`spawn()\<class_MultiplayerSpawner_method_spawn\>\`, calling
:ref:\`spawn_function\<class_MultiplayerSpawner_property_spawn_function\>\`
on all peers.

Internally, **MultiplayerSpawner** uses
:ref:\`MultiplayerAPI.object_configuration_add()\<class_MultiplayerAPI_method_object_configuration_add\>\`
to notify spawns passing the spawned node as the `object`{.docutils
.literal} and itself as the `configuration`{.docutils .literal}, and
:ref:\`MultiplayerAPI.object_configuration_remove()\<class_MultiplayerAPI_method_object_configuration_remove\>\`
to notify despawns in a similar way.
:::

::: {#properties .classref-reftable-group .section}
## Properties

  ------------------------------------- ----------------------------------------------------------------------------- --------------------------------------------
  :ref:\`Callable\<class_Callable\>\`   :ref:\`spawn_function\<class_MultiplayerSpawner_property_spawn_function\>\`    
  :ref:\`int\<class_int\>\`             :ref:\`spawn_limit\<class_MultiplayerSpawner_property_spawn_limit\>\`         `0`{.docutils .literal}
  :ref:\`NodePath\<class_NodePath\>\`   :ref:\`spawn_path\<class_MultiplayerSpawner_property_spawn_path\>\`           [`NodePath("")`{.docutils .literal}](.pre)
  ------------------------------------- ----------------------------------------------------------------------------- --------------------------------------------
:::

::: {#methods .classref-reftable-group .section}
## Methods

  --------------------------------- ---------------------------------------------------------------------------------------------------------------------------------
  \|void\|                          :ref:\`add_spawnable_scene\<class_MultiplayerSpawner_method_add_spawnable_scene\>\`(path: :ref:\`String\<class_String\>\`)
  \|void\|                          :ref:\`clear_spawnable_scenes\<class_MultiplayerSpawner_method_clear_spawnable_scenes\>\`()
  :ref:\`String\<class_String\>\`   :ref:\`get_spawnable_scene\<class_MultiplayerSpawner_method_get_spawnable_scene\>\`(index: :ref:\`int\<class_int\>\`) \|const\|
  :ref:\`int\<class_int\>\`         :ref:\`get_spawnable_scene_count\<class_MultiplayerSpawner_method_get_spawnable_scene_count\>\`() \|const\|
  :ref:\`Node\<class_Node\>\`       :ref:\`spawn\<class_MultiplayerSpawner_method_spawn\>\`(data: :ref:\`Variant\<class_Variant\>\` = null)
  --------------------------------- ---------------------------------------------------------------------------------------------------------------------------------
:::

------------------------------------------------------------------------

::: {#signals .classref-descriptions-group .section}
## Signals

**despawned**(node: :ref:\`Node\<class_Node\>\`)
:ref:\`🔗\<class_MultiplayerSpawner_signal_despawned\>\`

Emitted when a spawnable scene or custom spawn was despawned by the
multiplayer authority. Only called on remote peers.

------------------------------------------------------------------------

**spawned**(node: :ref:\`Node\<class_Node\>\`)
:ref:\`🔗\<class_MultiplayerSpawner_signal_spawned\>\`

Emitted when a spawnable scene or custom spawn was spawned by the
multiplayer authority. Only called on remote peers.
:::

------------------------------------------------------------------------

::: {#property-descriptions .classref-descriptions-group .section}
## Property Descriptions

:ref:\`Callable\<class_Callable\>\` **spawn_function**
:ref:\`🔗\<class_MultiplayerSpawner_property_spawn_function\>\`

- \|void\| **set_spawn_function**(value:
  :ref:\`Callable\<class_Callable\>\`)
- :ref:\`Callable\<class_Callable\>\` **get_spawn_function**()

Method called on all peers when a custom
:ref:\`spawn()\<class_MultiplayerSpawner_method_spawn\>\` is requested
by the authority. Will receive the `data`{.docutils .literal} parameter,
and should return a :ref:\`Node\<class_Node\>\` that is not in the scene
tree.

**Note:** The returned node should **not** be added to the scene with
:ref:\`Node.add_child()\<class_Node_method_add_child\>\`. This is done
automatically.

------------------------------------------------------------------------

:ref:\`int\<class_int\>\` **spawn_limit** = `0`{.docutils .literal}
:ref:\`🔗\<class_MultiplayerSpawner_property_spawn_limit\>\`

- \|void\| **set_spawn_limit**(value: :ref:\`int\<class_int\>\`)
- :ref:\`int\<class_int\>\` **get_spawn_limit**()

Maximum number of nodes allowed to be spawned by this spawner. Includes
both spawnable scenes and custom spawns.

When set to `0`{.docutils .literal} (the default), there is no limit.

------------------------------------------------------------------------

:ref:\`NodePath\<class_NodePath\>\` **spawn_path** =
[`NodePath("")`{.docutils .literal}](.pre)
:ref:\`🔗\<class_MultiplayerSpawner_property_spawn_path\>\`

- \|void\| **set_spawn_path**(value:
  :ref:\`NodePath\<class_NodePath\>\`)
- :ref:\`NodePath\<class_NodePath\>\` **get_spawn_path**()

Path to the spawn root. Spawnable scenes that are added as direct
children are replicated to other peers.
:::

------------------------------------------------------------------------

::: {#method-descriptions .classref-descriptions-group .section}
## Method Descriptions

\|void\| **add_spawnable_scene**(path: :ref:\`String\<class_String\>\`)
:ref:\`🔗\<class_MultiplayerSpawner_method_add_spawnable_scene\>\`

Adds a scene path to spawnable scenes, making it automatically
replicated from the multiplayer authority to other peers when added as
children of the node pointed by
:ref:\`spawn_path\<class_MultiplayerSpawner_property_spawn_path\>\`.

------------------------------------------------------------------------

\|void\| **clear_spawnable_scenes**()
:ref:\`🔗\<class_MultiplayerSpawner_method_clear_spawnable_scenes\>\`

Clears all spawnable scenes. Does not despawn existing instances on
remote peers.

------------------------------------------------------------------------

:ref:\`String\<class_String\>\` **get_spawnable_scene**(index:
:ref:\`int\<class_int\>\`) \|const\|
:ref:\`🔗\<class_MultiplayerSpawner_method_get_spawnable_scene\>\`

Returns the spawnable scene path by index.

------------------------------------------------------------------------

:ref:\`int\<class_int\>\` **get_spawnable_scene_count**() \|const\|
:ref:\`🔗\<class_MultiplayerSpawner_method_get_spawnable_scene_count\>\`

Returns the count of spawnable scene paths.

------------------------------------------------------------------------

:ref:\`Node\<class_Node\>\` **spawn**(data:
:ref:\`Variant\<class_Variant\>\` = null)
:ref:\`🔗\<class_MultiplayerSpawner_method_spawn\>\`

Requests a custom spawn, with `data`{.docutils .literal} passed to
:ref:\`spawn_function\<class_MultiplayerSpawner_property_spawn_function\>\`
on all peers. Returns the locally spawned node instance already inside
the scene tree, and added as a child of the node pointed by
:ref:\`spawn_path\<class_MultiplayerSpawner_property_spawn_path\>\`.

**Note:** Spawnable scenes are spawned automatically.
:ref:\`spawn()\<class_MultiplayerSpawner_method_spawn\>\` is only needed
for custom spawns.
:::
:::::::::
::::::::::
