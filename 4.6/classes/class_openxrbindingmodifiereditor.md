::::::::: document
  ------------- ------
  github_url:   hide
  ------------- ------

:::::::: {#openxrbindingmodifiereditor .section}
[]{#class-openxrbindingmodifiereditor}

# OpenXRBindingModifierEditor

**Inherits:** :ref:\`PanelContainer\<class_PanelContainer\>\` **\<**
:ref:\`Container\<class_Container\>\` **\<**
:ref:\`Control\<class_Control\>\` **\<**
:ref:\`CanvasItem\<class_CanvasItem\>\` **\<**
:ref:\`Node\<class_Node\>\` **\<** :ref:\`Object\<class_Object\>\`

Binding modifier editor.

::: {#description .classref-introduction-group .section}
## Description

This is the default binding modifier editor used in the OpenXR action
map.
:::

::: {#properties .classref-reftable-group .section}
## Properties

  -------------------------------------------------------------- ----------------------- ------------------------------------------------------------------------------------------------------
  \|bitfield\|\[:ref:\`SizeFlags\<enum_Control_SizeFlags\>\`\]   size_flags_horizontal   `3`{.docutils .literal} (overrides :ref:\`Control\<class_Control_property_size_flags_horizontal\>\`)
  -------------------------------------------------------------- ----------------------- ------------------------------------------------------------------------------------------------------
:::

::: {#methods .classref-reftable-group .section}
## Methods

  --------------------------------------------------------------- ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------
  :ref:\`OpenXRBindingModifier\<class_OpenXRBindingModifier\>\`   :ref:\`get_binding_modifier\<class_OpenXRBindingModifierEditor_method_get_binding_modifier\>\`() \|const\|
  \|void\|                                                        :ref:\`setup\<class_OpenXRBindingModifierEditor_method_setup\>\`(action_map: :ref:\`OpenXRActionMap\<class_OpenXRActionMap\>\`, binding_modifier: :ref:\`OpenXRBindingModifier\<class_OpenXRBindingModifier\>\`)
  --------------------------------------------------------------- ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------
:::

------------------------------------------------------------------------

::: {#signals .classref-descriptions-group .section}
## Signals

**binding_modifier_removed**(binding_modifier_editor:
:ref:\`Object\<class_Object\>\`)
:ref:\`🔗\<class_OpenXRBindingModifierEditor_signal_binding_modifier_removed\>\`

Signal emitted when the user presses the delete binding modifier button
for this modifier.
:::

------------------------------------------------------------------------

::: {#method-descriptions .classref-descriptions-group .section}
## Method Descriptions

:ref:\`OpenXRBindingModifier\<class_OpenXRBindingModifier\>\`
**get_binding_modifier**() \|const\|
:ref:\`🔗\<class_OpenXRBindingModifierEditor_method_get_binding_modifier\>\`

Returns the
:ref:\`OpenXRBindingModifier\<class_OpenXRBindingModifier\>\` currently
being edited.

------------------------------------------------------------------------

\|void\| **setup**(action_map:
:ref:\`OpenXRActionMap\<class_OpenXRActionMap\>\`, binding_modifier:
:ref:\`OpenXRBindingModifier\<class_OpenXRBindingModifier\>\`)
:ref:\`🔗\<class_OpenXRBindingModifierEditor_method_setup\>\`

Setup this editor for the provided `action_map`{.docutils .literal} and
`binding_modifier`{.docutils .literal}.
:::
::::::::
:::::::::
