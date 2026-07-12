::::::::: document
  ------------- ------
  github_url:   hide
  ------------- ------

:::::::: {#openxrspatialentityextension .section}
[]{#class-openxrspatialentityextension}

# OpenXRSpatialEntityExtension

**Experimental:** This class may be changed or removed in future
versions.

**Inherits:**
:ref:\`OpenXRExtensionWrapper\<class_OpenXRExtensionWrapper\>\` **\<**
:ref:\`Object\<class_Object\>\`

OpenXR extension that handles spatial entities.

::: {#description .classref-introduction-group .section}
## Description

OpenXR extension that handles spatial entities and, when enabled, allows
querying those spatial entities. This extension will also automatically
manage :ref:\`XRTracker\<class_XRTracker\>\` objects for static
entities.
:::

::: {#methods .classref-reftable-group .section}
## Methods

  --------------------------------------------------------- ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------
  :ref:\`RID\<class_RID\>\`                                 :ref:\`add_spatial_entity\<class_OpenXRSpatialEntityExtension_method_add_spatial_entity\>\`(spatial_context: :ref:\`RID\<class_RID\>\`, entity_id: :ref:\`int\<class_int\>\`, entity: :ref:\`int\<class_int\>\`)
  :ref:\`OpenXRFutureResult\<class_OpenXRFutureResult\>\`   :ref:\`create_spatial_context\<class_OpenXRSpatialEntityExtension_method_create_spatial_context\>\`(capability_configurations: :ref:\`Array\<class_Array\>\`\[:ref:\`OpenXRSpatialCapabilityConfigurationBaseHeader\<class_OpenXRSpatialCapabilityConfigurationBaseHeader\>\`\], next: :ref:\`OpenXRStructureBase\<class_OpenXRStructureBase\>\` = null, user_callback: :ref:\`Callable\<class_Callable\>\` = Callable())
  :ref:\`OpenXRFutureResult\<class_OpenXRFutureResult\>\`   :ref:\`discover_spatial_entities\<class_OpenXRSpatialEntityExtension_method_discover_spatial_entities\>\`(spatial_context: :ref:\`RID\<class_RID\>\`, component_types: :ref:\`PackedInt64Array\<class_PackedInt64Array\>\`, next: :ref:\`OpenXRStructureBase\<class_OpenXRStructureBase\>\` = null, user_callback: :ref:\`Callable\<class_Callable\>\` = Callable())
  :ref:\`RID\<class_RID\>\`                                 :ref:\`find_spatial_entity\<class_OpenXRSpatialEntityExtension_method_find_spatial_entity\>\`(entity_id: :ref:\`int\<class_int\>\`)
  \|void\|                                                  :ref:\`free_spatial_context\<class_OpenXRSpatialEntityExtension_method_free_spatial_context\>\`(spatial_context: :ref:\`RID\<class_RID\>\`)
  \|void\|                                                  :ref:\`free_spatial_entity\<class_OpenXRSpatialEntityExtension_method_free_spatial_entity\>\`(entity: :ref:\`RID\<class_RID\>\`)
  \|void\|                                                  :ref:\`free_spatial_snapshot\<class_OpenXRSpatialEntityExtension_method_free_spatial_snapshot\>\`(spatial_snapshot: :ref:\`RID\<class_RID\>\`)
  :ref:\`PackedFloat32Array\<class_PackedFloat32Array\>\`   :ref:\`get_float_buffer\<class_OpenXRSpatialEntityExtension_method_get_float_buffer\>\`(spatial_snapshot: :ref:\`RID\<class_RID\>\`, buffer_id: :ref:\`int\<class_int\>\`) \|const\|
  :ref:\`int\<class_int\>\`                                 :ref:\`get_spatial_context_handle\<class_OpenXRSpatialEntityExtension_method_get_spatial_context_handle\>\`(spatial_context: :ref:\`RID\<class_RID\>\`) \|const\|
  :ref:\`bool\<class_bool\>\`                               :ref:\`get_spatial_context_ready\<class_OpenXRSpatialEntityExtension_method_get_spatial_context_ready\>\`(spatial_context: :ref:\`RID\<class_RID\>\`) \|const\|
  :ref:\`RID\<class_RID\>\`                                 :ref:\`get_spatial_entity_context\<class_OpenXRSpatialEntityExtension_method_get_spatial_entity_context\>\`(entity: :ref:\`RID\<class_RID\>\`) \|const\|
  :ref:\`int\<class_int\>\`                                 :ref:\`get_spatial_entity_id\<class_OpenXRSpatialEntityExtension_method_get_spatial_entity_id\>\`(entity: :ref:\`RID\<class_RID\>\`) \|const\|
  :ref:\`RID\<class_RID\>\`                                 :ref:\`get_spatial_snapshot_context\<class_OpenXRSpatialEntityExtension_method_get_spatial_snapshot_context\>\`(spatial_snapshot: :ref:\`RID\<class_RID\>\`) \|const\|
  :ref:\`int\<class_int\>\`                                 :ref:\`get_spatial_snapshot_handle\<class_OpenXRSpatialEntityExtension_method_get_spatial_snapshot_handle\>\`(spatial_snapshot: :ref:\`RID\<class_RID\>\`) \|const\|
  :ref:\`String\<class_String\>\`                           :ref:\`get_string\<class_OpenXRSpatialEntityExtension_method_get_string\>\`(spatial_snapshot: :ref:\`RID\<class_RID\>\`, buffer_id: :ref:\`int\<class_int\>\`) \|const\|
  :ref:\`PackedByteArray\<class_PackedByteArray\>\`         :ref:\`get_uint8_buffer\<class_OpenXRSpatialEntityExtension_method_get_uint8_buffer\>\`(spatial_snapshot: :ref:\`RID\<class_RID\>\`, buffer_id: :ref:\`int\<class_int\>\`) \|const\|
  :ref:\`PackedInt32Array\<class_PackedInt32Array\>\`       :ref:\`get_uint16_buffer\<class_OpenXRSpatialEntityExtension_method_get_uint16_buffer\>\`(spatial_snapshot: :ref:\`RID\<class_RID\>\`, buffer_id: :ref:\`int\<class_int\>\`) \|const\|
  :ref:\`PackedInt32Array\<class_PackedInt32Array\>\`       :ref:\`get_uint32_buffer\<class_OpenXRSpatialEntityExtension_method_get_uint32_buffer\>\`(spatial_snapshot: :ref:\`RID\<class_RID\>\`, buffer_id: :ref:\`int\<class_int\>\`) \|const\|
  :ref:\`PackedVector2Array\<class_PackedVector2Array\>\`   :ref:\`get_vector2_buffer\<class_OpenXRSpatialEntityExtension_method_get_vector2_buffer\>\`(spatial_snapshot: :ref:\`RID\<class_RID\>\`, buffer_id: :ref:\`int\<class_int\>\`) \|const\|
  :ref:\`PackedVector3Array\<class_PackedVector3Array\>\`   :ref:\`get_vector3_buffer\<class_OpenXRSpatialEntityExtension_method_get_vector3_buffer\>\`(spatial_snapshot: :ref:\`RID\<class_RID\>\`, buffer_id: :ref:\`int\<class_int\>\`) \|const\|
  :ref:\`RID\<class_RID\>\`                                 :ref:\`make_spatial_entity\<class_OpenXRSpatialEntityExtension_method_make_spatial_entity\>\`(spatial_context: :ref:\`RID\<class_RID\>\`, entity_id: :ref:\`int\<class_int\>\`)
  :ref:\`bool\<class_bool\>\`                               :ref:\`query_snapshot\<class_OpenXRSpatialEntityExtension_method_query_snapshot\>\`(spatial_snapshot: :ref:\`RID\<class_RID\>\`, component_data: :ref:\`Array\<class_Array\>\`\[:ref:\`OpenXRSpatialComponentData\<class_OpenXRSpatialComponentData\>\`\], next: :ref:\`OpenXRStructureBase\<class_OpenXRStructureBase\>\` = null)
  :ref:\`bool\<class_bool\>\`                               :ref:\`supports_capability\<class_OpenXRSpatialEntityExtension_method_supports_capability\>\`(capability: :ref:\`Capability\<enum_OpenXRSpatialEntityExtension_Capability\>\`)
  :ref:\`bool\<class_bool\>\`                               :ref:\`supports_component_type\<class_OpenXRSpatialEntityExtension_method_supports_component_type\>\`(capability: :ref:\`Capability\<enum_OpenXRSpatialEntityExtension_Capability\>\`, component_type: :ref:\`ComponentType\<enum_OpenXRSpatialEntityExtension_ComponentType\>\`)
  :ref:\`RID\<class_RID\>\`                                 :ref:\`update_spatial_entities\<class_OpenXRSpatialEntityExtension_method_update_spatial_entities\>\`(spatial_context: :ref:\`RID\<class_RID\>\`, entities: :ref:\`Array\<class_Array\>\`\[:ref:\`RID\<class_RID\>\`\], component_types: :ref:\`PackedInt64Array\<class_PackedInt64Array\>\`, next: :ref:\`OpenXRStructureBase\<class_OpenXRStructureBase\>\` = null)
  --------------------------------------------------------- ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------
:::

------------------------------------------------------------------------

::: {#signals .classref-descriptions-group .section}
## Signals

**spatial_discovery_recommended**(spatial_context:
:ref:\`RID\<class_RID\>\`)
:ref:\`🔗\<class_OpenXRSpatialEntityExtension_signal_spatial_discovery_recommended\>\`

Emitted when OpenXR recommends running a discovery query because
entities managed by this spatial context have (likely) changed.
:::

------------------------------------------------------------------------

::: {#enumerations .classref-descriptions-group .section}
## Enumerations

enum **Capability**:
:ref:\`🔗\<enum_OpenXRSpatialEntityExtension_Capability\>\`

:ref:\`Capability\<enum_OpenXRSpatialEntityExtension_Capability\>\`
**CAPABILITY_PLANE_TRACKING** = `1000741000`{.docutils .literal}

Plane tracking capability.

:ref:\`Capability\<enum_OpenXRSpatialEntityExtension_Capability\>\`
**CAPABILITY_MARKER_TRACKING_QR_CODE** = `1000743000`{.docutils
.literal}

QR code based marker tracking capability.

:ref:\`Capability\<enum_OpenXRSpatialEntityExtension_Capability\>\`
**CAPABILITY_MARKER_TRACKING_MICRO_QR_CODE** = `1000743001`{.docutils
.literal}

Micro QR code based marker tracking capability.

:ref:\`Capability\<enum_OpenXRSpatialEntityExtension_Capability\>\`
**CAPABILITY_MARKER_TRACKING_ARUCO_MARKER** = `1000743002`{.docutils
.literal}

Aruco marker based marker tracking capability.

:ref:\`Capability\<enum_OpenXRSpatialEntityExtension_Capability\>\`
**CAPABILITY_MARKER_TRACKING_APRIL_TAG** = `1000743003`{.docutils
.literal}

April tag based marker tracking capability.

:ref:\`Capability\<enum_OpenXRSpatialEntityExtension_Capability\>\`
**CAPABILITY_ANCHOR** = `1000762000`{.docutils .literal}

Anchor capability.

------------------------------------------------------------------------

enum **ComponentType**:
:ref:\`🔗\<enum_OpenXRSpatialEntityExtension_ComponentType\>\`

:ref:\`ComponentType\<enum_OpenXRSpatialEntityExtension_ComponentType\>\`
**COMPONENT_TYPE_BOUNDED_2D** = `1`{.docutils .literal}

Component that provides the 2D bounds for a spatial entity. The
corresponding list structure is
`XrSpatialComponentBounded2DListEXT`{.docutils .literal}; the
corresponding data structure is `XrSpatialBounded2DDataEXT`{.docutils
.literal}.

:ref:\`ComponentType\<enum_OpenXRSpatialEntityExtension_ComponentType\>\`
**COMPONENT_TYPE_BOUNDED_3D** = `2`{.docutils .literal}

Component that provides the 3D bounds for a spatial entity. The
corresponding list structure is
`XrSpatialComponentBounded3DListEXT`{.docutils .literal}; the
corresponding data structure is `XrBoxf`{.docutils .literal}.

:ref:\`ComponentType\<enum_OpenXRSpatialEntityExtension_ComponentType\>\`
**COMPONENT_TYPE_PARENT** = `3`{.docutils .literal}

Component that provides the XrSpatialEntityIdEXT of the parent for a
spatial entity. The corresponding list structure is
`XrSpatialComponentParentListEXT`{.docutils .literal}; the corresponding
data structure is `XrSpatialEntityIdEXT`{.docutils .literal}.

:ref:\`ComponentType\<enum_OpenXRSpatialEntityExtension_ComponentType\>\`
**COMPONENT_TYPE_MESH_3D** = `4`{.docutils .literal}

Component that provides a 3D mesh for a spatial entity. The
corresponding list structure is
`XrSpatialComponentMesh3DListEXT`{.docutils .literal}; the corresponding
data structure is `XrSpatialMeshDataEXT`{.docutils .literal}.

:ref:\`ComponentType\<enum_OpenXRSpatialEntityExtension_ComponentType\>\`
**COMPONENT_TYPE_PLANE_ALIGNMENT** = `1000741000`{.docutils .literal}

Component that provides the plane alignment enum for a spatial entity.
The corresponding list structure is
`XrSpatialComponentPlaneAlignmentListEXT`{.docutils .literal}; the
corresponding data structure is `XrSpatialPlaneAlignmentEXT`{.docutils
.literal} (Added by the `XR_EXT_spatial_plane_tracking`{.docutils
.literal} extension).

:ref:\`ComponentType\<enum_OpenXRSpatialEntityExtension_ComponentType\>\`
**COMPONENT_TYPE_MESH_2D** = `1000741001`{.docutils .literal}

Component that provides a 2D mesh for a spatial entity. The
corresponding list structure is
`XrSpatialComponentMesh2DListEXT`{.docutils .literal}; the corresponding
data structure is `XrSpatialMeshDataEXT`{.docutils .literal} (Added by
the `XR_EXT_spatial_plane_tracking`{.docutils .literal} extension).

:ref:\`ComponentType\<enum_OpenXRSpatialEntityExtension_ComponentType\>\`
**COMPONENT_TYPE_POLYGON_2D** = `1000741002`{.docutils .literal}

Component that provides a 2D boundary polygon for a spatial entity. The
corresponding list structure is
`XrSpatialComponentPolygon2DListEXT`{.docutils .literal}; the
corresponding data structure is `XrSpatialPolygon2DDataEXT`{.docutils
.literal} (Added by the `XR_EXT_spatial_plane_tracking`{.docutils
.literal} extension).

:ref:\`ComponentType\<enum_OpenXRSpatialEntityExtension_ComponentType\>\`
**COMPONENT_TYPE_PLANE_SEMANTIC_LABEL** = `1000741003`{.docutils
.literal}

Component that provides a semantic label for a plane. The corresponding
list structure is
`XrSpatialComponentPlaneSemanticLabelListEXT`{.docutils .literal}; the
corresponding data structure is
`XrSpatialPlaneSemanticLabelEXT`{.docutils .literal} (Added by the
`XR_EXT_spatial_plane_tracking`{.docutils .literal} extension).

:ref:\`ComponentType\<enum_OpenXRSpatialEntityExtension_ComponentType\>\`
**COMPONENT_TYPE_MARKER** = `1000743000`{.docutils .literal}

A component describing the marker type, ID and location. The
corresponding list structure is
`XrSpatialComponentMarkerListEXT`{.docutils .literal}; the corresponding
data structure is `XrSpatialMarkerDataEXT`{.docutils .literal} (Added by
the `XR_EXT_spatial_marker_tracking`{.docutils .literal} extension).

:ref:\`ComponentType\<enum_OpenXRSpatialEntityExtension_ComponentType\>\`
**COMPONENT_TYPE_ANCHOR** = `1000762000`{.docutils .literal}

Component that provides the location for an anchor. The corresponding
list structure is `XrSpatialComponentAnchorListEXT`{.docutils .literal};
the corresponding data structure is `XrPosef`{.docutils .literal} (Added
by the `XR_EXT_spatial_anchor`{.docutils .literal} extension).

:ref:\`ComponentType\<enum_OpenXRSpatialEntityExtension_ComponentType\>\`
**COMPONENT_TYPE_PERSISTENCE** = `1000763000`{.docutils .literal}

Component that provides the persisted UUID for a spatial entity. The
corresponding list structure is
`XrSpatialComponentPersistenceListEXT; the corresponding data structure is [code]XrSpatialPersistenceDataEXT`{.docutils
.literal} (Added by the `XR_EXT_spatial_persistence`{.docutils .literal}
extension).
:::

------------------------------------------------------------------------

::: {#method-descriptions .classref-descriptions-group .section}
## Method Descriptions

:ref:\`RID\<class_RID\>\` **add_spatial_entity**(spatial_context:
:ref:\`RID\<class_RID\>\`, entity_id: :ref:\`int\<class_int\>\`, entity:
:ref:\`int\<class_int\>\`)
:ref:\`🔗\<class_OpenXRSpatialEntityExtension_method_add_spatial_entity\>\`

Registers an entity that was created directly on the OpenXR runtime.

------------------------------------------------------------------------

:ref:\`OpenXRFutureResult\<class_OpenXRFutureResult\>\`
**create_spatial_context**(capability_configurations:
:ref:\`Array\<class_Array\>\`\[:ref:\`OpenXRSpatialCapabilityConfigurationBaseHeader\<class_OpenXRSpatialCapabilityConfigurationBaseHeader\>\`\],
next: :ref:\`OpenXRStructureBase\<class_OpenXRStructureBase\>\` = null,
user_callback: :ref:\`Callable\<class_Callable\>\` = Callable())
:ref:\`🔗\<class_OpenXRSpatialEntityExtension_method_create_spatial_context\>\`

Creates a new spatial context that handles entities for the provided
capability configurations. `capability_configurations`{.docutils
.literal} is an array of
:ref:\`OpenXRSpatialCapabilityConfigurationBaseHeader\<class_OpenXRSpatialCapabilityConfigurationBaseHeader\>\`
with the needed capability configuration data.

`next`{.docutils .literal} is an optional parameter that can contain
additional information for creating our spatial context.

**Note:** This is an asynchronous method and returns an
:ref:\`OpenXRFutureResult\<class_OpenXRFutureResult\>\` object with
which to track the status, discarding this object will not cancel the
creation process. On success `user_callback`{.docutils .literal} will be
called if specified. The result data for this function is the
:ref:\`RID\<class_RID\>\` for our spatial context.

------------------------------------------------------------------------

:ref:\`OpenXRFutureResult\<class_OpenXRFutureResult\>\`
**discover_spatial_entities**(spatial_context:
:ref:\`RID\<class_RID\>\`, component_types:
:ref:\`PackedInt64Array\<class_PackedInt64Array\>\`, next:
:ref:\`OpenXRStructureBase\<class_OpenXRStructureBase\>\` = null,
user_callback: :ref:\`Callable\<class_Callable\>\` = Callable())
:ref:\`🔗\<class_OpenXRSpatialEntityExtension_method_discover_spatial_entities\>\`

Starts a new discovery query, this will gather all objects tracked by
the `spatial_context`{.docutils .literal} that have at least one of the
component types specified in `component_types`{.docutils .literal}.

`next`{.docutils .literal} is an optional parameter that can contain
additional information for executing the discovery query.

**Note:** This is an asynchronous method and returns an
:ref:\`OpenXRFutureResult\<class_OpenXRFutureResult\>\` object with
which to track the status, discarding this object will not cancel the
discovery process. On success `user_callback`{.docutils .literal} will
be called if specified. The result data for this function is the
:ref:\`RID\<class_RID\>\` for our snapshot.

------------------------------------------------------------------------

:ref:\`RID\<class_RID\>\` **find_spatial_entity**(entity_id:
:ref:\`int\<class_int\>\`)
:ref:\`🔗\<class_OpenXRSpatialEntityExtension_method_find_spatial_entity\>\`

Returns the :ref:\`RID\<class_RID\>\` for the specified spatial entity
ID.

------------------------------------------------------------------------

\|void\| **free_spatial_context**(spatial_context:
:ref:\`RID\<class_RID\>\`)
:ref:\`🔗\<class_OpenXRSpatialEntityExtension_method_free_spatial_context\>\`

Frees a spatial context previously created when calling
:ref:\`create_spatial_context()\<class_OpenXRSpatialEntityExtension_method_create_spatial_context\>\`.
If the spatial context creation is still ongoing, the asynchronous
process is cancelled.

------------------------------------------------------------------------

\|void\| **free_spatial_entity**(entity: :ref:\`RID\<class_RID\>\`)
:ref:\`🔗\<class_OpenXRSpatialEntityExtension_method_free_spatial_entity\>\`

Frees an entity previously created when calling
:ref:\`add_spatial_entity()\<class_OpenXRSpatialEntityExtension_method_add_spatial_entity\>\`
or
:ref:\`make_spatial_entity()\<class_OpenXRSpatialEntityExtension_method_make_spatial_entity\>\`.

------------------------------------------------------------------------

\|void\| **free_spatial_snapshot**(spatial_snapshot:
:ref:\`RID\<class_RID\>\`)
:ref:\`🔗\<class_OpenXRSpatialEntityExtension_method_free_spatial_snapshot\>\`

Frees a spatial snapshot previously created when calling
:ref:\`discover_spatial_entities()\<class_OpenXRSpatialEntityExtension_method_discover_spatial_entities\>\`.
If the spatial snapshot creation is still ongoing, the asynchronous
process is cancelled.

------------------------------------------------------------------------

:ref:\`PackedFloat32Array\<class_PackedFloat32Array\>\`
**get_float_buffer**(spatial_snapshot: :ref:\`RID\<class_RID\>\`,
buffer_id: :ref:\`int\<class_int\>\`) \|const\|
:ref:\`🔗\<class_OpenXRSpatialEntityExtension_method_get_float_buffer\>\`

Returns a buffer with floats from a buffer that was retrieved when
taking a snapshot.

------------------------------------------------------------------------

:ref:\`int\<class_int\>\`
**get_spatial_context_handle**(spatial_context:
:ref:\`RID\<class_RID\>\`) \|const\|
:ref:\`🔗\<class_OpenXRSpatialEntityExtension_method_get_spatial_context_handle\>\`

Returns the OpenXR spatial context handle for this snapshot.

**Note:** This method is intended to be used from GDExtensions that
implement spatial entity capability handlers.

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\`
**get_spatial_context_ready**(spatial_context:
:ref:\`RID\<class_RID\>\`) \|const\|
:ref:\`🔗\<class_OpenXRSpatialEntityExtension_method_get_spatial_context_ready\>\`

Returns `true`{.docutils .literal} if the spatial context finished its
creation and is ready to be used.

------------------------------------------------------------------------

:ref:\`RID\<class_RID\>\` **get_spatial_entity_context**(entity:
:ref:\`RID\<class_RID\>\`) \|const\|
:ref:\`🔗\<class_OpenXRSpatialEntityExtension_method_get_spatial_entity_context\>\`

Returns the spatial context for this entity.

------------------------------------------------------------------------

:ref:\`int\<class_int\>\` **get_spatial_entity_id**(entity:
:ref:\`RID\<class_RID\>\`) \|const\|
:ref:\`🔗\<class_OpenXRSpatialEntityExtension_method_get_spatial_entity_id\>\`

Returns the internal `XrSpatialEntityIdEXT`{.docutils .literal}
associated with the entity.

------------------------------------------------------------------------

:ref:\`RID\<class_RID\>\`
**get_spatial_snapshot_context**(spatial_snapshot:
:ref:\`RID\<class_RID\>\`) \|const\|
:ref:\`🔗\<class_OpenXRSpatialEntityExtension_method_get_spatial_snapshot_context\>\`

Returns the spatial context related to this spatial snapshot.

------------------------------------------------------------------------

:ref:\`int\<class_int\>\`
**get_spatial_snapshot_handle**(spatial_snapshot:
:ref:\`RID\<class_RID\>\`) \|const\|
:ref:\`🔗\<class_OpenXRSpatialEntityExtension_method_get_spatial_snapshot_handle\>\`

Returns the OpenXR spatial snapshot handle for this snapshot.

**Note:** This method is intended to be used from GDExtensions that
implement spatial entity capability handlers.

------------------------------------------------------------------------

:ref:\`String\<class_String\>\` **get_string**(spatial_snapshot:
:ref:\`RID\<class_RID\>\`, buffer_id: :ref:\`int\<class_int\>\`)
\|const\|
:ref:\`🔗\<class_OpenXRSpatialEntityExtension_method_get_string\>\`

Returns a string from a buffer that was retrieved when taking a
snapshot.

------------------------------------------------------------------------

:ref:\`PackedByteArray\<class_PackedByteArray\>\`
**get_uint8_buffer**(spatial_snapshot: :ref:\`RID\<class_RID\>\`,
buffer_id: :ref:\`int\<class_int\>\`) \|const\|
:ref:\`🔗\<class_OpenXRSpatialEntityExtension_method_get_uint8_buffer\>\`

Returns a buffer with 8 bit ints from a buffer that was retrieved when
taking a snapshot.

------------------------------------------------------------------------

:ref:\`PackedInt32Array\<class_PackedInt32Array\>\`
**get_uint16_buffer**(spatial_snapshot: :ref:\`RID\<class_RID\>\`,
buffer_id: :ref:\`int\<class_int\>\`) \|const\|
:ref:\`🔗\<class_OpenXRSpatialEntityExtension_method_get_uint16_buffer\>\`

Returns a buffer with 16 bit ints from a buffer that was retrieved when
taking a snapshot.

------------------------------------------------------------------------

:ref:\`PackedInt32Array\<class_PackedInt32Array\>\`
**get_uint32_buffer**(spatial_snapshot: :ref:\`RID\<class_RID\>\`,
buffer_id: :ref:\`int\<class_int\>\`) \|const\|
:ref:\`🔗\<class_OpenXRSpatialEntityExtension_method_get_uint32_buffer\>\`

Returns a buffer with 32 bit ints from a buffer that was retrieved when
taking a snapshot.

------------------------------------------------------------------------

:ref:\`PackedVector2Array\<class_PackedVector2Array\>\`
**get_vector2_buffer**(spatial_snapshot: :ref:\`RID\<class_RID\>\`,
buffer_id: :ref:\`int\<class_int\>\`) \|const\|
:ref:\`🔗\<class_OpenXRSpatialEntityExtension_method_get_vector2_buffer\>\`

Returns a buffer with :ref:\`Vector2\<class_Vector2\>\` entries from a
buffer that was retrieved when taking a snapshot.

------------------------------------------------------------------------

:ref:\`PackedVector3Array\<class_PackedVector3Array\>\`
**get_vector3_buffer**(spatial_snapshot: :ref:\`RID\<class_RID\>\`,
buffer_id: :ref:\`int\<class_int\>\`) \|const\|
:ref:\`🔗\<class_OpenXRSpatialEntityExtension_method_get_vector3_buffer\>\`

Returns a buffer with :ref:\`Vector3\<class_Vector3\>\` entries from a
buffer that was retrieved when taking a snapshot.

------------------------------------------------------------------------

:ref:\`RID\<class_RID\>\` **make_spatial_entity**(spatial_context:
:ref:\`RID\<class_RID\>\`, entity_id: :ref:\`int\<class_int\>\`)
:ref:\`🔗\<class_OpenXRSpatialEntityExtension_method_make_spatial_entity\>\`

Creates a new entity for this `entity_id`{.docutils .literal}. The
`spatial_context`{.docutils .literal} should match the context that
discovered the entity.

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **query_snapshot**(spatial_snapshot:
:ref:\`RID\<class_RID\>\`, component_data:
:ref:\`Array\<class_Array\>\`\[:ref:\`OpenXRSpatialComponentData\<class_OpenXRSpatialComponentData\>\`\],
next: :ref:\`OpenXRStructureBase\<class_OpenXRStructureBase\>\` = null)
:ref:\`🔗\<class_OpenXRSpatialEntityExtension_method_query_snapshot\>\`

Queries the snapshot data. This will find all entities in the snapshot
that contain all requested components in `component_data`{.docutils
.literal}. The objects held within `component_data`{.docutils .literal}
will then be populated with the queried data. `component_data`{.docutils
.literal} must always have an object of
:ref:\`OpenXRSpatialQueryResultData\<class_OpenXRSpatialQueryResultData\>\`
as the first entry.

`next`{.docutils .literal} is an optional parameter that can contain
additional information passed when setting our query conditions.

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **supports_capability**(capability:
:ref:\`Capability\<enum_OpenXRSpatialEntityExtension_Capability\>\`)
:ref:\`🔗\<class_OpenXRSpatialEntityExtension_method_supports_capability\>\`

Returns `true`{.docutils .literal} if this spatial entity
`capability`{.docutils .literal} is supported by the hardware used.

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **supports_component_type**(capability:
:ref:\`Capability\<enum_OpenXRSpatialEntityExtension_Capability\>\`,
component_type:
:ref:\`ComponentType\<enum_OpenXRSpatialEntityExtension_ComponentType\>\`)
:ref:\`🔗\<class_OpenXRSpatialEntityExtension_method_supports_component_type\>\`

Returns `true`{.docutils .literal} if this `capability`{.docutils
.literal} supports the `component_type`{.docutils .literal}.

------------------------------------------------------------------------

:ref:\`RID\<class_RID\>\` **update_spatial_entities**(spatial_context:
:ref:\`RID\<class_RID\>\`, entities:
:ref:\`Array\<class_Array\>\`\[:ref:\`RID\<class_RID\>\`\],
component_types: :ref:\`PackedInt64Array\<class_PackedInt64Array\>\`,
next: :ref:\`OpenXRStructureBase\<class_OpenXRStructureBase\>\` = null)
:ref:\`🔗\<class_OpenXRSpatialEntityExtension_method_update_spatial_entities\>\`

Performs a snapshot for a limited number of entities. This is NOT an
asynchronous method and will return the snapshot immediately.
:::
::::::::
:::::::::
