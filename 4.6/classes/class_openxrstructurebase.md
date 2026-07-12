:::::::::: document
  ------------- ------
  github_url:   hide
  ------------- ------

::::::::: {#openxrstructurebase .section}
[]{#class-openxrstructurebase}

# OpenXRStructureBase

**Inherits:** :ref:\`RefCounted\<class_RefCounted\>\` **\<**
:ref:\`Object\<class_Object\>\`

**Inherited By:**
:ref:\`OpenXRSpatialContextPersistenceConfig\<class_OpenXRSpatialContextPersistenceConfig\>\`

Object for storing OpenXR structure data.

::: {#description .classref-introduction-group .section}
## Description

Object for storing OpenXR structure data that is passed when calling
into OpenXR APIs.
:::

::: {#properties .classref-reftable-group .section}
## Properties

  ----------------------------------------------------------- ----------------------------------------------------------
  :ref:\`OpenXRStructureBase\<class_OpenXRStructureBase\>\`   :ref:\`next\<class_OpenXRStructureBase_property_next\>\`
  ----------------------------------------------------------- ----------------------------------------------------------
:::

::: {#methods .classref-reftable-group .section}
## Methods

  --------------------------- ------------------------------------------------------------------------------------------------------------------------------
  :ref:\`int\<class_int\>\`   :ref:\`_get_header\<class_OpenXRStructureBase_private_method__get_header\>\`(next: :ref:\`int\<class_int\>\`) \|virtual\|
  :ref:\`int\<class_int\>\`   :ref:\`get_structure_type\<class_OpenXRStructureBase_method_get_structure_type\>\`()
  --------------------------- ------------------------------------------------------------------------------------------------------------------------------
:::

------------------------------------------------------------------------

::: {#property-descriptions .classref-descriptions-group .section}
## Property Descriptions

:ref:\`OpenXRStructureBase\<class_OpenXRStructureBase\>\` **next**
:ref:\`🔗\<class_OpenXRStructureBase_property_next\>\`

- \|void\| **set_next**(value:
  :ref:\`OpenXRStructureBase\<class_OpenXRStructureBase\>\`)
- :ref:\`OpenXRStructureBase\<class_OpenXRStructureBase\>\`
  **get_next**()

Setting another structure object here chains these structures together
to extend the API functionality. Consult the OpenXR documentation for
which structures can be used with a given API call.
:::

------------------------------------------------------------------------

:::: {#method-descriptions .classref-descriptions-group .section}
## Method Descriptions

:ref:\`int\<class_int\>\` **_get_header**(next:
:ref:\`int\<class_int\>\`) \|virtual\|
:ref:\`🔗\<class_OpenXRStructureBase_private_method__get_header\>\`

::: {.contribute .docutils .container}
There is currently no description for this method. Please help us by
[contributing
one](https://contributing.godotengine.org/en/latest/documentation/class_reference.html){.reference
.external}!
:::

------------------------------------------------------------------------

:ref:\`int\<class_int\>\` **get_structure_type**()
:ref:\`🔗\<class_OpenXRStructureBase_method_get_structure_type\>\`

Returns the structure type (OpenXR `XrStructureType`{.docutils
.literal}) used for this structure.
::::
:::::::::
::::::::::
