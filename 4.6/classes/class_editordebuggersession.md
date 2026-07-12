:::::::: document
  ------------- ------
  github_url:   hide
  ------------- ------

::::::: {#editordebuggersession .section}
[]{#class-editordebuggersession}

# EditorDebuggerSession

**Inherits:** :ref:\`RefCounted\<class_RefCounted\>\` **\<**
:ref:\`Object\<class_Object\>\`

A class to interact with the editor debugger.

::: {#description .classref-introduction-group .section}
## Description

This class cannot be directly instantiated and must be retrieved via an
:ref:\`EditorDebuggerPlugin\<class_EditorDebuggerPlugin\>\`.

You can add tabs to the session UI via
:ref:\`add_session_tab()\<class_EditorDebuggerSession_method_add_session_tab\>\`,
send messages via
:ref:\`send_message()\<class_EditorDebuggerSession_method_send_message\>\`,
and toggle :ref:\`EngineProfiler\<class_EngineProfiler\>\`s via
:ref:\`toggle_profiler()\<class_EditorDebuggerSession_method_toggle_profiler\>\`.
:::

::: {#methods .classref-reftable-group .section}
## Methods

  ----------------------------- ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------
  \|void\|                      :ref:\`add_session_tab\<class_EditorDebuggerSession_method_add_session_tab\>\`(control: :ref:\`Control\<class_Control\>\`)
  :ref:\`bool\<class_bool\>\`   :ref:\`is_active\<class_EditorDebuggerSession_method_is_active\>\`()
  :ref:\`bool\<class_bool\>\`   :ref:\`is_breaked\<class_EditorDebuggerSession_method_is_breaked\>\`()
  :ref:\`bool\<class_bool\>\`   :ref:\`is_debuggable\<class_EditorDebuggerSession_method_is_debuggable\>\`()
  \|void\|                      :ref:\`remove_session_tab\<class_EditorDebuggerSession_method_remove_session_tab\>\`(control: :ref:\`Control\<class_Control\>\`)
  \|void\|                      :ref:\`send_message\<class_EditorDebuggerSession_method_send_message\>\`(message: :ref:\`String\<class_String\>\`, data: :ref:\`Array\<class_Array\>\` = \[\])
  \|void\|                      :ref:\`set_breakpoint\<class_EditorDebuggerSession_method_set_breakpoint\>\`(path: :ref:\`String\<class_String\>\`, line: :ref:\`int\<class_int\>\`, enabled: :ref:\`bool\<class_bool\>\`)
  \|void\|                      :ref:\`toggle_profiler\<class_EditorDebuggerSession_method_toggle_profiler\>\`(profiler: :ref:\`String\<class_String\>\`, enable: :ref:\`bool\<class_bool\>\`, data: :ref:\`Array\<class_Array\>\` = \[\])
  ----------------------------- ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------
:::

------------------------------------------------------------------------

::: {#signals .classref-descriptions-group .section}
## Signals

**breaked**(can_debug: :ref:\`bool\<class_bool\>\`)
:ref:\`🔗\<class_EditorDebuggerSession_signal_breaked\>\`

Emitted when the attached remote instance enters a break state. If
`can_debug`{.docutils .literal} is `true`{.docutils .literal}, the
remote instance will enter the debug loop.

------------------------------------------------------------------------

**continued**()
:ref:\`🔗\<class_EditorDebuggerSession_signal_continued\>\`

Emitted when the attached remote instance exits a break state.

------------------------------------------------------------------------

**started**() :ref:\`🔗\<class_EditorDebuggerSession_signal_started\>\`

Emitted when a remote instance is attached to this session (i.e. the
session becomes active).

------------------------------------------------------------------------

**stopped**() :ref:\`🔗\<class_EditorDebuggerSession_signal_stopped\>\`

Emitted when a remote instance is detached from this session (i.e. the
session becomes inactive).
:::

------------------------------------------------------------------------

::: {#method-descriptions .classref-descriptions-group .section}
## Method Descriptions

\|void\| **add_session_tab**(control: :ref:\`Control\<class_Control\>\`)
:ref:\`🔗\<class_EditorDebuggerSession_method_add_session_tab\>\`

Adds the given `control`{.docutils .literal} to the debug session UI in
the debugger bottom panel. The `control`{.docutils .literal}\'s node
name will be used as the tab title.

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **is_active**()
:ref:\`🔗\<class_EditorDebuggerSession_method_is_active\>\`

Returns `true`{.docutils .literal} if the debug session is currently
attached to a remote instance.

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **is_breaked**()
:ref:\`🔗\<class_EditorDebuggerSession_method_is_breaked\>\`

Returns `true`{.docutils .literal} if the attached remote instance is
currently in the debug loop.

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **is_debuggable**()
:ref:\`🔗\<class_EditorDebuggerSession_method_is_debuggable\>\`

Returns `true`{.docutils .literal} if the attached remote instance can
be debugged.

------------------------------------------------------------------------

\|void\| **remove_session_tab**(control:
:ref:\`Control\<class_Control\>\`)
:ref:\`🔗\<class_EditorDebuggerSession_method_remove_session_tab\>\`

Removes the given `control`{.docutils .literal} from the debug session
UI in the debugger bottom panel.

------------------------------------------------------------------------

\|void\| **send_message**(message: :ref:\`String\<class_String\>\`,
data: :ref:\`Array\<class_Array\>\` = \[\])
:ref:\`🔗\<class_EditorDebuggerSession_method_send_message\>\`

Sends the given `message`{.docutils .literal} to the attached remote
instance, optionally passing additionally `data`{.docutils .literal}.
See :ref:\`EngineDebugger\<class_EngineDebugger\>\` for how to retrieve
those messages.

------------------------------------------------------------------------

\|void\| **set_breakpoint**(path: :ref:\`String\<class_String\>\`, line:
:ref:\`int\<class_int\>\`, enabled: :ref:\`bool\<class_bool\>\`)
:ref:\`🔗\<class_EditorDebuggerSession_method_set_breakpoint\>\`

Enables or disables a specific breakpoint based on `enabled`{.docutils
.literal}, updating the Editor Breakpoint Panel accordingly.

------------------------------------------------------------------------

\|void\| **toggle_profiler**(profiler: :ref:\`String\<class_String\>\`,
enable: :ref:\`bool\<class_bool\>\`, data: :ref:\`Array\<class_Array\>\`
= \[\])
:ref:\`🔗\<class_EditorDebuggerSession_method_toggle_profiler\>\`

Toggle the given `profiler`{.docutils .literal} on the attached remote
instance, optionally passing additionally `data`{.docutils .literal}.
See :ref:\`EngineProfiler\<class_EngineProfiler\>\` for more details.
:::
:::::::
::::::::
