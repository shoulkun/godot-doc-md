::::::: {#interpolation .document}
[]{#doc-interpolation}

# Interpolation {#interpolation .title}

Interpolation is a common operation in graphics programming, which is
used to blend or transition between two values. Interpolation can also
be used to smooth movement, rotation, etc. It\'s good to become familiar
with it in order to expand your horizons as a game developer.

The basic idea is that you want to transition from A to B. A value
`t`{.docutils .literal}, represents the states in-between.

For example, if `t`{.docutils .literal} is 0, then the state is A. If
`t`{.docutils .literal} is 1, then the state is B. Anything in-between
is an *interpolation*.

Between two real (floating-point) numbers, an interpolation can be
described as:

``` literal-block

interpolation = A * (1 - t) + B * t
```

And often simplified to:

``` literal-block

interpolation = A + (B - A) * t
```

The name of this type of interpolation, which transforms a value into
another at *constant speed* is *\"linear\"*. So, when you hear about
*Linear Interpolation*, you know they are referring to this formula.

There are other types of interpolations, which will not be covered here.
A recommended read afterwards is the :ref:\`Bezier
\<doc_beziers_and_curves\>\` page.

::: {#vector-interpolation .section}
# Vector interpolation

Vector types (:ref:\`Vector2 \<class_Vector2\>\` and :ref:\`Vector3
\<class_Vector3\>\`) can also be interpolated, they come with handy
functions to do it :ref:\`Vector2.lerp() \<class_Vector2_method_lerp\>\`
and :ref:\`Vector3.lerp() \<class_Vector3_method_lerp\>\`.

For cubic interpolation, there are also
:ref:\`Vector2.cubic_interpolate()
\<class_Vector2_method_cubic_interpolate\>\` and
:ref:\`Vector3.cubic_interpolate()
\<class_Vector3_method_cubic_interpolate\>\`, which do a :ref:\`Bezier
\<doc_beziers_and_curves\>\` style interpolation.

Here is example pseudo-code for going from point A to B using
interpolation:

It will produce the following motion:

![](../tutorials/img/interpolation_vector.gif)
:::

::: {#transform-interpolation .section}
# Transform interpolation

It is also possible to interpolate whole transforms (make sure they have
either uniform scale or, at least, the same non-uniform scale). For
this, the function :ref:\`Transform3D.interpolate_with()
\<class_Transform3D_method_interpolate_with\>\` can be used.

Here is an example of transforming a monkey from Position1 to Position2:

![](../tutorials/img/interpolation_positions.png)

Using the following pseudocode:

And again, it will produce the following motion:

![](../tutorials/img/interpolation_monkey.gif)
:::

:::: {#smoothing-motion .section}
# Smoothing motion

Interpolation can be used to smoothly follow a moving target value, such
as a position or a rotation. Each frame, `lerp()`{.docutils .literal}
moves the current value towards the target value by a fixed percentage
of the remaining difference between the values. The current value will
smoothly move towards the target, slowing down as it gets closer. Here
is an example of a circle following the mouse using interpolation
smoothing:

Here is how it looks:

![](../tutorials/img/interpolation_follow.gif)

This is useful for smoothing camera movement, for allies following the
player (ensuring they stay within a certain range), and for many other
common game patterns.

::: {.admonition .note}
Note

Despite using `delta`{.docutils .literal}, the formula used above is
framerate-dependent, because the `weight`{.docutils .literal} parameter
of `lerp()`{.docutils .literal} represents a *percentage* of the
remaining difference in values, not an *absolute amount to change*. In
`_physics_process()`{.docutils .literal}, this is usually fine because
physics is expected to maintain a constant framerate, and therefore
`delta`{.docutils .literal} is expected to remain constant.

For a framerate-independent version of interpolation smoothing that can
also be used in `process()`{.docutils .literal}, use the following
formula instead:

Deriving this formula is beyond the scope of this page. For an
explanation, see [Improved Lerp
Smoothing](https://www.gamedeveloper.com/programming/improved-lerp-smoothing-){.reference
.external} or watch [Lerp smoothing is
broken](https://www.youtube.com/watch?v=LSNQuFEDOyQ){.reference
.external}.
:::
::::
:::::::
