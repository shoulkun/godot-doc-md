::::::: document
  ------------- ------
  github_url:   hide
  ------------- ------

:::::: {#openxrbindingmodifier .section}
[]{#class-openxrbindingmodifier}

# OpenXRBindingModifier

**Inherits:** :ref:\`Resource\<class_Resource\>\` **\<**
:ref:\`RefCounted\<class_RefCounted\>\` **\<**
:ref:\`Object\<class_Object\>\`

**Inherited By:**
:ref:\`OpenXRActionBindingModifier\<class_OpenXRActionBindingModifier\>\`,
:ref:\`OpenXRIPBindingModifier\<class_OpenXRIPBindingModifier\>\`

Binding modifier base class.

::: {#description .classref-introduction-group .section}
## Description

Binding modifier base class. Subclasses implement various modifiers that
alter how an OpenXR runtime processes inputs.
:::

::: {#methods .classref-reftable-group .section}
## Methods

  --------------------------------------------------- ----------------------------------------------------------------------------------------------------------------------------------
  :ref:\`String\<class_String\>\`                     :ref:\`_get_description\<class_OpenXRBindingModifier_private_method__get_description\>\`() \|virtual\| \|required\| \|const\|
  :ref:\`PackedByteArray\<class_PackedByteArray\>\`   :ref:\`_get_ip_modification\<class_OpenXRBindingModifier_private_method__get_ip_modification\>\`() \|virtual\| \|required\|
  --------------------------------------------------- ----------------------------------------------------------------------------------------------------------------------------------
:::

------------------------------------------------------------------------

::: {#method-descriptions .classref-descriptions-group .section}
## Method Descriptions

:ref:\`String\<class_String\>\` **_get_description**() \|virtual\|
\|required\| \|const\|
:ref:\`🔗\<class_OpenXRBindingModifier_private_method__get_description\>\`

Return the description of this class that is used for the title bar of
the binding modifier editor.

------------------------------------------------------------------------

:ref:\`PackedByteArray\<class_PackedByteArray\>\`
**_get_ip_modification**() \|virtual\| \|required\|
:ref:\`🔗\<class_OpenXRBindingModifier_private_method__get_ip_modification\>\`

Returns the data that is sent to OpenXR when submitting the suggested
interacting bindings this modifier is a part of.

**Note:** This must be data compatible with an
`XrBindingModificationBaseHeaderKHR`{.docutils .literal} structure.
:::
::::::
:::::::
