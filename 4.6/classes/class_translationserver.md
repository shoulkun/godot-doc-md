:::::::::: document
  ------------- ------
  github_url:   hide
  ------------- ------

::::::::: {#translationserver .section}
[]{#class-translationserver}

# TranslationServer

**Inherits:** :ref:\`Object\<class_Object\>\`

The server responsible for language translations.

::: {#description .classref-introduction-group .section}
## Description

The translation server is the API backend that manages all language
translations.

Translations are stored in
:ref:\`TranslationDomain\<class_TranslationDomain\>\`s, which can be
accessed by name. The most commonly used translation domain is the main
translation domain. It always exists and can be accessed using an empty
:ref:\`StringName\<class_StringName\>\`. The translation server provides
wrapper methods for accessing the main translation domain directly,
without having to fetch the translation domain first. Custom translation
domains are mainly for advanced usages like editor plugins. Names
starting with `godot.`{.docutils .literal} are reserved for engine
internals.
:::

::: {#tutorials .classref-introduction-group .section}
## Tutorials

- :doc:\`Internationalizing games
  \<../tutorials/i18n/internationalizing_games\>\`
- :doc:\`Locales \<../tutorials/i18n/locales\>\`
:::

::: {#properties .classref-reftable-group .section}
## Properties

  ----------------------------- ---------------------------------------------------------------------------------------------------- -----------------------------
  :ref:\`bool\<class_bool\>\`   :ref:\`pseudolocalization_enabled\<class_TranslationServer_property_pseudolocalization_enabled\>\`   `false`{.docutils .literal}
  ----------------------------- ---------------------------------------------------------------------------------------------------- -----------------------------
:::

::: {#methods .classref-reftable-group .section}
## Methods

  ---------------------------------------------------------------------------- -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------
  \|void\|                                                                     :ref:\`add_translation\<class_TranslationServer_method_add_translation\>\`(translation: :ref:\`Translation\<class_Translation\>\`)
  \|void\|                                                                     :ref:\`clear\<class_TranslationServer_method_clear\>\`()
  :ref:\`int\<class_int\>\`                                                    :ref:\`compare_locales\<class_TranslationServer_method_compare_locales\>\`(locale_a: :ref:\`String\<class_String\>\`, locale_b: :ref:\`String\<class_String\>\`) \|const\|
  :ref:\`Array\<class_Array\>\`\[:ref:\`Translation\<class_Translation\>\`\]   :ref:\`find_translations\<class_TranslationServer_method_find_translations\>\`(locale: :ref:\`String\<class_String\>\`, exact: :ref:\`bool\<class_bool\>\`) \|const\|
  :ref:\`String\<class_String\>\`                                              :ref:\`format_number\<class_TranslationServer_method_format_number\>\`(number: :ref:\`String\<class_String\>\`, locale: :ref:\`String\<class_String\>\`) \|const\|
  :ref:\`PackedStringArray\<class_PackedStringArray\>\`                        :ref:\`get_all_countries\<class_TranslationServer_method_get_all_countries\>\`() \|const\|
  :ref:\`PackedStringArray\<class_PackedStringArray\>\`                        :ref:\`get_all_languages\<class_TranslationServer_method_get_all_languages\>\`() \|const\|
  :ref:\`PackedStringArray\<class_PackedStringArray\>\`                        :ref:\`get_all_scripts\<class_TranslationServer_method_get_all_scripts\>\`() \|const\|
  :ref:\`String\<class_String\>\`                                              :ref:\`get_country_name\<class_TranslationServer_method_get_country_name\>\`(country: :ref:\`String\<class_String\>\`) \|const\|
  :ref:\`String\<class_String\>\`                                              :ref:\`get_language_name\<class_TranslationServer_method_get_language_name\>\`(language: :ref:\`String\<class_String\>\`) \|const\|
  :ref:\`PackedStringArray\<class_PackedStringArray\>\`                        :ref:\`get_loaded_locales\<class_TranslationServer_method_get_loaded_locales\>\`() \|const\|
  :ref:\`String\<class_String\>\`                                              :ref:\`get_locale\<class_TranslationServer_method_get_locale\>\`() \|const\|
  :ref:\`String\<class_String\>\`                                              :ref:\`get_locale_name\<class_TranslationServer_method_get_locale_name\>\`(locale: :ref:\`String\<class_String\>\`) \|const\|
  :ref:\`TranslationDomain\<class_TranslationDomain\>\`                        :ref:\`get_or_add_domain\<class_TranslationServer_method_get_or_add_domain\>\`(domain: :ref:\`StringName\<class_StringName\>\`)
  :ref:\`String\<class_String\>\`                                              :ref:\`get_percent_sign\<class_TranslationServer_method_get_percent_sign\>\`(locale: :ref:\`String\<class_String\>\`) \|const\|
  :ref:\`String\<class_String\>\`                                              :ref:\`get_plural_rules\<class_TranslationServer_method_get_plural_rules\>\`(locale: :ref:\`String\<class_String\>\`) \|const\|
  :ref:\`String\<class_String\>\`                                              :ref:\`get_script_name\<class_TranslationServer_method_get_script_name\>\`(script: :ref:\`String\<class_String\>\`) \|const\|
  :ref:\`String\<class_String\>\`                                              :ref:\`get_tool_locale\<class_TranslationServer_method_get_tool_locale\>\`()
  :ref:\`Translation\<class_Translation\>\`                                    :ref:\`get_translation_object\<class_TranslationServer_method_get_translation_object\>\`(locale: :ref:\`String\<class_String\>\`)
  :ref:\`Array\<class_Array\>\`\[:ref:\`Translation\<class_Translation\>\`\]   :ref:\`get_translations\<class_TranslationServer_method_get_translations\>\`() \|const\|
  :ref:\`bool\<class_bool\>\`                                                  :ref:\`has_domain\<class_TranslationServer_method_has_domain\>\`(domain: :ref:\`StringName\<class_StringName\>\`) \|const\|
  :ref:\`bool\<class_bool\>\`                                                  :ref:\`has_translation\<class_TranslationServer_method_has_translation\>\`(translation: :ref:\`Translation\<class_Translation\>\`) \|const\|
  :ref:\`bool\<class_bool\>\`                                                  :ref:\`has_translation_for_locale\<class_TranslationServer_method_has_translation_for_locale\>\`(locale: :ref:\`String\<class_String\>\`, exact: :ref:\`bool\<class_bool\>\`) \|const\|
  :ref:\`String\<class_String\>\`                                              :ref:\`parse_number\<class_TranslationServer_method_parse_number\>\`(number: :ref:\`String\<class_String\>\`, locale: :ref:\`String\<class_String\>\`) \|const\|
  :ref:\`StringName\<class_StringName\>\`                                      :ref:\`pseudolocalize\<class_TranslationServer_method_pseudolocalize\>\`(message: :ref:\`StringName\<class_StringName\>\`) \|const\|
  \|void\|                                                                     :ref:\`reload_pseudolocalization\<class_TranslationServer_method_reload_pseudolocalization\>\`()
  \|void\|                                                                     :ref:\`remove_domain\<class_TranslationServer_method_remove_domain\>\`(domain: :ref:\`StringName\<class_StringName\>\`)
  \|void\|                                                                     :ref:\`remove_translation\<class_TranslationServer_method_remove_translation\>\`(translation: :ref:\`Translation\<class_Translation\>\`)
  \|void\|                                                                     :ref:\`set_locale\<class_TranslationServer_method_set_locale\>\`(locale: :ref:\`String\<class_String\>\`)
  :ref:\`String\<class_String\>\`                                              :ref:\`standardize_locale\<class_TranslationServer_method_standardize_locale\>\`(locale: :ref:\`String\<class_String\>\`, add_defaults: :ref:\`bool\<class_bool\>\` = false) \|const\|
  :ref:\`StringName\<class_StringName\>\`                                      :ref:\`translate\<class_TranslationServer_method_translate\>\`(message: :ref:\`StringName\<class_StringName\>\`, context: :ref:\`StringName\<class_StringName\>\` = &\"\") \|const\|
  :ref:\`StringName\<class_StringName\>\`                                      :ref:\`translate_plural\<class_TranslationServer_method_translate_plural\>\`(message: :ref:\`StringName\<class_StringName\>\`, plural_message: :ref:\`StringName\<class_StringName\>\`, n: :ref:\`int\<class_int\>\`, context: :ref:\`StringName\<class_StringName\>\` = &\"\") \|const\|
  ---------------------------------------------------------------------------- -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------
:::

------------------------------------------------------------------------

::: {#property-descriptions .classref-descriptions-group .section}
## Property Descriptions

:ref:\`bool\<class_bool\>\` **pseudolocalization_enabled** =
`false`{.docutils .literal}
:ref:\`🔗\<class_TranslationServer_property_pseudolocalization_enabled\>\`

- \|void\| **set_pseudolocalization_enabled**(value:
  :ref:\`bool\<class_bool\>\`)
- :ref:\`bool\<class_bool\>\` **is_pseudolocalization_enabled**()

If `true`{.docutils .literal}, enables the use of pseudolocalization on
the main translation domain. See
:ref:\`ProjectSettings.internationalization/pseudolocalization/use_pseudolocalization\<class_ProjectSettings_property_internationalization/pseudolocalization/use_pseudolocalization\>\`
for details.
:::

------------------------------------------------------------------------

::: {#method-descriptions .classref-descriptions-group .section}
## Method Descriptions

\|void\| **add_translation**(translation:
:ref:\`Translation\<class_Translation\>\`)
:ref:\`🔗\<class_TranslationServer_method_add_translation\>\`

Adds a translation to the main translation domain.

------------------------------------------------------------------------

\|void\| **clear**() :ref:\`🔗\<class_TranslationServer_method_clear\>\`

Removes all translations from the main translation domain.

------------------------------------------------------------------------

:ref:\`int\<class_int\>\` **compare_locales**(locale_a:
:ref:\`String\<class_String\>\`, locale_b:
:ref:\`String\<class_String\>\`) \|const\|
:ref:\`🔗\<class_TranslationServer_method_compare_locales\>\`

Compares two locales and returns a similarity score between
`0`{.docutils .literal} (no match) and `10`{.docutils .literal} (full
match).

------------------------------------------------------------------------

:ref:\`Array\<class_Array\>\`\[:ref:\`Translation\<class_Translation\>\`\]
**find_translations**(locale: :ref:\`String\<class_String\>\`, exact:
:ref:\`bool\<class_bool\>\`) \|const\|
:ref:\`🔗\<class_TranslationServer_method_find_translations\>\`

Returns the :ref:\`Translation\<class_Translation\>\` instances in the
main translation domain that match `locale`{.docutils .literal} (see
:ref:\`compare_locales()\<class_TranslationServer_method_compare_locales\>\`).
If `exact`{.docutils .literal} is `true`{.docutils .literal}, only
instances whose locale exactly equals `locale`{.docutils .literal} will
be returned.

------------------------------------------------------------------------

:ref:\`String\<class_String\>\` **format_number**(number:
:ref:\`String\<class_String\>\`, locale:
:ref:\`String\<class_String\>\`) \|const\|
:ref:\`🔗\<class_TranslationServer_method_format_number\>\`

Converts a number from Western Arabic (0..9) to the numeral system used
in the given `locale`{.docutils .literal}.

------------------------------------------------------------------------

:ref:\`PackedStringArray\<class_PackedStringArray\>\`
**get_all_countries**() \|const\|
:ref:\`🔗\<class_TranslationServer_method_get_all_countries\>\`

Returns an array of known country codes.

------------------------------------------------------------------------

:ref:\`PackedStringArray\<class_PackedStringArray\>\`
**get_all_languages**() \|const\|
:ref:\`🔗\<class_TranslationServer_method_get_all_languages\>\`

Returns array of known language codes.

------------------------------------------------------------------------

:ref:\`PackedStringArray\<class_PackedStringArray\>\`
**get_all_scripts**() \|const\|
:ref:\`🔗\<class_TranslationServer_method_get_all_scripts\>\`

Returns an array of known script codes.

------------------------------------------------------------------------

:ref:\`String\<class_String\>\` **get_country_name**(country:
:ref:\`String\<class_String\>\`) \|const\|
:ref:\`🔗\<class_TranslationServer_method_get_country_name\>\`

Returns a readable country name for the `country`{.docutils .literal}
code.

------------------------------------------------------------------------

:ref:\`String\<class_String\>\` **get_language_name**(language:
:ref:\`String\<class_String\>\`) \|const\|
:ref:\`🔗\<class_TranslationServer_method_get_language_name\>\`

Returns a readable language name for the `language`{.docutils .literal}
code.

------------------------------------------------------------------------

:ref:\`PackedStringArray\<class_PackedStringArray\>\`
**get_loaded_locales**() \|const\|
:ref:\`🔗\<class_TranslationServer_method_get_loaded_locales\>\`

Returns an array of all loaded locales of the project.

------------------------------------------------------------------------

:ref:\`String\<class_String\>\` **get_locale**() \|const\|
:ref:\`🔗\<class_TranslationServer_method_get_locale\>\`

Returns the current locale of the project.

See also :ref:\`OS.get_locale()\<class_OS_method_get_locale\>\` and
:ref:\`OS.get_locale_language()\<class_OS_method_get_locale_language\>\`
to query the locale of the user system.

------------------------------------------------------------------------

:ref:\`String\<class_String\>\` **get_locale_name**(locale:
:ref:\`String\<class_String\>\`) \|const\|
:ref:\`🔗\<class_TranslationServer_method_get_locale_name\>\`

Returns a locale\'s language and its variant (e.g. `"en_US"`{.docutils
.literal} would return `"English (United States)"`{.docutils .literal}).

------------------------------------------------------------------------

:ref:\`TranslationDomain\<class_TranslationDomain\>\`
**get_or_add_domain**(domain: :ref:\`StringName\<class_StringName\>\`)
:ref:\`🔗\<class_TranslationServer_method_get_or_add_domain\>\`

Returns the translation domain with the specified name. An empty
translation domain will be created and added if it does not exist.

------------------------------------------------------------------------

:ref:\`String\<class_String\>\` **get_percent_sign**(locale:
:ref:\`String\<class_String\>\`) \|const\|
:ref:\`🔗\<class_TranslationServer_method_get_percent_sign\>\`

Returns the percent sign used in the given `locale`{.docutils .literal}.

------------------------------------------------------------------------

:ref:\`String\<class_String\>\` **get_plural_rules**(locale:
:ref:\`String\<class_String\>\`) \|const\|
:ref:\`🔗\<class_TranslationServer_method_get_plural_rules\>\`

Returns the default plural rules for the `locale`{.docutils .literal}.

------------------------------------------------------------------------

:ref:\`String\<class_String\>\` **get_script_name**(script:
:ref:\`String\<class_String\>\`) \|const\|
:ref:\`🔗\<class_TranslationServer_method_get_script_name\>\`

Returns a readable script name for the `script`{.docutils .literal}
code.

------------------------------------------------------------------------

:ref:\`String\<class_String\>\` **get_tool_locale**()
:ref:\`🔗\<class_TranslationServer_method_get_tool_locale\>\`

Returns the current locale of the editor.

**Note:** When called from an exported project returns the same value as
:ref:\`get_locale()\<class_TranslationServer_method_get_locale\>\`.

------------------------------------------------------------------------

:ref:\`Translation\<class_Translation\>\`
**get_translation_object**(locale: :ref:\`String\<class_String\>\`)
:ref:\`🔗\<class_TranslationServer_method_get_translation_object\>\`

**Deprecated:** Use
:ref:\`find_translations()\<class_TranslationServer_method_find_translations\>\`
instead.

Returns the :ref:\`Translation\<class_Translation\>\` instance that best
matches `locale`{.docutils .literal} in the main translation domain.
Returns `null`{.docutils .literal} if there are no matches.

------------------------------------------------------------------------

:ref:\`Array\<class_Array\>\`\[:ref:\`Translation\<class_Translation\>\`\]
**get_translations**() \|const\|
:ref:\`🔗\<class_TranslationServer_method_get_translations\>\`

Returns all available :ref:\`Translation\<class_Translation\>\`
instances in the main translation domain as added by
:ref:\`add_translation()\<class_TranslationServer_method_add_translation\>\`.

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **has_domain**(domain:
:ref:\`StringName\<class_StringName\>\`) \|const\|
:ref:\`🔗\<class_TranslationServer_method_has_domain\>\`

Returns `true`{.docutils .literal} if a translation domain with the
specified name exists.

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **has_translation**(translation:
:ref:\`Translation\<class_Translation\>\`) \|const\|
:ref:\`🔗\<class_TranslationServer_method_has_translation\>\`

Returns `true`{.docutils .literal} if the main translation domain
contains the given `translation`{.docutils .literal}.

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **has_translation_for_locale**(locale:
:ref:\`String\<class_String\>\`, exact: :ref:\`bool\<class_bool\>\`)
\|const\|
:ref:\`🔗\<class_TranslationServer_method_has_translation_for_locale\>\`

Returns `true`{.docutils .literal} if there are any
:ref:\`Translation\<class_Translation\>\` instances in the main
translation domain that match `locale`{.docutils .literal} (see
:ref:\`compare_locales()\<class_TranslationServer_method_compare_locales\>\`).
If `exact`{.docutils .literal} is `true`{.docutils .literal}, only
instances whose locale exactly equals `locale`{.docutils .literal} are
considered.

------------------------------------------------------------------------

:ref:\`String\<class_String\>\` **parse_number**(number:
:ref:\`String\<class_String\>\`, locale:
:ref:\`String\<class_String\>\`) \|const\|
:ref:\`🔗\<class_TranslationServer_method_parse_number\>\`

Converts `number`{.docutils .literal} from the numeral system used in
the given `locale`{.docutils .literal} to Western Arabic (0..9).

------------------------------------------------------------------------

:ref:\`StringName\<class_StringName\>\` **pseudolocalize**(message:
:ref:\`StringName\<class_StringName\>\`) \|const\|
:ref:\`🔗\<class_TranslationServer_method_pseudolocalize\>\`

Returns the pseudolocalized string based on the `message`{.docutils
.literal} passed in.

**Note:** This method always uses the main translation domain.

------------------------------------------------------------------------

\|void\| **reload_pseudolocalization**()
:ref:\`🔗\<class_TranslationServer_method_reload_pseudolocalization\>\`

Reparses the pseudolocalization options and reloads the translation for
the main translation domain.

------------------------------------------------------------------------

\|void\| **remove_domain**(domain:
:ref:\`StringName\<class_StringName\>\`)
:ref:\`🔗\<class_TranslationServer_method_remove_domain\>\`

Removes the translation domain with the specified name.

**Note:** Trying to remove the main translation domain is an error.

------------------------------------------------------------------------

\|void\| **remove_translation**(translation:
:ref:\`Translation\<class_Translation\>\`)
:ref:\`🔗\<class_TranslationServer_method_remove_translation\>\`

Removes the given translation from the main translation domain.

------------------------------------------------------------------------

\|void\| **set_locale**(locale: :ref:\`String\<class_String\>\`)
:ref:\`🔗\<class_TranslationServer_method_set_locale\>\`

Sets the locale of the project. The `locale`{.docutils .literal} string
will be standardized to match known locales (e.g. [`en-US`{.docutils
.literal}](.pre) would be matched to `en_US`{.docutils .literal}).

If translations have been loaded beforehand for the new locale, they
will be applied.

------------------------------------------------------------------------

:ref:\`String\<class_String\>\` **standardize_locale**(locale:
:ref:\`String\<class_String\>\`, add_defaults:
:ref:\`bool\<class_bool\>\` = false) \|const\|
:ref:\`🔗\<class_TranslationServer_method_standardize_locale\>\`

Returns a `locale`{.docutils .literal} string standardized to match
known locales (e.g. [`en-US`{.docutils .literal}](.pre) would be matched
to `en_US`{.docutils .literal}). If `add_defaults`{.docutils .literal}
is `true`{.docutils .literal}, the locale may have a default script or
country added.

------------------------------------------------------------------------

:ref:\`StringName\<class_StringName\>\` **translate**(message:
:ref:\`StringName\<class_StringName\>\`, context:
:ref:\`StringName\<class_StringName\>\` = &\"\") \|const\|
:ref:\`🔗\<class_TranslationServer_method_translate\>\`

Returns the current locale\'s translation for the given message and
context.

**Note:** This method always uses the main translation domain.

------------------------------------------------------------------------

:ref:\`StringName\<class_StringName\>\` **translate_plural**(message:
:ref:\`StringName\<class_StringName\>\`, plural_message:
:ref:\`StringName\<class_StringName\>\`, n: :ref:\`int\<class_int\>\`,
context: :ref:\`StringName\<class_StringName\>\` = &\"\") \|const\|
:ref:\`🔗\<class_TranslationServer_method_translate_plural\>\`

Returns the current locale\'s translation for the given message, plural
message and context.

The number `n`{.docutils .literal} is the number or quantity of the
plural object. It will be used to guide the translation system to fetch
the correct plural form for the selected language.

**Note:** This method always uses the main translation domain.
:::
:::::::::
::::::::::
