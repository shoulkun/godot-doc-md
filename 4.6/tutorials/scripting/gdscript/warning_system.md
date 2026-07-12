:::: {#gdscript-warning-system .document}
[]{#doc-gdscript-warning-system}

# GDScript warning system {#gdscript-warning-system .title}

The GDScript warning system complements :ref:\`static typing
\<doc_gdscript_static_typing\>\` (but it can work without static typing
too). It\'s here to help you avoid mistakes that are hard to spot during
development, and that may lead to runtime errors.

You can configure warnings in the Project Settings under the section
called **GDScript**:

![](../tutorials/img/typed_gdscript_warning_system_settings.webp)

::: {.admonition .note}
Note

You must enable **Advanced Settings** in order to see the GDScript
section in the sidebar. You can also search for \"GDScript\" when
Advanced Settings is off.
:::

You can find a list of warnings for the active GDScript file in the
script editor\'s status bar. The example below has 2 warnings:

![](../tutorials/img/typed_gdscript_warning_example.webp)

To ignore single warnings within a file, use the :ref:\`@warning_ignore
\<class_@GDScript_annotation_@warning_ignore\>\` annotation. You can
click on the ignore link to the left of the warning\'s description.
Godot will add an annotation above the corresponding line and the code
won\'t trigger the corresponding warning anymore:

![](../tutorials/img/typed_gdscript_warning_system_ignore.webp)

To ignore multiple warnings in a region within a file, use the
:ref:\`@warning_ignore_start
\<class_@GDScript_annotation_@warning_ignore_start\>\` and
:ref:\`@warning_ignore_restore
\<class_@GDScript_annotation_@warning_ignore_restore\>\` annotations.
You can omit `@warning_ignore_restore`{.docutils .literal} if you want
to ignore the specified warning types until the end of the file.

Warnings won\'t prevent the game from running, but you can turn them
into errors if you\'d like. This way your game won\'t compile unless you
fix all warnings. Head to the `GDScript`{.docutils .literal} section of
the Project Settings to turn on this option to the warning that you
want. Here\'s the same file as the previous example with the warning
`unused_variable`{.docutils .literal} as an error turned on:

![](../tutorials/img/typed_gdscript_warning_system_errors.webp)
::::
