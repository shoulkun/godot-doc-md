::::::: document
  ------------- ------
  github_url:   hide
  ------------- ------

:::::: {#editorresourcetooltipplugin .section}
[]{#class-editorresourcetooltipplugin}

# EditorResourceTooltipPlugin

**Inherits:** :ref:\`RefCounted\<class_RefCounted\>\` **\<**
:ref:\`Object\<class_Object\>\`

A plugin that advanced tooltip for its handled resource type.

::: {#description .classref-introduction-group .section}
## Description

Resource tooltip plugins are used by
:ref:\`FileSystemDock\<class_FileSystemDock\>\` to generate customized
tooltips for specific resources. E.g. tooltip for a
:ref:\`Texture2D\<class_Texture2D\>\` displays a bigger preview and the
texture\'s dimensions.

A plugin must be first registered with
:ref:\`FileSystemDock.add_resource_tooltip_plugin()\<class_FileSystemDock_method_add_resource_tooltip_plugin\>\`.
When the user hovers a resource in filesystem dock which is handled by
the plugin,
:ref:\`_make_tooltip_for_path()\<class_EditorResourceTooltipPlugin_private_method__make_tooltip_for_path\>\`
is called to create the tooltip. It works similarly to
:ref:\`Control._make_custom_tooltip()\<class_Control_private_method__make_custom_tooltip\>\`.
:::

::: {#methods .classref-reftable-group .section}
## Methods

  ----------------------------------- ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------
  :ref:\`bool\<class_bool\>\`         :ref:\`_handles\<class_EditorResourceTooltipPlugin_private_method__handles\>\`(type: :ref:\`String\<class_String\>\`) \|virtual\| \|const\|
  :ref:\`Control\<class_Control\>\`   :ref:\`_make_tooltip_for_path\<class_EditorResourceTooltipPlugin_private_method__make_tooltip_for_path\>\`(path: :ref:\`String\<class_String\>\`, metadata: :ref:\`Dictionary\<class_Dictionary\>\`, base: :ref:\`Control\<class_Control\>\`) \|virtual\| \|const\|
  \|void\|                            :ref:\`request_thumbnail\<class_EditorResourceTooltipPlugin_method_request_thumbnail\>\`(path: :ref:\`String\<class_String\>\`, control: :ref:\`TextureRect\<class_TextureRect\>\`) \|const\|
  ----------------------------------- ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------
:::

------------------------------------------------------------------------

::: {#method-descriptions .classref-descriptions-group .section}
## Method Descriptions

:ref:\`bool\<class_bool\>\` **_handles**(type:
:ref:\`String\<class_String\>\`) \|virtual\| \|const\|
:ref:\`🔗\<class_EditorResourceTooltipPlugin_private_method__handles\>\`

Return `true`{.docutils .literal} if the plugin is going to handle the
given :ref:\`Resource\<class_Resource\>\` `type`{.docutils .literal}.

------------------------------------------------------------------------

:ref:\`Control\<class_Control\>\` **_make_tooltip_for_path**(path:
:ref:\`String\<class_String\>\`, metadata:
:ref:\`Dictionary\<class_Dictionary\>\`, base:
:ref:\`Control\<class_Control\>\`) \|virtual\| \|const\|
:ref:\`🔗\<class_EditorResourceTooltipPlugin_private_method__make_tooltip_for_path\>\`

Create and return a tooltip that will be displayed when the user hovers
a resource under the given `path`{.docutils .literal} in filesystem
dock.

The `metadata`{.docutils .literal} dictionary is provided by preview
generator (see
:ref:\`EditorResourcePreviewGenerator._generate()\<class_EditorResourcePreviewGenerator_private_method__generate\>\`).

`base`{.docutils .literal} is the base default tooltip, which is a
:ref:\`VBoxContainer\<class_VBoxContainer\>\` with a file name, type and
size labels. If another plugin handled the same file type,
`base`{.docutils .literal} will be output from the previous plugin. For
best result, make sure the base tooltip is part of the returned
:ref:\`Control\<class_Control\>\`.

**Note:** It\'s unadvised to use
:ref:\`ResourceLoader.load()\<class_ResourceLoader_method_load\>\`,
especially with heavy resources like models or textures, because it will
make the editor unresponsive when creating the tooltip. You can use
:ref:\`request_thumbnail()\<class_EditorResourceTooltipPlugin_method_request_thumbnail\>\`
if you want to display a preview in your tooltip.

**Note:** If you decide to discard the `base`{.docutils .literal}, make
sure to call :ref:\`Node.queue_free()\<class_Node_method_queue_free\>\`,
because it\'s not freed automatically.

``` literal-block

func _make_tooltip_for_path(path, metadata, base):
    var t_rect = TextureRect.new()
    request_thumbnail(path, t_rect)
    base.add_child(t_rect) # The TextureRect will appear at the bottom of the tooltip.
    return base
```

------------------------------------------------------------------------

\|void\| **request_thumbnail**(path: :ref:\`String\<class_String\>\`,
control: :ref:\`TextureRect\<class_TextureRect\>\`) \|const\|
:ref:\`🔗\<class_EditorResourceTooltipPlugin_method_request_thumbnail\>\`

Requests a thumbnail for the given
:ref:\`TextureRect\<class_TextureRect\>\`. The thumbnail is created
asynchronously by
:ref:\`EditorResourcePreview\<class_EditorResourcePreview\>\` and
automatically set when available.
:::
::::::
:::::::
