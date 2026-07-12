:::::::::::::::::::::: {#using-animationtree .document}
[]{#doc-animation-tree}

# Using AnimationTree {#using-animationtree .title}

::: {#introduction .section}
# Introduction

With :ref:\`AnimationPlayer \<class_AnimationPlayer\>\`, Godot has one
of the most flexible animation systems that you can find in any game
engine. It is pretty much unique in its ability to animate almost any
property in any node or resource, and its dedicated transform, bezier,
function calling, audio, and sub-animation tracks.

However, the support for blending those animations via
`AnimationPlayer`{.docutils .literal} is limited, as you can only set a
fixed cross-fade transition time.

:ref:\`AnimationTree \<class_AnimationTree\>\` is a node designed to
deal with advanced transitions.
:::

::: {#animationtree-and-animationplayer .section}
# AnimationTree and AnimationPlayer

Before starting, know that an `AnimationTree`{.docutils .literal} node
does not contain its own animations. Instead, it uses animations
contained in an `AnimationPlayer`{.docutils .literal} node. You create,
edit, or import your animations in an `AnimationPlayer`{.docutils
.literal} and then use an `AnimationTree`{.docutils .literal} to control
the playback.

`AnimationPlayer`{.docutils .literal} and `AnimationTree`{.docutils
.literal} can be used in both 2D and 3D scenes. When importing 3D scenes
and their animations, you can use [name
suffixes](https://docs.godotengine.org/en/stable/tutorials/assets_pipeline/importing_3d_scenes/node_type_customization.html#animation-loop-loop-cycle){.reference
.external} to simplify the process and import with the correct
properties. At the end, the imported Godot scene will contain the
animations in an `AnimationPlayer`{.docutils .literal} node. Since you
rarely use imported scenes directly in Godot (they are either
instantiated or inherited from), you can place the
`AnimationTree`{.docutils .literal} node in your new scene which
contains the imported one. Afterwards, point the
`AnimationTree`{.docutils .literal} node to the
`AnimationPlayer`{.docutils .literal} that was created in the imported
scene.

This is how it\'s done in the [Third Person Shooter
demo](https://godotengine.org/asset-library/asset/2710){.reference
.external}, for reference:

![](../tutorials/img/animtree_treeandplayersetup.png)

A new scene was created for the player with a
`CharacterBody3D`{.docutils .literal} as root. Inside this scene, the
original `.dae`{.docutils .literal} (Collada) file was instantiated and
an `AnimationTree`{.docutils .literal} node was created.
:::

::: {#creating-a-tree .section}
# Creating a tree

To use an `AnimationTree`{.docutils .literal}, you have to set a root
node. An animation root node is a class that contains and evaluates
sub-nodes and outputs an animation. There are 3 types of sub-nodes:

1.  Animation nodes, which reference an animation from the linked
    `AnimationPlayer`{.docutils .literal}.
2.  Animation Root nodes, which are used to blend sub-nodes and can be
    nested.
3.  Animation Blend nodes, which are used in an
    `AnimationNodeBlendTree`{.docutils .literal}, a 2D graph of nodes.
    Blend nodes take multiple input ports and give one output port.

A few types of root nodes are available:

![](../tutorials/img/animtree_rootnodes.png)

- `AnimationNodeAnimation`{.docutils .literal}: Selects an animation
  from the list and plays it. This is the simplest root node, and
  generally not used as a root.
- `AnimationNodeBlendTree`{.docutils .literal}: Contains multiple nodes
  as children in a graph. Many blend nodes are available, such as mix,
  blend2, blend3, one shot, etc.
- `AnimationNodeBlendSpace1D`{.docutils .literal}: Allows linear
  blending between two animation nodes. Control the blend position in a
  1D blend space to mix between animations.
- `AnimationNodeBlendSpace2D`{.docutils .literal}: Allows linear
  blending between three animation nodes. Control the blend position in
  a 2D blend space to mix between animations.
- `AnimationNodeStateMachine`{.docutils .literal}: Contains multiple
  nodes as children in a graph. Each node is used as a state, with
  multiple functions used to alternate between states.
:::

:::::::::::: {#blend-tree .section}
# Blend tree

When you make an `AnimationNodeBlendTree`{.docutils .literal}, you get
an empty 2d graph in the bottom panel, under the AnimationTree tab. It
contains only an `Output`{.docutils .literal} node by default.

![](../tutorials/img/animtree_emptyblendtree.webp)

In order for animations to play, a node has to be connected to the
output. You can add nodes from the **Add Node..** menu or by right
clicking an empty space:

![](../tutorials/img/animtree_blendnodes.webp)

The simplest connection to make is to connect an `Animation`{.docutils
.literal} node to the output directly, which will just play back the
animation.

![](../tutorials/img/animtree_animtooutput.png)

Following is a description of the other available nodes:

::: {#blend2-blend3 .section}
## Blend2 / Blend3

These nodes will blend between two or three inputs by a user-specified
blend value:

![](../tutorials/img/animtree_blend2.gif)

Blending can use **filters** to control individually which tracks get
blended and which do not. This can be useful for layering animations on
top of each other.

![](../tutorials/img/animtree_filtering.png)

For more complex blending, it is recommended to use blend spaces
instead.
:::

::: {#oneshot .section}
## OneShot

This node will execute an animation once and return when it finishes.
You can customize blend times for fading in and out, as well as filters.

![](../tutorials/img/animtree_oneshot.gif)
:::

::: {#timeseek .section}
## TimeSeek

This node allows you to seek to a time in the animation connected to its
in input. Use this node to play an `Animation`{.docutils .literal}
starting from a certain playback position. Note that the seek request
value is measured in seconds, so if you would like to play an animation
from the beginning, set the value to `0.0`{.docutils .literal}, or if
you would like to play an animation from 3 seconds in, set the value to
`3.0`{.docutils .literal}.

![](../tutorials/img/animtree_timeseek.webp)
:::

::: {#timescale .section}
## TimeScale

This node allows you to scale the speed of the animation connected to
its in input. The speed of the animation will be multiplied by the
number in the scale parameter. Setting the scale to 0 will pause the
animation. Setting the scale to a negative number will play the
animation backwards.

![](../tutorials/img/animtree_timescale.webp)
:::

::: {#transition .section}
## Transition

This node is a simplified version of a StateMachine. You connect
animations to the inputs, and the current state index determines which
animation to play. You may specify a crossfade transition time. In the
Inspector, you may change the number of input ports, rearrange inputs,
or delete inputs.

![](../tutorials/img/animtree_transition.webp)
:::

:::::: {#statemachine .section}
## StateMachine

When you make an `AnimationNodeStateMachine`{.docutils .literal}, you
get an empty 2d graph in the bottom panel, under the AnimationTree tab.
It contains a `Start`{.docutils .literal} and `End`{.docutils .literal}
state by default.

![](../tutorials/img/animtree_emptystatemachine.webp)

To add states, right click or use the **create new nodes** button, whose
icon is a plus in a box. You can add animations, blendspaces,
blendtrees, or even another StateMachine. To edit one of these more
complex sub-nodes, click on the pencil icon on the right of the state.
To return to the original StateMachine, click **Root** on the top left
of the panel.

Before the StateMachine can do anything useful, the states must be
connected with transitions. To add a transition, click the **connect
nodes** button, which is a line with a right-facing arrow, and drag
between two states. You can create 2 transitions between states, one
going in each direction.

![](../tutorials/img/animtree_connections.gif)

There are 3 types of transitions:

![](../tutorials/img/animtree_transitiontypes.png)

- *Immediate*: Will switch to the next state immediately.
- *Sync*: Will switch to the next state immediately, but will seek the
  new state to the playback position of the old state.
- *At End*: Will wait for the current state playback to end, then switch
  to the beginning of the next state animation.

Transitions also have a few properties. Click a transition and it will
be displayed in the inspector:

![](../tutorials/img/animtree_statemachinetransitionproperties.webp)

- *Xfade Time* is the time to cross-fade between this state and the
  next.
- *Xfade Curve* is a cross-fade following a curve rather than a linear
  blend.
- *Reset* determines whether the state you are switching into plays from
  the beginning (true) or not (false).
- *Priority* is used together with the `travel()`{.docutils .literal}
  function from code (more on this later). Lower priority transitions
  are preferred when travelling through the tree.
- *Switch Mode* is the transition type (see above). It can be changed
  after creation here.
- *Advance Mode* determines the advance mode. If `Disabled`{.docutils
  .literal}, the transition will not be used. If `Enabled`{.docutils
  .literal}, the transition will only be used during
  `travel()`{.docutils .literal}. If `Auto`{.docutils .literal}, the
  transition will be used if the advance condition and expression are
  true, or if there are no advance conditions/expressions.

:::: {#advance-condition-and-advance-expression .section}
### Advance Condition and Advance Expression

The last 2 properties in a StateMachine transition are
`Advance Condition`{.docutils .literal} and
`Advance Expression.`{.docutils .literal} When the Advance Mode is set
to *Auto*, these determine if the transition will advance or not.

Advance Condition is a true/false check. You may put a custom variable
name in the text field, and when the StateMachine reaches this
transition, it will check if your variable is *true*. If so, the
transition continues. Note that the advance condition **only** checks if
a variable is *true*, and it cannot check for falseness.

This gives the Advance Condition a very limited capability. If you
wanted to make a transition back and forth based on one property, you
would need to make 2 variables that have opposite values, and check if
either of them are true. This is why, in Godot 4, the Advance Expression
was added.

The Advance Expression works similar to the Advance Condition, but
instead of checking if one variable is true, it evaluates any
expression. An expression is anything you could put in an `if`{.docutils
.literal} statement. These are all examples of expressions that would
work in the Advance Expression:

- `is_walking`{.docutils .literal}
- `is_walking == true`{.docutils .literal} (behaves the same as the one
  above)
- `is_walking && !is_idle`{.docutils .literal}
- `velocity > 0`{.docutils .literal}
- `player.is_on_floor()`{.docutils .literal}

::: {.admonition .warning}
Warning

The expression is **case-sensitive**. If you reference engine
properties, such as `velocity`{.docutils .literal} on a
:ref:\`class_CharacterBody3D\` node, you should use
`snake_case`{.docutils .literal} naming conventions. If you reference
script properties, you should match the style used in the script, which
is typically `snake_case`{.docutils .literal} in GDScript and
`PascalCase`{.docutils .literal} in C#.
:::

Here is an example of an improperly-set-up StateMachine transition using
Advance Condition:

![](../tutorials/img/animtree_badanimcondition.webp)
![](../tutorials/img/animtree_badanimcondition.gif)

This is not working because there is a `!`{.docutils .literal} variable
in the Advance Condition, which cannot be checked.

Here is the same example, set up properly, using two opposite variables:

![](../tutorials/img/animtree_goodanimcondition.webp)
![](../tutorials/img/animtree_goodanimcondition.gif)

Here is the same example, but using Advance Expression rather than
Advance Condition, which eliminates the need for two variables:

![](../tutorials/img/animtree_goodanimexpression.webp)
![](../tutorials/img/animtree_goodanimexpression2.webp)
![](../tutorials/img/animtree_goodanimexpression.gif)

In order to use Advance Expressions, the Advance Expression Base Node
has to be set from the Inspector of the AnimationTree node. By default,
it is set to the AnimationTree node itself, but it needs to point to
whatever node contains the script with your animation variables.
::::

::: {#statemachine-travel .section}
### StateMachine travel

One of the nice features in Godot\'s `StateMachine`{.docutils .literal}
implementation is the ability to travel. You can instruct the graph to
go from the current state to another one, while visiting all the
intermediate ones. This is done via the A\* algorithm. If there is no
path of transitions starting at the current state and finishing at the
destination state, the graph teleports to the destination state.

To use the travel ability, you should first retrieve the
:ref:\`AnimationNodeStateMachinePlayback
\<class_AnimationNodeStateMachinePlayback\>\` object from the
`AnimationTree`{.docutils .literal} node (it is exported as a property),
and then call one of its many functions:

The StateMachine must be running before you can travel. Make sure to
either call `start()`{.docutils .literal} or connect a node to
**Start**.
:::
::::::
::::::::::::

::: {#blendspace2d-and-blendspace1d .section}
# BlendSpace2D and BlendSpace1D

`BlendSpace2D`{.docutils .literal} is a node to do advanced blending in
two dimensions. Points representing animations are added to a 2D space
and then a position between them is controlled to determine the
blending:

![](../tutorials/img/animtree_blendspace2d.gif)

You may place these points anywhere on the graph by right clicking or
using the **add point** button, whose icon is a pen and point. Wherever
you place the points, the triangle between them will be generated
automatically using Delaunay. You may also control and label the ranges
in X and Y.

![](../tutorials/img/animtree_blendspacepoints.gif)

Finally, you may also change the blend mode. By default, blending
happens by interpolating points inside the closest triangle. When
dealing with 2D animations (frame by frame), you may want to switch to
*Discrete* mode. Alternatively, if you want to keep the current play
position when switching between discrete animations, there is a *Carry*
mode. This mode can be changed in the *Blend* menu:

![](../tutorials/img/animtree_blendmode.png)

BlendSpace1D works just like BlendSpace2D, but in one dimension (a
line). Triangles are not used.

![](../tutorials/img/animtree_blendspace1d.webp)
:::

:::: {#for-better-blending .section}
# For better blending

For the blending results to be deterministic (reproducible and always
consistent), the blended property values must have a specific initial
value. For example, in the case of two animations to be blended, if one
animation has a property track and the other does not, the blended
animation is calculated as if the latter animation had a property track
with the initial value.

When using Position/Rotation/Scale 3D tracks for Skeleton3D bones, the
initial value is Bone Rest. For other properties, the initial value is
`0`{.docutils .literal} and if the track is present in the
`RESET`{.docutils .literal} animation, the value of its first keyframe
is used instead.

For example, the following AnimationPlayer has two animations, but one
of them lacks a Property track for Position.

![](../tutorials/img/blending1.webp)

This means that the animation lacking that will treat those Positions as
`Vector2(0, 0)`{.docutils .literal}.

![](../tutorials/img/blending2.webp)

This problem can be solved by adding a Property track for Position as an
initial value to the `RESET`{.docutils .literal} animation.

![](../tutorials/img/blending3.webp) ![](../tutorials/img/blending4.webp)

::: {.admonition .note}
Note

Be aware that the `RESET`{.docutils .literal} animation exists to define
the default pose when loading an object originally. It is assumed to
have only one frame and is not expected to be played back using the
timeline.
:::

Also keep in mind that the Rotation 3D tracks and the Property tracks
for 2D rotation with Interpolation Type set to Linear Angle or Cubic
Angle will prevent rotations greater than 180 degrees from the initial
value as blended animation.

This can be useful for Skeleton3Ds to prevent the bones penetrating the
body when blending animations. Therefore, Skeleton3D\'s Bone Rest values
should be as close to the midpoint of the movable range as possible.
**This means that for humanoid models, it is preferable to import them
in a T-pose**.

![](../tutorials/img/blending5.webp)

You can see that the shortest rotation path from Bone Rests is
prioritized rather than the shortest rotation path between animations.

If you need to rotate Skeleton3D itself more than 180 degrees by blend
animations for movement, you can use Root Motion.
::::

::: {#root-motion .section}
# Root motion

When working with 3D animations, a popular technique is for animators to
use the root skeleton bone to give motion to the rest of the skeleton.
This allows animating characters in a way where steps actually match the
floor below. It also allows precise interaction with objects during
cinematics.

When playing back the animation in Godot, it is possible to select this
bone as the *root motion track*. Doing so will cancel the bone
transformation visually (the animation will stay in place).

![](../tutorials/img/animtree_rootmotiontrack.webp)

Afterwards, the actual motion can be retrieved via the
:ref:\`AnimationTree \<class_AnimationTree\>\` API as a transform:

This can be fed to functions such as
:ref:\`CharacterBody3D.move_and_slide
\<class_CharacterBody3D_method_move_and_slide\>\` to control the
character movement.

There is also a tool node, `RootMotionView`{.docutils .literal}, you can
place a scene that will act as a custom floor for your character and
animations (this node is disabled by default during the game).

![](../tutorials/img/animtree15.gif)
:::

:::: {#controlling-from-code .section}
# Controlling from code

After building the tree and previewing it, the only question remaining
is \"How is all this controlled from code?\".

Keep in mind that the animation nodes are just resources, so they are
shared between all instances using them. Setting values in the nodes
directly will affect all instances of the scene that uses this
`AnimationTree`{.docutils .literal}. This is generally undesirable, but
does have some cool use cases, e.g. you can copy and paste parts of your
animation tree, or reuse nodes with a complex layout (such as a
StateMachine or blend space) in different animation trees.

The actual animation data is contained in the `AnimationTree`{.docutils
.literal} node and is accessed via properties. Check the \"Parameters\"
section of the `AnimationTree`{.docutils .literal} node to see all the
parameters that can be modified in real-time:

![](../tutorials/img/animtree_parameters.webp)

This is handy because it makes it possible to animate them from an
`AnimationPlayer`{.docutils .literal}, or even the
`AnimationTree`{.docutils .literal} itself, allowing very complex
animation logic.

To modify these values from code, you must obtain the property path. You
can find them by hovering your mouse over any of the parameters:

![](../tutorials/img/animtree_propertypath.webp)

Then you can set or read them:

::: {.admonition .note}
Note

Advance Expressions from a StateMachine will not be found under the
parameters. This is because they are held in another script rather than
the AnimationTree itself. Advance Conditions will be found under
parameters.
:::
::::
::::::::::::::::::::::
