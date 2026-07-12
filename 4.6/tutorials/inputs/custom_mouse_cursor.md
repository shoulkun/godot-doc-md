:::::::: {#customizing-the-mouse-cursor .document}
[]{#doc-custom-mouse-cursor}

# Customizing the mouse cursor {#customizing-the-mouse-cursor .title}

You might want to change the appearance of the mouse cursor in your game
in order to suit the overall design. There are two ways to customize the
mouse cursor:

1.  Using project settings. This is simpler, but more limited.
2.  Using a script. This is more customizable, but involves scripting.

::: {.admonition .note}
Note

You could display a \"software\" mouse cursor by hiding the mouse cursor
and moving a Sprite2D to the cursor position in a `_process()`{.docutils
.literal} method, but this will add at least one frame of latency
compared to a \"hardware\" mouse cursor. Therefore, it\'s recommended to
use the approach described here whenever possible.

If you have to use the \"software\" approach, consider adding an
extrapolation step to better display the actual mouse input.
:::

:::: {#using-project-settings .section}
# Using project settings

Open the **Project Settings** and go to **Display \> Mouse Cursor**. You
will see the settings :ref:\`Custom Image
\<class_ProjectSettings_property_display/mouse_cursor/custom_image\>\`,
:ref:\`Custom Image Hotspot
\<class_ProjectSettings_property_display/mouse_cursor/custom_image_hotspot\>\`,
and :ref:\`Tooltip Position Offset
\<class_ProjectSettings_property_display/mouse_cursor/tooltip_position_offset\>\`.

![](../tutorials/img/cursor_project_settings.webp)

**Custom Image** is the desired image that you would like to set as the
mouse cursor. **Custom Hotspot** is the point in the image that you
would like to use as the cursor\'s detection point.

::: {.admonition .warning}
Warning

The custom image **must** be 256×256 pixels at most. To avoid rendering
issues, sizes of 128×128 or smaller are recommended.

On the web platform, the maximum allowed cursor image size is 128×128.
:::
::::

::: {#using-a-script .section}
# Using a script

Create a Node and attach the following script.
:::

::: {#cursor-list .section}
# Cursor list

There are multiple mouse cursors you can define, documented in the
:ref:\`Input.CursorShape \<enum_Input_CursorShape\>\` enum. Which ones
you want to use depends on your use case.
:::
::::::::
