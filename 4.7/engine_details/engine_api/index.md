allow_comments
:   False

# Engine extension APIs {#doc_engine_module_api}

This section introduces various ways in which you can extend the engine with C++ code. You can use these APIs by creating a [module](#doc_custom_modules_in_cpp). Note that you can change the engine in many more ways than presented here --- this section just presents a subselection of common and useful ways to do it.

Alternatively, some of the functions presented here are also available through the [GDExtension](#doc_what_is_gdextension) API. You can use them in C++ by creating a [godot-cpp](#doc_about_godot_cpp) based GDExtension, or with any of the [community-created GDExtension implementations](#doc_scripting_languages). Note though that some aspects of the code or directory structures may be different in GDExtension compared to the module APIs.


- [custom_modules_in_cpp](engine_details/engine_api/custom_modules_in_cpp.md)
- [vendor_runtime_module](engine_details/engine_api/vendor_runtime_module.md)
- [index](engine_details/engine_api/gdextension/index.md)
- [binding_to_external_libraries](engine_details/engine_api/binding_to_external_libraries.md)
- [custom_godot_servers](engine_details/engine_api/custom_godot_servers.md)
- [custom_resource_format_loaders](engine_details/engine_api/custom_resource_format_loaders.md)
- [custom_audiostreams](engine_details/engine_api/custom_audiostreams.md)
- [custom_platform_ports](engine_details/engine_api/custom_platform_ports.md)
