:::::::::: document
  ------------- ------
  github_url:   hide
  ------------- ------

::::::::: {#range .section}
[]{#class-range}

# Range

**Inherits:** :ref:\`Control\<class_Control\>\` **\<**
:ref:\`CanvasItem\<class_CanvasItem\>\` **\<**
:ref:\`Node\<class_Node\>\` **\<** :ref:\`Object\<class_Object\>\`

**Inherited By:** :ref:\`EditorSpinSlider\<class_EditorSpinSlider\>\`,
:ref:\`ProgressBar\<class_ProgressBar\>\`,
:ref:\`ScrollBar\<class_ScrollBar\>\`, :ref:\`Slider\<class_Slider\>\`,
:ref:\`SpinBox\<class_SpinBox\>\`,
:ref:\`TextureProgressBar\<class_TextureProgressBar\>\`

Abstract base class for controls that represent a number within a range.

::: {#description .classref-introduction-group .section}
## Description

Range is an abstract base class for controls that represent a number
within a range, using a configured
:ref:\`step\<class_Range_property_step\>\` and
:ref:\`page\<class_Range_property_page\>\` size. See e.g.
:ref:\`ScrollBar\<class_ScrollBar\>\` and
:ref:\`Slider\<class_Slider\>\` for examples of higher-level nodes using
Range.
:::

::: {#properties .classref-reftable-group .section}
## Properties

  -------------------------------------------------------------- -------------------------------------------------------------- ----------------------------------------------------------------------------------------------------
  :ref:\`bool\<class_bool\>\`                                    :ref:\`allow_greater\<class_Range_property_allow_greater\>\`   `false`{.docutils .literal}
  :ref:\`bool\<class_bool\>\`                                    :ref:\`allow_lesser\<class_Range_property_allow_lesser\>\`     `false`{.docutils .literal}
  :ref:\`bool\<class_bool\>\`                                    :ref:\`exp_edit\<class_Range_property_exp_edit\>\`             `false`{.docutils .literal}
  :ref:\`float\<class_float\>\`                                  :ref:\`max_value\<class_Range_property_max_value\>\`           `100.0`{.docutils .literal}
  :ref:\`float\<class_float\>\`                                  :ref:\`min_value\<class_Range_property_min_value\>\`           `0.0`{.docutils .literal}
  :ref:\`float\<class_float\>\`                                  :ref:\`page\<class_Range_property_page\>\`                     `0.0`{.docutils .literal}
  :ref:\`float\<class_float\>\`                                  :ref:\`ratio\<class_Range_property_ratio\>\`                    
  :ref:\`bool\<class_bool\>\`                                    :ref:\`rounded\<class_Range_property_rounded\>\`               `false`{.docutils .literal}
  \|bitfield\|\[:ref:\`SizeFlags\<enum_Control_SizeFlags\>\`\]   size_flags_vertical                                            `0`{.docutils .literal} (overrides :ref:\`Control\<class_Control_property_size_flags_vertical\>\`)
  :ref:\`float\<class_float\>\`                                  :ref:\`step\<class_Range_property_step\>\`                     `0.01`{.docutils .literal}
  :ref:\`float\<class_float\>\`                                  :ref:\`value\<class_Range_property_value\>\`                   `0.0`{.docutils .literal}
  -------------------------------------------------------------- -------------------------------------------------------------- ----------------------------------------------------------------------------------------------------
:::

::: {#methods .classref-reftable-group .section}
## Methods

  ---------- -------------------------------------------------------------------------------------------------------------------------------
  \|void\|   :ref:\`_value_changed\<class_Range_private_method__value_changed\>\`(new_value: :ref:\`float\<class_float\>\`) \|virtual\|
  \|void\|   :ref:\`set_value_no_signal\<class_Range_method_set_value_no_signal\>\`(value: :ref:\`float\<class_float\>\`)
  \|void\|   :ref:\`share\<class_Range_method_share\>\`(with: :ref:\`Node\<class_Node\>\`)
  \|void\|   :ref:\`unshare\<class_Range_method_unshare\>\`()
  ---------- -------------------------------------------------------------------------------------------------------------------------------
:::

------------------------------------------------------------------------

::: {#signals .classref-descriptions-group .section}
## Signals

**changed**() :ref:\`🔗\<class_Range_signal_changed\>\`

Emitted when :ref:\`min_value\<class_Range_property_min_value\>\`,
:ref:\`max_value\<class_Range_property_max_value\>\`,
:ref:\`page\<class_Range_property_page\>\`, or
:ref:\`step\<class_Range_property_step\>\` change.

------------------------------------------------------------------------

**value_changed**(value: :ref:\`float\<class_float\>\`)
:ref:\`🔗\<class_Range_signal_value_changed\>\`

Emitted when :ref:\`value\<class_Range_property_value\>\` changes. When
used on a :ref:\`Slider\<class_Slider\>\`, this is called continuously
while dragging (potentially every frame). If you are performing an
expensive operation in a function connected to
:ref:\`value_changed\<class_Range_signal_value_changed\>\`, consider
using a *debouncing* :ref:\`Timer\<class_Timer\>\` to call the function
less often.

**Note:** Unlike signals such as
:ref:\`LineEdit.text_changed\<class_LineEdit_signal_text_changed\>\`,
:ref:\`value_changed\<class_Range_signal_value_changed\>\` is also
emitted when `value`{.docutils .literal} is set directly via code.
:::

------------------------------------------------------------------------

::: {#property-descriptions .classref-descriptions-group .section}
## Property Descriptions

:ref:\`bool\<class_bool\>\` **allow_greater** = `false`{.docutils
.literal} :ref:\`🔗\<class_Range_property_allow_greater\>\`

- \|void\| **set_allow_greater**(value: :ref:\`bool\<class_bool\>\`)
- :ref:\`bool\<class_bool\>\` **is_greater_allowed**()

If `true`{.docutils .literal},
:ref:\`value\<class_Range_property_value\>\` may be greater than
:ref:\`max_value\<class_Range_property_max_value\>\`.

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **allow_lesser** = `false`{.docutils
.literal} :ref:\`🔗\<class_Range_property_allow_lesser\>\`

- \|void\| **set_allow_lesser**(value: :ref:\`bool\<class_bool\>\`)
- :ref:\`bool\<class_bool\>\` **is_lesser_allowed**()

If `true`{.docutils .literal},
:ref:\`value\<class_Range_property_value\>\` may be less than
:ref:\`min_value\<class_Range_property_min_value\>\`.

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **exp_edit** = `false`{.docutils .literal}
:ref:\`🔗\<class_Range_property_exp_edit\>\`

- \|void\| **set_exp_ratio**(value: :ref:\`bool\<class_bool\>\`)
- :ref:\`bool\<class_bool\>\` **is_ratio_exp**()

If `true`{.docutils .literal}, and
:ref:\`min_value\<class_Range_property_min_value\>\` is greater or equal
to `0`{.docutils .literal}, :ref:\`value\<class_Range_property_value\>\`
will be represented exponentially rather than linearly.

------------------------------------------------------------------------

:ref:\`float\<class_float\>\` **max_value** = `100.0`{.docutils
.literal} :ref:\`🔗\<class_Range_property_max_value\>\`

- \|void\| **set_max**(value: :ref:\`float\<class_float\>\`)
- :ref:\`float\<class_float\>\` **get_max**()

Maximum value. Range is clamped if
:ref:\`value\<class_Range_property_value\>\` is greater than
:ref:\`max_value\<class_Range_property_max_value\>\`.

------------------------------------------------------------------------

:ref:\`float\<class_float\>\` **min_value** = `0.0`{.docutils .literal}
:ref:\`🔗\<class_Range_property_min_value\>\`

- \|void\| **set_min**(value: :ref:\`float\<class_float\>\`)
- :ref:\`float\<class_float\>\` **get_min**()

Minimum value. Range is clamped if
:ref:\`value\<class_Range_property_value\>\` is less than
:ref:\`min_value\<class_Range_property_min_value\>\`.

------------------------------------------------------------------------

:ref:\`float\<class_float\>\` **page** = `0.0`{.docutils .literal}
:ref:\`🔗\<class_Range_property_page\>\`

- \|void\| **set_page**(value: :ref:\`float\<class_float\>\`)
- :ref:\`float\<class_float\>\` **get_page**()

Page size. Used mainly for :ref:\`ScrollBar\<class_ScrollBar\>\`. A
:ref:\`ScrollBar\<class_ScrollBar\>\`\'s grabber length is the
:ref:\`ScrollBar\<class_ScrollBar\>\`\'s size multiplied by
:ref:\`page\<class_Range_property_page\>\` over the difference between
:ref:\`min_value\<class_Range_property_min_value\>\` and
:ref:\`max_value\<class_Range_property_max_value\>\`.

------------------------------------------------------------------------

:ref:\`float\<class_float\>\` **ratio**
:ref:\`🔗\<class_Range_property_ratio\>\`

- \|void\| **set_as_ratio**(value: :ref:\`float\<class_float\>\`)
- :ref:\`float\<class_float\>\` **get_as_ratio**()

The value mapped between 0 and 1.

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **rounded** = `false`{.docutils .literal}
:ref:\`🔗\<class_Range_property_rounded\>\`

- \|void\| **set_use_rounded_values**(value:
  :ref:\`bool\<class_bool\>\`)
- :ref:\`bool\<class_bool\>\` **is_using_rounded_values**()

If `true`{.docutils .literal},
:ref:\`value\<class_Range_property_value\>\` will always be rounded to
the nearest integer.

------------------------------------------------------------------------

:ref:\`float\<class_float\>\` **step** = `0.01`{.docutils .literal}
:ref:\`🔗\<class_Range_property_step\>\`

- \|void\| **set_step**(value: :ref:\`float\<class_float\>\`)
- :ref:\`float\<class_float\>\` **get_step**()

If greater than `0.0`{.docutils .literal},
:ref:\`value\<class_Range_property_value\>\` will always be rounded to a
multiple of this property\'s value above
:ref:\`min_value\<class_Range_property_min_value\>\`. For example, if
:ref:\`min_value\<class_Range_property_min_value\>\` is `0.1`{.docutils
.literal} and step is `0.2`{.docutils .literal}, then
:ref:\`value\<class_Range_property_value\>\` is limited to
`0.1`{.docutils .literal}, `0.3`{.docutils .literal}, `0.5`{.docutils
.literal}, and so on. If
:ref:\`rounded\<class_Range_property_rounded\>\` is also
`true`{.docutils .literal}, :ref:\`value\<class_Range_property_value\>\`
will first be rounded to a multiple of this property\'s value, then
rounded to the nearest integer.

------------------------------------------------------------------------

:ref:\`float\<class_float\>\` **value** = `0.0`{.docutils .literal}
:ref:\`🔗\<class_Range_property_value\>\`

- \|void\| **set_value**(value: :ref:\`float\<class_float\>\`)
- :ref:\`float\<class_float\>\` **get_value**()

Range\'s current value. Changing this property (even via code) will
trigger :ref:\`value_changed\<class_Range_signal_value_changed\>\`
signal. Use
:ref:\`set_value_no_signal()\<class_Range_method_set_value_no_signal\>\`
if you want to avoid it.
:::

------------------------------------------------------------------------

::: {#method-descriptions .classref-descriptions-group .section}
## Method Descriptions

\|void\| **_value_changed**(new_value: :ref:\`float\<class_float\>\`)
\|virtual\| :ref:\`🔗\<class_Range_private_method__value_changed\>\`

Called when the **Range**\'s value is changed (following the same
conditions as
:ref:\`value_changed\<class_Range_signal_value_changed\>\`).

------------------------------------------------------------------------

\|void\| **set_value_no_signal**(value: :ref:\`float\<class_float\>\`)
:ref:\`🔗\<class_Range_method_set_value_no_signal\>\`

Sets the **Range**\'s current value to the specified `value`{.docutils
.literal}, without emitting the
:ref:\`value_changed\<class_Range_signal_value_changed\>\` signal.

------------------------------------------------------------------------

\|void\| **share**(with: :ref:\`Node\<class_Node\>\`)
:ref:\`🔗\<class_Range_method_share\>\`

Binds two **Range**s together along with any ranges previously grouped
with either of them. When any of range\'s member variables change, it
will share the new value with all other ranges in its group.

------------------------------------------------------------------------

\|void\| **unshare**() :ref:\`🔗\<class_Range_method_unshare\>\`

Stops the **Range** from sharing its member variables with any other.
:::
:::::::::
::::::::::
