allow_comments
:   False

# Building from source {#doc_compiling_index}

Godot prides itself on being very easy to build, by C++ project standards. [Godot uses the SCons build system](#doc_faq_why_scons), and after the initial setup compiling the engine for your current platform should be as easy as running:

``` shell
scons
```

But you will probably need to use at least some of the available options to configure the build to match your specific needs, be it a custom engine fork, a lightweight build stripped of extra modules, or an executable targeting engine development.

The articles below should help you navigate configuration options available, as well as prerequisites required to compile Godot exactly the way you need.

**Basics of building Godot**

Let\'s start with basics, and learn how to get Godot\'s source code, and then which options to use to compile it regardless of your target platform.


- [getting_source](engine_details/development/compiling/getting_source.md)
- [introduction_to_the_buildsystem](engine_details/development/compiling/introduction_to_the_buildsystem.md)

**Building for target platforms**

Below you can find instructions for compiling the engine for your specific target platform. Note that Godot supports cross-compilation, which means you can compile it for a target platform that doesn\'t match your current platform (say, target Linux while being on Windows). The guides will try their best to cover all possible situations.


- [compiling_for_windows](engine_details/development/compiling/compiling_for_windows.md)
- [compiling_for_linuxbsd](engine_details/development/compiling/compiling_for_linuxbsd.md)
- [compiling_for_macos](engine_details/development/compiling/compiling_for_macos.md)
- [compiling_for_android](engine_details/development/compiling/compiling_for_android.md)
- [compiling_for_ios](engine_details/development/compiling/compiling_for_ios.md)
- [compiling_for_visionos](engine_details/development/compiling/compiling_for_visionos.md)
- [compiling_for_web](engine_details/development/compiling/compiling_for_web.md)
- [cross-compiling_for_ios_on_linux](engine_details/development/compiling/cross-compiling_for_ios_on_linux.md)

**Other compilation targets and options**

Some additional universal compilation options require further setup. Namely, while Godot does have C#/.NET support as a part of its main codebase, it does not get compiled by default to reduce the executable size for users who don\'t need C# for their projects.

Articles below explain how to configure the buildsystem for cases like this, and also cover some optimization techniques.


- [compiling_with_dotnet](engine_details/development/compiling/compiling_with_dotnet.md)
- [compiling_with_script_encryption_key](engine_details/development/compiling/compiling_with_script_encryption_key.md)
- [optimizing_for_size](engine_details/development/compiling/optimizing_for_size.md)
