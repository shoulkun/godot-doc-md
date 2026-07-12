:::::::: document
  ------------- ------
  github_url:   hide
  ------------- ------

::::::: {#editornode3dgizmo .section}
[]{#class-editornode3dgizmo}

# EditorNode3DGizmo

**Inherits:** :ref:\`Node3DGizmo\<class_Node3DGizmo\>\` **\<**
:ref:\`RefCounted\<class_RefCounted\>\` **\<**
:ref:\`Object\<class_Object\>\`

Gizmo for editing :ref:\`Node3D\<class_Node3D\>\` objects.

::: {#description .classref-introduction-group .section}
## Description

Gizmo that is used for providing custom visualization and editing
(handles and subgizmos) for :ref:\`Node3D\<class_Node3D\>\` objects. Can
be overridden to create custom gizmos, but for simple gizmos creating an
:ref:\`EditorNode3DGizmoPlugin\<class_EditorNode3DGizmoPlugin\>\` is
usually recommended.
:::

::: {#methods .classref-reftable-group .section}
## Methods

  ------------------------------------------------------------------- -----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------
  \|void\|                                                            :ref:\`_begin_handle_action\<class_EditorNode3DGizmo_private_method__begin_handle_action\>\`(id: :ref:\`int\<class_int\>\`, secondary: :ref:\`bool\<class_bool\>\`) \|virtual\|
  \|void\|                                                            :ref:\`_commit_handle\<class_EditorNode3DGizmo_private_method__commit_handle\>\`(id: :ref:\`int\<class_int\>\`, secondary: :ref:\`bool\<class_bool\>\`, restore: :ref:\`Variant\<class_Variant\>\`, cancel: :ref:\`bool\<class_bool\>\`) \|virtual\|
  \|void\|                                                            :ref:\`_commit_subgizmos\<class_EditorNode3DGizmo_private_method__commit_subgizmos\>\`(ids: :ref:\`PackedInt32Array\<class_PackedInt32Array\>\`, restores: :ref:\`Array\<class_Array\>\`\[:ref:\`Transform3D\<class_Transform3D\>\`\], cancel: :ref:\`bool\<class_bool\>\`) \|virtual\|
  :ref:\`String\<class_String\>\`                                     :ref:\`_get_handle_name\<class_EditorNode3DGizmo_private_method__get_handle_name\>\`(id: :ref:\`int\<class_int\>\`, secondary: :ref:\`bool\<class_bool\>\`) \|virtual\| \|const\|
  :ref:\`Variant\<class_Variant\>\`                                   :ref:\`_get_handle_value\<class_EditorNode3DGizmo_private_method__get_handle_value\>\`(id: :ref:\`int\<class_int\>\`, secondary: :ref:\`bool\<class_bool\>\`) \|virtual\| \|const\|
  :ref:\`Transform3D\<class_Transform3D\>\`                           :ref:\`_get_subgizmo_transform\<class_EditorNode3DGizmo_private_method__get_subgizmo_transform\>\`(id: :ref:\`int\<class_int\>\`) \|virtual\| \|const\|
  :ref:\`bool\<class_bool\>\`                                         :ref:\`_is_handle_highlighted\<class_EditorNode3DGizmo_private_method__is_handle_highlighted\>\`(id: :ref:\`int\<class_int\>\`, secondary: :ref:\`bool\<class_bool\>\`) \|virtual\| \|const\|
  \|void\|                                                            :ref:\`_redraw\<class_EditorNode3DGizmo_private_method__redraw\>\`() \|virtual\|
  \|void\|                                                            :ref:\`_set_handle\<class_EditorNode3DGizmo_private_method__set_handle\>\`(id: :ref:\`int\<class_int\>\`, secondary: :ref:\`bool\<class_bool\>\`, camera: :ref:\`Camera3D\<class_Camera3D\>\`, point: :ref:\`Vector2\<class_Vector2\>\`) \|virtual\|
  \|void\|                                                            :ref:\`_set_subgizmo_transform\<class_EditorNode3DGizmo_private_method__set_subgizmo_transform\>\`(id: :ref:\`int\<class_int\>\`, transform: :ref:\`Transform3D\<class_Transform3D\>\`) \|virtual\|
  :ref:\`PackedInt32Array\<class_PackedInt32Array\>\`                 :ref:\`_subgizmos_intersect_frustum\<class_EditorNode3DGizmo_private_method__subgizmos_intersect_frustum\>\`(camera: :ref:\`Camera3D\<class_Camera3D\>\`, frustum: :ref:\`Array\<class_Array\>\`\[:ref:\`Plane\<class_Plane\>\`\]) \|virtual\| \|const\|
  :ref:\`int\<class_int\>\`                                           :ref:\`_subgizmos_intersect_ray\<class_EditorNode3DGizmo_private_method__subgizmos_intersect_ray\>\`(camera: :ref:\`Camera3D\<class_Camera3D\>\`, point: :ref:\`Vector2\<class_Vector2\>\`) \|virtual\| \|const\|
  \|void\|                                                            :ref:\`add_collision_segments\<class_EditorNode3DGizmo_method_add_collision_segments\>\`(segments: :ref:\`PackedVector3Array\<class_PackedVector3Array\>\`)
  \|void\|                                                            :ref:\`add_collision_triangles\<class_EditorNode3DGizmo_method_add_collision_triangles\>\`(triangles: :ref:\`TriangleMesh\<class_TriangleMesh\>\`)
  \|void\|                                                            :ref:\`add_handles\<class_EditorNode3DGizmo_method_add_handles\>\`(handles: :ref:\`PackedVector3Array\<class_PackedVector3Array\>\`, material: :ref:\`Material\<class_Material\>\`, ids: :ref:\`PackedInt32Array\<class_PackedInt32Array\>\`, billboard: :ref:\`bool\<class_bool\>\` = false, secondary: :ref:\`bool\<class_bool\>\` = false)
  \|void\|                                                            :ref:\`add_lines\<class_EditorNode3DGizmo_method_add_lines\>\`(lines: :ref:\`PackedVector3Array\<class_PackedVector3Array\>\`, material: :ref:\`Material\<class_Material\>\`, billboard: :ref:\`bool\<class_bool\>\` = false, modulate: :ref:\`Color\<class_Color\>\` = Color(1, 1, 1, 1))
  \|void\|                                                            :ref:\`add_mesh\<class_EditorNode3DGizmo_method_add_mesh\>\`(mesh: :ref:\`Mesh\<class_Mesh\>\`, material: :ref:\`Material\<class_Material\>\` = null, transform: :ref:\`Transform3D\<class_Transform3D\>\` = Transform3D(1, 0, 0, 0, 1, 0, 0, 0, 1, 0, 0, 0), skeleton: :ref:\`SkinReference\<class_SkinReference\>\` = null)
  \|void\|                                                            :ref:\`add_unscaled_billboard\<class_EditorNode3DGizmo_method_add_unscaled_billboard\>\`(material: :ref:\`Material\<class_Material\>\`, default_scale: :ref:\`float\<class_float\>\` = 1, modulate: :ref:\`Color\<class_Color\>\` = Color(1, 1, 1, 1))
  \|void\|                                                            :ref:\`clear\<class_EditorNode3DGizmo_method_clear\>\`()
  :ref:\`Node3D\<class_Node3D\>\`                                     :ref:\`get_node_3d\<class_EditorNode3DGizmo_method_get_node_3d\>\`() \|const\|
  :ref:\`EditorNode3DGizmoPlugin\<class_EditorNode3DGizmoPlugin\>\`   :ref:\`get_plugin\<class_EditorNode3DGizmo_method_get_plugin\>\`() \|const\|
  :ref:\`PackedInt32Array\<class_PackedInt32Array\>\`                 :ref:\`get_subgizmo_selection\<class_EditorNode3DGizmo_method_get_subgizmo_selection\>\`() \|const\|
  :ref:\`bool\<class_bool\>\`                                         :ref:\`is_subgizmo_selected\<class_EditorNode3DGizmo_method_is_subgizmo_selected\>\`(id: :ref:\`int\<class_int\>\`) \|const\|
  \|void\|                                                            :ref:\`set_hidden\<class_EditorNode3DGizmo_method_set_hidden\>\`(hidden: :ref:\`bool\<class_bool\>\`)
  \|void\|                                                            :ref:\`set_node_3d\<class_EditorNode3DGizmo_method_set_node_3d\>\`(node: :ref:\`Node\<class_Node\>\`)
  ------------------------------------------------------------------- -----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------
:::

------------------------------------------------------------------------

:::: {#method-descriptions .classref-descriptions-group .section}
## Method Descriptions

\|void\| **_begin_handle_action**(id: :ref:\`int\<class_int\>\`,
secondary: :ref:\`bool\<class_bool\>\`) \|virtual\|
:ref:\`🔗\<class_EditorNode3DGizmo_private_method__begin_handle_action\>\`

::: {.contribute .docutils .container}
There is currently no description for this method. Please help us by
[contributing
one](https://contributing.godotengine.org/en/latest/documentation/class_reference.html){.reference
.external}!
:::

------------------------------------------------------------------------

\|void\| **_commit_handle**(id: :ref:\`int\<class_int\>\`, secondary:
:ref:\`bool\<class_bool\>\`, restore: :ref:\`Variant\<class_Variant\>\`,
cancel: :ref:\`bool\<class_bool\>\`) \|virtual\|
:ref:\`🔗\<class_EditorNode3DGizmo_private_method__commit_handle\>\`

Override this method to commit a handle being edited (handles must have
been previously added by
:ref:\`add_handles()\<class_EditorNode3DGizmo_method_add_handles\>\`).
This usually means creating an :ref:\`UndoRedo\<class_UndoRedo\>\`
action for the change, using the current handle value as \"do\" and the
`restore`{.docutils .literal} argument as \"undo\".

If the `cancel`{.docutils .literal} argument is `true`{.docutils
.literal}, the `restore`{.docutils .literal} value should be directly
set, without any :ref:\`UndoRedo\<class_UndoRedo\>\` action.

The `secondary`{.docutils .literal} argument is `true`{.docutils
.literal} when the committed handle is secondary (see
:ref:\`add_handles()\<class_EditorNode3DGizmo_method_add_handles\>\` for
more information).

------------------------------------------------------------------------

\|void\| **_commit_subgizmos**(ids:
:ref:\`PackedInt32Array\<class_PackedInt32Array\>\`, restores:
:ref:\`Array\<class_Array\>\`\[:ref:\`Transform3D\<class_Transform3D\>\`\],
cancel: :ref:\`bool\<class_bool\>\`) \|virtual\|
:ref:\`🔗\<class_EditorNode3DGizmo_private_method__commit_subgizmos\>\`

Override this method to commit a group of subgizmos being edited (see
:ref:\`_subgizmos_intersect_ray()\<class_EditorNode3DGizmo_private_method__subgizmos_intersect_ray\>\`
and
:ref:\`_subgizmos_intersect_frustum()\<class_EditorNode3DGizmo_private_method__subgizmos_intersect_frustum\>\`).
This usually means creating an :ref:\`UndoRedo\<class_UndoRedo\>\`
action for the change, using the current transforms as \"do\" and the
`restores`{.docutils .literal} transforms as \"undo\".

If the `cancel`{.docutils .literal} argument is `true`{.docutils
.literal}, the `restores`{.docutils .literal} transforms should be
directly set, without any :ref:\`UndoRedo\<class_UndoRedo\>\` action.

------------------------------------------------------------------------

:ref:\`String\<class_String\>\` **_get_handle_name**(id:
:ref:\`int\<class_int\>\`, secondary: :ref:\`bool\<class_bool\>\`)
\|virtual\| \|const\|
:ref:\`🔗\<class_EditorNode3DGizmo_private_method__get_handle_name\>\`

Override this method to return the name of an edited handle (handles
must have been previously added by
:ref:\`add_handles()\<class_EditorNode3DGizmo_method_add_handles\>\`).
Handles can be named for reference to the user when editing.

The `secondary`{.docutils .literal} argument is `true`{.docutils
.literal} when the requested handle is secondary (see
:ref:\`add_handles()\<class_EditorNode3DGizmo_method_add_handles\>\` for
more information).

------------------------------------------------------------------------

:ref:\`Variant\<class_Variant\>\` **_get_handle_value**(id:
:ref:\`int\<class_int\>\`, secondary: :ref:\`bool\<class_bool\>\`)
\|virtual\| \|const\|
:ref:\`🔗\<class_EditorNode3DGizmo_private_method__get_handle_value\>\`

Override this method to return the current value of a handle. This value
will be requested at the start of an edit and used as the
`restore`{.docutils .literal} argument in
:ref:\`_commit_handle()\<class_EditorNode3DGizmo_private_method__commit_handle\>\`.

The `secondary`{.docutils .literal} argument is `true`{.docutils
.literal} when the requested handle is secondary (see
:ref:\`add_handles()\<class_EditorNode3DGizmo_method_add_handles\>\` for
more information).

------------------------------------------------------------------------

:ref:\`Transform3D\<class_Transform3D\>\`
**_get_subgizmo_transform**(id: :ref:\`int\<class_int\>\`) \|virtual\|
\|const\|
:ref:\`🔗\<class_EditorNode3DGizmo_private_method__get_subgizmo_transform\>\`

Override this method to return the current transform of a subgizmo. This
transform will be requested at the start of an edit and used as the
`restore`{.docutils .literal} argument in
:ref:\`_commit_subgizmos()\<class_EditorNode3DGizmo_private_method__commit_subgizmos\>\`.

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **_is_handle_highlighted**(id:
:ref:\`int\<class_int\>\`, secondary: :ref:\`bool\<class_bool\>\`)
\|virtual\| \|const\|
:ref:\`🔗\<class_EditorNode3DGizmo_private_method__is_handle_highlighted\>\`

Override this method to return `true`{.docutils .literal} whenever the
given handle should be highlighted in the editor.

The `secondary`{.docutils .literal} argument is `true`{.docutils
.literal} when the requested handle is secondary (see
:ref:\`add_handles()\<class_EditorNode3DGizmo_method_add_handles\>\` for
more information).

------------------------------------------------------------------------

\|void\| **_redraw**() \|virtual\|
:ref:\`🔗\<class_EditorNode3DGizmo_private_method__redraw\>\`

Override this method to add all the gizmo elements whenever a gizmo
update is requested. It\'s common to call
:ref:\`clear()\<class_EditorNode3DGizmo_method_clear\>\` at the
beginning of this method and then add visual elements depending on the
node\'s properties.

------------------------------------------------------------------------

\|void\| **_set_handle**(id: :ref:\`int\<class_int\>\`, secondary:
:ref:\`bool\<class_bool\>\`, camera:
:ref:\`Camera3D\<class_Camera3D\>\`, point:
:ref:\`Vector2\<class_Vector2\>\`) \|virtual\|
:ref:\`🔗\<class_EditorNode3DGizmo_private_method__set_handle\>\`

Override this method to update the node properties when the user drags a
gizmo handle (previously added with
:ref:\`add_handles()\<class_EditorNode3DGizmo_method_add_handles\>\`).
The provided `point`{.docutils .literal} is the mouse position in screen
coordinates and the `camera`{.docutils .literal} can be used to convert
it to raycasts.

The `secondary`{.docutils .literal} argument is `true`{.docutils
.literal} when the edited handle is secondary (see
:ref:\`add_handles()\<class_EditorNode3DGizmo_method_add_handles\>\` for
more information).

------------------------------------------------------------------------

\|void\| **_set_subgizmo_transform**(id: :ref:\`int\<class_int\>\`,
transform: :ref:\`Transform3D\<class_Transform3D\>\`) \|virtual\|
:ref:\`🔗\<class_EditorNode3DGizmo_private_method__set_subgizmo_transform\>\`

Override this method to update the node properties during subgizmo
editing (see
:ref:\`_subgizmos_intersect_ray()\<class_EditorNode3DGizmo_private_method__subgizmos_intersect_ray\>\`
and
:ref:\`_subgizmos_intersect_frustum()\<class_EditorNode3DGizmo_private_method__subgizmos_intersect_frustum\>\`).
The `transform`{.docutils .literal} is given in the
:ref:\`Node3D\<class_Node3D\>\`\'s local coordinate system.

------------------------------------------------------------------------

:ref:\`PackedInt32Array\<class_PackedInt32Array\>\`
**_subgizmos_intersect_frustum**(camera:
:ref:\`Camera3D\<class_Camera3D\>\`, frustum:
:ref:\`Array\<class_Array\>\`\[:ref:\`Plane\<class_Plane\>\`\])
\|virtual\| \|const\|
:ref:\`🔗\<class_EditorNode3DGizmo_private_method__subgizmos_intersect_frustum\>\`

Override this method to allow selecting subgizmos using mouse drag box
selection. Given a `camera`{.docutils .literal} and a
`frustum`{.docutils .literal}, this method should return which subgizmos
are contained within the frustum. The `frustum`{.docutils .literal}
argument consists of an array with all the
:ref:\`Plane\<class_Plane\>\`s that make up the selection frustum. The
returned value should contain a list of unique subgizmo identifiers,
which can have any non-negative value and will be used in other virtual
methods like
:ref:\`_get_subgizmo_transform()\<class_EditorNode3DGizmo_private_method__get_subgizmo_transform\>\`
or
:ref:\`_commit_subgizmos()\<class_EditorNode3DGizmo_private_method__commit_subgizmos\>\`.

------------------------------------------------------------------------

:ref:\`int\<class_int\>\` **_subgizmos_intersect_ray**(camera:
:ref:\`Camera3D\<class_Camera3D\>\`, point:
:ref:\`Vector2\<class_Vector2\>\`) \|virtual\| \|const\|
:ref:\`🔗\<class_EditorNode3DGizmo_private_method__subgizmos_intersect_ray\>\`

Override this method to allow selecting subgizmos using mouse clicks.
Given a `camera`{.docutils .literal} and a `point`{.docutils .literal}
in screen coordinates, this method should return which subgizmo should
be selected. The returned value should be a unique subgizmo identifier,
which can have any non-negative value and will be used in other virtual
methods like
:ref:\`_get_subgizmo_transform()\<class_EditorNode3DGizmo_private_method__get_subgizmo_transform\>\`
or
:ref:\`_commit_subgizmos()\<class_EditorNode3DGizmo_private_method__commit_subgizmos\>\`.

------------------------------------------------------------------------

\|void\| **add_collision_segments**(segments:
:ref:\`PackedVector3Array\<class_PackedVector3Array\>\`)
:ref:\`🔗\<class_EditorNode3DGizmo_method_add_collision_segments\>\`

Adds the specified `segments`{.docutils .literal} to the gizmo\'s
collision shape for picking. Call this method during
:ref:\`_redraw()\<class_EditorNode3DGizmo_private_method__redraw\>\`.

------------------------------------------------------------------------

\|void\| **add_collision_triangles**(triangles:
:ref:\`TriangleMesh\<class_TriangleMesh\>\`)
:ref:\`🔗\<class_EditorNode3DGizmo_method_add_collision_triangles\>\`

Adds collision triangles to the gizmo for picking. A
:ref:\`TriangleMesh\<class_TriangleMesh\>\` can be generated from a
regular :ref:\`Mesh\<class_Mesh\>\` too. Call this method during
:ref:\`_redraw()\<class_EditorNode3DGizmo_private_method__redraw\>\`.

------------------------------------------------------------------------

\|void\| **add_handles**(handles:
:ref:\`PackedVector3Array\<class_PackedVector3Array\>\`, material:
:ref:\`Material\<class_Material\>\`, ids:
:ref:\`PackedInt32Array\<class_PackedInt32Array\>\`, billboard:
:ref:\`bool\<class_bool\>\` = false, secondary:
:ref:\`bool\<class_bool\>\` = false)
:ref:\`🔗\<class_EditorNode3DGizmo_method_add_handles\>\`

Adds a list of handles (points) which can be used to edit the properties
of the gizmo\'s :ref:\`Node3D\<class_Node3D\>\`. The `ids`{.docutils
.literal} argument can be used to specify a custom identifier for each
handle, if an empty array is passed, the ids will be assigned
automatically from the `handles`{.docutils .literal} argument order.

The `secondary`{.docutils .literal} argument marks the added handles as
secondary, meaning they will normally have lower selection priority than
regular handles. When the user is holding the shift key secondary
handles will switch to have higher priority than regular handles. This
change in priority can be used to place multiple handles at the same
point while still giving the user control on their selection.

There are virtual methods which will be called upon editing of these
handles. Call this method during
:ref:\`_redraw()\<class_EditorNode3DGizmo_private_method__redraw\>\`.

------------------------------------------------------------------------

\|void\| **add_lines**(lines:
:ref:\`PackedVector3Array\<class_PackedVector3Array\>\`, material:
:ref:\`Material\<class_Material\>\`, billboard:
:ref:\`bool\<class_bool\>\` = false, modulate:
:ref:\`Color\<class_Color\>\` = Color(1, 1, 1, 1))
:ref:\`🔗\<class_EditorNode3DGizmo_method_add_lines\>\`

Adds lines to the gizmo (as sets of 2 points), with a given material.
The lines are used for visualizing the gizmo. Call this method during
:ref:\`_redraw()\<class_EditorNode3DGizmo_private_method__redraw\>\`.

------------------------------------------------------------------------

\|void\| **add_mesh**(mesh: :ref:\`Mesh\<class_Mesh\>\`, material:
:ref:\`Material\<class_Material\>\` = null, transform:
:ref:\`Transform3D\<class_Transform3D\>\` = Transform3D(1, 0, 0, 0, 1,
0, 0, 0, 1, 0, 0, 0), skeleton:
:ref:\`SkinReference\<class_SkinReference\>\` = null)
:ref:\`🔗\<class_EditorNode3DGizmo_method_add_mesh\>\`

Adds a mesh to the gizmo with the specified `material`{.docutils
.literal}, local `transform`{.docutils .literal} and
`skeleton`{.docutils .literal}. Call this method during
:ref:\`_redraw()\<class_EditorNode3DGizmo_private_method__redraw\>\`.

------------------------------------------------------------------------

\|void\| **add_unscaled_billboard**(material:
:ref:\`Material\<class_Material\>\`, default_scale:
:ref:\`float\<class_float\>\` = 1, modulate:
:ref:\`Color\<class_Color\>\` = Color(1, 1, 1, 1))
:ref:\`🔗\<class_EditorNode3DGizmo_method_add_unscaled_billboard\>\`

Adds an unscaled billboard for visualization and selection. Call this
method during
:ref:\`_redraw()\<class_EditorNode3DGizmo_private_method__redraw\>\`.

------------------------------------------------------------------------

\|void\| **clear**() :ref:\`🔗\<class_EditorNode3DGizmo_method_clear\>\`

Removes everything in the gizmo including meshes, collisions and
handles.

------------------------------------------------------------------------

:ref:\`Node3D\<class_Node3D\>\` **get_node_3d**() \|const\|
:ref:\`🔗\<class_EditorNode3DGizmo_method_get_node_3d\>\`

Returns the :ref:\`Node3D\<class_Node3D\>\` node associated with this
gizmo.

------------------------------------------------------------------------

:ref:\`EditorNode3DGizmoPlugin\<class_EditorNode3DGizmoPlugin\>\`
**get_plugin**() \|const\|
:ref:\`🔗\<class_EditorNode3DGizmo_method_get_plugin\>\`

Returns the
:ref:\`EditorNode3DGizmoPlugin\<class_EditorNode3DGizmoPlugin\>\` that
owns this gizmo. It\'s useful to retrieve materials using
:ref:\`EditorNode3DGizmoPlugin.get_material()\<class_EditorNode3DGizmoPlugin_method_get_material\>\`.

------------------------------------------------------------------------

:ref:\`PackedInt32Array\<class_PackedInt32Array\>\`
**get_subgizmo_selection**() \|const\|
:ref:\`🔗\<class_EditorNode3DGizmo_method_get_subgizmo_selection\>\`

Returns a list of the currently selected subgizmos. Can be used to
highlight selected elements during
:ref:\`_redraw()\<class_EditorNode3DGizmo_private_method__redraw\>\`.

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **is_subgizmo_selected**(id:
:ref:\`int\<class_int\>\`) \|const\|
:ref:\`🔗\<class_EditorNode3DGizmo_method_is_subgizmo_selected\>\`

Returns `true`{.docutils .literal} if the given subgizmo is currently
selected. Can be used to highlight selected elements during
:ref:\`_redraw()\<class_EditorNode3DGizmo_private_method__redraw\>\`.

------------------------------------------------------------------------

\|void\| **set_hidden**(hidden: :ref:\`bool\<class_bool\>\`)
:ref:\`🔗\<class_EditorNode3DGizmo_method_set_hidden\>\`

Sets the gizmo\'s hidden state. If `true`{.docutils .literal}, the gizmo
will be hidden. If `false`{.docutils .literal}, it will be shown.

------------------------------------------------------------------------

\|void\| **set_node_3d**(node: :ref:\`Node\<class_Node\>\`)
:ref:\`🔗\<class_EditorNode3DGizmo_method_set_node_3d\>\`

Sets the reference :ref:\`Node3D\<class_Node3D\>\` node for the gizmo.
`node`{.docutils .literal} must inherit from
:ref:\`Node3D\<class_Node3D\>\`.
::::
:::::::
::::::::
