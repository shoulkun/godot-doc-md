github_url
:   hide

# GDScriptTextDocument {#class_GDScriptTextDocument}

**Deprecated:** This class may be changed or removed in future versions.

**Inherits:** [RefCounted](#class_RefCounted) **\<** [Object](#class_Object)

Document related language server functionality.

## Description

Provides language server functionality related to documents.

## Methods

------------------------------------------------------------------------

## Method Descriptions

::: {#class_GDScriptTextDocument_method_codeLens}
:::

[Array](#class_Array) **codeLens**(params: [Dictionary](#class_Dictionary)) [🔗](#class_GDScriptTextDocument_method_codeLens)

**Deprecated:** Accessing LSP endpoints directly might lead to unwanted side effects. Connect to the server via TCP, like a regular language server client.

------------------------------------------------------------------------

::: {#class_GDScriptTextDocument_method_colorPresentation}
:::

[Array](#class_Array) **colorPresentation**(params: [Dictionary](#class_Dictionary)) [🔗](#class_GDScriptTextDocument_method_colorPresentation)

**Deprecated:** Accessing LSP endpoints directly might lead to unwanted side effects. Connect to the server via TCP, like a regular language server client.

------------------------------------------------------------------------

::: {#class_GDScriptTextDocument_method_completion}
:::

[Array](#class_Array) **completion**(params: [Dictionary](#class_Dictionary)) [🔗](#class_GDScriptTextDocument_method_completion)

**Deprecated:** Accessing LSP endpoints directly might lead to unwanted side effects. Connect to the server via TCP, like a regular language server client.

------------------------------------------------------------------------

::: {#class_GDScriptTextDocument_method_declaration}
:::

[Variant](#class_Variant) **declaration**(params: [Dictionary](#class_Dictionary)) [🔗](#class_GDScriptTextDocument_method_declaration)

**Deprecated:** Accessing LSP endpoints directly might lead to unwanted side effects. Connect to the server via TCP, like a regular language server client.

------------------------------------------------------------------------

::: {#class_GDScriptTextDocument_method_definition}
:::

[Array](#class_Array) **definition**(params: [Dictionary](#class_Dictionary)) [🔗](#class_GDScriptTextDocument_method_definition)

**Deprecated:** Accessing LSP endpoints directly might lead to unwanted side effects. Connect to the server via TCP, like a regular language server client.

------------------------------------------------------------------------

::: {#class_GDScriptTextDocument_method_didChange}
:::

void (No return value.) **didChange**(params: [Variant](#class_Variant)) [🔗](#class_GDScriptTextDocument_method_didChange)

**Deprecated:** Accessing LSP endpoints directly might lead to unwanted side effects. Connect to the server via TCP, like a regular language server client.

------------------------------------------------------------------------

::: {#class_GDScriptTextDocument_method_didClose}
:::

void (No return value.) **didClose**(params: [Variant](#class_Variant)) [🔗](#class_GDScriptTextDocument_method_didClose)

**Deprecated:** Accessing LSP endpoints directly might lead to unwanted side effects. Connect to the server via TCP, like a regular language server client.

------------------------------------------------------------------------

::: {#class_GDScriptTextDocument_method_didOpen}
:::

void (No return value.) **didOpen**(params: [Variant](#class_Variant)) [🔗](#class_GDScriptTextDocument_method_didOpen)

**Deprecated:** Accessing LSP endpoints directly might lead to unwanted side effects. Connect to the server via TCP, like a regular language server client.

------------------------------------------------------------------------

::: {#class_GDScriptTextDocument_method_didSave}
:::

void (No return value.) **didSave**(params: [Variant](#class_Variant)) [🔗](#class_GDScriptTextDocument_method_didSave)

**Deprecated:** Accessing LSP endpoints directly might lead to unwanted side effects. Connect to the server via TCP, like a regular language server client.

------------------------------------------------------------------------

::: {#class_GDScriptTextDocument_method_documentLink}
:::

[Array](#class_Array) **documentLink**(params: [Dictionary](#class_Dictionary)) [🔗](#class_GDScriptTextDocument_method_documentLink)

**Deprecated:** Accessing LSP endpoints directly might lead to unwanted side effects. Connect to the server via TCP, like a regular language server client.

------------------------------------------------------------------------

::: {#class_GDScriptTextDocument_method_documentSymbol}
:::

[Array](#class_Array) **documentSymbol**(params: [Dictionary](#class_Dictionary)) [🔗](#class_GDScriptTextDocument_method_documentSymbol)

**Deprecated:** Accessing LSP endpoints directly might lead to unwanted side effects. Connect to the server via TCP, like a regular language server client.

------------------------------------------------------------------------

::: {#class_GDScriptTextDocument_method_foldingRange}
:::

[Array](#class_Array) **foldingRange**(params: [Dictionary](#class_Dictionary)) [🔗](#class_GDScriptTextDocument_method_foldingRange)

**Deprecated:** Accessing LSP endpoints directly might lead to unwanted side effects. Connect to the server via TCP, like a regular language server client.

------------------------------------------------------------------------

::: {#class_GDScriptTextDocument_method_hover}
:::

[Variant](#class_Variant) **hover**(params: [Dictionary](#class_Dictionary)) [🔗](#class_GDScriptTextDocument_method_hover)

**Deprecated:** Accessing LSP endpoints directly might lead to unwanted side effects. Connect to the server via TCP, like a regular language server client.

------------------------------------------------------------------------

::: {#class_GDScriptTextDocument_method_nativeSymbol}
:::

[Variant](#class_Variant) **nativeSymbol**(params: [Dictionary](#class_Dictionary)) [🔗](#class_GDScriptTextDocument_method_nativeSymbol)

**Deprecated:** Accessing LSP endpoints directly might lead to unwanted side effects. Connect to the server via TCP, like a regular language server client.

------------------------------------------------------------------------

::: {#class_GDScriptTextDocument_method_prepareRename}
:::

[Variant](#class_Variant) **prepareRename**(params: [Dictionary](#class_Dictionary)) [🔗](#class_GDScriptTextDocument_method_prepareRename)

**Deprecated:** Accessing LSP endpoints directly might lead to unwanted side effects. Connect to the server via TCP, like a regular language server client.

------------------------------------------------------------------------

::: {#class_GDScriptTextDocument_method_references}
:::

[Array](#class_Array) **references**(params: [Dictionary](#class_Dictionary)) [🔗](#class_GDScriptTextDocument_method_references)

**Deprecated:** Accessing LSP endpoints directly might lead to unwanted side effects. Connect to the server via TCP, like a regular language server client.

------------------------------------------------------------------------

::: {#class_GDScriptTextDocument_method_rename}
:::

[Dictionary](#class_Dictionary) **rename**(params: [Dictionary](#class_Dictionary)) [🔗](#class_GDScriptTextDocument_method_rename)

**Deprecated:** Accessing LSP endpoints directly might lead to unwanted side effects. Connect to the server via TCP, like a regular language server client.

------------------------------------------------------------------------

::: {#class_GDScriptTextDocument_method_resolve}
:::

[Dictionary](#class_Dictionary) **resolve**(params: [Dictionary](#class_Dictionary)) [🔗](#class_GDScriptTextDocument_method_resolve)

**Deprecated:** Accessing LSP endpoints directly might lead to unwanted side effects. Connect to the server via TCP, like a regular language server client.

------------------------------------------------------------------------

::: {#class_GDScriptTextDocument_method_show_native_symbol_in_editor}
:::

void (No return value.) **show_native_symbol_in_editor**(symbol_id: [String](#class_String)) [🔗](#class_GDScriptTextDocument_method_show_native_symbol_in_editor)

**Deprecated:** Use [ScriptEditor.goto_help()](#class_ScriptEditor_method_goto_help) instead.

------------------------------------------------------------------------

::: {#class_GDScriptTextDocument_method_signatureHelp}
:::

[Variant](#class_Variant) **signatureHelp**(params: [Dictionary](#class_Dictionary)) [🔗](#class_GDScriptTextDocument_method_signatureHelp)

**Deprecated:** Accessing LSP endpoints directly might lead to unwanted side effects. Connect to the server via TCP, like a regular language server client.

------------------------------------------------------------------------

::: {#class_GDScriptTextDocument_method_willSaveWaitUntil}
:::

void (No return value.) **willSaveWaitUntil**(params: [Variant](#class_Variant)) [🔗](#class_GDScriptTextDocument_method_willSaveWaitUntil)

**Deprecated:** Accessing LSP endpoints directly might lead to unwanted side effects. Connect to the server via TCP, like a regular language server client.
