:::::::: document
  ------------- ------
  github_url:   hide
  ------------- ------

::::::: {#richtexteffect .section}
[]{#class-richtexteffect}

# RichTextEffect

**Inherits:** :ref:\`Resource\<class_Resource\>\` **\<**
:ref:\`RefCounted\<class_RefCounted\>\` **\<**
:ref:\`Object\<class_Object\>\`

A custom effect for a :ref:\`RichTextLabel\<class_RichTextLabel\>\`.

::: {#description .classref-introduction-group .section}
## Description

A custom effect for a :ref:\`RichTextLabel\<class_RichTextLabel\>\`,
which can be loaded in the :ref:\`RichTextLabel\<class_RichTextLabel\>\`
inspector or using
:ref:\`RichTextLabel.install_effect()\<class_RichTextLabel_method_install_effect\>\`.

**Note:** For a **RichTextEffect** to be usable, a BBCode tag must be
defined as a member variable called `bbcode`{.docutils .literal} in the
script.

**Note:** As soon as a :ref:\`RichTextLabel\<class_RichTextLabel\>\`
contains at least one **RichTextEffect**, it will continuously process
the effect unless the project is paused. This may impact battery life
negatively.
:::

::: {#tutorials .classref-introduction-group .section}
## Tutorials

- :doc:\`BBCode in RichTextLabel
  \<../tutorials/ui/bbcode_in_richtextlabel\>\`
- [RichTextEffect test project
  (third-party)](https://github.com/Eoin-ONeill-Yokai/Godot-Rich-Text-Effect-Test-Project){.reference
  .external}
:::

::: {#methods .classref-reftable-group .section}
## Methods

  ----------------------------- ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------
  :ref:\`bool\<class_bool\>\`   :ref:\`_process_custom_fx\<class_RichTextEffect_private_method__process_custom_fx\>\`(char_fx: :ref:\`CharFXTransform\<class_CharFXTransform\>\`) \|virtual\| \|const\|
  ----------------------------- ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------
:::

------------------------------------------------------------------------

::: {#method-descriptions .classref-descriptions-group .section}
## Method Descriptions

:ref:\`bool\<class_bool\>\` **_process_custom_fx**(char_fx:
:ref:\`CharFXTransform\<class_CharFXTransform\>\`) \|virtual\| \|const\|
:ref:\`🔗\<class_RichTextEffect_private_method__process_custom_fx\>\`

Override this method to modify properties in `char_fx`{.docutils
.literal}. The method must return `true`{.docutils .literal} if the
character could be transformed successfully. If the method returns
`false`{.docutils .literal}, it will skip transformation to avoid
displaying broken text.
:::
:::::::
::::::::
