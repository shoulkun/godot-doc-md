::::::: document
  ------------- ------
  github_url:   hide
  ------------- ------

:::::: {#callbacktweener .section}
[]{#class-callbacktweener}

# CallbackTweener

**Inherits:** :ref:\`Tweener\<class_Tweener\>\` **\<**
:ref:\`RefCounted\<class_RefCounted\>\` **\<**
:ref:\`Object\<class_Object\>\`

Calls the specified method after optional delay.

::: {#description .classref-introduction-group .section}
## Description

**CallbackTweener** is used to call a method in a tweening sequence. See
:ref:\`Tween.tween_callback()\<class_Tween_method_tween_callback\>\` for
more usage information.

The tweener will finish automatically if the callback\'s target object
is freed.

**Note:**
:ref:\`Tween.tween_callback()\<class_Tween_method_tween_callback\>\` is
the only correct way to create **CallbackTweener**. Any
**CallbackTweener** created manually will not function correctly.
:::

::: {#methods .classref-reftable-group .section}
## Methods

  --------------------------------------------------- ----------------------------------------------------------------------------------------------------
  :ref:\`CallbackTweener\<class_CallbackTweener\>\`   :ref:\`set_delay\<class_CallbackTweener_method_set_delay\>\`(delay: :ref:\`float\<class_float\>\`)
  --------------------------------------------------- ----------------------------------------------------------------------------------------------------
:::

------------------------------------------------------------------------

::: {#method-descriptions .classref-descriptions-group .section}
## Method Descriptions

:ref:\`CallbackTweener\<class_CallbackTweener\>\` **set_delay**(delay:
:ref:\`float\<class_float\>\`)
:ref:\`🔗\<class_CallbackTweener_method_set_delay\>\`

Makes the callback call delayed by given time in seconds.

**Example:** Call
:ref:\`Node.queue_free()\<class_Node_method_queue_free\>\` after 2
seconds:

``` literal-block

var tween = get_tree().create_tween()
tween.tween_callback(queue_free).set_delay(2)
```
:::
::::::
:::::::
