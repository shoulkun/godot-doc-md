::::::::: {#inspector-plugins .document}
[]{#doc-inspector-plugins}

# Inspector plugins {#inspector-plugins .title}

The inspector dock allows you to create custom widgets to edit
properties through plugins. This can be beneficial when working with
custom datatypes and resources, although you can use the feature to
change the inspector widgets for built-in types. You can design custom
controls for specific properties, entire objects, and even separate
controls associated with particular datatypes.

This guide explains how to use the :ref:\`class_EditorInspectorPlugin\`
and :ref:\`class_EditorProperty\` classes to create a custom interface
for integers, replacing the default behavior with a button that
generates random values between 0 and 99.

::: {.figure .align-center}
![](../tutorials/img/inspector_plugin_example.png)

The default behavior on the left and the end result on the right.
:::

:::: {#setting-up-your-plugin .section}
# Setting up your plugin

Create a new empty plugin to get started.

Let\'s assume you\'ve called your plugin folder
`my_inspector_plugin`{.docutils .literal}. If so, you should end up with
a new `addons/my_inspector_plugin`{.docutils .literal} folder that
contains two files: `plugin.cfg`{.docutils .literal} and
`plugin.gd`{.docutils .literal}.

As before, `plugin.gd`{.docutils .literal} is a script extending
:ref:\`class_EditorPlugin\` and you need to introduce new code for its
`_enter_tree`{.docutils .literal} and `_exit_tree`{.docutils .literal}
methods. To set up your inspector plugin, you must load its script, then
create and add the instance by calling
`add_inspector_plugin()`{.docutils .literal}. If the plugin is disabled,
you should remove the instance you have added by calling
`remove_inspector_plugin()`{.docutils .literal}.

::: {.admonition .note}
Note

Here, you are loading a script and not a packed scene. Therefore you
should use `new()`{.docutils .literal} instead of
`instantiate()`{.docutils .literal}.
:::
::::

:::: {#interacting-with-the-inspector .section}
# Interacting with the inspector

To interact with the inspector dock, your
`my_inspector_plugin.gd`{.docutils .literal} script must extend the
:ref:\`class_EditorInspectorPlugin\` class. This class provides several
virtual methods that affect how the inspector handles properties.

To have any effect at all, the script must implement the
`_can_handle()`{.docutils .literal} method. This function is called for
each edited :ref:\`class_Object\` and must return `true`{.docutils
.literal} if this plugin should handle the object or its properties.

::: {.admonition .note}
Note

This includes any :ref:\`class_Resource\` attached to the object.
:::

You can implement four other methods to add controls to the inspector at
specific positions. The `_parse_begin()`{.docutils .literal} and
`_parse_end()`{.docutils .literal} methods are called only once at the
beginning and the end of parsing for each object, respectively. They can
add controls at the top or bottom of the inspector layout by calling
`add_custom_control()`{.docutils .literal}.

As the editor parses the object, it calls the
`_parse_category()`{.docutils .literal} and
`_parse_property()`{.docutils .literal} methods. There, in addition to
`add_custom_control()`{.docutils .literal}, you can call both
`add_property_editor()`{.docutils .literal} and
`add_property_editor_for_multiple_properties()`{.docutils .literal}. Use
these last two methods to specifically add
:ref:\`class_EditorProperty\`-based controls.
::::

::: {#adding-an-interface-to-edit-properties .section}
# Adding an interface to edit properties

The :ref:\`class_EditorProperty\` class is a special type of
:ref:\`class_Control\` that can interact with the inspector dock\'s
edited objects. It doesn\'t display anything but can house any other
control nodes, including complex scenes.

There are three essential parts to the script extending
:ref:\`class_EditorProperty\`:

1.  You must define the `_init()`{.docutils .literal} method to set up
    the control nodes\' structure.
2.  You should implement the `_update_property()`{.docutils .literal} to
    handle changes to the data from the outside.
3.  A signal must be emitted at some point to inform the inspector that
    the control has changed the property using `emit_changed`{.docutils
    .literal}.

You can display your custom widget in two ways. Use just the default
`add_child()`{.docutils .literal} method to display it to the right of
the property name, and use `add_child()`{.docutils .literal} followed by
`set_bottom_editor()`{.docutils .literal} to position it below the name.

Using the example code above you should be able to make a custom widget
that replaces the default :ref:\`class_SpinBox\` control for integers
with a :ref:\`class_Button\` that generates random values.
:::
:::::::::
