::::::::::::::::::::: {#custom-drawing-in-2d .document}
[]{#doc-custom-drawing-in-2d}

# Custom drawing in 2D {#custom-drawing-in-2d .title}

::: {#introduction .section}
# Introduction

Godot has nodes to draw sprites, polygons, particles, text, and many
other common game development needs. However, if you need something
specific not covered with the standard nodes you can make any 2D node
(for example, :ref:\`Control \<class_Control\>\` or :ref:\`Node2D
\<class_Node2D\>\`-based) draw on screen using custom commands.

Custom drawing in a 2D node is *really* useful. Here are some use cases:

- Drawing shapes or logic that existing nodes can\'t do, such as an
  image with trails or a special animated polygon.
- Drawing a large number of simple objects, such as a grid or a board
  for a 2d game. Custom drawing avoids the overhead of using a large
  number of nodes, possibly lowering memory usage and improving
  performance.
- Making a custom UI control. There are plenty of controls available,
  but when you have unusual needs, you will likely need a custom
  control.
:::

::: {#drawing .section}
# Drawing

Add a script to any :ref:\`CanvasItem \<class_CanvasItem\>\` derived
node, like :ref:\`Control \<class_Control\>\` or :ref:\`Node2D
\<class_Node2D\>\`. Then override the
:ref:\`_draw()\<class_CanvasItem_private_method__draw\>\` function.

Draw commands are described in the :ref:\`CanvasItem
\<class_CanvasItem\>\` class reference. There are plenty of them and we
will see some of them in the examples below.
:::

::: {#updating .section}
# Updating

The :ref:\`_draw \<class_CanvasItem_private_method__draw\>\` function
is only called once, and then the draw commands are cached and
remembered, so further calls are unnecessary.

If re-drawing is required because a variable or something else changed,
call :ref:\`CanvasItem.queue_redraw
\<class_CanvasItem_method_queue_redraw\>\` in that same node and a new
`_draw()`{.docutils .literal} call will happen.

Here is a little more complex example, where we have a texture variable
that can be modified at any time, and using a
:ref:\`setter\<doc_gdscript_basics_setters_getters\>\`, it forces a
redraw of the texture when modified:

To see it in action, you can set the texture to be the Godot icon on the
editor by dragging and dropping the default `icon.svg`{.docutils
.literal} from the `FileSystem`{.docutils .literal} tab to the Texture
property on the `Inspector`{.docutils .literal} tab. When changing the
`Texture`{.docutils .literal} property value while the previous script
is running, the texture will also change automatically.

In some cases, we may need to redraw every frame. For this, call
:ref:\`queue_redraw \<class_CanvasItem_method_queue_redraw\>\` from the
:ref:\`_process \<class_Node_private_method__process\>\` method, like
this:
:::

::: {#coordinates-and-line-width-alignment .section}
# Coordinates and line width alignment

The drawing API uses the CanvasItem\'s coordinate system, not
necessarily pixel coordinates. This means `_draw()`{.docutils .literal}
uses the coordinate space created after applying the CanvasItem\'s
transform. Additionally, you can apply a custom transform on top of it
by using
:ref:\`draw_set_transform\<class_CanvasItem_method_draw_set_transform\>\`
or
:ref:\`draw_set_transform_matrix\<class_CanvasItem_method_draw_set_transform_matrix\>\`.

When using :ref:\`draw_line \<class_CanvasItem_method_draw_line\>\`, you
should consider the width of the line. When using a width that is an odd
size, the position of the start and end points should be shifted by
`0.5`{.docutils .literal} to keep the line centered, as shown below.

![](../tutorials/img/draw_line.png)

The same applies to the :ref:\`draw_rect
\<class_CanvasItem_method_draw_rect\>\` method with
`filled = false`{.docutils .literal}.

![](../tutorials/img/draw_rect.png)
:::

::: {#antialiased-drawing .section}
# Antialiased drawing

Godot offers method parameters in
:ref:\`draw_line\<class_CanvasItem_method_draw_line\>\` to enable
antialiasing, but not all custom drawing methods offer this
`antialiased`{.docutils .literal} parameter.

For custom drawing methods that don\'t provide an
`antialiased`{.docutils .literal} parameter, you can enable 2D MSAA
instead, which affects rendering in the entire viewport. This provides
high-quality antialiasing, but a higher performance cost and only on
specific elements. See :ref:\`doc_2d_antialiasing\` for more
information.

Here is a comparison of a line of minimal width ([`width=-1`{.docutils
.literal}](.pre)) drawn with `antialiased=false`{.docutils .literal},
`antialiased=true`{.docutils .literal}, and
`antialiased=false`{.docutils .literal} with 2D MSAA 2x, 4x, and 8x
enabled.

![](../tutorials/img/draw_antialiasing_options.webp)
:::

::: {#tools .section}
# Tools

Drawing your own nodes might also be desired while running them in the
editor. This can be used as a preview or visualization of some feature
or behavior.

To do this, you can use the :ref:\`tool
annotation\<doc_gdscript_tool_mode\>\` on both GDScript and C#. See
:ref:\`the example
below\<doc_draw_show_drawing_while_editing_example\>\` and
:ref:\`doc_running_code_in_the_editor\` for more information.
:::

::::::::::: {#example-1-drawing-a-custom-shape .section}
[]{#doc-draw-custom-example-1}

# Example 1: drawing a custom shape

We will now use the custom drawing functionality of the Godot Engine to
draw something that Godot doesn\'t provide functions for. We will
recreate the Godot logo but with code- only using drawing functions.

You will have to code a function to perform this and draw it yourself.

::: {.admonition .note}
Note

The following instructions use a fixed set of coordinates that could be
too small for high resolution screens (larger than 1080p). If that is
your case, and the drawing is too small consider increasing your window
scale in the project setting :ref:\`Display \> Window \> Stretch \>
Scale\<class_ProjectSettings_property_display/window/stretch/scale\>\`
to adjust the project to a higher resolution (a 2 or 4 scale tends to
work well).
:::

::: {#drawing-a-custom-polygon-shape .section}
## Drawing a custom polygon shape

While there is a dedicated node to draw custom polygons (
:ref:\`Polygon2D \<class_Polygon2D\>\`), we will use in this case
exclusively lower level drawing functions to combine them on the same
node and be able to create more complex shapes later on.

First, we will define a set of points -or X and Y coordinates- that will
form the base of our shape:

This format, while compact, is not the one that Godot understands to
draw a polygon. In a different scenario we could have to load these
coordinates from a file or calculate the positions while the application
is running, so some transformation may be needed.

To transform these coordinates into the right format, we will create a
new method `float_array_to_Vector2Array()`{.docutils .literal}. Then we
will override the `_ready()`{.docutils .literal} function, which Godot
will call only once -at the start of the execution- to load those
coordinates into a variable:

To finally draw our first shape, we will use the method
:ref:\`draw_polygon \<class_CanvasItem_method_draw_polygon\>\` and pass
the points (as an array of Vector2 coordinates) and its color, like
this:

When running it you should see something like this:

![](../tutorials/img/draw_godot_logo_polygon.webp)

Note the lower part of the logo looks segmented- this is because a low
amount of points were used to define that part. To simulate a smooth
curve, we could add more points to our array, or maybe use a
mathematical function to interpolate a curve and create a smooth shape
from code (see :ref:\`example 2\<doc_draw_custom_example_2\>\`).

Polygons will always **connect its last defined point to its first one**
in order to have a closed shape.
:::

::: {#drawing-connected-lines .section}
## Drawing connected lines

Drawing a sequence of connected lines that don\'t close down to form a
polygon is very similar to the previous method. We will use a connected
set of lines to draw Godot\'s logo mouth.

First, we will define the list of coordinates that form the mouth shape,
like this:

We will load these coordinates into a variable and define an additional
variable with the configurable line thickness:

And finally we will use the method :ref:\`draw_polyline
\<class_CanvasItem_method_draw_polyline\>\` to actually draw the line,
like this:

You should get the following output:

![](../tutorials/img/draw_godot_logo_polyline.webp)

Unlike `draw_polygon()`{.docutils .literal}, polylines can only have a
single unique color for all its points (the second argument). This
method has 2 additional arguments: the width of the line (which is as
small as possible by default) and enabling or disabling the antialiasing
(it is disabled by default).

The order of the `_draw`{.docutils .literal} calls is important- like
with the Node positions on the tree hierarchy, the different shapes will
be drawn from top to bottom, resulting in the latest shapes hiding
earlier ones if they overlap. In this case we want the mouth drawn over
the head, so we put it afterwards.

Notice how we can define colors in different ways, either with a
hexadecimal code or a predefined color name. Check the class
:ref:\`Color \<class_Color\>\` for other constants and ways to define
Colors.
:::

::: {#drawing-circles .section}
## Drawing circles

To create the eyes, we are going to add 4 additional calls to draw the
eye shapes, in different sizes, colors and positions.

To draw a circle, you position it based on its center using the
:ref:\`draw_circle \<class_CanvasItem_method_draw_circle\>\` method. The
first parameter is a :ref:\`Vector2\<class_Vector2\>\` with the
coordinates of its center, the second is its radius, and the third is
its color:

When executing it, you should have something like this:

![](../tutorials/img/draw_godot_logo_circle.webp)

For partial, unfilled arcs (portions of a circle shape between certain
arbitrary angles), you can use the method :ref:\`draw_arc
\<class_CanvasItem_method_draw_arc\>\`.
:::

::: {#drawing-lines .section}
## Drawing lines

To draw the final shape (the nose) we will use a line to approximate it.

:ref:\`draw_line \<class_CanvasItem_method_draw_line\>\` can be used to
draw a single segment by providing its start and end coordinates as
arguments, like this:

You should now be able to see the following shape on screen:

![](../tutorials/img/draw_godot_logo_line.webp)

Note that if multiple unconnected lines are going to be drawn at the
same time, you may get additional performance by drawing all of them in
a single call, using the :ref:\`draw_multiline
\<class_CanvasItem_method_draw_multiline\>\` method.
:::

::: {#drawing-text .section}
## Drawing text

While using the :ref:\`Label \<class_Label\>\` Node is the most common
way to add text to your application, the low-level _draw function
includes functionality to add text to your custom Node drawing. We will
use it to add the name \"GODOT\" under the robot head.

We will use the :ref:\`draw_string
\<class_CanvasItem_method_draw_string\>\` method to do it, like this:

Here we first load into the defaultFont variable the configured default
theme font (a custom one can be set instead) and then we pass the
following parameters: font, position, text, horizontal alignment, width,
and font size.

You should see the following on your screen:

![](../tutorials/img/draw_godot_logo_text.webp)

Additional parameters as well as other methods related to text and
characters can be found on the :ref:\`CanvasItem \<class_CanvasItem\>\`
class reference.
:::

::: {#show-the-drawing-while-editing .section}
[]{#doc-draw-show-drawing-while-editing-example}

## Show the drawing while editing

While the code so far is able to draw the logo on a running window, it
will not show up on the `2D view`{.docutils .literal} on the editor. In
certain cases you would also like to show your custom Node2D or control
on the editor, to position and scale it appropriately, like most other
nodes do.

To show the logo directly on the editor (without running it), you can
use the :ref:\`@tool\<doc_gdscript_tool_mode\>\` annotation to request
the custom drawing of the node to also appear while editing, like this:

You will need to save your scene, rebuild your project (for C# only) and
reload the current scene manually at the menu option
`Scene > Reload Saved Scene`{.docutils .literal} to refresh the current
node in the `2D`{.docutils .literal} view the first time you add or
remove the `@tool`{.docutils .literal} annotation.
:::

::: {#animation .section}
## Animation

If we wanted to make the custom shape change at runtime, we could modify
the methods called or its arguments at execution time, or apply a
transform.

For example, if we want the custom shape we just designed to rotate, we
could add the following variable and code to the `_ready`{.docutils
.literal} and `_process`{.docutils .literal} methods:

The problem with the above code is that because we have created the
points approximately on a rectangle starting from the upper left corner,
the `(0, 0)`{.docutils .literal} coordinate and extending to the right
and down, we see that the rotation is done using the top left corner as
pivot. A position transform change on the node won\'t help us here, as
the rotation transform is applied first.

While we could rewrite all of the points\' coordinates to be centered
around `(0, 0)`{.docutils .literal}, including negative coordinates,
that would be a lot of work.

One possible way to work around this is to use the lower level
:ref:\`draw_set_transform\<class_CanvasItem_method_draw_set_transform\>\`
method to fix this issue, translating all points in the CanvasItem\'s
own space, and then moving it back to its original place with a regular
node transform, either in the editor or in code, like this:

This is the result, rotating around a pivot now on `(60, 60)`{.docutils
.literal}:

![](../tutorials/img/draw_godot_rotation.webp)

If what we wanted to animate was a property inside the
`_draw()`{.docutils .literal} call, we must remember to call
`queue_redraw()`{.docutils .literal} to force a refresh, as otherwise it
would not be updated on screen.

For example, this is how we can make the robot appear to open and close
its mouth, by changing the width of its mouth line follow a sinusoidal
(:ref:\`sin\<class_@globalscope_method_sin\>\`) curve:

It will look somewhat like this when run:

![](../tutorials/img/draw_godot_mouth_animation.webp)

Please note that `_mouth_width`{.docutils .literal} is a user defined
property like any other and it or any other used as a drawing argument
can be animated using more standard and high-level methods such as a
:ref:\`Tween\<class_Tween\>\` or an
:ref:\`AnimationPlayer\<class_AnimationPlayer\>\` Node. The only
difference is that a `queue_redraw()`{.docutils .literal} call is needed
to apply those changes so they get shown on screen.
:::
:::::::::::

::::: {#example-2-drawing-a-dynamic-line .section}
[]{#doc-draw-custom-example-2}

# Example 2: drawing a dynamic line

The previous example was useful to learn how to draw and modify nodes
with custom shapes and animations. This could have some advantages, such
as using exact coordinates and vectors for drawing, rather than bitmaps
-which means they will scale well when transformed on screen. In some
cases, similar results could be achieved composing higher level
functionality with nodes such as :ref:\`sprites\<class_Sprite2D\>\` or
:ref:\`AnimatedSprites\<class_AnimatedSprite2D\>\` loading SVG resources
(which are also images defined with vectors) and the
:ref:\`AnimationPlayer\<class_AnimationPlayer\>\` node.

In other cases that will not be possible because we will not know what
the resulting graphical representation will be before running the code.
Here we will see how to draw a dynamic line whose coordinates are not
known beforehand, and are affected by the user\'s input.

::: {#drawing-a-straight-line-between-2-points .section}
## Drawing a straight line between 2 points

Let\'s assume we want to draw a straight line between 2 points, the
first one will be fixed on the upper left corner `(0, 0)`{.docutils
.literal} and the second will be defined by the cursor position on
screen.

We could draw a dynamic line between those 2 points like this:

In this example we obtain the position of the mouse in the default
viewport every frame with the method :ref:\`get_mouse_position
\<class_Viewport_method_get_mouse_position\>\`. If the position has
changed since the last draw request (a small optimization to avoid
redrawing on every frame)- we will schedule a redraw. Our
`_draw()`{.docutils .literal} method only has one line: requesting the
drawing of a green line of width 10 pixels between the top left corner
and that obtained position.

The width, color, and position of the starting point can be configured
with with the corresponding properties.

It should look like this when run:

![](../tutorials/img/draw_line_between_2_points.webp)
:::

::: {#drawing-an-arc-between-2-points .section}
## Drawing an arc between 2 points

The above example works, but we may want to join those 2 points with a
different shape or function, other than a straight line.

Let\'s try now creating an arc (a portion of a circumference) between
both points.

Exporting the line starting point, segments, width, color, and
antialiasing will allow us to modify those properties very easily
directly from the editor inspector panel:

![](../tutorials/img/draw_dynamic_exported_properties.webp)

To draw the arc, we can use the method
:ref:\`draw_arc\<class_CanvasItem_method_draw_arc\>\`. There are many
arcs that pass through 2 points, so we will chose for this example the
semicircle that has its center in the middle point between the 2 initial
points.

Calculating this arc will be more complex than in the case of the line:

The center of the semicircle will be the middle point between both
points. The radius will be half the distance between both points. The
start and end angles will be the angles of the vector from point1 to
point2 and vice-versa. Note we had to normalize the
`end_angle`{.docutils .literal} in positive values because if
`end_angle`{.docutils .literal} is less than `start_angle`{.docutils
.literal}, the arc will be drawn counter-clockwise, which we don\'t want
in this case (the arc would be upside-down).

The result should be something like this, with the arc going down and
between the points:

![](../tutorials/img/draw_arc_between_2_points.webp)

Feel free to play with the parameters in the inspector to obtain
different results: change the color, the width, the antialiasing, and
increase the number of segments to increase the curve smoothness, at the
cost of extra performance.
:::
:::::
:::::::::::::::::::::
