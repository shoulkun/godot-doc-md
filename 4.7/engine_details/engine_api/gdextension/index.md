allow_comments
:   False

# The GDExtension system {#doc_gdextension}

**GDExtension** is a Godot-specific technology that lets the engine interact with native [shared libraries](https://en.wikipedia.org/wiki/Shared_library) at runtime. You can use it to run native code without compiling it with the engine.

> **Note:**
> GDExtension is *not* a scripting language and has no relation to [GDScript](#doc_gdscript).


This section describes how GDExtension works, and is generally aimed at people wanting to make a GDExtension from scratch, for example to create language bindings. If you want to use existing language bindings, please refer to other articles instead, such as the articles about [C++ (godot-cpp)](#doc_godot_cpp) or one of the [community-made ones](#doc_what_is_gdnative_third_party_bindings).


- [what_is_gdextension](engine_details/engine_api/gdextension/what_is_gdextension.md)
- [gdextension_file](engine_details/engine_api/gdextension/gdextension_file.md)
- [gdextension_interface_json_file](engine_details/engine_api/gdextension/gdextension_interface_json_file.md)
- [gdextension_c_example](engine_details/engine_api/gdextension/gdextension_c_example.md)
