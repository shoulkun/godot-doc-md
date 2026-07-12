:::::::: document
  ------------- ------
  github_url:   hide
  ------------- ------

::::::: {#xrtracker .section}
[]{#class-xrtracker}

# XRTracker

**Inherits:** :ref:\`RefCounted\<class_RefCounted\>\` **\<**
:ref:\`Object\<class_Object\>\`

**Inherited By:** :ref:\`XRFaceTracker\<class_XRFaceTracker\>\`,
:ref:\`XRPositionalTracker\<class_XRPositionalTracker\>\`

A tracked object.

::: {#description .classref-introduction-group .section}
## Description

This object is the base of all XR trackers.
:::

::: {#tutorials .classref-introduction-group .section}
## Tutorials

- :doc:\`XR documentation index \<../tutorials/xr/index\>\`
:::

::: {#properties .classref-reftable-group .section}
## Properties

  --------------------------------------------------- -------------------------------------------------------------- ----------------------------------
  :ref:\`String\<class_String\>\`                     :ref:\`description\<class_XRTracker_property_description\>\`   `""`{.docutils .literal}
  :ref:\`StringName\<class_StringName\>\`             :ref:\`name\<class_XRTracker_property_name\>\`                 `&"Unknown"`{.docutils .literal}
  :ref:\`TrackerType\<enum_XRServer_TrackerType\>\`   :ref:\`type\<class_XRTracker_property_type\>\`                 `128`{.docutils .literal}
  --------------------------------------------------- -------------------------------------------------------------- ----------------------------------
:::

------------------------------------------------------------------------

::: {#property-descriptions .classref-descriptions-group .section}
## Property Descriptions

:ref:\`String\<class_String\>\` **description** = `""`{.docutils
.literal} :ref:\`🔗\<class_XRTracker_property_description\>\`

- \|void\| **set_tracker_desc**(value: :ref:\`String\<class_String\>\`)
- :ref:\`String\<class_String\>\` **get_tracker_desc**()

The description of this tracker.

------------------------------------------------------------------------

:ref:\`StringName\<class_StringName\>\` **name** =
`&"Unknown"`{.docutils .literal}
:ref:\`🔗\<class_XRTracker_property_name\>\`

- \|void\| **set_tracker_name**(value:
  :ref:\`StringName\<class_StringName\>\`)
- :ref:\`StringName\<class_StringName\>\` **get_tracker_name**()

The unique name of this tracker. The trackers that are available differ
between various XR runtimes and can often be configured by the user.
Godot maintains a number of reserved names that it expects the
:ref:\`XRInterface\<class_XRInterface\>\` to implement if applicable:

- `"head"`{.docutils .literal} identifies the
  :ref:\`XRPositionalTracker\<class_XRPositionalTracker\>\` of the
  player\'s head
- `"left_hand"`{.docutils .literal} identifies the
  :ref:\`XRControllerTracker\<class_XRControllerTracker\>\` in the
  player\'s left hand
- `"right_hand"`{.docutils .literal} identifies the
  :ref:\`XRControllerTracker\<class_XRControllerTracker\>\` in the
  player\'s right hand
- `"/user/hand_tracker/left"`{.docutils .literal} identifies the
  :ref:\`XRHandTracker\<class_XRHandTracker\>\` for the player\'s left
  hand
- `"/user/hand_tracker/right"`{.docutils .literal} identifies the
  :ref:\`XRHandTracker\<class_XRHandTracker\>\` for the player\'s right
  hand
- `"/user/body_tracker"`{.docutils .literal} identifies the
  :ref:\`XRBodyTracker\<class_XRBodyTracker\>\` for the player\'s body
- `"/user/face_tracker"`{.docutils .literal} identifies the
  :ref:\`XRFaceTracker\<class_XRFaceTracker\>\` for the player\'s face

------------------------------------------------------------------------

:ref:\`TrackerType\<enum_XRServer_TrackerType\>\` **type** =
`128`{.docutils .literal} :ref:\`🔗\<class_XRTracker_property_type\>\`

- \|void\| **set_tracker_type**(value:
  :ref:\`TrackerType\<enum_XRServer_TrackerType\>\`)
- :ref:\`TrackerType\<enum_XRServer_TrackerType\>\`
  **get_tracker_type**()

The type of tracker.
:::
:::::::
::::::::
