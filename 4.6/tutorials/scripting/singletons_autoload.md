:::::::::::: {#singletons-autoload .document}
[]{#doc-singletons-autoload}

# Singletons (Autoload) {#singletons-autoload .title}

::::: {#introduction .section}
# Introduction

Godot\'s scene system, while powerful and flexible, has a drawback:
there is no method for storing information (e.g. a player\'s score or
inventory) that is needed by more than one scene.

It\'s possible to address this with some workarounds, but they come with
their own limitations:

- You can use a \"master\" scene that loads and unloads other scenes as
  its children. However, this means you can no longer run those scenes
  individually and expect them to work correctly.
- Information can be stored to disk in [`user://`{.docutils
  .literal}](.pre) and then loaded by scenes that require it, but
  frequently saving and loading data is cumbersome and may be slow.

The [Singleton
pattern](https://en.wikipedia.org/wiki/Singleton_pattern){.reference
.external} is a useful tool for solving the common use case where you
need to store persistent information between scenes. In our case, it\'s
possible to reuse the same scene or class for multiple singletons as
long as they have different names.

Using this concept, you can create objects that:

- Are always loaded, no matter which scene is currently running.
- Can store global variables such as player information.
- Can handle switching scenes and between-scene transitions.
- *Act* like a singleton, since GDScript does not support global
  variables by design.

Autoloading nodes and scripts can give us these characteristics.

::: {.admonition .note}
Note

Godot won\'t make an Autoload a \"true\" singleton as per the singleton
design pattern. It may still be instanced more than once by the user if
desired.
:::

::: {.admonition .tip}
Tip

If you\'re creating an autoload as part of an editor plugin, consider
:ref:\`registering it automatically in the Project Settings
\<doc_making_plugins_autoload\>\` when the plugin is enabled.
:::
:::::

::::: {#autoload .section}
# Autoload

You can create an Autoload to load a scene or a script that inherits
from :ref:\`class_Node\`.

::: {.admonition .note}
Note

When autoloading a script, a :ref:\`class_Node\` will be created and the
script will be attached to it. This node will be added to the root
viewport before any other scenes are loaded.
:::

![](../tutorials/img/singleton.webp)

To autoload a scene or script, start from the menu and navigate to
**Project \> Project Settings \> Globals \> Autoload**.

![](../tutorials/img/autoload_tab.webp)

Here you can add any number of scenes or scripts. Each entry in the list
requires a name, which is assigned as the node\'s `name`{.docutils
.literal} property. The order of the entries as they are added to the
global scene tree can be manipulated using the up/down arrow keys. Like
regular scenes, the engine will read these nodes in top-to-bottom order.

![](../tutorials/img/autoload_example.webp)

If the **Enable** column is checked (which is the default), then the
singleton can be accessed directly in GDScript:

The **Enable** column has no effect in C# code. However, if the
singleton is a C# script, a similar effect can be achieved by including
a static property called `Instance`{.docutils .literal} and assigning it
in `_Ready()`{.docutils .literal}:

This allows the singleton to be accessed from C# code without
`GetNode()`{.docutils .literal} and without a typecast:

Note that autoload objects (scripts and/or scenes) are accessed just
like any other node in the scene tree. In fact, if you look at the
running scene tree, you\'ll see the autoloaded nodes appear:

![](../tutorials/img/autoload_runtime.webp)

::: {.admonition .warning}
Warning

Autoloads must **not** be removed using `free()`{.docutils .literal} or
`queue_free()`{.docutils .literal} at runtime, or the engine will crash.
:::
:::::

::::: {#custom-scene-switcher .section}
# Custom scene switcher

This tutorial will demonstrate building a scene switcher using
autoloads. For basic scene switching, you can use the
:ref:\`SceneTree.change_scene_to_file()
\<class_SceneTree_method_change_scene_to_file\>\` method (see
:ref:\`doc_scene_tree\` for details). However, if you need more complex
behavior when changing scenes, this method provides more functionality.

To begin, download the template from here:
[singleton_autoload_starter.zip](https://github.com/godotengine/godot-docs-project-starters/releases/download/latest-4.x/singleton_autoload_starter.zip){.reference
.external} and open it in Godot.

A window notifying you that the project was last opened in an older
Godot version may appear, that\'s not an issue. Click *Ok* to open the
project.

The project contains two scenes: `scene_1.tscn`{.docutils .literal} and
`scene_2.tscn`{.docutils .literal}. Each scene contains a label
displaying the scene name and a button with its `pressed()`{.docutils
.literal} signal connected. When you run the project, it starts in
`scene_1.tscn`{.docutils .literal}. However, pressing the button does
nothing.

:::: {#creating-the-script .section}
## Creating the script

Open the **Script** window and create a new script called
`global.gd`{.docutils .literal}. Make sure it inherits from
`Node`{.docutils .literal}:

![](../tutorials/img/autoload_script.webp)

The next step is to add this script to the autoload list. Starting from
the menu, open **Project \> Project Settings \> Globals \> Autoload**
and select the script by clicking the browse button or typing its path:
[`res://global.gd`{.docutils .literal}](.pre). Press **Add** to add it
to the autoload list and name it \"Global\", which is required for
scripts to access it by the name \"Global\":

![](../tutorials/img/autoload_tutorial1.webp)

Now whenever we run any scene in the project, this script will always be
loaded.

Returning to the script, it needs to fetch the current scene in the
_ready() function. Both the current scene (the one with the button) and
`global.gd`{.docutils .literal} are children of root, but autoloaded
nodes are always first. This means that the last child of root is always
the loaded scene.

Now we need a function for changing the scene. This function needs to
free the current scene and replace it with the requested one.

Using :ref:\`Object.call_deferred()
\<class_Object_method_call_deferred\>\`, the second function will only
run once all code from the current scene has completed. Thus, the
current scene will not be removed while it is still being used (i.e. its
code is still running).

Finally, we need to fill the empty callback functions in the two scenes:

and

Run the project and test that you can switch between scenes by pressing
the button.

::: {.admonition .note}
Note

When scenes are small, the transition is instantaneous. However, if your
scenes are more complex, they may take a noticeable amount of time to
appear. To learn how to handle this, see the next tutorial:
:ref:\`doc_background_loading\`.

Alternatively, if the loading time is relatively short (less than 3
seconds or so), you can display a \"loading plaque\" by showing some
kind of 2D element just before changing the scene. You can then hide it
just after the scene is changed. This can be used to indicate to the
player that a scene is being loaded.
:::
::::
:::::
::::::::::::
