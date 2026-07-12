::::::::: document
  ------------- ------
  github_url:   hide
  ------------- ------

:::::::: {#resourceimporter .section}
[]{#class-resourceimporter}

# ResourceImporter

**Inherits:** :ref:\`RefCounted\<class_RefCounted\>\` **\<**
:ref:\`Object\<class_Object\>\`

**Inherited By:**
:ref:\`EditorImportPlugin\<class_EditorImportPlugin\>\`,
:ref:\`ResourceImporterBitMap\<class_ResourceImporterBitMap\>\`,
:ref:\`ResourceImporterBMFont\<class_ResourceImporterBMFont\>\`,
:ref:\`ResourceImporterCSVTranslation\<class_ResourceImporterCSVTranslation\>\`,
:ref:\`ResourceImporterDynamicFont\<class_ResourceImporterDynamicFont\>\`,
:ref:\`ResourceImporterImage\<class_ResourceImporterImage\>\`,
:ref:\`ResourceImporterImageFont\<class_ResourceImporterImageFont\>\`,
:ref:\`ResourceImporterLayeredTexture\<class_ResourceImporterLayeredTexture\>\`,
:ref:\`ResourceImporterMP3\<class_ResourceImporterMP3\>\`,
:ref:\`ResourceImporterOBJ\<class_ResourceImporterOBJ\>\`,
:ref:\`ResourceImporterOggVorbis\<class_ResourceImporterOggVorbis\>\`,
:ref:\`ResourceImporterScene\<class_ResourceImporterScene\>\`,
:ref:\`ResourceImporterShaderFile\<class_ResourceImporterShaderFile\>\`,
:ref:\`ResourceImporterSVG\<class_ResourceImporterSVG\>\`,
:ref:\`ResourceImporterTexture\<class_ResourceImporterTexture\>\`,
:ref:\`ResourceImporterTextureAtlas\<class_ResourceImporterTextureAtlas\>\`,
:ref:\`ResourceImporterWAV\<class_ResourceImporterWAV\>\`

Base class for resource importers.

::: {#description .classref-introduction-group .section}
## Description

This is the base class for Godot\'s resource importers. To implement
your own resource importers using editor plugins, see
:ref:\`EditorImportPlugin\<class_EditorImportPlugin\>\`.
:::

::: {#tutorials .classref-introduction-group .section}
## Tutorials

- :doc:\`Import plugins \<../tutorials/plugins/editor/import_plugins\>\`
:::

::: {#methods .classref-reftable-group .section}
## Methods

  ------------------------------------------------------- -------------------------------------------------------------------------------------------------------------------------------------------------------------------
  :ref:\`PackedStringArray\<class_PackedStringArray\>\`   :ref:\`_get_build_dependencies\<class_ResourceImporter_private_method__get_build_dependencies\>\`(path: :ref:\`String\<class_String\>\`) \|virtual\| \|const\|
  ------------------------------------------------------- -------------------------------------------------------------------------------------------------------------------------------------------------------------------
:::

------------------------------------------------------------------------

::: {#enumerations .classref-descriptions-group .section}
## Enumerations

enum **ImportOrder**: :ref:\`🔗\<enum_ResourceImporter_ImportOrder\>\`

:ref:\`ImportOrder\<enum_ResourceImporter_ImportOrder\>\`
**IMPORT_ORDER_DEFAULT** = `0`{.docutils .literal}

The default import order.

:ref:\`ImportOrder\<enum_ResourceImporter_ImportOrder\>\`
**IMPORT_ORDER_SCENE** = `100`{.docutils .literal}

The import order for scenes, which ensures scenes are imported *after*
all other core resources such as textures. Custom importers should
generally have an import order lower than `100`{.docutils .literal} to
avoid issues when importing scenes that rely on custom resources.
:::

------------------------------------------------------------------------

::: {#method-descriptions .classref-descriptions-group .section}
## Method Descriptions

:ref:\`PackedStringArray\<class_PackedStringArray\>\`
**_get_build_dependencies**(path: :ref:\`String\<class_String\>\`)
\|virtual\| \|const\|
:ref:\`🔗\<class_ResourceImporter_private_method__get_build_dependencies\>\`

Called when the engine compilation profile editor wants to check what
build options an imported resource needs. For example,
:ref:\`ResourceImporterDynamicFont\<class_ResourceImporterDynamicFont\>\`
has a property called
:ref:\`ResourceImporterDynamicFont.multichannel_signed_distance_field\<class_ResourceImporterDynamicFont_property_multichannel_signed_distance_field\>\`,
that depends on the engine to be build with the \"msdfgen\" module. If
that resource happened to be a custom one, it would be handled like
this:

``` literal-block

func _get_build_dependencies(path):
    var resource = load(path)
    var dependencies = PackedStringArray()

    if resource.multichannel_signed_distance_field:
        dependencies.push_back("module_msdfgen_enabled")

    return dependencies
```
:::
::::::::
:::::::::
