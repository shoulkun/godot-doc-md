github_url
:   hide

# ShaderInclude {#class_ShaderInclude}

**Inherits:** [Resource](#class_Resource) **\<** [RefCounted](#class_RefCounted) **\<** [Object](#class_Object)

A snippet of shader code to be included in a [Shader](#class_Shader) with `#include`.

## Description

A shader include file, saved with the `.gdshaderinc` extension. This class allows you to define a custom shader snippet that can be included in a [Shader](#class_Shader) by using the preprocessor directive `#include`, followed by the file path (e.g. `#include "res://shader_lib.gdshaderinc"`). The snippet doesn\'t have to be a valid shader on its own.

## Tutorials

- [Shader preprocessor](tutorials/shaders/shader_reference/shader_preprocessor.md)

## Properties

------------------------------------------------------------------------

## Property Descriptions

::: {#class_ShaderInclude_property_code}
:::

[String](#class_String) **code** = `""` [🔗](#class_ShaderInclude_property_code)

- void (No return value.) **set_code**(value: [String](#class_String))
- [String](#class_String) **get_code**()

Returns the code of the shader include file. The returned text is what the user has written, not the full generated code used internally.
