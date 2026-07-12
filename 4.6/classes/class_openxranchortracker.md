:::::::::: document
  ------------- ------
  github_url:   hide
  ------------- ------

::::::::: {#openxranchortracker .section}
[]{#class-openxranchortracker}

# OpenXRAnchorTracker

**Experimental:** This class may be changed or removed in future
versions.

**Inherits:**
:ref:\`OpenXRSpatialEntityTracker\<class_OpenXRSpatialEntityTracker\>\`
**\<** :ref:\`XRPositionalTracker\<class_XRPositionalTracker\>\` **\<**
:ref:\`XRTracker\<class_XRTracker\>\` **\<**
:ref:\`RefCounted\<class_RefCounted\>\` **\<**
:ref:\`Object\<class_Object\>\`

Positional tracker for our spatial entity anchor extension.

::: {#description .classref-introduction-group .section}
## Description

Positional tracker for our OpenXR spatial entity anchor extension, it
tracks a user defined location in real space and maps it to our virtual
space.
:::

::: {#properties .classref-reftable-group .section}
## Properties

  --------------------------------- ---------------------------------------------------------- --------------------------
  :ref:\`String\<class_String\>\`   :ref:\`uuid\<class_OpenXRAnchorTracker_property_uuid\>\`   `""`{.docutils .literal}
  --------------------------------- ---------------------------------------------------------- --------------------------
:::

::: {#methods .classref-reftable-group .section}
## Methods

  ----------------------------- ----------------------------------------------------------------------------
  :ref:\`bool\<class_bool\>\`   :ref:\`has_uuid\<class_OpenXRAnchorTracker_method_has_uuid\>\`() \|const\|
  ----------------------------- ----------------------------------------------------------------------------
:::

------------------------------------------------------------------------

::: {#signals .classref-descriptions-group .section}
## Signals

**uuid_changed**()
:ref:\`🔗\<class_OpenXRAnchorTracker_signal_uuid_changed\>\`

Emitted when the UUID for this anchor was changed.
:::

------------------------------------------------------------------------

::: {#property-descriptions .classref-descriptions-group .section}
## Property Descriptions

:ref:\`String\<class_String\>\` **uuid** = `""`{.docutils .literal}
:ref:\`🔗\<class_OpenXRAnchorTracker_property_uuid\>\`

- \|void\| **set_uuid**(value: :ref:\`String\<class_String\>\`)
- :ref:\`String\<class_String\>\` **get_uuid**()

The UUID provided for persistent anchors.
:::

------------------------------------------------------------------------

::: {#method-descriptions .classref-descriptions-group .section}
## Method Descriptions

:ref:\`bool\<class_bool\>\` **has_uuid**() \|const\|
:ref:\`🔗\<class_OpenXRAnchorTracker_method_has_uuid\>\`

Returns `true`{.docutils .literal} if a non-zero UUID is set.
:::
:::::::::
::::::::::
