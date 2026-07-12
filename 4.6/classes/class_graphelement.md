:::::::::: document
  ------------- ------
  github_url:   hide
  ------------- ------

::::::::: {#graphelement .section}
[]{#class-graphelement}

# GraphElement

**Inherits:** :ref:\`Container\<class_Container\>\` **\<**
:ref:\`Control\<class_Control\>\` **\<**
:ref:\`CanvasItem\<class_CanvasItem\>\` **\<**
:ref:\`Node\<class_Node\>\` **\<** :ref:\`Object\<class_Object\>\`

**Inherited By:** :ref:\`GraphFrame\<class_GraphFrame\>\`,
:ref:\`GraphNode\<class_GraphNode\>\`

A container that represents a basic element that can be placed inside a
:ref:\`GraphEdit\<class_GraphEdit\>\` control.

::: {#description .classref-introduction-group .section}
## Description

**GraphElement** allows to create custom elements for a
:ref:\`GraphEdit\<class_GraphEdit\>\` graph. By default such elements
can be selected, resized, and repositioned, but they cannot be
connected. For a graph element that allows for connections see
:ref:\`GraphNode\<class_GraphNode\>\`.
:::

::: {#properties .classref-reftable-group .section}
## Properties

  ----------------------------------- ------------------------------------------------------------------------- -------------------------------------
  :ref:\`bool\<class_bool\>\`         :ref:\`draggable\<class_GraphElement_property_draggable\>\`               `true`{.docutils .literal}
  :ref:\`Vector2\<class_Vector2\>\`   :ref:\`position_offset\<class_GraphElement_property_position_offset\>\`   `Vector2(0, 0)`{.docutils .literal}
  :ref:\`bool\<class_bool\>\`         :ref:\`resizable\<class_GraphElement_property_resizable\>\`               `false`{.docutils .literal}
  :ref:\`bool\<class_bool\>\`         :ref:\`scaling_menus\<class_GraphElement_property_scaling_menus\>\`       `false`{.docutils .literal}
  :ref:\`bool\<class_bool\>\`         :ref:\`selectable\<class_GraphElement_property_selectable\>\`             `true`{.docutils .literal}
  :ref:\`bool\<class_bool\>\`         :ref:\`selected\<class_GraphElement_property_selected\>\`                 `false`{.docutils .literal}
  ----------------------------------- ------------------------------------------------------------------------- -------------------------------------
:::

::: {#theme-properties .classref-reftable-group .section}
## Theme Properties

  --------------------------------------- -----------------------------------------------------------
  :ref:\`Texture2D\<class_Texture2D\>\`   :ref:\`resizer\<class_GraphElement_theme_icon_resizer\>\`
  --------------------------------------- -----------------------------------------------------------
:::

------------------------------------------------------------------------

::: {#signals .classref-descriptions-group .section}
## Signals

**delete_request**()
:ref:\`🔗\<class_GraphElement_signal_delete_request\>\`

Emitted when removing the GraphElement is requested.

------------------------------------------------------------------------

**dragged**(from: :ref:\`Vector2\<class_Vector2\>\`, to:
:ref:\`Vector2\<class_Vector2\>\`)
:ref:\`🔗\<class_GraphElement_signal_dragged\>\`

Emitted when the GraphElement is dragged.

------------------------------------------------------------------------

**node_deselected**()
:ref:\`🔗\<class_GraphElement_signal_node_deselected\>\`

Emitted when the GraphElement is deselected.

------------------------------------------------------------------------

**node_selected**()
:ref:\`🔗\<class_GraphElement_signal_node_selected\>\`

Emitted when the GraphElement is selected.

------------------------------------------------------------------------

**position_offset_changed**()
:ref:\`🔗\<class_GraphElement_signal_position_offset_changed\>\`

Emitted when the GraphElement is moved.

------------------------------------------------------------------------

**raise_request**()
:ref:\`🔗\<class_GraphElement_signal_raise_request\>\`

Emitted when displaying the GraphElement over other ones is requested.
Happens on focusing (clicking into) the GraphElement.

------------------------------------------------------------------------

**resize_end**(new_size: :ref:\`Vector2\<class_Vector2\>\`)
:ref:\`🔗\<class_GraphElement_signal_resize_end\>\`

Emitted when releasing the mouse button after dragging the resizer
handle (see
:ref:\`resizable\<class_GraphElement_property_resizable\>\`).

------------------------------------------------------------------------

**resize_request**(new_size: :ref:\`Vector2\<class_Vector2\>\`)
:ref:\`🔗\<class_GraphElement_signal_resize_request\>\`

Emitted when resizing the GraphElement is requested. Happens on dragging
the resizer handle (see
:ref:\`resizable\<class_GraphElement_property_resizable\>\`).
:::

------------------------------------------------------------------------

::: {#property-descriptions .classref-descriptions-group .section}
## Property Descriptions

:ref:\`bool\<class_bool\>\` **draggable** = `true`{.docutils .literal}
:ref:\`🔗\<class_GraphElement_property_draggable\>\`

- \|void\| **set_draggable**(value: :ref:\`bool\<class_bool\>\`)
- :ref:\`bool\<class_bool\>\` **is_draggable**()

If `true`{.docutils .literal}, the user can drag the GraphElement.

------------------------------------------------------------------------

:ref:\`Vector2\<class_Vector2\>\` **position_offset** =
`Vector2(0, 0)`{.docutils .literal}
:ref:\`🔗\<class_GraphElement_property_position_offset\>\`

- \|void\| **set_position_offset**(value:
  :ref:\`Vector2\<class_Vector2\>\`)
- :ref:\`Vector2\<class_Vector2\>\` **get_position_offset**()

The offset of the GraphElement, relative to the scroll offset of the
:ref:\`GraphEdit\<class_GraphEdit\>\`.

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **resizable** = `false`{.docutils .literal}
:ref:\`🔗\<class_GraphElement_property_resizable\>\`

- \|void\| **set_resizable**(value: :ref:\`bool\<class_bool\>\`)
- :ref:\`bool\<class_bool\>\` **is_resizable**()

If `true`{.docutils .literal}, the user can resize the GraphElement.

**Note:** Dragging the handle will only emit the
:ref:\`resize_request\<class_GraphElement_signal_resize_request\>\` and
:ref:\`resize_end\<class_GraphElement_signal_resize_end\>\` signals, the
GraphElement needs to be resized manually.

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **scaling_menus** = `false`{.docutils
.literal} :ref:\`🔗\<class_GraphElement_property_scaling_menus\>\`

- \|void\| **set_scaling_menus**(value: :ref:\`bool\<class_bool\>\`)
- :ref:\`bool\<class_bool\>\` **is_scaling_menus**()

If `true`{.docutils .literal}, :ref:\`PopupMenu\<class_PopupMenu\>\`s
that are descendants of the GraphElement are scaled with the
:ref:\`GraphEdit\<class_GraphEdit\>\` zoom.

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **selectable** = `true`{.docutils .literal}
:ref:\`🔗\<class_GraphElement_property_selectable\>\`

- \|void\| **set_selectable**(value: :ref:\`bool\<class_bool\>\`)
- :ref:\`bool\<class_bool\>\` **is_selectable**()

If `true`{.docutils .literal}, the user can select the GraphElement.

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **selected** = `false`{.docutils .literal}
:ref:\`🔗\<class_GraphElement_property_selected\>\`

- \|void\| **set_selected**(value: :ref:\`bool\<class_bool\>\`)
- :ref:\`bool\<class_bool\>\` **is_selected**()

If `true`{.docutils .literal}, the GraphElement is selected.
:::

------------------------------------------------------------------------

::: {#theme-property-descriptions .classref-descriptions-group .section}
## Theme Property Descriptions

:ref:\`Texture2D\<class_Texture2D\>\` **resizer**
:ref:\`🔗\<class_GraphElement_theme_icon_resizer\>\`

The icon used for the resizer, visible when
:ref:\`resizable\<class_GraphElement_property_resizable\>\` is enabled.
:::
:::::::::
::::::::::
