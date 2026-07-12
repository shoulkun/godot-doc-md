::::::::: document
  ------------- ------
  github_url:   hide
  ------------- ------

:::::::: {#openxrrendermodelmanager .section}
[]{#class-openxrrendermodelmanager}

# OpenXRRenderModelManager

**Inherits:** :ref:\`Node3D\<class_Node3D\>\` **\<**
:ref:\`Node\<class_Node\>\` **\<** :ref:\`Object\<class_Object\>\`

Helper node that will automatically manage displaying render models.

::: {#description .classref-introduction-group .section}
## Description

This helper node will automatically manage displaying render models. It
will create new :ref:\`OpenXRRenderModel\<class_OpenXRRenderModel\>\`
nodes as controllers and other hand held devices are detected, and
remove those nodes when they are deactivated.

**Note:** If you want more control over this logic you can alternatively
call
:ref:\`OpenXRRenderModelExtension.render_model_get_all()\<class_OpenXRRenderModelExtension_method_render_model_get_all\>\`
to obtain a list of active render model ids and create
:ref:\`OpenXRRenderModel\<class_OpenXRRenderModel\>\` instances for each
render model id provided.
:::

::: {#properties .classref-reftable-group .section}
## Properties

  --------------------------------------------------------------------------------- ------------------------------------------------------------------------------------------- --------------------------
  :ref:\`String\<class_String\>\`                                                   :ref:\`make_local_to_pose\<class_OpenXRRenderModelManager_property_make_local_to_pose\>\`   `""`{.docutils .literal}
  :ref:\`RenderModelTracker\<enum_OpenXRRenderModelManager_RenderModelTracker\>\`   :ref:\`tracker\<class_OpenXRRenderModelManager_property_tracker\>\`                         `0`{.docutils .literal}
  --------------------------------------------------------------------------------- ------------------------------------------------------------------------------------------- --------------------------
:::

------------------------------------------------------------------------

::: {#signals .classref-descriptions-group .section}
## Signals

**render_model_added**(render_model:
:ref:\`OpenXRRenderModel\<class_OpenXRRenderModel\>\`)
:ref:\`🔗\<class_OpenXRRenderModelManager_signal_render_model_added\>\`

Emitted when a render model node is added as a child to this node.

------------------------------------------------------------------------

**render_model_removed**(render_model:
:ref:\`OpenXRRenderModel\<class_OpenXRRenderModel\>\`)
:ref:\`🔗\<class_OpenXRRenderModelManager_signal_render_model_removed\>\`

Emitted when a render model child node is about to be removed from this
node.
:::

------------------------------------------------------------------------

::: {#enumerations .classref-descriptions-group .section}
## Enumerations

enum **RenderModelTracker**:
:ref:\`🔗\<enum_OpenXRRenderModelManager_RenderModelTracker\>\`

:ref:\`RenderModelTracker\<enum_OpenXRRenderModelManager_RenderModelTracker\>\`
**RENDER_MODEL_TRACKER_ANY** = `0`{.docutils .literal}

All active render models are shown regardless of what tracker they
relate to.

:ref:\`RenderModelTracker\<enum_OpenXRRenderModelManager_RenderModelTracker\>\`
**RENDER_MODEL_TRACKER_NONE_SET** = `1`{.docutils .literal}

Only active render models are shown that are not related to any tracker
we manage.

:ref:\`RenderModelTracker\<enum_OpenXRRenderModelManager_RenderModelTracker\>\`
**RENDER_MODEL_TRACKER_LEFT_HAND** = `2`{.docutils .literal}

Only active render models are shown that are related to the left hand
tracker.

:ref:\`RenderModelTracker\<enum_OpenXRRenderModelManager_RenderModelTracker\>\`
**RENDER_MODEL_TRACKER_RIGHT_HAND** = `3`{.docutils .literal}

Only active render models are shown that are related to the right hand
tracker.
:::

------------------------------------------------------------------------

::: {#property-descriptions .classref-descriptions-group .section}
## Property Descriptions

:ref:\`String\<class_String\>\` **make_local_to_pose** = `""`{.docutils
.literal}
:ref:\`🔗\<class_OpenXRRenderModelManager_property_make_local_to_pose\>\`

- \|void\| **set_make_local_to_pose**(value:
  :ref:\`String\<class_String\>\`)
- :ref:\`String\<class_String\>\` **get_make_local_to_pose**()

Position render models local to this pose (this will adjust the position
of the render models container node).

------------------------------------------------------------------------

:ref:\`RenderModelTracker\<enum_OpenXRRenderModelManager_RenderModelTracker\>\`
**tracker** = `0`{.docutils .literal}
:ref:\`🔗\<class_OpenXRRenderModelManager_property_tracker\>\`

- \|void\| **set_tracker**(value:
  :ref:\`RenderModelTracker\<enum_OpenXRRenderModelManager_RenderModelTracker\>\`)
- :ref:\`RenderModelTracker\<enum_OpenXRRenderModelManager_RenderModelTracker\>\`
  **get_tracker**()

Limits render models to the specified tracker. Include: 0 = All render
models, 1 = Render models not related to a tracker, 2 = Render models
related to the left hand tracker, 3 = Render models related to the right
hand tracker.
:::
::::::::
:::::::::
