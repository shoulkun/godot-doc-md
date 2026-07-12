:::::::: document
  ------------- ------
  github_url:   hide
  ------------- ------

::::::: {#classdb .section}
[]{#class-classdb}

# ClassDB

**Inherits:** :ref:\`Object\<class_Object\>\`

A class information repository.

::: {#description .classref-introduction-group .section}
## Description

Provides access to metadata stored for every available engine class.

**Note:** Script-defined classes with `class_name`{.docutils .literal}
are not part of **ClassDB**, so they will not return reflection data
such as a method or property list. However,
:ref:\`GDExtension\<class_GDExtension\>\`-defined classes *are* part of
**ClassDB**, so they will return reflection data.
:::

::: {#methods .classref-reftable-group .section}
## Methods

  -------------------------------------------------------------------------- ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------
  :ref:\`bool\<class_bool\>\`                                                :ref:\`can_instantiate\<class_ClassDB_method_can_instantiate\>\`(class: :ref:\`StringName\<class_StringName\>\`) \|const\|
  :ref:\`Variant\<class_Variant\>\`                                          :ref:\`class_call_static\<class_ClassDB_method_class_call_static\>\`(class: :ref:\`StringName\<class_StringName\>\`, method: :ref:\`StringName\<class_StringName\>\`, \...) \|vararg\|
  :ref:\`bool\<class_bool\>\`                                                :ref:\`class_exists\<class_ClassDB_method_class_exists\>\`(class: :ref:\`StringName\<class_StringName\>\`) \|const\|
  :ref:\`APIType\<enum_ClassDB_APIType\>\`                                   :ref:\`class_get_api_type\<class_ClassDB_method_class_get_api_type\>\`(class: :ref:\`StringName\<class_StringName\>\`) \|const\|
  :ref:\`PackedStringArray\<class_PackedStringArray\>\`                      :ref:\`class_get_enum_constants\<class_ClassDB_method_class_get_enum_constants\>\`(class: :ref:\`StringName\<class_StringName\>\`, enum: :ref:\`StringName\<class_StringName\>\`, no_inheritance: :ref:\`bool\<class_bool\>\` = false) \|const\|
  :ref:\`PackedStringArray\<class_PackedStringArray\>\`                      :ref:\`class_get_enum_list\<class_ClassDB_method_class_get_enum_list\>\`(class: :ref:\`StringName\<class_StringName\>\`, no_inheritance: :ref:\`bool\<class_bool\>\` = false) \|const\|
  :ref:\`int\<class_int\>\`                                                  :ref:\`class_get_integer_constant\<class_ClassDB_method_class_get_integer_constant\>\`(class: :ref:\`StringName\<class_StringName\>\`, name: :ref:\`StringName\<class_StringName\>\`) \|const\|
  :ref:\`StringName\<class_StringName\>\`                                    :ref:\`class_get_integer_constant_enum\<class_ClassDB_method_class_get_integer_constant_enum\>\`(class: :ref:\`StringName\<class_StringName\>\`, name: :ref:\`StringName\<class_StringName\>\`, no_inheritance: :ref:\`bool\<class_bool\>\` = false) \|const\|
  :ref:\`PackedStringArray\<class_PackedStringArray\>\`                      :ref:\`class_get_integer_constant_list\<class_ClassDB_method_class_get_integer_constant_list\>\`(class: :ref:\`StringName\<class_StringName\>\`, no_inheritance: :ref:\`bool\<class_bool\>\` = false) \|const\|
  :ref:\`int\<class_int\>\`                                                  :ref:\`class_get_method_argument_count\<class_ClassDB_method_class_get_method_argument_count\>\`(class: :ref:\`StringName\<class_StringName\>\`, method: :ref:\`StringName\<class_StringName\>\`, no_inheritance: :ref:\`bool\<class_bool\>\` = false) \|const\|
  :ref:\`Array\<class_Array\>\`\[:ref:\`Dictionary\<class_Dictionary\>\`\]   :ref:\`class_get_method_list\<class_ClassDB_method_class_get_method_list\>\`(class: :ref:\`StringName\<class_StringName\>\`, no_inheritance: :ref:\`bool\<class_bool\>\` = false) \|const\|
  :ref:\`Variant\<class_Variant\>\`                                          :ref:\`class_get_property\<class_ClassDB_method_class_get_property\>\`(object: :ref:\`Object\<class_Object\>\`, property: :ref:\`StringName\<class_StringName\>\`) \|const\|
  :ref:\`Variant\<class_Variant\>\`                                          :ref:\`class_get_property_default_value\<class_ClassDB_method_class_get_property_default_value\>\`(class: :ref:\`StringName\<class_StringName\>\`, property: :ref:\`StringName\<class_StringName\>\`) \|const\|
  :ref:\`StringName\<class_StringName\>\`                                    :ref:\`class_get_property_getter\<class_ClassDB_method_class_get_property_getter\>\`(class: :ref:\`StringName\<class_StringName\>\`, property: :ref:\`StringName\<class_StringName\>\`)
  :ref:\`Array\<class_Array\>\`\[:ref:\`Dictionary\<class_Dictionary\>\`\]   :ref:\`class_get_property_list\<class_ClassDB_method_class_get_property_list\>\`(class: :ref:\`StringName\<class_StringName\>\`, no_inheritance: :ref:\`bool\<class_bool\>\` = false) \|const\|
  :ref:\`StringName\<class_StringName\>\`                                    :ref:\`class_get_property_setter\<class_ClassDB_method_class_get_property_setter\>\`(class: :ref:\`StringName\<class_StringName\>\`, property: :ref:\`StringName\<class_StringName\>\`)
  :ref:\`Dictionary\<class_Dictionary\>\`                                    :ref:\`class_get_signal\<class_ClassDB_method_class_get_signal\>\`(class: :ref:\`StringName\<class_StringName\>\`, signal: :ref:\`StringName\<class_StringName\>\`) \|const\|
  :ref:\`Array\<class_Array\>\`\[:ref:\`Dictionary\<class_Dictionary\>\`\]   :ref:\`class_get_signal_list\<class_ClassDB_method_class_get_signal_list\>\`(class: :ref:\`StringName\<class_StringName\>\`, no_inheritance: :ref:\`bool\<class_bool\>\` = false) \|const\|
  :ref:\`bool\<class_bool\>\`                                                :ref:\`class_has_enum\<class_ClassDB_method_class_has_enum\>\`(class: :ref:\`StringName\<class_StringName\>\`, name: :ref:\`StringName\<class_StringName\>\`, no_inheritance: :ref:\`bool\<class_bool\>\` = false) \|const\|
  :ref:\`bool\<class_bool\>\`                                                :ref:\`class_has_integer_constant\<class_ClassDB_method_class_has_integer_constant\>\`(class: :ref:\`StringName\<class_StringName\>\`, name: :ref:\`StringName\<class_StringName\>\`) \|const\|
  :ref:\`bool\<class_bool\>\`                                                :ref:\`class_has_method\<class_ClassDB_method_class_has_method\>\`(class: :ref:\`StringName\<class_StringName\>\`, method: :ref:\`StringName\<class_StringName\>\`, no_inheritance: :ref:\`bool\<class_bool\>\` = false) \|const\|
  :ref:\`bool\<class_bool\>\`                                                :ref:\`class_has_signal\<class_ClassDB_method_class_has_signal\>\`(class: :ref:\`StringName\<class_StringName\>\`, signal: :ref:\`StringName\<class_StringName\>\`) \|const\|
  :ref:\`Error\<enum_@GlobalScope_Error\>\`                                 :ref:\`class_set_property\<class_ClassDB_method_class_set_property\>\`(object: :ref:\`Object\<class_Object\>\`, property: :ref:\`StringName\<class_StringName\>\`, value: :ref:\`Variant\<class_Variant\>\`) \|const\|
  :ref:\`PackedStringArray\<class_PackedStringArray\>\`                      :ref:\`get_class_list\<class_ClassDB_method_get_class_list\>\`() \|const\|
  :ref:\`PackedStringArray\<class_PackedStringArray\>\`                      :ref:\`get_inheriters_from_class\<class_ClassDB_method_get_inheriters_from_class\>\`(class: :ref:\`StringName\<class_StringName\>\`) \|const\|
  :ref:\`StringName\<class_StringName\>\`                                    :ref:\`get_parent_class\<class_ClassDB_method_get_parent_class\>\`(class: :ref:\`StringName\<class_StringName\>\`) \|const\|
  :ref:\`Variant\<class_Variant\>\`                                          :ref:\`instantiate\<class_ClassDB_method_instantiate\>\`(class: :ref:\`StringName\<class_StringName\>\`) \|const\|
  :ref:\`bool\<class_bool\>\`                                                :ref:\`is_class_enabled\<class_ClassDB_method_is_class_enabled\>\`(class: :ref:\`StringName\<class_StringName\>\`) \|const\|
  :ref:\`bool\<class_bool\>\`                                                :ref:\`is_class_enum_bitfield\<class_ClassDB_method_is_class_enum_bitfield\>\`(class: :ref:\`StringName\<class_StringName\>\`, enum: :ref:\`StringName\<class_StringName\>\`, no_inheritance: :ref:\`bool\<class_bool\>\` = false) \|const\|
  :ref:\`bool\<class_bool\>\`                                                :ref:\`is_parent_class\<class_ClassDB_method_is_parent_class\>\`(class: :ref:\`StringName\<class_StringName\>\`, inherits: :ref:\`StringName\<class_StringName\>\`) \|const\|
  -------------------------------------------------------------------------- ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------
:::

------------------------------------------------------------------------

::: {#enumerations .classref-descriptions-group .section}
## Enumerations

enum **APIType**: :ref:\`🔗\<enum_ClassDB_APIType\>\`

:ref:\`APIType\<enum_ClassDB_APIType\>\` **API_CORE** = `0`{.docutils
.literal}

Native Core class type.

:ref:\`APIType\<enum_ClassDB_APIType\>\` **API_EDITOR** = `1`{.docutils
.literal}

Native Editor class type.

:ref:\`APIType\<enum_ClassDB_APIType\>\` **API_EXTENSION** =
`2`{.docutils .literal}

GDExtension class type.

:ref:\`APIType\<enum_ClassDB_APIType\>\` **API_EDITOR_EXTENSION** =
`3`{.docutils .literal}

GDExtension Editor class type.

:ref:\`APIType\<enum_ClassDB_APIType\>\` **API_NONE** = `4`{.docutils
.literal}

Unknown class type.
:::

------------------------------------------------------------------------

::: {#method-descriptions .classref-descriptions-group .section}
## Method Descriptions

:ref:\`bool\<class_bool\>\` **can_instantiate**(class:
:ref:\`StringName\<class_StringName\>\`) \|const\|
:ref:\`🔗\<class_ClassDB_method_can_instantiate\>\`

Returns `true`{.docutils .literal} if objects can be instantiated from
the specified `class`{.docutils .literal}, otherwise returns
`false`{.docutils .literal}.

------------------------------------------------------------------------

:ref:\`Variant\<class_Variant\>\` **class_call_static**(class:
:ref:\`StringName\<class_StringName\>\`, method:
:ref:\`StringName\<class_StringName\>\`, \...) \|vararg\|
:ref:\`🔗\<class_ClassDB_method_class_call_static\>\`

Calls a static method on a class.

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **class_exists**(class:
:ref:\`StringName\<class_StringName\>\`) \|const\|
:ref:\`🔗\<class_ClassDB_method_class_exists\>\`

Returns whether the specified `class`{.docutils .literal} is available
or not.

------------------------------------------------------------------------

:ref:\`APIType\<enum_ClassDB_APIType\>\` **class_get_api_type**(class:
:ref:\`StringName\<class_StringName\>\`) \|const\|
:ref:\`🔗\<class_ClassDB_method_class_get_api_type\>\`

Returns the API type of the specified `class`{.docutils .literal}.

------------------------------------------------------------------------

:ref:\`PackedStringArray\<class_PackedStringArray\>\`
**class_get_enum_constants**(class:
:ref:\`StringName\<class_StringName\>\`, enum:
:ref:\`StringName\<class_StringName\>\`, no_inheritance:
:ref:\`bool\<class_bool\>\` = false) \|const\|
:ref:\`🔗\<class_ClassDB_method_class_get_enum_constants\>\`

Returns an array with all the keys in `enum`{.docutils .literal} of
`class`{.docutils .literal} or its ancestry.

------------------------------------------------------------------------

:ref:\`PackedStringArray\<class_PackedStringArray\>\`
**class_get_enum_list**(class: :ref:\`StringName\<class_StringName\>\`,
no_inheritance: :ref:\`bool\<class_bool\>\` = false) \|const\|
:ref:\`🔗\<class_ClassDB_method_class_get_enum_list\>\`

Returns an array with all the enums of `class`{.docutils .literal} or
its ancestry.

------------------------------------------------------------------------

:ref:\`int\<class_int\>\` **class_get_integer_constant**(class:
:ref:\`StringName\<class_StringName\>\`, name:
:ref:\`StringName\<class_StringName\>\`) \|const\|
:ref:\`🔗\<class_ClassDB_method_class_get_integer_constant\>\`

Returns the value of the integer constant `name`{.docutils .literal} of
`class`{.docutils .literal} or its ancestry. Always returns 0 when the
constant could not be found.

------------------------------------------------------------------------

:ref:\`StringName\<class_StringName\>\`
**class_get_integer_constant_enum**(class:
:ref:\`StringName\<class_StringName\>\`, name:
:ref:\`StringName\<class_StringName\>\`, no_inheritance:
:ref:\`bool\<class_bool\>\` = false) \|const\|
:ref:\`🔗\<class_ClassDB_method_class_get_integer_constant_enum\>\`

Returns which enum the integer constant `name`{.docutils .literal} of
`class`{.docutils .literal} or its ancestry belongs to.

------------------------------------------------------------------------

:ref:\`PackedStringArray\<class_PackedStringArray\>\`
**class_get_integer_constant_list**(class:
:ref:\`StringName\<class_StringName\>\`, no_inheritance:
:ref:\`bool\<class_bool\>\` = false) \|const\|
:ref:\`🔗\<class_ClassDB_method_class_get_integer_constant_list\>\`

Returns an array with the names all the integer constants of
`class`{.docutils .literal} or its ancestry.

------------------------------------------------------------------------

:ref:\`int\<class_int\>\` **class_get_method_argument_count**(class:
:ref:\`StringName\<class_StringName\>\`, method:
:ref:\`StringName\<class_StringName\>\`, no_inheritance:
:ref:\`bool\<class_bool\>\` = false) \|const\|
:ref:\`🔗\<class_ClassDB_method_class_get_method_argument_count\>\`

Returns the number of arguments of the method `method`{.docutils
.literal} of `class`{.docutils .literal} or its ancestry if
`no_inheritance`{.docutils .literal} is `false`{.docutils .literal}.

------------------------------------------------------------------------

:ref:\`Array\<class_Array\>\`\[:ref:\`Dictionary\<class_Dictionary\>\`\]
**class_get_method_list**(class:
:ref:\`StringName\<class_StringName\>\`, no_inheritance:
:ref:\`bool\<class_bool\>\` = false) \|const\|
:ref:\`🔗\<class_ClassDB_method_class_get_method_list\>\`

Returns an array with all the methods of `class`{.docutils .literal} or
its ancestry if `no_inheritance`{.docutils .literal} is
`false`{.docutils .literal}. Every element of the array is a
:ref:\`Dictionary\<class_Dictionary\>\` with the following keys:
`args`{.docutils .literal}, `default_args`{.docutils .literal},
`flags`{.docutils .literal}, `id`{.docutils .literal}, `name`{.docutils
.literal},
`return: (class_name, hint, hint_string, name, type, usage)`{.docutils
.literal}.

**Note:** In exported release builds the debug info is not available, so
the returned dictionaries will contain only method names.

------------------------------------------------------------------------

:ref:\`Variant\<class_Variant\>\` **class_get_property**(object:
:ref:\`Object\<class_Object\>\`, property:
:ref:\`StringName\<class_StringName\>\`) \|const\|
:ref:\`🔗\<class_ClassDB_method_class_get_property\>\`

Returns the value of `property`{.docutils .literal} of
`object`{.docutils .literal} or its ancestry.

------------------------------------------------------------------------

:ref:\`Variant\<class_Variant\>\`
**class_get_property_default_value**(class:
:ref:\`StringName\<class_StringName\>\`, property:
:ref:\`StringName\<class_StringName\>\`) \|const\|
:ref:\`🔗\<class_ClassDB_method_class_get_property_default_value\>\`

Returns the default value of `property`{.docutils .literal} of
`class`{.docutils .literal} or its ancestor classes.

------------------------------------------------------------------------

:ref:\`StringName\<class_StringName\>\`
**class_get_property_getter**(class:
:ref:\`StringName\<class_StringName\>\`, property:
:ref:\`StringName\<class_StringName\>\`)
:ref:\`🔗\<class_ClassDB_method_class_get_property_getter\>\`

Returns the getter method name of `property`{.docutils .literal} of
`class`{.docutils .literal}.

------------------------------------------------------------------------

:ref:\`Array\<class_Array\>\`\[:ref:\`Dictionary\<class_Dictionary\>\`\]
**class_get_property_list**(class:
:ref:\`StringName\<class_StringName\>\`, no_inheritance:
:ref:\`bool\<class_bool\>\` = false) \|const\|
:ref:\`🔗\<class_ClassDB_method_class_get_property_list\>\`

Returns an array with all the properties of `class`{.docutils .literal}
or its ancestry if `no_inheritance`{.docutils .literal} is
`false`{.docutils .literal}.

------------------------------------------------------------------------

:ref:\`StringName\<class_StringName\>\`
**class_get_property_setter**(class:
:ref:\`StringName\<class_StringName\>\`, property:
:ref:\`StringName\<class_StringName\>\`)
:ref:\`🔗\<class_ClassDB_method_class_get_property_setter\>\`

Returns the setter method name of `property`{.docutils .literal} of
`class`{.docutils .literal}.

------------------------------------------------------------------------

:ref:\`Dictionary\<class_Dictionary\>\` **class_get_signal**(class:
:ref:\`StringName\<class_StringName\>\`, signal:
:ref:\`StringName\<class_StringName\>\`) \|const\|
:ref:\`🔗\<class_ClassDB_method_class_get_signal\>\`

Returns the `signal`{.docutils .literal} data of `class`{.docutils
.literal} or its ancestry. The returned value is a
:ref:\`Dictionary\<class_Dictionary\>\` with the following keys:
`args`{.docutils .literal}, `default_args`{.docutils .literal},
`flags`{.docutils .literal}, `id`{.docutils .literal}, `name`{.docutils
.literal},
`return: (class_name, hint, hint_string, name, type, usage)`{.docutils
.literal}.

------------------------------------------------------------------------

:ref:\`Array\<class_Array\>\`\[:ref:\`Dictionary\<class_Dictionary\>\`\]
**class_get_signal_list**(class:
:ref:\`StringName\<class_StringName\>\`, no_inheritance:
:ref:\`bool\<class_bool\>\` = false) \|const\|
:ref:\`🔗\<class_ClassDB_method_class_get_signal_list\>\`

Returns an array with all the signals of `class`{.docutils .literal} or
its ancestry if `no_inheritance`{.docutils .literal} is
`false`{.docutils .literal}. Every element of the array is a
:ref:\`Dictionary\<class_Dictionary\>\` as described in
:ref:\`class_get_signal()\<class_ClassDB_method_class_get_signal\>\`.

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **class_has_enum**(class:
:ref:\`StringName\<class_StringName\>\`, name:
:ref:\`StringName\<class_StringName\>\`, no_inheritance:
:ref:\`bool\<class_bool\>\` = false) \|const\|
:ref:\`🔗\<class_ClassDB_method_class_has_enum\>\`

Returns whether `class`{.docutils .literal} or its ancestry has an enum
called `name`{.docutils .literal} or not.

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **class_has_integer_constant**(class:
:ref:\`StringName\<class_StringName\>\`, name:
:ref:\`StringName\<class_StringName\>\`) \|const\|
:ref:\`🔗\<class_ClassDB_method_class_has_integer_constant\>\`

Returns whether `class`{.docutils .literal} or its ancestry has an
integer constant called `name`{.docutils .literal} or not.

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **class_has_method**(class:
:ref:\`StringName\<class_StringName\>\`, method:
:ref:\`StringName\<class_StringName\>\`, no_inheritance:
:ref:\`bool\<class_bool\>\` = false) \|const\|
:ref:\`🔗\<class_ClassDB_method_class_has_method\>\`

Returns whether `class`{.docutils .literal} (or its ancestry if
`no_inheritance`{.docutils .literal} is `false`{.docutils .literal}) has
a method called `method`{.docutils .literal} or not.

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **class_has_signal**(class:
:ref:\`StringName\<class_StringName\>\`, signal:
:ref:\`StringName\<class_StringName\>\`) \|const\|
:ref:\`🔗\<class_ClassDB_method_class_has_signal\>\`

Returns whether `class`{.docutils .literal} or its ancestry has a signal
called `signal`{.docutils .literal} or not.

------------------------------------------------------------------------

:ref:\`Error\<enum_@GlobalScope_Error\>\`
**class_set_property**(object: :ref:\`Object\<class_Object\>\`,
property: :ref:\`StringName\<class_StringName\>\`, value:
:ref:\`Variant\<class_Variant\>\`) \|const\|
:ref:\`🔗\<class_ClassDB_method_class_set_property\>\`

Sets `property`{.docutils .literal} value of `object`{.docutils
.literal} to `value`{.docutils .literal}.

------------------------------------------------------------------------

:ref:\`PackedStringArray\<class_PackedStringArray\>\`
**get_class_list**() \|const\|
:ref:\`🔗\<class_ClassDB_method_get_class_list\>\`

Returns the names of all engine classes available.

**Note:** Script-defined classes with `class_name`{.docutils .literal}
are not included in this list. Use
:ref:\`ProjectSettings.get_global_class_list()\<class_ProjectSettings_method_get_global_class_list\>\`
to get a list of script-defined classes instead.

------------------------------------------------------------------------

:ref:\`PackedStringArray\<class_PackedStringArray\>\`
**get_inheriters_from_class**(class:
:ref:\`StringName\<class_StringName\>\`) \|const\|
:ref:\`🔗\<class_ClassDB_method_get_inheriters_from_class\>\`

Returns the names of all engine classes that directly or indirectly
inherit from `class`{.docutils .literal}.

------------------------------------------------------------------------

:ref:\`StringName\<class_StringName\>\` **get_parent_class**(class:
:ref:\`StringName\<class_StringName\>\`) \|const\|
:ref:\`🔗\<class_ClassDB_method_get_parent_class\>\`

Returns the parent class of `class`{.docutils .literal}.

------------------------------------------------------------------------

:ref:\`Variant\<class_Variant\>\` **instantiate**(class:
:ref:\`StringName\<class_StringName\>\`) \|const\|
:ref:\`🔗\<class_ClassDB_method_instantiate\>\`

Creates an instance of `class`{.docutils .literal}.

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **is_class_enabled**(class:
:ref:\`StringName\<class_StringName\>\`) \|const\|
:ref:\`🔗\<class_ClassDB_method_is_class_enabled\>\`

Returns whether this `class`{.docutils .literal} is enabled or not.

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **is_class_enum_bitfield**(class:
:ref:\`StringName\<class_StringName\>\`, enum:
:ref:\`StringName\<class_StringName\>\`, no_inheritance:
:ref:\`bool\<class_bool\>\` = false) \|const\|
:ref:\`🔗\<class_ClassDB_method_is_class_enum_bitfield\>\`

Returns whether `class`{.docutils .literal} (or its ancestor classes if
`no_inheritance`{.docutils .literal} is `false`{.docutils .literal}) has
an enum called `enum`{.docutils .literal} that is a bitfield.

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **is_parent_class**(class:
:ref:\`StringName\<class_StringName\>\`, inherits:
:ref:\`StringName\<class_StringName\>\`) \|const\|
:ref:\`🔗\<class_ClassDB_method_is_parent_class\>\`

Returns whether `inherits`{.docutils .literal} is an ancestor of
`class`{.docutils .literal} or not.
:::
:::::::
::::::::
