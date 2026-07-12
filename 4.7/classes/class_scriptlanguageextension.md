github_url
:   hide

# ScriptLanguageExtension {#class_ScriptLanguageExtension}

**Inherits:** [ScriptLanguage](#class_ScriptLanguage) **\<** [Object](#class_Object)

::: {.container .contribute}
There is currently no description for this class. Please help us by [contributing one](https://contributing.godotengine.org/en/latest/documentation/class_reference.html)!
:::

## Methods

------------------------------------------------------------------------

## Enumerations

::: {#enum_ScriptLanguageExtension_LookupResultType}
:::

enum **LookupResultType**: [🔗](#enum_ScriptLanguageExtension_LookupResultType)

::: {#class_ScriptLanguageExtension_constant_LOOKUP_RESULT_SCRIPT_LOCATION}
:::

[LookupResultType](#enum_ScriptLanguageExtension_LookupResultType) **LOOKUP_RESULT_SCRIPT_LOCATION** = `0`

::: {.container .contribute}
There is currently no description for this enum. Please help us by [contributing one](https://contributing.godotengine.org/en/latest/documentation/class_reference.html)!
:::

::: {#class_ScriptLanguageExtension_constant_LOOKUP_RESULT_CLASS}
:::

[LookupResultType](#enum_ScriptLanguageExtension_LookupResultType) **LOOKUP_RESULT_CLASS** = `1`

::: {.container .contribute}
There is currently no description for this enum. Please help us by [contributing one](https://contributing.godotengine.org/en/latest/documentation/class_reference.html)!
:::

::: {#class_ScriptLanguageExtension_constant_LOOKUP_RESULT_CLASS_CONSTANT}
:::

[LookupResultType](#enum_ScriptLanguageExtension_LookupResultType) **LOOKUP_RESULT_CLASS_CONSTANT** = `2`

::: {.container .contribute}
There is currently no description for this enum. Please help us by [contributing one](https://contributing.godotengine.org/en/latest/documentation/class_reference.html)!
:::

::: {#class_ScriptLanguageExtension_constant_LOOKUP_RESULT_CLASS_PROPERTY}
:::

[LookupResultType](#enum_ScriptLanguageExtension_LookupResultType) **LOOKUP_RESULT_CLASS_PROPERTY** = `3`

::: {.container .contribute}
There is currently no description for this enum. Please help us by [contributing one](https://contributing.godotengine.org/en/latest/documentation/class_reference.html)!
:::

::: {#class_ScriptLanguageExtension_constant_LOOKUP_RESULT_CLASS_METHOD}
:::

[LookupResultType](#enum_ScriptLanguageExtension_LookupResultType) **LOOKUP_RESULT_CLASS_METHOD** = `4`

::: {.container .contribute}
There is currently no description for this enum. Please help us by [contributing one](https://contributing.godotengine.org/en/latest/documentation/class_reference.html)!
:::

::: {#class_ScriptLanguageExtension_constant_LOOKUP_RESULT_CLASS_SIGNAL}
:::

[LookupResultType](#enum_ScriptLanguageExtension_LookupResultType) **LOOKUP_RESULT_CLASS_SIGNAL** = `5`

::: {.container .contribute}
There is currently no description for this enum. Please help us by [contributing one](https://contributing.godotengine.org/en/latest/documentation/class_reference.html)!
:::

::: {#class_ScriptLanguageExtension_constant_LOOKUP_RESULT_CLASS_ENUM}
:::

[LookupResultType](#enum_ScriptLanguageExtension_LookupResultType) **LOOKUP_RESULT_CLASS_ENUM** = `6`

::: {.container .contribute}
There is currently no description for this enum. Please help us by [contributing one](https://contributing.godotengine.org/en/latest/documentation/class_reference.html)!
:::

::: {#class_ScriptLanguageExtension_constant_LOOKUP_RESULT_CLASS_TBD_GLOBALSCOPE}
:::

[LookupResultType](#enum_ScriptLanguageExtension_LookupResultType) **LOOKUP_RESULT_CLASS_TBD_GLOBALSCOPE** = `7`

**Deprecated:** This constant may be changed or removed in future versions.

::: {#class_ScriptLanguageExtension_constant_LOOKUP_RESULT_CLASS_ANNOTATION}
:::

[LookupResultType](#enum_ScriptLanguageExtension_LookupResultType) **LOOKUP_RESULT_CLASS_ANNOTATION** = `8`

::: {.container .contribute}
There is currently no description for this enum. Please help us by [contributing one](https://contributing.godotengine.org/en/latest/documentation/class_reference.html)!
:::

::: {#class_ScriptLanguageExtension_constant_LOOKUP_RESULT_LOCAL_CONSTANT}
:::

[LookupResultType](#enum_ScriptLanguageExtension_LookupResultType) **LOOKUP_RESULT_LOCAL_CONSTANT** = `9`

::: {.container .contribute}
There is currently no description for this enum. Please help us by [contributing one](https://contributing.godotengine.org/en/latest/documentation/class_reference.html)!
:::

::: {#class_ScriptLanguageExtension_constant_LOOKUP_RESULT_LOCAL_VARIABLE}
:::

[LookupResultType](#enum_ScriptLanguageExtension_LookupResultType) **LOOKUP_RESULT_LOCAL_VARIABLE** = `10`

::: {.container .contribute}
There is currently no description for this enum. Please help us by [contributing one](https://contributing.godotengine.org/en/latest/documentation/class_reference.html)!
:::

::: {#class_ScriptLanguageExtension_constant_LOOKUP_RESULT_MAX}
:::

[LookupResultType](#enum_ScriptLanguageExtension_LookupResultType) **LOOKUP_RESULT_MAX** = `11`

::: {.container .contribute}
There is currently no description for this enum. Please help us by [contributing one](https://contributing.godotengine.org/en/latest/documentation/class_reference.html)!
:::

------------------------------------------------------------------------

::: {#enum_ScriptLanguageExtension_CodeCompletionLocation}
:::

enum **CodeCompletionLocation**: [🔗](#enum_ScriptLanguageExtension_CodeCompletionLocation)

::: {#class_ScriptLanguageExtension_constant_LOCATION_LOCAL}
:::

[CodeCompletionLocation](#enum_ScriptLanguageExtension_CodeCompletionLocation) **LOCATION_LOCAL** = `0`

The option is local to the location of the code completion query - e.g. a local variable. Subsequent value of location represent options from the outer class, the exact value represent how far they are (in terms of inner classes).

::: {#class_ScriptLanguageExtension_constant_LOCATION_PARENT_MASK}
:::

[CodeCompletionLocation](#enum_ScriptLanguageExtension_CodeCompletionLocation) **LOCATION_PARENT_MASK** = `256`

The option is from the containing class or a parent class, relative to the location of the code completion query. Perform a bitwise OR with the class depth (e.g. `0` for the local class, `1` for the parent, `2` for the grandparent, etc.) to store the depth of an option in the class or a parent class.

::: {#class_ScriptLanguageExtension_constant_LOCATION_OTHER_USER_CODE}
:::

[CodeCompletionLocation](#enum_ScriptLanguageExtension_CodeCompletionLocation) **LOCATION_OTHER_USER_CODE** = `512`

The option is from user code which is not local and not in a derived class (e.g. Autoload Singletons).

::: {#class_ScriptLanguageExtension_constant_LOCATION_OTHER}
:::

[CodeCompletionLocation](#enum_ScriptLanguageExtension_CodeCompletionLocation) **LOCATION_OTHER** = `1024`

The option is from other engine code, not covered by the other enum constants - e.g. built-in classes.

------------------------------------------------------------------------

::: {#enum_ScriptLanguageExtension_CodeCompletionKind}
:::

enum **CodeCompletionKind**: [🔗](#enum_ScriptLanguageExtension_CodeCompletionKind)

::: {#class_ScriptLanguageExtension_constant_CODE_COMPLETION_KIND_CLASS}
:::

[CodeCompletionKind](#enum_ScriptLanguageExtension_CodeCompletionKind) **CODE_COMPLETION_KIND_CLASS** = `0`

::: {.container .contribute}
There is currently no description for this enum. Please help us by [contributing one](https://contributing.godotengine.org/en/latest/documentation/class_reference.html)!
:::

::: {#class_ScriptLanguageExtension_constant_CODE_COMPLETION_KIND_FUNCTION}
:::

[CodeCompletionKind](#enum_ScriptLanguageExtension_CodeCompletionKind) **CODE_COMPLETION_KIND_FUNCTION** = `1`

::: {.container .contribute}
There is currently no description for this enum. Please help us by [contributing one](https://contributing.godotengine.org/en/latest/documentation/class_reference.html)!
:::

::: {#class_ScriptLanguageExtension_constant_CODE_COMPLETION_KIND_SIGNAL}
:::

[CodeCompletionKind](#enum_ScriptLanguageExtension_CodeCompletionKind) **CODE_COMPLETION_KIND_SIGNAL** = `2`

::: {.container .contribute}
There is currently no description for this enum. Please help us by [contributing one](https://contributing.godotengine.org/en/latest/documentation/class_reference.html)!
:::

::: {#class_ScriptLanguageExtension_constant_CODE_COMPLETION_KIND_VARIABLE}
:::

[CodeCompletionKind](#enum_ScriptLanguageExtension_CodeCompletionKind) **CODE_COMPLETION_KIND_VARIABLE** = `3`

::: {.container .contribute}
There is currently no description for this enum. Please help us by [contributing one](https://contributing.godotengine.org/en/latest/documentation/class_reference.html)!
:::

::: {#class_ScriptLanguageExtension_constant_CODE_COMPLETION_KIND_MEMBER}
:::

[CodeCompletionKind](#enum_ScriptLanguageExtension_CodeCompletionKind) **CODE_COMPLETION_KIND_MEMBER** = `4`

::: {.container .contribute}
There is currently no description for this enum. Please help us by [contributing one](https://contributing.godotengine.org/en/latest/documentation/class_reference.html)!
:::

::: {#class_ScriptLanguageExtension_constant_CODE_COMPLETION_KIND_ENUM}
:::

[CodeCompletionKind](#enum_ScriptLanguageExtension_CodeCompletionKind) **CODE_COMPLETION_KIND_ENUM** = `5`

::: {.container .contribute}
There is currently no description for this enum. Please help us by [contributing one](https://contributing.godotengine.org/en/latest/documentation/class_reference.html)!
:::

::: {#class_ScriptLanguageExtension_constant_CODE_COMPLETION_KIND_CONSTANT}
:::

[CodeCompletionKind](#enum_ScriptLanguageExtension_CodeCompletionKind) **CODE_COMPLETION_KIND_CONSTANT** = `6`

::: {.container .contribute}
There is currently no description for this enum. Please help us by [contributing one](https://contributing.godotengine.org/en/latest/documentation/class_reference.html)!
:::

::: {#class_ScriptLanguageExtension_constant_CODE_COMPLETION_KIND_NODE_PATH}
:::

[CodeCompletionKind](#enum_ScriptLanguageExtension_CodeCompletionKind) **CODE_COMPLETION_KIND_NODE_PATH** = `7`

::: {.container .contribute}
There is currently no description for this enum. Please help us by [contributing one](https://contributing.godotengine.org/en/latest/documentation/class_reference.html)!
:::

::: {#class_ScriptLanguageExtension_constant_CODE_COMPLETION_KIND_FILE_PATH}
:::

[CodeCompletionKind](#enum_ScriptLanguageExtension_CodeCompletionKind) **CODE_COMPLETION_KIND_FILE_PATH** = `8`

::: {.container .contribute}
There is currently no description for this enum. Please help us by [contributing one](https://contributing.godotengine.org/en/latest/documentation/class_reference.html)!
:::

::: {#class_ScriptLanguageExtension_constant_CODE_COMPLETION_KIND_PLAIN_TEXT}
:::

[CodeCompletionKind](#enum_ScriptLanguageExtension_CodeCompletionKind) **CODE_COMPLETION_KIND_PLAIN_TEXT** = `9`

::: {.container .contribute}
There is currently no description for this enum. Please help us by [contributing one](https://contributing.godotengine.org/en/latest/documentation/class_reference.html)!
:::

::: {#class_ScriptLanguageExtension_constant_CODE_COMPLETION_KIND_KEYWORD}
:::

[CodeCompletionKind](#enum_ScriptLanguageExtension_CodeCompletionKind) **CODE_COMPLETION_KIND_KEYWORD** = `10`

::: {.container .contribute}
There is currently no description for this enum. Please help us by [contributing one](https://contributing.godotengine.org/en/latest/documentation/class_reference.html)!
:::

::: {#class_ScriptLanguageExtension_constant_CODE_COMPLETION_KIND_MAX}
:::

[CodeCompletionKind](#enum_ScriptLanguageExtension_CodeCompletionKind) **CODE_COMPLETION_KIND_MAX** = `11`

::: {.container .contribute}
There is currently no description for this enum. Please help us by [contributing one](https://contributing.godotengine.org/en/latest/documentation/class_reference.html)!
:::

------------------------------------------------------------------------

## Method Descriptions

::: {#class_ScriptLanguageExtension_private_method__add_global_constant}
:::

void (No return value.) **\_add_global_constant**(name: [StringName](#class_StringName), value: [Variant](#class_Variant)) virtual (This method should typically be overridden by the user to have any effect.) required (This method is required to be overridden when extending its base class.) [🔗](#class_ScriptLanguageExtension_private_method__add_global_constant)

::: {.container .contribute}
There is currently no description for this method. Please help us by [contributing one](https://contributing.godotengine.org/en/latest/documentation/class_reference.html)!
:::

------------------------------------------------------------------------

::: {#class_ScriptLanguageExtension_private_method__add_named_global_constant}
:::

void (No return value.) **\_add_named_global_constant**(name: [StringName](#class_StringName), value: [Variant](#class_Variant)) virtual (This method should typically be overridden by the user to have any effect.) required (This method is required to be overridden when extending its base class.) [🔗](#class_ScriptLanguageExtension_private_method__add_named_global_constant)

::: {.container .contribute}
There is currently no description for this method. Please help us by [contributing one](https://contributing.godotengine.org/en/latest/documentation/class_reference.html)!
:::

------------------------------------------------------------------------

::: {#class_ScriptLanguageExtension_private_method__auto_indent_code}
:::

[String](#class_String) **\_auto_indent_code**(code: [String](#class_String), from_line: [int](#class_int), to_line: [int](#class_int)) virtual (This method should typically be overridden by the user to have any effect.) required (This method is required to be overridden when extending its base class.) const (This method has no side effects. It doesn\'t modify any of the instance\'s member variables.) [🔗](#class_ScriptLanguageExtension_private_method__auto_indent_code)

::: {.container .contribute}
There is currently no description for this method. Please help us by [contributing one](https://contributing.godotengine.org/en/latest/documentation/class_reference.html)!
:::

------------------------------------------------------------------------

::: {#class_ScriptLanguageExtension_private_method__can_inherit_from_file}
:::

[bool](#class_bool) **\_can_inherit_from_file**() virtual (This method should typically be overridden by the user to have any effect.) required (This method is required to be overridden when extending its base class.) const (This method has no side effects. It doesn\'t modify any of the instance\'s member variables.) [🔗](#class_ScriptLanguageExtension_private_method__can_inherit_from_file)

::: {.container .contribute}
There is currently no description for this method. Please help us by [contributing one](https://contributing.godotengine.org/en/latest/documentation/class_reference.html)!
:::

------------------------------------------------------------------------

::: {#class_ScriptLanguageExtension_private_method__can_make_function}
:::

[bool](#class_bool) **\_can_make_function**() virtual (This method should typically be overridden by the user to have any effect.) required (This method is required to be overridden when extending its base class.) const (This method has no side effects. It doesn\'t modify any of the instance\'s member variables.) [🔗](#class_ScriptLanguageExtension_private_method__can_make_function)

::: {.container .contribute}
There is currently no description for this method. Please help us by [contributing one](https://contributing.godotengine.org/en/latest/documentation/class_reference.html)!
:::

------------------------------------------------------------------------

::: {#class_ScriptLanguageExtension_private_method__complete_code}
:::

[Dictionary](#class_Dictionary) **\_complete_code**(code: [String](#class_String), path: [String](#class_String), owner: [Object](#class_Object)) virtual (This method should typically be overridden by the user to have any effect.) required (This method is required to be overridden when extending its base class.) const (This method has no side effects. It doesn\'t modify any of the instance\'s member variables.) [🔗](#class_ScriptLanguageExtension_private_method__complete_code)

::: {.container .contribute}
There is currently no description for this method. Please help us by [contributing one](https://contributing.godotengine.org/en/latest/documentation/class_reference.html)!
:::

------------------------------------------------------------------------

::: {#class_ScriptLanguageExtension_private_method__create_script}
:::

[Object](#class_Object) **\_create_script**() virtual (This method should typically be overridden by the user to have any effect.) const (This method has no side effects. It doesn\'t modify any of the instance\'s member variables.) [🔗](#class_ScriptLanguageExtension_private_method__create_script)

**Deprecated:** This method is not called by the engine.

------------------------------------------------------------------------

::: {#class_ScriptLanguageExtension_private_method__debug_get_current_stack_info}
:::

[Array](#class_Array)\[[Dictionary](#class_Dictionary)\] **\_debug_get_current_stack_info**() virtual (This method should typically be overridden by the user to have any effect.) required (This method is required to be overridden when extending its base class.) [🔗](#class_ScriptLanguageExtension_private_method__debug_get_current_stack_info)

::: {.container .contribute}
There is currently no description for this method. Please help us by [contributing one](https://contributing.godotengine.org/en/latest/documentation/class_reference.html)!
:::

------------------------------------------------------------------------

::: {#class_ScriptLanguageExtension_private_method__debug_get_error}
:::

[String](#class_String) **\_debug_get_error**() virtual (This method should typically be overridden by the user to have any effect.) required (This method is required to be overridden when extending its base class.) const (This method has no side effects. It doesn\'t modify any of the instance\'s member variables.) [🔗](#class_ScriptLanguageExtension_private_method__debug_get_error)

::: {.container .contribute}
There is currently no description for this method. Please help us by [contributing one](https://contributing.godotengine.org/en/latest/documentation/class_reference.html)!
:::

------------------------------------------------------------------------

::: {#class_ScriptLanguageExtension_private_method__debug_get_globals}
:::

[Dictionary](#class_Dictionary) **\_debug_get_globals**(max_subitems: [int](#class_int), max_depth: [int](#class_int)) virtual (This method should typically be overridden by the user to have any effect.) required (This method is required to be overridden when extending its base class.) [🔗](#class_ScriptLanguageExtension_private_method__debug_get_globals)

::: {.container .contribute}
There is currently no description for this method. Please help us by [contributing one](https://contributing.godotengine.org/en/latest/documentation/class_reference.html)!
:::

------------------------------------------------------------------------

::: {#class_ScriptLanguageExtension_private_method__debug_get_stack_level_count}
:::

[int](#class_int) **\_debug_get_stack_level_count**() virtual (This method should typically be overridden by the user to have any effect.) required (This method is required to be overridden when extending its base class.) const (This method has no side effects. It doesn\'t modify any of the instance\'s member variables.) [🔗](#class_ScriptLanguageExtension_private_method__debug_get_stack_level_count)

::: {.container .contribute}
There is currently no description for this method. Please help us by [contributing one](https://contributing.godotengine.org/en/latest/documentation/class_reference.html)!
:::

------------------------------------------------------------------------

::: {#class_ScriptLanguageExtension_private_method__debug_get_stack_level_function}
:::

[String](#class_String) **\_debug_get_stack_level_function**(level: [int](#class_int)) virtual (This method should typically be overridden by the user to have any effect.) required (This method is required to be overridden when extending its base class.) const (This method has no side effects. It doesn\'t modify any of the instance\'s member variables.) [🔗](#class_ScriptLanguageExtension_private_method__debug_get_stack_level_function)

::: {.container .contribute}
There is currently no description for this method. Please help us by [contributing one](https://contributing.godotengine.org/en/latest/documentation/class_reference.html)!
:::

------------------------------------------------------------------------

::: {#class_ScriptLanguageExtension_private_method__debug_get_stack_level_instance}
:::

`void*` **\_debug_get_stack_level_instance**(level: [int](#class_int)) virtual (This method should typically be overridden by the user to have any effect.) required (This method is required to be overridden when extending its base class.) [🔗](#class_ScriptLanguageExtension_private_method__debug_get_stack_level_instance)

::: {.container .contribute}
There is currently no description for this method. Please help us by [contributing one](https://contributing.godotengine.org/en/latest/documentation/class_reference.html)!
:::

------------------------------------------------------------------------

::: {#class_ScriptLanguageExtension_private_method__debug_get_stack_level_line}
:::

[int](#class_int) **\_debug_get_stack_level_line**(level: [int](#class_int)) virtual (This method should typically be overridden by the user to have any effect.) required (This method is required to be overridden when extending its base class.) const (This method has no side effects. It doesn\'t modify any of the instance\'s member variables.) [🔗](#class_ScriptLanguageExtension_private_method__debug_get_stack_level_line)

::: {.container .contribute}
There is currently no description for this method. Please help us by [contributing one](https://contributing.godotengine.org/en/latest/documentation/class_reference.html)!
:::

------------------------------------------------------------------------

::: {#class_ScriptLanguageExtension_private_method__debug_get_stack_level_locals}
:::

[Dictionary](#class_Dictionary) **\_debug_get_stack_level_locals**(level: [int](#class_int), max_subitems: [int](#class_int), max_depth: [int](#class_int)) virtual (This method should typically be overridden by the user to have any effect.) required (This method is required to be overridden when extending its base class.) [🔗](#class_ScriptLanguageExtension_private_method__debug_get_stack_level_locals)

::: {.container .contribute}
There is currently no description for this method. Please help us by [contributing one](https://contributing.godotengine.org/en/latest/documentation/class_reference.html)!
:::

------------------------------------------------------------------------

::: {#class_ScriptLanguageExtension_private_method__debug_get_stack_level_members}
:::

[Dictionary](#class_Dictionary) **\_debug_get_stack_level_members**(level: [int](#class_int), max_subitems: [int](#class_int), max_depth: [int](#class_int)) virtual (This method should typically be overridden by the user to have any effect.) required (This method is required to be overridden when extending its base class.) [🔗](#class_ScriptLanguageExtension_private_method__debug_get_stack_level_members)

::: {.container .contribute}
There is currently no description for this method. Please help us by [contributing one](https://contributing.godotengine.org/en/latest/documentation/class_reference.html)!
:::

------------------------------------------------------------------------

::: {#class_ScriptLanguageExtension_private_method__debug_get_stack_level_source}
:::

[String](#class_String) **\_debug_get_stack_level_source**(level: [int](#class_int)) virtual (This method should typically be overridden by the user to have any effect.) required (This method is required to be overridden when extending its base class.) const (This method has no side effects. It doesn\'t modify any of the instance\'s member variables.) [🔗](#class_ScriptLanguageExtension_private_method__debug_get_stack_level_source)

Returns the source associated with a given debug stack position.

------------------------------------------------------------------------

::: {#class_ScriptLanguageExtension_private_method__debug_parse_stack_level_expression}
:::

[String](#class_String) **\_debug_parse_stack_level_expression**(level: [int](#class_int), expression: [String](#class_String), max_subitems: [int](#class_int), max_depth: [int](#class_int)) virtual (This method should typically be overridden by the user to have any effect.) required (This method is required to be overridden when extending its base class.) [🔗](#class_ScriptLanguageExtension_private_method__debug_parse_stack_level_expression)

::: {.container .contribute}
There is currently no description for this method. Please help us by [contributing one](https://contributing.godotengine.org/en/latest/documentation/class_reference.html)!
:::

------------------------------------------------------------------------

::: {#class_ScriptLanguageExtension_private_method__find_function}
:::

[int](#class_int) **\_find_function**(function: [String](#class_String), code: [String](#class_String)) virtual (This method should typically be overridden by the user to have any effect.) required (This method is required to be overridden when extending its base class.) const (This method has no side effects. It doesn\'t modify any of the instance\'s member variables.) [🔗](#class_ScriptLanguageExtension_private_method__find_function)

Returns the line where the function is defined in the code, or `-1` if the function is not present.

------------------------------------------------------------------------

::: {#class_ScriptLanguageExtension_private_method__finish}
:::

void (No return value.) **\_finish**() virtual (This method should typically be overridden by the user to have any effect.) required (This method is required to be overridden when extending its base class.) [🔗](#class_ScriptLanguageExtension_private_method__finish)

::: {.container .contribute}
There is currently no description for this method. Please help us by [contributing one](https://contributing.godotengine.org/en/latest/documentation/class_reference.html)!
:::

------------------------------------------------------------------------

::: {#class_ScriptLanguageExtension_private_method__frame}
:::

void (No return value.) **\_frame**() virtual (This method should typically be overridden by the user to have any effect.) required (This method is required to be overridden when extending its base class.) [🔗](#class_ScriptLanguageExtension_private_method__frame)

::: {.container .contribute}
There is currently no description for this method. Please help us by [contributing one](https://contributing.godotengine.org/en/latest/documentation/class_reference.html)!
:::

------------------------------------------------------------------------

::: {#class_ScriptLanguageExtension_private_method__get_built_in_templates}
:::

[Array](#class_Array)\[[Dictionary](#class_Dictionary)\] **\_get_built_in_templates**(object: [StringName](#class_StringName)) virtual (This method should typically be overridden by the user to have any effect.) required (This method is required to be overridden when extending its base class.) const (This method has no side effects. It doesn\'t modify any of the instance\'s member variables.) [🔗](#class_ScriptLanguageExtension_private_method__get_built_in_templates)

::: {.container .contribute}
There is currently no description for this method. Please help us by [contributing one](https://contributing.godotengine.org/en/latest/documentation/class_reference.html)!
:::

------------------------------------------------------------------------

::: {#class_ScriptLanguageExtension_private_method__get_comment_delimiters}
:::

[PackedStringArray](#class_PackedStringArray) **\_get_comment_delimiters**() virtual (This method should typically be overridden by the user to have any effect.) required (This method is required to be overridden when extending its base class.) const (This method has no side effects. It doesn\'t modify any of the instance\'s member variables.) [🔗](#class_ScriptLanguageExtension_private_method__get_comment_delimiters)

::: {.container .contribute}
There is currently no description for this method. Please help us by [contributing one](https://contributing.godotengine.org/en/latest/documentation/class_reference.html)!
:::

------------------------------------------------------------------------

::: {#class_ScriptLanguageExtension_private_method__get_doc_comment_delimiters}
:::

[PackedStringArray](#class_PackedStringArray) **\_get_doc_comment_delimiters**() virtual (This method should typically be overridden by the user to have any effect.) const (This method has no side effects. It doesn\'t modify any of the instance\'s member variables.) [🔗](#class_ScriptLanguageExtension_private_method__get_doc_comment_delimiters)

::: {.container .contribute}
There is currently no description for this method. Please help us by [contributing one](https://contributing.godotengine.org/en/latest/documentation/class_reference.html)!
:::

------------------------------------------------------------------------

::: {#class_ScriptLanguageExtension_private_method__get_extension}
:::

[String](#class_String) **\_get_extension**() virtual (This method should typically be overridden by the user to have any effect.) required (This method is required to be overridden when extending its base class.) const (This method has no side effects. It doesn\'t modify any of the instance\'s member variables.) [🔗](#class_ScriptLanguageExtension_private_method__get_extension)

::: {.container .contribute}
There is currently no description for this method. Please help us by [contributing one](https://contributing.godotengine.org/en/latest/documentation/class_reference.html)!
:::

------------------------------------------------------------------------

::: {#class_ScriptLanguageExtension_private_method__get_global_class_name}
:::

[Dictionary](#class_Dictionary) **\_get_global_class_name**(path: [String](#class_String)) virtual (This method should typically be overridden by the user to have any effect.) required (This method is required to be overridden when extending its base class.) const (This method has no side effects. It doesn\'t modify any of the instance\'s member variables.) [🔗](#class_ScriptLanguageExtension_private_method__get_global_class_name)

::: {.container .contribute}
There is currently no description for this method. Please help us by [contributing one](https://contributing.godotengine.org/en/latest/documentation/class_reference.html)!
:::

------------------------------------------------------------------------

::: {#class_ScriptLanguageExtension_private_method__get_name}
:::

[String](#class_String) **\_get_name**() virtual (This method should typically be overridden by the user to have any effect.) required (This method is required to be overridden when extending its base class.) const (This method has no side effects. It doesn\'t modify any of the instance\'s member variables.) [🔗](#class_ScriptLanguageExtension_private_method__get_name)

::: {.container .contribute}
There is currently no description for this method. Please help us by [contributing one](https://contributing.godotengine.org/en/latest/documentation/class_reference.html)!
:::

------------------------------------------------------------------------

::: {#class_ScriptLanguageExtension_private_method__get_public_annotations}
:::

[Array](#class_Array)\[[Dictionary](#class_Dictionary)\] **\_get_public_annotations**() virtual (This method should typically be overridden by the user to have any effect.) required (This method is required to be overridden when extending its base class.) const (This method has no side effects. It doesn\'t modify any of the instance\'s member variables.) [🔗](#class_ScriptLanguageExtension_private_method__get_public_annotations)

::: {.container .contribute}
There is currently no description for this method. Please help us by [contributing one](https://contributing.godotengine.org/en/latest/documentation/class_reference.html)!
:::

------------------------------------------------------------------------

::: {#class_ScriptLanguageExtension_private_method__get_public_constants}
:::

[Dictionary](#class_Dictionary) **\_get_public_constants**() virtual (This method should typically be overridden by the user to have any effect.) required (This method is required to be overridden when extending its base class.) const (This method has no side effects. It doesn\'t modify any of the instance\'s member variables.) [🔗](#class_ScriptLanguageExtension_private_method__get_public_constants)

::: {.container .contribute}
There is currently no description for this method. Please help us by [contributing one](https://contributing.godotengine.org/en/latest/documentation/class_reference.html)!
:::

------------------------------------------------------------------------

::: {#class_ScriptLanguageExtension_private_method__get_public_functions}
:::

[Array](#class_Array)\[[Dictionary](#class_Dictionary)\] **\_get_public_functions**() virtual (This method should typically be overridden by the user to have any effect.) required (This method is required to be overridden when extending its base class.) const (This method has no side effects. It doesn\'t modify any of the instance\'s member variables.) [🔗](#class_ScriptLanguageExtension_private_method__get_public_functions)

::: {.container .contribute}
There is currently no description for this method. Please help us by [contributing one](https://contributing.godotengine.org/en/latest/documentation/class_reference.html)!
:::

------------------------------------------------------------------------

::: {#class_ScriptLanguageExtension_private_method__get_recognized_extensions}
:::

[PackedStringArray](#class_PackedStringArray) **\_get_recognized_extensions**() virtual (This method should typically be overridden by the user to have any effect.) required (This method is required to be overridden when extending its base class.) const (This method has no side effects. It doesn\'t modify any of the instance\'s member variables.) [🔗](#class_ScriptLanguageExtension_private_method__get_recognized_extensions)

::: {.container .contribute}
There is currently no description for this method. Please help us by [contributing one](https://contributing.godotengine.org/en/latest/documentation/class_reference.html)!
:::

------------------------------------------------------------------------

::: {#class_ScriptLanguageExtension_private_method__get_reserved_words}
:::

[PackedStringArray](#class_PackedStringArray) **\_get_reserved_words**() virtual (This method should typically be overridden by the user to have any effect.) required (This method is required to be overridden when extending its base class.) const (This method has no side effects. It doesn\'t modify any of the instance\'s member variables.) [🔗](#class_ScriptLanguageExtension_private_method__get_reserved_words)

::: {.container .contribute}
There is currently no description for this method. Please help us by [contributing one](https://contributing.godotengine.org/en/latest/documentation/class_reference.html)!
:::

------------------------------------------------------------------------

::: {#class_ScriptLanguageExtension_private_method__get_string_delimiters}
:::

[PackedStringArray](#class_PackedStringArray) **\_get_string_delimiters**() virtual (This method should typically be overridden by the user to have any effect.) required (This method is required to be overridden when extending its base class.) const (This method has no side effects. It doesn\'t modify any of the instance\'s member variables.) [🔗](#class_ScriptLanguageExtension_private_method__get_string_delimiters)

::: {.container .contribute}
There is currently no description for this method. Please help us by [contributing one](https://contributing.godotengine.org/en/latest/documentation/class_reference.html)!
:::

------------------------------------------------------------------------

::: {#class_ScriptLanguageExtension_private_method__get_type}
:::

[String](#class_String) **\_get_type**() virtual (This method should typically be overridden by the user to have any effect.) required (This method is required to be overridden when extending its base class.) const (This method has no side effects. It doesn\'t modify any of the instance\'s member variables.) [🔗](#class_ScriptLanguageExtension_private_method__get_type)

::: {.container .contribute}
There is currently no description for this method. Please help us by [contributing one](https://contributing.godotengine.org/en/latest/documentation/class_reference.html)!
:::

------------------------------------------------------------------------

::: {#class_ScriptLanguageExtension_private_method__handles_global_class_type}
:::

[bool](#class_bool) **\_handles_global_class_type**(type: [String](#class_String)) virtual (This method should typically be overridden by the user to have any effect.) required (This method is required to be overridden when extending its base class.) const (This method has no side effects. It doesn\'t modify any of the instance\'s member variables.) [🔗](#class_ScriptLanguageExtension_private_method__handles_global_class_type)

::: {.container .contribute}
There is currently no description for this method. Please help us by [contributing one](https://contributing.godotengine.org/en/latest/documentation/class_reference.html)!
:::

------------------------------------------------------------------------

::: {#class_ScriptLanguageExtension_private_method__has_named_classes}
:::

[bool](#class_bool) **\_has_named_classes**() virtual (This method should typically be overridden by the user to have any effect.) const (This method has no side effects. It doesn\'t modify any of the instance\'s member variables.) [🔗](#class_ScriptLanguageExtension_private_method__has_named_classes)

**Deprecated:** This method is not called by the engine.

------------------------------------------------------------------------

::: {#class_ScriptLanguageExtension_private_method__init}
:::

void (No return value.) **\_init**() virtual (This method should typically be overridden by the user to have any effect.) required (This method is required to be overridden when extending its base class.) [🔗](#class_ScriptLanguageExtension_private_method__init)

::: {.container .contribute}
There is currently no description for this method. Please help us by [contributing one](https://contributing.godotengine.org/en/latest/documentation/class_reference.html)!
:::

------------------------------------------------------------------------

::: {#class_ScriptLanguageExtension_private_method__is_control_flow_keyword}
:::

[bool](#class_bool) **\_is_control_flow_keyword**(keyword: [String](#class_String)) virtual (This method should typically be overridden by the user to have any effect.) required (This method is required to be overridden when extending its base class.) const (This method has no side effects. It doesn\'t modify any of the instance\'s member variables.) [🔗](#class_ScriptLanguageExtension_private_method__is_control_flow_keyword)

::: {.container .contribute}
There is currently no description for this method. Please help us by [contributing one](https://contributing.godotengine.org/en/latest/documentation/class_reference.html)!
:::

------------------------------------------------------------------------

::: {#class_ScriptLanguageExtension_private_method__is_using_templates}
:::

[bool](#class_bool) **\_is_using_templates**() virtual (This method should typically be overridden by the user to have any effect.) required (This method is required to be overridden when extending its base class.) [🔗](#class_ScriptLanguageExtension_private_method__is_using_templates)

::: {.container .contribute}
There is currently no description for this method. Please help us by [contributing one](https://contributing.godotengine.org/en/latest/documentation/class_reference.html)!
:::

------------------------------------------------------------------------

::: {#class_ScriptLanguageExtension_private_method__lookup_code}
:::

[Dictionary](#class_Dictionary) **\_lookup_code**(code: [String](#class_String), symbol: [String](#class_String), path: [String](#class_String), owner: [Object](#class_Object)) virtual (This method should typically be overridden by the user to have any effect.) required (This method is required to be overridden when extending its base class.) const (This method has no side effects. It doesn\'t modify any of the instance\'s member variables.) [🔗](#class_ScriptLanguageExtension_private_method__lookup_code)

::: {.container .contribute}
There is currently no description for this method. Please help us by [contributing one](https://contributing.godotengine.org/en/latest/documentation/class_reference.html)!
:::

------------------------------------------------------------------------

::: {#class_ScriptLanguageExtension_private_method__make_function}
:::

[String](#class_String) **\_make_function**(class_name: [String](#class_String), function_name: [String](#class_String), function_args: [PackedStringArray](#class_PackedStringArray)) virtual (This method should typically be overridden by the user to have any effect.) required (This method is required to be overridden when extending its base class.) const (This method has no side effects. It doesn\'t modify any of the instance\'s member variables.) [🔗](#class_ScriptLanguageExtension_private_method__make_function)

::: {.container .contribute}
There is currently no description for this method. Please help us by [contributing one](https://contributing.godotengine.org/en/latest/documentation/class_reference.html)!
:::

------------------------------------------------------------------------

::: {#class_ScriptLanguageExtension_private_method__make_template}
:::

[Script](#class_Script) **\_make_template**(template: [String](#class_String), class_name: [String](#class_String), base_class_name: [String](#class_String)) virtual (This method should typically be overridden by the user to have any effect.) required (This method is required to be overridden when extending its base class.) const (This method has no side effects. It doesn\'t modify any of the instance\'s member variables.) [🔗](#class_ScriptLanguageExtension_private_method__make_template)

::: {.container .contribute}
There is currently no description for this method. Please help us by [contributing one](https://contributing.godotengine.org/en/latest/documentation/class_reference.html)!
:::

------------------------------------------------------------------------

::: {#class_ScriptLanguageExtension_private_method__open_in_external_editor}
:::

[Error](#enum_@GlobalScope_Error) **\_open_in_external_editor**(script: [Script](#class_Script), line: [int](#class_int), column: [int](#class_int)) virtual (This method should typically be overridden by the user to have any effect.) required (This method is required to be overridden when extending its base class.) [🔗](#class_ScriptLanguageExtension_private_method__open_in_external_editor)

::: {.container .contribute}
There is currently no description for this method. Please help us by [contributing one](https://contributing.godotengine.org/en/latest/documentation/class_reference.html)!
:::

------------------------------------------------------------------------

::: {#class_ScriptLanguageExtension_private_method__overrides_external_editor}
:::

[bool](#class_bool) **\_overrides_external_editor**() virtual (This method should typically be overridden by the user to have any effect.) required (This method is required to be overridden when extending its base class.) [🔗](#class_ScriptLanguageExtension_private_method__overrides_external_editor)

::: {.container .contribute}
There is currently no description for this method. Please help us by [contributing one](https://contributing.godotengine.org/en/latest/documentation/class_reference.html)!
:::

------------------------------------------------------------------------

::: {#class_ScriptLanguageExtension_private_method__preferred_file_name_casing}
:::

[ScriptNameCasing](#enum_ScriptLanguage_ScriptNameCasing) **\_preferred_file_name_casing**() virtual (This method should typically be overridden by the user to have any effect.) const (This method has no side effects. It doesn\'t modify any of the instance\'s member variables.) [🔗](#class_ScriptLanguageExtension_private_method__preferred_file_name_casing)

::: {.container .contribute}
There is currently no description for this method. Please help us by [contributing one](https://contributing.godotengine.org/en/latest/documentation/class_reference.html)!
:::

------------------------------------------------------------------------

::: {#class_ScriptLanguageExtension_private_method__profiling_get_accumulated_data}
:::

[int](#class_int) **\_profiling_get_accumulated_data**(info_array: `ScriptLanguageExtensionProfilingInfo*`, info_max: [int](#class_int)) virtual (This method should typically be overridden by the user to have any effect.) required (This method is required to be overridden when extending its base class.) [🔗](#class_ScriptLanguageExtension_private_method__profiling_get_accumulated_data)

::: {.container .contribute}
There is currently no description for this method. Please help us by [contributing one](https://contributing.godotengine.org/en/latest/documentation/class_reference.html)!
:::

------------------------------------------------------------------------

::: {#class_ScriptLanguageExtension_private_method__profiling_get_frame_data}
:::

[int](#class_int) **\_profiling_get_frame_data**(info_array: `ScriptLanguageExtensionProfilingInfo*`, info_max: [int](#class_int)) virtual (This method should typically be overridden by the user to have any effect.) required (This method is required to be overridden when extending its base class.) [🔗](#class_ScriptLanguageExtension_private_method__profiling_get_frame_data)

::: {.container .contribute}
There is currently no description for this method. Please help us by [contributing one](https://contributing.godotengine.org/en/latest/documentation/class_reference.html)!
:::

------------------------------------------------------------------------

::: {#class_ScriptLanguageExtension_private_method__profiling_set_save_native_calls}
:::

void (No return value.) **\_profiling_set_save_native_calls**(enable: [bool](#class_bool)) virtual (This method should typically be overridden by the user to have any effect.) required (This method is required to be overridden when extending its base class.) [🔗](#class_ScriptLanguageExtension_private_method__profiling_set_save_native_calls)

::: {.container .contribute}
There is currently no description for this method. Please help us by [contributing one](https://contributing.godotengine.org/en/latest/documentation/class_reference.html)!
:::

------------------------------------------------------------------------

::: {#class_ScriptLanguageExtension_private_method__profiling_start}
:::

void (No return value.) **\_profiling_start**() virtual (This method should typically be overridden by the user to have any effect.) required (This method is required to be overridden when extending its base class.) [🔗](#class_ScriptLanguageExtension_private_method__profiling_start)

::: {.container .contribute}
There is currently no description for this method. Please help us by [contributing one](https://contributing.godotengine.org/en/latest/documentation/class_reference.html)!
:::

------------------------------------------------------------------------

::: {#class_ScriptLanguageExtension_private_method__profiling_stop}
:::

void (No return value.) **\_profiling_stop**() virtual (This method should typically be overridden by the user to have any effect.) required (This method is required to be overridden when extending its base class.) [🔗](#class_ScriptLanguageExtension_private_method__profiling_stop)

::: {.container .contribute}
There is currently no description for this method. Please help us by [contributing one](https://contributing.godotengine.org/en/latest/documentation/class_reference.html)!
:::

------------------------------------------------------------------------

::: {#class_ScriptLanguageExtension_private_method__reload_all_scripts}
:::

void (No return value.) **\_reload_all_scripts**() virtual (This method should typically be overridden by the user to have any effect.) required (This method is required to be overridden when extending its base class.) [🔗](#class_ScriptLanguageExtension_private_method__reload_all_scripts)

::: {.container .contribute}
There is currently no description for this method. Please help us by [contributing one](https://contributing.godotengine.org/en/latest/documentation/class_reference.html)!
:::

------------------------------------------------------------------------

::: {#class_ScriptLanguageExtension_private_method__reload_scripts}
:::

void (No return value.) **\_reload_scripts**(scripts: [Array](#class_Array), soft_reload: [bool](#class_bool)) virtual (This method should typically be overridden by the user to have any effect.) required (This method is required to be overridden when extending its base class.) [🔗](#class_ScriptLanguageExtension_private_method__reload_scripts)

Reloads all `scripts` from disk and the specifics of how that happens is **ScriptLanguageExtension** specific.

------------------------------------------------------------------------

::: {#class_ScriptLanguageExtension_private_method__reload_tool_script}
:::

void (No return value.) **\_reload_tool_script**(script: [Script](#class_Script), soft_reload: [bool](#class_bool)) virtual (This method should typically be overridden by the user to have any effect.) required (This method is required to be overridden when extending its base class.) [🔗](#class_ScriptLanguageExtension_private_method__reload_tool_script)

Reloads the given `script` from disk and the specifics of how that happens is **ScriptLanguageExtension** specific.

------------------------------------------------------------------------

::: {#class_ScriptLanguageExtension_private_method__remove_named_global_constant}
:::

void (No return value.) **\_remove_named_global_constant**(name: [StringName](#class_StringName)) virtual (This method should typically be overridden by the user to have any effect.) required (This method is required to be overridden when extending its base class.) [🔗](#class_ScriptLanguageExtension_private_method__remove_named_global_constant)

::: {.container .contribute}
There is currently no description for this method. Please help us by [contributing one](https://contributing.godotengine.org/en/latest/documentation/class_reference.html)!
:::

------------------------------------------------------------------------

::: {#class_ScriptLanguageExtension_private_method__supports_builtin_mode}
:::

[bool](#class_bool) **\_supports_builtin_mode**() virtual (This method should typically be overridden by the user to have any effect.) required (This method is required to be overridden when extending its base class.) const (This method has no side effects. It doesn\'t modify any of the instance\'s member variables.) [🔗](#class_ScriptLanguageExtension_private_method__supports_builtin_mode)

::: {.container .contribute}
There is currently no description for this method. Please help us by [contributing one](https://contributing.godotengine.org/en/latest/documentation/class_reference.html)!
:::

------------------------------------------------------------------------

::: {#class_ScriptLanguageExtension_private_method__supports_documentation}
:::

[bool](#class_bool) **\_supports_documentation**() virtual (This method should typically be overridden by the user to have any effect.) required (This method is required to be overridden when extending its base class.) const (This method has no side effects. It doesn\'t modify any of the instance\'s member variables.) [🔗](#class_ScriptLanguageExtension_private_method__supports_documentation)

::: {.container .contribute}
There is currently no description for this method. Please help us by [contributing one](https://contributing.godotengine.org/en/latest/documentation/class_reference.html)!
:::

------------------------------------------------------------------------

::: {#class_ScriptLanguageExtension_private_method__thread_enter}
:::

void (No return value.) **\_thread_enter**() virtual (This method should typically be overridden by the user to have any effect.) required (This method is required to be overridden when extending its base class.) [🔗](#class_ScriptLanguageExtension_private_method__thread_enter)

::: {.container .contribute}
There is currently no description for this method. Please help us by [contributing one](https://contributing.godotengine.org/en/latest/documentation/class_reference.html)!
:::

------------------------------------------------------------------------

::: {#class_ScriptLanguageExtension_private_method__thread_exit}
:::

void (No return value.) **\_thread_exit**() virtual (This method should typically be overridden by the user to have any effect.) required (This method is required to be overridden when extending its base class.) [🔗](#class_ScriptLanguageExtension_private_method__thread_exit)

::: {.container .contribute}
There is currently no description for this method. Please help us by [contributing one](https://contributing.godotengine.org/en/latest/documentation/class_reference.html)!
:::

------------------------------------------------------------------------

::: {#class_ScriptLanguageExtension_private_method__validate}
:::

[Dictionary](#class_Dictionary) **\_validate**(script: [String](#class_String), path: [String](#class_String), validate_functions: [bool](#class_bool), validate_errors: [bool](#class_bool), validate_warnings: [bool](#class_bool), validate_safe_lines: [bool](#class_bool)) virtual (This method should typically be overridden by the user to have any effect.) required (This method is required to be overridden when extending its base class.) const (This method has no side effects. It doesn\'t modify any of the instance\'s member variables.) [🔗](#class_ScriptLanguageExtension_private_method__validate)

::: {.container .contribute}
There is currently no description for this method. Please help us by [contributing one](https://contributing.godotengine.org/en/latest/documentation/class_reference.html)!
:::

------------------------------------------------------------------------

::: {#class_ScriptLanguageExtension_private_method__validate_path}
:::

[String](#class_String) **\_validate_path**(path: [String](#class_String)) virtual (This method should typically be overridden by the user to have any effect.) required (This method is required to be overridden when extending its base class.) const (This method has no side effects. It doesn\'t modify any of the instance\'s member variables.) [🔗](#class_ScriptLanguageExtension_private_method__validate_path)

::: {.container .contribute}
There is currently no description for this method. Please help us by [contributing one](https://contributing.godotengine.org/en/latest/documentation/class_reference.html)!
:::
