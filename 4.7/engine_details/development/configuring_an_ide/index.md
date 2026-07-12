allow_comments
:   False

# Configuring an IDE {#doc_configuring_an_ide}

We assume that you have already [cloned](https://github.com/godotengine/godot) and [compiled](#toc-devel-compiling) Godot.

You can easily develop Godot with any text editor and by invoking `scons` on the command line, but if you want to work with an IDE (Integrated Development Environment), here are setup instructions for some popular ones:


- [android_studio](engine_details/development/configuring_an_ide/android_studio.md)
- [clion](engine_details/development/configuring_an_ide/clion.md)
- [code_blocks](engine_details/development/configuring_an_ide/code_blocks.md)
- [kdevelop](engine_details/development/configuring_an_ide/kdevelop.md)
- [qt_creator](engine_details/development/configuring_an_ide/qt_creator.md)
- [rider](engine_details/development/configuring_an_ide/rider.md)
- [visual_studio](engine_details/development/configuring_an_ide/visual_studio.md)
- [visual_studio_code](engine_details/development/configuring_an_ide/visual_studio_code.md)
- [xcode](engine_details/development/configuring_an_ide/xcode.md)

It is possible to use other IDEs, but their setup is not documented yet.

If your editor supports the [language server protocol](https://microsoft.github.io/language-server-protocol/), you can use [clangd](https://clangd.llvm.org) for completion, diagnostics, and more. You can generate a compilation database for use with clangd one of two ways:

``` shell
# Generate compile_commands.json while compiling
scons compiledb=yes

# Generate compile_commands.json without compiling
scons compiledb=yes compile_commands.json
```
