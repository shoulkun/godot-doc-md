:::::::::::: document
  ------------- ------
  github_url:   hide
  ------------- ------

::::::::::: {#optionbutton .section}
[]{#class-optionbutton}

# OptionButton

**Inherits:** :ref:\`Button\<class_Button\>\` **\<**
:ref:\`BaseButton\<class_BaseButton\>\` **\<**
:ref:\`Control\<class_Control\>\` **\<**
:ref:\`CanvasItem\<class_CanvasItem\>\` **\<**
:ref:\`Node\<class_Node\>\` **\<** :ref:\`Object\<class_Object\>\`

A button that brings up a dropdown with selectable options when pressed.

::: {#description .classref-introduction-group .section}
## Description

**OptionButton** is a type of button that brings up a dropdown with
selectable items when pressed. The item selected becomes the \"current\"
item and is displayed as the button text.

See also :ref:\`BaseButton\<class_BaseButton\>\` which contains common
properties and methods associated with this node.

**Note:** The IDs used for items are limited to signed 32-bit integers,
not the full 64 bits of :ref:\`int\<class_int\>\`. These have a range of
[`-2^31`{.docutils .literal}](.pre) to `2^31 - 1`{.docutils .literal},
that is, [`-2147483648`{.docutils .literal}](.pre) to
`2147483647`{.docutils .literal}.

**Note:** The :ref:\`Button.text\<class_Button_property_text\>\` and
:ref:\`Button.icon\<class_Button_property_icon\>\` properties are set
automatically based on the selected item. They shouldn\'t be changed
manually.
:::

::: {#properties .classref-reftable-group .section}
## Properties

  ------------------------------------------------------------------------ --------------------------------------------------------------------------------- -----------------------------------------------------------------------------------------------------
  :ref:\`ActionMode\<enum_BaseButton_ActionMode\>\`                        action_mode                                                                       `0`{.docutils .literal} (overrides :ref:\`BaseButton\<class_BaseButton_property_action_mode\>\`)
  :ref:\`HorizontalAlignment\<enum_@GlobalScope_HorizontalAlignment\>\`   alignment                                                                         `0`{.docutils .literal} (overrides :ref:\`Button\<class_Button_property_alignment\>\`)
  :ref:\`bool\<class_bool\>\`                                              :ref:\`allow_reselect\<class_OptionButton_property_allow_reselect\>\`             `false`{.docutils .literal}
  :ref:\`bool\<class_bool\>\`                                              :ref:\`fit_to_longest_item\<class_OptionButton_property_fit_to_longest_item\>\`   `true`{.docutils .literal}
  :ref:\`int\<class_int\>\`                                                :ref:\`item_count\<class_OptionButton_property_item_count\>\`                     `0`{.docutils .literal}
  :ref:\`int\<class_int\>\`                                                :ref:\`selected\<class_OptionButton_property_selected\>\`                         [`-1`{.docutils .literal}](.pre)
  :ref:\`bool\<class_bool\>\`                                              toggle_mode                                                                       `true`{.docutils .literal} (overrides :ref:\`BaseButton\<class_BaseButton_property_toggle_mode\>\`)
  ------------------------------------------------------------------------ --------------------------------------------------------------------------------- -----------------------------------------------------------------------------------------------------
:::

::: {#methods .classref-reftable-group .section}
## Methods

  ----------------------------------------------------------- --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------
  \|void\|                                                    :ref:\`add_icon_item\<class_OptionButton_method_add_icon_item\>\`(texture: :ref:\`Texture2D\<class_Texture2D\>\`, label: :ref:\`String\<class_String\>\`, id: :ref:\`int\<class_int\>\` = -1)
  \|void\|                                                    :ref:\`add_item\<class_OptionButton_method_add_item\>\`(label: :ref:\`String\<class_String\>\`, id: :ref:\`int\<class_int\>\` = -1)
  \|void\|                                                    :ref:\`add_separator\<class_OptionButton_method_add_separator\>\`(text: :ref:\`String\<class_String\>\` = \"\")
  \|void\|                                                    :ref:\`clear\<class_OptionButton_method_clear\>\`()
  :ref:\`AutoTranslateMode\<enum_Node_AutoTranslateMode\>\`   :ref:\`get_item_auto_translate_mode\<class_OptionButton_method_get_item_auto_translate_mode\>\`(idx: :ref:\`int\<class_int\>\`) \|const\|
  :ref:\`Texture2D\<class_Texture2D\>\`                       :ref:\`get_item_icon\<class_OptionButton_method_get_item_icon\>\`(idx: :ref:\`int\<class_int\>\`) \|const\|
  :ref:\`int\<class_int\>\`                                   :ref:\`get_item_id\<class_OptionButton_method_get_item_id\>\`(idx: :ref:\`int\<class_int\>\`) \|const\|
  :ref:\`int\<class_int\>\`                                   :ref:\`get_item_index\<class_OptionButton_method_get_item_index\>\`(id: :ref:\`int\<class_int\>\`) \|const\|
  :ref:\`Variant\<class_Variant\>\`                           :ref:\`get_item_metadata\<class_OptionButton_method_get_item_metadata\>\`(idx: :ref:\`int\<class_int\>\`) \|const\|
  :ref:\`String\<class_String\>\`                             :ref:\`get_item_text\<class_OptionButton_method_get_item_text\>\`(idx: :ref:\`int\<class_int\>\`) \|const\|
  :ref:\`String\<class_String\>\`                             :ref:\`get_item_tooltip\<class_OptionButton_method_get_item_tooltip\>\`(idx: :ref:\`int\<class_int\>\`) \|const\|
  :ref:\`PopupMenu\<class_PopupMenu\>\`                       :ref:\`get_popup\<class_OptionButton_method_get_popup\>\`() \|const\|
  :ref:\`int\<class_int\>\`                                   :ref:\`get_selectable_item\<class_OptionButton_method_get_selectable_item\>\`(from_last: :ref:\`bool\<class_bool\>\` = false) \|const\|
  :ref:\`int\<class_int\>\`                                   :ref:\`get_selected_id\<class_OptionButton_method_get_selected_id\>\`() \|const\|
  :ref:\`Variant\<class_Variant\>\`                           :ref:\`get_selected_metadata\<class_OptionButton_method_get_selected_metadata\>\`() \|const\|
  :ref:\`bool\<class_bool\>\`                                 :ref:\`has_selectable_items\<class_OptionButton_method_has_selectable_items\>\`() \|const\|
  :ref:\`bool\<class_bool\>\`                                 :ref:\`is_item_disabled\<class_OptionButton_method_is_item_disabled\>\`(idx: :ref:\`int\<class_int\>\`) \|const\|
  :ref:\`bool\<class_bool\>\`                                 :ref:\`is_item_separator\<class_OptionButton_method_is_item_separator\>\`(idx: :ref:\`int\<class_int\>\`) \|const\|
  \|void\|                                                    :ref:\`remove_item\<class_OptionButton_method_remove_item\>\`(idx: :ref:\`int\<class_int\>\`)
  \|void\|                                                    :ref:\`select\<class_OptionButton_method_select\>\`(idx: :ref:\`int\<class_int\>\`)
  \|void\|                                                    :ref:\`set_disable_shortcuts\<class_OptionButton_method_set_disable_shortcuts\>\`(disabled: :ref:\`bool\<class_bool\>\`)
  \|void\|                                                    :ref:\`set_item_auto_translate_mode\<class_OptionButton_method_set_item_auto_translate_mode\>\`(idx: :ref:\`int\<class_int\>\`, mode: :ref:\`AutoTranslateMode\<enum_Node_AutoTranslateMode\>\`)
  \|void\|                                                    :ref:\`set_item_disabled\<class_OptionButton_method_set_item_disabled\>\`(idx: :ref:\`int\<class_int\>\`, disabled: :ref:\`bool\<class_bool\>\`)
  \|void\|                                                    :ref:\`set_item_icon\<class_OptionButton_method_set_item_icon\>\`(idx: :ref:\`int\<class_int\>\`, texture: :ref:\`Texture2D\<class_Texture2D\>\`)
  \|void\|                                                    :ref:\`set_item_id\<class_OptionButton_method_set_item_id\>\`(idx: :ref:\`int\<class_int\>\`, id: :ref:\`int\<class_int\>\`)
  \|void\|                                                    :ref:\`set_item_metadata\<class_OptionButton_method_set_item_metadata\>\`(idx: :ref:\`int\<class_int\>\`, metadata: :ref:\`Variant\<class_Variant\>\`)
  \|void\|                                                    :ref:\`set_item_text\<class_OptionButton_method_set_item_text\>\`(idx: :ref:\`int\<class_int\>\`, text: :ref:\`String\<class_String\>\`)
  \|void\|                                                    :ref:\`set_item_tooltip\<class_OptionButton_method_set_item_tooltip\>\`(idx: :ref:\`int\<class_int\>\`, tooltip: :ref:\`String\<class_String\>\`)
  \|void\|                                                    :ref:\`show_popup\<class_OptionButton_method_show_popup\>\`()
  ----------------------------------------------------------- --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------
:::

::: {#theme-properties .classref-reftable-group .section}
## Theme Properties

  --------------------------------------- ----------------------------------------------------------------------------- -------------------------
  :ref:\`int\<class_int\>\`               :ref:\`arrow_margin\<class_OptionButton_theme_constant_arrow_margin\>\`       `4`{.docutils .literal}
  :ref:\`int\<class_int\>\`               :ref:\`modulate_arrow\<class_OptionButton_theme_constant_modulate_arrow\>\`   `0`{.docutils .literal}
  :ref:\`Texture2D\<class_Texture2D\>\`   :ref:\`arrow\<class_OptionButton_theme_icon_arrow\>\`                          
  --------------------------------------- ----------------------------------------------------------------------------- -------------------------
:::

------------------------------------------------------------------------

::: {#signals .classref-descriptions-group .section}
## Signals

**item_focused**(index: :ref:\`int\<class_int\>\`)
:ref:\`🔗\<class_OptionButton_signal_item_focused\>\`

Emitted when the user navigates to an item using the
:ref:\`ProjectSettings.input/ui_up\<class_ProjectSettings_property_input/ui_up\>\`
or
:ref:\`ProjectSettings.input/ui_down\<class_ProjectSettings_property_input/ui_down\>\`
input actions. The index of the item selected is passed as argument.

------------------------------------------------------------------------

**item_selected**(index: :ref:\`int\<class_int\>\`)
:ref:\`🔗\<class_OptionButton_signal_item_selected\>\`

Emitted when the current item has been changed by the user. The index of
the item selected is passed as argument.

:ref:\`allow_reselect\<class_OptionButton_property_allow_reselect\>\`
must be enabled to reselect an item.
:::

------------------------------------------------------------------------

::: {#property-descriptions .classref-descriptions-group .section}
## Property Descriptions

:ref:\`bool\<class_bool\>\` **allow_reselect** = `false`{.docutils
.literal} :ref:\`🔗\<class_OptionButton_property_allow_reselect\>\`

- \|void\| **set_allow_reselect**(value: :ref:\`bool\<class_bool\>\`)
- :ref:\`bool\<class_bool\>\` **get_allow_reselect**()

If `true`{.docutils .literal}, the currently selected item can be
selected again.

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **fit_to_longest_item** = `true`{.docutils
.literal} :ref:\`🔗\<class_OptionButton_property_fit_to_longest_item\>\`

- \|void\| **set_fit_to_longest_item**(value:
  :ref:\`bool\<class_bool\>\`)
- :ref:\`bool\<class_bool\>\` **is_fit_to_longest_item**()

If `true`{.docutils .literal}, minimum size will be determined by the
longest item\'s text, instead of the currently selected one\'s.

**Note:** For performance reasons, the minimum size doesn\'t update
immediately when adding, removing or modifying items.

------------------------------------------------------------------------

:ref:\`int\<class_int\>\` **item_count** = `0`{.docutils .literal}
:ref:\`🔗\<class_OptionButton_property_item_count\>\`

- \|void\| **set_item_count**(value: :ref:\`int\<class_int\>\`)
- :ref:\`int\<class_int\>\` **get_item_count**()

The number of items to select from.

------------------------------------------------------------------------

:ref:\`int\<class_int\>\` **selected** = [`-1`{.docutils
.literal}](.pre) :ref:\`🔗\<class_OptionButton_property_selected\>\`

- :ref:\`int\<class_int\>\` **get_selected**()

The index of the currently selected item, or [`-1`{.docutils
.literal}](.pre) if no item is selected.
:::

------------------------------------------------------------------------

::: {#method-descriptions .classref-descriptions-group .section}
## Method Descriptions

\|void\| **add_icon_item**(texture:
:ref:\`Texture2D\<class_Texture2D\>\`, label:
:ref:\`String\<class_String\>\`, id: :ref:\`int\<class_int\>\` = -1)
:ref:\`🔗\<class_OptionButton_method_add_icon_item\>\`

Adds an item, with a `texture`{.docutils .literal} icon, text
`label`{.docutils .literal} and (optionally) `id`{.docutils .literal}.
If no `id`{.docutils .literal} is passed, the item index will be used as
the item\'s ID. New items are appended at the end.

**Note:** The item will be selected if there are no other items.

------------------------------------------------------------------------

\|void\| **add_item**(label: :ref:\`String\<class_String\>\`, id:
:ref:\`int\<class_int\>\` = -1)
:ref:\`🔗\<class_OptionButton_method_add_item\>\`

Adds an item, with text `label`{.docutils .literal} and (optionally)
`id`{.docutils .literal}. If no `id`{.docutils .literal} is passed, the
item index will be used as the item\'s ID. New items are appended at the
end.

**Note:** The item will be selected if there are no other items.

------------------------------------------------------------------------

\|void\| **add_separator**(text: :ref:\`String\<class_String\>\` = \"\")
:ref:\`🔗\<class_OptionButton_method_add_separator\>\`

Adds a separator to the list of items. Separators help to group items,
and can optionally be given a `text`{.docutils .literal} header. A
separator also gets an index assigned, and is appended at the end of the
item list.

------------------------------------------------------------------------

\|void\| **clear**() :ref:\`🔗\<class_OptionButton_method_clear\>\`

Clears all the items in the **OptionButton**.

------------------------------------------------------------------------

:ref:\`AutoTranslateMode\<enum_Node_AutoTranslateMode\>\`
**get_item_auto_translate_mode**(idx: :ref:\`int\<class_int\>\`)
\|const\|
:ref:\`🔗\<class_OptionButton_method_get_item_auto_translate_mode\>\`

Returns the auto translate mode of the item at index `idx`{.docutils
.literal}.

------------------------------------------------------------------------

:ref:\`Texture2D\<class_Texture2D\>\` **get_item_icon**(idx:
:ref:\`int\<class_int\>\`) \|const\|
:ref:\`🔗\<class_OptionButton_method_get_item_icon\>\`

Returns the icon of the item at index `idx`{.docutils .literal}.

------------------------------------------------------------------------

:ref:\`int\<class_int\>\` **get_item_id**(idx:
:ref:\`int\<class_int\>\`) \|const\|
:ref:\`🔗\<class_OptionButton_method_get_item_id\>\`

Returns the ID of the item at index `idx`{.docutils .literal}.

------------------------------------------------------------------------

:ref:\`int\<class_int\>\` **get_item_index**(id:
:ref:\`int\<class_int\>\`) \|const\|
:ref:\`🔗\<class_OptionButton_method_get_item_index\>\`

Returns the index of the item with the given `id`{.docutils .literal}.

------------------------------------------------------------------------

:ref:\`Variant\<class_Variant\>\` **get_item_metadata**(idx:
:ref:\`int\<class_int\>\`) \|const\|
:ref:\`🔗\<class_OptionButton_method_get_item_metadata\>\`

Retrieves the metadata of an item. Metadata may be any type and can be
used to store extra information about an item, such as an external
string ID.

------------------------------------------------------------------------

:ref:\`String\<class_String\>\` **get_item_text**(idx:
:ref:\`int\<class_int\>\`) \|const\|
:ref:\`🔗\<class_OptionButton_method_get_item_text\>\`

Returns the text of the item at index `idx`{.docutils .literal}.

------------------------------------------------------------------------

:ref:\`String\<class_String\>\` **get_item_tooltip**(idx:
:ref:\`int\<class_int\>\`) \|const\|
:ref:\`🔗\<class_OptionButton_method_get_item_tooltip\>\`

Returns the tooltip of the item at index `idx`{.docutils .literal}.

------------------------------------------------------------------------

:ref:\`PopupMenu\<class_PopupMenu\>\` **get_popup**() \|const\|
:ref:\`🔗\<class_OptionButton_method_get_popup\>\`

Returns the :ref:\`PopupMenu\<class_PopupMenu\>\` contained in this
button.

**Warning:** This is a required internal node, removing and freeing it
may cause a crash. If you wish to hide it or any of its children, use
their :ref:\`Window.visible\<class_Window_property_visible\>\` property.

------------------------------------------------------------------------

:ref:\`int\<class_int\>\` **get_selectable_item**(from_last:
:ref:\`bool\<class_bool\>\` = false) \|const\|
:ref:\`🔗\<class_OptionButton_method_get_selectable_item\>\`

Returns the index of the first item which is not disabled, or marked as
a separator. If `from_last`{.docutils .literal} is `true`{.docutils
.literal}, the items will be searched in reverse order.

Returns [`-1`{.docutils .literal}](.pre) if no item is found.

------------------------------------------------------------------------

:ref:\`int\<class_int\>\` **get_selected_id**() \|const\|
:ref:\`🔗\<class_OptionButton_method_get_selected_id\>\`

Returns the ID of the selected item, or [`-1`{.docutils .literal}](.pre)
if no item is selected.

------------------------------------------------------------------------

:ref:\`Variant\<class_Variant\>\` **get_selected_metadata**() \|const\|
:ref:\`🔗\<class_OptionButton_method_get_selected_metadata\>\`

Gets the metadata of the selected item. Metadata for items can be set
using
:ref:\`set_item_metadata()\<class_OptionButton_method_set_item_metadata\>\`.

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **has_selectable_items**() \|const\|
:ref:\`🔗\<class_OptionButton_method_has_selectable_items\>\`

Returns `true`{.docutils .literal} if this button contains at least one
item which is not disabled, or marked as a separator.

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **is_item_disabled**(idx:
:ref:\`int\<class_int\>\`) \|const\|
:ref:\`🔗\<class_OptionButton_method_is_item_disabled\>\`

Returns `true`{.docutils .literal} if the item at index `idx`{.docutils
.literal} is disabled.

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **is_item_separator**(idx:
:ref:\`int\<class_int\>\`) \|const\|
:ref:\`🔗\<class_OptionButton_method_is_item_separator\>\`

Returns `true`{.docutils .literal} if the item at index `idx`{.docutils
.literal} is marked as a separator.

------------------------------------------------------------------------

\|void\| **remove_item**(idx: :ref:\`int\<class_int\>\`)
:ref:\`🔗\<class_OptionButton_method_remove_item\>\`

Removes the item at index `idx`{.docutils .literal}.

------------------------------------------------------------------------

\|void\| **select**(idx: :ref:\`int\<class_int\>\`)
:ref:\`🔗\<class_OptionButton_method_select\>\`

Selects an item by index and makes it the current item. This will work
even if the item is disabled.

Passing [`-1`{.docutils .literal}](.pre) as the index deselects any
currently selected item.

------------------------------------------------------------------------

\|void\| **set_disable_shortcuts**(disabled:
:ref:\`bool\<class_bool\>\`)
:ref:\`🔗\<class_OptionButton_method_set_disable_shortcuts\>\`

If `true`{.docutils .literal}, shortcuts are disabled and cannot be used
to trigger the button.

------------------------------------------------------------------------

\|void\| **set_item_auto_translate_mode**(idx:
:ref:\`int\<class_int\>\`, mode:
:ref:\`AutoTranslateMode\<enum_Node_AutoTranslateMode\>\`)
:ref:\`🔗\<class_OptionButton_method_set_item_auto_translate_mode\>\`

Sets the auto translate mode of the item at index `idx`{.docutils
.literal}.

Items use
:ref:\`Node.AUTO_TRANSLATE_MODE_INHERIT\<class_Node_constant_AUTO_TRANSLATE_MODE_INHERIT\>\`
by default, which uses the same auto translate mode as the
**OptionButton** itself.

------------------------------------------------------------------------

\|void\| **set_item_disabled**(idx: :ref:\`int\<class_int\>\`, disabled:
:ref:\`bool\<class_bool\>\`)
:ref:\`🔗\<class_OptionButton_method_set_item_disabled\>\`

Sets whether the item at index `idx`{.docutils .literal} is disabled.

Disabled items are drawn differently in the dropdown and are not
selectable by the user. If the current selected item is set as disabled,
it will remain selected.

------------------------------------------------------------------------

\|void\| **set_item_icon**(idx: :ref:\`int\<class_int\>\`, texture:
:ref:\`Texture2D\<class_Texture2D\>\`)
:ref:\`🔗\<class_OptionButton_method_set_item_icon\>\`

Sets the icon of the item at index `idx`{.docutils .literal}.

------------------------------------------------------------------------

\|void\| **set_item_id**(idx: :ref:\`int\<class_int\>\`, id:
:ref:\`int\<class_int\>\`)
:ref:\`🔗\<class_OptionButton_method_set_item_id\>\`

Sets the ID of the item at index `idx`{.docutils .literal}.

------------------------------------------------------------------------

\|void\| **set_item_metadata**(idx: :ref:\`int\<class_int\>\`, metadata:
:ref:\`Variant\<class_Variant\>\`)
:ref:\`🔗\<class_OptionButton_method_set_item_metadata\>\`

Sets the metadata of an item. Metadata may be of any type and can be
used to store extra information about an item, such as an external
string ID.

------------------------------------------------------------------------

\|void\| **set_item_text**(idx: :ref:\`int\<class_int\>\`, text:
:ref:\`String\<class_String\>\`)
:ref:\`🔗\<class_OptionButton_method_set_item_text\>\`

Sets the text of the item at index `idx`{.docutils .literal}.

------------------------------------------------------------------------

\|void\| **set_item_tooltip**(idx: :ref:\`int\<class_int\>\`, tooltip:
:ref:\`String\<class_String\>\`)
:ref:\`🔗\<class_OptionButton_method_set_item_tooltip\>\`

Sets the tooltip of the item at index `idx`{.docutils .literal}.

------------------------------------------------------------------------

\|void\| **show_popup**()
:ref:\`🔗\<class_OptionButton_method_show_popup\>\`

Adjusts popup position and sizing for the **OptionButton**, then shows
the :ref:\`PopupMenu\<class_PopupMenu\>\`. Prefer this over using
[`get_popup().popup()`{.docutils .literal}](.pre).
:::

------------------------------------------------------------------------

::: {#theme-property-descriptions .classref-descriptions-group .section}
## Theme Property Descriptions

:ref:\`int\<class_int\>\` **arrow_margin** = `4`{.docutils .literal}
:ref:\`🔗\<class_OptionButton_theme_constant_arrow_margin\>\`

The horizontal space between the arrow icon and the right edge of the
button.

------------------------------------------------------------------------

:ref:\`int\<class_int\>\` **modulate_arrow** = `0`{.docutils .literal}
:ref:\`🔗\<class_OptionButton_theme_constant_modulate_arrow\>\`

If different than `0`{.docutils .literal}, the arrow icon will be
modulated to the font color.

------------------------------------------------------------------------

:ref:\`Texture2D\<class_Texture2D\>\` **arrow**
:ref:\`🔗\<class_OptionButton_theme_icon_arrow\>\`

The arrow icon to be drawn on the right end of the button.
:::
:::::::::::
::::::::::::
