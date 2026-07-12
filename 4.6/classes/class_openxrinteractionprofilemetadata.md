::::::: document
  ------------- ------
  github_url:   hide
  ------------- ------

:::::: {#openxrinteractionprofilemetadata .section}
[]{#class-openxrinteractionprofilemetadata}

# OpenXRInteractionProfileMetadata

**Inherits:** :ref:\`Object\<class_Object\>\`

Meta class registering supported devices in OpenXR.

::: {#description .classref-introduction-group .section}
## Description

This class allows OpenXR core and extensions to register metadata
relating to supported interaction devices such as controllers, trackers,
haptic devices, etc. It is primarily used by the action map editor and
to sanitize any action map by removing extension-dependent entries when
applicable.
:::

::: {#methods .classref-reftable-group .section}
## Methods

  ---------- ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------
  \|void\|   :ref:\`register_interaction_profile\<class_OpenXRInteractionProfileMetadata_method_register_interaction_profile\>\`(display_name: :ref:\`String\<class_String\>\`, openxr_path: :ref:\`String\<class_String\>\`, openxr_extension_names: :ref:\`String\<class_String\>\`)
  \|void\|   :ref:\`register_io_path\<class_OpenXRInteractionProfileMetadata_method_register_io_path\>\`(interaction_profile: :ref:\`String\<class_String\>\`, display_name: :ref:\`String\<class_String\>\`, toplevel_path: :ref:\`String\<class_String\>\`, openxr_path: :ref:\`String\<class_String\>\`, openxr_extension_names: :ref:\`String\<class_String\>\`, action_type: :ref:\`ActionType\<enum_OpenXRAction_ActionType\>\`)
  \|void\|   :ref:\`register_path_rename\<class_OpenXRInteractionProfileMetadata_method_register_path_rename\>\`(old_name: :ref:\`String\<class_String\>\`, new_name: :ref:\`String\<class_String\>\`)
  \|void\|   :ref:\`register_profile_rename\<class_OpenXRInteractionProfileMetadata_method_register_profile_rename\>\`(old_name: :ref:\`String\<class_String\>\`, new_name: :ref:\`String\<class_String\>\`)
  \|void\|   :ref:\`register_top_level_path\<class_OpenXRInteractionProfileMetadata_method_register_top_level_path\>\`(display_name: :ref:\`String\<class_String\>\`, openxr_path: :ref:\`String\<class_String\>\`, openxr_extension_names: :ref:\`String\<class_String\>\`)
  ---------- ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------
:::

------------------------------------------------------------------------

::: {#method-descriptions .classref-descriptions-group .section}
## Method Descriptions

\|void\| **register_interaction_profile**(display_name:
:ref:\`String\<class_String\>\`, openxr_path:
:ref:\`String\<class_String\>\`, openxr_extension_names:
:ref:\`String\<class_String\>\`)
:ref:\`🔗\<class_OpenXRInteractionProfileMetadata_method_register_interaction_profile\>\`

Registers an interaction profile using its OpenXR designation (e.g.
`/interaction_profiles/khr/simple_controller`{.docutils .literal} is the
profile for OpenXR\'s simple controller profile).

`display_name`{.docutils .literal} is the description shown to the user.
`openxr_path`{.docutils .literal} is the interaction profile path being
registered. `openxr_extension_names`{.docutils .literal} optionally
restricts this profile to the given extension being enabled/available.
If the extension is not available, the profile and all related entries
used in an action map are filtered out.

------------------------------------------------------------------------

\|void\| **register_io_path**(interaction_profile:
:ref:\`String\<class_String\>\`, display_name:
:ref:\`String\<class_String\>\`, toplevel_path:
:ref:\`String\<class_String\>\`, openxr_path:
:ref:\`String\<class_String\>\`, openxr_extension_names:
:ref:\`String\<class_String\>\`, action_type:
:ref:\`ActionType\<enum_OpenXRAction_ActionType\>\`)
:ref:\`🔗\<class_OpenXRInteractionProfileMetadata_method_register_io_path\>\`

Registers an input/output path for the given
`interaction_profile`{.docutils .literal}. The profile should previously
have been registered using
:ref:\`register_interaction_profile()\<class_OpenXRInteractionProfileMetadata_method_register_interaction_profile\>\`.
`display_name`{.docutils .literal} is the description shown to the user.
`toplevel_path`{.docutils .literal} specifies the bind path this
input/output can be bound to (e.g. `/user/hand/left`{.docutils .literal}
or `/user/hand/right`{.docutils .literal}). `openxr_path`{.docutils
.literal} is the action input/output being registered (e.g.
`/user/hand/left/input/aim/pose`{.docutils .literal}).
`openxr_extension_names`{.docutils .literal} restricts this input/output
to an enabled/available extension, this doesn\'t need to repeat the
extension on the profile but relates to overlapping extension (e.g.
`XR_EXT_palm_pose`{.docutils .literal} that introduces
`…/input/palm_ext/pose`{.docutils .literal} input paths).
`action_type`{.docutils .literal} defines the type of input or output
provided by OpenXR.

------------------------------------------------------------------------

\|void\| **register_path_rename**(old_name:
:ref:\`String\<class_String\>\`, new_name:
:ref:\`String\<class_String\>\`)
:ref:\`🔗\<class_OpenXRInteractionProfileMetadata_method_register_path_rename\>\`

Allows for renaming old input/output paths to new paths in order to load
and process older action maps.

------------------------------------------------------------------------

\|void\| **register_profile_rename**(old_name:
:ref:\`String\<class_String\>\`, new_name:
:ref:\`String\<class_String\>\`)
:ref:\`🔗\<class_OpenXRInteractionProfileMetadata_method_register_profile_rename\>\`

Allows for renaming old interaction profile paths to new paths in order
to load and process older action maps.

------------------------------------------------------------------------

\|void\| **register_top_level_path**(display_name:
:ref:\`String\<class_String\>\`, openxr_path:
:ref:\`String\<class_String\>\`, openxr_extension_names:
:ref:\`String\<class_String\>\`)
:ref:\`🔗\<class_OpenXRInteractionProfileMetadata_method_register_top_level_path\>\`

Registers a top level path to which profiles can be bound. For instance
`/user/hand/left`{.docutils .literal} refers to the bind point for the
player\'s left hand. Extensions can register additional top level paths,
for instance a haptic vest extension might register
`/user/body/vest`{.docutils .literal}.

`display_name`{.docutils .literal} is the name shown to the user.
`openxr_path`{.docutils .literal} is the top level path being
registered. `openxr_extension_names`{.docutils .literal} is optional and
ensures the top level path is only used if the specified extension is
available/enabled.

When a top level path ends up being bound by OpenXR, an
:ref:\`XRPositionalTracker\<class_XRPositionalTracker\>\` is
instantiated to manage the state of the device.
:::
::::::
:::::::
