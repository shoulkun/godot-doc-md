:::::::: {#making-main-screen-plugins .document}
[]{#doc-making-main-screen-plugins}

# Making main screen plugins {#making-main-screen-plugins .title}

::: {#what-this-tutorial-covers .section}
# What this tutorial covers

Main screen plugins allow you to create new UIs in the central part of
the editor, which appear next to the \"2D\", \"3D\", \"Script\",
\"Game\", and \"AssetLib\" buttons. Such editor plugins are referred as
\"Main screen plugins\".

This tutorial leads you through the creation of a basic main screen
plugin. For the sake of simplicity, our main screen plugin will contain
a single button that prints text to the console.
:::

::: {#initializing-the-plugin .section}
# Initializing the plugin

First create a new plugin from the Plugins menu. For this tutorial,
we\'ll put it in a folder called `main_screen`{.docutils .literal}, but
you can use any name you\'d like.

The plugin script will come with `_enter_tree()`{.docutils .literal} and
`_exit_tree()`{.docutils .literal} methods, but for a main screen plugin
we need to add a few extra methods. Add five extra methods such that the
script looks like this:

The important part in this script is the `_has_main_screen()`{.docutils
.literal} function, which is overloaded so it returns `true`{.docutils
.literal}. This function is automatically called by the editor on plugin
activation, to tell it that this plugin adds a new center view to the
editor. For now, we\'ll leave this script as-is and we\'ll come back to
it later.
:::

::: {#main-screen-scene .section}
# Main screen scene

Create a new scene with a root node derived from `Control`{.docutils
.literal} (for this example plugin, we\'ll make the root node a
`CenterContainer`{.docutils .literal}). Select this root node, and in
the viewport, click the `Layout`{.docutils .literal} menu and select
`Full Rect`{.docutils .literal}. You also need to enable the
`Expand`{.docutils .literal} vertical size flag in the inspector. The
panel now uses all the space available in the main viewport.

Next, let\'s add a button to our example main screen plugin. Add a
`Button`{.docutils .literal} node, and set the text to \"Print Hello\"
or similar. Add a script to the button like this:

Then connect the \"pressed\" signal to itself. If you need help with
signals, see the :ref:\`doc_signals\` article.

We are done with the main screen panel. Save the scene as
`main_panel.tscn`{.docutils .literal}.
:::

::: {#update-the-plugin-script .section}
# Update the plugin script

We need to update the `main_screen_plugin.gd`{.docutils .literal} script
so the plugin instances our main panel scene and places it where it
needs to be. Here is the full plugin script:

A couple of specific lines were added. `MainPanel`{.docutils .literal}
is a constant that holds a reference to the scene, and we instance it
into main_panel_instance.

The `_enter_tree()`{.docutils .literal} function is called before
`_ready()`{.docutils .literal}. This is where we instance the main panel
scene, and add them as children of specific parts of the editor. We use
`EditorInterface.get_editor_main_screen()`{.docutils .literal} to obtain
the main editor screen and add our main panel instance as a child to it.
We call the `_make_visible(false)`{.docutils .literal} function to hide
the main panel so it doesn\'t compete for space when first activating
the plugin.

The `_exit_tree()`{.docutils .literal} function is called when the
plugin is deactivated. If the main screen still exists, we call
`queue_free()`{.docutils .literal} to free the instance and remove it
from memory.

The `_make_visible()`{.docutils .literal} function is overridden to hide
or show the main panel as needed. This function is automatically called
by the editor when the user clicks on the main viewport buttons at the
top of the editor.

The `_get_plugin_name()`{.docutils .literal} and
`_get_plugin_icon()`{.docutils .literal} functions control the displayed
name and icon for the plugin\'s main viewport button.

Another function you can add is the `handles()`{.docutils .literal}
function, which allows you to handle a node type, automatically focusing
the main screen when the type is selected. This is similar to how
clicking on a 3D node will automatically switch to the 3D viewport.
:::

::: {#try-the-plugin .section}
# Try the plugin

Activate the plugin in the Project Settings. You\'ll observe a new
button next to 2D, 3D, Script above the main viewport. Clicking it will
take you to your new main screen plugin, and the button in the middle
will print text.

If you would like to try a finished version of this plugin, check out
the plugin demos here:
[https://github.com/godotengine/godot-demo-projects/tree/master/plugins](https://github.com/godotengine/godot-demo-projects/tree/master/plugins){.reference
.external}

If you would like to see a more complete example of what main screen
plugins are capable of, check out the 2.5D demo projects here:
[https://github.com/godotengine/godot-demo-projects/tree/master/misc/2.5d](https://github.com/godotengine/godot-demo-projects/tree/master/misc/2.5d){.reference
.external}
:::
::::::::
