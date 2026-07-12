::::::::::::: {#file-paths-in-godot-projects .document}
[]{#doc-data-paths}

# File paths in Godot projects {#file-paths-in-godot-projects .title}

This page explains how file paths work inside Godot projects. You will
learn how to access paths in your projects using the [`res://`{.docutils
.literal}](.pre) and [`user://`{.docutils .literal}](.pre) notations,
and where Godot stores project and editor files on your and your users\'
systems.

:::: {#path-separators .section}
# Path separators

To make supporting multiple platforms easier, Godot uses **UNIX-style
path separators** (forward slash `/`{.docutils .literal}). These work on
all platforms, **including Windows**.

Instead of writing paths like [`C:\Projects\Game`{.docutils
.literal}](.pre), in Godot, you should write
[`C:/Projects/Game`{.docutils .literal}](.pre).

Windows-style path separators (backward slash `\`{.docutils .literal})
are also supported in some path-related methods, but they need to be
doubled (`\\`{.docutils .literal}), as `\`{.docutils .literal} is
normally used as an escape for characters with a special meaning.

This makes it possible to work with paths returned by other Windows
applications. We still recommend using only forward slashes in your own
code to guarantee that everything will work as intended.

::: {.admonition .tip}
Tip

The String class offers over a dozen methods to work with strings that
represent file paths:

- :ref:\`String.filecasecmp_to()
  \<class_String_method_filecasecmp_to\>\`
- :ref:\`String.filenocasecmp_to()
  \<class_String_method_filenocasecmp_to\>\`
- :ref:\`String.get_base_dir() \<class_String_method_get_base_dir\>\`
- :ref:\`String.get_basename() \<class_String_method_get_basename\>\`
- :ref:\`String.get_extension() \<class_String_method_get_extension\>\`
- :ref:\`String.get_file() \<class_String_method_get_file\>\`
- :ref:\`String.is_absolute_path()
  \<class_String_method_is_absolute_path\>\`
- :ref:\`String.is_relative_path()
  \<class_String_method_is_relative_path\>\`
- :ref:\`String.is_valid_filename()
  \<class_String_method_is_valid_filename\>\`
- :ref:\`String.path_join() \<class_String_method_path_join\>\`
- :ref:\`String.simplify_path() \<class_String_method_simplify_path\>\`
- :ref:\`String.validate_filename()
  \<class_String_method_validate_filename\>\`
:::
::::

::: {#accessing-files-in-the-project-folder-res .section}
# Accessing files in the project folder ([`res://`{.docutils .literal}](.pre))

Godot considers that a project exists in any folder that contains a
`project.godot`{.docutils .literal} text file, even if the file is
empty. The folder that contains this file is your project\'s root
folder.

You can access any file relative to it by writing paths starting with
[`res://`{.docutils .literal}](.pre), which stands for resources. For
example, you can access an image file `character.png`{.docutils
.literal} located in the project\'s root folder in code with the
following path: [`res://character.png`{.docutils .literal}](.pre).
:::

::: {#accessing-persistent-user-data-user .section}
[]{#doc-data-paths-accessing-persistent-user-data}

# Accessing persistent user data ([`user://`{.docutils .literal}](.pre))

To store persistent data files, like the player\'s save or settings, you
want to use [`user://`{.docutils .literal}](.pre) instead of
[`res://`{.docutils .literal}](.pre) as your path\'s prefix. This is
because when the game is running, the project\'s file system will likely
be read-only.

The [`user://`{.docutils .literal}](.pre) prefix points to a different
directory on the user\'s device. Unlike [`res://`{.docutils
.literal}](.pre), the directory pointed at by [`user://`{.docutils
.literal}](.pre) is created automatically and *guaranteed* to be
writable to, even in an exported project.

The location of the [`user://`{.docutils .literal}](.pre) folder depends
on what is configured in the Project Settings:

- By default, the [`user://`{.docutils .literal}](.pre) folder is
  created within Godot\'s :ref:\`editor data path
  \<doc_data_paths_editor_data_paths\>\` in the
  [`app_userdata/[project_name]`{.docutils .literal}]{.pre} folder. This
  is the default so that prototypes and test projects stay
  self-contained within Godot\'s data folder.
- If :ref:\`application/config/use_custom_user_dir
  \<class_ProjectSettings_property_application/config/use_custom_user_dir\>\`
  is enabled in the Project Settings, the [`user://`{.docutils
  .literal}](.pre) folder is created **next to** Godot\'s editor data
  path, i.e. in the standard location for applications data.
  - By default, the folder name will be inferred from the project name,
    but it can be further customized with
    :ref:\`application/config/custom_user_dir_name
    \<class_ProjectSettings_property_application/config/custom_user_dir_name\>\`.
    This path can contain path separators, so you can use it e.g. to
    group projects of a given studio with a
    `Studio Name/Game Name`{.docutils .literal} structure.

On desktop platforms, the actual directory paths for
[`user://`{.docutils .literal}](.pre) are:

+--------------+-----------------------------------------------------------------+
| Type         | Location                                                        |
+==============+=================================================================+
| Default      | :::::: {.first .last .line-block}                               |
|              | ::: line                                                        |
|              | Windows:                                                        |
|              | [`%APPDATA%\Godot\app_userdata\[project_name]`{.docutils        |
|              | .literal}]{.pre}                                                |
|              | :::                                                             |
|              |                                                                 |
|              | ::: line                                                        |
|              | macOS: `~/Library/Application `{.docutils                       |
|              | .literal}[`Support/Godot/app_userdata/[project_name]`{.docutils |
|              | .literal}]{.pre}                                                |
|              | :::                                                             |
|              |                                                                 |
|              | ::: line                                                        |
|              | Linux:                                                          |
|              | [`~/.local/share/godot/app_userdata/[project_name]`{.docutils   |
|              | .literal}]{.pre}                                                |
|              | :::                                                             |
|              | ::::::                                                          |
+--------------+-----------------------------------------------------------------+
| Custom dir   | :::::: {.first .last .line-block}                               |
|              | ::: line                                                        |
|              | Windows: [`%APPDATA%\[project_name]`{.docutils .literal}]{.pre} |
|              | :::                                                             |
|              |                                                                 |
|              | ::: line                                                        |
|              | macOS: `~/Library/Application `{.docutils                       |
|              | .literal}[`Support/[project_name]`{.docutils .literal}]{.pre}   |
|              | :::                                                             |
|              |                                                                 |
|              | ::: line                                                        |
|              | Linux: [`~/.local/share/[project_name]`{.docutils               |
|              | .literal}]{.pre}                                                |
|              | :::                                                             |
|              | ::::::                                                          |
+--------------+-----------------------------------------------------------------+
| Custom dir   | :::::: {.first .last .line-block}                               |
| and name     | ::: line                                                        |
|              | Windows: [`%APPDATA%\[custom_user_dir_name]`{.docutils          |
|              | .literal}]{.pre}                                                |
|              | :::                                                             |
|              |                                                                 |
|              | ::: line                                                        |
|              | macOS: `~/Library/Application `{.docutils                       |
|              | .literal}[`Support/[custom_user_dir_name]`{.docutils            |
|              | .literal}]{.pre}                                                |
|              | :::                                                             |
|              |                                                                 |
|              | ::: line                                                        |
|              | Linux: [`~/.local/share/[custom_user_dir_name]`{.docutils       |
|              | .literal}]{.pre}                                                |
|              | :::                                                             |
|              | ::::::                                                          |
+--------------+-----------------------------------------------------------------+

`[project_name]`{.docutils .literal} is based on the application name
defined in the Project Settings, but you can override it on a
per-platform basis using :ref:\`feature tags \<doc_feature_tags\>\`.

On mobile platforms, this path is unique to the project and is not
accessible by other applications for security reasons.

On HTML5 exports, [`user://`{.docutils .literal}](.pre) will refer to a
virtual filesystem stored on the device via IndexedDB. (Interaction with
the main filesystem can still be performed through the
:ref:\`JavaScriptBridge \<class_JavaScriptBridge\>\` singleton.)
:::

::: {#file-logging .section}
# File logging
:::

::: {#converting-paths-to-absolute-paths-or-local-paths .section}
# Converting paths to absolute paths or \"local\" paths

You can use :ref:\`ProjectSettings.globalize_path()
\<class_ProjectSettings_method_globalize_path\>\` to convert a \"local\"
path like [`res://path/to/file.txt`{.docutils .literal}](.pre) to an
absolute OS path. For example, :ref:\`ProjectSettings.globalize_path()
\<class_ProjectSettings_method_globalize_path\>\` can be used to open
\"local\" paths in the OS file manager using :ref:\`OS.shell_open()
\<class_OS_method_shell_open\>\` since it only accepts native OS paths.

To convert an absolute OS path to a \"local\" path starting with
[`res://`{.docutils .literal}](.pre) or [`user://`{.docutils
.literal}](.pre), use :ref:\`ProjectSettings.localize_path()
\<class_ProjectSettings_method_localize_path\>\`. This only works for
absolute paths that point to files or folders in your project\'s root or
[`user://`{.docutils .literal}](.pre) folders.
:::

:::::: {#editor-data-paths .section}
[]{#doc-data-paths-editor-data-paths}

# Editor data paths

The editor uses different paths for editor data, editor settings, and
cache, depending on the platform. By default, these paths are:

+-----------------+-----------------------------------------------------+
| Type            | Location                                            |
+=================+=====================================================+
| Editor data     | :::::: {.first .last .line-block}                   |
|                 | ::: line                                            |
|                 | Windows: [`%APPDATA%\Godot\`{.docutils              |
|                 | .literal}](.pre)                                    |
|                 | :::                                                 |
|                 |                                                     |
|                 | ::: line                                            |
|                 | macOS:                                              |
|                 | `~/Library/Application Support/Godot/`{.docutils    |
|                 | .literal}                                           |
|                 | :::                                                 |
|                 |                                                     |
|                 | ::: line                                            |
|                 | Linux: [`~/.local/share/godot/`{.docutils           |
|                 | .literal}](.pre)                                    |
|                 | :::                                                 |
|                 | ::::::                                              |
+-----------------+-----------------------------------------------------+
| Editor settings | :::::: {.first .last .line-block}                   |
|                 | ::: line                                            |
|                 | Windows: [`%APPDATA%\Godot\`{.docutils              |
|                 | .literal}](.pre)                                    |
|                 | :::                                                 |
|                 |                                                     |
|                 | ::: line                                            |
|                 | macOS:                                              |
|                 | `~/Library/Application Support/Godot/`{.docutils    |
|                 | .literal}                                           |
|                 | :::                                                 |
|                 |                                                     |
|                 | ::: line                                            |
|                 | Linux: [`~/.config/godot/`{.docutils                |
|                 | .literal}](.pre)                                    |
|                 | :::                                                 |
|                 | ::::::                                              |
+-----------------+-----------------------------------------------------+
| Cache           | :::::: {.first .last .line-block}                   |
|                 | ::: line                                            |
|                 | Windows: [`%TEMP%\Godot\`{.docutils                 |
|                 | .literal}](.pre)                                    |
|                 | :::                                                 |
|                 |                                                     |
|                 | ::: line                                            |
|                 | macOS: `~/Library/Caches/Godot/`{.docutils          |
|                 | .literal}                                           |
|                 | :::                                                 |
|                 |                                                     |
|                 | ::: line                                            |
|                 | Linux: [`~/.cache/godot/`{.docutils                 |
|                 | .literal}](.pre)                                    |
|                 | :::                                                 |
|                 | ::::::                                              |
+-----------------+-----------------------------------------------------+

- **Editor data** contains export templates and project-specific data.
- **Editor settings** contains the main editor settings configuration
  file as well as various other user-specific customizations (editor
  layouts, feature profiles, script templates, etc.).
- **Cache** contains data generated by the editor, or stored
  temporarily. It can safely be removed when Godot is closed.

Godot complies with the [XDG Base Directory
Specification](https://specifications.freedesktop.org/basedir-spec/basedir-spec-latest.html){.reference
.external} on Linux/\*BSD. You can override the
`XDG_DATA_HOME`{.docutils .literal}, `XDG_CONFIG_HOME`{.docutils
.literal} and `XDG_CACHE_HOME`{.docutils .literal} environment variables
to change the editor and project data paths.

::: {.admonition .note}
Note

If you use [Godot packaged as a
Flatpak](https://flathub.org/apps/details/org.godotengine.Godot){.reference
.external}, the editor data paths will be located in subfolders in
[`~/.var/app/org.godotengine.Godot/`{.docutils .literal}](.pre).
:::

:::: {#self-contained-mode .section}
[]{#doc-data-paths-self-contained-mode}

## Self-contained mode

If you create a file called `._sc_`{.docutils .literal} or
`_sc_`{.docutils .literal} in the same directory as the editor binary
(or in MacOS/Contents/ for a macOS editor .app bundle), Godot will
enable *self-contained mode*. This mode makes Godot write all editor
data, settings, and cache to a directory named `editor_data/`{.docutils
.literal} in the same directory as the editor binary. You can use it to
create a portable installation of the editor.

The [Steam release of
Godot](https://store.steampowered.com/app/404790/){.reference .external}
uses self-contained mode by default.

::: {.admonition .note}
Note

Self-contained mode is not supported in exported projects yet. To read
and write files relative to the executable path, use
:ref:\`OS.get_executable_path()
\<class_OS_method_get_executable_path\>\`. Note that writing files in
the executable path only works if the executable is placed in a writable
location (i.e. **not** Program Files or another directory that is
read-only for regular users).
:::
::::
::::::
:::::::::::::
