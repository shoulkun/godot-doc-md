::::::::: {#nodes-and-scene-instances .document}
[]{#doc-nodes-and-scene-instances}

# Nodes and scene instances {#nodes-and-scene-instances .title}

This guide explains how to get nodes, create nodes, add them as a child,
and instantiate scenes from code.

::: {#getting-nodes .section}
# Getting nodes

You can get a reference to a node by calling the :ref:\`Node.get_node()
\<class_Node_method_get_node\>\` method. For this to work, the child
node must be present in the scene tree. Getting it in the parent node\'s
`_ready()`{.docutils .literal} function guarantees that.

If, for example, you have a scene tree like this, and you want to get a
reference to the Sprite2D and Camera2D nodes to access them in your
script.

![](../tutorials/img/nodes_and_scene_instances_player_scene_example.webp)

To do so, you can use the following code.

Note that you get nodes using their name, not their type. Above,
\"Sprite2D\" and \"Camera2D\" are the nodes\' names in the scene.

![](../tutorials/img/nodes_and_scene_instances_sprite_node.webp)

If you rename the Sprite2D node as Skin in the Scene dock, you have to
change the line that gets the node to [`get_node("Skin")`{.docutils
.literal}](.pre) in the script.

![](../tutorials/img/nodes_and_scene_instances_sprite_node_renamed.webp)
:::

::::: {#node-paths .section}
# Node paths

When getting a reference to a node, you\'re not limited to getting a
direct child. The `get_node()`{.docutils .literal} function supports
paths, a bit like when working with a file browser. Add a slash to
separate nodes.

Take the following example scene, with the script attached to the
UserInterface node.

![](../tutorials/img/nodes_and_scene_instances_ui_scene_example.webp)

To get the AnimationPlayer node, you would use the following code.

::: {.admonition .note}
Note

As with file paths, you can use \"..\" to get a parent node. The best
practice is to avoid doing that though not to break encapsulation. You
can also start the path with a forward slash to make it absolute, in
which case your topmost node would be \"/root\", the application\'s
predefined root viewport.
:::

::: {#syntactic-sugar .section}
## Syntactic sugar

You can use two shorthands to shorten your code in GDScript. Firstly,
putting the `@onready`{.docutils .literal} annotation before a member
variable makes it initialize right before the `_ready()`{.docutils
.literal} callback.

``` {.code .gdscript .literal-block}

@onready var sprite2d = get_node("Sprite2D")
```

There is also a short notation for `get_node()`{.docutils .literal}: the
dollar sign, \"\$\". You place it before the name or path of the node
you want to get.

``` {.code .gdscript .literal-block}

@onready var sprite2d = $Sprite2D
@onready var animation_player = $ShieldBar/AnimationPlayer
```
:::
:::::

::: {#creating-nodes .section}
# Creating nodes

To create a node from code, call its `new()`{.docutils .literal} method
like for any other class-based datatype.

You can store the newly created node\'s reference in a variable and call
`add_child()`{.docutils .literal} to add it as a child of the node to
which you attached the script.

To delete a node and free it from memory, you can call its
`queue_free()`{.docutils .literal} method. Doing so queues the node for
deletion at the end of the current frame after it has finished
processing. At that point, the engine removes the node from the scene
and frees the object in memory.

Before calling `sprite2d.queue_free()`{.docutils .literal}, the remote
scene tree looks like this.

![](../tutorials/img/nodes_and_scene_instances_remote_tree_with_sprite.webp)

After the engine freed the node, the remote scene tree doesn\'t display
the sprite anymore.

![](../tutorials/img/nodes_and_scene_instances_remote_tree_no_sprite.webp)

You can alternatively call `free()`{.docutils .literal} to immediately
destroy the node. You should do this with care as any reference to it
will instantly become `null`{.docutils .literal}. We recommend using
`queue_free()`{.docutils .literal} unless you know what you\'re doing.

When you free a node, it also frees all its children. Thanks to this, to
delete an entire branch of the scene tree, you only have to free the
topmost parent node.
:::

::: {#instancing-scenes .section}
# Instancing scenes

Scenes are templates from which you can create as many reproductions as
you\'d like. This operation is called instancing, and doing it from code
happens in two steps:

1.  Loading the scene from the local drive.
2.  Creating an instance of the loaded :ref:\`PackedScene
    \<class_PackedScene\>\` resource.

Preloading the scene can improve the user\'s experience as the load
operation happens when the compiler reads the script and not at runtime.
This feature is only available with GDScript.

At that point, `scene`{.docutils .literal} is a packed scene resource,
not a node. To create the actual node, you need to call
:ref:\`PackedScene.instantiate()
\<class_PackedScene_method_instantiate\>\`. It returns a tree of nodes
that you can use as a child of your current node.

The advantage of this two-step process is you can keep a packed scene
loaded and create new instances on the fly. For example, to quickly
instance several enemies or bullets.
:::
:::::::::
