::::::::: document
  ------------- ------
  github_url:   hide
  ------------- ------

:::::::: {#subviewportcontainer .section}
[]{#class-subviewportcontainer}

# SubViewportContainer

**Inherits:** :ref:\`Container\<class_Container\>\` **\<**
:ref:\`Control\<class_Control\>\` **\<**
:ref:\`CanvasItem\<class_CanvasItem\>\` **\<**
:ref:\`Node\<class_Node\>\` **\<** :ref:\`Object\<class_Object\>\`

A container used for displaying the contents of a
:ref:\`SubViewport\<class_SubViewport\>\`.

::: {#description .classref-introduction-group .section}
## Description

A container that displays the contents of underlying
:ref:\`SubViewport\<class_SubViewport\>\` child nodes. It uses the
combined size of the :ref:\`SubViewport\<class_SubViewport\>\`s as
minimum size, unless
:ref:\`stretch\<class_SubViewportContainer_property_stretch\>\` is
enabled.

**Note:** Changing a **SubViewportContainer**\'s
:ref:\`Control.scale\<class_Control_property_scale\>\` will cause its
contents to appear distorted. To change its visual size without causing
distortion, adjust the node\'s margins instead (if it\'s not already in
a container).

**Note:** The **SubViewportContainer** forwards mouse-enter and
mouse-exit notifications to its sub-viewports.
:::

::: {#properties .classref-reftable-group .section}
## Properties

  ---------------------------------------------- ------------------------------------------------------------------------------- -------------------------------------------------------------------------------------------
  :ref:\`FocusMode\<enum_Control_FocusMode\>\`   focus_mode                                                                      `1`{.docutils .literal} (overrides :ref:\`Control\<class_Control_property_focus_mode\>\`)
  :ref:\`bool\<class_bool\>\`                    :ref:\`mouse_target\<class_SubViewportContainer_property_mouse_target\>\`       `false`{.docutils .literal}
  :ref:\`bool\<class_bool\>\`                    :ref:\`stretch\<class_SubViewportContainer_property_stretch\>\`                 `false`{.docutils .literal}
  :ref:\`int\<class_int\>\`                      :ref:\`stretch_shrink\<class_SubViewportContainer_property_stretch_shrink\>\`   `1`{.docutils .literal}
  ---------------------------------------------- ------------------------------------------------------------------------------- -------------------------------------------------------------------------------------------
:::

::: {#methods .classref-reftable-group .section}
## Methods

  ----------------------------- ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------
  :ref:\`bool\<class_bool\>\`   :ref:\`_propagate_input_event\<class_SubViewportContainer_private_method__propagate_input_event\>\`(event: :ref:\`InputEvent\<class_InputEvent\>\`) \|virtual\| \|const\|
  ----------------------------- ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------
:::

------------------------------------------------------------------------

::: {#property-descriptions .classref-descriptions-group .section}
## Property Descriptions

:ref:\`bool\<class_bool\>\` **mouse_target** = `false`{.docutils
.literal}
:ref:\`🔗\<class_SubViewportContainer_property_mouse_target\>\`

- \|void\| **set_mouse_target**(value: :ref:\`bool\<class_bool\>\`)
- :ref:\`bool\<class_bool\>\` **is_mouse_target_enabled**()

Configure, if either the **SubViewportContainer** or alternatively the
:ref:\`Control\<class_Control\>\` nodes of its
:ref:\`SubViewport\<class_SubViewport\>\` children should be available
as targets of mouse-related functionalities, like identifying the drop
target in drag-and-drop operations or cursor shape of hovered
:ref:\`Control\<class_Control\>\` node.

If `false`{.docutils .literal}, the :ref:\`Control\<class_Control\>\`
nodes inside its :ref:\`SubViewport\<class_SubViewport\>\` children are
considered as targets.

If `true`{.docutils .literal}, the **SubViewportContainer** itself will
be considered as a target.

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **stretch** = `false`{.docutils .literal}
:ref:\`🔗\<class_SubViewportContainer_property_stretch\>\`

- \|void\| **set_stretch**(value: :ref:\`bool\<class_bool\>\`)
- :ref:\`bool\<class_bool\>\` **is_stretch_enabled**()

If `true`{.docutils .literal}, the sub-viewport will be automatically
resized to the control\'s size.

**Note:** If `true`{.docutils .literal}, this will prohibit changing
:ref:\`SubViewport.size\<class_SubViewport_property_size\>\` of its
children manually.

------------------------------------------------------------------------

:ref:\`int\<class_int\>\` **stretch_shrink** = `1`{.docutils .literal}
:ref:\`🔗\<class_SubViewportContainer_property_stretch_shrink\>\`

- \|void\| **set_stretch_shrink**(value: :ref:\`int\<class_int\>\`)
- :ref:\`int\<class_int\>\` **get_stretch_shrink**()

Divides the sub-viewport\'s effective resolution by this value while
preserving its scale. This can be used to speed up rendering.

For example, a 1280×720 sub-viewport with
:ref:\`stretch_shrink\<class_SubViewportContainer_property_stretch_shrink\>\`
set to `2`{.docutils .literal} will be rendered at 640×360 while
occupying the same size in the container.

**Note:**
:ref:\`stretch\<class_SubViewportContainer_property_stretch\>\` must be
`true`{.docutils .literal} for this property to work.
:::

------------------------------------------------------------------------

::: {#method-descriptions .classref-descriptions-group .section}
## Method Descriptions

:ref:\`bool\<class_bool\>\` **_propagate_input_event**(event:
:ref:\`InputEvent\<class_InputEvent\>\`) \|virtual\| \|const\|
:ref:\`🔗\<class_SubViewportContainer_private_method__propagate_input_event\>\`

**Experimental:** This method may be changed or removed in future
versions.

Virtual method to be implemented by the user. If it returns
`true`{.docutils .literal}, the `event`{.docutils .literal} is
propagated to :ref:\`SubViewport\<class_SubViewport\>\` children.
Propagation doesn\'t happen if it returns `false`{.docutils .literal}.
If the function is not implemented, all events are propagated to
SubViewports.
:::
::::::::
:::::::::
