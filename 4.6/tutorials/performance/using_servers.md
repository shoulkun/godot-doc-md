::::::::::: {#optimization-using-servers .document}
[]{#doc-using-servers}

# Optimization using Servers {#optimization-using-servers .title}

Engines like Godot provide increased ease of use thanks to their
high-level constructs and features. Most of them are accessed and used
via the :ref:\`scene system \<doc_scene_tree\>\`. Using nodes and
resources simplifies project organization and asset management in
complex games.

There are several drawbacks to this:

- There is an extra layer of complexity.
- Performance is lower than when using simple APIs directly.
- It is not possible to :ref:\`use multiple threads
  \<doc_using_multiple_threads\>\` to control them.
- More memory is needed.

In most cases, this is not really a problem. Godot is well-optimized,
and most operations are handled with signals, which means no polling is
required. Still, sometimes, we want to extract better performance from
the hardware when other avenues of optimization have been exhausted. For
example, dealing with tens of thousands of instances for something that
needs to be processed every frame can be a bottleneck.

This type of situation makes programmers regret they are using a game
engine and wish they could go back to a more handcrafted, low-level
implementation of game code.

Still, Godot is designed to work around this problem.

::: {#servers .section}
# Servers

One of the most interesting design decisions for Godot is the fact that
the whole scene system is *optional*. While it is not possible to
compile it out, it can be completely bypassed.

At the core, Godot uses the concept of Servers. They are low-level APIs
to control rendering, physics, sound, etc. The scene system is built on
top of them and uses them directly. The most common servers are:

- :ref:\`class_RenderingServer\`: Handles everything related to
  graphics.
- :ref:\`class_PhysicsServer3D\`: Handles everything related to 3D
  physics.
- :ref:\`class_PhysicsServer2D\`: Handles everything related to 2D
  physics.
- :ref:\`class_AudioServer\`: Handles everything related to audio.

Explore their APIs, and you will realize that all the functions provided
are low-level implementations of everything Godot allows you to do using
nodes.
:::

:::: {#rids .section}
# RIDs

The key to using servers is understanding Resource ID (:ref:\`RID
\<class_RID\>\`) objects. These are opaque handles to the server
implementation. They are allocated and freed manually. Almost every
function in the servers requires RIDs to access the actual resource.

Most Godot nodes and resources contain these RIDs from the servers
internally, and they can be obtained with different functions. In fact,
anything that inherits :ref:\`Resource \<class_Resource\>\` can be
directly casted to an RID. Not all resources contain an RID, though: in
such cases, the RID will be empty. The resource can then be passed to
server APIs as an RID.

::: {.admonition .warning}
Warning

Resources are reference-counted (see :ref:\`RefCounted
\<class_RefCounted\>\`), and references to a resource\'s RID are *not*
counted when determining whether the resource is still in use. Make sure
to **keep a reference** to the resource outside the server. Otherwise,
both the resource and its RID will be erased.
:::

For nodes, there are many functions available:

- For CanvasItem, the :ref:\`CanvasItem.get_canvas_item()
  \<class_CanvasItem_method_get_canvas_item\>\` method will return the
  canvas item RID in the server.
- For CanvasLayer, the :ref:\`CanvasLayer.get_canvas()
  \<class_CanvasLayer_method_get_canvas\>\` method will return the
  canvas RID in the server.
- For Viewport, the :ref:\`Viewport.get_viewport_rid()
  \<class_Viewport_method_get_viewport_rid\>\` method will return the
  viewport RID in the server.
- For 2D, the :ref:\`class_World2D\` resource (obtainable in the
  :ref:\`class_Viewport\` and :ref:\`CanvasItem \<class_CanvasItem\>\`
  nodes) contains functions to get the *RenderingServer Canvas*, and the
  *PhysicsServer2D Space*. This allows creating 2D objects directly with
  the server API and using them.
- For 3D, the :ref:\`class_World3D\` resource (obtainable in the
  :ref:\`class_Viewport\` and :ref:\`class_Node3D\` nodes) contains
  functions to get the *RenderingServer Scenario*, and the
  *PhysicsServer Space*. This allows creating 3D objects directly with
  the server API and using them.
- The :ref:\`class_VisualInstance3D\` class, allows getting the scenario
  *instance* and *instance base* via the
  :ref:\`VisualInstance3D.get_instance()
  \<class_VisualInstance3D_method_get_instance\>\` and
  :ref:\`VisualInstance3D.get_base()
  \<class_VisualInstance3D_method_get_base\>\` respectively.

Try exploring the nodes and resources you are familiar with and find the
functions to obtain the server *RIDs*.

It is not advised to control RIDs from objects that already have a node
associated. Instead, server functions should always be used for creating
and controlling new ones and interacting with the existing ones.
::::

:::: {#creating-a-sprite .section}
# Creating a sprite

This is an example of how to create a sprite from code and move it using
the low-level :ref:\`class_CanvasItem\` API.

::: {.admonition .note}
Note

When creating canvas items using the RenderingServer, you should reset
physics interpolation on the first frame using
:ref:\`RenderingServer.canvas_item_reset_physics_interpolation()
\<class_RenderingServer_method_canvas_item_reset_physics_interpolation\>\`.
This ensures proper synchronization between the rendering and physics
systems.

If this is not done, the canvas item may appear to teleport in when the
scene is loaded, rather than appearing directly at its intended
location.
:::

The Canvas Item API in the server allows you to add draw primitives to
it. Once added, they can\'t be modified. The Item needs to be cleared
and the primitives re-added. This is not the case for setting the
transform, which can be done as many times as desired.

Primitives are cleared this way:
::::

::: {#instantiating-a-mesh-into-3d-space .section}
# Instantiating a Mesh into 3D space

The 3D APIs are different from the 2D ones, so the instantiation API
must be used.
:::

::: {#creating-a-2d-rigidbody-and-moving-a-sprite-with-it .section}
# Creating a 2D RigidBody and moving a sprite with it

This creates a :ref:\`class_RigidBody2D\` using the
:ref:\`class_PhysicsServer2D\` API, and moves a
:ref:\`class_CanvasItem\` when the body moves.

The 3D version should be very similar, as the 2D and 3D physics servers
are identical (using :ref:\`class_RigidBody3D\` and
:ref:\`class_PhysicsServer3D\` respectively).
:::

::: {#getting-data-from-the-servers .section}
# Getting data from the servers

Try to **never** request any information from
:ref:\`class_RenderingServer\`, :ref:\`class_PhysicsServer2D\`, or
:ref:\`class_PhysicsServer3D\` by calling functions unless you know what
you are doing. These servers will often run asynchronously for
performance and calling any function that returns a value will stall
them and force them to process anything pending until the function is
actually called. This will severely decrease performance if you call
them every frame (and it won\'t be obvious why).

Because of this, most APIs in such servers are designed so it\'s not
even possible to request information back, until it\'s actual data that
can be saved.
:::
:::::::::::
