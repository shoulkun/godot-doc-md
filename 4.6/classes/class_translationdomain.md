::::::::: document
  ------------- ------
  github_url:   hide
  ------------- ------

:::::::: {#translationdomain .section}
[]{#class-translationdomain}

# TranslationDomain

**Inherits:** :ref:\`RefCounted\<class_RefCounted\>\` **\<**
:ref:\`Object\<class_Object\>\`

A self-contained collection of :ref:\`Translation\<class_Translation\>\`
resources.

::: {#description .classref-introduction-group .section}
## Description

**TranslationDomain** is a self-contained collection of
:ref:\`Translation\<class_Translation\>\` resources. Translations can be
added to or removed from it.

If you\'re working with the main translation domain, it is more
convenient to use the wrap methods on
:ref:\`TranslationServer\<class_TranslationServer\>\`.
:::

::: {#properties .classref-reftable-group .section}
## Properties

  --------------------------------- ---------------------------------------------------------------------------------------------------------------------------------------- -----------------------------
  :ref:\`bool\<class_bool\>\`       :ref:\`enabled\<class_TranslationDomain_property_enabled\>\`                                                                             `true`{.docutils .literal}
  :ref:\`bool\<class_bool\>\`       :ref:\`pseudolocalization_accents_enabled\<class_TranslationDomain_property_pseudolocalization_accents_enabled\>\`                       `true`{.docutils .literal}
  :ref:\`bool\<class_bool\>\`       :ref:\`pseudolocalization_double_vowels_enabled\<class_TranslationDomain_property_pseudolocalization_double_vowels_enabled\>\`           `false`{.docutils .literal}
  :ref:\`bool\<class_bool\>\`       :ref:\`pseudolocalization_enabled\<class_TranslationDomain_property_pseudolocalization_enabled\>\`                                       `false`{.docutils .literal}
  :ref:\`float\<class_float\>\`     :ref:\`pseudolocalization_expansion_ratio\<class_TranslationDomain_property_pseudolocalization_expansion_ratio\>\`                       `0.0`{.docutils .literal}
  :ref:\`bool\<class_bool\>\`       :ref:\`pseudolocalization_fake_bidi_enabled\<class_TranslationDomain_property_pseudolocalization_fake_bidi_enabled\>\`                   `false`{.docutils .literal}
  :ref:\`bool\<class_bool\>\`       :ref:\`pseudolocalization_override_enabled\<class_TranslationDomain_property_pseudolocalization_override_enabled\>\`                     `false`{.docutils .literal}
  :ref:\`String\<class_String\>\`   :ref:\`pseudolocalization_prefix\<class_TranslationDomain_property_pseudolocalization_prefix\>\`                                         `"["`{.docutils .literal}
  :ref:\`bool\<class_bool\>\`       :ref:\`pseudolocalization_skip_placeholders_enabled\<class_TranslationDomain_property_pseudolocalization_skip_placeholders_enabled\>\`   `true`{.docutils .literal}
  :ref:\`String\<class_String\>\`   :ref:\`pseudolocalization_suffix\<class_TranslationDomain_property_pseudolocalization_suffix\>\`                                         `"]"`{.docutils .literal}
  --------------------------------- ---------------------------------------------------------------------------------------------------------------------------------------- -----------------------------
:::

::: {#methods .classref-reftable-group .section}
## Methods

  ---------------------------------------------------------------------------- -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------
  \|void\|                                                                     :ref:\`add_translation\<class_TranslationDomain_method_add_translation\>\`(translation: :ref:\`Translation\<class_Translation\>\`)
  \|void\|                                                                     :ref:\`clear\<class_TranslationDomain_method_clear\>\`()
  :ref:\`Array\<class_Array\>\`\[:ref:\`Translation\<class_Translation\>\`\]   :ref:\`find_translations\<class_TranslationDomain_method_find_translations\>\`(locale: :ref:\`String\<class_String\>\`, exact: :ref:\`bool\<class_bool\>\`) \|const\|
  :ref:\`String\<class_String\>\`                                              :ref:\`get_locale_override\<class_TranslationDomain_method_get_locale_override\>\`() \|const\|
  :ref:\`Translation\<class_Translation\>\`                                    :ref:\`get_translation_object\<class_TranslationDomain_method_get_translation_object\>\`(locale: :ref:\`String\<class_String\>\`) \|const\|
  :ref:\`Array\<class_Array\>\`\[:ref:\`Translation\<class_Translation\>\`\]   :ref:\`get_translations\<class_TranslationDomain_method_get_translations\>\`() \|const\|
  :ref:\`bool\<class_bool\>\`                                                  :ref:\`has_translation\<class_TranslationDomain_method_has_translation\>\`(translation: :ref:\`Translation\<class_Translation\>\`) \|const\|
  :ref:\`bool\<class_bool\>\`                                                  :ref:\`has_translation_for_locale\<class_TranslationDomain_method_has_translation_for_locale\>\`(locale: :ref:\`String\<class_String\>\`, exact: :ref:\`bool\<class_bool\>\`) \|const\|
  :ref:\`StringName\<class_StringName\>\`                                      :ref:\`pseudolocalize\<class_TranslationDomain_method_pseudolocalize\>\`(message: :ref:\`StringName\<class_StringName\>\`) \|const\|
  \|void\|                                                                     :ref:\`remove_translation\<class_TranslationDomain_method_remove_translation\>\`(translation: :ref:\`Translation\<class_Translation\>\`)
  \|void\|                                                                     :ref:\`set_locale_override\<class_TranslationDomain_method_set_locale_override\>\`(locale: :ref:\`String\<class_String\>\`)
  :ref:\`StringName\<class_StringName\>\`                                      :ref:\`translate\<class_TranslationDomain_method_translate\>\`(message: :ref:\`StringName\<class_StringName\>\`, context: :ref:\`StringName\<class_StringName\>\` = &\"\") \|const\|
  :ref:\`StringName\<class_StringName\>\`                                      :ref:\`translate_plural\<class_TranslationDomain_method_translate_plural\>\`(message: :ref:\`StringName\<class_StringName\>\`, message_plural: :ref:\`StringName\<class_StringName\>\`, n: :ref:\`int\<class_int\>\`, context: :ref:\`StringName\<class_StringName\>\` = &\"\") \|const\|
  ---------------------------------------------------------------------------- -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------
:::

------------------------------------------------------------------------

::: {#property-descriptions .classref-descriptions-group .section}
## Property Descriptions

:ref:\`bool\<class_bool\>\` **enabled** = `true`{.docutils .literal}
:ref:\`🔗\<class_TranslationDomain_property_enabled\>\`

- \|void\| **set_enabled**(value: :ref:\`bool\<class_bool\>\`)
- :ref:\`bool\<class_bool\>\` **is_enabled**()

If `true`{.docutils .literal}, translation is enabled. Otherwise,
:ref:\`translate()\<class_TranslationDomain_method_translate\>\` and
:ref:\`translate_plural()\<class_TranslationDomain_method_translate_plural\>\`
will return the input message unchanged regardless of the current
locale.

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **pseudolocalization_accents_enabled** =
`true`{.docutils .literal}
:ref:\`🔗\<class_TranslationDomain_property_pseudolocalization_accents_enabled\>\`

- \|void\| **set_pseudolocalization_accents_enabled**(value:
  :ref:\`bool\<class_bool\>\`)
- :ref:\`bool\<class_bool\>\`
  **is_pseudolocalization_accents_enabled**()

Replace all characters with their accented variants during
pseudolocalization.

**Note:** Updating this property does not automatically update texts in
the scene tree. Please propagate the
:ref:\`MainLoop.NOTIFICATION_TRANSLATION_CHANGED\<class_MainLoop_constant_NOTIFICATION_TRANSLATION_CHANGED\>\`
notification manually after you have finished modifying
pseudolocalization related options.

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **pseudolocalization_double_vowels_enabled**
= `false`{.docutils .literal}
:ref:\`🔗\<class_TranslationDomain_property_pseudolocalization_double_vowels_enabled\>\`

- \|void\| **set_pseudolocalization_double_vowels_enabled**(value:
  :ref:\`bool\<class_bool\>\`)
- :ref:\`bool\<class_bool\>\`
  **is_pseudolocalization_double_vowels_enabled**()

Double vowels in strings during pseudolocalization to simulate the
lengthening of text due to localization.

**Note:** Updating this property does not automatically update texts in
the scene tree. Please propagate the
:ref:\`MainLoop.NOTIFICATION_TRANSLATION_CHANGED\<class_MainLoop_constant_NOTIFICATION_TRANSLATION_CHANGED\>\`
notification manually after you have finished modifying
pseudolocalization related options.

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **pseudolocalization_enabled** =
`false`{.docutils .literal}
:ref:\`🔗\<class_TranslationDomain_property_pseudolocalization_enabled\>\`

- \|void\| **set_pseudolocalization_enabled**(value:
  :ref:\`bool\<class_bool\>\`)
- :ref:\`bool\<class_bool\>\` **is_pseudolocalization_enabled**()

If `true`{.docutils .literal}, enables pseudolocalization for the
project. This can be used to spot untranslatable strings or layout
issues that may occur once the project is localized to languages that
have longer strings than the source language.

**Note:** Updating this property does not automatically update texts in
the scene tree. Please propagate the
:ref:\`MainLoop.NOTIFICATION_TRANSLATION_CHANGED\<class_MainLoop_constant_NOTIFICATION_TRANSLATION_CHANGED\>\`
notification manually after you have finished modifying
pseudolocalization related options.

------------------------------------------------------------------------

:ref:\`float\<class_float\>\` **pseudolocalization_expansion_ratio** =
`0.0`{.docutils .literal}
:ref:\`🔗\<class_TranslationDomain_property_pseudolocalization_expansion_ratio\>\`

- \|void\| **set_pseudolocalization_expansion_ratio**(value:
  :ref:\`float\<class_float\>\`)
- :ref:\`float\<class_float\>\`
  **get_pseudolocalization_expansion_ratio**()

The expansion ratio to use during pseudolocalization. A value of
`0.3`{.docutils .literal} is sufficient for most practical purposes, and
will increase the length of each string by 30%.

**Note:** Updating this property does not automatically update texts in
the scene tree. Please propagate the
:ref:\`MainLoop.NOTIFICATION_TRANSLATION_CHANGED\<class_MainLoop_constant_NOTIFICATION_TRANSLATION_CHANGED\>\`
notification manually after you have finished modifying
pseudolocalization related options.

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **pseudolocalization_fake_bidi_enabled** =
`false`{.docutils .literal}
:ref:\`🔗\<class_TranslationDomain_property_pseudolocalization_fake_bidi_enabled\>\`

- \|void\| **set_pseudolocalization_fake_bidi_enabled**(value:
  :ref:\`bool\<class_bool\>\`)
- :ref:\`bool\<class_bool\>\`
  **is_pseudolocalization_fake_bidi_enabled**()

If `true`{.docutils .literal}, emulate bidirectional (right-to-left)
text when pseudolocalization is enabled. This can be used to spot issues
with RTL layout and UI mirroring that will crop up if the project is
localized to RTL languages such as Arabic or Hebrew.

**Note:** Updating this property does not automatically update texts in
the scene tree. Please propagate the
:ref:\`MainLoop.NOTIFICATION_TRANSLATION_CHANGED\<class_MainLoop_constant_NOTIFICATION_TRANSLATION_CHANGED\>\`
notification manually after you have finished modifying
pseudolocalization related options.

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **pseudolocalization_override_enabled** =
`false`{.docutils .literal}
:ref:\`🔗\<class_TranslationDomain_property_pseudolocalization_override_enabled\>\`

- \|void\| **set_pseudolocalization_override_enabled**(value:
  :ref:\`bool\<class_bool\>\`)
- :ref:\`bool\<class_bool\>\`
  **is_pseudolocalization_override_enabled**()

Replace all characters in the string with `*`{.docutils .literal}.
Useful for finding non-localizable strings.

**Note:** Updating this property does not automatically update texts in
the scene tree. Please propagate the
:ref:\`MainLoop.NOTIFICATION_TRANSLATION_CHANGED\<class_MainLoop_constant_NOTIFICATION_TRANSLATION_CHANGED\>\`
notification manually after you have finished modifying
pseudolocalization related options.

------------------------------------------------------------------------

:ref:\`String\<class_String\>\` **pseudolocalization_prefix** =
`"["`{.docutils .literal}
:ref:\`🔗\<class_TranslationDomain_property_pseudolocalization_prefix\>\`

- \|void\| **set_pseudolocalization_prefix**(value:
  :ref:\`String\<class_String\>\`)
- :ref:\`String\<class_String\>\` **get_pseudolocalization_prefix**()

Prefix that will be prepended to the pseudolocalized string.

**Note:** Updating this property does not automatically update texts in
the scene tree. Please propagate the
:ref:\`MainLoop.NOTIFICATION_TRANSLATION_CHANGED\<class_MainLoop_constant_NOTIFICATION_TRANSLATION_CHANGED\>\`
notification manually after you have finished modifying
pseudolocalization related options.

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\`
**pseudolocalization_skip_placeholders_enabled** = `true`{.docutils
.literal}
:ref:\`🔗\<class_TranslationDomain_property_pseudolocalization_skip_placeholders_enabled\>\`

- \|void\| **set_pseudolocalization_skip_placeholders_enabled**(value:
  :ref:\`bool\<class_bool\>\`)
- :ref:\`bool\<class_bool\>\`
  **is_pseudolocalization_skip_placeholders_enabled**()

Skip placeholders for string formatting like `%s`{.docutils .literal} or
`%f`{.docutils .literal} during pseudolocalization. Useful to identify
strings which need additional control characters to display correctly.

**Note:** Updating this property does not automatically update texts in
the scene tree. Please propagate the
:ref:\`MainLoop.NOTIFICATION_TRANSLATION_CHANGED\<class_MainLoop_constant_NOTIFICATION_TRANSLATION_CHANGED\>\`
notification manually after you have finished modifying
pseudolocalization related options.

------------------------------------------------------------------------

:ref:\`String\<class_String\>\` **pseudolocalization_suffix** =
`"]"`{.docutils .literal}
:ref:\`🔗\<class_TranslationDomain_property_pseudolocalization_suffix\>\`

- \|void\| **set_pseudolocalization_suffix**(value:
  :ref:\`String\<class_String\>\`)
- :ref:\`String\<class_String\>\` **get_pseudolocalization_suffix**()

Suffix that will be appended to the pseudolocalized string.

**Note:** Updating this property does not automatically update texts in
the scene tree. Please propagate the
:ref:\`MainLoop.NOTIFICATION_TRANSLATION_CHANGED\<class_MainLoop_constant_NOTIFICATION_TRANSLATION_CHANGED\>\`
notification manually after you have finished modifying
pseudolocalization related options.
:::

------------------------------------------------------------------------

::: {#method-descriptions .classref-descriptions-group .section}
## Method Descriptions

\|void\| **add_translation**(translation:
:ref:\`Translation\<class_Translation\>\`)
:ref:\`🔗\<class_TranslationDomain_method_add_translation\>\`

Adds a translation.

------------------------------------------------------------------------

\|void\| **clear**() :ref:\`🔗\<class_TranslationDomain_method_clear\>\`

Removes all translations.

------------------------------------------------------------------------

:ref:\`Array\<class_Array\>\`\[:ref:\`Translation\<class_Translation\>\`\]
**find_translations**(locale: :ref:\`String\<class_String\>\`, exact:
:ref:\`bool\<class_bool\>\`) \|const\|
:ref:\`🔗\<class_TranslationDomain_method_find_translations\>\`

Returns the :ref:\`Translation\<class_Translation\>\` instances that
match `locale`{.docutils .literal} (see
:ref:\`TranslationServer.compare_locales()\<class_TranslationServer_method_compare_locales\>\`).
If `exact`{.docutils .literal} is `true`{.docutils .literal}, only
instances whose locale exactly equals `locale`{.docutils .literal} will
be returned.

------------------------------------------------------------------------

:ref:\`String\<class_String\>\` **get_locale_override**() \|const\|
:ref:\`🔗\<class_TranslationDomain_method_get_locale_override\>\`

Returns the locale override of the domain. Returns an empty string if
locale override is disabled.

------------------------------------------------------------------------

:ref:\`Translation\<class_Translation\>\`
**get_translation_object**(locale: :ref:\`String\<class_String\>\`)
\|const\|
:ref:\`🔗\<class_TranslationDomain_method_get_translation_object\>\`

**Deprecated:** Use
:ref:\`find_translations()\<class_TranslationDomain_method_find_translations\>\`
instead.

Returns the :ref:\`Translation\<class_Translation\>\` instance that best
matches `locale`{.docutils .literal}. Returns `null`{.docutils .literal}
if there are no matches.

------------------------------------------------------------------------

:ref:\`Array\<class_Array\>\`\[:ref:\`Translation\<class_Translation\>\`\]
**get_translations**() \|const\|
:ref:\`🔗\<class_TranslationDomain_method_get_translations\>\`

Returns all available :ref:\`Translation\<class_Translation\>\`
instances as added by
:ref:\`add_translation()\<class_TranslationDomain_method_add_translation\>\`.

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **has_translation**(translation:
:ref:\`Translation\<class_Translation\>\`) \|const\|
:ref:\`🔗\<class_TranslationDomain_method_has_translation\>\`

Returns `true`{.docutils .literal} if this translation domain contains
the given `translation`{.docutils .literal}.

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **has_translation_for_locale**(locale:
:ref:\`String\<class_String\>\`, exact: :ref:\`bool\<class_bool\>\`)
\|const\|
:ref:\`🔗\<class_TranslationDomain_method_has_translation_for_locale\>\`

Returns `true`{.docutils .literal} if there are any
:ref:\`Translation\<class_Translation\>\` instances that match
`locale`{.docutils .literal} (see
:ref:\`TranslationServer.compare_locales()\<class_TranslationServer_method_compare_locales\>\`).
If `exact`{.docutils .literal} is `true`{.docutils .literal}, only
instances whose locale exactly equals `locale`{.docutils .literal} are
considered.

------------------------------------------------------------------------

:ref:\`StringName\<class_StringName\>\` **pseudolocalize**(message:
:ref:\`StringName\<class_StringName\>\`) \|const\|
:ref:\`🔗\<class_TranslationDomain_method_pseudolocalize\>\`

Returns the pseudolocalized string based on the `message`{.docutils
.literal} passed in.

------------------------------------------------------------------------

\|void\| **remove_translation**(translation:
:ref:\`Translation\<class_Translation\>\`)
:ref:\`🔗\<class_TranslationDomain_method_remove_translation\>\`

Removes the given translation.

------------------------------------------------------------------------

\|void\| **set_locale_override**(locale:
:ref:\`String\<class_String\>\`)
:ref:\`🔗\<class_TranslationDomain_method_set_locale_override\>\`

Sets the locale override of the domain.

If `locale`{.docutils .literal} is an empty string, locale override is
disabled. Otherwise, `locale`{.docutils .literal} will be standardized
to match known locales (e.g. [`en-US`{.docutils .literal}](.pre) would
be matched to `en_US`{.docutils .literal}).

**Note:** Calling this method does not automatically update texts in the
scene tree. Please propagate the
:ref:\`MainLoop.NOTIFICATION_TRANSLATION_CHANGED\<class_MainLoop_constant_NOTIFICATION_TRANSLATION_CHANGED\>\`
signal manually.

------------------------------------------------------------------------

:ref:\`StringName\<class_StringName\>\` **translate**(message:
:ref:\`StringName\<class_StringName\>\`, context:
:ref:\`StringName\<class_StringName\>\` = &\"\") \|const\|
:ref:\`🔗\<class_TranslationDomain_method_translate\>\`

Returns the current locale\'s translation for the given message and
context.

------------------------------------------------------------------------

:ref:\`StringName\<class_StringName\>\` **translate_plural**(message:
:ref:\`StringName\<class_StringName\>\`, message_plural:
:ref:\`StringName\<class_StringName\>\`, n: :ref:\`int\<class_int\>\`,
context: :ref:\`StringName\<class_StringName\>\` = &\"\") \|const\|
:ref:\`🔗\<class_TranslationDomain_method_translate_plural\>\`

Returns the current locale\'s translation for the given message, plural
message and context.

The number `n`{.docutils .literal} is the number or quantity of the
plural object. It will be used to guide the translation system to fetch
the correct plural form for the selected language.
:::
::::::::
:::::::::
