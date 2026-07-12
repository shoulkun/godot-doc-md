:::::: {#using-rigidbody .document}
[]{#doc-rigid-body}

# Using RigidBody {#using-rigidbody .title}

::: {#what-is-a-rigid-body .section}
# What is a rigid body?

A rigid body is one that is directly controlled by the physics engine in
order to simulate the behavior of physical objects. In order to define
the shape of the body, it must have one or more :ref:\`Shape3D
\<class_Shape3D\>\` objects assigned. Note that setting the position of
these shapes will affect the body\'s center of mass.
:::

::: {#how-to-control-a-rigid-body .section}
# How to control a rigid body

A rigid body\'s behavior can be altered by setting its properties, such
as mass and weight. A physics material needs to be added to the rigid
body to adjust its friction and bounce, and set if it\'s absorbent
and/or rough. These properties can be set in the Inspector or via code.
See :ref:\`RigidBody3D \<class_RigidBody3D\>\` and
:ref:\`PhysicsMaterial \<class_PhysicsMaterial\>\` for the full list of
properties and their effects.

There are several ways to control a rigid body\'s movement, depending on
your desired application.

If you only need to place a rigid body once, for example to set its
initial location, you can use the methods provided by the :ref:\`Node3D
\<class_Node3D\>\` node, such as `set_global_transform()`{.docutils
.literal} or `look_at()`{.docutils .literal}. However, these methods
cannot be called every frame or the physics engine will not be able to
correctly simulate the body\'s state. As an example, consider a rigid
body that you want to rotate so that it points towards another object. A
common mistake when implementing this kind of behavior is to use
`look_at()`{.docutils .literal} every frame, which breaks the physics
simulation. Below, we\'ll demonstrate how to implement this correctly.

The fact that you can\'t use `set_global_transform()`{.docutils
.literal} or `look_at()`{.docutils .literal} methods doesn\'t mean that
you can\'t have full control of a rigid body. Instead, you can control
it by using the `_integrate_forces()`{.docutils .literal} callback. In
this method, you can add *forces*, apply *impulses*, or set the
*velocity* in order to achieve any movement you desire.
:::

::: {#the-look-at-method .section}
# The \"look at\" method

As described above, using the Node3D\'s `look_at()`{.docutils .literal}
method can\'t be used each frame to follow a target. Here is a custom
`look_at()`{.docutils .literal} method called `look_follow()`{.docutils
.literal} that will work with rigid bodies:

This method uses the rigid body\'s `angular_velocity`{.docutils
.literal} property to rotate the body. The axis to rotate around is
given by the cross product between the current forward direction and the
direction one wants to look in. The `clamp`{.docutils .literal} is a
simple method used to prevent the amount of rotation from going past the
direction which is wanted to be looked in, as the total amount of
rotation needed is given by the arccosine of the dot product. This
method can be used with `axis_lock_angular_*`{.docutils .literal} as
well. If more precise control is needed, solutions such as ones relying
on :ref:\`class_Quaternion\` may be required, as discussed in
:ref:\`doc_using_transforms\`.
:::
::::::
