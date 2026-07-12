::::::::: document
  ------------- ------
  github_url:   hide
  ------------- ------

:::::::: {#visualshadernodeframe .section}
[]{#class-visualshadernodeframe}

# VisualShaderNodeFrame

**Inherits:**
:ref:\`VisualShaderNodeResizableBase\<class_VisualShaderNodeResizableBase\>\`
**\<** :ref:\`VisualShaderNode\<class_VisualShaderNode\>\` **\<**
:ref:\`Resource\<class_Resource\>\` **\<**
:ref:\`RefCounted\<class_RefCounted\>\` **\<**
:ref:\`Object\<class_Object\>\`

**Inherited By:**
:ref:\`VisualShaderNodeComment\<class_VisualShaderNodeComment\>\`

A frame other visual shader nodes can be attached to for better
organization.

::: {#description .classref-introduction-group .section}
## Description

A rectangular frame that can be used to group visual shader nodes
together to improve organization.

Nodes attached to the frame will move with it when it is dragged and it
can automatically resize to enclose all attached nodes.

Its title, description and color can be customized.
:::

::: {#properties .classref-reftable-group .section}
## Properties

  ----------------------------------------------------- ---------------------------------------------------------------------------------------- --------------------------------------------------
  :ref:\`PackedInt32Array\<class_PackedInt32Array\>\`   :ref:\`attached_nodes\<class_VisualShaderNodeFrame_property_attached_nodes\>\`           `PackedInt32Array()`{.docutils .literal}
  :ref:\`bool\<class_bool\>\`                           :ref:\`autoshrink\<class_VisualShaderNodeFrame_property_autoshrink\>\`                   `true`{.docutils .literal}
  :ref:\`Color\<class_Color\>\`                         :ref:\`tint_color\<class_VisualShaderNodeFrame_property_tint_color\>\`                   `Color(0.3, 0.3, 0.3, 0.75)`{.docutils .literal}
  :ref:\`bool\<class_bool\>\`                           :ref:\`tint_color_enabled\<class_VisualShaderNodeFrame_property_tint_color_enabled\>\`   `false`{.docutils .literal}
  :ref:\`String\<class_String\>\`                       :ref:\`title\<class_VisualShaderNodeFrame_property_title\>\`                             `"Title"`{.docutils .literal}
  ----------------------------------------------------- ---------------------------------------------------------------------------------------- --------------------------------------------------
:::

::: {#methods .classref-reftable-group .section}
## Methods

  ---------- ---------------------------------------------------------------------------------------------------------------------------
  \|void\|   :ref:\`add_attached_node\<class_VisualShaderNodeFrame_method_add_attached_node\>\`(node: :ref:\`int\<class_int\>\`)
  \|void\|   :ref:\`remove_attached_node\<class_VisualShaderNodeFrame_method_remove_attached_node\>\`(node: :ref:\`int\<class_int\>\`)
  ---------- ---------------------------------------------------------------------------------------------------------------------------
:::

------------------------------------------------------------------------

::: {#property-descriptions .classref-descriptions-group .section}
## Property Descriptions

:ref:\`PackedInt32Array\<class_PackedInt32Array\>\` **attached_nodes** =
`PackedInt32Array()`{.docutils .literal}
:ref:\`🔗\<class_VisualShaderNodeFrame_property_attached_nodes\>\`

- \|void\| **set_attached_nodes**(value:
  :ref:\`PackedInt32Array\<class_PackedInt32Array\>\`)
- :ref:\`PackedInt32Array\<class_PackedInt32Array\>\`
  **get_attached_nodes**()

The list of nodes attached to the frame.

**Note:** The returned array is *copied* and any changes to it will not
update the original property value. See
:ref:\`PackedInt32Array\<class_PackedInt32Array\>\` for more details.

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **autoshrink** = `true`{.docutils .literal}
:ref:\`🔗\<class_VisualShaderNodeFrame_property_autoshrink\>\`

- \|void\| **set_autoshrink_enabled**(value:
  :ref:\`bool\<class_bool\>\`)
- :ref:\`bool\<class_bool\>\` **is_autoshrink_enabled**()

If `true`{.docutils .literal}, the frame will automatically resize to
enclose all attached nodes.

------------------------------------------------------------------------

:ref:\`Color\<class_Color\>\` **tint_color** =
`Color(0.3, 0.3, 0.3, 0.75)`{.docutils .literal}
:ref:\`🔗\<class_VisualShaderNodeFrame_property_tint_color\>\`

- \|void\| **set_tint_color**(value: :ref:\`Color\<class_Color\>\`)
- :ref:\`Color\<class_Color\>\` **get_tint_color**()

The color of the frame when
:ref:\`tint_color_enabled\<class_VisualShaderNodeFrame_property_tint_color_enabled\>\`
is `true`{.docutils .literal}.

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **tint_color_enabled** = `false`{.docutils
.literal}
:ref:\`🔗\<class_VisualShaderNodeFrame_property_tint_color_enabled\>\`

- \|void\| **set_tint_color_enabled**(value:
  :ref:\`bool\<class_bool\>\`)
- :ref:\`bool\<class_bool\>\` **is_tint_color_enabled**()

If `true`{.docutils .literal}, the frame will be tinted with the color
specified in
:ref:\`tint_color\<class_VisualShaderNodeFrame_property_tint_color\>\`.

------------------------------------------------------------------------

:ref:\`String\<class_String\>\` **title** = `"Title"`{.docutils
.literal} :ref:\`🔗\<class_VisualShaderNodeFrame_property_title\>\`

- \|void\| **set_title**(value: :ref:\`String\<class_String\>\`)
- :ref:\`String\<class_String\>\` **get_title**()

The title of the node.
:::

------------------------------------------------------------------------

::: {#method-descriptions .classref-descriptions-group .section}
## Method Descriptions

\|void\| **add_attached_node**(node: :ref:\`int\<class_int\>\`)
:ref:\`🔗\<class_VisualShaderNodeFrame_method_add_attached_node\>\`

Adds a node to the list of nodes attached to the frame. Should not be
called directly, use the
:ref:\`VisualShader.attach_node_to_frame()\<class_VisualShader_method_attach_node_to_frame\>\`
method instead.

------------------------------------------------------------------------

\|void\| **remove_attached_node**(node: :ref:\`int\<class_int\>\`)
:ref:\`🔗\<class_VisualShaderNodeFrame_method_remove_attached_node\>\`

Removes a node from the list of nodes attached to the frame. Should not
be called directly, use the
:ref:\`VisualShader.detach_node_from_frame()\<class_VisualShader_method_detach_node_from_frame\>\`
method instead.
:::
::::::::
:::::::::
