:::::::::: {#core-functions-and-types .document}
[]{#doc-godot-cpp-core-types}

# Core functions and types {#core-functions-and-types .title}

godot-cpp\'s API is designed to be as similar as possible to Godot\'s
internal API.

This means that, in general, you can use the :ref:\`Engine details
\<doc_engine_architecture\>\` section to learn how to work with
godot-cpp. In addition, it can often be useful to browse the [engine\'s
code](https://github.com/godotengine/godot){.reference .external} for
examples for how to work with Godot\'s API.

That being said, there are some differences to be aware of, which are
documented here.

::: {#common-functions-and-macros .section}
# Common functions and macros

Please refer to :ref:\`doc_common_engine_methods_and_macros\` for
information on this. The functions and macros documented there are also
available in godot-cpp.
:::

:::::: {#core-types .section}
# Core types

Godot\'s :ref:\`Core types \<doc_core_types\>\` are also available in
godot-cpp, and the same recommendations apply as described in that
article. The types are regularly synchronized with the Godot codebase.

In your own code, you can also use [C++ STL
types](https://en.cppreference.com/w/cpp/container.html){.reference
.external}, or types from any library you choose, but they won\'t be
compatible with Godot\'s APIs.

::::: {#packed-arrays .section}
## Packed arrays

While in Godot, the `Packed*Array`{.docutils .literal} types are aliases
of `Vector`{.docutils .literal}, in godot-cpp, they\'re their own types,
using the Godot bindings. This is because `Packed*Array`{.docutils
.literal} are exposed to Godot and limited to only Godot types, whereas
`Vector`{.docutils .literal} can hold any C++ type which Godot might not
be able to understand.

In general, the `Packed*Array`{.docutils .literal} types work the same
way as their `Vector`{.docutils .literal} aliases, however, there are
some notable differences.

::: {#data-access .section}
### Data access

`Vector`{.docutils .literal} keeps its data entirely within the
GDExtension, whereas the `Packed*Array`{.docutils .literal} types keep
their data on the Godot side. This means that any time a
`Packed*Array`{.docutils .literal} is accessed, it needs to call into
Godot.

To efficiently read or write a large amount of data into a
`Packed*Array`{.docutils .literal}, you should call `.ptr()`{.docutils
.literal} (for reading) or `.ptrw()`{.docutils .literal} (for writing)
to get a pointer directly to the array\'s memory:

``` {.code .cpp .literal-block}

// BAD!
void my_bad_function(const PackedByteArray &p_array) {
    for (int i = 0; i < p_array.size(); i++) {
        // Each time this runs it needs to call into Godot.
        uint8_t byte = p_array[i];

        // .. do something with the byte.
    }
}

// GOOD :-)
void my_good_function(const PackedByteArray &p_array) {
    const uint8_t *array_ptr = p_array.ptr();
    for (int i = 0; i < p_array.size(); i++) {
        // This directly accesses the memory!
        uint8_t byte = array_ptr[i];

        // .. do something with the byte.
    }
}
```
:::

::: {#copying .section}
### Copying

`Variant`{.docutils .literal} wrappers for `Packed*Array`{.docutils
.literal} treat them as pass-by-reference, while the
`Packed*Array`{.docutils .literal} types themselves are pass-by-value
(implemented as copy-on-write).

In addition, it may be of interest that GDScript calls use the
`Variant`{.docutils .literal} call interface: Any
`Packed*Array`{.docutils .literal} arguments to your functions will be
passed in a `Variant`{.docutils .literal}, and unpacked from there. This
can create copies of the types, so the argument you receive may be a
copy of the argument that the function was called with. In practice,
this means you cannot rely on that the argument passed to you can be
modified at the caller\'s site.
:::
:::::
::::::

::: {#variant-class .section}
# Variant class

Please refer to :ref:\`doc_variant_class\` to learn about how to work
with `Variant`{.docutils .literal}.

Most importantly, you should be aware that all functions exposed through
the GDExtension API must be compatible with `Variant`{.docutils
.literal}.
:::

::: {#object-class .section}
# Object class

Please refer to :ref:\`doc_object_class\` to learn how to register and
work with your own `Object`{.docutils .literal} types.

We are not aware of any major differences between the godot-cpp
`Object`{.docutils .literal} API and Godot\'s internal
`Object`{.docutils .literal} API, except that some methods are available
in Godot\'s internal API that are not available in godot-cpp.

You should be aware that the pointer to your godot-cpp
`Object`{.docutils .literal} is different from the pointer that Godot
uses internally. This is because the godot-cpp version is an extension
instance, allocated separately from the original `Object`{.docutils
.literal}. However, in practice, this difference is usually not
noticeable.
:::
::::::::::
