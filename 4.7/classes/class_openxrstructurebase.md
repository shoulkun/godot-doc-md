github_url
:   hide

# OpenXRStructureBase {#class_OpenXRStructureBase}

**Inherits:** [RefCounted](#class_RefCounted) **\<** [Object](#class_Object)

**Inherited By:** [OpenXRSpatialContextPersistenceConfig](#class_OpenXRSpatialContextPersistenceConfig)

Object for storing OpenXR structure data.

## Description

Object for storing OpenXR structure data that is passed when calling into OpenXR APIs.

## Properties

## Methods

------------------------------------------------------------------------

## Property Descriptions

::: {#class_OpenXRStructureBase_property_next}
:::

[OpenXRStructureBase](#class_OpenXRStructureBase) **next** [🔗](#class_OpenXRStructureBase_property_next)

- void (No return value.) **set_next**(value: [OpenXRStructureBase](#class_OpenXRStructureBase))
- [OpenXRStructureBase](#class_OpenXRStructureBase) **get_next**()

Setting another structure object here chains these structures together to extend the API functionality. Consult the OpenXR documentation for which structures can be used with a given API call.

------------------------------------------------------------------------

## Method Descriptions

::: {#class_OpenXRStructureBase_private_method__get_header}
:::

[int](#class_int) **\_get_header**(next: [int](#class_int)) virtual (This method should typically be overridden by the user to have any effect.) [🔗](#class_OpenXRStructureBase_private_method__get_header)

::: {.container .contribute}
There is currently no description for this method. Please help us by [contributing one](https://contributing.godotengine.org/en/latest/documentation/class_reference.html)!
:::

------------------------------------------------------------------------

::: {#class_OpenXRStructureBase_method_get_structure_type}
:::

[int](#class_int) **get_structure_type**() [🔗](#class_OpenXRStructureBase_method_get_structure_type)

Returns the structure type (OpenXR `XrStructureType`) used for this structure.
