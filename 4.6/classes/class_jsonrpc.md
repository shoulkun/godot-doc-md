::::::::: document
  ------------- ------
  github_url:   hide
  ------------- ------

:::::::: {#jsonrpc .section}
[]{#class-jsonrpc}

# JSONRPC

**Inherits:** :ref:\`Object\<class_Object\>\`

A helper to handle dictionaries which look like JSONRPC documents.

::: {#description .classref-introduction-group .section}
## Description

[JSON-RPC](https://www.jsonrpc.org/){.reference .external} is a standard
which wraps a method call in a :ref:\`JSON\<class_JSON\>\` object. The
object has a particular structure and identifies which method is called,
the parameters to that function, and carries an ID to keep track of
responses. This class implements that standard on top of
:ref:\`Dictionary\<class_Dictionary\>\`; you will have to convert
between a :ref:\`Dictionary\<class_Dictionary\>\` and
:ref:\`JSON\<class_JSON\>\` with other functions.
:::

::: {#methods .classref-reftable-group .section}
## Methods

  ----------------------------------------- -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------
  :ref:\`Dictionary\<class_Dictionary\>\`   :ref:\`make_notification\<class_JSONRPC_method_make_notification\>\`(method: :ref:\`String\<class_String\>\`, params: :ref:\`Variant\<class_Variant\>\`)
  :ref:\`Dictionary\<class_Dictionary\>\`   :ref:\`make_request\<class_JSONRPC_method_make_request\>\`(method: :ref:\`String\<class_String\>\`, params: :ref:\`Variant\<class_Variant\>\`, id: :ref:\`Variant\<class_Variant\>\`)
  :ref:\`Dictionary\<class_Dictionary\>\`   :ref:\`make_response\<class_JSONRPC_method_make_response\>\`(result: :ref:\`Variant\<class_Variant\>\`, id: :ref:\`Variant\<class_Variant\>\`)
  :ref:\`Dictionary\<class_Dictionary\>\`   :ref:\`make_response_error\<class_JSONRPC_method_make_response_error\>\`(code: :ref:\`int\<class_int\>\`, message: :ref:\`String\<class_String\>\`, id: :ref:\`Variant\<class_Variant\>\` = null) \|const\|
  :ref:\`Variant\<class_Variant\>\`         :ref:\`process_action\<class_JSONRPC_method_process_action\>\`(action: :ref:\`Variant\<class_Variant\>\`, recurse: :ref:\`bool\<class_bool\>\` = false)
  :ref:\`String\<class_String\>\`           :ref:\`process_string\<class_JSONRPC_method_process_string\>\`(action: :ref:\`String\<class_String\>\`)
  \|void\|                                  :ref:\`set_method\<class_JSONRPC_method_set_method\>\`(name: :ref:\`String\<class_String\>\`, callback: :ref:\`Callable\<class_Callable\>\`)
  ----------------------------------------- -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------
:::

------------------------------------------------------------------------

::: {#enumerations .classref-descriptions-group .section}
## Enumerations

enum **ErrorCode**: :ref:\`🔗\<enum_JSONRPC_ErrorCode\>\`

:ref:\`ErrorCode\<enum_JSONRPC_ErrorCode\>\` **PARSE_ERROR** =
[`-32700`{.docutils .literal}](.pre)

The request could not be parsed as it was not valid by JSON standard
(:ref:\`JSON.parse()\<class_JSON_method_parse\>\` failed).

:ref:\`ErrorCode\<enum_JSONRPC_ErrorCode\>\` **INVALID_REQUEST** =
[`-32600`{.docutils .literal}](.pre)

A method call was requested but the request\'s format is not valid.

:ref:\`ErrorCode\<enum_JSONRPC_ErrorCode\>\` **METHOD_NOT_FOUND** =
[`-32601`{.docutils .literal}](.pre)

A method call was requested but no function of that name existed in the
JSONRPC subclass.

:ref:\`ErrorCode\<enum_JSONRPC_ErrorCode\>\` **INVALID_PARAMS** =
[`-32602`{.docutils .literal}](.pre)

A method call was requested but the given method parameters are not
valid. Not used by the built-in JSONRPC.

:ref:\`ErrorCode\<enum_JSONRPC_ErrorCode\>\` **INTERNAL_ERROR** =
[`-32603`{.docutils .literal}](.pre)

An internal error occurred while processing the request. Not used by the
built-in JSONRPC.
:::

------------------------------------------------------------------------

:::: {#method-descriptions .classref-descriptions-group .section}
## Method Descriptions

:ref:\`Dictionary\<class_Dictionary\>\` **make_notification**(method:
:ref:\`String\<class_String\>\`, params:
:ref:\`Variant\<class_Variant\>\`)
:ref:\`🔗\<class_JSONRPC_method_make_notification\>\`

Returns a dictionary in the form of a JSON-RPC notification.
Notifications are one-shot messages which do not expect a response.

- `method`{.docutils .literal}: Name of the method being called.
- `params`{.docutils .literal}: An array or dictionary of parameters
  being passed to the method.

------------------------------------------------------------------------

:ref:\`Dictionary\<class_Dictionary\>\` **make_request**(method:
:ref:\`String\<class_String\>\`, params:
:ref:\`Variant\<class_Variant\>\`, id:
:ref:\`Variant\<class_Variant\>\`)
:ref:\`🔗\<class_JSONRPC_method_make_request\>\`

Returns a dictionary in the form of a JSON-RPC request. Requests are
sent to a server with the expectation of a response. The ID field is
used for the server to specify which exact request it is responding to.

- `method`{.docutils .literal}: Name of the method being called.
- `params`{.docutils .literal}: An array or dictionary of parameters
  being passed to the method.
- `id`{.docutils .literal}: Uniquely identifies this request. The server
  is expected to send a response with the same ID.

------------------------------------------------------------------------

:ref:\`Dictionary\<class_Dictionary\>\` **make_response**(result:
:ref:\`Variant\<class_Variant\>\`, id:
:ref:\`Variant\<class_Variant\>\`)
:ref:\`🔗\<class_JSONRPC_method_make_response\>\`

When a server has received and processed a request, it is expected to
send a response. If you did not want a response then you need to have
sent a Notification instead.

- `result`{.docutils .literal}: The return value of the function which
  was called.
- `id`{.docutils .literal}: The ID of the request this response is
  targeted to.

------------------------------------------------------------------------

:ref:\`Dictionary\<class_Dictionary\>\` **make_response_error**(code:
:ref:\`int\<class_int\>\`, message: :ref:\`String\<class_String\>\`, id:
:ref:\`Variant\<class_Variant\>\` = null) \|const\|
:ref:\`🔗\<class_JSONRPC_method_make_response_error\>\`

Creates a response which indicates a previous reply has failed in some
way.

- `code`{.docutils .literal}: The error code corresponding to what kind
  of error this is. See the :ref:\`ErrorCode\<enum_JSONRPC_ErrorCode\>\`
  constants.
- `message`{.docutils .literal}: A custom message about this error.
- `id`{.docutils .literal}: The request this error is a response to.

------------------------------------------------------------------------

:ref:\`Variant\<class_Variant\>\` **process_action**(action:
:ref:\`Variant\<class_Variant\>\`, recurse: :ref:\`bool\<class_bool\>\`
= false) :ref:\`🔗\<class_JSONRPC_method_process_action\>\`

Given a Dictionary which takes the form of a JSON-RPC request: unpack
the request and run it. Methods are resolved by looking at the field
called \"method\" and looking for an equivalently named function in the
JSONRPC object. If one is found that method is called.

To add new supported methods extend the JSONRPC class and call
:ref:\`process_action()\<class_JSONRPC_method_process_action\>\` on your
subclass.

`action`{.docutils .literal}: The action to be run, as a Dictionary in
the form of a JSON-RPC request or notification.

------------------------------------------------------------------------

:ref:\`String\<class_String\>\` **process_string**(action:
:ref:\`String\<class_String\>\`)
:ref:\`🔗\<class_JSONRPC_method_process_string\>\`

::: {.contribute .docutils .container}
There is currently no description for this method. Please help us by
[contributing
one](https://contributing.godotengine.org/en/latest/documentation/class_reference.html){.reference
.external}!
:::

------------------------------------------------------------------------

\|void\| **set_method**(name: :ref:\`String\<class_String\>\`, callback:
:ref:\`Callable\<class_Callable\>\`)
:ref:\`🔗\<class_JSONRPC_method_set_method\>\`

Registers a callback for the given method name.

- `name`{.docutils .literal}: The name that clients can use to access
  the callback.
- `callback`{.docutils .literal}: The callback which will handle the
  specified method.
::::
::::::::
:::::::::
