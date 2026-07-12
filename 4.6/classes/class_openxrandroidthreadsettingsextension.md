:::::::: document
  ------------- ------
  github_url:   hide
  ------------- ------

::::::: {#openxrandroidthreadsettingsextension .section}
[]{#class-openxrandroidthreadsettingsextension}

# OpenXRAndroidThreadSettingsExtension

**Inherits:**
:ref:\`OpenXRExtensionWrapper\<class_OpenXRExtensionWrapper\>\` **\<**
:ref:\`Object\<class_Object\>\`

Wraps the
[XR_KHR_android_thread_settings](https://registry.khronos.org/OpenXR/specs/1.1/html/xrspec.html#XR_KHR_android_thread_settings){.reference
.external} extension.

::: {#description .classref-introduction-group .section}
## Description

For XR to be comfortable, it is important for applications to deliver
frames quickly and consistently. In order to make sure the important
application threads get their full share of time, these threads must be
identified to the system, which will adjust their scheduling priority
accordingly.
:::

::: {#methods .classref-reftable-group .section}
## Methods

  ----------------------------- -----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------
  :ref:\`bool\<class_bool\>\`   :ref:\`set_application_thread_type\<class_OpenXRAndroidThreadSettingsExtension_method_set_application_thread_type\>\`(thread_type: :ref:\`ThreadType\<enum_OpenXRAndroidThreadSettingsExtension_ThreadType\>\`, thread_id: :ref:\`int\<class_int\>\` = 0)
  ----------------------------- -----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------
:::

------------------------------------------------------------------------

::: {#enumerations .classref-descriptions-group .section}
## Enumerations

enum **ThreadType**:
:ref:\`🔗\<enum_OpenXRAndroidThreadSettingsExtension_ThreadType\>\`

:ref:\`ThreadType\<enum_OpenXRAndroidThreadSettingsExtension_ThreadType\>\`
**THREAD_TYPE_APPLICATION_MAIN** = `0`{.docutils .literal}

Hints to the XR runtime that the thread is doing time critical CPU
tasks.

:ref:\`ThreadType\<enum_OpenXRAndroidThreadSettingsExtension_ThreadType\>\`
**THREAD_TYPE_APPLICATION_WORKER** = `1`{.docutils .literal}

Hints to the XR runtime that the thread is doing background CPU tasks.

:ref:\`ThreadType\<enum_OpenXRAndroidThreadSettingsExtension_ThreadType\>\`
**THREAD_TYPE_RENDERER_MAIN** = `2`{.docutils .literal}

Hints to the XR runtime that the thread is doing time critical graphics
device tasks.

:ref:\`ThreadType\<enum_OpenXRAndroidThreadSettingsExtension_ThreadType\>\`
**THREAD_TYPE_RENDERER_WORKER** = `3`{.docutils .literal}

Hints to the XR runtime that the thread is doing background graphics
device tasks.
:::

------------------------------------------------------------------------

::: {#method-descriptions .classref-descriptions-group .section}
## Method Descriptions

:ref:\`bool\<class_bool\>\` **set_application_thread_type**(thread_type:
:ref:\`ThreadType\<enum_OpenXRAndroidThreadSettingsExtension_ThreadType\>\`,
thread_id: :ref:\`int\<class_int\>\` = 0)
:ref:\`🔗\<class_OpenXRAndroidThreadSettingsExtension_method_set_application_thread_type\>\`

Sets the thread type of the given thread, so that the XR runtime can
adjust its scheduling priority accordingly.

`thread_id`{.docutils .literal} refers to the OS thread id (ie from
`gettid()`{.docutils .literal}). When `thread_id`{.docutils .literal} is
`0`{.docutils .literal}, it will set the thread type of the current
thread.

**NOTE:** The id returned by
:ref:\`Thread.get_id()\<class_Thread_method_get_id\>\` is incompatible
with `thread_id`{.docutils .literal}.
:::
:::::::
::::::::
