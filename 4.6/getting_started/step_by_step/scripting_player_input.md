::::::: {#listening-to-player-input .document}
[]{#doc-scripting-player-input}

# Listening to player input {#listening-to-player-input .title}

Building upon the previous lesson, :ref:\`doc_scripting_first_script\`,
let\'s look at another important feature of any game: giving control to
the player. To add this, we need to modify our `sprite_2d.gd`{.docutils
.literal} code.

![](../getting_started/img/scripting_first_script_moving_with_input.gif)

You have two main tools to process the player\'s input in Godot:

1.  The built-in input callbacks, mainly `_unhandled_input()`{.docutils
    .literal}. Like `_process()`{.docutils .literal}, it\'s a built-in
    virtual function that Godot calls every time the player presses a
    key. It\'s the tool you want to use to react to events that don\'t
    happen every frame, like pressing :kbd:\`Space\` to jump. To learn
    more about input callbacks, see :ref:\`doc_inputevent\`.
2.  The `Input`{.docutils .literal} singleton. A singleton is a globally
    accessible object. Godot provides access to several in scripts.
    It\'s the right tool to check for input every frame.

We\'re going to use the `Input`{.docutils .literal} singleton here as we
need to know if the player wants to turn or move every frame.

For turning, we should use a new variable: `direction`{.docutils
.literal}. In our `_process()`{.docutils .literal} function, replace the
`rotation += angular_speed * delta`{.docutils .literal} line with the
code below.

Our `direction`{.docutils .literal} local variable is a multiplier
representing the direction in which the player wants to turn. A value of
`0`{.docutils .literal} means the player isn\'t pressing the left or the
right arrow key. A value of `1`{.docutils .literal} means the player
wants to turn right, and [`-1`{.docutils .literal}](.pre) means they
want to turn left.

To produce these values, we introduce conditional statements and the use
of `Input`{.docutils .literal}. A conditional statement starts with the
`if`{.docutils .literal} keyword in GDScript and ends with a colon. The
condition is specifically the expression between the keyword and the
colon at the end of the line.

To check if a key was pressed this frame, we call
`Input.is_action_pressed()`{.docutils .literal}. The method takes a text
string representing an input action and returns `true`{.docutils
.literal} if the action is pressed, `false`{.docutils .literal}
otherwise.

The two actions we use above, \"ui_left\" and \"ui_right\", are
predefined in every Godot project. They respectively trigger when the
player presses the left and right arrows on the keyboard or left and
right on a gamepad\'s D-pad.

::: {.admonition .note}
Note

You can see and edit input actions in your project by going to
:menu:\`Project \> Project Settings\` and clicking on the :ui:\`Input
Map\` tab.
:::

Finally, we use the `direction`{.docutils .literal} as a multiplier when
we update the node\'s `rotation`{.docutils .literal}:
`rotation += angular_speed * direction * delta`{.docutils .literal}.

Comment out the lines
`var velocity = Vector2.UP.rotated(rotation) * speed`{.docutils
.literal} and `position += velocity * delta`{.docutils .literal} like
this:

This will ignore the code that moved the icon\'s position in a circle
without user input from the previous exercise.

If you run the scene with this code, the icon should rotate when you
press :kbd:\`Left\` and :kbd:\`Right\`.

::: {#moving-when-pressing-up .section}
# Moving when pressing \"up\"

To only move when pressing a key, we need to modify the code that
calculates the velocity. Uncomment the code and replace the line
starting with `var velocity`{.docutils .literal} with the code below.

We initialize the `velocity`{.docutils .literal} with a value of
`Vector2.ZERO`{.docutils .literal}, another constant of the built-in
`Vector`{.docutils .literal} type representing a 2D vector of length 0.

If the player presses the \"ui_up\" action, we then update the
velocity\'s value, causing the sprite to move forward.
:::

::: {#complete-script .section}
# Complete script

Here is the complete `sprite_2d.gd`{.docutils .literal} file for
reference.

If you run the scene, you should now be able to rotate with the left and
right arrow keys and move forward by pressing :kbd:\`Up\`.

![](../getting_started/img/scripting_first_script_moving_with_input.gif)
:::

::: {#summary .section}
# Summary

In summary, every script in Godot represents a class and extends one of
the engine\'s built-in classes. The node types your classes inherit from
give you access to properties, such as `rotation`{.docutils .literal}
and `position`{.docutils .literal} in our sprite\'s case. You also
inherit many functions, which we didn\'t get to use in this example.

In GDScript, the variables you put at the top of the file are your
class\'s properties, also called member variables. Besides variables,
you can define functions, which, for the most part, will be your
classes\' methods.

Godot provides several virtual functions you can define to connect your
class with the engine. These include `_process()`{.docutils .literal},
to apply changes to the node every frame, and
`_unhandled_input()`{.docutils .literal}, to receive input events like
key and button presses from the users. There are quite a few more.

The `Input`{.docutils .literal} singleton allows you to react to the
player\'s input anywhere in your code. In particular, you\'ll get to use
it in the `_process()`{.docutils .literal} loop.

In the next lesson, :ref:\`doc_signals\`, we\'ll build upon the
relationship between scripts and nodes by having our nodes trigger code
in scripts.
:::
:::::::
