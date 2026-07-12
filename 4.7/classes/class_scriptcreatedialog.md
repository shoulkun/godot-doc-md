github_url
:   hide

# ScriptCreateDialog {#class_ScriptCreateDialog}

**Inherits:** [ConfirmationDialog](#class_ConfirmationDialog) **\<** [AcceptDialog](#class_AcceptDialog) **\<** [Window](#class_Window) **\<** [Viewport](#class_Viewport) **\<** [Node](#class_Node) **\<** [Object](#class_Object)

Godot editor\'s popup dialog for creating new [Script](#class_Script) files.

## Description

The **ScriptCreateDialog** creates script files according to a given template for a given scripting language. The standard use is to configure its fields prior to calling one of the [Window.popup()](#class_Window_method_popup) methods.

``` gdscript
func _ready():
    var dialog = ScriptCreateDialog.new();
    dialog.config("Node", "res://new_node.gd") # For in-engine types.
    dialog.config("\"res://base_node.gd\"", "res://derived_node.gd") # For script types.
    dialog.popup_centered()
```

``` csharp
public override void _Ready()
{
    var dialog = new ScriptCreateDialog();
    dialog.Config("Node", "res://NewNode.cs"); // For in-engine types.
    dialog.Config("\"res://BaseNode.cs\"", "res://DerivedNode.cs"); // For script types.
    dialog.PopupCentered();
}
```

## Properties

## Methods

------------------------------------------------------------------------

## Signals

::: {#class_ScriptCreateDialog_signal_script_created}
:::

**script_created**(script: [Script](#class_Script)) [🔗](#class_ScriptCreateDialog_signal_script_created)

Emitted when the user clicks the OK button.

------------------------------------------------------------------------

## Method Descriptions

::: {#class_ScriptCreateDialog_method_config}
:::

void (No return value.) **config**(inherits: [String](#class_String), path: [String](#class_String), built_in_enabled: [bool](#class_bool) = true, load_enabled: [bool](#class_bool) = true) [🔗](#class_ScriptCreateDialog_method_config)

Prefills required fields to configure the ScriptCreateDialog for use.
