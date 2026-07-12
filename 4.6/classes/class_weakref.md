::::::: document
  ------------- ------
  github_url:   hide
  ------------- ------

:::::: {#weakref .section}
[]{#class-weakref}

# WeakRef

**Inherits:** :ref:\`RefCounted\<class_RefCounted\>\` **\<**
:ref:\`Object\<class_Object\>\`

Holds an :ref:\`Object\<class_Object\>\`. If the object is
:ref:\`RefCounted\<class_RefCounted\>\`, it doesn\'t update the
reference count.

::: {#description .classref-introduction-group .section}
## Description

A weakref can hold a :ref:\`RefCounted\<class_RefCounted\>\` without
contributing to the reference counter. A weakref can be created from an
:ref:\`Object\<class_Object\>\` using
:ref:\`@GlobalScope.weakref()\<class_@GlobalScope_method_weakref\>\`.
If this object is not a reference, weakref still works, however, it does
not have any effect on the object. Weakrefs are useful in cases where
multiple classes have variables that refer to each other. Without
weakrefs, using these classes could lead to memory leaks, since both
references keep each other from being released. Making part of the
variables a weakref can prevent this cyclic dependency, and allows the
references to be released.
:::

::: {#methods .classref-reftable-group .section}
## Methods

  ----------------------------------- --------------------------------------------------------------
  :ref:\`Variant\<class_Variant\>\`   :ref:\`get_ref\<class_WeakRef_method_get_ref\>\`() \|const\|
  ----------------------------------- --------------------------------------------------------------
:::

------------------------------------------------------------------------

::: {#method-descriptions .classref-descriptions-group .section}
## Method Descriptions

:ref:\`Variant\<class_Variant\>\` **get_ref**() \|const\|
:ref:\`🔗\<class_WeakRef_method_get_ref\>\`

Returns the :ref:\`Object\<class_Object\>\` this weakref is referring
to. Returns `null`{.docutils .literal} if that object no longer exists.
:::
::::::
:::::::
