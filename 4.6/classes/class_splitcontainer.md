:::::::::::::: document
  ------------- ------
  github_url:   hide
  ------------- ------

::::::::::::: {#splitcontainer .section}
[]{#class-splitcontainer}

# SplitContainer

**Inherits:** :ref:\`Container\<class_Container\>\` **\<**
:ref:\`Control\<class_Control\>\` **\<**
:ref:\`CanvasItem\<class_CanvasItem\>\` **\<**
:ref:\`Node\<class_Node\>\` **\<** :ref:\`Object\<class_Object\>\`

**Inherited By:** :ref:\`HSplitContainer\<class_HSplitContainer\>\`,
:ref:\`VSplitContainer\<class_VSplitContainer\>\`

A container that arranges child controls horizontally or vertically and
provides grabbers for adjusting the split ratios between them.

::: {#description .classref-introduction-group .section}
## Description

A container that arranges child controls horizontally or vertically and
creates grabbers between them. The grabbers can be dragged around to
change the size relations between the child controls.
:::

::: {#tutorials .classref-introduction-group .section}
## Tutorials

- :doc:\`Using Containers \<../tutorials/ui/gui_containers\>\`
:::

::: {#properties .classref-reftable-group .section}
## Properties

  --------------------------------------------------------------------- ------------------------------------------------------------------------------------------------------- -------------------------------------------
  :ref:\`bool\<class_bool\>\`                                           :ref:\`collapsed\<class_SplitContainer_property_collapsed\>\`                                           `false`{.docutils .literal}
  :ref:\`bool\<class_bool\>\`                                           :ref:\`drag_area_highlight_in_editor\<class_SplitContainer_property_drag_area_highlight_in_editor\>\`   `false`{.docutils .literal}
  :ref:\`int\<class_int\>\`                                             :ref:\`drag_area_margin_begin\<class_SplitContainer_property_drag_area_margin_begin\>\`                 `0`{.docutils .literal}
  :ref:\`int\<class_int\>\`                                             :ref:\`drag_area_margin_end\<class_SplitContainer_property_drag_area_margin_end\>\`                     `0`{.docutils .literal}
  :ref:\`int\<class_int\>\`                                             :ref:\`drag_area_offset\<class_SplitContainer_property_drag_area_offset\>\`                             `0`{.docutils .literal}
  :ref:\`DraggerVisibility\<enum_SplitContainer_DraggerVisibility\>\`   :ref:\`dragger_visibility\<class_SplitContainer_property_dragger_visibility\>\`                         `0`{.docutils .literal}
  :ref:\`bool\<class_bool\>\`                                           :ref:\`dragging_enabled\<class_SplitContainer_property_dragging_enabled\>\`                             `true`{.docutils .literal}
  :ref:\`int\<class_int\>\`                                             :ref:\`split_offset\<class_SplitContainer_property_split_offset\>\`                                     `0`{.docutils .literal}
  :ref:\`PackedInt32Array\<class_PackedInt32Array\>\`                   :ref:\`split_offsets\<class_SplitContainer_property_split_offsets\>\`                                   `PackedInt32Array(0)`{.docutils .literal}
  :ref:\`bool\<class_bool\>\`                                           :ref:\`touch_dragger_enabled\<class_SplitContainer_property_touch_dragger_enabled\>\`                   `false`{.docutils .literal}
  :ref:\`bool\<class_bool\>\`                                           :ref:\`vertical\<class_SplitContainer_property_vertical\>\`                                             `false`{.docutils .literal}
  --------------------------------------------------------------------- ------------------------------------------------------------------------------------------------------- -------------------------------------------
:::

::: {#methods .classref-reftable-group .section}
## Methods

  -------------------------------------------------------------------- ------------------------------------------------------------------------------------------------------------------------------
  \|void\|                                                             :ref:\`clamp_split_offset\<class_SplitContainer_method_clamp_split_offset\>\`(priority_index: :ref:\`int\<class_int\>\` = 0)
  :ref:\`Control\<class_Control\>\`                                    :ref:\`get_drag_area_control\<class_SplitContainer_method_get_drag_area_control\>\`()
  :ref:\`Array\<class_Array\>\`\[:ref:\`Control\<class_Control\>\`\]   :ref:\`get_drag_area_controls\<class_SplitContainer_method_get_drag_area_controls\>\`()
  -------------------------------------------------------------------- ------------------------------------------------------------------------------------------------------------------------------
:::

::: {#theme-properties .classref-reftable-group .section}
## Theme Properties

  --------------------------------------- ------------------------------------------------------------------------------------------------------ -------------------------------------------
  :ref:\`Color\<class_Color\>\`           :ref:\`touch_dragger_color\<class_SplitContainer_theme_color_touch_dragger_color\>\`                   `Color(1, 1, 1, 0.3)`{.docutils .literal}
  :ref:\`Color\<class_Color\>\`           :ref:\`touch_dragger_hover_color\<class_SplitContainer_theme_color_touch_dragger_hover_color\>\`       `Color(1, 1, 1, 0.6)`{.docutils .literal}
  :ref:\`Color\<class_Color\>\`           :ref:\`touch_dragger_pressed_color\<class_SplitContainer_theme_color_touch_dragger_pressed_color\>\`   `Color(1, 1, 1, 1)`{.docutils .literal}
  :ref:\`int\<class_int\>\`               :ref:\`autohide\<class_SplitContainer_theme_constant_autohide\>\`                                      `1`{.docutils .literal}
  :ref:\`int\<class_int\>\`               :ref:\`minimum_grab_thickness\<class_SplitContainer_theme_constant_minimum_grab_thickness\>\`          `6`{.docutils .literal}
  :ref:\`int\<class_int\>\`               :ref:\`separation\<class_SplitContainer_theme_constant_separation\>\`                                  `12`{.docutils .literal}
  :ref:\`Texture2D\<class_Texture2D\>\`   :ref:\`grabber\<class_SplitContainer_theme_icon_grabber\>\`                                             
  :ref:\`Texture2D\<class_Texture2D\>\`   :ref:\`h_grabber\<class_SplitContainer_theme_icon_h_grabber\>\`                                         
  :ref:\`Texture2D\<class_Texture2D\>\`   :ref:\`h_touch_dragger\<class_SplitContainer_theme_icon_h_touch_dragger\>\`                             
  :ref:\`Texture2D\<class_Texture2D\>\`   :ref:\`touch_dragger\<class_SplitContainer_theme_icon_touch_dragger\>\`                                 
  :ref:\`Texture2D\<class_Texture2D\>\`   :ref:\`v_grabber\<class_SplitContainer_theme_icon_v_grabber\>\`                                         
  :ref:\`Texture2D\<class_Texture2D\>\`   :ref:\`v_touch_dragger\<class_SplitContainer_theme_icon_v_touch_dragger\>\`                             
  :ref:\`StyleBox\<class_StyleBox\>\`     :ref:\`split_bar_background\<class_SplitContainer_theme_style_split_bar_background\>\`                  
  --------------------------------------- ------------------------------------------------------------------------------------------------------ -------------------------------------------
:::

------------------------------------------------------------------------

::: {#signals .classref-descriptions-group .section}
## Signals

**drag_ended**() :ref:\`🔗\<class_SplitContainer_signal_drag_ended\>\`

Emitted when the user ends dragging.

------------------------------------------------------------------------

**drag_started**()
:ref:\`🔗\<class_SplitContainer_signal_drag_started\>\`

Emitted when the user starts dragging.

------------------------------------------------------------------------

**dragged**(offset: :ref:\`int\<class_int\>\`)
:ref:\`🔗\<class_SplitContainer_signal_dragged\>\`

Emitted when any dragger is dragged by user.
:::

------------------------------------------------------------------------

::: {#enumerations .classref-descriptions-group .section}
## Enumerations

enum **DraggerVisibility**:
:ref:\`🔗\<enum_SplitContainer_DraggerVisibility\>\`

:ref:\`DraggerVisibility\<enum_SplitContainer_DraggerVisibility\>\`
**DRAGGER_VISIBLE** = `0`{.docutils .literal}

The split dragger icon is always visible when
:ref:\`autohide\<class_SplitContainer_theme_constant_autohide\>\` is
`false`{.docutils .literal}, otherwise visible only when the cursor
hovers it.

The size of the grabber icon determines the minimum
:ref:\`separation\<class_SplitContainer_theme_constant_separation\>\`.

The dragger icon is automatically hidden if the length of the grabber
icon is longer than the split bar.

:ref:\`DraggerVisibility\<enum_SplitContainer_DraggerVisibility\>\`
**DRAGGER_HIDDEN** = `1`{.docutils .literal}

The split dragger icon is never visible regardless of the value of
:ref:\`autohide\<class_SplitContainer_theme_constant_autohide\>\`.

The size of the grabber icon determines the minimum
:ref:\`separation\<class_SplitContainer_theme_constant_separation\>\`.

:ref:\`DraggerVisibility\<enum_SplitContainer_DraggerVisibility\>\`
**DRAGGER_HIDDEN_COLLAPSED** = `2`{.docutils .literal}

The split dragger icon is not visible, and the split bar is collapsed to
zero thickness.
:::

------------------------------------------------------------------------

::: {#property-descriptions .classref-descriptions-group .section}
## Property Descriptions

:ref:\`bool\<class_bool\>\` **collapsed** = `false`{.docutils .literal}
:ref:\`🔗\<class_SplitContainer_property_collapsed\>\`

- \|void\| **set_collapsed**(value: :ref:\`bool\<class_bool\>\`)
- :ref:\`bool\<class_bool\>\` **is_collapsed**()

If `true`{.docutils .literal}, the draggers will be disabled and the
children will be sized as if all
:ref:\`split_offsets\<class_SplitContainer_property_split_offsets\>\`
were `0`{.docutils .literal}.

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **drag_area_highlight_in_editor** =
`false`{.docutils .literal}
:ref:\`🔗\<class_SplitContainer_property_drag_area_highlight_in_editor\>\`

- \|void\| **set_drag_area_highlight_in_editor**(value:
  :ref:\`bool\<class_bool\>\`)
- :ref:\`bool\<class_bool\>\`
  **is_drag_area_highlight_in_editor_enabled**()

Highlights the drag area :ref:\`Rect2\<class_Rect2\>\` so you can see
where it is during development. The drag area is gold if
:ref:\`dragging_enabled\<class_SplitContainer_property_dragging_enabled\>\`
is `true`{.docutils .literal}, and red if `false`{.docutils .literal}.

------------------------------------------------------------------------

:ref:\`int\<class_int\>\` **drag_area_margin_begin** = `0`{.docutils
.literal}
:ref:\`🔗\<class_SplitContainer_property_drag_area_margin_begin\>\`

- \|void\| **set_drag_area_margin_begin**(value:
  :ref:\`int\<class_int\>\`)
- :ref:\`int\<class_int\>\` **get_drag_area_margin_begin**()

Reduces the size of the drag area and split bar
:ref:\`split_bar_background\<class_SplitContainer_theme_style_split_bar_background\>\`
at the beginning of the container.

------------------------------------------------------------------------

:ref:\`int\<class_int\>\` **drag_area_margin_end** = `0`{.docutils
.literal}
:ref:\`🔗\<class_SplitContainer_property_drag_area_margin_end\>\`

- \|void\| **set_drag_area_margin_end**(value:
  :ref:\`int\<class_int\>\`)
- :ref:\`int\<class_int\>\` **get_drag_area_margin_end**()

Reduces the size of the drag area and split bar
:ref:\`split_bar_background\<class_SplitContainer_theme_style_split_bar_background\>\`
at the end of the container.

------------------------------------------------------------------------

:ref:\`int\<class_int\>\` **drag_area_offset** = `0`{.docutils .literal}
:ref:\`🔗\<class_SplitContainer_property_drag_area_offset\>\`

- \|void\| **set_drag_area_offset**(value: :ref:\`int\<class_int\>\`)
- :ref:\`int\<class_int\>\` **get_drag_area_offset**()

Shifts the drag area in the axis of the container to prevent the drag
area from overlapping the :ref:\`ScrollBar\<class_ScrollBar\>\` or other
selectable :ref:\`Control\<class_Control\>\` of a child node.

------------------------------------------------------------------------

:ref:\`DraggerVisibility\<enum_SplitContainer_DraggerVisibility\>\`
**dragger_visibility** = `0`{.docutils .literal}
:ref:\`🔗\<class_SplitContainer_property_dragger_visibility\>\`

- \|void\| **set_dragger_visibility**(value:
  :ref:\`DraggerVisibility\<enum_SplitContainer_DraggerVisibility\>\`)
- :ref:\`DraggerVisibility\<enum_SplitContainer_DraggerVisibility\>\`
  **get_dragger_visibility**()

Determines the dragger\'s visibility. This property does not determine
whether dragging is enabled or not. Use
:ref:\`dragging_enabled\<class_SplitContainer_property_dragging_enabled\>\`
for that.

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **dragging_enabled** = `true`{.docutils
.literal} :ref:\`🔗\<class_SplitContainer_property_dragging_enabled\>\`

- \|void\| **set_dragging_enabled**(value: :ref:\`bool\<class_bool\>\`)
- :ref:\`bool\<class_bool\>\` **is_dragging_enabled**()

Enables or disables split dragging.

------------------------------------------------------------------------

:ref:\`int\<class_int\>\` **split_offset** = `0`{.docutils .literal}
:ref:\`🔗\<class_SplitContainer_property_split_offset\>\`

- \|void\| **set_split_offset**(value: :ref:\`int\<class_int\>\`)
- :ref:\`int\<class_int\>\` **get_split_offset**()

**Deprecated:** Use
:ref:\`split_offsets\<class_SplitContainer_property_split_offsets\>\`
instead. The first element of the array is the split offset between the
first two children.

The first element of
:ref:\`split_offsets\<class_SplitContainer_property_split_offsets\>\`.

------------------------------------------------------------------------

:ref:\`PackedInt32Array\<class_PackedInt32Array\>\` **split_offsets** =
`PackedInt32Array(0)`{.docutils .literal}
:ref:\`🔗\<class_SplitContainer_property_split_offsets\>\`

- \|void\| **set_split_offsets**(value:
  :ref:\`PackedInt32Array\<class_PackedInt32Array\>\`)
- :ref:\`PackedInt32Array\<class_PackedInt32Array\>\`
  **get_split_offsets**()

Offsets for each dragger in pixels. Each one is the offset of the split
between the :ref:\`Control\<class_Control\>\` nodes before and after the
dragger, with `0`{.docutils .literal} being the default position. The
default position is based on the :ref:\`Control\<class_Control\>\` nodes
expand flags and minimum sizes. See
:ref:\`Control.size_flags_horizontal\<class_Control_property_size_flags_horizontal\>\`,
:ref:\`Control.size_flags_vertical\<class_Control_property_size_flags_vertical\>\`,
and
:ref:\`Control.size_flags_stretch_ratio\<class_Control_property_size_flags_stretch_ratio\>\`.

If none of the :ref:\`Control\<class_Control\>\` nodes before the
dragger are expanded, the default position will be at the start of the
**SplitContainer**. If none of the :ref:\`Control\<class_Control\>\`
nodes after the dragger are expanded, the default position will be at
the end of the **SplitContainer**. If the dragger is in between expanded
:ref:\`Control\<class_Control\>\` nodes, the default position will be in
the middle, based on the
:ref:\`Control.size_flags_stretch_ratio\<class_Control_property_size_flags_stretch_ratio\>\`s
and minimum sizes.

**Note:** If the split offsets cause :ref:\`Control\<class_Control\>\`
nodes to overlap, the first split will take priority when resolving the
positions.

**Note:** The returned array is *copied* and any changes to it will not
update the original property value. See
:ref:\`PackedInt32Array\<class_PackedInt32Array\>\` for more details.

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **touch_dragger_enabled** =
`false`{.docutils .literal}
:ref:\`🔗\<class_SplitContainer_property_touch_dragger_enabled\>\`

- \|void\| **set_touch_dragger_enabled**(value:
  :ref:\`bool\<class_bool\>\`)
- :ref:\`bool\<class_bool\>\` **is_touch_dragger_enabled**()

If `true`{.docutils .literal}, a touch-friendly drag handle will be
enabled for better usability on smaller screens. Unlike the standard
grabber, this drag handle overlaps the **SplitContainer**\'s children
and does not affect their minimum separation. The standard grabber will
no longer be drawn when this option is enabled.

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **vertical** = `false`{.docutils .literal}
:ref:\`🔗\<class_SplitContainer_property_vertical\>\`

- \|void\| **set_vertical**(value: :ref:\`bool\<class_bool\>\`)
- :ref:\`bool\<class_bool\>\` **is_vertical**()

If `true`{.docutils .literal}, the **SplitContainer** will arrange its
children vertically, rather than horizontally.

Can\'t be changed when using
:ref:\`HSplitContainer\<class_HSplitContainer\>\` and
:ref:\`VSplitContainer\<class_VSplitContainer\>\`.
:::

------------------------------------------------------------------------

::: {#method-descriptions .classref-descriptions-group .section}
## Method Descriptions

\|void\| **clamp_split_offset**(priority_index:
:ref:\`int\<class_int\>\` = 0)
:ref:\`🔗\<class_SplitContainer_method_clamp_split_offset\>\`

Clamps the
:ref:\`split_offsets\<class_SplitContainer_property_split_offsets\>\`
values to ensure they are within valid ranges and do not overlap with
each other. When overlaps occur, this method prioritizes one split
offset (at index `priority_index`{.docutils .literal}) by clamping any
overlapping split offsets to it.

------------------------------------------------------------------------

:ref:\`Control\<class_Control\>\` **get_drag_area_control**()
:ref:\`🔗\<class_SplitContainer_method_get_drag_area_control\>\`

**Deprecated:** Use the first element of
:ref:\`get_drag_area_controls()\<class_SplitContainer_method_get_drag_area_controls\>\`
instead.

Returns the drag area :ref:\`Control\<class_Control\>\`. For example,
you can move a pre-configured button into the drag area
:ref:\`Control\<class_Control\>\` so that it rides along with the split
bar. Try setting the :ref:\`Button\<class_Button\>\` anchors to
`center`{.docutils .literal} prior to the `reparent()`{.docutils
.literal} call.

``` literal-block

$BarnacleButton.reparent($SplitContainer.get_drag_area_control())
```

**Note:** The drag area :ref:\`Control\<class_Control\>\` is drawn over
the **SplitContainer**\'s children, so
:ref:\`CanvasItem\<class_CanvasItem\>\` draw objects called from the
:ref:\`Control\<class_Control\>\` and children added to the
:ref:\`Control\<class_Control\>\` will also appear over the
**SplitContainer**\'s children. Try setting
:ref:\`Control.mouse_filter\<class_Control_property_mouse_filter\>\` of
custom children to
:ref:\`Control.MOUSE_FILTER_IGNORE\<class_Control_constant_MOUSE_FILTER_IGNORE\>\`
to prevent blocking the mouse from dragging if desired.

**Warning:** This is a required internal node, removing and freeing it
may cause a crash.

------------------------------------------------------------------------

:ref:\`Array\<class_Array\>\`\[:ref:\`Control\<class_Control\>\`\]
**get_drag_area_controls**()
:ref:\`🔗\<class_SplitContainer_method_get_drag_area_controls\>\`

Returns an :ref:\`Array\<class_Array\>\` of the drag area
:ref:\`Control\<class_Control\>\`s. These are the interactable
:ref:\`Control\<class_Control\>\` nodes between each child. For example,
this can be used to add a pre-configured button to a drag area
:ref:\`Control\<class_Control\>\` so that it rides along with the split
bar. Try setting the :ref:\`Button\<class_Button\>\` anchors to
`center`{.docutils .literal} prior to the
:ref:\`Node.reparent()\<class_Node_method_reparent\>\` call.

``` literal-block

$BarnacleButton.reparent($SplitContainer.get_drag_area_controls()[0])
```

**Note:** The drag area :ref:\`Control\<class_Control\>\`s are drawn
over the **SplitContainer**\'s children, so
:ref:\`CanvasItem\<class_CanvasItem\>\` draw objects called from a drag
area and children added to it will also appear over the
**SplitContainer**\'s children. Try setting
:ref:\`Control.mouse_filter\<class_Control_property_mouse_filter\>\` of
custom children to
:ref:\`Control.MOUSE_FILTER_IGNORE\<class_Control_constant_MOUSE_FILTER_IGNORE\>\`
to prevent blocking the mouse from dragging if desired.

**Warning:** These are required internal nodes, removing or freeing them
may cause a crash.
:::

------------------------------------------------------------------------

::: {#theme-property-descriptions .classref-descriptions-group .section}
## Theme Property Descriptions

:ref:\`Color\<class_Color\>\` **touch_dragger_color** =
`Color(1, 1, 1, 0.3)`{.docutils .literal}
:ref:\`🔗\<class_SplitContainer_theme_color_touch_dragger_color\>\`

The color of the touch dragger.

------------------------------------------------------------------------

:ref:\`Color\<class_Color\>\` **touch_dragger_hover_color** =
`Color(1, 1, 1, 0.6)`{.docutils .literal}
:ref:\`🔗\<class_SplitContainer_theme_color_touch_dragger_hover_color\>\`

The color of the touch dragger when hovered.

------------------------------------------------------------------------

:ref:\`Color\<class_Color\>\` **touch_dragger_pressed_color** =
`Color(1, 1, 1, 1)`{.docutils .literal}
:ref:\`🔗\<class_SplitContainer_theme_color_touch_dragger_pressed_color\>\`

The color of the touch dragger when pressed.

------------------------------------------------------------------------

:ref:\`int\<class_int\>\` **autohide** = `1`{.docutils .literal}
:ref:\`🔗\<class_SplitContainer_theme_constant_autohide\>\`

Boolean value. If `1`{.docutils .literal} (`true`{.docutils .literal}),
the grabbers will hide automatically when they aren\'t under the cursor.
If `0`{.docutils .literal} (`false`{.docutils .literal}), the grabbers
are always visible. The
:ref:\`dragger_visibility\<class_SplitContainer_property_dragger_visibility\>\`
must be
:ref:\`DRAGGER_VISIBLE\<class_SplitContainer_constant_DRAGGER_VISIBLE\>\`.

------------------------------------------------------------------------

:ref:\`int\<class_int\>\` **minimum_grab_thickness** = `6`{.docutils
.literal}
:ref:\`🔗\<class_SplitContainer_theme_constant_minimum_grab_thickness\>\`

The minimum thickness of the area users can click on to grab a split
bar. This ensures that the split bar can still be dragged if
:ref:\`separation\<class_SplitContainer_theme_constant_separation\>\` or
:ref:\`h_grabber\<class_SplitContainer_theme_icon_h_grabber\>\` /
:ref:\`v_grabber\<class_SplitContainer_theme_icon_v_grabber\>\`\'s size
is too narrow to easily select.

------------------------------------------------------------------------

:ref:\`int\<class_int\>\` **separation** = `12`{.docutils .literal}
:ref:\`🔗\<class_SplitContainer_theme_constant_separation\>\`

The split bar thickness, i.e., the gap between each child of the
container. This is overridden by the size of the grabber icon if
:ref:\`dragger_visibility\<class_SplitContainer_property_dragger_visibility\>\`
is set to
:ref:\`DRAGGER_VISIBLE\<class_SplitContainer_constant_DRAGGER_VISIBLE\>\`,
or
:ref:\`DRAGGER_HIDDEN\<class_SplitContainer_constant_DRAGGER_HIDDEN\>\`,
and
:ref:\`separation\<class_SplitContainer_theme_constant_separation\>\` is
smaller than the size of the grabber icon in the same axis.

**Note:** To obtain
:ref:\`separation\<class_SplitContainer_theme_constant_separation\>\`
values less than the size of the grabber icon, for example a
`1 px`{.docutils .literal} hairline, set
:ref:\`h_grabber\<class_SplitContainer_theme_icon_h_grabber\>\` or
:ref:\`v_grabber\<class_SplitContainer_theme_icon_v_grabber\>\` to a new
:ref:\`ImageTexture\<class_ImageTexture\>\`, which effectively sets the
grabber icon size to `0 px`{.docutils .literal}.

------------------------------------------------------------------------

:ref:\`Texture2D\<class_Texture2D\>\` **grabber**
:ref:\`🔗\<class_SplitContainer_theme_icon_grabber\>\`

The icon used for the grabbers drawn in the separations. This is only
used in :ref:\`HSplitContainer\<class_HSplitContainer\>\` and
:ref:\`VSplitContainer\<class_VSplitContainer\>\`. For
**SplitContainer**, see
:ref:\`h_grabber\<class_SplitContainer_theme_icon_h_grabber\>\` and
:ref:\`v_grabber\<class_SplitContainer_theme_icon_v_grabber\>\` instead.

------------------------------------------------------------------------

:ref:\`Texture2D\<class_Texture2D\>\` **h_grabber**
:ref:\`🔗\<class_SplitContainer_theme_icon_h_grabber\>\`

The icon used for the grabbers drawn in the separations when
:ref:\`vertical\<class_SplitContainer_property_vertical\>\` is
`false`{.docutils .literal}.

------------------------------------------------------------------------

:ref:\`Texture2D\<class_Texture2D\>\` **h_touch_dragger**
:ref:\`🔗\<class_SplitContainer_theme_icon_h_touch_dragger\>\`

The icon used for the drag handle when
:ref:\`touch_dragger_enabled\<class_SplitContainer_property_touch_dragger_enabled\>\`
is `true`{.docutils .literal} and
:ref:\`vertical\<class_SplitContainer_property_vertical\>\` is
`false`{.docutils .literal}.

------------------------------------------------------------------------

:ref:\`Texture2D\<class_Texture2D\>\` **touch_dragger**
:ref:\`🔗\<class_SplitContainer_theme_icon_touch_dragger\>\`

The icon used for the drag handle when
:ref:\`touch_dragger_enabled\<class_SplitContainer_property_touch_dragger_enabled\>\`
is `true`{.docutils .literal}. This is only used in
:ref:\`HSplitContainer\<class_HSplitContainer\>\` and
:ref:\`VSplitContainer\<class_VSplitContainer\>\`. For
**SplitContainer**, see
:ref:\`h_touch_dragger\<class_SplitContainer_theme_icon_h_touch_dragger\>\`
and
:ref:\`v_touch_dragger\<class_SplitContainer_theme_icon_v_touch_dragger\>\`
instead.

------------------------------------------------------------------------

:ref:\`Texture2D\<class_Texture2D\>\` **v_grabber**
:ref:\`🔗\<class_SplitContainer_theme_icon_v_grabber\>\`

The icon used for the grabbers drawn in the separations when
:ref:\`vertical\<class_SplitContainer_property_vertical\>\` is
`true`{.docutils .literal}.

------------------------------------------------------------------------

:ref:\`Texture2D\<class_Texture2D\>\` **v_touch_dragger**
:ref:\`🔗\<class_SplitContainer_theme_icon_v_touch_dragger\>\`

The icon used for the drag handle when
:ref:\`touch_dragger_enabled\<class_SplitContainer_property_touch_dragger_enabled\>\`
is `true`{.docutils .literal} and
:ref:\`vertical\<class_SplitContainer_property_vertical\>\` is
`true`{.docutils .literal}.

------------------------------------------------------------------------

:ref:\`StyleBox\<class_StyleBox\>\` **split_bar_background**
:ref:\`🔗\<class_SplitContainer_theme_style_split_bar_background\>\`

Determines the background of the split bar if its thickness is greater
than zero.
:::
:::::::::::::
::::::::::::::
