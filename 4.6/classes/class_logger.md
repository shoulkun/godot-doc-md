:::::::: document
  ------------- ------
  github_url:   hide
  ------------- ------

::::::: {#logger .section}
[]{#class-logger}

# Logger

**Inherits:** :ref:\`RefCounted\<class_RefCounted\>\` **\<**
:ref:\`Object\<class_Object\>\`

Custom logger to receive messages from the internal error/warning
stream.

::: {#description .classref-introduction-group .section}
## Description

Custom logger to receive messages from the internal error/warning
stream. Loggers are registered via
:ref:\`OS.add_logger()\<class_OS_method_add_logger\>\`.
:::

::: {#methods .classref-reftable-group .section}
## Methods

  ---------- ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------
  \|void\|   :ref:\`_log_error\<class_Logger_private_method__log_error\>\`(function: :ref:\`String\<class_String\>\`, file: :ref:\`String\<class_String\>\`, line: :ref:\`int\<class_int\>\`, code: :ref:\`String\<class_String\>\`, rationale: :ref:\`String\<class_String\>\`, editor_notify: :ref:\`bool\<class_bool\>\`, error_type: :ref:\`int\<class_int\>\`, script_backtraces: :ref:\`Array\<class_Array\>\`\[:ref:\`ScriptBacktrace\<class_ScriptBacktrace\>\`\]) \|virtual\|
  \|void\|   :ref:\`_log_message\<class_Logger_private_method__log_message\>\`(message: :ref:\`String\<class_String\>\`, error: :ref:\`bool\<class_bool\>\`) \|virtual\|
  ---------- ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------
:::

------------------------------------------------------------------------

::: {#enumerations .classref-descriptions-group .section}
## Enumerations

enum **ErrorType**: :ref:\`🔗\<enum_Logger_ErrorType\>\`

:ref:\`ErrorType\<enum_Logger_ErrorType\>\` **ERROR_TYPE_ERROR** =
`0`{.docutils .literal}

The message received is an error.

:ref:\`ErrorType\<enum_Logger_ErrorType\>\` **ERROR_TYPE_WARNING** =
`1`{.docutils .literal}

The message received is a warning.

:ref:\`ErrorType\<enum_Logger_ErrorType\>\` **ERROR_TYPE_SCRIPT** =
`2`{.docutils .literal}

The message received is a script error.

:ref:\`ErrorType\<enum_Logger_ErrorType\>\` **ERROR_TYPE_SHADER** =
`3`{.docutils .literal}

The message received is a shader error.
:::

------------------------------------------------------------------------

::: {#method-descriptions .classref-descriptions-group .section}
## Method Descriptions

\|void\| **_log_error**(function: :ref:\`String\<class_String\>\`,
file: :ref:\`String\<class_String\>\`, line: :ref:\`int\<class_int\>\`,
code: :ref:\`String\<class_String\>\`, rationale:
:ref:\`String\<class_String\>\`, editor_notify:
:ref:\`bool\<class_bool\>\`, error_type: :ref:\`int\<class_int\>\`,
script_backtraces:
:ref:\`Array\<class_Array\>\`\[:ref:\`ScriptBacktrace\<class_ScriptBacktrace\>\`\])
\|virtual\| :ref:\`🔗\<class_Logger_private_method__log_error\>\`

Called when an error is logged. The error provides the
`function`{.docutils .literal}, `file`{.docutils .literal}, and
`line`{.docutils .literal} that it originated from, as well as either
the `code`{.docutils .literal} that generated the error or a
`rationale`{.docutils .literal}.

The type of error provided by `error_type`{.docutils .literal} is
described in the :ref:\`ErrorType\<enum_Logger_ErrorType\>\`
enumeration.

Additionally, `script_backtraces`{.docutils .literal} provides
backtraces for each of the script languages. These will only contain
stack frames in editor builds and debug builds by default. To enable
them for release builds as well, you need to enable
:ref:\`ProjectSettings.debug/settings/gdscript/always_track_call_stacks\<class_ProjectSettings_property_debug/settings/gdscript/always_track_call_stacks\>\`.

**Warning:** This method will be called from threads other than the main
thread, possibly at the same time, so you will need to have some kind of
thread-safety in your implementation of it, like a
:ref:\`Mutex\<class_Mutex\>\`.

**Note:** `script_backtraces`{.docutils .literal} will not contain any
captured variables, due to its prohibitively high cost. To get those you
will need to capture the backtraces yourself, from within the **Logger**
virtual methods, using
:ref:\`Engine.capture_script_backtraces()\<class_Engine_method_capture_script_backtraces\>\`.

**Note:** Logging errors from this method using functions like
:ref:\`@GlobalScope.push_error()\<class_@GlobalScope_method_push_error\>\`
or
:ref:\`@GlobalScope.push_warning()\<class_@GlobalScope_method_push_warning\>\`
is not supported, as it could cause infinite recursion. These errors
will only show up in the console output.

------------------------------------------------------------------------

\|void\| **_log_message**(message: :ref:\`String\<class_String\>\`,
error: :ref:\`bool\<class_bool\>\`) \|virtual\|
:ref:\`🔗\<class_Logger_private_method__log_message\>\`

Called when a message is logged. If `error`{.docutils .literal} is
`true`{.docutils .literal}, then this message was meant to be sent to
`stderr`{.docutils .literal}.

**Warning:** This method will be called from threads other than the main
thread, possibly at the same time, so you will need to have some kind of
thread-safety in your implementation of it, like a
:ref:\`Mutex\<class_Mutex\>\`.

**Note:** Logging another message from this method using functions like
:ref:\`@GlobalScope.print()\<class_@GlobalScope_method_print\>\` is not
supported, as it could cause infinite recursion. These messages will
only show up in the console output.
:::
:::::::
::::::::
