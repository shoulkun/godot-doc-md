::::::: document
  ------------- ------
  github_url:   hide
  ------------- ------

:::::: {#editordebuggerplugin .section}
[]{#class-editordebuggerplugin}

# EditorDebuggerPlugin

**Inherits:** :ref:\`RefCounted\<class_RefCounted\>\` **\<**
:ref:\`Object\<class_Object\>\`

A base class to implement debugger plugins.

::: {#description .classref-introduction-group .section}
## Description

**EditorDebuggerPlugin** provides functions related to the editor side
of the debugger.

To interact with the debugger, an instance of this class must be added
to the editor via
:ref:\`EditorPlugin.add_debugger_plugin()\<class_EditorPlugin_method_add_debugger_plugin\>\`.

Once added, the
:ref:\`_setup_session()\<class_EditorDebuggerPlugin_private_method__setup_session\>\`
callback will be called for every
:ref:\`EditorDebuggerSession\<class_EditorDebuggerSession\>\` available
to the plugin, and when new ones are created (the sessions may be
inactive during this stage).

You can retrieve the available
:ref:\`EditorDebuggerSession\<class_EditorDebuggerSession\>\`s via
:ref:\`get_sessions()\<class_EditorDebuggerPlugin_method_get_sessions\>\`
or get a specific one via
:ref:\`get_session()\<class_EditorDebuggerPlugin_method_get_session\>\`.

To connect on the running game side, use the
:ref:\`EngineDebugger\<class_EngineDebugger\>\` singleton:

**Note:** While the game is running,
:ref:\`@GlobalScope.print()\<class_@GlobalScope_method_print\>\` and
similar functions *called in the editor* do not print anything, the
Output Log prints only game messages.
:::

::: {#methods .classref-reftable-group .section}
## Methods

  --------------------------------------------------------------- --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------
  \|void\|                                                        :ref:\`_breakpoint_set_in_tree\<class_EditorDebuggerPlugin_private_method__breakpoint_set_in_tree\>\`(script: :ref:\`Script\<class_Script\>\`, line: :ref:\`int\<class_int\>\`, enabled: :ref:\`bool\<class_bool\>\`) \|virtual\|
  \|void\|                                                        :ref:\`_breakpoints_cleared_in_tree\<class_EditorDebuggerPlugin_private_method__breakpoints_cleared_in_tree\>\`() \|virtual\|
  :ref:\`bool\<class_bool\>\`                                     :ref:\`_capture\<class_EditorDebuggerPlugin_private_method__capture\>\`(message: :ref:\`String\<class_String\>\`, data: :ref:\`Array\<class_Array\>\`, session_id: :ref:\`int\<class_int\>\`) \|virtual\|
  \|void\|                                                        :ref:\`_goto_script_line\<class_EditorDebuggerPlugin_private_method__goto_script_line\>\`(script: :ref:\`Script\<class_Script\>\`, line: :ref:\`int\<class_int\>\`) \|virtual\|
  :ref:\`bool\<class_bool\>\`                                     :ref:\`_has_capture\<class_EditorDebuggerPlugin_private_method__has_capture\>\`(capture: :ref:\`String\<class_String\>\`) \|virtual\| \|const\|
  \|void\|                                                        :ref:\`_setup_session\<class_EditorDebuggerPlugin_private_method__setup_session\>\`(session_id: :ref:\`int\<class_int\>\`) \|virtual\|
  :ref:\`EditorDebuggerSession\<class_EditorDebuggerSession\>\`   :ref:\`get_session\<class_EditorDebuggerPlugin_method_get_session\>\`(id: :ref:\`int\<class_int\>\`)
  :ref:\`Array\<class_Array\>\`                                   :ref:\`get_sessions\<class_EditorDebuggerPlugin_method_get_sessions\>\`()
  --------------------------------------------------------------- --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------
:::

------------------------------------------------------------------------

::: {#method-descriptions .classref-descriptions-group .section}
## Method Descriptions

\|void\| **_breakpoint_set_in_tree**(script:
:ref:\`Script\<class_Script\>\`, line: :ref:\`int\<class_int\>\`,
enabled: :ref:\`bool\<class_bool\>\`) \|virtual\|
:ref:\`🔗\<class_EditorDebuggerPlugin_private_method__breakpoint_set_in_tree\>\`

Override this method to be notified when a breakpoint is set in the
editor.

------------------------------------------------------------------------

\|void\| **_breakpoints_cleared_in_tree**() \|virtual\|
:ref:\`🔗\<class_EditorDebuggerPlugin_private_method__breakpoints_cleared_in_tree\>\`

Override this method to be notified when all breakpoints are cleared in
the editor.

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **_capture**(message:
:ref:\`String\<class_String\>\`, data: :ref:\`Array\<class_Array\>\`,
session_id: :ref:\`int\<class_int\>\`) \|virtual\|
:ref:\`🔗\<class_EditorDebuggerPlugin_private_method__capture\>\`

Override this method to process incoming messages. The
`session_id`{.docutils .literal} is the ID of the
:ref:\`EditorDebuggerSession\<class_EditorDebuggerSession\>\` that
received the `message`{.docutils .literal}. Use
:ref:\`get_session()\<class_EditorDebuggerPlugin_method_get_session\>\`
to retrieve the session. This method should return `true`{.docutils
.literal} if the message is recognized.

------------------------------------------------------------------------

\|void\| **_goto_script_line**(script: :ref:\`Script\<class_Script\>\`,
line: :ref:\`int\<class_int\>\`) \|virtual\|
:ref:\`🔗\<class_EditorDebuggerPlugin_private_method__goto_script_line\>\`

Override this method to be notified when a breakpoint line has been
clicked in the debugger breakpoint panel.

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **_has_capture**(capture:
:ref:\`String\<class_String\>\`) \|virtual\| \|const\|
:ref:\`🔗\<class_EditorDebuggerPlugin_private_method__has_capture\>\`

Override this method to enable receiving messages from the debugger. If
`capture`{.docutils .literal} is \"my_message\" then messages starting
with \"my_message:\" will be passed to the
:ref:\`_capture()\<class_EditorDebuggerPlugin_private_method__capture\>\`
method.

------------------------------------------------------------------------

\|void\| **_setup_session**(session_id: :ref:\`int\<class_int\>\`)
\|virtual\|
:ref:\`🔗\<class_EditorDebuggerPlugin_private_method__setup_session\>\`

Override this method to be notified whenever a new
:ref:\`EditorDebuggerSession\<class_EditorDebuggerSession\>\` is
created. Note that the session may be inactive during this stage.

------------------------------------------------------------------------

:ref:\`EditorDebuggerSession\<class_EditorDebuggerSession\>\`
**get_session**(id: :ref:\`int\<class_int\>\`)
:ref:\`🔗\<class_EditorDebuggerPlugin_method_get_session\>\`

Returns the
:ref:\`EditorDebuggerSession\<class_EditorDebuggerSession\>\` with the
given `id`{.docutils .literal}.

------------------------------------------------------------------------

:ref:\`Array\<class_Array\>\` **get_sessions**()
:ref:\`🔗\<class_EditorDebuggerPlugin_method_get_sessions\>\`

Returns an array of
:ref:\`EditorDebuggerSession\<class_EditorDebuggerSession\>\` currently
available to this debugger plugin.

**Note:** Sessions in the array may be inactive, check their state via
:ref:\`EditorDebuggerSession.is_active()\<class_EditorDebuggerSession_method_is_active\>\`.
:::
::::::
:::::::
