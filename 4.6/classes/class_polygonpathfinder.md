::::::::::::: document
  ------------- ------
  github_url:   hide
  ------------- ------

:::::::::::: {#polygonpathfinder .section}
[]{#class-polygonpathfinder}

# PolygonPathFinder

**Inherits:** :ref:\`Resource\<class_Resource\>\` **\<**
:ref:\`RefCounted\<class_RefCounted\>\` **\<**
:ref:\`Object\<class_Object\>\`

::: {.contribute .docutils .container}
There is currently no description for this class. Please help us by
[contributing
one](https://contributing.godotengine.org/en/latest/documentation/class_reference.html){.reference
.external}!
:::

::: {#methods .classref-reftable-group .section}
## Methods

  --------------------------------------------------------- -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------
  :ref:\`PackedVector2Array\<class_PackedVector2Array\>\`   :ref:\`find_path\<class_PolygonPathFinder_method_find_path\>\`(from: :ref:\`Vector2\<class_Vector2\>\`, to: :ref:\`Vector2\<class_Vector2\>\`)
  :ref:\`Rect2\<class_Rect2\>\`                             :ref:\`get_bounds\<class_PolygonPathFinder_method_get_bounds\>\`() \|const\|
  :ref:\`Vector2\<class_Vector2\>\`                         :ref:\`get_closest_point\<class_PolygonPathFinder_method_get_closest_point\>\`(point: :ref:\`Vector2\<class_Vector2\>\`) \|const\|
  :ref:\`PackedVector2Array\<class_PackedVector2Array\>\`   :ref:\`get_intersections\<class_PolygonPathFinder_method_get_intersections\>\`(from: :ref:\`Vector2\<class_Vector2\>\`, to: :ref:\`Vector2\<class_Vector2\>\`) \|const\|
  :ref:\`float\<class_float\>\`                             :ref:\`get_point_penalty\<class_PolygonPathFinder_method_get_point_penalty\>\`(idx: :ref:\`int\<class_int\>\`) \|const\|
  :ref:\`bool\<class_bool\>\`                               :ref:\`is_point_inside\<class_PolygonPathFinder_method_is_point_inside\>\`(point: :ref:\`Vector2\<class_Vector2\>\`) \|const\|
  \|void\|                                                  :ref:\`set_point_penalty\<class_PolygonPathFinder_method_set_point_penalty\>\`(idx: :ref:\`int\<class_int\>\`, penalty: :ref:\`float\<class_float\>\`)
  \|void\|                                                  :ref:\`setup\<class_PolygonPathFinder_method_setup\>\`(points: :ref:\`PackedVector2Array\<class_PackedVector2Array\>\`, connections: :ref:\`PackedInt32Array\<class_PackedInt32Array\>\`)
  --------------------------------------------------------- -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------
:::

------------------------------------------------------------------------

::::::::: {#method-descriptions .classref-descriptions-group .section}
## Method Descriptions

:ref:\`PackedVector2Array\<class_PackedVector2Array\>\`
**find_path**(from: :ref:\`Vector2\<class_Vector2\>\`, to:
:ref:\`Vector2\<class_Vector2\>\`)
:ref:\`🔗\<class_PolygonPathFinder_method_find_path\>\`

::: {.contribute .docutils .container}
There is currently no description for this method. Please help us by
[contributing
one](https://contributing.godotengine.org/en/latest/documentation/class_reference.html){.reference
.external}!
:::

------------------------------------------------------------------------

:ref:\`Rect2\<class_Rect2\>\` **get_bounds**() \|const\|
:ref:\`🔗\<class_PolygonPathFinder_method_get_bounds\>\`

::: {.contribute .docutils .container}
There is currently no description for this method. Please help us by
[contributing
one](https://contributing.godotengine.org/en/latest/documentation/class_reference.html){.reference
.external}!
:::

------------------------------------------------------------------------

:ref:\`Vector2\<class_Vector2\>\` **get_closest_point**(point:
:ref:\`Vector2\<class_Vector2\>\`) \|const\|
:ref:\`🔗\<class_PolygonPathFinder_method_get_closest_point\>\`

::: {.contribute .docutils .container}
There is currently no description for this method. Please help us by
[contributing
one](https://contributing.godotengine.org/en/latest/documentation/class_reference.html){.reference
.external}!
:::

------------------------------------------------------------------------

:ref:\`PackedVector2Array\<class_PackedVector2Array\>\`
**get_intersections**(from: :ref:\`Vector2\<class_Vector2\>\`, to:
:ref:\`Vector2\<class_Vector2\>\`) \|const\|
:ref:\`🔗\<class_PolygonPathFinder_method_get_intersections\>\`

::: {.contribute .docutils .container}
There is currently no description for this method. Please help us by
[contributing
one](https://contributing.godotengine.org/en/latest/documentation/class_reference.html){.reference
.external}!
:::

------------------------------------------------------------------------

:ref:\`float\<class_float\>\` **get_point_penalty**(idx:
:ref:\`int\<class_int\>\`) \|const\|
:ref:\`🔗\<class_PolygonPathFinder_method_get_point_penalty\>\`

::: {.contribute .docutils .container}
There is currently no description for this method. Please help us by
[contributing
one](https://contributing.godotengine.org/en/latest/documentation/class_reference.html){.reference
.external}!
:::

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **is_point_inside**(point:
:ref:\`Vector2\<class_Vector2\>\`) \|const\|
:ref:\`🔗\<class_PolygonPathFinder_method_is_point_inside\>\`

Returns `true`{.docutils .literal} if `point`{.docutils .literal} falls
inside the polygon area.

------------------------------------------------------------------------

\|void\| **set_point_penalty**(idx: :ref:\`int\<class_int\>\`, penalty:
:ref:\`float\<class_float\>\`)
:ref:\`🔗\<class_PolygonPathFinder_method_set_point_penalty\>\`

::: {.contribute .docutils .container}
There is currently no description for this method. Please help us by
[contributing
one](https://contributing.godotengine.org/en/latest/documentation/class_reference.html){.reference
.external}!
:::

------------------------------------------------------------------------

\|void\| **setup**(points:
:ref:\`PackedVector2Array\<class_PackedVector2Array\>\`, connections:
:ref:\`PackedInt32Array\<class_PackedInt32Array\>\`)
:ref:\`🔗\<class_PolygonPathFinder_method_setup\>\`

Sets up **PolygonPathFinder** with an array of points that define the
vertices of the polygon, and an array of indices that determine the
edges of the polygon.

The length of `connections`{.docutils .literal} must be even, returns an
error if odd.
:::::::::
::::::::::::
:::::::::::::
