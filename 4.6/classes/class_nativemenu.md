:::::::: document
  ------------- ------
  github_url:   hide
  ------------- ------

::::::: {#nativemenu .section}
[]{#class-nativemenu}

# NativeMenu

**Inherits:** :ref:\`Object\<class_Object\>\`

A server interface for OS native menus.

::: {#description .classref-introduction-group .section}
## Description

**NativeMenu** handles low-level access to the OS native global menu bar
and popup menus.

**Note:** This is low-level API, consider using
:ref:\`MenuBar\<class_MenuBar\>\` with
:ref:\`MenuBar.prefer_global_menu\<class_MenuBar_property_prefer_global_menu\>\`
set to `true`{.docutils .literal}, and
:ref:\`PopupMenu\<class_PopupMenu\>\` with
:ref:\`PopupMenu.prefer_native_menu\<class_PopupMenu_property_prefer_native_menu\>\`
set to `true`{.docutils .literal}.

To create a menu, use
:ref:\`create_menu()\<class_NativeMenu_method_create_menu\>\`, add menu
items using `add_*_item`{.docutils .literal} methods. To remove a menu,
use :ref:\`free_menu()\<class_NativeMenu_method_free_menu\>\`.

``` literal-block

var menu

func _menu_callback(item_id):
    if item_id == "ITEM_CUT":
        cut()
    elif item_id == "ITEM_COPY":
        copy()
    elif item_id == "ITEM_PASTE":
        paste()

func _enter_tree():
    # Create new menu and add items:
    menu = NativeMenu.create_menu()
    NativeMenu.add_item(menu, "Cut", _menu_callback, Callable(), "ITEM_CUT")
    NativeMenu.add_item(menu, "Copy", _menu_callback, Callable(), "ITEM_COPY")
    NativeMenu.add_separator(menu)
    NativeMenu.add_item(menu, "Paste", _menu_callback, Callable(), "ITEM_PASTE")

func _on_button_pressed():
    # Show popup menu at mouse position:
    NativeMenu.popup(menu, DisplayServer.mouse_get_position())

func _exit_tree():
    # Remove menu when it's no longer needed:
    NativeMenu.free_menu(menu)
```
:::

::: {#methods .classref-reftable-group .section}
## Methods

  ---------------------------------------- -----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------
  :ref:\`int\<class_int\>\`                :ref:\`add_check_item\<class_NativeMenu_method_add_check_item\>\`(rid: :ref:\`RID\<class_RID\>\`, label: :ref:\`String\<class_String\>\`, callback: :ref:\`Callable\<class_Callable\>\` = Callable(), key_callback: :ref:\`Callable\<class_Callable\>\` = Callable(), tag: :ref:\`Variant\<class_Variant\>\` = null, accelerator: :ref:\`Key\<enum_@GlobalScope_Key\>\` = 0, index: :ref:\`int\<class_int\>\` = -1)
  :ref:\`int\<class_int\>\`                :ref:\`add_icon_check_item\<class_NativeMenu_method_add_icon_check_item\>\`(rid: :ref:\`RID\<class_RID\>\`, icon: :ref:\`Texture2D\<class_Texture2D\>\`, label: :ref:\`String\<class_String\>\`, callback: :ref:\`Callable\<class_Callable\>\` = Callable(), key_callback: :ref:\`Callable\<class_Callable\>\` = Callable(), tag: :ref:\`Variant\<class_Variant\>\` = null, accelerator: :ref:\`Key\<enum_@GlobalScope_Key\>\` = 0, index: :ref:\`int\<class_int\>\` = -1)
  :ref:\`int\<class_int\>\`                :ref:\`add_icon_item\<class_NativeMenu_method_add_icon_item\>\`(rid: :ref:\`RID\<class_RID\>\`, icon: :ref:\`Texture2D\<class_Texture2D\>\`, label: :ref:\`String\<class_String\>\`, callback: :ref:\`Callable\<class_Callable\>\` = Callable(), key_callback: :ref:\`Callable\<class_Callable\>\` = Callable(), tag: :ref:\`Variant\<class_Variant\>\` = null, accelerator: :ref:\`Key\<enum_@GlobalScope_Key\>\` = 0, index: :ref:\`int\<class_int\>\` = -1)
  :ref:\`int\<class_int\>\`                :ref:\`add_icon_radio_check_item\<class_NativeMenu_method_add_icon_radio_check_item\>\`(rid: :ref:\`RID\<class_RID\>\`, icon: :ref:\`Texture2D\<class_Texture2D\>\`, label: :ref:\`String\<class_String\>\`, callback: :ref:\`Callable\<class_Callable\>\` = Callable(), key_callback: :ref:\`Callable\<class_Callable\>\` = Callable(), tag: :ref:\`Variant\<class_Variant\>\` = null, accelerator: :ref:\`Key\<enum_@GlobalScope_Key\>\` = 0, index: :ref:\`int\<class_int\>\` = -1)
  :ref:\`int\<class_int\>\`                :ref:\`add_item\<class_NativeMenu_method_add_item\>\`(rid: :ref:\`RID\<class_RID\>\`, label: :ref:\`String\<class_String\>\`, callback: :ref:\`Callable\<class_Callable\>\` = Callable(), key_callback: :ref:\`Callable\<class_Callable\>\` = Callable(), tag: :ref:\`Variant\<class_Variant\>\` = null, accelerator: :ref:\`Key\<enum_@GlobalScope_Key\>\` = 0, index: :ref:\`int\<class_int\>\` = -1)
  :ref:\`int\<class_int\>\`                :ref:\`add_multistate_item\<class_NativeMenu_method_add_multistate_item\>\`(rid: :ref:\`RID\<class_RID\>\`, label: :ref:\`String\<class_String\>\`, max_states: :ref:\`int\<class_int\>\`, default_state: :ref:\`int\<class_int\>\`, callback: :ref:\`Callable\<class_Callable\>\` = Callable(), key_callback: :ref:\`Callable\<class_Callable\>\` = Callable(), tag: :ref:\`Variant\<class_Variant\>\` = null, accelerator: :ref:\`Key\<enum_@GlobalScope_Key\>\` = 0, index: :ref:\`int\<class_int\>\` = -1)
  :ref:\`int\<class_int\>\`                :ref:\`add_radio_check_item\<class_NativeMenu_method_add_radio_check_item\>\`(rid: :ref:\`RID\<class_RID\>\`, label: :ref:\`String\<class_String\>\`, callback: :ref:\`Callable\<class_Callable\>\` = Callable(), key_callback: :ref:\`Callable\<class_Callable\>\` = Callable(), tag: :ref:\`Variant\<class_Variant\>\` = null, accelerator: :ref:\`Key\<enum_@GlobalScope_Key\>\` = 0, index: :ref:\`int\<class_int\>\` = -1)
  :ref:\`int\<class_int\>\`                :ref:\`add_separator\<class_NativeMenu_method_add_separator\>\`(rid: :ref:\`RID\<class_RID\>\`, index: :ref:\`int\<class_int\>\` = -1)
  :ref:\`int\<class_int\>\`                :ref:\`add_submenu_item\<class_NativeMenu_method_add_submenu_item\>\`(rid: :ref:\`RID\<class_RID\>\`, label: :ref:\`String\<class_String\>\`, submenu_rid: :ref:\`RID\<class_RID\>\`, tag: :ref:\`Variant\<class_Variant\>\` = null, index: :ref:\`int\<class_int\>\` = -1)
  \|void\|                                 :ref:\`clear\<class_NativeMenu_method_clear\>\`(rid: :ref:\`RID\<class_RID\>\`)
  :ref:\`RID\<class_RID\>\`                :ref:\`create_menu\<class_NativeMenu_method_create_menu\>\`()
  :ref:\`int\<class_int\>\`                :ref:\`find_item_index_with_submenu\<class_NativeMenu_method_find_item_index_with_submenu\>\`(rid: :ref:\`RID\<class_RID\>\`, submenu_rid: :ref:\`RID\<class_RID\>\`) \|const\|
  :ref:\`int\<class_int\>\`                :ref:\`find_item_index_with_tag\<class_NativeMenu_method_find_item_index_with_tag\>\`(rid: :ref:\`RID\<class_RID\>\`, tag: :ref:\`Variant\<class_Variant\>\`) \|const\|
  :ref:\`int\<class_int\>\`                :ref:\`find_item_index_with_text\<class_NativeMenu_method_find_item_index_with_text\>\`(rid: :ref:\`RID\<class_RID\>\`, text: :ref:\`String\<class_String\>\`) \|const\|
  \|void\|                                 :ref:\`free_menu\<class_NativeMenu_method_free_menu\>\`(rid: :ref:\`RID\<class_RID\>\`)
  :ref:\`Key\<enum_@GlobalScope_Key\>\`   :ref:\`get_item_accelerator\<class_NativeMenu_method_get_item_accelerator\>\`(rid: :ref:\`RID\<class_RID\>\`, idx: :ref:\`int\<class_int\>\`) \|const\|
  :ref:\`Callable\<class_Callable\>\`      :ref:\`get_item_callback\<class_NativeMenu_method_get_item_callback\>\`(rid: :ref:\`RID\<class_RID\>\`, idx: :ref:\`int\<class_int\>\`) \|const\|
  :ref:\`int\<class_int\>\`                :ref:\`get_item_count\<class_NativeMenu_method_get_item_count\>\`(rid: :ref:\`RID\<class_RID\>\`) \|const\|
  :ref:\`Texture2D\<class_Texture2D\>\`    :ref:\`get_item_icon\<class_NativeMenu_method_get_item_icon\>\`(rid: :ref:\`RID\<class_RID\>\`, idx: :ref:\`int\<class_int\>\`) \|const\|
  :ref:\`int\<class_int\>\`                :ref:\`get_item_indentation_level\<class_NativeMenu_method_get_item_indentation_level\>\`(rid: :ref:\`RID\<class_RID\>\`, idx: :ref:\`int\<class_int\>\`) \|const\|
  :ref:\`Callable\<class_Callable\>\`      :ref:\`get_item_key_callback\<class_NativeMenu_method_get_item_key_callback\>\`(rid: :ref:\`RID\<class_RID\>\`, idx: :ref:\`int\<class_int\>\`) \|const\|
  :ref:\`int\<class_int\>\`                :ref:\`get_item_max_states\<class_NativeMenu_method_get_item_max_states\>\`(rid: :ref:\`RID\<class_RID\>\`, idx: :ref:\`int\<class_int\>\`) \|const\|
  :ref:\`int\<class_int\>\`                :ref:\`get_item_state\<class_NativeMenu_method_get_item_state\>\`(rid: :ref:\`RID\<class_RID\>\`, idx: :ref:\`int\<class_int\>\`) \|const\|
  :ref:\`RID\<class_RID\>\`                :ref:\`get_item_submenu\<class_NativeMenu_method_get_item_submenu\>\`(rid: :ref:\`RID\<class_RID\>\`, idx: :ref:\`int\<class_int\>\`) \|const\|
  :ref:\`Variant\<class_Variant\>\`        :ref:\`get_item_tag\<class_NativeMenu_method_get_item_tag\>\`(rid: :ref:\`RID\<class_RID\>\`, idx: :ref:\`int\<class_int\>\`) \|const\|
  :ref:\`String\<class_String\>\`          :ref:\`get_item_text\<class_NativeMenu_method_get_item_text\>\`(rid: :ref:\`RID\<class_RID\>\`, idx: :ref:\`int\<class_int\>\`) \|const\|
  :ref:\`String\<class_String\>\`          :ref:\`get_item_tooltip\<class_NativeMenu_method_get_item_tooltip\>\`(rid: :ref:\`RID\<class_RID\>\`, idx: :ref:\`int\<class_int\>\`) \|const\|
  :ref:\`float\<class_float\>\`            :ref:\`get_minimum_width\<class_NativeMenu_method_get_minimum_width\>\`(rid: :ref:\`RID\<class_RID\>\`) \|const\|
  :ref:\`Callable\<class_Callable\>\`      :ref:\`get_popup_close_callback\<class_NativeMenu_method_get_popup_close_callback\>\`(rid: :ref:\`RID\<class_RID\>\`) \|const\|
  :ref:\`Callable\<class_Callable\>\`      :ref:\`get_popup_open_callback\<class_NativeMenu_method_get_popup_open_callback\>\`(rid: :ref:\`RID\<class_RID\>\`) \|const\|
  :ref:\`Vector2\<class_Vector2\>\`        :ref:\`get_size\<class_NativeMenu_method_get_size\>\`(rid: :ref:\`RID\<class_RID\>\`) \|const\|
  :ref:\`RID\<class_RID\>\`                :ref:\`get_system_menu\<class_NativeMenu_method_get_system_menu\>\`(menu_id: :ref:\`SystemMenus\<enum_NativeMenu_SystemMenus\>\`) \|const\|
  :ref:\`String\<class_String\>\`          :ref:\`get_system_menu_name\<class_NativeMenu_method_get_system_menu_name\>\`(menu_id: :ref:\`SystemMenus\<enum_NativeMenu_SystemMenus\>\`) \|const\|
  :ref:\`String\<class_String\>\`          :ref:\`get_system_menu_text\<class_NativeMenu_method_get_system_menu_text\>\`(menu_id: :ref:\`SystemMenus\<enum_NativeMenu_SystemMenus\>\`) \|const\|
  :ref:\`bool\<class_bool\>\`              :ref:\`has_feature\<class_NativeMenu_method_has_feature\>\`(feature: :ref:\`Feature\<enum_NativeMenu_Feature\>\`) \|const\|
  :ref:\`bool\<class_bool\>\`              :ref:\`has_menu\<class_NativeMenu_method_has_menu\>\`(rid: :ref:\`RID\<class_RID\>\`) \|const\|
  :ref:\`bool\<class_bool\>\`              :ref:\`has_system_menu\<class_NativeMenu_method_has_system_menu\>\`(menu_id: :ref:\`SystemMenus\<enum_NativeMenu_SystemMenus\>\`) \|const\|
  :ref:\`bool\<class_bool\>\`              :ref:\`is_item_checkable\<class_NativeMenu_method_is_item_checkable\>\`(rid: :ref:\`RID\<class_RID\>\`, idx: :ref:\`int\<class_int\>\`) \|const\|
  :ref:\`bool\<class_bool\>\`              :ref:\`is_item_checked\<class_NativeMenu_method_is_item_checked\>\`(rid: :ref:\`RID\<class_RID\>\`, idx: :ref:\`int\<class_int\>\`) \|const\|
  :ref:\`bool\<class_bool\>\`              :ref:\`is_item_disabled\<class_NativeMenu_method_is_item_disabled\>\`(rid: :ref:\`RID\<class_RID\>\`, idx: :ref:\`int\<class_int\>\`) \|const\|
  :ref:\`bool\<class_bool\>\`              :ref:\`is_item_hidden\<class_NativeMenu_method_is_item_hidden\>\`(rid: :ref:\`RID\<class_RID\>\`, idx: :ref:\`int\<class_int\>\`) \|const\|
  :ref:\`bool\<class_bool\>\`              :ref:\`is_item_radio_checkable\<class_NativeMenu_method_is_item_radio_checkable\>\`(rid: :ref:\`RID\<class_RID\>\`, idx: :ref:\`int\<class_int\>\`) \|const\|
  :ref:\`bool\<class_bool\>\`              :ref:\`is_opened\<class_NativeMenu_method_is_opened\>\`(rid: :ref:\`RID\<class_RID\>\`) \|const\|
  :ref:\`bool\<class_bool\>\`              :ref:\`is_system_menu\<class_NativeMenu_method_is_system_menu\>\`(rid: :ref:\`RID\<class_RID\>\`) \|const\|
  \|void\|                                 :ref:\`popup\<class_NativeMenu_method_popup\>\`(rid: :ref:\`RID\<class_RID\>\`, position: :ref:\`Vector2i\<class_Vector2i\>\`)
  \|void\|                                 :ref:\`remove_item\<class_NativeMenu_method_remove_item\>\`(rid: :ref:\`RID\<class_RID\>\`, idx: :ref:\`int\<class_int\>\`)
  \|void\|                                 :ref:\`set_interface_direction\<class_NativeMenu_method_set_interface_direction\>\`(rid: :ref:\`RID\<class_RID\>\`, is_rtl: :ref:\`bool\<class_bool\>\`)
  \|void\|                                 :ref:\`set_item_accelerator\<class_NativeMenu_method_set_item_accelerator\>\`(rid: :ref:\`RID\<class_RID\>\`, idx: :ref:\`int\<class_int\>\`, keycode: :ref:\`Key\<enum_@GlobalScope_Key\>\`)
  \|void\|                                 :ref:\`set_item_callback\<class_NativeMenu_method_set_item_callback\>\`(rid: :ref:\`RID\<class_RID\>\`, idx: :ref:\`int\<class_int\>\`, callback: :ref:\`Callable\<class_Callable\>\`)
  \|void\|                                 :ref:\`set_item_checkable\<class_NativeMenu_method_set_item_checkable\>\`(rid: :ref:\`RID\<class_RID\>\`, idx: :ref:\`int\<class_int\>\`, checkable: :ref:\`bool\<class_bool\>\`)
  \|void\|                                 :ref:\`set_item_checked\<class_NativeMenu_method_set_item_checked\>\`(rid: :ref:\`RID\<class_RID\>\`, idx: :ref:\`int\<class_int\>\`, checked: :ref:\`bool\<class_bool\>\`)
  \|void\|                                 :ref:\`set_item_disabled\<class_NativeMenu_method_set_item_disabled\>\`(rid: :ref:\`RID\<class_RID\>\`, idx: :ref:\`int\<class_int\>\`, disabled: :ref:\`bool\<class_bool\>\`)
  \|void\|                                 :ref:\`set_item_hidden\<class_NativeMenu_method_set_item_hidden\>\`(rid: :ref:\`RID\<class_RID\>\`, idx: :ref:\`int\<class_int\>\`, hidden: :ref:\`bool\<class_bool\>\`)
  \|void\|                                 :ref:\`set_item_hover_callbacks\<class_NativeMenu_method_set_item_hover_callbacks\>\`(rid: :ref:\`RID\<class_RID\>\`, idx: :ref:\`int\<class_int\>\`, callback: :ref:\`Callable\<class_Callable\>\`)
  \|void\|                                 :ref:\`set_item_icon\<class_NativeMenu_method_set_item_icon\>\`(rid: :ref:\`RID\<class_RID\>\`, idx: :ref:\`int\<class_int\>\`, icon: :ref:\`Texture2D\<class_Texture2D\>\`)
  \|void\|                                 :ref:\`set_item_indentation_level\<class_NativeMenu_method_set_item_indentation_level\>\`(rid: :ref:\`RID\<class_RID\>\`, idx: :ref:\`int\<class_int\>\`, level: :ref:\`int\<class_int\>\`)
  \|void\|                                 :ref:\`set_item_key_callback\<class_NativeMenu_method_set_item_key_callback\>\`(rid: :ref:\`RID\<class_RID\>\`, idx: :ref:\`int\<class_int\>\`, key_callback: :ref:\`Callable\<class_Callable\>\`)
  \|void\|                                 :ref:\`set_item_max_states\<class_NativeMenu_method_set_item_max_states\>\`(rid: :ref:\`RID\<class_RID\>\`, idx: :ref:\`int\<class_int\>\`, max_states: :ref:\`int\<class_int\>\`)
  \|void\|                                 :ref:\`set_item_radio_checkable\<class_NativeMenu_method_set_item_radio_checkable\>\`(rid: :ref:\`RID\<class_RID\>\`, idx: :ref:\`int\<class_int\>\`, checkable: :ref:\`bool\<class_bool\>\`)
  \|void\|                                 :ref:\`set_item_state\<class_NativeMenu_method_set_item_state\>\`(rid: :ref:\`RID\<class_RID\>\`, idx: :ref:\`int\<class_int\>\`, state: :ref:\`int\<class_int\>\`)
  \|void\|                                 :ref:\`set_item_submenu\<class_NativeMenu_method_set_item_submenu\>\`(rid: :ref:\`RID\<class_RID\>\`, idx: :ref:\`int\<class_int\>\`, submenu_rid: :ref:\`RID\<class_RID\>\`)
  \|void\|                                 :ref:\`set_item_tag\<class_NativeMenu_method_set_item_tag\>\`(rid: :ref:\`RID\<class_RID\>\`, idx: :ref:\`int\<class_int\>\`, tag: :ref:\`Variant\<class_Variant\>\`)
  \|void\|                                 :ref:\`set_item_text\<class_NativeMenu_method_set_item_text\>\`(rid: :ref:\`RID\<class_RID\>\`, idx: :ref:\`int\<class_int\>\`, text: :ref:\`String\<class_String\>\`)
  \|void\|                                 :ref:\`set_item_tooltip\<class_NativeMenu_method_set_item_tooltip\>\`(rid: :ref:\`RID\<class_RID\>\`, idx: :ref:\`int\<class_int\>\`, tooltip: :ref:\`String\<class_String\>\`)
  \|void\|                                 :ref:\`set_minimum_width\<class_NativeMenu_method_set_minimum_width\>\`(rid: :ref:\`RID\<class_RID\>\`, width: :ref:\`float\<class_float\>\`)
  \|void\|                                 :ref:\`set_popup_close_callback\<class_NativeMenu_method_set_popup_close_callback\>\`(rid: :ref:\`RID\<class_RID\>\`, callback: :ref:\`Callable\<class_Callable\>\`)
  \|void\|                                 :ref:\`set_popup_open_callback\<class_NativeMenu_method_set_popup_open_callback\>\`(rid: :ref:\`RID\<class_RID\>\`, callback: :ref:\`Callable\<class_Callable\>\`)
  \|void\|                                 :ref:\`set_system_menu_text\<class_NativeMenu_method_set_system_menu_text\>\`(menu_id: :ref:\`SystemMenus\<enum_NativeMenu_SystemMenus\>\`, name: :ref:\`String\<class_String\>\`)
  ---------------------------------------- -----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------
:::

------------------------------------------------------------------------

::: {#enumerations .classref-descriptions-group .section}
## Enumerations

enum **Feature**: :ref:\`🔗\<enum_NativeMenu_Feature\>\`

:ref:\`Feature\<enum_NativeMenu_Feature\>\` **FEATURE_GLOBAL_MENU** =
`0`{.docutils .literal}

**NativeMenu** supports native global main menu.

:ref:\`Feature\<enum_NativeMenu_Feature\>\` **FEATURE_POPUP_MENU** =
`1`{.docutils .literal}

**NativeMenu** supports native popup menus.

:ref:\`Feature\<enum_NativeMenu_Feature\>\`
**FEATURE_OPEN_CLOSE_CALLBACK** = `2`{.docutils .literal}

**NativeMenu** supports menu open and close callbacks.

:ref:\`Feature\<enum_NativeMenu_Feature\>\` **FEATURE_HOVER_CALLBACK** =
`3`{.docutils .literal}

**NativeMenu** supports menu item hover callback.

:ref:\`Feature\<enum_NativeMenu_Feature\>\` **FEATURE_KEY_CALLBACK** =
`4`{.docutils .literal}

**NativeMenu** supports menu item accelerator/key callback.

------------------------------------------------------------------------

enum **SystemMenus**: :ref:\`🔗\<enum_NativeMenu_SystemMenus\>\`

:ref:\`SystemMenus\<enum_NativeMenu_SystemMenus\>\` **INVALID_MENU_ID**
= `0`{.docutils .literal}

Invalid special system menu ID.

:ref:\`SystemMenus\<enum_NativeMenu_SystemMenus\>\` **MAIN_MENU_ID** =
`1`{.docutils .literal}

Global main menu ID.

:ref:\`SystemMenus\<enum_NativeMenu_SystemMenus\>\`
**APPLICATION_MENU_ID** = `2`{.docutils .literal}

Application (first menu after \"Apple\" menu on macOS) menu ID.

:ref:\`SystemMenus\<enum_NativeMenu_SystemMenus\>\` **WINDOW_MENU_ID** =
`3`{.docutils .literal}

\"Window\" menu ID (on macOS this menu includes standard window control
items and a list of open windows).

:ref:\`SystemMenus\<enum_NativeMenu_SystemMenus\>\` **HELP_MENU_ID** =
`4`{.docutils .literal}

\"Help\" menu ID (on macOS this menu includes help search bar).

:ref:\`SystemMenus\<enum_NativeMenu_SystemMenus\>\` **DOCK_MENU_ID** =
`5`{.docutils .literal}

Dock icon right-click menu ID (on macOS this menu include standard
application control items and a list of open windows).
:::

------------------------------------------------------------------------

::: {#method-descriptions .classref-descriptions-group .section}
## Method Descriptions

:ref:\`int\<class_int\>\` **add_check_item**(rid:
:ref:\`RID\<class_RID\>\`, label: :ref:\`String\<class_String\>\`,
callback: :ref:\`Callable\<class_Callable\>\` = Callable(),
key_callback: :ref:\`Callable\<class_Callable\>\` = Callable(), tag:
:ref:\`Variant\<class_Variant\>\` = null, accelerator:
:ref:\`Key\<enum_@GlobalScope_Key\>\` = 0, index:
:ref:\`int\<class_int\>\` = -1)
:ref:\`🔗\<class_NativeMenu_method_add_check_item\>\`

Adds a new checkable item with text `label`{.docutils .literal} to the
global menu `rid`{.docutils .literal}.

Returns index of the inserted item, it\'s not guaranteed to be the same
as `index`{.docutils .literal} value.

An `accelerator`{.docutils .literal} can optionally be defined, which is
a keyboard shortcut that can be pressed to trigger the menu button even
if it\'s not currently open. The `accelerator`{.docutils .literal} is
generally a combination of
:ref:\`KeyModifierMask\<enum_@GlobalScope_KeyModifierMask\>\`s and
:ref:\`Key\<enum_@GlobalScope_Key\>\`s using bitwise OR such as
`KEY_MASK_CTRL | KEY_A`{.docutils .literal} (:kbd:\`Ctrl + A\`).

**Note:** The `callback`{.docutils .literal} and
`key_callback`{.docutils .literal} Callables need to accept exactly one
Variant parameter, the parameter passed to the Callables will be the
value passed to `tag`{.docutils .literal}.

**Note:** This method is implemented on macOS and Windows.

**Note:** On Windows, `accelerator`{.docutils .literal} and
`key_callback`{.docutils .literal} are ignored.

------------------------------------------------------------------------

:ref:\`int\<class_int\>\` **add_icon_check_item**(rid:
:ref:\`RID\<class_RID\>\`, icon: :ref:\`Texture2D\<class_Texture2D\>\`,
label: :ref:\`String\<class_String\>\`, callback:
:ref:\`Callable\<class_Callable\>\` = Callable(), key_callback:
:ref:\`Callable\<class_Callable\>\` = Callable(), tag:
:ref:\`Variant\<class_Variant\>\` = null, accelerator:
:ref:\`Key\<enum_@GlobalScope_Key\>\` = 0, index:
:ref:\`int\<class_int\>\` = -1)
:ref:\`🔗\<class_NativeMenu_method_add_icon_check_item\>\`

Adds a new checkable item with text `label`{.docutils .literal} and icon
`icon`{.docutils .literal} to the global menu `rid`{.docutils .literal}.

Returns index of the inserted item, it\'s not guaranteed to be the same
as `index`{.docutils .literal} value.

An `accelerator`{.docutils .literal} can optionally be defined, which is
a keyboard shortcut that can be pressed to trigger the menu button even
if it\'s not currently open. The `accelerator`{.docutils .literal} is
generally a combination of
:ref:\`KeyModifierMask\<enum_@GlobalScope_KeyModifierMask\>\`s and
:ref:\`Key\<enum_@GlobalScope_Key\>\`s using bitwise OR such as
`KEY_MASK_CTRL | KEY_A`{.docutils .literal} (:kbd:\`Ctrl + A\`).

**Note:** The `callback`{.docutils .literal} and
`key_callback`{.docutils .literal} Callables need to accept exactly one
Variant parameter, the parameter passed to the Callables will be the
value passed to `tag`{.docutils .literal}.

**Note:** This method is implemented on macOS and Windows.

**Note:** On Windows, `accelerator`{.docutils .literal} and
`key_callback`{.docutils .literal} are ignored.

------------------------------------------------------------------------

:ref:\`int\<class_int\>\` **add_icon_item**(rid:
:ref:\`RID\<class_RID\>\`, icon: :ref:\`Texture2D\<class_Texture2D\>\`,
label: :ref:\`String\<class_String\>\`, callback:
:ref:\`Callable\<class_Callable\>\` = Callable(), key_callback:
:ref:\`Callable\<class_Callable\>\` = Callable(), tag:
:ref:\`Variant\<class_Variant\>\` = null, accelerator:
:ref:\`Key\<enum_@GlobalScope_Key\>\` = 0, index:
:ref:\`int\<class_int\>\` = -1)
:ref:\`🔗\<class_NativeMenu_method_add_icon_item\>\`

Adds a new item with text `label`{.docutils .literal} and icon
`icon`{.docutils .literal} to the global menu `rid`{.docutils .literal}.

Returns index of the inserted item, it\'s not guaranteed to be the same
as `index`{.docutils .literal} value.

An `accelerator`{.docutils .literal} can optionally be defined, which is
a keyboard shortcut that can be pressed to trigger the menu button even
if it\'s not currently open. The `accelerator`{.docutils .literal} is
generally a combination of
:ref:\`KeyModifierMask\<enum_@GlobalScope_KeyModifierMask\>\`s and
:ref:\`Key\<enum_@GlobalScope_Key\>\`s using bitwise OR such as
`KEY_MASK_CTRL | KEY_A`{.docutils .literal} (:kbd:\`Ctrl + A\`).

**Note:** The `callback`{.docutils .literal} and
`key_callback`{.docutils .literal} Callables need to accept exactly one
Variant parameter, the parameter passed to the Callables will be the
value passed to `tag`{.docutils .literal}.

**Note:** This method is implemented on macOS and Windows.

**Note:** On Windows, `accelerator`{.docutils .literal} and
`key_callback`{.docutils .literal} are ignored.

------------------------------------------------------------------------

:ref:\`int\<class_int\>\` **add_icon_radio_check_item**(rid:
:ref:\`RID\<class_RID\>\`, icon: :ref:\`Texture2D\<class_Texture2D\>\`,
label: :ref:\`String\<class_String\>\`, callback:
:ref:\`Callable\<class_Callable\>\` = Callable(), key_callback:
:ref:\`Callable\<class_Callable\>\` = Callable(), tag:
:ref:\`Variant\<class_Variant\>\` = null, accelerator:
:ref:\`Key\<enum_@GlobalScope_Key\>\` = 0, index:
:ref:\`int\<class_int\>\` = -1)
:ref:\`🔗\<class_NativeMenu_method_add_icon_radio_check_item\>\`

Adds a new radio-checkable item with text `label`{.docutils .literal}
and icon `icon`{.docutils .literal} to the global menu `rid`{.docutils
.literal}.

Returns index of the inserted item, it\'s not guaranteed to be the same
as `index`{.docutils .literal} value.

An `accelerator`{.docutils .literal} can optionally be defined, which is
a keyboard shortcut that can be pressed to trigger the menu button even
if it\'s not currently open. The `accelerator`{.docutils .literal} is
generally a combination of
:ref:\`KeyModifierMask\<enum_@GlobalScope_KeyModifierMask\>\`s and
:ref:\`Key\<enum_@GlobalScope_Key\>\`s using bitwise OR such as
`KEY_MASK_CTRL | KEY_A`{.docutils .literal} (:kbd:\`Ctrl + A\`).

**Note:** Radio-checkable items just display a checkmark, but don\'t
have any built-in checking behavior and must be checked/unchecked
manually. See
:ref:\`set_item_checked()\<class_NativeMenu_method_set_item_checked\>\`
for more info on how to control it.

**Note:** The `callback`{.docutils .literal} and
`key_callback`{.docutils .literal} Callables need to accept exactly one
Variant parameter, the parameter passed to the Callables will be the
value passed to `tag`{.docutils .literal}.

**Note:** This method is implemented on macOS and Windows.

**Note:** On Windows, `accelerator`{.docutils .literal} and
`key_callback`{.docutils .literal} are ignored.

------------------------------------------------------------------------

:ref:\`int\<class_int\>\` **add_item**(rid: :ref:\`RID\<class_RID\>\`,
label: :ref:\`String\<class_String\>\`, callback:
:ref:\`Callable\<class_Callable\>\` = Callable(), key_callback:
:ref:\`Callable\<class_Callable\>\` = Callable(), tag:
:ref:\`Variant\<class_Variant\>\` = null, accelerator:
:ref:\`Key\<enum_@GlobalScope_Key\>\` = 0, index:
:ref:\`int\<class_int\>\` = -1)
:ref:\`🔗\<class_NativeMenu_method_add_item\>\`

Adds a new item with text `label`{.docutils .literal} to the global menu
`rid`{.docutils .literal}.

Returns index of the inserted item, it\'s not guaranteed to be the same
as `index`{.docutils .literal} value.

An `accelerator`{.docutils .literal} can optionally be defined, which is
a keyboard shortcut that can be pressed to trigger the menu button even
if it\'s not currently open. The `accelerator`{.docutils .literal} is
generally a combination of
:ref:\`KeyModifierMask\<enum_@GlobalScope_KeyModifierMask\>\`s and
:ref:\`Key\<enum_@GlobalScope_Key\>\`s using bitwise OR such as
`KEY_MASK_CTRL | KEY_A`{.docutils .literal} (:kbd:\`Ctrl + A\`).

**Note:** The `callback`{.docutils .literal} and
`key_callback`{.docutils .literal} Callables need to accept exactly one
Variant parameter, the parameter passed to the Callables will be the
value passed to `tag`{.docutils .literal}.

**Note:** This method is implemented on macOS and Windows.

**Note:** On Windows, `accelerator`{.docutils .literal} and
`key_callback`{.docutils .literal} are ignored.

------------------------------------------------------------------------

:ref:\`int\<class_int\>\` **add_multistate_item**(rid:
:ref:\`RID\<class_RID\>\`, label: :ref:\`String\<class_String\>\`,
max_states: :ref:\`int\<class_int\>\`, default_state:
:ref:\`int\<class_int\>\`, callback: :ref:\`Callable\<class_Callable\>\`
= Callable(), key_callback: :ref:\`Callable\<class_Callable\>\` =
Callable(), tag: :ref:\`Variant\<class_Variant\>\` = null, accelerator:
:ref:\`Key\<enum_@GlobalScope_Key\>\` = 0, index:
:ref:\`int\<class_int\>\` = -1)
:ref:\`🔗\<class_NativeMenu_method_add_multistate_item\>\`

Adds a new item with text `label`{.docutils .literal} to the global menu
`rid`{.docutils .literal}.

Contrarily to normal binary items, multistate items can have more than
two states, as defined by `max_states`{.docutils .literal}. Each press
or activate of the item will increase the state by one. The default
value is defined by `default_state`{.docutils .literal}.

Returns index of the inserted item, it\'s not guaranteed to be the same
as `index`{.docutils .literal} value.

An `accelerator`{.docutils .literal} can optionally be defined, which is
a keyboard shortcut that can be pressed to trigger the menu button even
if it\'s not currently open. The `accelerator`{.docutils .literal} is
generally a combination of
:ref:\`KeyModifierMask\<enum_@GlobalScope_KeyModifierMask\>\`s and
:ref:\`Key\<enum_@GlobalScope_Key\>\`s using bitwise OR such as
`KEY_MASK_CTRL | KEY_A`{.docutils .literal} (:kbd:\`Ctrl + A\`).

**Note:** By default, there\'s no indication of the current item state,
it should be changed manually.

**Note:** The `callback`{.docutils .literal} and
`key_callback`{.docutils .literal} Callables need to accept exactly one
Variant parameter, the parameter passed to the Callables will be the
value passed to `tag`{.docutils .literal}.

**Note:** This method is implemented on macOS and Windows.

**Note:** On Windows, `accelerator`{.docutils .literal} and
`key_callback`{.docutils .literal} are ignored.

------------------------------------------------------------------------

:ref:\`int\<class_int\>\` **add_radio_check_item**(rid:
:ref:\`RID\<class_RID\>\`, label: :ref:\`String\<class_String\>\`,
callback: :ref:\`Callable\<class_Callable\>\` = Callable(),
key_callback: :ref:\`Callable\<class_Callable\>\` = Callable(), tag:
:ref:\`Variant\<class_Variant\>\` = null, accelerator:
:ref:\`Key\<enum_@GlobalScope_Key\>\` = 0, index:
:ref:\`int\<class_int\>\` = -1)
:ref:\`🔗\<class_NativeMenu_method_add_radio_check_item\>\`

Adds a new radio-checkable item with text `label`{.docutils .literal} to
the global menu `rid`{.docutils .literal}.

Returns index of the inserted item, it\'s not guaranteed to be the same
as `index`{.docutils .literal} value.

An `accelerator`{.docutils .literal} can optionally be defined, which is
a keyboard shortcut that can be pressed to trigger the menu button even
if it\'s not currently open. The `accelerator`{.docutils .literal} is
generally a combination of
:ref:\`KeyModifierMask\<enum_@GlobalScope_KeyModifierMask\>\`s and
:ref:\`Key\<enum_@GlobalScope_Key\>\`s using bitwise OR such as
`KEY_MASK_CTRL | KEY_A`{.docutils .literal} (:kbd:\`Ctrl + A\`).

**Note:** Radio-checkable items just display a checkmark, but don\'t
have any built-in checking behavior and must be checked/unchecked
manually. See
:ref:\`set_item_checked()\<class_NativeMenu_method_set_item_checked\>\`
for more info on how to control it.

**Note:** The `callback`{.docutils .literal} and
`key_callback`{.docutils .literal} Callables need to accept exactly one
Variant parameter, the parameter passed to the Callables will be the
value passed to `tag`{.docutils .literal}.

**Note:** This method is implemented on macOS and Windows.

**Note:** On Windows, `accelerator`{.docutils .literal} and
`key_callback`{.docutils .literal} are ignored.

------------------------------------------------------------------------

:ref:\`int\<class_int\>\` **add_separator**(rid:
:ref:\`RID\<class_RID\>\`, index: :ref:\`int\<class_int\>\` = -1)
:ref:\`🔗\<class_NativeMenu_method_add_separator\>\`

Adds a separator between items to the global menu `rid`{.docutils
.literal}. Separators also occupy an index.

Returns index of the inserted item, it\'s not guaranteed to be the same
as `index`{.docutils .literal} value.

**Note:** This method is implemented on macOS and Windows.

------------------------------------------------------------------------

:ref:\`int\<class_int\>\` **add_submenu_item**(rid:
:ref:\`RID\<class_RID\>\`, label: :ref:\`String\<class_String\>\`,
submenu_rid: :ref:\`RID\<class_RID\>\`, tag:
:ref:\`Variant\<class_Variant\>\` = null, index:
:ref:\`int\<class_int\>\` = -1)
:ref:\`🔗\<class_NativeMenu_method_add_submenu_item\>\`

Adds an item that will act as a submenu of the global menu
`rid`{.docutils .literal}. The `submenu_rid`{.docutils .literal}
argument is the RID of the global menu that will be shown when the item
is clicked.

Returns index of the inserted item, it\'s not guaranteed to be the same
as `index`{.docutils .literal} value.

**Note:** This method is implemented on macOS and Windows.

------------------------------------------------------------------------

\|void\| **clear**(rid: :ref:\`RID\<class_RID\>\`)
:ref:\`🔗\<class_NativeMenu_method_clear\>\`

Removes all items from the global menu `rid`{.docutils .literal}.

**Note:** This method is implemented on macOS and Windows.

------------------------------------------------------------------------

:ref:\`RID\<class_RID\>\` **create_menu**()
:ref:\`🔗\<class_NativeMenu_method_create_menu\>\`

Creates a new global menu object.

**Note:** This method is implemented on macOS and Windows.

------------------------------------------------------------------------

:ref:\`int\<class_int\>\` **find_item_index_with_submenu**(rid:
:ref:\`RID\<class_RID\>\`, submenu_rid: :ref:\`RID\<class_RID\>\`)
\|const\|
:ref:\`🔗\<class_NativeMenu_method_find_item_index_with_submenu\>\`

Returns the index of the item with the submenu specified by
`submenu_rid`{.docutils .literal}. Indices are automatically assigned to
each item by the engine, and cannot be set manually.

**Note:** This method is implemented on macOS and Windows.

------------------------------------------------------------------------

:ref:\`int\<class_int\>\` **find_item_index_with_tag**(rid:
:ref:\`RID\<class_RID\>\`, tag: :ref:\`Variant\<class_Variant\>\`)
\|const\|
:ref:\`🔗\<class_NativeMenu_method_find_item_index_with_tag\>\`

Returns the index of the item with the specified `tag`{.docutils
.literal}. Indices are automatically assigned to each item by the
engine, and cannot be set manually.

**Note:** This method is implemented on macOS and Windows.

------------------------------------------------------------------------

:ref:\`int\<class_int\>\` **find_item_index_with_text**(rid:
:ref:\`RID\<class_RID\>\`, text: :ref:\`String\<class_String\>\`)
\|const\|
:ref:\`🔗\<class_NativeMenu_method_find_item_index_with_text\>\`

Returns the index of the item with the specified `text`{.docutils
.literal}. Indices are automatically assigned to each item by the
engine, and cannot be set manually.

**Note:** This method is implemented on macOS and Windows.

------------------------------------------------------------------------

\|void\| **free_menu**(rid: :ref:\`RID\<class_RID\>\`)
:ref:\`🔗\<class_NativeMenu_method_free_menu\>\`

Frees a global menu object created by this **NativeMenu**.

**Note:** This method is implemented on macOS and Windows.

------------------------------------------------------------------------

:ref:\`Key\<enum_@GlobalScope_Key\>\` **get_item_accelerator**(rid:
:ref:\`RID\<class_RID\>\`, idx: :ref:\`int\<class_int\>\`) \|const\|
:ref:\`🔗\<class_NativeMenu_method_get_item_accelerator\>\`

Returns the accelerator of the item at index `idx`{.docutils .literal}.
Accelerators are special combinations of keys that activate the item, no
matter which control is focused.

**Note:** This method is implemented only on macOS.

------------------------------------------------------------------------

:ref:\`Callable\<class_Callable\>\` **get_item_callback**(rid:
:ref:\`RID\<class_RID\>\`, idx: :ref:\`int\<class_int\>\`) \|const\|
:ref:\`🔗\<class_NativeMenu_method_get_item_callback\>\`

Returns the callback of the item at index `idx`{.docutils .literal}.

**Note:** This method is implemented on macOS and Windows.

------------------------------------------------------------------------

:ref:\`int\<class_int\>\` **get_item_count**(rid:
:ref:\`RID\<class_RID\>\`) \|const\|
:ref:\`🔗\<class_NativeMenu_method_get_item_count\>\`

Returns number of items in the global menu `rid`{.docutils .literal}.

**Note:** This method is implemented on macOS and Windows.

------------------------------------------------------------------------

:ref:\`Texture2D\<class_Texture2D\>\` **get_item_icon**(rid:
:ref:\`RID\<class_RID\>\`, idx: :ref:\`int\<class_int\>\`) \|const\|
:ref:\`🔗\<class_NativeMenu_method_get_item_icon\>\`

Returns the icon of the item at index `idx`{.docutils .literal}.

**Note:** This method is implemented on macOS and Windows.

------------------------------------------------------------------------

:ref:\`int\<class_int\>\` **get_item_indentation_level**(rid:
:ref:\`RID\<class_RID\>\`, idx: :ref:\`int\<class_int\>\`) \|const\|
:ref:\`🔗\<class_NativeMenu_method_get_item_indentation_level\>\`

Returns the horizontal offset of the item at the given `idx`{.docutils
.literal}.

**Note:** This method is implemented only on macOS.

------------------------------------------------------------------------

:ref:\`Callable\<class_Callable\>\` **get_item_key_callback**(rid:
:ref:\`RID\<class_RID\>\`, idx: :ref:\`int\<class_int\>\`) \|const\|
:ref:\`🔗\<class_NativeMenu_method_get_item_key_callback\>\`

Returns the callback of the item accelerator at index `idx`{.docutils
.literal}.

**Note:** This method is implemented only on macOS.

------------------------------------------------------------------------

:ref:\`int\<class_int\>\` **get_item_max_states**(rid:
:ref:\`RID\<class_RID\>\`, idx: :ref:\`int\<class_int\>\`) \|const\|
:ref:\`🔗\<class_NativeMenu_method_get_item_max_states\>\`

Returns number of states of a multistate item. See
:ref:\`add_multistate_item()\<class_NativeMenu_method_add_multistate_item\>\`
for details.

**Note:** This method is implemented on macOS and Windows.

------------------------------------------------------------------------

:ref:\`int\<class_int\>\` **get_item_state**(rid:
:ref:\`RID\<class_RID\>\`, idx: :ref:\`int\<class_int\>\`) \|const\|
:ref:\`🔗\<class_NativeMenu_method_get_item_state\>\`

Returns the state of a multistate item. See
:ref:\`add_multistate_item()\<class_NativeMenu_method_add_multistate_item\>\`
for details.

**Note:** This method is implemented on macOS and Windows.

------------------------------------------------------------------------

:ref:\`RID\<class_RID\>\` **get_item_submenu**(rid:
:ref:\`RID\<class_RID\>\`, idx: :ref:\`int\<class_int\>\`) \|const\|
:ref:\`🔗\<class_NativeMenu_method_get_item_submenu\>\`

Returns the submenu ID of the item at index `idx`{.docutils .literal}.
See
:ref:\`add_submenu_item()\<class_NativeMenu_method_add_submenu_item\>\`
for more info on how to add a submenu.

**Note:** This method is implemented on macOS and Windows.

------------------------------------------------------------------------

:ref:\`Variant\<class_Variant\>\` **get_item_tag**(rid:
:ref:\`RID\<class_RID\>\`, idx: :ref:\`int\<class_int\>\`) \|const\|
:ref:\`🔗\<class_NativeMenu_method_get_item_tag\>\`

Returns the metadata of the specified item, which might be of any type.
You can set it with
:ref:\`set_item_tag()\<class_NativeMenu_method_set_item_tag\>\`, which
provides a simple way of assigning context data to items.

**Note:** This method is implemented on macOS and Windows.

------------------------------------------------------------------------

:ref:\`String\<class_String\>\` **get_item_text**(rid:
:ref:\`RID\<class_RID\>\`, idx: :ref:\`int\<class_int\>\`) \|const\|
:ref:\`🔗\<class_NativeMenu_method_get_item_text\>\`

Returns the text of the item at index `idx`{.docutils .literal}.

**Note:** This method is implemented on macOS and Windows.

------------------------------------------------------------------------

:ref:\`String\<class_String\>\` **get_item_tooltip**(rid:
:ref:\`RID\<class_RID\>\`, idx: :ref:\`int\<class_int\>\`) \|const\|
:ref:\`🔗\<class_NativeMenu_method_get_item_tooltip\>\`

Returns the tooltip associated with the specified index `idx`{.docutils
.literal}.

**Note:** This method is implemented only on macOS.

------------------------------------------------------------------------

:ref:\`float\<class_float\>\` **get_minimum_width**(rid:
:ref:\`RID\<class_RID\>\`) \|const\|
:ref:\`🔗\<class_NativeMenu_method_get_minimum_width\>\`

Returns global menu minimum width.

**Note:** This method is implemented only on macOS.

------------------------------------------------------------------------

:ref:\`Callable\<class_Callable\>\` **get_popup_close_callback**(rid:
:ref:\`RID\<class_RID\>\`) \|const\|
:ref:\`🔗\<class_NativeMenu_method_get_popup_close_callback\>\`

Returns global menu close callback.

**Note:** This method is implemented on macOS and Windows.

------------------------------------------------------------------------

:ref:\`Callable\<class_Callable\>\` **get_popup_open_callback**(rid:
:ref:\`RID\<class_RID\>\`) \|const\|
:ref:\`🔗\<class_NativeMenu_method_get_popup_open_callback\>\`

Returns global menu open callback.

**Note:** This method is implemented only on macOS.

------------------------------------------------------------------------

:ref:\`Vector2\<class_Vector2\>\` **get_size**(rid:
:ref:\`RID\<class_RID\>\`) \|const\|
:ref:\`🔗\<class_NativeMenu_method_get_size\>\`

Returns global menu size.

**Note:** This method is implemented on macOS and Windows.

------------------------------------------------------------------------

:ref:\`RID\<class_RID\>\` **get_system_menu**(menu_id:
:ref:\`SystemMenus\<enum_NativeMenu_SystemMenus\>\`) \|const\|
:ref:\`🔗\<class_NativeMenu_method_get_system_menu\>\`

Returns RID of a special system menu.

**Note:** This method is implemented only on macOS.

------------------------------------------------------------------------

:ref:\`String\<class_String\>\` **get_system_menu_name**(menu_id:
:ref:\`SystemMenus\<enum_NativeMenu_SystemMenus\>\`) \|const\|
:ref:\`🔗\<class_NativeMenu_method_get_system_menu_name\>\`

Returns readable name of a special system menu.

**Note:** This method is implemented only on macOS.

------------------------------------------------------------------------

:ref:\`String\<class_String\>\` **get_system_menu_text**(menu_id:
:ref:\`SystemMenus\<enum_NativeMenu_SystemMenus\>\`) \|const\|
:ref:\`🔗\<class_NativeMenu_method_get_system_menu_text\>\`

Returns the text of the system menu item.

**Note:** This method is implemented on macOS.

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **has_feature**(feature:
:ref:\`Feature\<enum_NativeMenu_Feature\>\`) \|const\|
:ref:\`🔗\<class_NativeMenu_method_has_feature\>\`

Returns `true`{.docutils .literal} if the specified `feature`{.docutils
.literal} is supported by the current **NativeMenu**, `false`{.docutils
.literal} otherwise.

**Note:** This method is implemented on macOS and Windows.

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **has_menu**(rid: :ref:\`RID\<class_RID\>\`)
\|const\| :ref:\`🔗\<class_NativeMenu_method_has_menu\>\`

Returns `true`{.docutils .literal} if `rid`{.docutils .literal} is valid
global menu.

**Note:** This method is implemented on macOS and Windows.

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **has_system_menu**(menu_id:
:ref:\`SystemMenus\<enum_NativeMenu_SystemMenus\>\`) \|const\|
:ref:\`🔗\<class_NativeMenu_method_has_system_menu\>\`

Returns `true`{.docutils .literal} if a special system menu is
supported.

**Note:** This method is implemented only on macOS.

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **is_item_checkable**(rid:
:ref:\`RID\<class_RID\>\`, idx: :ref:\`int\<class_int\>\`) \|const\|
:ref:\`🔗\<class_NativeMenu_method_is_item_checkable\>\`

Returns `true`{.docutils .literal} if the item at index `idx`{.docutils
.literal} is checkable in some way, i.e. if it has a checkbox or radio
button.

**Note:** This method is implemented on macOS and Windows.

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **is_item_checked**(rid:
:ref:\`RID\<class_RID\>\`, idx: :ref:\`int\<class_int\>\`) \|const\|
:ref:\`🔗\<class_NativeMenu_method_is_item_checked\>\`

Returns `true`{.docutils .literal} if the item at index `idx`{.docutils
.literal} is checked.

**Note:** This method is implemented on macOS and Windows.

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **is_item_disabled**(rid:
:ref:\`RID\<class_RID\>\`, idx: :ref:\`int\<class_int\>\`) \|const\|
:ref:\`🔗\<class_NativeMenu_method_is_item_disabled\>\`

Returns `true`{.docutils .literal} if the item at index `idx`{.docutils
.literal} is disabled. When it is disabled it can\'t be selected, or its
action invoked.

See
:ref:\`set_item_disabled()\<class_NativeMenu_method_set_item_disabled\>\`
for more info on how to disable an item.

**Note:** This method is implemented on macOS and Windows.

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **is_item_hidden**(rid:
:ref:\`RID\<class_RID\>\`, idx: :ref:\`int\<class_int\>\`) \|const\|
:ref:\`🔗\<class_NativeMenu_method_is_item_hidden\>\`

Returns `true`{.docutils .literal} if the item at index `idx`{.docutils
.literal} is hidden.

See
:ref:\`set_item_hidden()\<class_NativeMenu_method_set_item_hidden\>\`
for more info on how to hide an item.

**Note:** This method is implemented only on macOS.

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **is_item_radio_checkable**(rid:
:ref:\`RID\<class_RID\>\`, idx: :ref:\`int\<class_int\>\`) \|const\|
:ref:\`🔗\<class_NativeMenu_method_is_item_radio_checkable\>\`

Returns `true`{.docutils .literal} if the item at index `idx`{.docutils
.literal} has radio button-style checkability.

**Note:** This is purely cosmetic; you must add the logic for
checking/unchecking items in radio groups.

**Note:** This method is implemented on macOS and Windows.

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **is_opened**(rid:
:ref:\`RID\<class_RID\>\`) \|const\|
:ref:\`🔗\<class_NativeMenu_method_is_opened\>\`

Returns `true`{.docutils .literal} if the menu is currently opened.

**Note:** This method is implemented only on macOS.

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **is_system_menu**(rid:
:ref:\`RID\<class_RID\>\`) \|const\|
:ref:\`🔗\<class_NativeMenu_method_is_system_menu\>\`

Return `true`{.docutils .literal} is global menu is a special system
menu.

**Note:** This method is implemented only on macOS.

------------------------------------------------------------------------

\|void\| **popup**(rid: :ref:\`RID\<class_RID\>\`, position:
:ref:\`Vector2i\<class_Vector2i\>\`)
:ref:\`🔗\<class_NativeMenu_method_popup\>\`

Shows the global menu at `position`{.docutils .literal} in the screen
coordinates.

**Note:** This method is implemented on macOS and Windows.

------------------------------------------------------------------------

\|void\| **remove_item**(rid: :ref:\`RID\<class_RID\>\`, idx:
:ref:\`int\<class_int\>\`)
:ref:\`🔗\<class_NativeMenu_method_remove_item\>\`

Removes the item at index `idx`{.docutils .literal} from the global menu
`rid`{.docutils .literal}.

**Note:** The indices of items after the removed item will be shifted by
one.

**Note:** This method is implemented on macOS and Windows.

------------------------------------------------------------------------

\|void\| **set_interface_direction**(rid: :ref:\`RID\<class_RID\>\`,
is_rtl: :ref:\`bool\<class_bool\>\`)
:ref:\`🔗\<class_NativeMenu_method_set_interface_direction\>\`

Sets the menu text layout direction from right-to-left if
`is_rtl`{.docutils .literal} is `true`{.docutils .literal}.

**Note:** This method is implemented on macOS and Windows.

------------------------------------------------------------------------

\|void\| **set_item_accelerator**(rid: :ref:\`RID\<class_RID\>\`, idx:
:ref:\`int\<class_int\>\`, keycode:
:ref:\`Key\<enum_@GlobalScope_Key\>\`)
:ref:\`🔗\<class_NativeMenu_method_set_item_accelerator\>\`

Sets the accelerator of the item at index `idx`{.docutils .literal}.
`keycode`{.docutils .literal} can be a single
:ref:\`Key\<enum_@GlobalScope_Key\>\`, or a combination of
:ref:\`KeyModifierMask\<enum_@GlobalScope_KeyModifierMask\>\`s and
:ref:\`Key\<enum_@GlobalScope_Key\>\`s using bitwise OR such as
`KEY_MASK_CTRL | KEY_A`{.docutils .literal} (:kbd:\`Ctrl + A\`).

**Note:** This method is implemented only on macOS.

------------------------------------------------------------------------

\|void\| **set_item_callback**(rid: :ref:\`RID\<class_RID\>\`, idx:
:ref:\`int\<class_int\>\`, callback:
:ref:\`Callable\<class_Callable\>\`)
:ref:\`🔗\<class_NativeMenu_method_set_item_callback\>\`

Sets the callback of the item at index `idx`{.docutils .literal}.
Callback is emitted when an item is pressed.

**Note:** The `callback`{.docutils .literal} Callable needs to accept
exactly one Variant parameter, the parameter passed to the Callable will
be the value passed to the `tag`{.docutils .literal} parameter when the
menu item was created.

**Note:** This method is implemented on macOS and Windows.

------------------------------------------------------------------------

\|void\| **set_item_checkable**(rid: :ref:\`RID\<class_RID\>\`, idx:
:ref:\`int\<class_int\>\`, checkable: :ref:\`bool\<class_bool\>\`)
:ref:\`🔗\<class_NativeMenu_method_set_item_checkable\>\`

Sets whether the item at index `idx`{.docutils .literal} has a checkbox.
If `false`{.docutils .literal}, sets the type of the item to plain text.

**Note:** This method is implemented on macOS and Windows.

------------------------------------------------------------------------

\|void\| **set_item_checked**(rid: :ref:\`RID\<class_RID\>\`, idx:
:ref:\`int\<class_int\>\`, checked: :ref:\`bool\<class_bool\>\`)
:ref:\`🔗\<class_NativeMenu_method_set_item_checked\>\`

Sets the checkstate status of the item at index `idx`{.docutils
.literal}.

**Note:** This method is implemented on macOS and Windows.

------------------------------------------------------------------------

\|void\| **set_item_disabled**(rid: :ref:\`RID\<class_RID\>\`, idx:
:ref:\`int\<class_int\>\`, disabled: :ref:\`bool\<class_bool\>\`)
:ref:\`🔗\<class_NativeMenu_method_set_item_disabled\>\`

Enables/disables the item at index `idx`{.docutils .literal}. When it is
disabled, it can\'t be selected and its action can\'t be invoked.

**Note:** This method is implemented on macOS and Windows.

------------------------------------------------------------------------

\|void\| **set_item_hidden**(rid: :ref:\`RID\<class_RID\>\`, idx:
:ref:\`int\<class_int\>\`, hidden: :ref:\`bool\<class_bool\>\`)
:ref:\`🔗\<class_NativeMenu_method_set_item_hidden\>\`

Hides/shows the item at index `idx`{.docutils .literal}. When it is
hidden, an item does not appear in a menu and its action cannot be
invoked.

**Note:** This method is implemented only on macOS.

------------------------------------------------------------------------

\|void\| **set_item_hover_callbacks**(rid: :ref:\`RID\<class_RID\>\`,
idx: :ref:\`int\<class_int\>\`, callback:
:ref:\`Callable\<class_Callable\>\`)
:ref:\`🔗\<class_NativeMenu_method_set_item_hover_callbacks\>\`

Sets the callback of the item at index `idx`{.docutils .literal}. The
callback is emitted when an item is hovered.

**Note:** The `callback`{.docutils .literal} Callable needs to accept
exactly one Variant parameter, the parameter passed to the Callable will
be the value passed to the `tag`{.docutils .literal} parameter when the
menu item was created.

**Note:** This method is implemented only on macOS.

------------------------------------------------------------------------

\|void\| **set_item_icon**(rid: :ref:\`RID\<class_RID\>\`, idx:
:ref:\`int\<class_int\>\`, icon: :ref:\`Texture2D\<class_Texture2D\>\`)
:ref:\`🔗\<class_NativeMenu_method_set_item_icon\>\`

Replaces the :ref:\`Texture2D\<class_Texture2D\>\` icon of the specified
`idx`{.docutils .literal}.

**Note:** This method is implemented on macOS and Windows.

**Note:** This method is not supported by macOS Dock menu items.

------------------------------------------------------------------------

\|void\| **set_item_indentation_level**(rid: :ref:\`RID\<class_RID\>\`,
idx: :ref:\`int\<class_int\>\`, level: :ref:\`int\<class_int\>\`)
:ref:\`🔗\<class_NativeMenu_method_set_item_indentation_level\>\`

Sets the horizontal offset of the item at the given `idx`{.docutils
.literal}.

**Note:** This method is implemented only on macOS.

------------------------------------------------------------------------

\|void\| **set_item_key_callback**(rid: :ref:\`RID\<class_RID\>\`, idx:
:ref:\`int\<class_int\>\`, key_callback:
:ref:\`Callable\<class_Callable\>\`)
:ref:\`🔗\<class_NativeMenu_method_set_item_key_callback\>\`

Sets the callback of the item at index `idx`{.docutils .literal}.
Callback is emitted when its accelerator is activated.

**Note:** The `key_callback`{.docutils .literal} Callable needs to
accept exactly one Variant parameter, the parameter passed to the
Callable will be the value passed to the `tag`{.docutils .literal}
parameter when the menu item was created.

**Note:** This method is implemented only on macOS.

------------------------------------------------------------------------

\|void\| **set_item_max_states**(rid: :ref:\`RID\<class_RID\>\`, idx:
:ref:\`int\<class_int\>\`, max_states: :ref:\`int\<class_int\>\`)
:ref:\`🔗\<class_NativeMenu_method_set_item_max_states\>\`

Sets number of state of a multistate item. See
:ref:\`add_multistate_item()\<class_NativeMenu_method_add_multistate_item\>\`
for details.

**Note:** This method is implemented on macOS and Windows.

------------------------------------------------------------------------

\|void\| **set_item_radio_checkable**(rid: :ref:\`RID\<class_RID\>\`,
idx: :ref:\`int\<class_int\>\`, checkable: :ref:\`bool\<class_bool\>\`)
:ref:\`🔗\<class_NativeMenu_method_set_item_radio_checkable\>\`

Sets the type of the item at the specified index `idx`{.docutils
.literal} to radio button. If `false`{.docutils .literal}, sets the type
of the item to plain text.

**Note:** This is purely cosmetic; you must add the logic for
checking/unchecking items in radio groups.

**Note:** This method is implemented on macOS and Windows.

------------------------------------------------------------------------

\|void\| **set_item_state**(rid: :ref:\`RID\<class_RID\>\`, idx:
:ref:\`int\<class_int\>\`, state: :ref:\`int\<class_int\>\`)
:ref:\`🔗\<class_NativeMenu_method_set_item_state\>\`

Sets the state of a multistate item. See
:ref:\`add_multistate_item()\<class_NativeMenu_method_add_multistate_item\>\`
for details.

**Note:** This method is implemented on macOS and Windows.

------------------------------------------------------------------------

\|void\| **set_item_submenu**(rid: :ref:\`RID\<class_RID\>\`, idx:
:ref:\`int\<class_int\>\`, submenu_rid: :ref:\`RID\<class_RID\>\`)
:ref:\`🔗\<class_NativeMenu_method_set_item_submenu\>\`

Sets the submenu RID of the item at index `idx`{.docutils .literal}. The
submenu is a global menu that would be shown when the item is clicked.

**Note:** This method is implemented on macOS and Windows.

------------------------------------------------------------------------

\|void\| **set_item_tag**(rid: :ref:\`RID\<class_RID\>\`, idx:
:ref:\`int\<class_int\>\`, tag: :ref:\`Variant\<class_Variant\>\`)
:ref:\`🔗\<class_NativeMenu_method_set_item_tag\>\`

Sets the metadata of an item, which may be of any type. You can later
get it with
:ref:\`get_item_tag()\<class_NativeMenu_method_get_item_tag\>\`, which
provides a simple way of assigning context data to items.

**Note:** This method is implemented on macOS and Windows.

------------------------------------------------------------------------

\|void\| **set_item_text**(rid: :ref:\`RID\<class_RID\>\`, idx:
:ref:\`int\<class_int\>\`, text: :ref:\`String\<class_String\>\`)
:ref:\`🔗\<class_NativeMenu_method_set_item_text\>\`

Sets the text of the item at index `idx`{.docutils .literal}.

**Note:** This method is implemented on macOS and Windows.

------------------------------------------------------------------------

\|void\| **set_item_tooltip**(rid: :ref:\`RID\<class_RID\>\`, idx:
:ref:\`int\<class_int\>\`, tooltip: :ref:\`String\<class_String\>\`)
:ref:\`🔗\<class_NativeMenu_method_set_item_tooltip\>\`

Sets the :ref:\`String\<class_String\>\` tooltip of the item at the
specified index `idx`{.docutils .literal}.

**Note:** This method is implemented only on macOS.

------------------------------------------------------------------------

\|void\| **set_minimum_width**(rid: :ref:\`RID\<class_RID\>\`, width:
:ref:\`float\<class_float\>\`)
:ref:\`🔗\<class_NativeMenu_method_set_minimum_width\>\`

Sets the minimum width of the global menu.

**Note:** This method is implemented only on macOS.

------------------------------------------------------------------------

\|void\| **set_popup_close_callback**(rid: :ref:\`RID\<class_RID\>\`,
callback: :ref:\`Callable\<class_Callable\>\`)
:ref:\`🔗\<class_NativeMenu_method_set_popup_close_callback\>\`

Registers callable to emit when the menu is about to show.

**Note:** The OS can simulate menu opening to track menu item changes
and global shortcuts, in which case the corresponding close callback is
not triggered. Use
:ref:\`is_opened()\<class_NativeMenu_method_is_opened\>\` to check if
the menu is currently opened.

**Note:** This method is implemented on macOS and Windows.

------------------------------------------------------------------------

\|void\| **set_popup_open_callback**(rid: :ref:\`RID\<class_RID\>\`,
callback: :ref:\`Callable\<class_Callable\>\`)
:ref:\`🔗\<class_NativeMenu_method_set_popup_open_callback\>\`

Registers callable to emit after the menu is closed.

**Note:** This method is implemented only on macOS.

------------------------------------------------------------------------

\|void\| **set_system_menu_text**(menu_id:
:ref:\`SystemMenus\<enum_NativeMenu_SystemMenus\>\`, name:
:ref:\`String\<class_String\>\`)
:ref:\`🔗\<class_NativeMenu_method_set_system_menu_text\>\`

Sets the text of the system menu item.

**Note:** This method is implemented on macOS.
:::
:::::::
::::::::
