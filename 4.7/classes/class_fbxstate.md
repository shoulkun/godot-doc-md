github_url
:   hide

# FBXState {#class_FBXState}

**Experimental:** This class may be changed or removed in future versions.

**Inherits:** [GLTFState](#class_GLTFState) **\<** [Resource](#class_Resource) **\<** [RefCounted](#class_RefCounted) **\<** [Object](#class_Object)

## Description

The FBXState handles the state data imported from FBX files.

## Properties

------------------------------------------------------------------------

## Property Descriptions

::: {#class_FBXState_property_allow_geometry_helper_nodes}
:::

[bool](#class_bool) **allow_geometry_helper_nodes** = `false` [🔗](#class_FBXState_property_allow_geometry_helper_nodes)

- void (No return value.) **set_allow_geometry_helper_nodes**(value: [bool](#class_bool))
- [bool](#class_bool) **get_allow_geometry_helper_nodes**()

If `true`, the import process used auxiliary nodes called geometry helper nodes. These nodes help preserve the pivots and transformations of the original 3D model during import.
