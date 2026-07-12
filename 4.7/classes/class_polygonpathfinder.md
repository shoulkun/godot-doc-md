github_url
:   hide

# PolygonPathFinder {#class_PolygonPathFinder}

**Inherits:** [Resource](#class_Resource) **\<** [RefCounted](#class_RefCounted) **\<** [Object](#class_Object)

::: {.container .contribute}
There is currently no description for this class. Please help us by [contributing one](https://contributing.godotengine.org/en/latest/documentation/class_reference.html)!
:::

## Methods

------------------------------------------------------------------------

## Method Descriptions

::: {#class_PolygonPathFinder_method_find_path}
:::

[PackedVector2Array](#class_PackedVector2Array) **find_path**(from: [Vector2](#class_Vector2), to: [Vector2](#class_Vector2)) [🔗](#class_PolygonPathFinder_method_find_path)

::: {.container .contribute}
There is currently no description for this method. Please help us by [contributing one](https://contributing.godotengine.org/en/latest/documentation/class_reference.html)!
:::

------------------------------------------------------------------------

::: {#class_PolygonPathFinder_method_get_bounds}
:::

[Rect2](#class_Rect2) **get_bounds**() const (This method has no side effects. It doesn\'t modify any of the instance\'s member variables.) [🔗](#class_PolygonPathFinder_method_get_bounds)

::: {.container .contribute}
There is currently no description for this method. Please help us by [contributing one](https://contributing.godotengine.org/en/latest/documentation/class_reference.html)!
:::

------------------------------------------------------------------------

::: {#class_PolygonPathFinder_method_get_closest_point}
:::

[Vector2](#class_Vector2) **get_closest_point**(point: [Vector2](#class_Vector2)) const (This method has no side effects. It doesn\'t modify any of the instance\'s member variables.) [🔗](#class_PolygonPathFinder_method_get_closest_point)

::: {.container .contribute}
There is currently no description for this method. Please help us by [contributing one](https://contributing.godotengine.org/en/latest/documentation/class_reference.html)!
:::

------------------------------------------------------------------------

::: {#class_PolygonPathFinder_method_get_intersections}
:::

[PackedVector2Array](#class_PackedVector2Array) **get_intersections**(from: [Vector2](#class_Vector2), to: [Vector2](#class_Vector2)) const (This method has no side effects. It doesn\'t modify any of the instance\'s member variables.) [🔗](#class_PolygonPathFinder_method_get_intersections)

::: {.container .contribute}
There is currently no description for this method. Please help us by [contributing one](https://contributing.godotengine.org/en/latest/documentation/class_reference.html)!
:::

------------------------------------------------------------------------

::: {#class_PolygonPathFinder_method_get_point_penalty}
:::

[float](#class_float) **get_point_penalty**(idx: [int](#class_int)) const (This method has no side effects. It doesn\'t modify any of the instance\'s member variables.) [🔗](#class_PolygonPathFinder_method_get_point_penalty)

::: {.container .contribute}
There is currently no description for this method. Please help us by [contributing one](https://contributing.godotengine.org/en/latest/documentation/class_reference.html)!
:::

------------------------------------------------------------------------

::: {#class_PolygonPathFinder_method_is_point_inside}
:::

[bool](#class_bool) **is_point_inside**(point: [Vector2](#class_Vector2)) const (This method has no side effects. It doesn\'t modify any of the instance\'s member variables.) [🔗](#class_PolygonPathFinder_method_is_point_inside)

Returns `true` if `point` falls inside the polygon area.

``` gdscript
var polygon_path_finder = PolygonPathFinder.new()
var points = [Vector2(0.0, 0.0), Vector2(1.0, 0.0), Vector2(0.0, 1.0)]
var connections = [0, 1, 1, 2, 2, 0]
polygon_path_finder.setup(points, connections)
print(polygon_path_finder.is_point_inside(Vector2(0.2, 0.2))) # Prints true
print(polygon_path_finder.is_point_inside(Vector2(1.0, 1.0))) # Prints false
```

``` csharp
var polygonPathFinder = new PolygonPathFinder();
Vector2[] points =
[
    new Vector2(0.0f, 0.0f),
    new Vector2(1.0f, 0.0f),
    new Vector2(0.0f, 1.0f)
];
int[] connections = [0, 1, 1, 2, 2, 0];
polygonPathFinder.Setup(points, connections);
GD.Print(polygonPathFinder.IsPointInside(new Vector2(0.2f, 0.2f))); // Prints True
GD.Print(polygonPathFinder.IsPointInside(new Vector2(1.0f, 1.0f))); // Prints False
```

------------------------------------------------------------------------

::: {#class_PolygonPathFinder_method_set_point_penalty}
:::

void (No return value.) **set_point_penalty**(idx: [int](#class_int), penalty: [float](#class_float)) [🔗](#class_PolygonPathFinder_method_set_point_penalty)

::: {.container .contribute}
There is currently no description for this method. Please help us by [contributing one](https://contributing.godotengine.org/en/latest/documentation/class_reference.html)!
:::

------------------------------------------------------------------------

::: {#class_PolygonPathFinder_method_setup}
:::

void (No return value.) **setup**(points: [PackedVector2Array](#class_PackedVector2Array), connections: [PackedInt32Array](#class_PackedInt32Array)) [🔗](#class_PolygonPathFinder_method_setup)

Sets up **PolygonPathFinder** with an array of points that define the vertices of the polygon, and an array of indices that determine the edges of the polygon.

The length of `connections` must be even, returns an error if odd.

``` gdscript
var polygon_path_finder = PolygonPathFinder.new()
var points = [Vector2(0.0, 0.0), Vector2(1.0, 0.0), Vector2(0.0, 1.0)]
var connections = [0, 1, 1, 2, 2, 0]
polygon_path_finder.setup(points, connections)
```

``` csharp
var polygonPathFinder = new PolygonPathFinder();
Vector2[] points =
[
    new Vector2(0.0f, 0.0f),
    new Vector2(1.0f, 0.0f),
    new Vector2(0.0f, 1.0f)
];
int[] connections = [0, 1, 1, 2, 2, 0];
polygonPathFinder.Setup(points, connections);
```
