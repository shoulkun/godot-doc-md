::::::::: document
  ------------- ------
  github_url:   hide
  ------------- ------

:::::::: {#openxripbinding .section}
[]{#class-openxripbinding}

# OpenXRIPBinding

**Inherits:** :ref:\`Resource\<class_Resource\>\` **\<**
:ref:\`RefCounted\<class_RefCounted\>\` **\<**
:ref:\`Object\<class_Object\>\`

Defines a binding between an :ref:\`OpenXRAction\<class_OpenXRAction\>\`
and an XR input or output.

::: {#description .classref-introduction-group .section}
## Description

This binding resource binds an
:ref:\`OpenXRAction\<class_OpenXRAction\>\` to an input or output. As
most controllers have left hand and right versions that are handled by
the same interaction profile we can specify multiple bindings. For
instance an action \"Fire\" could be bound to both
\"/user/hand/left/input/trigger\" and
\"/user/hand/right/input/trigger\". This would require two binding
entries.
:::

::: {#properties .classref-reftable-group .section}
## Properties

  ------------------------------------------------------- -------------------------------------------------------------------------------- --------------------------
  :ref:\`OpenXRAction\<class_OpenXRAction\>\`             :ref:\`action\<class_OpenXRIPBinding_property_action\>\`                          
  :ref:\`Array\<class_Array\>\`                           :ref:\`binding_modifiers\<class_OpenXRIPBinding_property_binding_modifiers\>\`   `[]`{.docutils .literal}
  :ref:\`String\<class_String\>\`                         :ref:\`binding_path\<class_OpenXRIPBinding_property_binding_path\>\`             `""`{.docutils .literal}
  :ref:\`PackedStringArray\<class_PackedStringArray\>\`   :ref:\`paths\<class_OpenXRIPBinding_property_paths\>\`                            
  ------------------------------------------------------- -------------------------------------------------------------------------------- --------------------------
:::

::: {#methods .classref-reftable-group .section}
## Methods

  --------------------------------------------------------------------------- --------------------------------------------------------------------------------------------------------------------------------
  \|void\|                                                                    :ref:\`add_path\<class_OpenXRIPBinding_method_add_path\>\`(path: :ref:\`String\<class_String\>\`)
  :ref:\`OpenXRActionBindingModifier\<class_OpenXRActionBindingModifier\>\`   :ref:\`get_binding_modifier\<class_OpenXRIPBinding_method_get_binding_modifier\>\`(index: :ref:\`int\<class_int\>\`) \|const\|
  :ref:\`int\<class_int\>\`                                                   :ref:\`get_binding_modifier_count\<class_OpenXRIPBinding_method_get_binding_modifier_count\>\`() \|const\|
  :ref:\`int\<class_int\>\`                                                   :ref:\`get_path_count\<class_OpenXRIPBinding_method_get_path_count\>\`() \|const\|
  :ref:\`bool\<class_bool\>\`                                                 :ref:\`has_path\<class_OpenXRIPBinding_method_has_path\>\`(path: :ref:\`String\<class_String\>\`) \|const\|
  \|void\|                                                                    :ref:\`remove_path\<class_OpenXRIPBinding_method_remove_path\>\`(path: :ref:\`String\<class_String\>\`)
  --------------------------------------------------------------------------- --------------------------------------------------------------------------------------------------------------------------------
:::

------------------------------------------------------------------------

::: {#property-descriptions .classref-descriptions-group .section}
## Property Descriptions

:ref:\`OpenXRAction\<class_OpenXRAction\>\` **action**
:ref:\`🔗\<class_OpenXRIPBinding_property_action\>\`

- \|void\| **set_action**(value:
  :ref:\`OpenXRAction\<class_OpenXRAction\>\`)
- :ref:\`OpenXRAction\<class_OpenXRAction\>\` **get_action**()

:ref:\`OpenXRAction\<class_OpenXRAction\>\` that is bound to
:ref:\`binding_path\<class_OpenXRIPBinding_property_binding_path\>\`.

------------------------------------------------------------------------

:ref:\`Array\<class_Array\>\` **binding_modifiers** = `[]`{.docutils
.literal}
:ref:\`🔗\<class_OpenXRIPBinding_property_binding_modifiers\>\`

- \|void\| **set_binding_modifiers**(value:
  :ref:\`Array\<class_Array\>\`)
- :ref:\`Array\<class_Array\>\` **get_binding_modifiers**()

Binding modifiers for this binding.

------------------------------------------------------------------------

:ref:\`String\<class_String\>\` **binding_path** = `""`{.docutils
.literal} :ref:\`🔗\<class_OpenXRIPBinding_property_binding_path\>\`

- \|void\| **set_binding_path**(value: :ref:\`String\<class_String\>\`)
- :ref:\`String\<class_String\>\` **get_binding_path**()

Binding path that defines the input or output bound to
:ref:\`action\<class_OpenXRIPBinding_property_action\>\`.

**Note:** Binding paths are suggestions, an XR runtime may choose to
bind the action to a different input or output emulating this input or
output.

------------------------------------------------------------------------

:ref:\`PackedStringArray\<class_PackedStringArray\>\` **paths**
:ref:\`🔗\<class_OpenXRIPBinding_property_paths\>\`

- \|void\| **set_paths**(value:
  :ref:\`PackedStringArray\<class_PackedStringArray\>\`)
- :ref:\`PackedStringArray\<class_PackedStringArray\>\` **get_paths**()

**Deprecated:** Use
:ref:\`binding_path\<class_OpenXRIPBinding_property_binding_path\>\`
instead.

Paths that define the inputs or outputs bound on the device.

**Note:** The returned array is *copied* and any changes to it will not
update the original property value. See
:ref:\`PackedStringArray\<class_PackedStringArray\>\` for more details.
:::

------------------------------------------------------------------------

::: {#method-descriptions .classref-descriptions-group .section}
## Method Descriptions

\|void\| **add_path**(path: :ref:\`String\<class_String\>\`)
:ref:\`🔗\<class_OpenXRIPBinding_method_add_path\>\`

**Deprecated:** Binding is for a single path.

Add an input/output path to this binding.

------------------------------------------------------------------------

:ref:\`OpenXRActionBindingModifier\<class_OpenXRActionBindingModifier\>\`
**get_binding_modifier**(index: :ref:\`int\<class_int\>\`) \|const\|
:ref:\`🔗\<class_OpenXRIPBinding_method_get_binding_modifier\>\`

Get the :ref:\`OpenXRBindingModifier\<class_OpenXRBindingModifier\>\` at
this index.

------------------------------------------------------------------------

:ref:\`int\<class_int\>\` **get_binding_modifier_count**() \|const\|
:ref:\`🔗\<class_OpenXRIPBinding_method_get_binding_modifier_count\>\`

Get the number of binding modifiers for this binding.

------------------------------------------------------------------------

:ref:\`int\<class_int\>\` **get_path_count**() \|const\|
:ref:\`🔗\<class_OpenXRIPBinding_method_get_path_count\>\`

**Deprecated:** Binding is for a single path.

Get the number of input/output paths in this binding.

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **has_path**(path:
:ref:\`String\<class_String\>\`) \|const\|
:ref:\`🔗\<class_OpenXRIPBinding_method_has_path\>\`

**Deprecated:** Binding is for a single path.

Returns `true`{.docutils .literal} if this input/output path is part of
this binding.

------------------------------------------------------------------------

\|void\| **remove_path**(path: :ref:\`String\<class_String\>\`)
:ref:\`🔗\<class_OpenXRIPBinding_method_remove_path\>\`

**Deprecated:** Binding is for a single path.

Removes this input/output path from this binding.
:::
::::::::
:::::::::
