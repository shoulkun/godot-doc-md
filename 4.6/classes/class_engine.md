::::::::: document
  ------------- ------
  github_url:   hide
  ------------- ------

:::::::: {#engine .section}
[]{#class-engine}

# Engine

**Inherits:** :ref:\`Object\<class_Object\>\`

Provides access to engine properties.

::: {#description .classref-introduction-group .section}
## Description

The **Engine** singleton allows you to query and modify the project\'s
run-time parameters, such as frames per second, time scale, and others.
It also stores information about the current build of Godot, such as the
current version.
:::

::: {#properties .classref-reftable-group .section}
## Properties

  ------------------------------- ------------------------------------------------------------------------------------------- ----------------------------
  :ref:\`int\<class_int\>\`       :ref:\`max_fps\<class_Engine_property_max_fps\>\`                                           `0`{.docutils .literal}
  :ref:\`int\<class_int\>\`       :ref:\`max_physics_steps_per_frame\<class_Engine_property_max_physics_steps_per_frame\>\`   `8`{.docutils .literal}
  :ref:\`float\<class_float\>\`   :ref:\`physics_jitter_fix\<class_Engine_property_physics_jitter_fix\>\`                     `0.5`{.docutils .literal}
  :ref:\`int\<class_int\>\`       :ref:\`physics_ticks_per_second\<class_Engine_property_physics_ticks_per_second\>\`         `60`{.docutils .literal}
  :ref:\`bool\<class_bool\>\`     :ref:\`print_error_messages\<class_Engine_property_print_error_messages\>\`                 `true`{.docutils .literal}
  :ref:\`bool\<class_bool\>\`     :ref:\`print_to_stdout\<class_Engine_property_print_to_stdout\>\`                           `true`{.docutils .literal}
  :ref:\`float\<class_float\>\`   :ref:\`time_scale\<class_Engine_property_time_scale\>\`                                     `1.0`{.docutils .literal}
  ------------------------------- ------------------------------------------------------------------------------------------- ----------------------------
:::

::: {#methods .classref-reftable-group .section}
## Methods

  ------------------------------------------------------------------------------------ -----------------------------------------------------------------------------------------------------------------------------------------------------------------
  :ref:\`Array\<class_Array\>\`\[:ref:\`ScriptBacktrace\<class_ScriptBacktrace\>\`\]   :ref:\`capture_script_backtraces\<class_Engine_method_capture_script_backtraces\>\`(include_variables: :ref:\`bool\<class_bool\>\` = false) \|const\|
  :ref:\`String\<class_String\>\`                                                      :ref:\`get_architecture_name\<class_Engine_method_get_architecture_name\>\`() \|const\|
  :ref:\`Dictionary\<class_Dictionary\>\`                                              :ref:\`get_author_info\<class_Engine_method_get_author_info\>\`() \|const\|
  :ref:\`Array\<class_Array\>\`\[:ref:\`Dictionary\<class_Dictionary\>\`\]             :ref:\`get_copyright_info\<class_Engine_method_get_copyright_info\>\`() \|const\|
  :ref:\`Dictionary\<class_Dictionary\>\`                                              :ref:\`get_donor_info\<class_Engine_method_get_donor_info\>\`() \|const\|
  :ref:\`int\<class_int\>\`                                                            :ref:\`get_frames_drawn\<class_Engine_method_get_frames_drawn\>\`()
  :ref:\`float\<class_float\>\`                                                        :ref:\`get_frames_per_second\<class_Engine_method_get_frames_per_second\>\`() \|const\|
  :ref:\`Dictionary\<class_Dictionary\>\`                                              :ref:\`get_license_info\<class_Engine_method_get_license_info\>\`() \|const\|
  :ref:\`String\<class_String\>\`                                                      :ref:\`get_license_text\<class_Engine_method_get_license_text\>\`() \|const\|
  :ref:\`MainLoop\<class_MainLoop\>\`                                                  :ref:\`get_main_loop\<class_Engine_method_get_main_loop\>\`() \|const\|
  :ref:\`int\<class_int\>\`                                                            :ref:\`get_physics_frames\<class_Engine_method_get_physics_frames\>\`() \|const\|
  :ref:\`float\<class_float\>\`                                                        :ref:\`get_physics_interpolation_fraction\<class_Engine_method_get_physics_interpolation_fraction\>\`() \|const\|
  :ref:\`int\<class_int\>\`                                                            :ref:\`get_process_frames\<class_Engine_method_get_process_frames\>\`() \|const\|
  :ref:\`ScriptLanguage\<class_ScriptLanguage\>\`                                      :ref:\`get_script_language\<class_Engine_method_get_script_language\>\`(index: :ref:\`int\<class_int\>\`) \|const\|
  :ref:\`int\<class_int\>\`                                                            :ref:\`get_script_language_count\<class_Engine_method_get_script_language_count\>\`()
  :ref:\`Object\<class_Object\>\`                                                      :ref:\`get_singleton\<class_Engine_method_get_singleton\>\`(name: :ref:\`StringName\<class_StringName\>\`) \|const\|
  :ref:\`PackedStringArray\<class_PackedStringArray\>\`                                :ref:\`get_singleton_list\<class_Engine_method_get_singleton_list\>\`() \|const\|
  :ref:\`Dictionary\<class_Dictionary\>\`                                              :ref:\`get_version_info\<class_Engine_method_get_version_info\>\`() \|const\|
  :ref:\`String\<class_String\>\`                                                      :ref:\`get_write_movie_path\<class_Engine_method_get_write_movie_path\>\`() \|const\|
  :ref:\`bool\<class_bool\>\`                                                          :ref:\`has_singleton\<class_Engine_method_has_singleton\>\`(name: :ref:\`StringName\<class_StringName\>\`) \|const\|
  :ref:\`bool\<class_bool\>\`                                                          :ref:\`is_editor_hint\<class_Engine_method_is_editor_hint\>\`() \|const\|
  :ref:\`bool\<class_bool\>\`                                                          :ref:\`is_embedded_in_editor\<class_Engine_method_is_embedded_in_editor\>\`() \|const\|
  :ref:\`bool\<class_bool\>\`                                                          :ref:\`is_in_physics_frame\<class_Engine_method_is_in_physics_frame\>\`() \|const\|
  :ref:\`Error\<enum_@GlobalScope_Error\>\`                                           :ref:\`register_script_language\<class_Engine_method_register_script_language\>\`(language: :ref:\`ScriptLanguage\<class_ScriptLanguage\>\`)
  \|void\|                                                                             :ref:\`register_singleton\<class_Engine_method_register_singleton\>\`(name: :ref:\`StringName\<class_StringName\>\`, instance: :ref:\`Object\<class_Object\>\`)
  :ref:\`Error\<enum_@GlobalScope_Error\>\`                                           :ref:\`unregister_script_language\<class_Engine_method_unregister_script_language\>\`(language: :ref:\`ScriptLanguage\<class_ScriptLanguage\>\`)
  \|void\|                                                                             :ref:\`unregister_singleton\<class_Engine_method_unregister_singleton\>\`(name: :ref:\`StringName\<class_StringName\>\`)
  ------------------------------------------------------------------------------------ -----------------------------------------------------------------------------------------------------------------------------------------------------------------
:::

------------------------------------------------------------------------

::: {#property-descriptions .classref-descriptions-group .section}
## Property Descriptions

:ref:\`int\<class_int\>\` **max_fps** = `0`{.docutils .literal}
:ref:\`🔗\<class_Engine_property_max_fps\>\`

- \|void\| **set_max_fps**(value: :ref:\`int\<class_int\>\`)
- :ref:\`int\<class_int\>\` **get_max_fps**()

The maximum number of frames that can be rendered every second (FPS). A
value of `0`{.docutils .literal} means the framerate is uncapped.

Limiting the FPS can be useful to reduce the host machine\'s power
consumption, which reduces heat, noise emissions, and improves battery
life.

If
:ref:\`ProjectSettings.display/window/vsync/vsync_mode\<class_ProjectSettings_property_display/window/vsync/vsync_mode\>\`
is **Enabled** or **Adaptive**, the setting takes precedence and the max
FPS number cannot exceed the monitor\'s refresh rate. See also
:ref:\`DisplayServer.screen_get_refresh_rate()\<class_DisplayServer_method_screen_get_refresh_rate\>\`.

If
:ref:\`ProjectSettings.display/window/vsync/vsync_mode\<class_ProjectSettings_property_display/window/vsync/vsync_mode\>\`
is **Enabled**, on monitors with variable refresh rate enabled
(G-Sync/FreeSync), using an FPS limit a few frames lower than the
monitor\'s refresh rate will [reduce input lag while avoiding
tearing](https://blurbusters.com/howto-low-lag-vsync-on/){.reference
.external}. At higher refresh rates, the difference between the FPS
limit and the monitor refresh rate should be increased to ensure frames
to account for timing inaccuracies. The optimal formula for the FPS
limit value in this scenario is `r - (r * r) / 3600.0`{.docutils
.literal}, where `r`{.docutils .literal} is the monitor\'s refresh rate.

**Note:** The actual number of frames per second may still be below this
value if the CPU or GPU cannot keep up with the project\'s logic and
rendering.

**Note:** If
:ref:\`ProjectSettings.display/window/vsync/vsync_mode\<class_ProjectSettings_property_display/window/vsync/vsync_mode\>\`
is **Disabled**, limiting the FPS to a high value that can be
consistently reached on the system can reduce input lag compared to an
uncapped framerate. Since this works by ensuring the GPU load is lower
than 100%, this latency reduction is only effective in GPU-bottlenecked
scenarios, not CPU-bottlenecked scenarios.

------------------------------------------------------------------------

:ref:\`int\<class_int\>\` **max_physics_steps_per_frame** =
`8`{.docutils .literal}
:ref:\`🔗\<class_Engine_property_max_physics_steps_per_frame\>\`

- \|void\| **set_max_physics_steps_per_frame**(value:
  :ref:\`int\<class_int\>\`)
- :ref:\`int\<class_int\>\` **get_max_physics_steps_per_frame**()

The maximum number of physics steps that can be simulated each rendered
frame.

**Note:** The default value is tuned to prevent expensive physics
simulations from triggering even more expensive simulations
indefinitely. However, the game will appear to slow down if the
rendering FPS is less than `1 / max_physics_steps_per_frame`{.docutils
.literal} of
:ref:\`physics_ticks_per_second\<class_Engine_property_physics_ticks_per_second\>\`.
This occurs even if `delta`{.docutils .literal} is consistently used in
physics calculations. To avoid this, increase
:ref:\`max_physics_steps_per_frame\<class_Engine_property_max_physics_steps_per_frame\>\`
if you have increased
:ref:\`physics_ticks_per_second\<class_Engine_property_physics_ticks_per_second\>\`
significantly above its default value.

------------------------------------------------------------------------

:ref:\`float\<class_float\>\` **physics_jitter_fix** = `0.5`{.docutils
.literal} :ref:\`🔗\<class_Engine_property_physics_jitter_fix\>\`

- \|void\| **set_physics_jitter_fix**(value:
  :ref:\`float\<class_float\>\`)
- :ref:\`float\<class_float\>\` **get_physics_jitter_fix**()

How much physics ticks are synchronized with real time. If `0`{.docutils
.literal} or less, the ticks are fully synchronized. Higher values cause
the in-game clock to deviate more from the real clock, but they smooth
out framerate jitters.

**Note:** The default value of `0.5`{.docutils .literal} should be good
enough for most cases; values above `2`{.docutils .literal} could cause
the game to react to dropped frames with a noticeable delay and are not
recommended.

**Note:** When using a custom physics interpolation solution, or within
a network game, it\'s recommended to disable the physics jitter fix by
setting this property to `0`{.docutils .literal}.

------------------------------------------------------------------------

:ref:\`int\<class_int\>\` **physics_ticks_per_second** = `60`{.docutils
.literal} :ref:\`🔗\<class_Engine_property_physics_ticks_per_second\>\`

- \|void\| **set_physics_ticks_per_second**(value:
  :ref:\`int\<class_int\>\`)
- :ref:\`int\<class_int\>\` **get_physics_ticks_per_second**()

The number of fixed iterations per second. This controls how often
physics simulation and the
:ref:\`Node._physics_process()\<class_Node_private_method__physics_process\>\`
method are run.

CPU usage scales approximately with the physics tick rate. However, at
very low tick rates (usually below 30), physics behavior can break down.
Input can also become less responsive at low tick rates as there can be
a gap between input being registered, and the response on the next
physics tick. High tick rates give more accurate physics simulation,
particularly for fast moving objects. For example, racing games may
benefit from increasing the tick rate above the default 60.

See also :ref:\`max_fps\<class_Engine_property_max_fps\>\` and
:ref:\`ProjectSettings.physics/common/physics_ticks_per_second\<class_ProjectSettings_property_physics/common/physics_ticks_per_second\>\`.

**Note:** Only
:ref:\`max_physics_steps_per_frame\<class_Engine_property_max_physics_steps_per_frame\>\`
physics ticks may be simulated per rendered frame at most. If more
physics ticks have to be simulated per rendered frame to keep up with
rendering, the project will appear to slow down (even if
`delta`{.docutils .literal} is used consistently in physics
calculations). Therefore, it is recommended to also increase
:ref:\`max_physics_steps_per_frame\<class_Engine_property_max_physics_steps_per_frame\>\`
if increasing
:ref:\`physics_ticks_per_second\<class_Engine_property_physics_ticks_per_second\>\`
significantly above its default value.

**Note:** Consider enabling :doc:\`physics interpolation
\<../tutorials/physics/interpolation/index\>\` if you change
:ref:\`physics_ticks_per_second\<class_Engine_property_physics_ticks_per_second\>\`
to a value that is not a multiple of `60`{.docutils .literal}. Using
physics interpolation will avoid jittering when the monitor refresh rate
and physics update rate don\'t exactly match.

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **print_error_messages** = `true`{.docutils
.literal} :ref:\`🔗\<class_Engine_property_print_error_messages\>\`

- \|void\| **set_print_error_messages**(value:
  :ref:\`bool\<class_bool\>\`)
- :ref:\`bool\<class_bool\>\` **is_printing_error_messages**()

If `false`{.docutils .literal}, stops printing error and warning
messages to the console and editor Output log. This can be used to hide
error and warning messages during unit test suite runs. This property is
equivalent to the
:ref:\`ProjectSettings.application/run/disable_stderr\<class_ProjectSettings_property_application/run/disable_stderr\>\`
project setting.

**Note:** This property does not impact the editor\'s Errors tab when
running a project from the editor.

**Warning:** If set to `false`{.docutils .literal} anywhere in the
project, important error messages may be hidden even if they are emitted
from other scripts. In a `@tool`{.docutils .literal} script, this will
also impact the editor itself. Do *not* report bugs before ensuring
error messages are enabled (as they are by default).

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **print_to_stdout** = `true`{.docutils
.literal} :ref:\`🔗\<class_Engine_property_print_to_stdout\>\`

- \|void\| **set_print_to_stdout**(value: :ref:\`bool\<class_bool\>\`)
- :ref:\`bool\<class_bool\>\` **is_printing_to_stdout**()

If `false`{.docutils .literal}, stops printing messages (for example
using :ref:\`@GlobalScope.print()\<class_@GlobalScope_method_print\>\`)
to the console, log files, and editor Output log. This property is
equivalent to the
:ref:\`ProjectSettings.application/run/disable_stdout\<class_ProjectSettings_property_application/run/disable_stdout\>\`
project setting.

**Note:** This does not stop printing errors or warnings produced by
scripts to the console or log files, for more details see
:ref:\`print_error_messages\<class_Engine_property_print_error_messages\>\`.

------------------------------------------------------------------------

:ref:\`float\<class_float\>\` **time_scale** = `1.0`{.docutils .literal}
:ref:\`🔗\<class_Engine_property_time_scale\>\`

- \|void\| **set_time_scale**(value: :ref:\`float\<class_float\>\`)
- :ref:\`float\<class_float\>\` **get_time_scale**()

The speed multiplier at which the in-game clock updates, compared to
real time. For example, if set to `2.0`{.docutils .literal} the game
runs twice as fast, and if set to `0.5`{.docutils .literal} the game
runs half as fast.

This value affects :ref:\`Timer\<class_Timer\>\`,
:ref:\`SceneTreeTimer\<class_SceneTreeTimer\>\`, and all other
simulations that make use of `delta`{.docutils .literal} time (such as
:ref:\`Node._process()\<class_Node_private_method__process\>\` and
:ref:\`Node._physics_process()\<class_Node_private_method__physics_process\>\`).

**Note:** It\'s recommended to keep this property above `0.0`{.docutils
.literal}, as the game may behave unexpectedly otherwise.

**Note:** This does not affect audio playback speed. Use
:ref:\`AudioServer.playback_speed_scale\<class_AudioServer_property_playback_speed_scale\>\`
to adjust audio playback speed independently of
:ref:\`time_scale\<class_Engine_property_time_scale\>\`.

**Note:** This does not automatically adjust
:ref:\`physics_ticks_per_second\<class_Engine_property_physics_ticks_per_second\>\`.
With values above `1.0`{.docutils .literal} physics simulation may
become less precise, as each physics tick will stretch over a larger
period of engine time. If you\'re modifying
:ref:\`time_scale\<class_Engine_property_time_scale\>\` to speed up
simulation by a large factor, consider also increasing
:ref:\`physics_ticks_per_second\<class_Engine_property_physics_ticks_per_second\>\`
to make the simulation more reliable.
:::

------------------------------------------------------------------------

::: {#method-descriptions .classref-descriptions-group .section}
## Method Descriptions

:ref:\`Array\<class_Array\>\`\[:ref:\`ScriptBacktrace\<class_ScriptBacktrace\>\`\]
**capture_script_backtraces**(include_variables:
:ref:\`bool\<class_bool\>\` = false) \|const\|
:ref:\`🔗\<class_Engine_method_capture_script_backtraces\>\`

Captures and returns backtraces from all registered script languages.

By default, the returned
:ref:\`ScriptBacktrace\<class_ScriptBacktrace\>\` will only contain
stack frames in editor builds and debug builds. To enable them for
release builds as well, you need to enable
:ref:\`ProjectSettings.debug/settings/gdscript/always_track_call_stacks\<class_ProjectSettings_property_debug/settings/gdscript/always_track_call_stacks\>\`.

If `include_variables`{.docutils .literal} is `true`{.docutils
.literal}, the backtrace will also include the names and values of any
global variables (e.g. autoload singletons) at the point of the capture,
as well as local variables and class member variables at each stack
frame. This will however will only be respected when running the game
with a debugger attached, like when running the game from the editor. To
enable it for export builds as well, you need to enable
:ref:\`ProjectSettings.debug/settings/gdscript/always_track_local_variables\<class_ProjectSettings_property_debug/settings/gdscript/always_track_local_variables\>\`.

**Warning:** When `include_variables`{.docutils .literal} is
`true`{.docutils .literal}, any captured variables can potentially (e.g.
with GDScript backtraces) be their actual values, including any object
references. This means that storing such a
:ref:\`ScriptBacktrace\<class_ScriptBacktrace\>\` will prevent those
objects from being deallocated, so it\'s generally recommended not to do
so.

------------------------------------------------------------------------

:ref:\`String\<class_String\>\` **get_architecture_name**() \|const\|
:ref:\`🔗\<class_Engine_method_get_architecture_name\>\`

Returns the name of the CPU architecture the Godot binary was built for.
Possible return values include `"x86_64"`{.docutils .literal},
`"x86_32"`{.docutils .literal}, `"arm64"`{.docutils .literal},
`"arm32"`{.docutils .literal}, `"rv64"`{.docutils .literal},
`"ppc64"`{.docutils .literal}, `"loongarch64"`{.docutils .literal},
`"wasm64"`{.docutils .literal}, and `"wasm32"`{.docutils .literal}.

To detect whether the current build is 64-bit, or the type of
architecture, don\'t use the architecture name. Instead, use
:ref:\`OS.has_feature()\<class_OS_method_has_feature\>\` to check for
the `"64"`{.docutils .literal} feature tag, or tags such as
`"x86"`{.docutils .literal} or `"arm"`{.docutils .literal}. See the
:doc:\`Feature Tags \<../tutorials/export/feature_tags\>\` documentation
for more details.

**Note:** This method does *not* return the name of the system\'s CPU
architecture (like
:ref:\`OS.get_processor_name()\<class_OS_method_get_processor_name\>\`).
For example, when running an `x86_32`{.docutils .literal} Godot binary
on an `x86_64`{.docutils .literal} system, the returned value will still
be `"x86_32"`{.docutils .literal}.

------------------------------------------------------------------------

:ref:\`Dictionary\<class_Dictionary\>\` **get_author_info**() \|const\|
:ref:\`🔗\<class_Engine_method_get_author_info\>\`

Returns the engine author information as a
:ref:\`Dictionary\<class_Dictionary\>\`, where each entry is an
:ref:\`Array\<class_Array\>\` of strings with the names of notable
contributors to the Godot Engine: `lead_developers`{.docutils .literal},
`founders`{.docutils .literal}, `project_managers`{.docutils .literal},
and `developers`{.docutils .literal}.

------------------------------------------------------------------------

:ref:\`Array\<class_Array\>\`\[:ref:\`Dictionary\<class_Dictionary\>\`\]
**get_copyright_info**() \|const\|
:ref:\`🔗\<class_Engine_method_get_copyright_info\>\`

Returns an :ref:\`Array\<class_Array\>\` of dictionaries with copyright
information for every component of Godot\'s source code.

Every :ref:\`Dictionary\<class_Dictionary\>\` contains a
`name`{.docutils .literal} identifier, and a `parts`{.docutils .literal}
array of dictionaries. It describes the component in detail with the
following entries:

- `files`{.docutils .literal} - :ref:\`Array\<class_Array\>\` of file
  paths from the source code affected by this component;
- `copyright`{.docutils .literal} - :ref:\`Array\<class_Array\>\` of
  owners of this component;
- `license`{.docutils .literal} - The license applied to this component
  (such as
  \"[Expat](https://en.wikipedia.org/wiki/MIT_License#Ambiguity_and_variants){.reference
  .external}\" or
  \"[CC-BY-4.0](https://creativecommons.org/licenses/by/4.0/){.reference
  .external}\").

------------------------------------------------------------------------

:ref:\`Dictionary\<class_Dictionary\>\` **get_donor_info**() \|const\|
:ref:\`🔗\<class_Engine_method_get_donor_info\>\`

Returns a :ref:\`Dictionary\<class_Dictionary\>\` of categorized donor
names. Each entry is an :ref:\`Array\<class_Array\>\` of strings:

{`platinum_sponsors`{.docutils .literal}, `gold_sponsors`{.docutils
.literal}, `silver_sponsors`{.docutils .literal},
`bronze_sponsors`{.docutils .literal}, `mini_sponsors`{.docutils
.literal}, `gold_donors`{.docutils .literal}, `silver_donors`{.docutils
.literal}, `bronze_donors`{.docutils .literal}}

------------------------------------------------------------------------

:ref:\`int\<class_int\>\` **get_frames_drawn**()
:ref:\`🔗\<class_Engine_method_get_frames_drawn\>\`

Returns the total number of frames drawn since the engine started.

**Note:** On headless platforms, or if rendering is disabled with
[`--disable-render-loop`{.docutils .literal}](.pre) via command line,
this method always returns `0`{.docutils .literal}. See also
:ref:\`get_process_frames()\<class_Engine_method_get_process_frames\>\`.

------------------------------------------------------------------------

:ref:\`float\<class_float\>\` **get_frames_per_second**() \|const\|
:ref:\`🔗\<class_Engine_method_get_frames_per_second\>\`

Returns the average frames rendered every second (FPS), also known as
the framerate.

------------------------------------------------------------------------

:ref:\`Dictionary\<class_Dictionary\>\` **get_license_info**() \|const\|
:ref:\`🔗\<class_Engine_method_get_license_info\>\`

Returns a :ref:\`Dictionary\<class_Dictionary\>\` of licenses used by
Godot and included third party components. Each entry is a license name
(such as
\"[Expat](https://en.wikipedia.org/wiki/MIT_License#Ambiguity_and_variants){.reference
.external}\") and its associated text.

------------------------------------------------------------------------

:ref:\`String\<class_String\>\` **get_license_text**() \|const\|
:ref:\`🔗\<class_Engine_method_get_license_text\>\`

Returns the full Godot license text.

------------------------------------------------------------------------

:ref:\`MainLoop\<class_MainLoop\>\` **get_main_loop**() \|const\|
:ref:\`🔗\<class_Engine_method_get_main_loop\>\`

Returns the instance of the :ref:\`MainLoop\<class_MainLoop\>\`. This is
usually the main :ref:\`SceneTree\<class_SceneTree\>\` and is the same
as :ref:\`Node.get_tree()\<class_Node_method_get_tree\>\`.

**Note:** The type instantiated as the main loop can changed with
:ref:\`ProjectSettings.application/run/main_loop_type\<class_ProjectSettings_property_application/run/main_loop_type\>\`.

------------------------------------------------------------------------

:ref:\`int\<class_int\>\` **get_physics_frames**() \|const\|
:ref:\`🔗\<class_Engine_method_get_physics_frames\>\`

Returns the total number of frames passed since the engine started. This
number is increased every **physics frame**. See also
:ref:\`get_process_frames()\<class_Engine_method_get_process_frames\>\`.

This method can be used to run expensive logic less often without
relying on a :ref:\`Timer\<class_Timer\>\`:

------------------------------------------------------------------------

:ref:\`float\<class_float\>\` **get_physics_interpolation_fraction**()
\|const\|
:ref:\`🔗\<class_Engine_method_get_physics_interpolation_fraction\>\`

Returns the fraction through the current physics tick we are at the time
of rendering the frame. This can be used to implement fixed timestep
interpolation.

------------------------------------------------------------------------

:ref:\`int\<class_int\>\` **get_process_frames**() \|const\|
:ref:\`🔗\<class_Engine_method_get_process_frames\>\`

Returns the total number of frames passed since the engine started. This
number is increased every **process frame**, regardless of whether the
render loop is enabled. See also
:ref:\`get_frames_drawn()\<class_Engine_method_get_frames_drawn\>\` and
:ref:\`get_physics_frames()\<class_Engine_method_get_physics_frames\>\`.

This method can be used to run expensive logic less often without
relying on a :ref:\`Timer\<class_Timer\>\`:

------------------------------------------------------------------------

:ref:\`ScriptLanguage\<class_ScriptLanguage\>\`
**get_script_language**(index: :ref:\`int\<class_int\>\`) \|const\|
:ref:\`🔗\<class_Engine_method_get_script_language\>\`

Returns an instance of a :ref:\`ScriptLanguage\<class_ScriptLanguage\>\`
with the given `index`{.docutils .literal}.

------------------------------------------------------------------------

:ref:\`int\<class_int\>\` **get_script_language_count**()
:ref:\`🔗\<class_Engine_method_get_script_language_count\>\`

Returns the number of available script languages. Use with
:ref:\`get_script_language()\<class_Engine_method_get_script_language\>\`.

------------------------------------------------------------------------

:ref:\`Object\<class_Object\>\` **get_singleton**(name:
:ref:\`StringName\<class_StringName\>\`) \|const\|
:ref:\`🔗\<class_Engine_method_get_singleton\>\`

Returns the global singleton with the given `name`{.docutils .literal},
or `null`{.docutils .literal} if it does not exist. Often used for
plugins. See also
:ref:\`has_singleton()\<class_Engine_method_has_singleton\>\` and
:ref:\`get_singleton_list()\<class_Engine_method_get_singleton_list\>\`.

**Note:** Global singletons are not the same as autoloaded nodes, which
are configurable in the project settings.

------------------------------------------------------------------------

:ref:\`PackedStringArray\<class_PackedStringArray\>\`
**get_singleton_list**() \|const\|
:ref:\`🔗\<class_Engine_method_get_singleton_list\>\`

Returns a list of names of all available global singletons. See also
:ref:\`get_singleton()\<class_Engine_method_get_singleton\>\`.

------------------------------------------------------------------------

:ref:\`Dictionary\<class_Dictionary\>\` **get_version_info**() \|const\|
:ref:\`🔗\<class_Engine_method_get_version_info\>\`

Returns the current engine version information as a
:ref:\`Dictionary\<class_Dictionary\>\` containing the following
entries:

- `major`{.docutils .literal} - Major version number as an int;
- `minor`{.docutils .literal} - Minor version number as an int;
- `patch`{.docutils .literal} - Patch version number as an int;
- `hex`{.docutils .literal} - Full version encoded as a hexadecimal int
  with one byte (2 hex digits) per number (see example below);
- `status`{.docutils .literal} - Status (such as \"beta\", \"rc1\",
  \"rc2\", \"stable\", etc.) as a String;
- `build`{.docutils .literal} - Build name (e.g. \"custom_build\") as a
  String;
- `hash`{.docutils .literal} - Full Git commit hash as a String;
- `timestamp`{.docutils .literal} - Holds the Git commit date UNIX
  timestamp in seconds as an int, or `0`{.docutils .literal} if
  unavailable;
- `string`{.docutils .literal} - `major`{.docutils .literal},
  `minor`{.docutils .literal}, `patch`{.docutils .literal},
  `status`{.docutils .literal}, and `build`{.docutils .literal} in a
  single String.

The `hex`{.docutils .literal} value is encoded as follows, from left to
right: one byte for the major, one byte for the minor, one byte for the
patch version. For example, \"3.1.12\" would be `0x03010C`{.docutils
.literal}.

**Note:** The `hex`{.docutils .literal} value is still an
:ref:\`int\<class_int\>\` internally, and printing it will give you its
decimal representation, which is not particularly meaningful. Use
hexadecimal literals for quick version comparisons from code:

------------------------------------------------------------------------

:ref:\`String\<class_String\>\` **get_write_movie_path**() \|const\|
:ref:\`🔗\<class_Engine_method_get_write_movie_path\>\`

Returns the path to the :ref:\`MovieWriter\<class_MovieWriter\>\`\'s
output file, or an empty string if the engine wasn\'t started in Movie
Maker mode. The default path can be changed in
:ref:\`ProjectSettings.editor/movie_writer/movie_file\<class_ProjectSettings_property_editor/movie_writer/movie_file\>\`.

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **has_singleton**(name:
:ref:\`StringName\<class_StringName\>\`) \|const\|
:ref:\`🔗\<class_Engine_method_has_singleton\>\`

Returns `true`{.docutils .literal} if a singleton with the given
`name`{.docutils .literal} exists in the global scope. See also
:ref:\`get_singleton()\<class_Engine_method_get_singleton\>\`.

**Note:** Global singletons are not the same as autoloaded nodes, which
are configurable in the project settings.

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **is_editor_hint**() \|const\|
:ref:\`🔗\<class_Engine_method_is_editor_hint\>\`

Returns `true`{.docutils .literal} if the script is currently running
inside the editor, otherwise returns `false`{.docutils .literal}. This
is useful for `@tool`{.docutils .literal} scripts to conditionally draw
editor helpers, or prevent accidentally running \"game\" code that would
affect the scene state while in the editor:

See :doc:\`Running code in the editor
\<../tutorials/plugins/running_code_in_the_editor\>\` in the
documentation for more information.

**Note:** To detect whether the script is running on an editor *build*
(such as when pressing :kbd:\`F5\`), use
:ref:\`OS.has_feature()\<class_OS_method_has_feature\>\` with the
`"editor"`{.docutils .literal} argument instead.
[`OS.has_feature("editor")`{.docutils .literal}](.pre) evaluate to
`true`{.docutils .literal} both when the script is running in the editor
and when running the project from the editor, but returns
`false`{.docutils .literal} when run from an exported project.

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **is_embedded_in_editor**() \|const\|
:ref:\`🔗\<class_Engine_method_is_embedded_in_editor\>\`

Returns `true`{.docutils .literal} if the engine is running embedded in
the editor. This is useful to prevent attempting to update window mode
or window flags that are not supported when running the project embedded
in the editor.

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **is_in_physics_frame**() \|const\|
:ref:\`🔗\<class_Engine_method_is_in_physics_frame\>\`

Returns `true`{.docutils .literal} if the engine is inside the fixed
physics process step of the main loop.

``` literal-block

func _enter_tree():
    # Depending on when the node is added to the tree,
    # prints either "true" or "false".
    print(Engine.is_in_physics_frame())

func _process(delta):
    print(Engine.is_in_physics_frame()) # Prints false

func _physics_process(delta):
    print(Engine.is_in_physics_frame()) # Prints true
```

------------------------------------------------------------------------

:ref:\`Error\<enum_@GlobalScope_Error\>\`
**register_script_language**(language:
:ref:\`ScriptLanguage\<class_ScriptLanguage\>\`)
:ref:\`🔗\<class_Engine_method_register_script_language\>\`

Registers a :ref:\`ScriptLanguage\<class_ScriptLanguage\>\` instance to
be available with `ScriptServer`{.docutils .literal}.

Returns:

- :ref:\`@GlobalScope.OK\<class_@GlobalScope_constant_OK\>\` on
  success;
- :ref:\`@GlobalScope.ERR_UNAVAILABLE\<class_@GlobalScope_constant_ERR_UNAVAILABLE\>\`
  if `ScriptServer`{.docutils .literal} has reached the limit and cannot
  register any new language;
- :ref:\`@GlobalScope.ERR_ALREADY_EXISTS\<class_@GlobalScope_constant_ERR_ALREADY_EXISTS\>\`
  if `ScriptServer`{.docutils .literal} already contains a language with
  similar extension/name/type.

------------------------------------------------------------------------

\|void\| **register_singleton**(name:
:ref:\`StringName\<class_StringName\>\`, instance:
:ref:\`Object\<class_Object\>\`)
:ref:\`🔗\<class_Engine_method_register_singleton\>\`

Registers the given :ref:\`Object\<class_Object\>\` `instance`{.docutils
.literal} as a singleton, available globally under `name`{.docutils
.literal}. Useful for plugins.

------------------------------------------------------------------------

:ref:\`Error\<enum_@GlobalScope_Error\>\`
**unregister_script_language**(language:
:ref:\`ScriptLanguage\<class_ScriptLanguage\>\`)
:ref:\`🔗\<class_Engine_method_unregister_script_language\>\`

Unregisters the :ref:\`ScriptLanguage\<class_ScriptLanguage\>\` instance
from `ScriptServer`{.docutils .literal}.

Returns:

- :ref:\`@GlobalScope.OK\<class_@GlobalScope_constant_OK\>\` on
  success;
- :ref:\`@GlobalScope.ERR_DOES_NOT_EXIST\<class_@GlobalScope_constant_ERR_DOES_NOT_EXIST\>\`
  if the language is not registered in `ScriptServer`{.docutils
  .literal}.

------------------------------------------------------------------------

\|void\| **unregister_singleton**(name:
:ref:\`StringName\<class_StringName\>\`)
:ref:\`🔗\<class_Engine_method_unregister_singleton\>\`

Removes the singleton registered under `name`{.docutils .literal}. The
singleton object is *not* freed. Only works with user-defined singletons
registered with
:ref:\`register_singleton()\<class_Engine_method_register_singleton\>\`.
:::
::::::::
:::::::::
