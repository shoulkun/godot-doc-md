::::::: {#mouse-and-input-coordinates .document}
[]{#doc-mouse-and-input-coordinates}

# Mouse and input coordinates {#mouse-and-input-coordinates .title}

::: {#about .section}
# About

The reason for this small tutorial is to clear up many common mistakes
about input coordinates, obtaining mouse position and screen resolution,
etc.
:::

::: {#hardware-display-coordinates .section}
# Hardware display coordinates

Using hardware coordinates makes sense in the case of writing complex
UIs meant to run on PC, such as editors, MMOs, tools, etc. However, it
does not make as much sense outside of that scope.
:::

:::: {#viewport-display-coordinates .section}
# Viewport display coordinates

Godot uses viewports to display content, and viewports can be scaled by
several options (see :ref:\`doc_multiple_resolutions\` tutorial). Use,
then, the functions in nodes to obtain the mouse coordinates and
viewport size, for example:

Alternatively, it\'s possible to ask the viewport for the mouse
position:

::: {.admonition .note}
Note

When the mouse mode is set to `Input.MOUSE_MODE_CAPTURED`{.docutils
.literal}, the `event.position`{.docutils .literal} value from
`InputEventMouseMotion`{.docutils .literal} is the center of the screen.
Use `event.relative`{.docutils .literal} instead of
`event.position`{.docutils .literal} and `event.velocity`{.docutils
.literal} to process mouse movement and position changes.

When implementing features such as mouselook, it\'s recommended to use
`event.screen_relative`{.docutils .literal} and
`event.screen_velocity`{.docutils .literal} instead of
`event.relative`{.docutils .literal} and `event.velocity`{.docutils
.literal} so that mouse movement behaves the same across :ref:\`multiple
resolutions \<doc_multiple_resolutions\>\`.
:::
::::
:::::::
