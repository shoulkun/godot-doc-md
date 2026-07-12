:::::::::: document
  ------------- ------
  github_url:   hide
  ------------- ------

::::::::: {#inputeventkey .section}
[]{#class-inputeventkey}

# InputEventKey

**Inherits:**
:ref:\`InputEventWithModifiers\<class_InputEventWithModifiers\>\` **\<**
:ref:\`InputEventFromWindow\<class_InputEventFromWindow\>\` **\<**
:ref:\`InputEvent\<class_InputEvent\>\` **\<**
:ref:\`Resource\<class_Resource\>\` **\<**
:ref:\`RefCounted\<class_RefCounted\>\` **\<**
:ref:\`Object\<class_Object\>\`

Represents a key on a keyboard being pressed or released.

::: {#description .classref-introduction-group .section}
## Description

An input event for keys on a keyboard. Supports key presses, key
releases and :ref:\`echo\<class_InputEventKey_property_echo\>\` events.
It can also be received in
:ref:\`Node._unhandled_key_input()\<class_Node_private_method__unhandled_key_input\>\`.

**Note:** Events received from the keyboard usually have all properties
set. Event mappings should have only one of the
:ref:\`keycode\<class_InputEventKey_property_keycode\>\`,
:ref:\`physical_keycode\<class_InputEventKey_property_physical_keycode\>\`
or :ref:\`unicode\<class_InputEventKey_property_unicode\>\` set.

When events are compared, properties are checked in the following
priority - :ref:\`keycode\<class_InputEventKey_property_keycode\>\`,
:ref:\`physical_keycode\<class_InputEventKey_property_physical_keycode\>\`
and :ref:\`unicode\<class_InputEventKey_property_unicode\>\`. Events
with the first matching value will be considered equal.
:::

::: {#tutorials .classref-introduction-group .section}
## Tutorials

- :doc:\`Using InputEvent \<../tutorials/inputs/inputevent\>\`
:::

::: {#properties .classref-reftable-group .section}
## Properties

  -------------------------------------------------------- ---------------------------------------------------------------------------- -----------------------------
  :ref:\`bool\<class_bool\>\`                              :ref:\`echo\<class_InputEventKey_property_echo\>\`                           `false`{.docutils .literal}
  :ref:\`Key\<enum_@GlobalScope_Key\>\`                   :ref:\`key_label\<class_InputEventKey_property_key_label\>\`                 `0`{.docutils .literal}
  :ref:\`Key\<enum_@GlobalScope_Key\>\`                   :ref:\`keycode\<class_InputEventKey_property_keycode\>\`                     `0`{.docutils .literal}
  :ref:\`KeyLocation\<enum_@GlobalScope_KeyLocation\>\`   :ref:\`location\<class_InputEventKey_property_location\>\`                   `0`{.docutils .literal}
  :ref:\`Key\<enum_@GlobalScope_Key\>\`                   :ref:\`physical_keycode\<class_InputEventKey_property_physical_keycode\>\`   `0`{.docutils .literal}
  :ref:\`bool\<class_bool\>\`                              :ref:\`pressed\<class_InputEventKey_property_pressed\>\`                     `false`{.docutils .literal}
  :ref:\`int\<class_int\>\`                                :ref:\`unicode\<class_InputEventKey_property_unicode\>\`                     `0`{.docutils .literal}
  -------------------------------------------------------- ---------------------------------------------------------------------------- -----------------------------
:::

::: {#methods .classref-reftable-group .section}
## Methods

  ---------------------------------------- ----------------------------------------------------------------------------------------------------------------------------
  :ref:\`String\<class_String\>\`          :ref:\`as_text_key_label\<class_InputEventKey_method_as_text_key_label\>\`() \|const\|
  :ref:\`String\<class_String\>\`          :ref:\`as_text_keycode\<class_InputEventKey_method_as_text_keycode\>\`() \|const\|
  :ref:\`String\<class_String\>\`          :ref:\`as_text_location\<class_InputEventKey_method_as_text_location\>\`() \|const\|
  :ref:\`String\<class_String\>\`          :ref:\`as_text_physical_keycode\<class_InputEventKey_method_as_text_physical_keycode\>\`() \|const\|
  :ref:\`Key\<enum_@GlobalScope_Key\>\`   :ref:\`get_key_label_with_modifiers\<class_InputEventKey_method_get_key_label_with_modifiers\>\`() \|const\|
  :ref:\`Key\<enum_@GlobalScope_Key\>\`   :ref:\`get_keycode_with_modifiers\<class_InputEventKey_method_get_keycode_with_modifiers\>\`() \|const\|
  :ref:\`Key\<enum_@GlobalScope_Key\>\`   :ref:\`get_physical_keycode_with_modifiers\<class_InputEventKey_method_get_physical_keycode_with_modifiers\>\`() \|const\|
  ---------------------------------------- ----------------------------------------------------------------------------------------------------------------------------
:::

------------------------------------------------------------------------

::: {#property-descriptions .classref-descriptions-group .section}
## Property Descriptions

:ref:\`bool\<class_bool\>\` **echo** = `false`{.docutils .literal}
:ref:\`🔗\<class_InputEventKey_property_echo\>\`

- \|void\| **set_echo**(value: :ref:\`bool\<class_bool\>\`)
- :ref:\`bool\<class_bool\>\` **is_echo**()

If `true`{.docutils .literal}, the key was already pressed before this
event. An echo event is a repeated key event sent when the user is
holding down the key.

**Note:** The rate at which echo events are sent is typically around 20
events per second (after holding down the key for roughly half a
second). However, the key repeat delay/speed can be changed by the user
or disabled entirely in the operating system settings. To ensure your
project works correctly on all configurations, do not assume the user
has a specific key repeat configuration in your project\'s behavior.

------------------------------------------------------------------------

:ref:\`Key\<enum_@GlobalScope_Key\>\` **key_label** = `0`{.docutils
.literal} :ref:\`🔗\<class_InputEventKey_property_key_label\>\`

- \|void\| **set_key_label**(value:
  :ref:\`Key\<enum_@GlobalScope_Key\>\`)
- :ref:\`Key\<enum_@GlobalScope_Key\>\` **get_key_label**()

Represents the localized label printed on the key in the current
keyboard layout, which corresponds to one of the
:ref:\`Key\<enum_@GlobalScope_Key\>\` constants or any valid Unicode
character. Key labels are meant for key prompts.

For keyboard layouts with a single label on the key, it is equivalent to
:ref:\`keycode\<class_InputEventKey_property_keycode\>\`.

To get a human-readable representation of the **InputEventKey**, use
`OS.get_keycode_string(event.key_label)`{.docutils .literal} where
`event`{.docutils .literal} is the **InputEventKey**.

``` {.code .text .literal-block}

+-----+ +-----+
| Q   | | Q   | - "Q" - keycode
|   Й | |  ض | - "Й" and "ض" - key_label
+-----+ +-----+
```

------------------------------------------------------------------------

:ref:\`Key\<enum_@GlobalScope_Key\>\` **keycode** = `0`{.docutils
.literal} :ref:\`🔗\<class_InputEventKey_property_keycode\>\`

- \|void\| **set_keycode**(value:
  :ref:\`Key\<enum_@GlobalScope_Key\>\`)
- :ref:\`Key\<enum_@GlobalScope_Key\>\` **get_keycode**()

Latin label printed on the key in the current keyboard layout, which
corresponds to one of the :ref:\`Key\<enum_@GlobalScope_Key\>\`
constants. Key codes are meant for shortcuts expressed with a standard
Latin keyboard, such as :kbd:\`Ctrl + S\` for a \"Save\" shortcut.

To get a human-readable representation of the **InputEventKey**, use
`OS.get_keycode_string(event.keycode)`{.docutils .literal} where
`event`{.docutils .literal} is the **InputEventKey**.

``` {.code .text .literal-block}

+-----+ +-----+
| Q   | | Q   | - "Q" - keycode
|   Й | |  ض | - "Й" and "ض" - key_label
+-----+ +-----+
```

------------------------------------------------------------------------

:ref:\`KeyLocation\<enum_@GlobalScope_KeyLocation\>\` **location** =
`0`{.docutils .literal}
:ref:\`🔗\<class_InputEventKey_property_location\>\`

- \|void\| **set_location**(value:
  :ref:\`KeyLocation\<enum_@GlobalScope_KeyLocation\>\`)
- :ref:\`KeyLocation\<enum_@GlobalScope_KeyLocation\>\`
  **get_location**()

Represents the location of a key which has both left and right versions,
such as :kbd:\`Shift\` or :kbd:\`Alt\`.

------------------------------------------------------------------------

:ref:\`Key\<enum_@GlobalScope_Key\>\` **physical_keycode** =
`0`{.docutils .literal}
:ref:\`🔗\<class_InputEventKey_property_physical_keycode\>\`

- \|void\| **set_physical_keycode**(value:
  :ref:\`Key\<enum_@GlobalScope_Key\>\`)
- :ref:\`Key\<enum_@GlobalScope_Key\>\` **get_physical_keycode**()

Represents the physical location of a key on the 101/102-key US QWERTY
keyboard, which corresponds to one of the
:ref:\`Key\<enum_@GlobalScope_Key\>\` constants. Physical key codes
meant for game input, such as WASD movement, where only the location of
the keys is important.

To get a human-readable representation of the **InputEventKey**, use
:ref:\`OS.get_keycode_string()\<class_OS_method_get_keycode_string\>\`
in combination with
:ref:\`DisplayServer.keyboard_get_keycode_from_physical()\<class_DisplayServer_method_keyboard_get_keycode_from_physical\>\`
or
:ref:\`DisplayServer.keyboard_get_label_from_physical()\<class_DisplayServer_method_keyboard_get_label_from_physical\>\`:

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **pressed** = `false`{.docutils .literal}
:ref:\`🔗\<class_InputEventKey_property_pressed\>\`

- \|void\| **set_pressed**(value: :ref:\`bool\<class_bool\>\`)
- :ref:\`bool\<class_bool\>\` **is_pressed**()

If `true`{.docutils .literal}, the key\'s state is pressed. If
`false`{.docutils .literal}, the key\'s state is released.

------------------------------------------------------------------------

:ref:\`int\<class_int\>\` **unicode** = `0`{.docutils .literal}
:ref:\`🔗\<class_InputEventKey_property_unicode\>\`

- \|void\| **set_unicode**(value: :ref:\`int\<class_int\>\`)
- :ref:\`int\<class_int\>\` **get_unicode**()

The key Unicode character code (when relevant), shifted by modifier
keys. Unicode character codes for composite characters and complex
scripts may not be available unless IME input mode is active. See
:ref:\`Window.set_ime_active()\<class_Window_method_set_ime_active\>\`
for more information. Unicode character codes are meant for text input.

**Note:** This property is set by the engine only for a pressed event.
If the event is sent by an IME or a virtual keyboard, no corresponding
key released event is sent.
:::

------------------------------------------------------------------------

::: {#method-descriptions .classref-descriptions-group .section}
## Method Descriptions

:ref:\`String\<class_String\>\` **as_text_key_label**() \|const\|
:ref:\`🔗\<class_InputEventKey_method_as_text_key_label\>\`

Returns a :ref:\`String\<class_String\>\` representation of the event\'s
:ref:\`key_label\<class_InputEventKey_property_key_label\>\` and
modifiers.

------------------------------------------------------------------------

:ref:\`String\<class_String\>\` **as_text_keycode**() \|const\|
:ref:\`🔗\<class_InputEventKey_method_as_text_keycode\>\`

Returns a :ref:\`String\<class_String\>\` representation of the event\'s
:ref:\`keycode\<class_InputEventKey_property_keycode\>\` and modifiers.

------------------------------------------------------------------------

:ref:\`String\<class_String\>\` **as_text_location**() \|const\|
:ref:\`🔗\<class_InputEventKey_method_as_text_location\>\`

Returns a :ref:\`String\<class_String\>\` representation of the event\'s
:ref:\`location\<class_InputEventKey_property_location\>\`. This will be
a blank string if the event is not specific to a location.

------------------------------------------------------------------------

:ref:\`String\<class_String\>\` **as_text_physical_keycode**() \|const\|
:ref:\`🔗\<class_InputEventKey_method_as_text_physical_keycode\>\`

Returns a :ref:\`String\<class_String\>\` representation of the event\'s
:ref:\`physical_keycode\<class_InputEventKey_property_physical_keycode\>\`
and modifiers.

------------------------------------------------------------------------

:ref:\`Key\<enum_@GlobalScope_Key\>\`
**get_key_label_with_modifiers**() \|const\|
:ref:\`🔗\<class_InputEventKey_method_get_key_label_with_modifiers\>\`

Returns the localized key label combined with modifier keys such as
:kbd:\`Shift\` or :kbd:\`Alt\`. See also
:ref:\`InputEventWithModifiers\<class_InputEventWithModifiers\>\`.

To get a human-readable representation of the **InputEventKey** with
modifiers, use
[`OS.get_keycode_string(event.get_key_label_with_modifiers())`{.docutils
.literal}](.pre) where `event`{.docutils .literal} is the
**InputEventKey**.

------------------------------------------------------------------------

:ref:\`Key\<enum_@GlobalScope_Key\>\` **get_keycode_with_modifiers**()
\|const\|
:ref:\`🔗\<class_InputEventKey_method_get_keycode_with_modifiers\>\`

Returns the Latin keycode combined with modifier keys such as
:kbd:\`Shift\` or :kbd:\`Alt\`. See also
:ref:\`InputEventWithModifiers\<class_InputEventWithModifiers\>\`.

To get a human-readable representation of the **InputEventKey** with
modifiers, use
[`OS.get_keycode_string(event.get_keycode_with_modifiers())`{.docutils
.literal}](.pre) where `event`{.docutils .literal} is the
**InputEventKey**.

------------------------------------------------------------------------

:ref:\`Key\<enum_@GlobalScope_Key\>\`
**get_physical_keycode_with_modifiers**() \|const\|
:ref:\`🔗\<class_InputEventKey_method_get_physical_keycode_with_modifiers\>\`

Returns the physical keycode combined with modifier keys such as
:kbd:\`Shift\` or :kbd:\`Alt\`. See also
:ref:\`InputEventWithModifiers\<class_InputEventWithModifiers\>\`.

To get a human-readable representation of the **InputEventKey** with
modifiers, use
[`OS.get_keycode_string(event.get_physical_keycode_with_modifiers())`{.docutils
.literal}](.pre) where `event`{.docutils .literal} is the
**InputEventKey**.
:::
:::::::::
::::::::::
