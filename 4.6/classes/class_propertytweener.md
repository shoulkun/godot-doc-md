::::::: document
  ------------- ------
  github_url:   hide
  ------------- ------

:::::: {#propertytweener .section}
[]{#class-propertytweener}

# PropertyTweener

**Inherits:** :ref:\`Tweener\<class_Tweener\>\` **\<**
:ref:\`RefCounted\<class_RefCounted\>\` **\<**
:ref:\`Object\<class_Object\>\`

Interpolates an :ref:\`Object\<class_Object\>\`\'s property over time.

::: {#description .classref-introduction-group .section}
## Description

**PropertyTweener** is used to interpolate a property in an object. See
:ref:\`Tween.tween_property()\<class_Tween_method_tween_property\>\` for
more usage information.

The tweener will finish automatically if the target object is freed.

**Note:**
:ref:\`Tween.tween_property()\<class_Tween_method_tween_property\>\` is
the only correct way to create **PropertyTweener**. Any
**PropertyTweener** created manually will not function correctly.
:::

::: {#methods .classref-reftable-group .section}
## Methods

  --------------------------------------------------- ----------------------------------------------------------------------------------------------------------------------------------------------------
  :ref:\`PropertyTweener\<class_PropertyTweener\>\`   :ref:\`as_relative\<class_PropertyTweener_method_as_relative\>\`()
  :ref:\`PropertyTweener\<class_PropertyTweener\>\`   :ref:\`from\<class_PropertyTweener_method_from\>\`(value: :ref:\`Variant\<class_Variant\>\`)
  :ref:\`PropertyTweener\<class_PropertyTweener\>\`   :ref:\`from_current\<class_PropertyTweener_method_from_current\>\`()
  :ref:\`PropertyTweener\<class_PropertyTweener\>\`   :ref:\`set_custom_interpolator\<class_PropertyTweener_method_set_custom_interpolator\>\`(interpolator_method: :ref:\`Callable\<class_Callable\>\`)
  :ref:\`PropertyTweener\<class_PropertyTweener\>\`   :ref:\`set_delay\<class_PropertyTweener_method_set_delay\>\`(delay: :ref:\`float\<class_float\>\`)
  :ref:\`PropertyTweener\<class_PropertyTweener\>\`   :ref:\`set_ease\<class_PropertyTweener_method_set_ease\>\`(ease: :ref:\`EaseType\<enum_Tween_EaseType\>\`)
  :ref:\`PropertyTweener\<class_PropertyTweener\>\`   :ref:\`set_trans\<class_PropertyTweener_method_set_trans\>\`(trans: :ref:\`TransitionType\<enum_Tween_TransitionType\>\`)
  --------------------------------------------------- ----------------------------------------------------------------------------------------------------------------------------------------------------
:::

------------------------------------------------------------------------

::: {#method-descriptions .classref-descriptions-group .section}
## Method Descriptions

:ref:\`PropertyTweener\<class_PropertyTweener\>\` **as_relative**()
:ref:\`🔗\<class_PropertyTweener_method_as_relative\>\`

When called, the final value will be used as a relative value instead.

**Example:** Move the node by `100`{.docutils .literal} pixels to the
right.

------------------------------------------------------------------------

:ref:\`PropertyTweener\<class_PropertyTweener\>\` **from**(value:
:ref:\`Variant\<class_Variant\>\`)
:ref:\`🔗\<class_PropertyTweener_method_from\>\`

Sets a custom initial value to the **PropertyTweener**.

**Example:** Move the node from position `(100, 100)`{.docutils
.literal} to `(200, 100)`{.docutils .literal}.

------------------------------------------------------------------------

:ref:\`PropertyTweener\<class_PropertyTweener\>\` **from_current**()
:ref:\`🔗\<class_PropertyTweener_method_from_current\>\`

Makes the **PropertyTweener** use the current property value (i.e. at
the time of creating this **PropertyTweener**) as a starting point. This
is equivalent of using
:ref:\`from()\<class_PropertyTweener_method_from\>\` with the current
value. These two calls will do the same:

------------------------------------------------------------------------

:ref:\`PropertyTweener\<class_PropertyTweener\>\`
**set_custom_interpolator**(interpolator_method:
:ref:\`Callable\<class_Callable\>\`)
:ref:\`🔗\<class_PropertyTweener_method_set_custom_interpolator\>\`

Allows interpolating the value with a custom easing function. The
provided `interpolator_method`{.docutils .literal} will be called with a
value ranging from `0.0`{.docutils .literal} to `1.0`{.docutils
.literal} and is expected to return a value within the same range
(values outside the range can be used for overshoot). The return value
of the method is then used for interpolation between initial and final
value. Note that the parameter passed to the method is still subject to
the tweener\'s own easing.

------------------------------------------------------------------------

:ref:\`PropertyTweener\<class_PropertyTweener\>\` **set_delay**(delay:
:ref:\`float\<class_float\>\`)
:ref:\`🔗\<class_PropertyTweener_method_set_delay\>\`

Sets the time in seconds after which the **PropertyTweener** will start
interpolating. By default there\'s no delay.

------------------------------------------------------------------------

:ref:\`PropertyTweener\<class_PropertyTweener\>\` **set_ease**(ease:
:ref:\`EaseType\<enum_Tween_EaseType\>\`)
:ref:\`🔗\<class_PropertyTweener_method_set_ease\>\`

Sets the type of used easing from
:ref:\`EaseType\<enum_Tween_EaseType\>\`. If not set, the default easing
is used from the :ref:\`Tween\<class_Tween\>\` that contains this
Tweener.

------------------------------------------------------------------------

:ref:\`PropertyTweener\<class_PropertyTweener\>\` **set_trans**(trans:
:ref:\`TransitionType\<enum_Tween_TransitionType\>\`)
:ref:\`🔗\<class_PropertyTweener_method_set_trans\>\`

Sets the type of used transition from
:ref:\`TransitionType\<enum_Tween_TransitionType\>\`. If not set, the
default transition is used from the :ref:\`Tween\<class_Tween\>\` that
contains this Tweener.
:::
::::::
:::::::
