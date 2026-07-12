:::::::::::::::::::::: {#running-code-in-the-editor .document}
[]{#doc-running-code-in-the-editor}

# Running code in the editor {#running-code-in-the-editor .title}

:::: {#what-is-tool .section}
# What is `@tool`{.docutils .literal}?

`@tool`{.docutils .literal} is a powerful line of code that, when added
at the top of your script, makes it execute in the editor. You can also
decide which parts of the script execute in the editor, which in game,
and which in both.

You can use it for doing many things, but it is mostly useful in level
design for visually presenting things that are hard to predict
ourselves. Here are some use cases:

- If you have a cannon that shoots cannonballs affected by physics
  (gravity), you can draw the cannonball\'s trajectory in the editor,
  making level design a lot easier.
- If you have jumppads with varying jump heights, you can draw the
  maximum jump height a player would reach if it jumped on one, also
  making level design easier.
- If your player doesn\'t use a sprite, but draws itself using code, you
  can make that drawing code execute in the editor to see your player.

::: {.admonition .danger}
!DANGER!

`@tool`{.docutils .literal} scripts run inside the editor, and let you
access the scene tree of the currently edited scene. This is a powerful
feature which also comes with caveats, as the editor does not include
protections for potential misuse of `@tool`{.docutils .literal} scripts.
Be **extremely** cautious when manipulating the scene tree, especially
via :ref:\`Node.queue_free\<class_Node_method_queue_free\>\`, as it can
cause crashes if you free a node while the editor runs logic involving
it.
:::
::::

::: {#how-to-use-tool .section}
# How to use `@tool`{.docutils .literal}

To turn a script into a tool, add the `@tool`{.docutils .literal}
annotation at the top of your code.

To check if you are currently in the editor, use:
`Engine.is_editor_hint()`{.docutils .literal}.

For example, if you want to execute some code only in the editor, use:

On the other hand, if you want to execute code only in game, simply
negate the same statement:

Pieces of code that do not have either of the 2 conditions above will
run both in-editor and in-game.

Here is how a `_process()`{.docutils .literal} function might look for
you:
:::

::: {#important-information .section}
[]{#doc-running-code-in-the-editor-important-information}

# Important information

The general rule is that **any other GDScript that your tool script uses
must \*also\* be a tool**. The editor is not able to construct instances
from GDScript files without `@tool`{.docutils .literal}, which means you
cannot call methods or reference member variables from them otherwise.
However, since static methods, constants and enums can be used without
creating an instance, it is possible to call them or reference them from
a `@tool`{.docutils .literal} script onto other non-tool scripts. One
exception to this are :ref:\`static variables
\<doc_gdscript_basics_static_variables\>\`. If you try to read a static
variable\'s value in a script that does not have `@tool`{.docutils
.literal}, it will always return `null`{.docutils .literal} but won\'t
print a warning or error when doing so. This restriction does not apply
to static methods, which can be called regardless of whether the target
script is in tool mode.

Extending a `@tool`{.docutils .literal} script does not automatically
make the extending script a `@tool`{.docutils .literal}. Omitting
`@tool`{.docutils .literal} from the extending script will disable tool
behavior from the super class. Therefore, the extending script should
also specify the `@tool`{.docutils .literal} annotation.

Modifications in the editor are permanent, with no undo/redo possible.
For example, in the next section when we remove the script, the node
will keep its rotation. Be careful to avoid making unwanted
modifications. Consider setting up :ref:\`version control
\<doc_version_control_systems\>\` to avoid losing work in case you make
a mistake.
:::

::: {#debugging .section}
# Debugging

While the debugger and breakpoints cannot be used directly with tool
scripts, it is possible to launch a new instance of the editor and debug
from there. To do this, navigate to **Debug \> Customize Run
Instances\...** and specify \--editor in **Main Run Args**.

See :ref:\`doc_overview_of_debugging_tools\` for more information.

Additionally, you can use print statements to display the contents of
variables instead.
:::

::::: {#try-tool-out .section}
# Try `@tool`{.docutils .literal} out

Add a `Sprite2D`{.docutils .literal} node to your scene and set the
texture to Godot icon. Attach and open a script, and change it to this:

Save the script and return to the editor. You should now see your object
rotate. If you run the game, it will also rotate.

::: {.admonition .warning}
Warning

You may need to restart the editor. This is a known bug found in all
Godot 4 versions:
[GH-66381](https://github.com/godotengine/godot/issues/66381){.reference
.external}.
:::

![](../tutorials/img/rotating_in_editor.gif)

::: {.admonition .note}
Note

If you don\'t see the changes, reload the scene (close it and open it
again).
:::

Now let\'s choose which code runs when. Modify your
`_process()`{.docutils .literal} function to look like this:

Save the script. Now the object will spin clockwise in the editor, but
if you run the game, it will spin counter-clockwise.
:::::

:::: {#editing-variables .section}
# Editing variables

Add and export a variable speed to the script. To update the speed and
also reset the rotation angle add a setter `set(new_speed)`{.docutils
.literal} which is executed with the input from the inspector. Modify
`_process()`{.docutils .literal} to include the rotation speed.

::: {.admonition .note}
Note

Code from other nodes doesn\'t run in the editor. Your access to other
nodes is limited. You can access the tree and nodes, and their default
properties, but you can\'t access user variables. If you want to do so,
other nodes have to run in the editor too.
:::
::::

::: {#getting-notified-when-resources-change .section}
# Getting notified when resources change

Sometimes you want your tool to use a resource. However, when you change
a property of that resource in the editor, the `set()`{.docutils
.literal} method of your tool will not be called.

To get around this problem you first have to make your resource a tool
and make it emit the `changed`{.docutils .literal} signal whenever a
property is set:

You then want to connect the signal when a new resource is set:

Lastly, remember to disconnect the signal as the old resource being used
and changed somewhere else would cause unneeded updates.
:::

::: {#reporting-node-configuration-warnings .section}
# Reporting node configuration warnings

Godot uses a *node configuration warning* system to warn users about
incorrectly configured nodes. When a node isn\'t configured correctly, a
yellow warning sign appears next to the node\'s name in the Scene dock.
When you hover or click on the icon, a warning message pops up. You can
use this feature in your scripts to help you and your team avoid
mistakes when setting up scenes.

When using node configuration warnings, when any value that should
affect or remove the warning changes, you need to call
:ref:\`update_configuration_warnings\<class_Node_method_update_configuration_warnings\>\`
. By default, the warning only updates when closing and reopening the
scene.
:::

::::::: {#running-one-off-scripts-using-editorscript .section}
[]{#doc-running-code-in-the-editor-editorscript}

# Running one-off scripts using EditorScript

Sometimes, you need to run code just one time to automate a certain task
that is not available in the editor out of the box. Some examples might
be:

- Use as a playground for GDScript or C# scripting without having to run
  a project. `print()`{.docutils .literal} output is displayed in the
  editor Output panel.
- Scale all light nodes in the currently edited scene, as you noticed
  your level ends up looking too dark or too bright after placing lights
  where desired.
- Replace nodes that were copy-pasted with scene instances to make them
  easier to modify later.

This is available in Godot by extending :ref:\`class_EditorScript\` in a
script. This provides a way to run individual scripts in the editor
without having to create an editor plugin.

To create an EditorScript, right-click a folder or empty space in the
FileSystem dock then choose **New \> Script\...**. In the script
creation dialog, click the tree icon to choose an object to extend from
(or enter `EditorScript`{.docutils .literal} directly in the field on
the left, though note this is case-sensitive):

::: {.figure .align-center}
![Creating an editor script in the script editor creation
dialog](../tutorials/img/running_code_in_the_editor_creating_editor_script.webp)

Creating an editor script in the script editor creation dialog
:::

This will automatically select a script template that is suited for
EditorScripts, with a `_run()`{.docutils .literal} method already
inserted:

``` literal-block

@tool
extends EditorScript

# Called when the script is executed (using File -> Run in Script Editor).
func _run():
    pass
```

This `_run()`{.docutils .literal} method is executed when you use any of
the 4 approaches that can be used to run an EditorScript:

- Use :menu:\`File \> Run\` at the top of the script editor with the
  EditorScript being the current tab.
- Press the keyboard shortcut :kbd:\`Ctrl + Shift + X\` while the
  EditorScript is the current tab. This keyboard shortcut is only
  effective when focused on the script editor.
- Right-click the script in the FileSystem dock and choose
  :menu:\`Run\`.
- Add a `class_name <name>`{.docutils .literal} at the top of the
  script, bring up the command palette by pressing :kbd:\`Ctrl + Shift +
  P\`, and enter the class name to run it. The entry will be named
  according to the class name, with automatic capitalization applied.

Scripts that extend EditorScript **must** be `@tool`{.docutils .literal}
scripts to function.

::: {.admonition .note}
Note

EditorScripts can only be run from the Godot script editor. If you are
using an external editor, use one of the last two approaches to run the
script.
:::

::: {.admonition .danger}
!DANGER!

EditorScripts have no undo/redo functionality, so **make sure to save
your scene before running one** if the script is designed to modify any
data.
:::

To access nodes in the currently edited scene, use the
:ref:\`EditorInterface.get_edited_scene_root()
\<class_EditorInterface_method_get_edited_scene_root\>\` method which
returns the root Node of the currently edited scene. Here\'s an example
that recursively gets all nodes in the currently edited scene and
doubles the range of all OmniLight3D nodes:

``` literal-block

@tool
# Thanks to the class name, we can run this script by bringing up
# the command palette and searching "Scale Omni Lights".
class_name ScaleOmniLights
extends EditorScript

func _run():
    for node in EditorInterface.get_edited_scene_root().find_children("", "OmniLight3D"):
        # Don't operate on instanced subscene children, as changes are lost
        # when reloading the scene.
        # See the "Instancing scenes" section below for a description of `owner`.
        var is_instanced_subscene_child = node != get_scene() and node.owner != get_scene()
        if not is_instanced_subscene_child:
            node.omni_range *= 2.0
            EditorInterface.mark_scene_as_unsaved()
```

In the above example, we also call
:ref:\`EditorScript.mark_scene_as_unsaved()
\<class_EditorInterface_method_mark_scene_as_unsaved\>\` after any
modification that affects the scene\'s state. This allows the editor to
display the scene as \"unsaved\" (i.e. with an asterisk next to the
name). This way, you also get a confirmation when trying to close the
scene with unsaved changes.

::: {.admonition .tip}
Tip

You can change the currently edited scene at the top of the editor even
while the Script view is open. This will affect the return value of
:ref:\`EditorInterface.get_edited_scene_root
\<class_EditorInterface_method_get_edited_scene_root\>\`, so make sure
you\'ve selected the scene you intend to iterate upon before running the
script.
:::
:::::::

:::: {#instancing-scenes .section}
# Instancing scenes

You can instantiate packed scenes normally and add them to the scene
currently opened in the editor. By default, nodes or scenes added with
:ref:\`Node.add_child(node) \<class_Node_method_add_child\>\` are
**not** visible in the Scene tree dock and are **not** persisted to
disk. If you wish the node or scene to be visible in the scene tree dock
and persisted to disk when saving the scene, you need to set the child
node\'s :ref:\`owner \<class_Node_property_owner\>\` property to the
currently edited scene root.

If you are using `@tool`{.docutils .literal}:

If you are using :ref:\`EditorScript \<class_EditorScript\>\`:

::: {.admonition .warning}
Warning

Using `@tool`{.docutils .literal} improperly can yield many errors. It
is advised to first write the code how you want it, and only then add
the `@tool`{.docutils .literal} annotation to the top. Also, make sure
to separate code that runs in-editor from code that runs in-game. This
way, you can find bugs more easily.
:::
::::
::::::::::::::::::::::
