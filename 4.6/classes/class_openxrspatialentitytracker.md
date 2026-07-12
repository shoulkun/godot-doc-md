:::::::::: document
  ------------- ------
  github_url:   hide
  ------------- ------

::::::::: {#openxrspatialentitytracker .section}
[]{#class-openxrspatialentitytracker}

# OpenXRSpatialEntityTracker

**Experimental:** This class may be changed or removed in future
versions.

**Inherits:** :ref:\`XRPositionalTracker\<class_XRPositionalTracker\>\`
**\<** :ref:\`XRTracker\<class_XRTracker\>\` **\<**
:ref:\`RefCounted\<class_RefCounted\>\` **\<**
:ref:\`Object\<class_Object\>\`

**Inherited By:**
:ref:\`OpenXRAnchorTracker\<class_OpenXRAnchorTracker\>\`,
:ref:\`OpenXRMarkerTracker\<class_OpenXRMarkerTracker\>\`,
:ref:\`OpenXRPlaneTracker\<class_OpenXRPlaneTracker\>\`

Base class for Positional trackers managed by OpenXR\'s spatial entity
extensions.

::: {#description .classref-introduction-group .section}
## Description

These are trackers created and managed by OpenXR\'s spatial entity
extensions that give access to specific data related to OpenXR\'s
spatial entities. They will always be of type `TRACKER_ANCHOR`{.docutils
.literal}.
:::

::: {#properties .classref-reftable-group .section}
## Properties

  ------------------------------------------------------------------------------------- ----------------------------------------------------------------------------------------------------- -----------------------------------------------------------------------------------------
  :ref:\`RID\<class_RID\>\`                                                             :ref:\`entity\<class_OpenXRSpatialEntityTracker_property_entity\>\`                                   `RID()`{.docutils .literal}
  :ref:\`EntityTrackingState\<enum_OpenXRSpatialEntityTracker_EntityTrackingState\>\`   :ref:\`spatial_tracking_state\<class_OpenXRSpatialEntityTracker_property_spatial_tracking_state\>\`   `2`{.docutils .literal}
  :ref:\`TrackerType\<enum_XRServer_TrackerType\>\`                                     type                                                                                                  `8`{.docutils .literal} (overrides :ref:\`XRTracker\<class_XRTracker_property_type\>\`)
  ------------------------------------------------------------------------------------- ----------------------------------------------------------------------------------------------------- -----------------------------------------------------------------------------------------
:::

------------------------------------------------------------------------

:::: {#signals .classref-descriptions-group .section}
## Signals

**spatial_tracking_state_changed**(spatial_tracking_state:
:ref:\`int\<class_int\>\`)
:ref:\`🔗\<class_OpenXRSpatialEntityTracker_signal_spatial_tracking_state_changed\>\`

::: {.contribute .docutils .container}
There is currently no description for this signal. Please help us by
[contributing
one](https://contributing.godotengine.org/en/latest/documentation/class_reference.html){.reference
.external}!
:::
::::

------------------------------------------------------------------------

::: {#enumerations .classref-descriptions-group .section}
## Enumerations

enum **EntityTrackingState**:
:ref:\`🔗\<enum_OpenXRSpatialEntityTracker_EntityTrackingState\>\`

:ref:\`EntityTrackingState\<enum_OpenXRSpatialEntityTracker_EntityTrackingState\>\`
**ENTITY_TRACKING_STATE_STOPPED** = `1`{.docutils .literal}

This anchor has stopped tracking.

:ref:\`EntityTrackingState\<enum_OpenXRSpatialEntityTracker_EntityTrackingState\>\`
**ENTITY_TRACKING_STATE_PAUSED** = `2`{.docutils .literal}

Tracking is currently paused.

:ref:\`EntityTrackingState\<enum_OpenXRSpatialEntityTracker_EntityTrackingState\>\`
**ENTITY_TRACKING_STATE_TRACKING** = `3`{.docutils .literal}

This anchor is currently being tracked.
:::

------------------------------------------------------------------------

::: {#property-descriptions .classref-descriptions-group .section}
## Property Descriptions

:ref:\`RID\<class_RID\>\` **entity** = `RID()`{.docutils .literal}
:ref:\`🔗\<class_OpenXRSpatialEntityTracker_property_entity\>\`

- \|void\| **set_entity**(value: :ref:\`RID\<class_RID\>\`)
- :ref:\`RID\<class_RID\>\` **get_entity**()

The spatial entity associated with this tracker.

------------------------------------------------------------------------

:ref:\`EntityTrackingState\<enum_OpenXRSpatialEntityTracker_EntityTrackingState\>\`
**spatial_tracking_state** = `2`{.docutils .literal}
:ref:\`🔗\<class_OpenXRSpatialEntityTracker_property_spatial_tracking_state\>\`

- \|void\| **set_spatial_tracking_state**(value:
  :ref:\`EntityTrackingState\<enum_OpenXRSpatialEntityTracker_EntityTrackingState\>\`)
- :ref:\`EntityTrackingState\<enum_OpenXRSpatialEntityTracker_EntityTrackingState\>\`
  **get_spatial_tracking_state**()

The spatial tracking state for this tracker.
:::
:::::::::
::::::::::
