::::::: document
  ------------- ------
  github_url:   hide
  ------------- ------

:::::: {#optimizedtranslation .section}
[]{#class-optimizedtranslation}

# OptimizedTranslation

**Inherits:** :ref:\`Translation\<class_Translation\>\` **\<**
:ref:\`Resource\<class_Resource\>\` **\<**
:ref:\`RefCounted\<class_RefCounted\>\` **\<**
:ref:\`Object\<class_Object\>\`

An optimized translation.

::: {#description .classref-introduction-group .section}
## Description

An optimized translation. Uses real-time compressed translations, which
results in very small dictionaries.

This class does not store the untranslated strings for optimization
purposes. Therefore,
:ref:\`Translation.get_message_list()\<class_Translation_method_get_message_list\>\`
always returns an empty array, and
:ref:\`Translation.get_message_count()\<class_Translation_method_get_message_count\>\`
always returns `0`{.docutils .literal}.
:::

::: {#methods .classref-reftable-group .section}
## Methods

  ---------- ------------------------------------------------------------------------------------------------------------------
  \|void\|   :ref:\`generate\<class_OptimizedTranslation_method_generate\>\`(from: :ref:\`Translation\<class_Translation\>\`)
  ---------- ------------------------------------------------------------------------------------------------------------------
:::

------------------------------------------------------------------------

::: {#method-descriptions .classref-descriptions-group .section}
## Method Descriptions

\|void\| **generate**(from: :ref:\`Translation\<class_Translation\>\`)
:ref:\`🔗\<class_OptimizedTranslation_method_generate\>\`

Generates and sets an optimized translation from the given
:ref:\`Translation\<class_Translation\>\` resource.

**Note:** Messages in `from`{.docutils .literal} should not use context
or plural forms.

**Note:** This method is intended to be used in the editor. It does
nothing when called from an exported project.
:::
::::::
:::::::
