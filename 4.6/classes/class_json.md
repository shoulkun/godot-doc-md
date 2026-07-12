::::::::: document
  ------------- ------
  github_url:   hide
  ------------- ------

:::::::: {#json .section}
[]{#class-json}

# JSON

**Inherits:** :ref:\`Resource\<class_Resource\>\` **\<**
:ref:\`RefCounted\<class_RefCounted\>\` **\<**
:ref:\`Object\<class_Object\>\`

Helper class for creating and parsing JSON data.

::: {#description .classref-introduction-group .section}
## Description

The **JSON** class enables all data types to be converted to and from a
JSON string. This is useful for serializing data, e.g. to save to a file
or send over the network.

:ref:\`stringify()\<class_JSON_method_stringify\>\` is used to convert
any data type into a JSON string.

:ref:\`parse()\<class_JSON_method_parse\>\` is used to convert any
existing JSON data into a :ref:\`Variant\<class_Variant\>\` that can be
used within Godot. If successfully parsed, use
:ref:\`data\<class_JSON_property_data\>\` to retrieve the
:ref:\`Variant\<class_Variant\>\`, and use
:ref:\`@GlobalScope.typeof()\<class_@GlobalScope_method_typeof\>\` to
check if the Variant\'s type is what you expect. JSON Objects are
converted into a :ref:\`Dictionary\<class_Dictionary\>\`, but JSON data
can be used to store :ref:\`Array\<class_Array\>\`s, numbers,
:ref:\`String\<class_String\>\`s and even just a boolean.

``` literal-block

var data_to_send = ["a", "b", "c"]
var json_string = JSON.stringify(data_to_send)
# Save data
# ...
# Retrieve data
var json = JSON.new()
var error = json.parse(json_string)
if error == OK:
    var data_received = json.data
    if typeof(data_received) == TYPE_ARRAY:
        print(data_received) # Prints the array.
    else:
        print("Unexpected data")
else:
    print("JSON Parse Error: ", json.get_error_message(), " in ", json_string, " at line ", json.get_error_line())
```

Alternatively, you can parse strings using the static
:ref:\`parse_string()\<class_JSON_method_parse_string\>\` method, but it
doesn\'t handle errors.

``` literal-block

var data = JSON.parse_string(json_string) # Returns null if parsing failed.
```

**Note:** Both parse methods do not fully comply with the JSON
specification:

- Trailing commas in arrays or objects are ignored, instead of causing a
  parser error.
- New line and tab characters are accepted in string literals, and are
  treated like their corresponding escape sequences `\n`{.docutils
  .literal} and `\t`{.docutils .literal}.
- Numbers are parsed using
  :ref:\`String.to_float()\<class_String_method_to_float\>\` which is
  generally more lax than the JSON specification.
- Certain errors, such as invalid Unicode sequences, do not cause a
  parser error. Instead, the string is cleaned up and an error is logged
  to the console.
:::

::: {#properties .classref-reftable-group .section}
## Properties

  ----------------------------------- ------------------------------------------- ----------------------------
  :ref:\`Variant\<class_Variant\>\`   :ref:\`data\<class_JSON_property_data\>\`   `null`{.docutils .literal}
  ----------------------------------- ------------------------------------------- ----------------------------
:::

::: {#methods .classref-reftable-group .section}
## Methods

  -------------------------------------------- -----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------
  :ref:\`Variant\<class_Variant\>\`            :ref:\`from_native\<class_JSON_method_from_native\>\`(variant: :ref:\`Variant\<class_Variant\>\`, full_objects: :ref:\`bool\<class_bool\>\` = false) \|static\|
  :ref:\`int\<class_int\>\`                    :ref:\`get_error_line\<class_JSON_method_get_error_line\>\`() \|const\|
  :ref:\`String\<class_String\>\`              :ref:\`get_error_message\<class_JSON_method_get_error_message\>\`() \|const\|
  :ref:\`String\<class_String\>\`              :ref:\`get_parsed_text\<class_JSON_method_get_parsed_text\>\`() \|const\|
  :ref:\`Error\<enum_@GlobalScope_Error\>\`   :ref:\`parse\<class_JSON_method_parse\>\`(json_text: :ref:\`String\<class_String\>\`, keep_text: :ref:\`bool\<class_bool\>\` = false)
  :ref:\`Variant\<class_Variant\>\`            :ref:\`parse_string\<class_JSON_method_parse_string\>\`(json_string: :ref:\`String\<class_String\>\`) \|static\|
  :ref:\`String\<class_String\>\`              :ref:\`stringify\<class_JSON_method_stringify\>\`(data: :ref:\`Variant\<class_Variant\>\`, indent: :ref:\`String\<class_String\>\` = \"\", sort_keys: :ref:\`bool\<class_bool\>\` = true, full_precision: :ref:\`bool\<class_bool\>\` = false) \|static\|
  :ref:\`Variant\<class_Variant\>\`            :ref:\`to_native\<class_JSON_method_to_native\>\`(json: :ref:\`Variant\<class_Variant\>\`, allow_objects: :ref:\`bool\<class_bool\>\` = false) \|static\|
  -------------------------------------------- -----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------
:::

------------------------------------------------------------------------

::: {#property-descriptions .classref-descriptions-group .section}
## Property Descriptions

:ref:\`Variant\<class_Variant\>\` **data** = `null`{.docutils .literal}
:ref:\`🔗\<class_JSON_property_data\>\`

- \|void\| **set_data**(value: :ref:\`Variant\<class_Variant\>\`)
- :ref:\`Variant\<class_Variant\>\` **get_data**()

Contains the parsed JSON data in :ref:\`Variant\<class_Variant\>\` form.
:::

------------------------------------------------------------------------

::: {#method-descriptions .classref-descriptions-group .section}
## Method Descriptions

:ref:\`Variant\<class_Variant\>\` **from_native**(variant:
:ref:\`Variant\<class_Variant\>\`, full_objects:
:ref:\`bool\<class_bool\>\` = false) \|static\|
:ref:\`🔗\<class_JSON_method_from_native\>\`

Converts a native engine type to a JSON-compliant value.

By default, objects are ignored for security reasons, unless
`full_objects`{.docutils .literal} is `true`{.docutils .literal}.

You can convert a native value to a JSON string like this:

``` literal-block

func encode_data(value, full_objects = false):
    return JSON.stringify(JSON.from_native(value, full_objects))
```

------------------------------------------------------------------------

:ref:\`int\<class_int\>\` **get_error_line**() \|const\|
:ref:\`🔗\<class_JSON_method_get_error_line\>\`

Returns `0`{.docutils .literal} if the last call to
:ref:\`parse()\<class_JSON_method_parse\>\` was successful, or the line
number where the parse failed.

------------------------------------------------------------------------

:ref:\`String\<class_String\>\` **get_error_message**() \|const\|
:ref:\`🔗\<class_JSON_method_get_error_message\>\`

Returns an empty string if the last call to
:ref:\`parse()\<class_JSON_method_parse\>\` was successful, or the error
message if it failed.

------------------------------------------------------------------------

:ref:\`String\<class_String\>\` **get_parsed_text**() \|const\|
:ref:\`🔗\<class_JSON_method_get_parsed_text\>\`

Return the text parsed by :ref:\`parse()\<class_JSON_method_parse\>\`
(requires passing `keep_text`{.docutils .literal} to
:ref:\`parse()\<class_JSON_method_parse\>\`).

------------------------------------------------------------------------

:ref:\`Error\<enum_@GlobalScope_Error\>\` **parse**(json_text:
:ref:\`String\<class_String\>\`, keep_text: :ref:\`bool\<class_bool\>\`
= false) :ref:\`🔗\<class_JSON_method_parse\>\`

Attempts to parse the `json_text`{.docutils .literal} provided.

Returns an :ref:\`Error\<enum_@GlobalScope_Error\>\`. If the parse was
successful, it returns
:ref:\`@GlobalScope.OK\<class_@GlobalScope_constant_OK\>\` and the
result can be retrieved using :ref:\`data\<class_JSON_property_data\>\`.
If unsuccessful, use
:ref:\`get_error_line()\<class_JSON_method_get_error_line\>\` and
:ref:\`get_error_message()\<class_JSON_method_get_error_message\>\` to
identify the source of the failure.

Non-static variant of
:ref:\`parse_string()\<class_JSON_method_parse_string\>\`, if you want
custom error handling.

The optional `keep_text`{.docutils .literal} argument instructs the
parser to keep a copy of the original text. This text can be obtained
later by using the
:ref:\`get_parsed_text()\<class_JSON_method_get_parsed_text\>\` function
and is used when saving the resource (instead of generating new text
from :ref:\`data\<class_JSON_property_data\>\`).

------------------------------------------------------------------------

:ref:\`Variant\<class_Variant\>\` **parse_string**(json_string:
:ref:\`String\<class_String\>\`) \|static\|
:ref:\`🔗\<class_JSON_method_parse_string\>\`

Attempts to parse the `json_string`{.docutils .literal} provided and
returns the parsed data. Returns `null`{.docutils .literal} if parse
failed.

------------------------------------------------------------------------

:ref:\`String\<class_String\>\` **stringify**(data:
:ref:\`Variant\<class_Variant\>\`, indent:
:ref:\`String\<class_String\>\` = \"\", sort_keys:
:ref:\`bool\<class_bool\>\` = true, full_precision:
:ref:\`bool\<class_bool\>\` = false) \|static\|
:ref:\`🔗\<class_JSON_method_stringify\>\`

Converts a :ref:\`Variant\<class_Variant\>\` var to JSON text and
returns the result. Useful for serializing data to store or send over
the network.

**Note:** The JSON specification does not define integer or float types,
but only a *number* type. Therefore, converting a Variant to JSON text
will convert all numerical values to :ref:\`float\<class_float\>\`
types.

**Note:** If `full_precision`{.docutils .literal} is `true`{.docutils
.literal}, when stringifying floats, the unreliable digits are
stringified in addition to the reliable digits to guarantee exact
decoding.

The `indent`{.docutils .literal} parameter controls if and how something
is indented; its contents will be used where there should be an indent
in the output. Even spaces like `"   "`{.docutils .literal} will work.
`\t`{.docutils .literal} and `\n`{.docutils .literal} can also be used
for a tab indent, or to make a newline for each indent respectively.

**Warning:** Non-finite numbers are not supported in JSON. Any
occurrences of :ref:\`@GDScript.INF\<class_@GDScript_constant_INF\>\`
will be replaced with `1e99999`{.docutils .literal}, and negative
:ref:\`@GDScript.INF\<class_@GDScript_constant_INF\>\` will be replaced
with [`-1e99999`{.docutils .literal}](.pre), but they will be
interpreted correctly as infinity by most JSON parsers.
:ref:\`@GDScript.NAN\<class_@GDScript_constant_NAN\>\` will be replaced
with `null`{.docutils .literal}, and it will not be interpreted as NaN
in JSON parsers. If you expect non-finite numbers, consider passing your
data through :ref:\`from_native()\<class_JSON_method_from_native\>\`
first.

**Example output:**

``` literal-block

## JSON.stringify(my_dictionary)
{"name":"my_dictionary","version":"1.0.0","entities":[{"name":"entity_0","value":"value_0"},{"name":"entity_1","value":"value_1"}]}

## JSON.stringify(my_dictionary, "\t")
{
    "name": "my_dictionary",
    "version": "1.0.0",
    "entities": [
        {
            "name": "entity_0",
            "value": "value_0"
        },
        {
            "name": "entity_1",
            "value": "value_1"
        }
    ]
}

## JSON.stringify(my_dictionary, "...")
{
..."name": "my_dictionary",
..."version": "1.0.0",
..."entities": [
......{
........."name": "entity_0",
........."value": "value_0"
......},
......{
........."name": "entity_1",
........."value": "value_1"
......}
...]
}
```

------------------------------------------------------------------------

:ref:\`Variant\<class_Variant\>\` **to_native**(json:
:ref:\`Variant\<class_Variant\>\`, allow_objects:
:ref:\`bool\<class_bool\>\` = false) \|static\|
:ref:\`🔗\<class_JSON_method_to_native\>\`

Converts a JSON-compliant value that was created with
:ref:\`from_native()\<class_JSON_method_from_native\>\` back to native
engine types.

By default, objects are ignored for security reasons, unless
`allow_objects`{.docutils .literal} is `true`{.docutils .literal}.

You can convert a JSON string back to a native value like this:

``` literal-block

func decode_data(string, allow_objects = false):
    return JSON.to_native(JSON.parse_string(string), allow_objects)
```
:::
::::::::
:::::::::
