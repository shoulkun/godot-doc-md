::::::: document
  ------------- ------
  github_url:   hide
  ------------- ------

:::::: {#methodtweener .section}
[]{#class-methodtweener}

# MethodTweener

**Inherits:** :ref:\`Tweener\<class_Tweener\>\` **\<**
:ref:\`RefCounted\<class_RefCounted\>\` **\<**
:ref:\`Object\<class_Object\>\`

Interpolates an abstract value and supplies it to a method called over
time.

::: {#description .classref-introduction-group .section}
## Description

**MethodTweener** is similar to a combination of
:ref:\`CallbackTweener\<class_CallbackTweener\>\` and
:ref:\`PropertyTweener\<class_PropertyTweener\>\`. It calls a method
providing an interpolated value as a parameter. See
:ref:\`Tween.tween_method()\<class_Tween_method_tween_method\>\` for
more usage information.

The tweener will finish automatically if the callback\'s target object
is freed.

**Note:**
:ref:\`Tween.tween_method()\<class_Tween_method_tween_method\>\` is the
only correct way to create **MethodTweener**. Any **MethodTweener**
created manually will not function correctly.
:::

::: {#methods .classref-reftable-group .section}
## Methods

  ----------------------------------------------- -------------------------------------------------------------------------------------------------------------------------
  :ref:\`MethodTweener\<class_MethodTweener\>\`   :ref:\`set_delay\<class_MethodTweener_method_set_delay\>\`(delay: :ref:\`float\<class_float\>\`)
  :ref:\`MethodTweener\<class_MethodTweener\>\`   :ref:\`set_ease\<class_MethodTweener_method_set_ease\>\`(ease: :ref:\`EaseType\<enum_Tween_EaseType\>\`)
  :ref:\`MethodTweener\<class_MethodTweener\>\`   :ref:\`set_trans\<class_MethodTweener_method_set_trans\>\`(trans: :ref:\`TransitionType\<enum_Tween_TransitionType\>\`)
  ----------------------------------------------- -------------------------------------------------------------------------------------------------------------------------
:::

------------------------------------------------------------------------

::: {#method-descriptions .classref-descriptions-group .section}
## Method Descriptions

:ref:\`MethodTweener\<class_MethodTweener\>\` **set_delay**(delay:
:ref:\`float\<class_float\>\`)
:ref:\`🔗\<class_MethodTweener_method_set_delay\>\`

Sets the time in seconds after which the **MethodTweener** will start
interpolating. By default there\'s no delay.

------------------------------------------------------------------------

:ref:\`MethodTweener\<class_MethodTweener\>\` **set_ease**(ease:
:ref:\`EaseType\<enum_Tween_EaseType\>\`)
:ref:\`🔗\<class_MethodTweener_method_set_ease\>\`

Sets the type of used easing from
:ref:\`EaseType\<enum_Tween_EaseType\>\`. If not set, the default easing
is used from the :ref:\`Tween\<class_Tween\>\` that contains this
Tweener.

------------------------------------------------------------------------

:ref:\`MethodTweener\<class_MethodTweener\>\` **set_trans**(trans:
:ref:\`TransitionType\<enum_Tween_TransitionType\>\`)
:ref:\`🔗\<class_MethodTweener_method_set_trans\>\`

Sets the type of used transition from
:ref:\`TransitionType\<enum_Tween_TransitionType\>\`. If not set, the
default transition is used from the :ref:\`Tween\<class_Tween\>\` that
contains this Tweener.
:::
::::::
:::::::
