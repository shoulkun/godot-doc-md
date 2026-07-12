:::::::::::::::: {#command-line-tutorial .document}
[]{#doc-command-line-tutorial}

# Command line tutorial {#command-line-tutorial .title}

Some developers like using the command line extensively. Godot is
designed to be friendly to them, so here are the steps for working
entirely from the command line. Given the engine relies on almost no
external libraries, initialization times are pretty fast, making it
suitable for this workflow.

::: {.admonition .note}
Note

On Windows and Linux, you can run a Godot binary in a terminal by
specifying its relative or absolute path.

On macOS, the process is different due to Godot being contained within a
`.app`{.docutils .literal} bundle (which is a *folder*, not a file). To
run a Godot binary from a terminal on macOS, you have to `cd`{.docutils
.literal} to the folder where the Godot application bundle is located,
then run `Godot.app/Contents/MacOS/Godot`{.docutils .literal} followed
by any command line arguments. If you\'ve renamed the application bundle
from `Godot`{.docutils .literal} to another name, make sure to edit this
command line accordingly.
:::

::: {#command-line-reference .section}
# Command line reference

**Legend**

- release
  Available in editor builds, debug export templates and release export
  templates.
- debug
  Available in editor builds and debug export templates only.
- extended
  Only available in editor builds, and export templates compiled with
  `disable_path_overrides=false`{.docutils .literal}.
- editor
  Only available in editor builds.

Note that unknown command line arguments have no effect whatsoever. The
engine will **not** warn you when using a command line argument that
doesn\'t exist with a given build type.

**General options**

  -------------------------- ----------------------------------------------------
  Command                    Description

  [`-h`{.docutils            release
  .literal}](.pre),          
  [`--help`{.docutils        Display the list of command line options.
  .literal}](.pre)           

  [`--version`{.docutils     release
  .literal}](.pre)           
                             Display the version string.

  [`-v`{.docutils            release
  .literal}](.pre),          
  [`--verbose`{.docutils     Use verbose stdout mode.
  .literal}](.pre)           

  [`-q`{.docutils            release
  .literal}](.pre),          
  [`--quiet`{.docutils       Quiet mode, silences stdout messages. Errors are
  .literal}](.pre)           still displayed.

  [`--no-header`{.docutils   release
  .literal}](.pre)           
                             Do not print engine version and rendering method
                             header on startup.
  -------------------------- ----------------------------------------------------

**Run options**

  --------------------------------------------- ----------------------------------------------------------------------------
  Command                                       Description

  [`--`{.docutils .literal}](.pre),             release
  `++`{.docutils .literal}                      
                                                Separator for user-provided arguments. Following arguments are not used by
                                                the engine, but can be read from `OS.get_cmdline_user_args()`{.docutils
                                                .literal}.

  [`-e`{.docutils .literal}](.pre),             editor
  [`--editor`{.docutils .literal}](.pre)        
                                                Start the editor instead of running the scene.

  [`-p`{.docutils .literal}](.pre),             editor
  [`--project-manager`{.docutils                
  .literal}](.pre)                              Start the Project Manager, even if a project is auto-detected.

  [`--recovery-mode`{.docutils .literal}](.pre) editor
                                                
                                                \"Start the editor in recovery mode, which disables features that can
                                                typically cause startup crashes, such as tool scripts, editor plugins,
                                                GDExtension addons, and others.

  [`--debug-server`{.docutils                   editor
  .literal}](.pre)` <uri>`{.docutils .literal}  
                                                Start the editor debug server ([`<protocol>://<host/IP>[:<port>]`{.docutils
                                                .literal}]{.pre}, e.g. [`tcp://127.0.0.1:6007`{.docutils .literal}](.pre))

  [`--dap-port`{.docutils                       editor
  .literal}](.pre)` <port>`{.docutils .literal} 
                                                Use the specified port for the GDScript Debug Adapter Protocol. Recommended
                                                port range `[1024, 49151]`{.docutils .literal}.

  [`--lsp-port`{.docutils                       editor
  .literal}](.pre)` <port>`{.docutils .literal} 
                                                Use the specified port for the GDScript Language Server Protocol.
                                                Recommended port range `[1024, 49151]`{.docutils .literal}.

  [`--quit`{.docutils .literal}](.pre)          release
                                                
                                                Quit after the first iteration.

  [`--quit-after`{.docutils .literal}](.pre)    release
                                                
                                                Quit after the given number of iterations. Set to 0 to disable.

  [`-l`{.docutils .literal}](.pre),             release
  [`--language`{.docutils                       
  .literal}](.pre)` <locale>`{.docutils         Use a specific locale. `<locale>`{.docutils .literal} follows the format
  .literal}                                     `language_Script_COUNTRY_VARIANT`{.docutils .literal} where language is a 2
                                                or 3-letter language code in lowercase and the rest is optional. See
                                                :ref:\`doc_locales\` for more details.

  [`--path`{.docutils                           extended
  .literal}](.pre)` <directory>`{.docutils      
  .literal}                                     Path to a project (`<directory>`{.docutils .literal} must contain a
                                                \"project.godot\" file).

  [`--scene`{.docutils                          extended
  .literal}](.pre)` <path>`{.docutils .literal} 
                                                Path or UID of a scene in the project that should be started.

  [`--main-pack`{.docutils                      extended
  .literal}](.pre)` <file>`{.docutils .literal} 
                                                Path to a pack (.pck) file to load.

  [`--render-thread`{.docutils                  release
  .literal}](.pre)` <mode>`{.docutils .literal} 
                                                Render thread mode (\"unsafe\", \"safe\", \"separate\"). See :ref:\`Thread
                                                Model
                                                \<class_ProjectSettings_property_rendering/driver/threads/thread_model\>\`
                                                for more details.

  [`--remote-fs`{.docutils                      release
  .literal}](.pre)` <address>`{.docutils        
  .literal}                                     Remote filesystem ([`<host/IP>[:<port>]`{.docutils .literal}]{.pre}
                                                address).

  [`--remote-fs-password`{.docutils             release
  .literal}](.pre)` <password>`{.docutils       
  .literal}                                     Password for remote filesystem.

  [`--audio-driver`{.docutils                   release
  .literal}](.pre)` <driver>`{.docutils         
  .literal}                                     Audio driver. Use [`--help`{.docutils .literal}](.pre) first to display the
                                                list of available drivers.

  [`--display-driver`{.docutils                 release
  .literal}](.pre)` <driver>`{.docutils         
  .literal}                                     Display driver (and rendering driver). Use [`--help`{.docutils
                                                .literal}](.pre) first to display the list of available drivers.

  [`--audio-output-latency`{.docutils           release
  .literal}](.pre)` <ms>`{.docutils .literal}   
                                                Override audio output latency in milliseconds (default is 15 ms). Lower
                                                values make sound playback more reactive but increase CPU usage, and may
                                                result in audio cracking if the CPU can\'t keep up.

  [`--rendering-method`{.docutils               release
  .literal}](.pre)` <renderer>`{.docutils       
  .literal}                                     Renderer name. Requires driver support.

  [`--rendering-driver`{.docutils               release
  .literal}](.pre)` <driver>`{.docutils         
  .literal}                                     Rendering driver (depends on display driver). Use [`--help`{.docutils
                                                .literal}](.pre) first to display the list of available drivers.

  [`--gpu-index`{.docutils                      release
  .literal}](.pre)` <device_index>`{.docutils   
  .literal}                                     Use a specific GPU (run with [`--verbose`{.docutils .literal}](.pre) to get
                                                available device list).

  [`--text-driver`{.docutils                    release
  .literal}](.pre)` <driver>`{.docutils         
  .literal}                                     Text driver (Fonts, BiDi, shaping).

  [`--tablet-driver`{.docutils                  release
  .literal}](.pre)` <driver>`{.docutils         
  .literal}                                     Pen tablet input driver.

  [`--headless`{.docutils .literal}](.pre)      release
                                                
                                                Enable headless mode ([`--display-driver`{.docutils
                                                .literal}](.pre)` headless `{.docutils .literal}[`--audio-driver`{.docutils
                                                .literal}](.pre)` Dummy`{.docutils .literal}). Useful for servers and with
                                                [`--script`{.docutils .literal}](.pre).

  [`--log-file`{.docutils .literal}](.pre)      release
                                                
                                                Write output/error log to the specified path instead of the default location
                                                defined by the project. `<file>`{.docutils .literal} path should be absolute
                                                or relative to the project directory.

  [`--write-movie`{.docutils                    release
  .literal}](.pre)` <file>`{.docutils .literal} 
                                                Run the engine in a way that a movie is written (usually with .avi or .png
                                                extension). [`--fixed-fps`{.docutils .literal}](.pre) is forced when
                                                enabled, but can be used to change movie FPS. [`--disable-vsync`{.docutils
                                                .literal}](.pre) can speed up movie writing but makes interaction more
                                                difficult. [`--quit-after`{.docutils .literal}](.pre) can be used to specify
                                                the number of frames to write.
  --------------------------------------------- ----------------------------------------------------------------------------

**Display options**

  ------------------------------------------ ------------------------------------------------
  Command                                    Description

  [`-f`{.docutils .literal}](.pre),          release
  [`--fullscreen`{.docutils .literal}](.pre) 
                                             Request fullscreen mode.

  [`-m`{.docutils .literal}](.pre),          release
  [`--maximized`{.docutils .literal}](.pre)  
                                             Request a maximized window.

  [`-w`{.docutils .literal}](.pre),          release
  [`--windowed`{.docutils .literal}](.pre)   
                                             Request windowed mode.

  [`-t`{.docutils .literal}](.pre),          release
  [`--always-on-top`{.docutils               
  .literal}](.pre)                           Request an always-on-top window.

  [`--resolution`{.docutils                  release
  .literal}](.pre)` <W>x<H>`{.docutils       
  .literal}                                  Request window resolution.

  [`--position`{.docutils                    release
  .literal}](.pre)` `{.docutils              
  .literal}[`<X>,<Y>`{.docutils              Request window position.
  .literal}](.pre)                           

  [`--screen`{.docutils                      release
  .literal}](.pre)` <N>`{.docutils .literal} 
                                             Request window screen.

  [`--single-window`{.docutils               release
  .literal}](.pre)                           
                                             Use a single window (no separate subwindows).

  [`--xr-mode`{.docutils                     release
  .literal}](.pre)` <mode>`{.docutils        
  .literal}                                  Select XR mode (\"default\", \"off\", \"on\").

  [`--wid`{.docutils                         release
  .literal}](.pre)` <window_id>`{.docutils   
  .literal}                                  Request parented to window.

  [`--accessibility`{.docutils               release
  .literal}](.pre)` <mode>`{.docutils        
  .literal}                                  Select accessibility mode \[\'auto\" (when
                                             screen reader is running, default), \"always\",
                                             \"disabled\'\].
  ------------------------------------------ ------------------------------------------------

**Debug options**

  ------------------------------------------ -------------------------------------------------------------------------------------------------------------------
  Command                                    Description

  [`-d`{.docutils .literal}](.pre),          release
  [`--debug`{.docutils .literal}](.pre)      
                                             Debug (local stdout debugger).

  [`-b`{.docutils .literal}](.pre),          release
  [`--breakpoints`{.docutils                 
  .literal}](.pre)                           Breakpoint list as source::line comma-separated pairs, no spaces (use `%20`{.docutils .literal} instead).

  [`--ignore-error-breaks`{.docutils         release
  .literal}](.pre)                           
                                             If debugger is connected, prevents sending error breakpoints.

  [`--profiling`{.docutils .literal}](.pre)  release
                                             
                                             Enable profiling in the script debugger.

  [`--gpu-profile`{.docutils                 release
  .literal}](.pre)                           
                                             Show a GPU profile of the tasks that took the most time during frame rendering.

  [`--gpu-validation`{.docutils              release
  .literal}](.pre)                           
                                             Enable graphics API :ref:\`validation layers \<doc_vulkan_validation_layers\>\` for debugging.

  [`--gpu-abort`{.docutils .literal}](.pre)  debug
                                             
                                             Abort on GPU errors (usually validation layer errors), may help see the problem if your system freezes.

  [`--generate-spirv-debug-info`{.docutils   debug
  .literal}](.pre)                           
                                             Generate SPIR-V debug information. This allows source-level shader debugging with RenderDoc.

  [`--extra-gpu-memory-tracking`{.docutils   debug
  .literal}](.pre)                           
                                             Enables additional memory tracking (see class reference for RenderingDevice.get_driver_and_device_memory_report()
                                             and linked methods). Currently only implemented for Vulkan. Enabling this feature may cause crashes on some systems
                                             due to buggy drivers or bugs in the Vulkan Loader. See
                                             [https://github.com/godotengine/godot/issues/95967](https://github.com/godotengine/godot/issues/95967){.reference
                                             .external}

  [`--accurate-breadcrumbs`{.docutils        debug
  .literal}](.pre)                           
                                             Force barriers between breadcrumbs. Useful for narrowing down a command causing GPU resets. Currently only
                                             implemented for Vulkan.

  [`--remote-debug`{.docutils                release
  .literal}](.pre)` <uri>`{.docutils         
  .literal}                                  Remote debug ([`<protocol>://<host/IP>[:<port>]`{.docutils .literal}]{.pre}, e.g. [`tcp://127.0.0.1:6007`{.docutils
                                             .literal}](.pre)).

  [`--single-threaded-scene`{.docutils       release
  .literal}](.pre)                           
                                             Scene tree runs in single-threaded mode. Sub-thread groups are disabled and run on the main thread.

  [`--debug-collisions`{.docutils            debug
  .literal}](.pre)                           
                                             Show collision shapes when running the scene.

  [`--debug-paths`{.docutils                 debug
  .literal}](.pre)                           
                                             Show path lines when running the scene.

  [`--debug-navigation`{.docutils            debug
  .literal}](.pre)                           
                                             Show navigation polygons when running the scene.

  [`--debug-avoidance`{.docutils             debug
  .literal}](.pre)                           
                                             Show navigation avoidance debug visuals when running the scene.

  [`--debug-stringnames`{.docutils           debug
  .literal}](.pre)                           
                                             Print all StringName allocations to stdout when the engine quits.

  [`--debug-canvas-item-redraw`{.docutils    debug
  .literal}](.pre)                           
                                             Display a rectangle each time a canvas item requests a redraw (useful to troubleshoot low processor mode).

  [`--max-fps`{.docutils                     release
  .literal}](.pre)` <fps>`{.docutils         
  .literal}                                  Set a maximum number of frames per second rendered (can be used to limit power usage). A value of 0 results in
                                             unlimited framerate.

  [`--frame-delay`{.docutils                 release
  .literal}](.pre)` <ms>`{.docutils          
  .literal}                                  Simulate high CPU load (delay each frame by \<ms\> milliseconds). Do not use as a FPS limiter; use
                                             [`--max-fps`{.docutils .literal}](.pre) instead.

  [`--time-scale`{.docutils                  release
  .literal}](.pre)` <scale>`{.docutils       
  .literal}                                  Force time scale (higher values are faster, 1.0 is normal speed).

  [`--disable-vsync`{.docutils               release
  .literal}](.pre)                           
                                             Forces disabling of vertical synchronization, even if enabled in the project settings. Does not override
                                             driver-level V-Sync enforcement.

  [`--disable-render-loop`{.docutils         release
  .literal}](.pre)                           
                                             Disable render loop so rendering only occurs when called explicitly from script.

  [`--disable-crash-handler`{.docutils       release
  .literal}](.pre)                           
                                             Disable crash handler when supported by the platform code.

  [`--fixed-fps`{.docutils                   release
  .literal}](.pre)` <fps>`{.docutils         
  .literal}                                  Force a fixed number of frames per second. This setting disables real-time synchronization.

  [`--delta-smoothing`{.docutils             release
  .literal}](.pre)` <enable>`{.docutils      
  .literal}                                  Enable or disable frame delta smoothing (\"enable\", \"disable\").

  [`--print-fps`{.docutils .literal}](.pre)  release
                                             
                                             Print the frames per second to the stdout.

  [`--editor-pseudolocalization`{.docutils   editor
  .literal}](.pre)                           
                                             Enable pseudolocalization for the editor and the project manager.
  ------------------------------------------ -------------------------------------------------------------------------------------------------------------------

**Standalone tools**

  ---------------------------------------------------------------- -------------------------------------------------
  Command                                                          Description

  [`-s`{.docutils .literal}](.pre), [`--script`{.docutils          extended
  .literal}](.pre)` <script>`{.docutils .literal}                  
                                                                   Run a script. `<script>`{.docutils .literal} must
                                                                   be a resource path relative to the project
                                                                   (`myscript.gd`{.docutils .literal} will be
                                                                   interpreted as [`res://my_script.gd`{.docutils
                                                                   .literal}](.pre)) or an absolute filesystem path
                                                                   (for example, on Windows:
                                                                   [`C:/tmp/my_script.gd`{.docutils
                                                                   .literal}](.pre)).

  [`--main-loop`{.docutils                                         extended
  .literal}](.pre)` <main_loop_name>`{.docutils .literal}          
                                                                   Run a MainLoop specified by its global class
                                                                   name.

  [`--check-only`{.docutils .literal}](.pre)                       extended
                                                                   
                                                                   Only parse for errors and quit (use with
                                                                   [`--script`{.docutils .literal}](.pre)).

  [`--import`{.docutils .literal}](.pre)                           editor
                                                                   
                                                                   Starts the editor, waits for any resources to be
                                                                   imported, and then quits. Implies
                                                                   [`--editor`{.docutils .literal}](.pre) and
                                                                   [`--quit`{.docutils .literal}](.pre).

  [`--export-release`{.docutils                                    editor
  .literal}](.pre)` <preset> <path>`{.docutils .literal}           
                                                                   Export the project in release mode using the
                                                                   given preset and output path. The preset name
                                                                   should match one defined in
                                                                   \"export_presets.cfg\". `<path>`{.docutils
                                                                   .literal} should be absolute or relative to the
                                                                   project directory, and include the filename for
                                                                   the binary (e.g. \"builds/game.exe\"). The target
                                                                   directory must exist.

  [`--export-debug`{.docutils                                      editor
  .literal}](.pre)` <preset> <path>`{.docutils .literal}           
                                                                   Like [`--export-release`{.docutils
                                                                   .literal}](.pre), but use debug template. Implies
                                                                   [`--import`{.docutils .literal}](.pre).

  [`--export-pack`{.docutils                                       editor
  .literal}](.pre)` <preset> <path>`{.docutils .literal}           
                                                                   Like [`--export-release`{.docutils
                                                                   .literal}](.pre), but only export the game pack
                                                                   for the given preset. The `<path>`{.docutils
                                                                   .literal} extension determines whether it will be
                                                                   in PCK or ZIP format. Implies
                                                                   [`--import`{.docutils .literal}](.pre).

  [`--export-patch`{.docutils                                      editor
  .literal}](.pre)` <preset> <path>`{.docutils .literal}           
                                                                   Export pack with changed files only. See
                                                                   [`--export-pack`{.docutils .literal}](.pre)
                                                                   description for other considerations.

  [`--patches`{.docutils .literal}](.pre)` <paths>`{.docutils      editor
  .literal}                                                        
                                                                   List of patches to use with
                                                                   [`--export-patch`{.docutils .literal}](.pre). The
                                                                   list is comma-separated.

  [`--install-android-build-template`{.docutils .literal}](.pre)   editor
                                                                   
                                                                   Install the Android build template. Used in
                                                                   conjunction with [`--export-release`{.docutils
                                                                   .literal}](.pre) or [`--export-debug`{.docutils
                                                                   .literal}](.pre).

  [`--convert-3to4`{.docutils                                      editor
  .literal}](.pre)` [<max_file_kb>] [<max_line_size>]`{.docutils   
  .literal}                                                        Convert project from Godot 3.x to Godot 4.x.

  [`--validate-conversion-3to4`{.docutils                          editor
  .literal}](.pre)` [<max_file_kb>] [<max_line_size>]`{.docutils   
  .literal}                                                        Show what elements will be renamed when
                                                                   converting project from Godot 3.x to Godot 4.x.

  [`--doctool`{.docutils .literal}](.pre)` [<path>]`{.docutils     editor
  .literal}                                                        
                                                                   Dump the engine API reference to the given
                                                                   `<path>`{.docutils .literal} in XML format,
                                                                   merging if existing files are found.

  [`--no-docbase`{.docutils .literal}](.pre)                       editor
                                                                   
                                                                   Disallow dumping the base types (used with
                                                                   [`--doctool`{.docutils .literal}](.pre)).

  [`--gdextension-docs`{.docutils .literal}](.pre)                 editor
                                                                   
                                                                   Rather than dumping the engine API, generate API
                                                                   reference from all the GDExtensions loaded in the
                                                                   current project (used with [`--doctool`{.docutils
                                                                   .literal}](.pre)).

  [`--gdscript-docs`{.docutils .literal}](.pre)` <path>`{.docutils editor
  .literal}                                                        
                                                                   Rather than dumping the engine API, generate API
                                                                   reference from the inline documentation in the
                                                                   GDScript files found in `<path>`{.docutils
                                                                   .literal} (used with [`--doctool`{.docutils
                                                                   .literal}](.pre)).

  [`--build-solutions`{.docutils .literal}](.pre)                  editor
                                                                   
                                                                   Build the scripting solutions (e.g. for C#
                                                                   projects). Implies [`--editor`{.docutils
                                                                   .literal}](.pre) and requires a valid project to
                                                                   edit.

  [`--dump-gdextension-interface`{.docutils .literal}](.pre)       editor
                                                                   
                                                                   Generate GDExtension header file
                                                                   \"gdextension_interface.h\" in the current
                                                                   folder. This file is the base file required to
                                                                   implement a GDExtension.

  [`--dump-gdextension-interface-json`{.docutils .literal}](.pre)  editor
                                                                   
                                                                   Generate a JSON dump of the GDExtension interface
                                                                   named \"gdextension_interface.json\" in the
                                                                   current folder.

  [`--dump-extension-api`{.docutils .literal}](.pre)               editor
                                                                   
                                                                   Generate JSON dump of the Godot API for
                                                                   GDExtension bindings named \"extension_api.json\"
                                                                   in the current folder.

  [`--dump-extension-api-with-docs`{.docutils .literal}](.pre)     editor
                                                                   
                                                                   Generate JSON dump of the Godot API like the
                                                                   previous option, but including documentation.

  [`--validate-extension-api`{.docutils                            editor
  .literal}](.pre)` <path>`{.docutils .literal}                    
                                                                   Validate an extension API file dumped (with the
                                                                   option above) from a previous version of the
                                                                   engine to ensure API compatibility. If
                                                                   incompatibilities or errors are detected, the
                                                                   return code will be non-zero.

  [`--benchmark`{.docutils .literal}](.pre)                        editor
                                                                   
                                                                   Benchmark the run time and print it to console.

  [`--benchmark-file`{.docutils                                    editor
  .literal}](.pre)` <path>`{.docutils .literal}                    
                                                                   Benchmark the run time and save it to a given
                                                                   file in JSON format. The path should be absolute.

  [`--test`{.docutils .literal}](.pre)` `{.docutils                editor
  .literal}[`[--help]`{.docutils .literal}]{.pre}                  
                                                                   Run :ref:\`unit tests \<doc_unit_testing\>\`
                                                                   (requires compiling the engine with
                                                                   `tests=yes`{.docutils .literal}). Use
                                                                   [`--test`{.docutils .literal}](.pre)` `{.docutils
                                                                   .literal}[`--help`{.docutils .literal}](.pre) for
                                                                   more information.
  ---------------------------------------------------------------- -------------------------------------------------
:::

::: {#path .section}
# Path

It is recommended to place your Godot editor binary in your
`PATH`{.docutils .literal} environment variable, so it can be executed
easily from any place by typing `godot`{.docutils .literal}. You can do
so on Linux by placing the Godot binary in `/usr/local/bin`{.docutils
.literal} and making sure it is called `godot`{.docutils .literal}
(case-sensitive).

To achieve this on Windows or macOS easily, you can install Godot using
[Scoop](https://scoop.sh){.reference .external} (on Windows) or
[Homebrew](https://brew.sh){.reference .external} (on macOS). This will
automatically make the copy of Godot installed available in the
`PATH`{.docutils .literal}:
:::

::: {#setting-the-project-path .section}
# Setting the project path

Depending on where your Godot binary is located and what your current
working directory is, you may need to set the path to your project for
any of the following commands to work correctly.

When running the editor, this can be done by giving the path to the
`project.godot`{.docutils .literal} file of your project as either the
first argument, like this:

``` literal-block

godot path_to_your_project/project.godot [other] [commands] [and] [args]
```

For all commands, this can be done by using the [`--path`{.docutils
.literal}](.pre) argument:

``` literal-block

godot --path path_to_your_project [other] [commands] [and] [args]
```

For example, the full command for exporting your game (as explained
below) might look like this:

``` literal-block

godot --headless --path path_to_your_project --export-release my_export_preset_name game.exe
```

When starting from a subdirectory of your project, use the
[`--upwards`{.docutils .literal}](.pre) argument for Godot to
automatically find the `project.godot`{.docutils .literal} file by
recursively searching the parent directories.

For example, running a scene (as explained below) nested in a
subdirectory might look like this when your working directory is in the
same path:

``` literal-block

godot --upwards nested_scene.tscn
```
:::

::: {#creating-a-project .section}
# Creating a project

Creating a project from the command line can be done by navigating the
shell to the desired place and making a `project.godot`{.docutils
.literal} file.

``` literal-block

mkdir newgame
cd newgame
touch project.godot
```

The project can now be opened with Godot.
:::

::: {#running-the-editor .section}
# Running the editor

Running the editor is done by executing Godot with the [`-e`{.docutils
.literal}](.pre) flag. This must be done from within the project
directory or by setting the project path as explained above, otherwise
the command is ignored and the Project Manager appears.

``` literal-block

godot -e
```

When passing in the full path to the `project.godot`{.docutils .literal}
file, the [`-e`{.docutils .literal}](.pre) flag may be omitted.

If a scene has been created and saved, it can be edited later by running
the same code with that scene as argument.

``` literal-block

godot -e scene.tscn
```
:::

::: {#erasing-a-scene .section}
# Erasing a scene

Godot is friends with your filesystem and will not create extra metadata
files. Use `rm`{.docutils .literal} to erase a scene file. Make sure
nothing references that scene. Otherwise, an error will be thrown upon
opening the project.

``` literal-block

rm scene.tscn
```
:::

::: {#running-the-game .section}
# Running the game

To run the game, execute Godot within the project directory or with the
project path as explained above.

``` literal-block

godot
```

Note that passing in the `project.godot`{.docutils .literal} file will
always run the editor instead of running the game.

When a specific scene needs to be tested, pass that scene to the command
line.

``` literal-block

godot scene.tscn
```
:::

::: {#debugging .section}
# Debugging

Catching errors in the command line can be a difficult task because they
scroll quickly. For this, a command line debugger is provided by adding
[`-d`{.docutils .literal}](.pre). It works for running either the game
or a single scene.

``` literal-block

godot -d
```

``` literal-block

godot -d scene.tscn
```
:::

::::: {#exporting .section}
[]{#doc-command-line-tutorial-exporting}

# Exporting

Exporting the project from the command line is also supported. This is
especially useful for continuous integration setups.

::: {.admonition .note}
Note

Using the [`--headless`{.docutils .literal}](.pre) command line argument
is **required** on platforms that do not have GPU access (such as
continuous integration). On platforms with GPU access,
[`--headless`{.docutils .literal}](.pre) prevents a window from spawning
while the project is exporting.
:::

``` literal-block

# `godot` must be a Godot editor binary, not an export template.
# Also, export templates must be installed for the editor
# (or a valid custom export template must be defined in the export preset).
godot --headless --export-release "Linux/X11" /var/builds/project
godot --headless --export-release Android /var/builds/project.apk
```

The preset name must match the name of an export preset defined in the
project\'s `export_presets.cfg`{.docutils .literal} file. If the preset
name contains spaces or special characters (such as \"Windows
Desktop\"), it must be surrounded with quotes.

To export a debug version of the game, use the
[`--export-debug`{.docutils .literal}](.pre) switch instead of
[`--export-release`{.docutils .literal}](.pre). Their parameters and
usage are the same.

To export only a PCK file, use the [`--export-pack`{.docutils
.literal}](.pre) option followed by the preset name and output path,
with the file extension, instead of [`--export-release`{.docutils
.literal}](.pre) or [`--export-debug`{.docutils .literal}](.pre). The
output path extension determines the package\'s format, either PCK or
ZIP.

::: {.admonition .warning}
Warning

When specifying a relative path as the path for
[`--export-release`{.docutils .literal}](.pre),
[`--export-debug`{.docutils .literal}](.pre) or
[`--export-pack`{.docutils .literal}](.pre), the path will be relative
to the directory containing the `project.godot`{.docutils .literal}
file, **not** relative to the current working directory.
:::
:::::

::: {#running-a-script .section}
# Running a script

It is possible to run a `.gd`{.docutils .literal} script from the
command line. This feature is especially useful in large projects, e.g.
for batch conversion of assets or custom import/export.

The script must inherit from `SceneTree`{.docutils .literal} or
`MainLoop`{.docutils .literal}.

Here is an example `sayhello.gd`{.docutils .literal}, showing how it
works:

``` {.code .python .literal-block}

#!/usr/bin/env -S godot -s
extends SceneTree

func _init():
    print("Hello!")
    quit()
```

And how to run it:

``` literal-block

# Prints "Hello!" to standard output.
godot -s sayhello.gd
```

If no `project.godot`{.docutils .literal} exists at the path, current
path is assumed to be the current working directory (unless
[`--path`{.docutils .literal}](.pre) is specified).

The script path will be interpreted as a resource path relative to the
project, here [`res://sayhello.gd`{.docutils .literal}](.pre). You can
also use an absolute filesystem path instead, which is useful if the
script is located outside of the project directory.

The first line of `sayhello.gd`{.docutils .literal} above is commonly
referred to as a *shebang*. If the Godot binary is in your
`PATH`{.docutils .literal} as `godot`{.docutils .literal}, it allows you
to run the script as follows in modern Linux distributions, as well as
macOS:

``` literal-block

# Mark script as executable.
chmod +x sayhello.gd
# Prints "Hello!" to standard output.
./sayhello.gd
```

If the above doesn\'t work in your current version of Linux or macOS,
you can always have the shebang run Godot straight from where it is
located as follows:

``` literal-block

#!/usr/bin/godot -s
```
:::
::::::::::::::::
