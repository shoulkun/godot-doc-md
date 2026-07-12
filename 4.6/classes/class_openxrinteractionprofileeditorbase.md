:::::::: document
  ------------- ------
  github_url:   hide
  ------------- ------

::::::: {#openxrinteractionprofileeditorbase .section}
[]{#class-openxrinteractionprofileeditorbase}

# OpenXRInteractionProfileEditorBase

**Inherits:** :ref:\`HBoxContainer\<class_HBoxContainer\>\` **\<**
:ref:\`BoxContainer\<class_BoxContainer\>\` **\<**
:ref:\`Container\<class_Container\>\` **\<**
:ref:\`Control\<class_Control\>\` **\<**
:ref:\`CanvasItem\<class_CanvasItem\>\` **\<**
:ref:\`Node\<class_Node\>\` **\<** :ref:\`Object\<class_Object\>\`

**Inherited By:**
:ref:\`OpenXRInteractionProfileEditor\<class_OpenXRInteractionProfileEditor\>\`

Base class for editing interaction profiles.

::: {#description .classref-introduction-group .section}
## Description

This is a base class for interaction profile editors used by the OpenXR
action map editor. It can be used to create bespoke editors for specific
interaction profiles.
:::

::: {#properties .classref-reftable-group .section}
## Properties

  -------------------------------------------------------------- ----------------------- ------------------------------------------------------------------------------------------------------
  \|bitfield\|\[:ref:\`SizeFlags\<enum_Control_SizeFlags\>\`\]   size_flags_horizontal   `3`{.docutils .literal} (overrides :ref:\`Control\<class_Control_property_size_flags_horizontal\>\`)
  \|bitfield\|\[:ref:\`SizeFlags\<enum_Control_SizeFlags\>\`\]   size_flags_vertical     `3`{.docutils .literal} (overrides :ref:\`Control\<class_Control_property_size_flags_vertical\>\`)
  -------------------------------------------------------------- ----------------------- ------------------------------------------------------------------------------------------------------
:::

::: {#methods .classref-reftable-group .section}
## Methods

  ---------- ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------
  \|void\|   :ref:\`setup\<class_OpenXRInteractionProfileEditorBase_method_setup\>\`(action_map: :ref:\`OpenXRActionMap\<class_OpenXRActionMap\>\`, interaction_profile: :ref:\`OpenXRInteractionProfile\<class_OpenXRInteractionProfile\>\`)
  ---------- ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------
:::

------------------------------------------------------------------------

::: {#method-descriptions .classref-descriptions-group .section}
## Method Descriptions

\|void\| **setup**(action_map:
:ref:\`OpenXRActionMap\<class_OpenXRActionMap\>\`, interaction_profile:
:ref:\`OpenXRInteractionProfile\<class_OpenXRInteractionProfile\>\`)
:ref:\`🔗\<class_OpenXRInteractionProfileEditorBase_method_setup\>\`

Setup this editor for the provided `action_map`{.docutils .literal} and
`interaction_profile`{.docutils .literal}.
:::
:::::::
::::::::
