:::::::: document
  ------------- ------
  github_url:   hide
  ------------- ------

::::::: {#visibleonscreenenabler3d .section}
[]{#class-visibleonscreenenabler3d}

# VisibleOnScreenEnabler3D

**Inherits:**
:ref:\`VisibleOnScreenNotifier3D\<class_VisibleOnScreenNotifier3D\>\`
**\<** :ref:\`VisualInstance3D\<class_VisualInstance3D\>\` **\<**
:ref:\`Node3D\<class_Node3D\>\` **\<** :ref:\`Node\<class_Node\>\`
**\<** :ref:\`Object\<class_Object\>\`

A box-shaped region of 3D space that, when visible on screen, enables a
target node.

::: {#description .classref-introduction-group .section}
## Description

**VisibleOnScreenEnabler3D** contains a box-shaped region of 3D space
and a target node. The target node will be automatically enabled (via
its :ref:\`Node.process_mode\<class_Node_property_process_mode\>\`
property) when any part of this region becomes visible on the screen,
and automatically disabled otherwise. This can for example be used to
activate enemies only when the player approaches them.

See
:ref:\`VisibleOnScreenNotifier3D\<class_VisibleOnScreenNotifier3D\>\` if
you only want to be notified when the region is visible on screen.

**Note:** **VisibleOnScreenEnabler3D** uses an approximate heuristic
that doesn\'t take walls and other occlusion into account, unless
occlusion culling is used. It also won\'t function unless
:ref:\`Node3D.visible\<class_Node3D_property_visible\>\` is set to
`true`{.docutils .literal}.
:::

::: {#properties .classref-reftable-group .section}
## Properties

  ----------------------------------------------------------------- --------------------------------------------------------------------------------------- ----------------------------------------------
  :ref:\`EnableMode\<enum_VisibleOnScreenEnabler3D_EnableMode\>\`   :ref:\`enable_mode\<class_VisibleOnScreenEnabler3D_property_enable_mode\>\`             `0`{.docutils .literal}
  :ref:\`NodePath\<class_NodePath\>\`                               :ref:\`enable_node_path\<class_VisibleOnScreenEnabler3D_property_enable_node_path\>\`   [`NodePath("..")`{.docutils .literal}](.pre)
  ----------------------------------------------------------------- --------------------------------------------------------------------------------------- ----------------------------------------------
:::

------------------------------------------------------------------------

::: {#enumerations .classref-descriptions-group .section}
## Enumerations

enum **EnableMode**:
:ref:\`🔗\<enum_VisibleOnScreenEnabler3D_EnableMode\>\`

:ref:\`EnableMode\<enum_VisibleOnScreenEnabler3D_EnableMode\>\`
**ENABLE_MODE_INHERIT** = `0`{.docutils .literal}

Corresponds to
:ref:\`Node.PROCESS_MODE_INHERIT\<class_Node_constant_PROCESS_MODE_INHERIT\>\`.

:ref:\`EnableMode\<enum_VisibleOnScreenEnabler3D_EnableMode\>\`
**ENABLE_MODE_ALWAYS** = `1`{.docutils .literal}

Corresponds to
:ref:\`Node.PROCESS_MODE_ALWAYS\<class_Node_constant_PROCESS_MODE_ALWAYS\>\`.

:ref:\`EnableMode\<enum_VisibleOnScreenEnabler3D_EnableMode\>\`
**ENABLE_MODE_WHEN_PAUSED** = `2`{.docutils .literal}

Corresponds to
:ref:\`Node.PROCESS_MODE_WHEN_PAUSED\<class_Node_constant_PROCESS_MODE_WHEN_PAUSED\>\`.
:::

------------------------------------------------------------------------

::: {#property-descriptions .classref-descriptions-group .section}
## Property Descriptions

:ref:\`EnableMode\<enum_VisibleOnScreenEnabler3D_EnableMode\>\`
**enable_mode** = `0`{.docutils .literal}
:ref:\`🔗\<class_VisibleOnScreenEnabler3D_property_enable_mode\>\`

- \|void\| **set_enable_mode**(value:
  :ref:\`EnableMode\<enum_VisibleOnScreenEnabler3D_EnableMode\>\`)
- :ref:\`EnableMode\<enum_VisibleOnScreenEnabler3D_EnableMode\>\`
  **get_enable_mode**()

Determines how the target node is enabled. Corresponds to
:ref:\`ProcessMode\<enum_Node_ProcessMode\>\`. When the node is
disabled, it always uses
:ref:\`Node.PROCESS_MODE_DISABLED\<class_Node_constant_PROCESS_MODE_DISABLED\>\`.

------------------------------------------------------------------------

:ref:\`NodePath\<class_NodePath\>\` **enable_node_path** =
[`NodePath("..")`{.docutils .literal}](.pre)
:ref:\`🔗\<class_VisibleOnScreenEnabler3D_property_enable_node_path\>\`

- \|void\| **set_enable_node_path**(value:
  :ref:\`NodePath\<class_NodePath\>\`)
- :ref:\`NodePath\<class_NodePath\>\` **get_enable_node_path**()

The path to the target node, relative to the
**VisibleOnScreenEnabler3D**. The target node is cached; it\'s only
assigned when setting this property (if the **VisibleOnScreenEnabler3D**
is inside the scene tree) and every time the
**VisibleOnScreenEnabler3D** enters the scene tree. If the path is
empty, no node will be affected. If the path is invalid, an error is
also generated.
:::
:::::::
::::::::
