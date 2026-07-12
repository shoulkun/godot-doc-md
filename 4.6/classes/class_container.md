::::::::::: document
  ------------- ------
  github_url:   hide
  ------------- ------

:::::::::: {#container .section}
[]{#class-container}

# Container

**Inherits:** :ref:\`Control\<class_Control\>\` **\<**
:ref:\`CanvasItem\<class_CanvasItem\>\` **\<**
:ref:\`Node\<class_Node\>\` **\<** :ref:\`Object\<class_Object\>\`

**Inherited By:**
:ref:\`AspectRatioContainer\<class_AspectRatioContainer\>\`,
:ref:\`BoxContainer\<class_BoxContainer\>\`,
:ref:\`CenterContainer\<class_CenterContainer\>\`,
:ref:\`EditorProperty\<class_EditorProperty\>\`,
:ref:\`FlowContainer\<class_FlowContainer\>\`,
:ref:\`FoldableContainer\<class_FoldableContainer\>\`,
:ref:\`GraphElement\<class_GraphElement\>\`,
:ref:\`GridContainer\<class_GridContainer\>\`,
:ref:\`MarginContainer\<class_MarginContainer\>\`,
:ref:\`PanelContainer\<class_PanelContainer\>\`,
:ref:\`ScrollContainer\<class_ScrollContainer\>\`,
:ref:\`SplitContainer\<class_SplitContainer\>\`,
:ref:\`SubViewportContainer\<class_SubViewportContainer\>\`,
:ref:\`TabContainer\<class_TabContainer\>\`

Base class for all GUI containers.

::: {#description .classref-introduction-group .section}
## Description

Base class for all GUI containers. A **Container** automatically
arranges its child controls in a certain way. This class can be
inherited to make custom container types.
:::

::: {#tutorials .classref-introduction-group .section}
## Tutorials

- :doc:\`Using Containers \<../tutorials/ui/gui_containers\>\`
:::

::: {#properties .classref-reftable-group .section}
## Properties

  -------------------------------------------------- -------------- ---------------------------------------------------------------------------------------------
  :ref:\`MouseFilter\<enum_Control_MouseFilter\>\`   mouse_filter   `1`{.docutils .literal} (overrides :ref:\`Control\<class_Control_property_mouse_filter\>\`)
  -------------------------------------------------- -------------- ---------------------------------------------------------------------------------------------
:::

::: {#methods .classref-reftable-group .section}
## Methods

  ----------------------------------------------------- -------------------------------------------------------------------------------------------------------------------------------------------------------
  :ref:\`PackedInt32Array\<class_PackedInt32Array\>\`   :ref:\`_get_allowed_size_flags_horizontal\<class_Container_private_method__get_allowed_size_flags_horizontal\>\`() \|virtual\| \|const\|
  :ref:\`PackedInt32Array\<class_PackedInt32Array\>\`   :ref:\`_get_allowed_size_flags_vertical\<class_Container_private_method__get_allowed_size_flags_vertical\>\`() \|virtual\| \|const\|
  \|void\|                                              :ref:\`fit_child_in_rect\<class_Container_method_fit_child_in_rect\>\`(child: :ref:\`Control\<class_Control\>\`, rect: :ref:\`Rect2\<class_Rect2\>\`)
  \|void\|                                              :ref:\`queue_sort\<class_Container_method_queue_sort\>\`()
  ----------------------------------------------------- -------------------------------------------------------------------------------------------------------------------------------------------------------
:::

------------------------------------------------------------------------

::: {#signals .classref-descriptions-group .section}
## Signals

**pre_sort_children**()
:ref:\`🔗\<class_Container_signal_pre_sort_children\>\`

Emitted when children are going to be sorted.

------------------------------------------------------------------------

**sort_children**() :ref:\`🔗\<class_Container_signal_sort_children\>\`

Emitted when sorting the children is needed.
:::

------------------------------------------------------------------------

::: {#constants .classref-descriptions-group .section}
## Constants

**NOTIFICATION_PRE_SORT_CHILDREN** = `50`{.docutils .literal}
:ref:\`🔗\<class_Container_constant_NOTIFICATION_PRE_SORT_CHILDREN\>\`

Notification just before children are going to be sorted, in case
there\'s something to process beforehand.

**NOTIFICATION_SORT_CHILDREN** = `51`{.docutils .literal}
:ref:\`🔗\<class_Container_constant_NOTIFICATION_SORT_CHILDREN\>\`

Notification for when sorting the children, it must be obeyed
immediately.
:::

------------------------------------------------------------------------

::: {#method-descriptions .classref-descriptions-group .section}
## Method Descriptions

:ref:\`PackedInt32Array\<class_PackedInt32Array\>\`
**_get_allowed_size_flags_horizontal**() \|virtual\| \|const\|
:ref:\`🔗\<class_Container_private_method__get_allowed_size_flags_horizontal\>\`

Implement to return a list of allowed horizontal
:ref:\`SizeFlags\<enum_Control_SizeFlags\>\` for child nodes. This
doesn\'t technically prevent the usages of any other size flags, if your
implementation requires that. This only limits the options available to
the user in the Inspector dock.

**Note:** Having no size flags is equal to having
:ref:\`Control.SIZE_SHRINK_BEGIN\<class_Control_constant_SIZE_SHRINK_BEGIN\>\`.
As such, this value is always implicitly allowed.

------------------------------------------------------------------------

:ref:\`PackedInt32Array\<class_PackedInt32Array\>\`
**_get_allowed_size_flags_vertical**() \|virtual\| \|const\|
:ref:\`🔗\<class_Container_private_method__get_allowed_size_flags_vertical\>\`

Implement to return a list of allowed vertical
:ref:\`SizeFlags\<enum_Control_SizeFlags\>\` for child nodes. This
doesn\'t technically prevent the usages of any other size flags, if your
implementation requires that. This only limits the options available to
the user in the Inspector dock.

**Note:** Having no size flags is equal to having
:ref:\`Control.SIZE_SHRINK_BEGIN\<class_Control_constant_SIZE_SHRINK_BEGIN\>\`.
As such, this value is always implicitly allowed.

------------------------------------------------------------------------

\|void\| **fit_child_in_rect**(child: :ref:\`Control\<class_Control\>\`,
rect: :ref:\`Rect2\<class_Rect2\>\`)
:ref:\`🔗\<class_Container_method_fit_child_in_rect\>\`

Fit a child control in a given rect. This is mainly a helper for
creating custom container classes.

------------------------------------------------------------------------

\|void\| **queue_sort**()
:ref:\`🔗\<class_Container_method_queue_sort\>\`

Queue resort of the contained children. This is called automatically
anyway, but can be called upon request.
:::
::::::::::
:::::::::::
