:::::::::::::::: document
  ------------- ------
  github_url:   hide
  ------------- ------

::::::::::::::: {#projection .section}
[]{#class-projection}

# Projection

A 4×4 matrix for 3D projective transformations.

:::: {#description .classref-introduction-group .section}
## Description

A 4×4 matrix used for 3D projective transformations. It can represent
transformations such as translation, rotation, scaling, shearing, and
perspective division. It consists of four
:ref:\`Vector4\<class_Vector4\>\` columns.

For purely linear transformations (translation, rotation, and scale), it
is recommended to use :ref:\`Transform3D\<class_Transform3D\>\`, as it
is more performant and requires less memory.

Used internally as :ref:\`Camera3D\<class_Camera3D\>\`\'s projection
matrix.

::: {.admonition .note}
Note

There are notable differences when using this API with C#. See
:ref:\`doc_c_sharp_differences\` for more information.
:::
::::

::: {#properties .classref-reftable-group .section}
## Properties

  ----------------------------------- ------------------------------------------- -------------------------------------------
  :ref:\`Vector4\<class_Vector4\>\`   :ref:\`w\<class_Projection_property_w\>\`   `Vector4(0, 0, 0, 1)`{.docutils .literal}
  :ref:\`Vector4\<class_Vector4\>\`   :ref:\`x\<class_Projection_property_x\>\`   `Vector4(1, 0, 0, 0)`{.docutils .literal}
  :ref:\`Vector4\<class_Vector4\>\`   :ref:\`y\<class_Projection_property_y\>\`   `Vector4(0, 1, 0, 0)`{.docutils .literal}
  :ref:\`Vector4\<class_Vector4\>\`   :ref:\`z\<class_Projection_property_z\>\`   `Vector4(0, 0, 1, 0)`{.docutils .literal}
  ----------------------------------- ------------------------------------------- -------------------------------------------
:::

::: {#constructors .classref-reftable-group .section}
## Constructors

  ----------------------------------------- --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------
  :ref:\`Projection\<class_Projection\>\`   :ref:\`Projection\<class_Projection_constructor_Projection\>\`()
  :ref:\`Projection\<class_Projection\>\`   :ref:\`Projection\<class_Projection_constructor_Projection\>\`(from: :ref:\`Projection\<class_Projection\>\`)
  :ref:\`Projection\<class_Projection\>\`   :ref:\`Projection\<class_Projection_constructor_Projection\>\`(from: :ref:\`Transform3D\<class_Transform3D\>\`)
  :ref:\`Projection\<class_Projection\>\`   :ref:\`Projection\<class_Projection_constructor_Projection\>\`(x_axis: :ref:\`Vector4\<class_Vector4\>\`, y_axis: :ref:\`Vector4\<class_Vector4\>\`, z_axis: :ref:\`Vector4\<class_Vector4\>\`, w_axis: :ref:\`Vector4\<class_Vector4\>\`)
  ----------------------------------------- --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------
:::

::: {#methods .classref-reftable-group .section}
## Methods

  ----------------------------------------- --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------
  :ref:\`Projection\<class_Projection\>\`   :ref:\`create_depth_correction\<class_Projection_method_create_depth_correction\>\`(flip_y: :ref:\`bool\<class_bool\>\`) \|static\|
  :ref:\`Projection\<class_Projection\>\`   :ref:\`create_fit_aabb\<class_Projection_method_create_fit_aabb\>\`(aabb: :ref:\`AABB\<class_AABB\>\`) \|static\|
  :ref:\`Projection\<class_Projection\>\`   :ref:\`create_for_hmd\<class_Projection_method_create_for_hmd\>\`(eye: :ref:\`int\<class_int\>\`, aspect: :ref:\`float\<class_float\>\`, intraocular_dist: :ref:\`float\<class_float\>\`, display_width: :ref:\`float\<class_float\>\`, display_to_lens: :ref:\`float\<class_float\>\`, oversample: :ref:\`float\<class_float\>\`, z_near: :ref:\`float\<class_float\>\`, z_far: :ref:\`float\<class_float\>\`) \|static\|
  :ref:\`Projection\<class_Projection\>\`   :ref:\`create_frustum\<class_Projection_method_create_frustum\>\`(left: :ref:\`float\<class_float\>\`, right: :ref:\`float\<class_float\>\`, bottom: :ref:\`float\<class_float\>\`, top: :ref:\`float\<class_float\>\`, z_near: :ref:\`float\<class_float\>\`, z_far: :ref:\`float\<class_float\>\`) \|static\|
  :ref:\`Projection\<class_Projection\>\`   :ref:\`create_frustum_aspect\<class_Projection_method_create_frustum_aspect\>\`(size: :ref:\`float\<class_float\>\`, aspect: :ref:\`float\<class_float\>\`, offset: :ref:\`Vector2\<class_Vector2\>\`, z_near: :ref:\`float\<class_float\>\`, z_far: :ref:\`float\<class_float\>\`, flip_fov: :ref:\`bool\<class_bool\>\` = false) \|static\|
  :ref:\`Projection\<class_Projection\>\`   :ref:\`create_light_atlas_rect\<class_Projection_method_create_light_atlas_rect\>\`(rect: :ref:\`Rect2\<class_Rect2\>\`) \|static\|
  :ref:\`Projection\<class_Projection\>\`   :ref:\`create_orthogonal\<class_Projection_method_create_orthogonal\>\`(left: :ref:\`float\<class_float\>\`, right: :ref:\`float\<class_float\>\`, bottom: :ref:\`float\<class_float\>\`, top: :ref:\`float\<class_float\>\`, z_near: :ref:\`float\<class_float\>\`, z_far: :ref:\`float\<class_float\>\`) \|static\|
  :ref:\`Projection\<class_Projection\>\`   :ref:\`create_orthogonal_aspect\<class_Projection_method_create_orthogonal_aspect\>\`(size: :ref:\`float\<class_float\>\`, aspect: :ref:\`float\<class_float\>\`, z_near: :ref:\`float\<class_float\>\`, z_far: :ref:\`float\<class_float\>\`, flip_fov: :ref:\`bool\<class_bool\>\` = false) \|static\|
  :ref:\`Projection\<class_Projection\>\`   :ref:\`create_perspective\<class_Projection_method_create_perspective\>\`(fovy: :ref:\`float\<class_float\>\`, aspect: :ref:\`float\<class_float\>\`, z_near: :ref:\`float\<class_float\>\`, z_far: :ref:\`float\<class_float\>\`, flip_fov: :ref:\`bool\<class_bool\>\` = false) \|static\|
  :ref:\`Projection\<class_Projection\>\`   :ref:\`create_perspective_hmd\<class_Projection_method_create_perspective_hmd\>\`(fovy: :ref:\`float\<class_float\>\`, aspect: :ref:\`float\<class_float\>\`, z_near: :ref:\`float\<class_float\>\`, z_far: :ref:\`float\<class_float\>\`, flip_fov: :ref:\`bool\<class_bool\>\`, eye: :ref:\`int\<class_int\>\`, intraocular_dist: :ref:\`float\<class_float\>\`, convergence_dist: :ref:\`float\<class_float\>\`) \|static\|
  :ref:\`float\<class_float\>\`             :ref:\`determinant\<class_Projection_method_determinant\>\`() \|const\|
  :ref:\`Projection\<class_Projection\>\`   :ref:\`flipped_y\<class_Projection_method_flipped_y\>\`() \|const\|
  :ref:\`float\<class_float\>\`             :ref:\`get_aspect\<class_Projection_method_get_aspect\>\`() \|const\|
  :ref:\`Vector2\<class_Vector2\>\`         :ref:\`get_far_plane_half_extents\<class_Projection_method_get_far_plane_half_extents\>\`() \|const\|
  :ref:\`float\<class_float\>\`             :ref:\`get_fov\<class_Projection_method_get_fov\>\`() \|const\|
  :ref:\`float\<class_float\>\`             :ref:\`get_fovy\<class_Projection_method_get_fovy\>\`(fovx: :ref:\`float\<class_float\>\`, aspect: :ref:\`float\<class_float\>\`) \|static\|
  :ref:\`float\<class_float\>\`             :ref:\`get_lod_multiplier\<class_Projection_method_get_lod_multiplier\>\`() \|const\|
  :ref:\`int\<class_int\>\`                 :ref:\`get_pixels_per_meter\<class_Projection_method_get_pixels_per_meter\>\`(for_pixel_width: :ref:\`int\<class_int\>\`) \|const\|
  :ref:\`Plane\<class_Plane\>\`             :ref:\`get_projection_plane\<class_Projection_method_get_projection_plane\>\`(plane: :ref:\`int\<class_int\>\`) \|const\|
  :ref:\`Vector2\<class_Vector2\>\`         :ref:\`get_viewport_half_extents\<class_Projection_method_get_viewport_half_extents\>\`() \|const\|
  :ref:\`float\<class_float\>\`             :ref:\`get_z_far\<class_Projection_method_get_z_far\>\`() \|const\|
  :ref:\`float\<class_float\>\`             :ref:\`get_z_near\<class_Projection_method_get_z_near\>\`() \|const\|
  :ref:\`Projection\<class_Projection\>\`   :ref:\`inverse\<class_Projection_method_inverse\>\`() \|const\|
  :ref:\`bool\<class_bool\>\`               :ref:\`is_orthogonal\<class_Projection_method_is_orthogonal\>\`() \|const\|
  :ref:\`Projection\<class_Projection\>\`   :ref:\`jitter_offseted\<class_Projection_method_jitter_offseted\>\`(offset: :ref:\`Vector2\<class_Vector2\>\`) \|const\|
  :ref:\`Projection\<class_Projection\>\`   :ref:\`perspective_znear_adjusted\<class_Projection_method_perspective_znear_adjusted\>\`(new_znear: :ref:\`float\<class_float\>\`) \|const\|
  ----------------------------------------- --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------
:::

::: {#operators .classref-reftable-group .section}
## Operators

  ----------------------------------------- ------------------------------------------------------------------------------------------------------------------
  :ref:\`bool\<class_bool\>\`               :ref:\`operator !=\<class_Projection_operator_neq_Projection\>\`(right: :ref:\`Projection\<class_Projection\>\`)
  :ref:\`Projection\<class_Projection\>\`   :ref:\`operator \*\<class_Projection_operator_mul_Projection\>\`(right: :ref:\`Projection\<class_Projection\>\`)
  :ref:\`Vector4\<class_Vector4\>\`         :ref:\`operator \*\<class_Projection_operator_mul_Vector4\>\`(right: :ref:\`Vector4\<class_Vector4\>\`)
  :ref:\`bool\<class_bool\>\`               :ref:\`operator ==\<class_Projection_operator_eq_Projection\>\`(right: :ref:\`Projection\<class_Projection\>\`)
  :ref:\`Vector4\<class_Vector4\>\`         :ref:\`operator \[\]\<class_Projection_operator_idx_int\>\`(index: :ref:\`int\<class_int\>\`)
  ----------------------------------------- ------------------------------------------------------------------------------------------------------------------
:::

------------------------------------------------------------------------

::: {#enumerations .classref-descriptions-group .section}
## Enumerations

enum **Planes**: :ref:\`🔗\<enum_Projection_Planes\>\`

:ref:\`Planes\<enum_Projection_Planes\>\` **PLANE_NEAR** = `0`{.docutils
.literal}

The index value of the projection\'s near clipping plane.

:ref:\`Planes\<enum_Projection_Planes\>\` **PLANE_FAR** = `1`{.docutils
.literal}

The index value of the projection\'s far clipping plane.

:ref:\`Planes\<enum_Projection_Planes\>\` **PLANE_LEFT** = `2`{.docutils
.literal}

The index value of the projection\'s left clipping plane.

:ref:\`Planes\<enum_Projection_Planes\>\` **PLANE_TOP** = `3`{.docutils
.literal}

The index value of the projection\'s top clipping plane.

:ref:\`Planes\<enum_Projection_Planes\>\` **PLANE_RIGHT** =
`4`{.docutils .literal}

The index value of the projection\'s right clipping plane.

:ref:\`Planes\<enum_Projection_Planes\>\` **PLANE_BOTTOM** =
`5`{.docutils .literal}

The index value of the projection bottom clipping plane.
:::

------------------------------------------------------------------------

::: {#constants .classref-descriptions-group .section}
## Constants

**IDENTITY** =
`Projection(1, 0, 0, 0, 0, 1, 0, 0, 0, 0, 1, 0, 0, 0, 0, 1)`{.docutils
.literal} :ref:\`🔗\<class_Projection_constant_IDENTITY\>\`

A **Projection** with no transformation defined. When applied to other
data structures, no transformation is performed.

**ZERO** =
`Projection(0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0)`{.docutils
.literal} :ref:\`🔗\<class_Projection_constant_ZERO\>\`

A **Projection** with all values initialized to 0. When applied to other
data structures, they will be zeroed.
:::

------------------------------------------------------------------------

::: {#property-descriptions .classref-descriptions-group .section}
## Property Descriptions

:ref:\`Vector4\<class_Vector4\>\` **w** =
`Vector4(0, 0, 0, 1)`{.docutils .literal}
:ref:\`🔗\<class_Projection_property_w\>\`

The projection matrix\'s W vector (column 3). Equivalent to array index
`3`{.docutils .literal}.

------------------------------------------------------------------------

:ref:\`Vector4\<class_Vector4\>\` **x** =
`Vector4(1, 0, 0, 0)`{.docutils .literal}
:ref:\`🔗\<class_Projection_property_x\>\`

The projection matrix\'s X vector (column 0). Equivalent to array index
`0`{.docutils .literal}.

------------------------------------------------------------------------

:ref:\`Vector4\<class_Vector4\>\` **y** =
`Vector4(0, 1, 0, 0)`{.docutils .literal}
:ref:\`🔗\<class_Projection_property_y\>\`

The projection matrix\'s Y vector (column 1). Equivalent to array index
`1`{.docutils .literal}.

------------------------------------------------------------------------

:ref:\`Vector4\<class_Vector4\>\` **z** =
`Vector4(0, 0, 1, 0)`{.docutils .literal}
:ref:\`🔗\<class_Projection_property_z\>\`

The projection matrix\'s Z vector (column 2). Equivalent to array index
`2`{.docutils .literal}.
:::

------------------------------------------------------------------------

::: {#constructor-descriptions .classref-descriptions-group .section}
## Constructor Descriptions

:ref:\`Projection\<class_Projection\>\` **Projection**()
:ref:\`🔗\<class_Projection_constructor_Projection\>\`

Constructs a default-initialized **Projection** identical to
:ref:\`IDENTITY\<class_Projection_constant_IDENTITY\>\`.

**Note:** In C#, this constructs a **Projection** identical to
:ref:\`ZERO\<class_Projection_constant_ZERO\>\`.

------------------------------------------------------------------------

:ref:\`Projection\<class_Projection\>\` **Projection**(from:
:ref:\`Projection\<class_Projection\>\`)

Constructs a **Projection** as a copy of the given **Projection**.

------------------------------------------------------------------------

:ref:\`Projection\<class_Projection\>\` **Projection**(from:
:ref:\`Transform3D\<class_Transform3D\>\`)

Constructs a Projection as a copy of the given
:ref:\`Transform3D\<class_Transform3D\>\`.

------------------------------------------------------------------------

:ref:\`Projection\<class_Projection\>\` **Projection**(x_axis:
:ref:\`Vector4\<class_Vector4\>\`, y_axis:
:ref:\`Vector4\<class_Vector4\>\`, z_axis:
:ref:\`Vector4\<class_Vector4\>\`, w_axis:
:ref:\`Vector4\<class_Vector4\>\`)

Constructs a Projection from four :ref:\`Vector4\<class_Vector4\>\`
values (matrix columns).
:::

------------------------------------------------------------------------

::: {#method-descriptions .classref-descriptions-group .section}
## Method Descriptions

:ref:\`Projection\<class_Projection\>\`
**create_depth_correction**(flip_y: :ref:\`bool\<class_bool\>\`)
\|static\|
:ref:\`🔗\<class_Projection_method_create_depth_correction\>\`

Creates a new **Projection** that projects positions from a depth range
of [`-1`{.docutils .literal}](.pre) to `1`{.docutils .literal} to one
that ranges from `0`{.docutils .literal} to `1`{.docutils .literal}, and
flips the projected positions vertically, according to
`flip_y`{.docutils .literal}.

------------------------------------------------------------------------

:ref:\`Projection\<class_Projection\>\` **create_fit_aabb**(aabb:
:ref:\`AABB\<class_AABB\>\`) \|static\|
:ref:\`🔗\<class_Projection_method_create_fit_aabb\>\`

Creates a new **Projection** that scales a given projection to fit
around a given :ref:\`AABB\<class_AABB\>\` in projection space.

------------------------------------------------------------------------

:ref:\`Projection\<class_Projection\>\` **create_for_hmd**(eye:
:ref:\`int\<class_int\>\`, aspect: :ref:\`float\<class_float\>\`,
intraocular_dist: :ref:\`float\<class_float\>\`, display_width:
:ref:\`float\<class_float\>\`, display_to_lens:
:ref:\`float\<class_float\>\`, oversample:
:ref:\`float\<class_float\>\`, z_near: :ref:\`float\<class_float\>\`,
z_far: :ref:\`float\<class_float\>\`) \|static\|
:ref:\`🔗\<class_Projection_method_create_for_hmd\>\`

Creates a new **Projection** for projecting positions onto a
head-mounted display with the given X:Y aspect ratio, distance between
eyes, display width, distance to lens, oversampling factor, and depth
clipping planes.

`eye`{.docutils .literal} creates the projection for the left eye when
set to 1, or the right eye when set to 2.

------------------------------------------------------------------------

:ref:\`Projection\<class_Projection\>\` **create_frustum**(left:
:ref:\`float\<class_float\>\`, right: :ref:\`float\<class_float\>\`,
bottom: :ref:\`float\<class_float\>\`, top:
:ref:\`float\<class_float\>\`, z_near: :ref:\`float\<class_float\>\`,
z_far: :ref:\`float\<class_float\>\`) \|static\|
:ref:\`🔗\<class_Projection_method_create_frustum\>\`

Creates a new **Projection** that projects positions in a frustum with
the given clipping planes.

------------------------------------------------------------------------

:ref:\`Projection\<class_Projection\>\` **create_frustum_aspect**(size:
:ref:\`float\<class_float\>\`, aspect: :ref:\`float\<class_float\>\`,
offset: :ref:\`Vector2\<class_Vector2\>\`, z_near:
:ref:\`float\<class_float\>\`, z_far: :ref:\`float\<class_float\>\`,
flip_fov: :ref:\`bool\<class_bool\>\` = false) \|static\|
:ref:\`🔗\<class_Projection_method_create_frustum_aspect\>\`

Creates a new **Projection** that projects positions in a frustum with
the given size, X:Y aspect ratio, offset, and clipping planes.

`flip_fov`{.docutils .literal} determines whether the projection\'s
field of view is flipped over its diagonal.

------------------------------------------------------------------------

:ref:\`Projection\<class_Projection\>\`
**create_light_atlas_rect**(rect: :ref:\`Rect2\<class_Rect2\>\`)
\|static\|
:ref:\`🔗\<class_Projection_method_create_light_atlas_rect\>\`

Creates a new **Projection** that projects positions into the given
:ref:\`Rect2\<class_Rect2\>\`.

------------------------------------------------------------------------

:ref:\`Projection\<class_Projection\>\` **create_orthogonal**(left:
:ref:\`float\<class_float\>\`, right: :ref:\`float\<class_float\>\`,
bottom: :ref:\`float\<class_float\>\`, top:
:ref:\`float\<class_float\>\`, z_near: :ref:\`float\<class_float\>\`,
z_far: :ref:\`float\<class_float\>\`) \|static\|
:ref:\`🔗\<class_Projection_method_create_orthogonal\>\`

Creates a new **Projection** that projects positions using an orthogonal
projection with the given clipping planes.

------------------------------------------------------------------------

:ref:\`Projection\<class_Projection\>\`
**create_orthogonal_aspect**(size: :ref:\`float\<class_float\>\`,
aspect: :ref:\`float\<class_float\>\`, z_near:
:ref:\`float\<class_float\>\`, z_far: :ref:\`float\<class_float\>\`,
flip_fov: :ref:\`bool\<class_bool\>\` = false) \|static\|
:ref:\`🔗\<class_Projection_method_create_orthogonal_aspect\>\`

Creates a new **Projection** that projects positions using an orthogonal
projection with the given size, X:Y aspect ratio, and clipping planes.

`flip_fov`{.docutils .literal} determines whether the projection\'s
field of view is flipped over its diagonal.

------------------------------------------------------------------------

:ref:\`Projection\<class_Projection\>\` **create_perspective**(fovy:
:ref:\`float\<class_float\>\`, aspect: :ref:\`float\<class_float\>\`,
z_near: :ref:\`float\<class_float\>\`, z_far:
:ref:\`float\<class_float\>\`, flip_fov: :ref:\`bool\<class_bool\>\` =
false) \|static\|
:ref:\`🔗\<class_Projection_method_create_perspective\>\`

Creates a new **Projection** that projects positions using a perspective
projection with the given Y-axis field of view (in degrees), X:Y aspect
ratio, and clipping planes.

`flip_fov`{.docutils .literal} determines whether the projection\'s
field of view is flipped over its diagonal.

------------------------------------------------------------------------

:ref:\`Projection\<class_Projection\>\` **create_perspective_hmd**(fovy:
:ref:\`float\<class_float\>\`, aspect: :ref:\`float\<class_float\>\`,
z_near: :ref:\`float\<class_float\>\`, z_far:
:ref:\`float\<class_float\>\`, flip_fov: :ref:\`bool\<class_bool\>\`,
eye: :ref:\`int\<class_int\>\`, intraocular_dist:
:ref:\`float\<class_float\>\`, convergence_dist:
:ref:\`float\<class_float\>\`) \|static\|
:ref:\`🔗\<class_Projection_method_create_perspective_hmd\>\`

Creates a new **Projection** that projects positions using a perspective
projection with the given Y-axis field of view (in degrees), X:Y aspect
ratio, and clipping distances. The projection is adjusted for a
head-mounted display with the given distance between eyes and distance
to a point that can be focused on.

`eye`{.docutils .literal} creates the projection for the left eye when
set to 1, or the right eye when set to 2.

`flip_fov`{.docutils .literal} determines whether the projection\'s
field of view is flipped over its diagonal.

------------------------------------------------------------------------

:ref:\`float\<class_float\>\` **determinant**() \|const\|
:ref:\`🔗\<class_Projection_method_determinant\>\`

Returns a scalar value that is the signed factor by which areas are
scaled by this matrix. If the sign is negative, the matrix flips the
orientation of the area.

The determinant can be used to calculate the invertibility of a matrix
or solve linear systems of equations involving the matrix, among other
applications.

------------------------------------------------------------------------

:ref:\`Projection\<class_Projection\>\` **flipped_y**() \|const\|
:ref:\`🔗\<class_Projection_method_flipped_y\>\`

Returns a copy of this **Projection** with the signs of the values of
the Y column flipped.

------------------------------------------------------------------------

:ref:\`float\<class_float\>\` **get_aspect**() \|const\|
:ref:\`🔗\<class_Projection_method_get_aspect\>\`

Returns the X:Y aspect ratio of this **Projection**\'s viewport.

------------------------------------------------------------------------

:ref:\`Vector2\<class_Vector2\>\` **get_far_plane_half_extents**()
\|const\|
:ref:\`🔗\<class_Projection_method_get_far_plane_half_extents\>\`

Returns the dimensions of the far clipping plane of the projection,
divided by two.

------------------------------------------------------------------------

:ref:\`float\<class_float\>\` **get_fov**() \|const\|
:ref:\`🔗\<class_Projection_method_get_fov\>\`

Returns the horizontal field of view of the projection (in degrees).

------------------------------------------------------------------------

:ref:\`float\<class_float\>\` **get_fovy**(fovx:
:ref:\`float\<class_float\>\`, aspect: :ref:\`float\<class_float\>\`)
\|static\| :ref:\`🔗\<class_Projection_method_get_fovy\>\`

Returns the vertical field of view of the projection (in degrees)
associated with the given horizontal field of view (in degrees) and
aspect ratio.

**Note:** Unlike most methods of **Projection**, `aspect`{.docutils
.literal} is expected to be 1 divided by the X:Y aspect ratio.

------------------------------------------------------------------------

:ref:\`float\<class_float\>\` **get_lod_multiplier**() \|const\|
:ref:\`🔗\<class_Projection_method_get_lod_multiplier\>\`

Returns the factor by which the visible level of detail is scaled by
this **Projection**.

------------------------------------------------------------------------

:ref:\`int\<class_int\>\` **get_pixels_per_meter**(for_pixel_width:
:ref:\`int\<class_int\>\`) \|const\|
:ref:\`🔗\<class_Projection_method_get_pixels_per_meter\>\`

Returns `for_pixel_width`{.docutils .literal} divided by the viewport\'s
width measured in meters on the near plane, after this **Projection** is
applied.

------------------------------------------------------------------------

:ref:\`Plane\<class_Plane\>\` **get_projection_plane**(plane:
:ref:\`int\<class_int\>\`) \|const\|
:ref:\`🔗\<class_Projection_method_get_projection_plane\>\`

Returns the clipping plane of this **Projection** whose index is given
by `plane`{.docutils .literal}.

`plane`{.docutils .literal} should be equal to one of
:ref:\`PLANE_NEAR\<class_Projection_constant_PLANE_NEAR\>\`,
:ref:\`PLANE_FAR\<class_Projection_constant_PLANE_FAR\>\`,
:ref:\`PLANE_LEFT\<class_Projection_constant_PLANE_LEFT\>\`,
:ref:\`PLANE_TOP\<class_Projection_constant_PLANE_TOP\>\`,
:ref:\`PLANE_RIGHT\<class_Projection_constant_PLANE_RIGHT\>\`, or
:ref:\`PLANE_BOTTOM\<class_Projection_constant_PLANE_BOTTOM\>\`.

------------------------------------------------------------------------

:ref:\`Vector2\<class_Vector2\>\` **get_viewport_half_extents**()
\|const\|
:ref:\`🔗\<class_Projection_method_get_viewport_half_extents\>\`

Returns the dimensions of the viewport plane that this **Projection**
projects positions onto, divided by two.

------------------------------------------------------------------------

:ref:\`float\<class_float\>\` **get_z_far**() \|const\|
:ref:\`🔗\<class_Projection_method_get_z_far\>\`

Returns the distance for this **Projection** beyond which positions are
clipped.

------------------------------------------------------------------------

:ref:\`float\<class_float\>\` **get_z_near**() \|const\|
:ref:\`🔗\<class_Projection_method_get_z_near\>\`

Returns the distance for this **Projection** before which positions are
clipped.

------------------------------------------------------------------------

:ref:\`Projection\<class_Projection\>\` **inverse**() \|const\|
:ref:\`🔗\<class_Projection_method_inverse\>\`

Returns a **Projection** that performs the inverse of this
**Projection**\'s projective transformation.

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **is_orthogonal**() \|const\|
:ref:\`🔗\<class_Projection_method_is_orthogonal\>\`

Returns `true`{.docutils .literal} if this **Projection** performs an
orthogonal projection.

------------------------------------------------------------------------

:ref:\`Projection\<class_Projection\>\` **jitter_offseted**(offset:
:ref:\`Vector2\<class_Vector2\>\`) \|const\|
:ref:\`🔗\<class_Projection_method_jitter_offseted\>\`

Returns a **Projection** with the X and Y values from the given
:ref:\`Vector2\<class_Vector2\>\` added to the first and second values
of the final column respectively.

------------------------------------------------------------------------

:ref:\`Projection\<class_Projection\>\`
**perspective_znear_adjusted**(new_znear: :ref:\`float\<class_float\>\`)
\|const\|
:ref:\`🔗\<class_Projection_method_perspective_znear_adjusted\>\`

Returns a **Projection** with the near clipping distance adjusted to be
`new_znear`{.docutils .literal}.

**Note:** The original **Projection** must be a perspective projection.
:::

------------------------------------------------------------------------

::: {#operator-descriptions .classref-descriptions-group .section}
## Operator Descriptions

:ref:\`bool\<class_bool\>\` **operator !=**(right:
:ref:\`Projection\<class_Projection\>\`)
:ref:\`🔗\<class_Projection_operator_neq_Projection\>\`

Returns `true`{.docutils .literal} if the projections are not equal.

**Note:** Due to floating-point precision errors, this may return
`true`{.docutils .literal}, even if the projections are virtually equal.
An `is_equal_approx`{.docutils .literal} method may be added in a future
version of Godot.

------------------------------------------------------------------------

:ref:\`Projection\<class_Projection\>\` **operator \***(right:
:ref:\`Projection\<class_Projection\>\`)
:ref:\`🔗\<class_Projection_operator_mul_Projection\>\`

Returns a **Projection** that applies the combined transformations of
this **Projection** and `right`{.docutils .literal}.

------------------------------------------------------------------------

:ref:\`Vector4\<class_Vector4\>\` **operator \***(right:
:ref:\`Vector4\<class_Vector4\>\`)
:ref:\`🔗\<class_Projection_operator_mul_Vector4\>\`

Projects (multiplies) the given :ref:\`Vector4\<class_Vector4\>\` by
this **Projection** matrix.

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **operator ==**(right:
:ref:\`Projection\<class_Projection\>\`)
:ref:\`🔗\<class_Projection_operator_eq_Projection\>\`

Returns `true`{.docutils .literal} if the projections are equal.

**Note:** Due to floating-point precision errors, this may return
`false`{.docutils .literal}, even if the projections are virtually
equal. An `is_equal_approx`{.docutils .literal} method may be added in a
future version of Godot.

------------------------------------------------------------------------

:ref:\`Vector4\<class_Vector4\>\` **operator \[\]**(index:
:ref:\`int\<class_int\>\`)
:ref:\`🔗\<class_Projection_operator_idx_int\>\`

Returns the column of the **Projection** with the given index.

Indices are in the following order: x, y, z, w.
:::
:::::::::::::::
::::::::::::::::
