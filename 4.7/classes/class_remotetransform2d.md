github_url
:   hide

# RemoteTransform2D {#class_RemoteTransform2D}

**Inherits:** [Node2D](#class_Node2D) **\<** [CanvasItem](#class_CanvasItem) **\<** [Node](#class_Node) **\<** [Object](#class_Object)

RemoteTransform2D pushes its own [Transform2D](#class_Transform2D) to another [Node2D](#class_Node2D) derived node in the scene.

## Description

RemoteTransform2D pushes its own [Transform2D](#class_Transform2D) to another [Node2D](#class_Node2D) derived node (called the remote node) in the scene.

It can be set to update another node\'s position, rotation and/or scale. It can use either global or local coordinates.

## Properties

## Methods

------------------------------------------------------------------------

## Property Descriptions

::: {#class_RemoteTransform2D_property_remote_path}
:::

[NodePath](#class_NodePath) **remote_path** = `NodePath("")` [🔗](#class_RemoteTransform2D_property_remote_path)

- void (No return value.) **set_remote_node**(value: [NodePath](#class_NodePath))
- [NodePath](#class_NodePath) **get_remote_node**()

The [NodePath](#class_NodePath) to the remote node, relative to the RemoteTransform2D\'s position in the scene.

------------------------------------------------------------------------

::: {#class_RemoteTransform2D_property_update_position}
:::

[bool](#class_bool) **update_position** = `true` [🔗](#class_RemoteTransform2D_property_update_position)

- void (No return value.) **set_update_position**(value: [bool](#class_bool))
- [bool](#class_bool) **get_update_position**()

If `true`, the remote node\'s position is updated.

------------------------------------------------------------------------

::: {#class_RemoteTransform2D_property_update_rotation}
:::

[bool](#class_bool) **update_rotation** = `true` [🔗](#class_RemoteTransform2D_property_update_rotation)

- void (No return value.) **set_update_rotation**(value: [bool](#class_bool))
- [bool](#class_bool) **get_update_rotation**()

If `true`, the remote node\'s rotation is updated.

------------------------------------------------------------------------

::: {#class_RemoteTransform2D_property_update_scale}
:::

[bool](#class_bool) **update_scale** = `true` [🔗](#class_RemoteTransform2D_property_update_scale)

- void (No return value.) **set_update_scale**(value: [bool](#class_bool))
- [bool](#class_bool) **get_update_scale**()

If `true`, the remote node\'s scale is updated.

------------------------------------------------------------------------

::: {#class_RemoteTransform2D_property_use_global_coordinates}
:::

[bool](#class_bool) **use_global_coordinates** = `true` [🔗](#class_RemoteTransform2D_property_use_global_coordinates)

- void (No return value.) **set_use_global_coordinates**(value: [bool](#class_bool))
- [bool](#class_bool) **get_use_global_coordinates**()

If `true`, global coordinates are used. If `false`, local coordinates are used.

------------------------------------------------------------------------

## Method Descriptions

::: {#class_RemoteTransform2D_method_force_update_cache}
:::

void (No return value.) **force_update_cache**() [🔗](#class_RemoteTransform2D_method_force_update_cache)

**RemoteTransform2D** caches the remote node. It may not notice if the remote node disappears; [force_update_cache()](#class_RemoteTransform2D_method_force_update_cache) forces it to update the cache again.
