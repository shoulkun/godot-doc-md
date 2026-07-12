::::::: document
  ------------- ------
  github_url:   hide
  ------------- ------

:::::: {#editorresourceconversionplugin .section}
[]{#class-editorresourceconversionplugin}

# EditorResourceConversionPlugin

**Inherits:** :ref:\`RefCounted\<class_RefCounted\>\` **\<**
:ref:\`Object\<class_Object\>\`

Plugin for adding custom converters from one resource format to another
in the editor resource picker context menu; for example, converting a
:ref:\`StandardMaterial3D\<class_StandardMaterial3D\>\` to a
:ref:\`ShaderMaterial\<class_ShaderMaterial\>\`.

::: {#description .classref-introduction-group .section}
## Description

**EditorResourceConversionPlugin** is invoked when the context menu is
brought up for a resource in the editor inspector. Relevant conversion
plugins will appear as menu options to convert the given resource to a
target type.

Below shows an example of a basic plugin that will convert an
:ref:\`ImageTexture\<class_ImageTexture\>\` to a
:ref:\`PortableCompressedTexture2D\<class_PortableCompressedTexture2D\>\`.

To use an **EditorResourceConversionPlugin**, register it using the
:ref:\`EditorPlugin.add_resource_conversion_plugin()\<class_EditorPlugin_method_add_resource_conversion_plugin\>\`
method first.
:::

::: {#methods .classref-reftable-group .section}
## Methods

  ------------------------------------- -----------------------------------------------------------------------------------------------------------------------------------------------------------
  :ref:\`Resource\<class_Resource\>\`   :ref:\`_convert\<class_EditorResourceConversionPlugin_private_method__convert\>\`(resource: :ref:\`Resource\<class_Resource\>\`) \|virtual\| \|const\|
  :ref:\`String\<class_String\>\`       :ref:\`_converts_to\<class_EditorResourceConversionPlugin_private_method__converts_to\>\`() \|virtual\| \|const\|
  :ref:\`bool\<class_bool\>\`           :ref:\`_handles\<class_EditorResourceConversionPlugin_private_method__handles\>\`(resource: :ref:\`Resource\<class_Resource\>\`) \|virtual\| \|const\|
  ------------------------------------- -----------------------------------------------------------------------------------------------------------------------------------------------------------
:::

------------------------------------------------------------------------

::: {#method-descriptions .classref-descriptions-group .section}
## Method Descriptions

:ref:\`Resource\<class_Resource\>\` **_convert**(resource:
:ref:\`Resource\<class_Resource\>\`) \|virtual\| \|const\|
:ref:\`🔗\<class_EditorResourceConversionPlugin_private_method__convert\>\`

Takes an input :ref:\`Resource\<class_Resource\>\` and converts it to
the type given in
:ref:\`_converts_to()\<class_EditorResourceConversionPlugin_private_method__converts_to\>\`.
The returned :ref:\`Resource\<class_Resource\>\` is the result of the
conversion, and the input :ref:\`Resource\<class_Resource\>\` remains
unchanged.

------------------------------------------------------------------------

:ref:\`String\<class_String\>\` **_converts_to**() \|virtual\|
\|const\|
:ref:\`🔗\<class_EditorResourceConversionPlugin_private_method__converts_to\>\`

Returns the class name of the target type of
:ref:\`Resource\<class_Resource\>\` that this plugin converts source
resources to.

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **_handles**(resource:
:ref:\`Resource\<class_Resource\>\`) \|virtual\| \|const\|
:ref:\`🔗\<class_EditorResourceConversionPlugin_private_method__handles\>\`

Called to determine whether a particular
:ref:\`Resource\<class_Resource\>\` can be converted to the target
resource type by this plugin.
:::
::::::
:::::::
