:::::::::: {#third-person-camera-with-spring-arm .document}
[]{#doc-spring-arm}

# Third-person camera with spring arm {#third-person-camera-with-spring-arm .title}

::: {#introduction .section}
# Introduction

3D games will often have a third-person camera that follows and rotates
around something such as a player character or a vehicle.

In Godot, this can be done by setting a :ref:\`Camera3D
\<class_Camera3D\>\` as a child of a node. However, if you try this
without any extra steps, you\'ll notice that the camera clips through
geometry and hides the scene.

This is where the :ref:\`SpringArm3D \<class_SpringArm3D\>\` node comes
in.
:::

::: {#what-is-a-spring-arm .section}
# What is a spring arm?

A spring arm has two main components that affect its behavior.

The \"length\" of the spring arm is how far from its global position to
check for collisions:

![](../tutorials/img/spring_arm_position_length.webp)

The \"shape\" of the spring arm is what it uses to check for collisions.
The spring arm will \"sweep\" this shape from its origin out towards its
length.

![](../tutorials/img/spring_arm_shape.webp)

The spring arm tries to keep all of its children at the end of its
length. When the shape collides with something, the children are instead
placed at or near that collision point:

![](../tutorials/img/spring_arm_children.webp)
:::

:::: {#spring-arm-with-a-camera .section}
# Spring arm with a camera

When a camera is placed as a child of a spring arm, a pyramid
representing the camera will be used as the shape.

This pyramid represents the **near plane** of the camera:

![](../tutorials/img/spring_arm_camera_shape.webp)

::: {.admonition .note}
Note

If the spring arm is given a specific shape, then that shape will
**always** be used.

The camera\'s shape is only used if the camera is a **direct child** of
the spring arm.

If no shape is provided and the camera is not a direct child, the spring
arm will fall back to using a ray cast which is inaccurate for camera
collisions and not recommended.
:::

Every physics process frame, the spring arm will perform a motion cast
to check if anything is collided with:

![](../tutorials/img/spring_arm_camera_motion_cast.webp)

When the shape hits something, the camera will be placed at or near the
collision point:

![](../tutorials/img/spring_arm_camera_collision.webp)
::::

::::: {#setting-up-the-spring-arm-and-camera .section}
# Setting up the spring arm and camera

Let\'s add a spring arm camera setup to the platformer demo.

::: {.admonition .note}
Note

You can download the Platformer 3D demo on
[GitHub](https://github.com/godotengine/godot-demo-projects/tree/master/3d/platformer){.reference
.external} or using the [Asset
Library](https://godotengine.org/asset-library/asset/2748){.reference
.external}.
:::

In general, for a third-person camera setup, you will have three nodes
as children of the node that you\'re following:

- Node3D (the \"pivot point\" for the camera)

  > - SpringArm3D
  >
  >   > - Camera3D

Open the `player/player.tscn`{.docutils .literal} scene. Set these up as
children of our player and give them unique names so we can find them in
our script. **Make sure to delete the existing camera node!**

![](../tutorials/img/spring_arm_editor_setup.webp)

Let\'s move the pivot point up by `2`{.docutils .literal} on the Y-axis
so that it\'s not on the ground:

![](../tutorials/img/spring_arm_pivot_setup.webp)

Give the spring arm a length of `3`{.docutils .literal} so that it is
placed behind the character:

![](../tutorials/img/spring_arm_length_setup.webp)

::: {.admonition .note}
Note

Leave the **Shape** of the spring arm as `<empty>`{.docutils .literal}.
This way, it will use the camera\'s pyramid shape.

If you want, you can also try other shapes - a sphere is a common choice
since it slides smoothly along edges.
:::

Update the top of `player/player.gd`{.docutils .literal} to grab the
camera and the pivot points by their unique names:

Add an `_unhandled_input`{.docutils .literal} function to check for
camera movement and then rotate the pivot point accordingly:

By rotating the pivot point, the spring arm will also be rotated and it
will change where the camera is positioned. Run the game and notice that
mouse movement now rotates the camera around the character. If the
camera moves into a wall, it collides with it.
:::::
::::::::::
