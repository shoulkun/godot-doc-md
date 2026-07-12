::::::::::::: document
  ------------- ------
  github_url:   hide
  ------------- ------

:::::::::::: {#dictionary .section}
[]{#class-dictionary}

# Dictionary

A built-in data structure that holds key-value pairs.

:::: {#description .classref-introduction-group .section}
## Description

Dictionaries are associative containers that contain values referenced
by unique keys. Dictionaries will preserve the insertion order when
adding new entries. In other programming languages, this data structure
is often referred to as a hash map or an associative array.

You can define a dictionary by placing a comma-separated list of
`key: value`{.docutils .literal} pairs inside curly braces
`{}`{.docutils .literal}.

Creating a dictionary:

You can access a dictionary\'s value by referencing its corresponding
key. In the above example, [`points_dict["White"]`{.docutils
.literal}]{.pre} will return `50`{.docutils .literal}. You can also
write `points_dict.White`{.docutils .literal}, which is equivalent.
However, you\'ll have to use the bracket syntax if the key you\'re
accessing the dictionary with isn\'t a fixed string (such as a number or
variable).

In the above code, `points`{.docutils .literal} will be assigned the
value that is paired with the appropriate color selected in
`my_color`{.docutils .literal}.

Dictionaries can contain more complex data:

To add a key to an existing dictionary, access it like an existing key
and assign to it:

Finally, untyped dictionaries can contain different types of keys and
values in the same dictionary:

The keys of a dictionary can be iterated with the `for`{.docutils
.literal} keyword:

To enforce a certain type for keys and values, you can create a *typed
dictionary*. Typed dictionaries can only contain keys and values of the
given types, or that inherit from the given classes:

**Note:** Dictionaries are always passed by reference. To get a copy of
a dictionary which can be modified independently of the original
dictionary, use
:ref:\`duplicate()\<class_Dictionary_method_duplicate\>\`.

**Note:** Erasing elements while iterating over dictionaries is **not**
supported and will result in unpredictable behavior.

::: {.admonition .note}
Note

There are notable differences when using this API with C#. See
:ref:\`doc_c_sharp_differences\` for more information.
:::
::::

::: {#tutorials .classref-introduction-group .section}
## Tutorials

- [GDScript basics:
  Dictionary](../tutorials/scripting/gdscript/gdscript_basics.html#dictionary){.reference
  .external}
- [3D Voxel
  Demo](https://godotengine.org/asset-library/asset/2755){.reference
  .external}
- [Operating System Testing
  Demo](https://godotengine.org/asset-library/asset/2789){.reference
  .external}
:::

::: {#constructors .classref-reftable-group .section}
## Constructors

  ----------------------------------------- ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------
  :ref:\`Dictionary\<class_Dictionary\>\`   :ref:\`Dictionary\<class_Dictionary_constructor_Dictionary\>\`()
  :ref:\`Dictionary\<class_Dictionary\>\`   :ref:\`Dictionary\<class_Dictionary_constructor_Dictionary\>\`(base: :ref:\`Dictionary\<class_Dictionary\>\`, key_type: :ref:\`int\<class_int\>\`, key_class_name: :ref:\`StringName\<class_StringName\>\`, key_script: :ref:\`Variant\<class_Variant\>\`, value_type: :ref:\`int\<class_int\>\`, value_class_name: :ref:\`StringName\<class_StringName\>\`, value_script: :ref:\`Variant\<class_Variant\>\`)
  :ref:\`Dictionary\<class_Dictionary\>\`   :ref:\`Dictionary\<class_Dictionary_constructor_Dictionary\>\`(from: :ref:\`Dictionary\<class_Dictionary\>\`)
  ----------------------------------------- ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------
:::

::: {#methods .classref-reftable-group .section}
## Methods

  ----------------------------------------- --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------
  \|void\|                                  :ref:\`assign\<class_Dictionary_method_assign\>\`(dictionary: :ref:\`Dictionary\<class_Dictionary\>\`)
  \|void\|                                  :ref:\`clear\<class_Dictionary_method_clear\>\`()
  :ref:\`Dictionary\<class_Dictionary\>\`   :ref:\`duplicate\<class_Dictionary_method_duplicate\>\`(deep: :ref:\`bool\<class_bool\>\` = false) \|const\|
  :ref:\`Dictionary\<class_Dictionary\>\`   :ref:\`duplicate_deep\<class_Dictionary_method_duplicate_deep\>\`(deep_subresources_mode: :ref:\`int\<class_int\>\` = 1) \|const\|
  :ref:\`bool\<class_bool\>\`               :ref:\`erase\<class_Dictionary_method_erase\>\`(key: :ref:\`Variant\<class_Variant\>\`)
  :ref:\`Variant\<class_Variant\>\`         :ref:\`find_key\<class_Dictionary_method_find_key\>\`(value: :ref:\`Variant\<class_Variant\>\`) \|const\|
  :ref:\`Variant\<class_Variant\>\`         :ref:\`get\<class_Dictionary_method_get\>\`(key: :ref:\`Variant\<class_Variant\>\`, default: :ref:\`Variant\<class_Variant\>\` = null) \|const\|
  :ref:\`Variant\<class_Variant\>\`         :ref:\`get_or_add\<class_Dictionary_method_get_or_add\>\`(key: :ref:\`Variant\<class_Variant\>\`, default: :ref:\`Variant\<class_Variant\>\` = null)
  :ref:\`int\<class_int\>\`                 :ref:\`get_typed_key_builtin\<class_Dictionary_method_get_typed_key_builtin\>\`() \|const\|
  :ref:\`StringName\<class_StringName\>\`   :ref:\`get_typed_key_class_name\<class_Dictionary_method_get_typed_key_class_name\>\`() \|const\|
  :ref:\`Variant\<class_Variant\>\`         :ref:\`get_typed_key_script\<class_Dictionary_method_get_typed_key_script\>\`() \|const\|
  :ref:\`int\<class_int\>\`                 :ref:\`get_typed_value_builtin\<class_Dictionary_method_get_typed_value_builtin\>\`() \|const\|
  :ref:\`StringName\<class_StringName\>\`   :ref:\`get_typed_value_class_name\<class_Dictionary_method_get_typed_value_class_name\>\`() \|const\|
  :ref:\`Variant\<class_Variant\>\`         :ref:\`get_typed_value_script\<class_Dictionary_method_get_typed_value_script\>\`() \|const\|
  :ref:\`bool\<class_bool\>\`               :ref:\`has\<class_Dictionary_method_has\>\`(key: :ref:\`Variant\<class_Variant\>\`) \|const\|
  :ref:\`bool\<class_bool\>\`               :ref:\`has_all\<class_Dictionary_method_has_all\>\`(keys: :ref:\`Array\<class_Array\>\`) \|const\|
  :ref:\`int\<class_int\>\`                 :ref:\`hash\<class_Dictionary_method_hash\>\`() \|const\|
  :ref:\`bool\<class_bool\>\`               :ref:\`is_empty\<class_Dictionary_method_is_empty\>\`() \|const\|
  :ref:\`bool\<class_bool\>\`               :ref:\`is_read_only\<class_Dictionary_method_is_read_only\>\`() \|const\|
  :ref:\`bool\<class_bool\>\`               :ref:\`is_same_typed\<class_Dictionary_method_is_same_typed\>\`(dictionary: :ref:\`Dictionary\<class_Dictionary\>\`) \|const\|
  :ref:\`bool\<class_bool\>\`               :ref:\`is_same_typed_key\<class_Dictionary_method_is_same_typed_key\>\`(dictionary: :ref:\`Dictionary\<class_Dictionary\>\`) \|const\|
  :ref:\`bool\<class_bool\>\`               :ref:\`is_same_typed_value\<class_Dictionary_method_is_same_typed_value\>\`(dictionary: :ref:\`Dictionary\<class_Dictionary\>\`) \|const\|
  :ref:\`bool\<class_bool\>\`               :ref:\`is_typed\<class_Dictionary_method_is_typed\>\`() \|const\|
  :ref:\`bool\<class_bool\>\`               :ref:\`is_typed_key\<class_Dictionary_method_is_typed_key\>\`() \|const\|
  :ref:\`bool\<class_bool\>\`               :ref:\`is_typed_value\<class_Dictionary_method_is_typed_value\>\`() \|const\|
  :ref:\`Array\<class_Array\>\`             :ref:\`keys\<class_Dictionary_method_keys\>\`() \|const\|
  \|void\|                                  :ref:\`make_read_only\<class_Dictionary_method_make_read_only\>\`()
  \|void\|                                  :ref:\`merge\<class_Dictionary_method_merge\>\`(dictionary: :ref:\`Dictionary\<class_Dictionary\>\`, overwrite: :ref:\`bool\<class_bool\>\` = false)
  :ref:\`Dictionary\<class_Dictionary\>\`   :ref:\`merged\<class_Dictionary_method_merged\>\`(dictionary: :ref:\`Dictionary\<class_Dictionary\>\`, overwrite: :ref:\`bool\<class_bool\>\` = false) \|const\|
  :ref:\`bool\<class_bool\>\`               :ref:\`recursive_equal\<class_Dictionary_method_recursive_equal\>\`(dictionary: :ref:\`Dictionary\<class_Dictionary\>\`, recursion_count: :ref:\`int\<class_int\>\`) \|const\|
  :ref:\`bool\<class_bool\>\`               :ref:\`set\<class_Dictionary_method_set\>\`(key: :ref:\`Variant\<class_Variant\>\`, value: :ref:\`Variant\<class_Variant\>\`)
  :ref:\`int\<class_int\>\`                 :ref:\`size\<class_Dictionary_method_size\>\`() \|const\|
  \|void\|                                  :ref:\`sort\<class_Dictionary_method_sort\>\`()
  :ref:\`Array\<class_Array\>\`             :ref:\`values\<class_Dictionary_method_values\>\`() \|const\|
  ----------------------------------------- --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------
:::

::: {#operators .classref-reftable-group .section}
## Operators

  ----------------------------------- ------------------------------------------------------------------------------------------------------------------
  :ref:\`bool\<class_bool\>\`         :ref:\`operator !=\<class_Dictionary_operator_neq_Dictionary\>\`(right: :ref:\`Dictionary\<class_Dictionary\>\`)
  :ref:\`bool\<class_bool\>\`         :ref:\`operator ==\<class_Dictionary_operator_eq_Dictionary\>\`(right: :ref:\`Dictionary\<class_Dictionary\>\`)
  :ref:\`Variant\<class_Variant\>\`   :ref:\`operator \[\]\<class_Dictionary_operator_idx_Variant\>\`(key: :ref:\`Variant\<class_Variant\>\`)
  ----------------------------------- ------------------------------------------------------------------------------------------------------------------
:::

------------------------------------------------------------------------

::: {#constructor-descriptions .classref-descriptions-group .section}
## Constructor Descriptions

:ref:\`Dictionary\<class_Dictionary\>\` **Dictionary**()
:ref:\`🔗\<class_Dictionary_constructor_Dictionary\>\`

Constructs an empty **Dictionary**.

------------------------------------------------------------------------

:ref:\`Dictionary\<class_Dictionary\>\` **Dictionary**(base:
:ref:\`Dictionary\<class_Dictionary\>\`, key_type:
:ref:\`int\<class_int\>\`, key_class_name:
:ref:\`StringName\<class_StringName\>\`, key_script:
:ref:\`Variant\<class_Variant\>\`, value_type:
:ref:\`int\<class_int\>\`, value_class_name:
:ref:\`StringName\<class_StringName\>\`, value_script:
:ref:\`Variant\<class_Variant\>\`)

Creates a typed dictionary from the `base`{.docutils .literal}
dictionary. A typed dictionary can only contain keys and values of the
given types, or that inherit from the given classes, as described by
this constructor\'s parameters.

------------------------------------------------------------------------

:ref:\`Dictionary\<class_Dictionary\>\` **Dictionary**(from:
:ref:\`Dictionary\<class_Dictionary\>\`)

Returns the same dictionary as `from`{.docutils .literal}. If you need a
copy of the dictionary, use
:ref:\`duplicate()\<class_Dictionary_method_duplicate\>\`.
:::

------------------------------------------------------------------------

::: {#method-descriptions .classref-descriptions-group .section}
## Method Descriptions

\|void\| **assign**(dictionary: :ref:\`Dictionary\<class_Dictionary\>\`)
:ref:\`🔗\<class_Dictionary_method_assign\>\`

Assigns elements of another `dictionary`{.docutils .literal} into the
dictionary. Resizes the dictionary to match `dictionary`{.docutils
.literal}. Performs type conversions if the dictionary is typed.

------------------------------------------------------------------------

\|void\| **clear**() :ref:\`🔗\<class_Dictionary_method_clear\>\`

Clears the dictionary, removing all entries from it.

------------------------------------------------------------------------

:ref:\`Dictionary\<class_Dictionary\>\` **duplicate**(deep:
:ref:\`bool\<class_bool\>\` = false) \|const\|
:ref:\`🔗\<class_Dictionary_method_duplicate\>\`

Returns a new copy of the dictionary.

By default, a **shallow** copy is returned: all nested
:ref:\`Array\<class_Array\>\`, **Dictionary**, and
:ref:\`Resource\<class_Resource\>\` keys and values are shared with the
original dictionary. Modifying any of those in one dictionary will also
affect them in the other.

If `deep`{.docutils .literal} is `true`{.docutils .literal}, a **deep**
copy is returned: all nested arrays and dictionaries are also duplicated
(recursively). Any :ref:\`Resource\<class_Resource\>\` is still shared
with the original dictionary, though.

------------------------------------------------------------------------

:ref:\`Dictionary\<class_Dictionary\>\`
**duplicate_deep**(deep_subresources_mode: :ref:\`int\<class_int\>\`
= 1) \|const\| :ref:\`🔗\<class_Dictionary_method_duplicate_deep\>\`

Duplicates this dictionary, deeply, like
:ref:\`duplicate()\<class_Dictionary_method_duplicate\>\` when passing
`true`{.docutils .literal}, with extra control over how subresources are
handled.

`deep_subresources_mode`{.docutils .literal} must be one of the values
from :ref:\`DeepDuplicateMode\<enum_Resource_DeepDuplicateMode\>\`. By
default, only internal resources will be duplicated (recursively).

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **erase**(key:
:ref:\`Variant\<class_Variant\>\`)
:ref:\`🔗\<class_Dictionary_method_erase\>\`

Removes the dictionary entry by key, if it exists. Returns
`true`{.docutils .literal} if the given `key`{.docutils .literal}
existed in the dictionary, otherwise `false`{.docutils .literal}.

**Note:** Do not erase entries while iterating over the dictionary. You
can iterate over the :ref:\`keys()\<class_Dictionary_method_keys\>\`
array instead.

------------------------------------------------------------------------

:ref:\`Variant\<class_Variant\>\` **find_key**(value:
:ref:\`Variant\<class_Variant\>\`) \|const\|
:ref:\`🔗\<class_Dictionary_method_find_key\>\`

Finds and returns the first key whose associated value is equal to
`value`{.docutils .literal}, or `null`{.docutils .literal} if it is not
found.

**Note:** `null`{.docutils .literal} is also a valid key. If inside the
dictionary, :ref:\`find_key()\<class_Dictionary_method_find_key\>\` may
give misleading results.

------------------------------------------------------------------------

:ref:\`Variant\<class_Variant\>\` **get**(key:
:ref:\`Variant\<class_Variant\>\`, default:
:ref:\`Variant\<class_Variant\>\` = null) \|const\|
:ref:\`🔗\<class_Dictionary_method_get\>\`

Returns the corresponding value for the given `key`{.docutils .literal}
in the dictionary. If the `key`{.docutils .literal} does not exist,
returns `default`{.docutils .literal}, or `null`{.docutils .literal} if
the parameter is omitted.

------------------------------------------------------------------------

:ref:\`Variant\<class_Variant\>\` **get_or_add**(key:
:ref:\`Variant\<class_Variant\>\`, default:
:ref:\`Variant\<class_Variant\>\` = null)
:ref:\`🔗\<class_Dictionary_method_get_or_add\>\`

Gets a value and ensures the key is set. If the `key`{.docutils
.literal} exists in the dictionary, this behaves like
:ref:\`get()\<class_Dictionary_method_get\>\`. Otherwise, the
`default`{.docutils .literal} value is inserted into the dictionary and
returned.

------------------------------------------------------------------------

:ref:\`int\<class_int\>\` **get_typed_key_builtin**() \|const\|
:ref:\`🔗\<class_Dictionary_method_get_typed_key_builtin\>\`

Returns the built-in :ref:\`Variant\<class_Variant\>\` type of the typed
dictionary\'s keys as a
:ref:\`Variant.Type\<enum_@GlobalScope_Variant.Type\>\` constant. If
the keys are not typed, returns
:ref:\`@GlobalScope.TYPE_NIL\<class_@GlobalScope_constant_TYPE_NIL\>\`.
See also
:ref:\`is_typed_key()\<class_Dictionary_method_is_typed_key\>\`.

------------------------------------------------------------------------

:ref:\`StringName\<class_StringName\>\` **get_typed_key_class_name**()
\|const\|
:ref:\`🔗\<class_Dictionary_method_get_typed_key_class_name\>\`

Returns the **built-in** class name of the typed dictionary\'s keys, if
the built-in :ref:\`Variant\<class_Variant\>\` type is
:ref:\`@GlobalScope.TYPE_OBJECT\<class_@GlobalScope_constant_TYPE_OBJECT\>\`.
Otherwise, returns an empty :ref:\`StringName\<class_StringName\>\`. See
also :ref:\`is_typed_key()\<class_Dictionary_method_is_typed_key\>\` and
:ref:\`Object.get_class()\<class_Object_method_get_class\>\`.

------------------------------------------------------------------------

:ref:\`Variant\<class_Variant\>\` **get_typed_key_script**() \|const\|
:ref:\`🔗\<class_Dictionary_method_get_typed_key_script\>\`

Returns the :ref:\`Script\<class_Script\>\` instance associated with
this typed dictionary\'s keys, or `null`{.docutils .literal} if it does
not exist. See also
:ref:\`is_typed_key()\<class_Dictionary_method_is_typed_key\>\`.

------------------------------------------------------------------------

:ref:\`int\<class_int\>\` **get_typed_value_builtin**() \|const\|
:ref:\`🔗\<class_Dictionary_method_get_typed_value_builtin\>\`

Returns the built-in :ref:\`Variant\<class_Variant\>\` type of the typed
dictionary\'s values as a
:ref:\`Variant.Type\<enum_@GlobalScope_Variant.Type\>\` constant. If
the values are not typed, returns
:ref:\`@GlobalScope.TYPE_NIL\<class_@GlobalScope_constant_TYPE_NIL\>\`.
See also
:ref:\`is_typed_value()\<class_Dictionary_method_is_typed_value\>\`.

------------------------------------------------------------------------

:ref:\`StringName\<class_StringName\>\` **get_typed_value_class_name**()
\|const\|
:ref:\`🔗\<class_Dictionary_method_get_typed_value_class_name\>\`

Returns the **built-in** class name of the typed dictionary\'s values,
if the built-in :ref:\`Variant\<class_Variant\>\` type is
:ref:\`@GlobalScope.TYPE_OBJECT\<class_@GlobalScope_constant_TYPE_OBJECT\>\`.
Otherwise, returns an empty :ref:\`StringName\<class_StringName\>\`. See
also :ref:\`is_typed_value()\<class_Dictionary_method_is_typed_value\>\`
and :ref:\`Object.get_class()\<class_Object_method_get_class\>\`.

------------------------------------------------------------------------

:ref:\`Variant\<class_Variant\>\` **get_typed_value_script**() \|const\|
:ref:\`🔗\<class_Dictionary_method_get_typed_value_script\>\`

Returns the :ref:\`Script\<class_Script\>\` instance associated with
this typed dictionary\'s values, or `null`{.docutils .literal} if it
does not exist. See also
:ref:\`is_typed_value()\<class_Dictionary_method_is_typed_value\>\`.

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **has**(key:
:ref:\`Variant\<class_Variant\>\`) \|const\|
:ref:\`🔗\<class_Dictionary_method_has\>\`

Returns `true`{.docutils .literal} if the dictionary contains an entry
with the given `key`{.docutils .literal}.

In GDScript, this is equivalent to the `in`{.docutils .literal}
operator:

``` literal-block

if "Godot" in { "Godot": 4 }:
    print("The key is here!") # Will be printed.
```

**Note:** This method returns `true`{.docutils .literal} as long as the
`key`{.docutils .literal} exists, even if its corresponding value is
`null`{.docutils .literal}.

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **has_all**(keys:
:ref:\`Array\<class_Array\>\`) \|const\|
:ref:\`🔗\<class_Dictionary_method_has_all\>\`

Returns `true`{.docutils .literal} if the dictionary contains all keys
in the given `keys`{.docutils .literal} array.

``` literal-block

var data = { "width": 10, "height": 20 }
data.has_all(["height", "width"]) # Returns true
```

------------------------------------------------------------------------

:ref:\`int\<class_int\>\` **hash**() \|const\|
:ref:\`🔗\<class_Dictionary_method_hash\>\`

Returns a hashed 32-bit integer value representing the dictionary
contents.

**Note:** Dictionaries with the same entries but in a different order
will not have the same hash.

**Note:** Dictionaries with equal hash values are *not* guaranteed to be
the same, because of hash collisions. On the contrary, dictionaries with
different hash values are guaranteed to be different.

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **is_empty**() \|const\|
:ref:\`🔗\<class_Dictionary_method_is_empty\>\`

Returns `true`{.docutils .literal} if the dictionary is empty (its size
is `0`{.docutils .literal}). See also
:ref:\`size()\<class_Dictionary_method_size\>\`.

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **is_read_only**() \|const\|
:ref:\`🔗\<class_Dictionary_method_is_read_only\>\`

Returns `true`{.docutils .literal} if the dictionary is read-only. See
:ref:\`make_read_only()\<class_Dictionary_method_make_read_only\>\`.
Dictionaries are automatically read-only if declared with
`const`{.docutils .literal} keyword.

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **is_same_typed**(dictionary:
:ref:\`Dictionary\<class_Dictionary\>\`) \|const\|
:ref:\`🔗\<class_Dictionary_method_is_same_typed\>\`

Returns `true`{.docutils .literal} if the dictionary is typed the same
as `dictionary`{.docutils .literal}.

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **is_same_typed_key**(dictionary:
:ref:\`Dictionary\<class_Dictionary\>\`) \|const\|
:ref:\`🔗\<class_Dictionary_method_is_same_typed_key\>\`

Returns `true`{.docutils .literal} if the dictionary\'s keys are typed
the same as `dictionary`{.docutils .literal}\'s keys.

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **is_same_typed_value**(dictionary:
:ref:\`Dictionary\<class_Dictionary\>\`) \|const\|
:ref:\`🔗\<class_Dictionary_method_is_same_typed_value\>\`

Returns `true`{.docutils .literal} if the dictionary\'s values are typed
the same as `dictionary`{.docutils .literal}\'s values.

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **is_typed**() \|const\|
:ref:\`🔗\<class_Dictionary_method_is_typed\>\`

Returns `true`{.docutils .literal} if the dictionary is typed. Typed
dictionaries can only store keys/values of their associated type and
provide type safety for the `[]`{.docutils .literal} operator. Methods
of typed dictionary still return :ref:\`Variant\<class_Variant\>\`.

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **is_typed_key**() \|const\|
:ref:\`🔗\<class_Dictionary_method_is_typed_key\>\`

Returns `true`{.docutils .literal} if the dictionary\'s keys are typed.

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **is_typed_value**() \|const\|
:ref:\`🔗\<class_Dictionary_method_is_typed_value\>\`

Returns `true`{.docutils .literal} if the dictionary\'s values are
typed.

------------------------------------------------------------------------

:ref:\`Array\<class_Array\>\` **keys**() \|const\|
:ref:\`🔗\<class_Dictionary_method_keys\>\`

Returns the list of keys in the dictionary.

------------------------------------------------------------------------

\|void\| **make_read_only**()
:ref:\`🔗\<class_Dictionary_method_make_read_only\>\`

Makes the dictionary read-only, i.e. disables modification of the
dictionary\'s contents. Does not apply to nested content, e.g. content
of nested dictionaries.

------------------------------------------------------------------------

\|void\| **merge**(dictionary: :ref:\`Dictionary\<class_Dictionary\>\`,
overwrite: :ref:\`bool\<class_bool\>\` = false)
:ref:\`🔗\<class_Dictionary_method_merge\>\`

Adds entries from `dictionary`{.docutils .literal} to this dictionary.
By default, duplicate keys are not copied over, unless
`overwrite`{.docutils .literal} is `true`{.docutils .literal}.

**Note:** :ref:\`merge()\<class_Dictionary_method_merge\>\` is *not*
recursive. Nested dictionaries are considered as keys that can be
overwritten or not depending on the value of `overwrite`{.docutils
.literal}, but they will never be merged together.

------------------------------------------------------------------------

:ref:\`Dictionary\<class_Dictionary\>\` **merged**(dictionary:
:ref:\`Dictionary\<class_Dictionary\>\`, overwrite:
:ref:\`bool\<class_bool\>\` = false) \|const\|
:ref:\`🔗\<class_Dictionary_method_merged\>\`

Returns a copy of this dictionary merged with the other
`dictionary`{.docutils .literal}. By default, duplicate keys are not
copied over, unless `overwrite`{.docutils .literal} is `true`{.docutils
.literal}. See also :ref:\`merge()\<class_Dictionary_method_merge\>\`.

This method is useful for quickly making dictionaries with default
values:

``` literal-block

var base = { "fruit": "apple", "vegetable": "potato" }
var extra = { "fruit": "orange", "dressing": "vinegar" }
# Prints { "fruit": "orange", "vegetable": "potato", "dressing": "vinegar" }
print(extra.merged(base))
# Prints { "fruit": "apple", "vegetable": "potato", "dressing": "vinegar" }
print(extra.merged(base, true))
```

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **recursive_equal**(dictionary:
:ref:\`Dictionary\<class_Dictionary\>\`, recursion_count:
:ref:\`int\<class_int\>\`) \|const\|
:ref:\`🔗\<class_Dictionary_method_recursive_equal\>\`

Returns `true`{.docutils .literal} if the two dictionaries contain the
same keys and values, inner **Dictionary** and
:ref:\`Array\<class_Array\>\` keys and values are compared recursively.

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **set**(key:
:ref:\`Variant\<class_Variant\>\`, value:
:ref:\`Variant\<class_Variant\>\`)
:ref:\`🔗\<class_Dictionary_method_set\>\`

Sets the value of the element at the given `key`{.docutils .literal} to
the given `value`{.docutils .literal}. Returns `true`{.docutils
.literal} if the value is set successfully. Fails and returns
`false`{.docutils .literal} if the dictionary is read-only, or if
`key`{.docutils .literal} and `value`{.docutils .literal} don\'t match
the dictionary\'s types. This is the same as using the `[]`{.docutils
.literal} operator (`dict[key] = value`{.docutils .literal}).

------------------------------------------------------------------------

:ref:\`int\<class_int\>\` **size**() \|const\|
:ref:\`🔗\<class_Dictionary_method_size\>\`

Returns the number of entries in the dictionary. Empty dictionaries
(`{ }`{.docutils .literal}) always return `0`{.docutils .literal}. See
also :ref:\`is_empty()\<class_Dictionary_method_is_empty\>\`.

------------------------------------------------------------------------

\|void\| **sort**() :ref:\`🔗\<class_Dictionary_method_sort\>\`

Sorts the dictionary in ascending order, by key. The final order is
dependent on the \"less than\" (`<`{.docutils .literal}) comparison
between keys.

This method ensures that the dictionary\'s entries are ordered
consistently when :ref:\`keys()\<class_Dictionary_method_keys\>\` or
:ref:\`values()\<class_Dictionary_method_values\>\` are called, or when
the dictionary needs to be converted to a string through
:ref:\`@GlobalScope.str()\<class_@GlobalScope_method_str\>\` or
:ref:\`JSON.stringify()\<class_JSON_method_stringify\>\`.

------------------------------------------------------------------------

:ref:\`Array\<class_Array\>\` **values**() \|const\|
:ref:\`🔗\<class_Dictionary_method_values\>\`

Returns the list of values in this dictionary.
:::

------------------------------------------------------------------------

::: {#operator-descriptions .classref-descriptions-group .section}
## Operator Descriptions

:ref:\`bool\<class_bool\>\` **operator !=**(right:
:ref:\`Dictionary\<class_Dictionary\>\`)
:ref:\`🔗\<class_Dictionary_operator_neq_Dictionary\>\`

Returns `true`{.docutils .literal} if the two dictionaries do not
contain the same keys and values.

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **operator ==**(right:
:ref:\`Dictionary\<class_Dictionary\>\`)
:ref:\`🔗\<class_Dictionary_operator_eq_Dictionary\>\`

Returns `true`{.docutils .literal} if the two dictionaries contain the
same keys and values. The order of the entries does not matter.

**Note:** In C#, by convention, this operator compares by **reference**.
If you need to compare by value, iterate over both dictionaries.

------------------------------------------------------------------------

:ref:\`Variant\<class_Variant\>\` **operator \[\]**(key:
:ref:\`Variant\<class_Variant\>\`)
:ref:\`🔗\<class_Dictionary_operator_idx_Variant\>\`

Returns the corresponding value for the given `key`{.docutils .literal}
in the dictionary. If the entry does not exist, fails and returns
`null`{.docutils .literal}. For safe access, use
:ref:\`get()\<class_Dictionary_method_get\>\` or
:ref:\`has()\<class_Dictionary_method_has\>\`.
:::
::::::::::::
:::::::::::::
