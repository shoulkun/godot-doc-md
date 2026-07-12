::::::::: document
  ------------- ------
  github_url:   hide
  ------------- ------

:::::::: {#openxrinteractionprofile .section}
[]{#class-openxrinteractionprofile}

# OpenXRInteractionProfile

**Inherits:** :ref:\`Resource\<class_Resource\>\` **\<**
:ref:\`RefCounted\<class_RefCounted\>\` **\<**
:ref:\`Object\<class_Object\>\`

Suggested bindings object for OpenXR.

::: {#description .classref-introduction-group .section}
## Description

This object stores suggested bindings for an interaction profile.
Interaction profiles define the metadata for a tracked XR device such as
an XR controller.

For more information see the [interaction profiles info in the OpenXR
specification](https://www.khronos.org/registry/OpenXR/specs/1.0/html/xrspec.html#semantic-path-interaction-profiles){.reference
.external}.
:::

::: {#properties .classref-reftable-group .section}
## Properties

  --------------------------------- ------------------------------------------------------------------------------------------------------- --------------------------
  :ref:\`Array\<class_Array\>\`     :ref:\`binding_modifiers\<class_OpenXRInteractionProfile_property_binding_modifiers\>\`                 `[]`{.docutils .literal}
  :ref:\`Array\<class_Array\>\`     :ref:\`bindings\<class_OpenXRInteractionProfile_property_bindings\>\`                                   `[]`{.docutils .literal}
  :ref:\`String\<class_String\>\`   :ref:\`interaction_profile_path\<class_OpenXRInteractionProfile_property_interaction_profile_path\>\`   `""`{.docutils .literal}
  --------------------------------- ------------------------------------------------------------------------------------------------------- --------------------------
:::

::: {#methods .classref-reftable-group .section}
## Methods

  ------------------------------------------------------------------- -----------------------------------------------------------------------------------------------------------------------------------------
  :ref:\`OpenXRIPBinding\<class_OpenXRIPBinding\>\`                   :ref:\`get_binding\<class_OpenXRInteractionProfile_method_get_binding\>\`(index: :ref:\`int\<class_int\>\`) \|const\|
  :ref:\`int\<class_int\>\`                                           :ref:\`get_binding_count\<class_OpenXRInteractionProfile_method_get_binding_count\>\`() \|const\|
  :ref:\`OpenXRIPBindingModifier\<class_OpenXRIPBindingModifier\>\`   :ref:\`get_binding_modifier\<class_OpenXRInteractionProfile_method_get_binding_modifier\>\`(index: :ref:\`int\<class_int\>\`) \|const\|
  :ref:\`int\<class_int\>\`                                           :ref:\`get_binding_modifier_count\<class_OpenXRInteractionProfile_method_get_binding_modifier_count\>\`() \|const\|
  ------------------------------------------------------------------- -----------------------------------------------------------------------------------------------------------------------------------------
:::

------------------------------------------------------------------------

::: {#property-descriptions .classref-descriptions-group .section}
## Property Descriptions

:ref:\`Array\<class_Array\>\` **binding_modifiers** = `[]`{.docutils
.literal}
:ref:\`🔗\<class_OpenXRInteractionProfile_property_binding_modifiers\>\`

- \|void\| **set_binding_modifiers**(value:
  :ref:\`Array\<class_Array\>\`)
- :ref:\`Array\<class_Array\>\` **get_binding_modifiers**()

Binding modifiers for this interaction profile.

------------------------------------------------------------------------

:ref:\`Array\<class_Array\>\` **bindings** = `[]`{.docutils .literal}
:ref:\`🔗\<class_OpenXRInteractionProfile_property_bindings\>\`

- \|void\| **set_bindings**(value: :ref:\`Array\<class_Array\>\`)
- :ref:\`Array\<class_Array\>\` **get_bindings**()

Action bindings for this interaction profile.

------------------------------------------------------------------------

:ref:\`String\<class_String\>\` **interaction_profile_path** =
`""`{.docutils .literal}
:ref:\`🔗\<class_OpenXRInteractionProfile_property_interaction_profile_path\>\`

- \|void\| **set_interaction_profile_path**(value:
  :ref:\`String\<class_String\>\`)
- :ref:\`String\<class_String\>\` **get_interaction_profile_path**()

The interaction profile path identifying the XR device.
:::

------------------------------------------------------------------------

::: {#method-descriptions .classref-descriptions-group .section}
## Method Descriptions

:ref:\`OpenXRIPBinding\<class_OpenXRIPBinding\>\` **get_binding**(index:
:ref:\`int\<class_int\>\`) \|const\|
:ref:\`🔗\<class_OpenXRInteractionProfile_method_get_binding\>\`

Retrieve the binding at this index.

------------------------------------------------------------------------

:ref:\`int\<class_int\>\` **get_binding_count**() \|const\|
:ref:\`🔗\<class_OpenXRInteractionProfile_method_get_binding_count\>\`

Get the number of bindings in this interaction profile.

------------------------------------------------------------------------

:ref:\`OpenXRIPBindingModifier\<class_OpenXRIPBindingModifier\>\`
**get_binding_modifier**(index: :ref:\`int\<class_int\>\`) \|const\|
:ref:\`🔗\<class_OpenXRInteractionProfile_method_get_binding_modifier\>\`

Get the :ref:\`OpenXRBindingModifier\<class_OpenXRBindingModifier\>\` at
this index.

------------------------------------------------------------------------

:ref:\`int\<class_int\>\` **get_binding_modifier_count**() \|const\|
:ref:\`🔗\<class_OpenXRInteractionProfile_method_get_binding_modifier_count\>\`

Get the number of binding modifiers in this interaction profile.
:::
::::::::
:::::::::
