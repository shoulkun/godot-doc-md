::::::::: document
  ------------- ------
  github_url:   hide
  ------------- ------

:::::::: {#openxrfutureresult .section}
[]{#class-openxrfutureresult}

# OpenXRFutureResult

**Inherits:** :ref:\`RefCounted\<class_RefCounted\>\` **\<**
:ref:\`Object\<class_Object\>\`

Result object tracking the asynchronous result of an OpenXR Future
object.

::: {#description .classref-introduction-group .section}
## Description

Result object tracking the asynchronous result of an OpenXR Future
object, you can use this object to track the result status.
:::

::: {#methods .classref-reftable-group .section}
## Methods

  --------------------------------------------------------------- --------------------------------------------------------------------------------------------------------------------------------
  \|void\|                                                        :ref:\`cancel_future\<class_OpenXRFutureResult_method_cancel_future\>\`()
  :ref:\`int\<class_int\>\`                                       :ref:\`get_future\<class_OpenXRFutureResult_method_get_future\>\`() \|const\|
  :ref:\`Variant\<class_Variant\>\`                               :ref:\`get_result_value\<class_OpenXRFutureResult_method_get_result_value\>\`() \|const\|
  :ref:\`ResultStatus\<enum_OpenXRFutureResult_ResultStatus\>\`   :ref:\`get_status\<class_OpenXRFutureResult_method_get_status\>\`() \|const\|
  \|void\|                                                        :ref:\`set_result_value\<class_OpenXRFutureResult_method_set_result_value\>\`(result_value: :ref:\`Variant\<class_Variant\>\`)
  --------------------------------------------------------------- --------------------------------------------------------------------------------------------------------------------------------
:::

------------------------------------------------------------------------

::: {#signals .classref-descriptions-group .section}
## Signals

**completed**(result:
:ref:\`OpenXRFutureResult\<class_OpenXRFutureResult\>\`)
:ref:\`🔗\<class_OpenXRFutureResult_signal_completed\>\`

Emitted when the asynchronous function is finished or has been
cancelled.
:::

------------------------------------------------------------------------

::: {#enumerations .classref-descriptions-group .section}
## Enumerations

enum **ResultStatus**:
:ref:\`🔗\<enum_OpenXRFutureResult_ResultStatus\>\`

:ref:\`ResultStatus\<enum_OpenXRFutureResult_ResultStatus\>\`
**RESULT_RUNNING** = `0`{.docutils .literal}

The asynchronous function is running.

:ref:\`ResultStatus\<enum_OpenXRFutureResult_ResultStatus\>\`
**RESULT_FINISHED** = `1`{.docutils .literal}

The asynchronous function has finished.

:ref:\`ResultStatus\<enum_OpenXRFutureResult_ResultStatus\>\`
**RESULT_CANCELLED** = `2`{.docutils .literal}

The asynchronous function has been cancelled.
:::

------------------------------------------------------------------------

::: {#method-descriptions .classref-descriptions-group .section}
## Method Descriptions

\|void\| **cancel_future**()
:ref:\`🔗\<class_OpenXRFutureResult_method_cancel_future\>\`

Cancel this future, this will interrupt and stop the asynchronous
function.

------------------------------------------------------------------------

:ref:\`int\<class_int\>\` **get_future**() \|const\|
:ref:\`🔗\<class_OpenXRFutureResult_method_get_future\>\`

Return the `XrFutureEXT`{.docutils .literal} value this result relates
to.

------------------------------------------------------------------------

:ref:\`Variant\<class_Variant\>\` **get_result_value**() \|const\|
:ref:\`🔗\<class_OpenXRFutureResult_method_get_result_value\>\`

Returns the result value of our asynchronous function (if set by the
extension). The type of this result value depends on the function being
called. Consult the documentation of the relevant function.

------------------------------------------------------------------------

:ref:\`ResultStatus\<enum_OpenXRFutureResult_ResultStatus\>\`
**get_status**() \|const\|
:ref:\`🔗\<class_OpenXRFutureResult_method_get_status\>\`

Returns the status of this result.

------------------------------------------------------------------------

\|void\| **set_result_value**(result_value:
:ref:\`Variant\<class_Variant\>\`)
:ref:\`🔗\<class_OpenXRFutureResult_method_set_result_value\>\`

Stores the result value we expose to the user.

**Note:** This method should only be called by an OpenXR extension that
implements an asynchronous function.
:::
::::::::
:::::::::
