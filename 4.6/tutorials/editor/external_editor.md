:::::::::::: {#using-an-external-text-editor .document}
[]{#doc-external-editor}

# Using an external text editor {#using-an-external-text-editor .title}

This page explains how to code using an external text editor.

::: {.admonition .note}
Note

To code C# in an external editor, see :ref:\`the C# guide to configure
an external editor \<doc_c_sharp_setup_external_editor\>\`.
:::

Godot can be used with an external text editor, such as Sublime Text or
Visual Studio Code. Browse to the relevant editor settings: **Editor \>
Editor Settings \> Text Editor \> External**

::: {.figure .align-center}
![Text Editor \> External section of the Editor
Settings](../tutorials/img/editor_external_editor_settings.webp)

**Text Editor \> External** section of the Editor Settings
:::

There are two text fields: the executable path and command-line flags.
The flags allow you to integrate the editor with Godot, passing it the
file path to open and other relevant arguments. Godot will replace the
following placeholders in the flags string:

  ---------------------------------------------------------------------------
  Field in Exec Flags     Is replaced with
  ----------------------- ---------------------------------------------------
  `{project}`{.docutils   The absolute path to the project directory
  .literal}               

  `{file}`{.docutils      The absolute path to the file
  .literal}               

  `{col}`{.docutils       The column number of the error
  .literal}               

  `{line}`{.docutils      The line number of the error
  .literal}               
  ---------------------------------------------------------------------------

Some example **Exec Flags** for various editors include:

  -----------------------------------------------------------------------
  Editor              Exec Flags
  ------------------- ---------------------------------------------------
  Geany/Kate          `{file} `{.docutils .literal}[`--line`{.docutils
                      .literal}](.pre)` {line} `{.docutils
                      .literal}[`--column`{.docutils
                      .literal}](.pre)` {col}`{.docutils .literal}

  Atom                [`{file}:{line}`{.docutils .literal}](.pre)

  JetBrains Rider     `{project} `{.docutils .literal}[`--line`{.docutils
                      .literal}](.pre)` {line} {file}`{.docutils
                      .literal}

  Visual Studio Code  `{project} `{.docutils .literal}[`--goto`{.docutils
                      .literal}](.pre)` `{.docutils
                      .literal}[`{file}:{line}:{col}`{.docutils
                      .literal}](.pre)

  Vim (gVim)          `"+call `{.docutils
                      .literal}[`cursor({line},`{.docutils
                      .literal}](.pre)` `{.docutils
                      .literal}[`{col})"`{.docutils
                      .literal}](.pre)` {file}`{.docutils .literal}

  Emacs               `emacs `{.docutils
                      .literal}[`+{line}:{col}`{.docutils
                      .literal}](.pre)` {file}`{.docutils .literal}

  Sublime Text/Zed    `{project} `{.docutils
                      .literal}[`{file}:{line}:{col}`{.docutils
                      .literal}](.pre)

  Visual Studio\*     `/edit "{file}"`{.docutils .literal}
  -----------------------------------------------------------------------

\*: Arguments are not automatically detected, so you must fill them in
manually.

Since Godot 4.5, **Exec Flags** are automatically detected for all
editors listed above (unless denoted with an asterisk). You don\'t need
to paste them from this page for it to work, unless your editor has an
executable name not recognized automatically (e.g. a fork of an editor
listed here).

::: {.admonition .note}
Note

For Visual Studio Code on Windows, you will have to point to the
`code.cmd`{.docutils .literal} file.

For Emacs, you can call `emacsclient`{.docutils .literal} instead of
`emacs`{.docutils .literal} if you use the server mode.

For Visual Studio, you will have to open the solution file
`.sln`{.docutils .literal} manually to get access to the IDE features.
Additionally, it will not go to a specific line.
:::

::: {#automatically-reloading-your-changes .section}
# Automatically reloading your changes

To have the Godot Editor automatically reload any script that has been
changed by an external text editor, enable **Editor \> Editor Settings
\> Text Editor \> Behavior \> Auto Reload Scripts on External Change**.
:::

::: {#using-external-editor-in-debugger .section}
# Using External Editor in Debugger

Using external editor in debugger is determined by a separate option in
settings. For details, see :ref:\`Script editor debug tools and options
\<doc_debugger_tools_and_options\>\`.
:::

::: {#official-editor-plugins .section}
# Official editor plugins

We have official plugins for the following code editors:

- [Visual Studio
  Code](https://github.com/godotengine/godot-vscode-plugin){.reference
  .external}
- [Emacs](https://github.com/godotengine/emacs-gdscript-mode){.reference
  .external}
:::

::::: {#lsp-dap-support .section}
# LSP/DAP support

Godot supports the [Language Server
Protocol](https://microsoft.github.io/language-server-protocol/){.reference
.external} (**LSP**) for code completion and the [Debug Adapter
Protocol](https://microsoft.github.io/debug-adapter-protocol/){.reference
.external} (**DAP**) for debugging. You can check the [LSP client
list](https://microsoft.github.io/language-server-protocol/implementors/tools/){.reference
.external} and [DAP client
list](https://microsoft.github.io/debug-adapter-protocol/implementors/tools/){.reference
.external} to find if your editor supports them. If this is the case,
you should be able to take advantage of these features without the need
of a custom plugin.

To use these protocols, a Godot instance must be running on your current
project. You should then configure your editor to communicate to the
running adapter ports in Godot, which by default are `6005`{.docutils
.literal} for **LSP**, and `6006`{.docutils .literal} for **DAP**. You
can change these ports and other settings in the **Editor Settings**,
under the **Network \> Language Server** and **Network \> Debug
Adapter** sections respectively.

Below are some configuration steps for specific editors:

::: {#visual-studio-code-1 .section}
## Visual Studio Code

You need to install the official [Visual Studio Code
plugin](https://github.com/godotengine/godot-vscode-plugin){.reference
.external}.

For **LSP**, follow [these
instructions](https://github.com/godotengine/godot-vscode-plugin#gdscript_lsp_server_port){.reference
.external} to change the default LSP port. The connection status can be
checked on the status bar:

![](../tutorials/img/lsp_vscode_status.png)

For **DAP**, specify the `debugServer`{.docutils .literal} property in
your `launch.json`{.docutils .literal} file:

``` {.code .json .literal-block}

{
    "version": "0.2.0",
    "configurations": [
        {
            "name": "GDScript Godot",
            "type": "godot",
            "request": "launch",
            "project": "${workspaceFolder}",
            "port": 6007,
            "debugServer": 6006,
        }
    ]
}
```
:::

::: {#emacs-1 .section}
## Emacs

Check the official instructions to configure
[LSP](https://github.com/godotengine/emacs-gdscript-mode#auto-completion-with-the-language-server-protocol-lsp){.reference
.external}, and
[DAP](https://github.com/godotengine/emacs-gdscript-mode#using-the-debugger){.reference
.external}.
:::
:::::
::::::::::::
