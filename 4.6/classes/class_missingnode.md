::::::: document
  ------------- ------
  github_url:   hide
  ------------- ------

:::::: {#missingnode .section}
[]{#class-missingnode}

# MissingNode

**Inherits:** :ref:\`Node\<class_Node\>\` **\<**
:ref:\`Object\<class_Object\>\`

An internal editor class intended for keeping the data of unrecognized
nodes.

::: {#description .classref-introduction-group .section}
## Description

This is an internal editor class intended for keeping data of nodes of
unknown type (most likely this type was supplied by an extension that is
no longer loaded). It can\'t be manually instantiated or placed in a
scene.

**Warning:** Ignore missing nodes unless you know what you are doing.
Existing properties on a missing node can be freely modified in code,
regardless of the type they are intended to be.
:::

::: {#properties .classref-reftable-group .section}
## Properties

  --------------------------------- ----------------------------------------------------------------------------------
  :ref:\`String\<class_String\>\`   :ref:\`original_class\<class_MissingNode_property_original_class\>\`
  :ref:\`String\<class_String\>\`   :ref:\`original_scene\<class_MissingNode_property_original_scene\>\`
  :ref:\`bool\<class_bool\>\`       :ref:\`recording_properties\<class_MissingNode_property_recording_properties\>\`
  :ref:\`bool\<class_bool\>\`       :ref:\`recording_signals\<class_MissingNode_property_recording_signals\>\`
  --------------------------------- ----------------------------------------------------------------------------------
:::

------------------------------------------------------------------------

::: {#property-descriptions .classref-descriptions-group .section}
## Property Descriptions

:ref:\`String\<class_String\>\` **original_class**
:ref:\`🔗\<class_MissingNode_property_original_class\>\`

- \|void\| **set_original_class**(value:
  :ref:\`String\<class_String\>\`)
- :ref:\`String\<class_String\>\` **get_original_class**()

The name of the class this node was supposed to be (see
:ref:\`Object.get_class()\<class_Object_method_get_class\>\`).

------------------------------------------------------------------------

:ref:\`String\<class_String\>\` **original_scene**
:ref:\`🔗\<class_MissingNode_property_original_scene\>\`

- \|void\| **set_original_scene**(value:
  :ref:\`String\<class_String\>\`)
- :ref:\`String\<class_String\>\` **get_original_scene**()

Returns the path of the scene this node was instance of originally.

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **recording_properties**
:ref:\`🔗\<class_MissingNode_property_recording_properties\>\`

- \|void\| **set_recording_properties**(value:
  :ref:\`bool\<class_bool\>\`)
- :ref:\`bool\<class_bool\>\` **is_recording_properties**()

If `true`{.docutils .literal}, allows new properties to be set along
with existing ones. If `false`{.docutils .literal}, only existing
properties\' values can be set, and new properties cannot be added.

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **recording_signals**
:ref:\`🔗\<class_MissingNode_property_recording_signals\>\`

- \|void\| **set_recording_signals**(value: :ref:\`bool\<class_bool\>\`)
- :ref:\`bool\<class_bool\>\` **is_recording_signals**()

If `true`{.docutils .literal}, allows new signals to be connected to
along with existing ones. If `false`{.docutils .literal}, only existing
signals can be connected to, and new signals cannot be added.
:::
::::::
:::::::
