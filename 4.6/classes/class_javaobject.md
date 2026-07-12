::::::: document
  ------------- ------
  github_url:   hide
  ------------- ------

:::::: {#javaobject .section}
[]{#class-javaobject}

# JavaObject

**Inherits:** :ref:\`RefCounted\<class_RefCounted\>\` **\<**
:ref:\`Object\<class_Object\>\`

Represents an object from the Java Native Interface.

::: {#description .classref-introduction-group .section}
## Description

Represents an object from the Java Native Interface. It can be returned
from Java methods called on :ref:\`JavaClass\<class_JavaClass\>\` or
other **JavaObject**s. See
:ref:\`JavaClassWrapper\<class_JavaClassWrapper\>\` for an example.

**Note:** This class only works on Android. On any other platform, this
class does nothing.

**Note:** This class is not to be confused with
:ref:\`JavaScriptObject\<class_JavaScriptObject\>\`.
:::

::: {#methods .classref-reftable-group .section}
## Methods

  --------------------------------------- --------------------------------------------------------------------------------------------------------------------------------
  :ref:\`JavaClass\<class_JavaClass\>\`   :ref:\`get_java_class\<class_JavaObject_method_get_java_class\>\`() \|const\|
  :ref:\`bool\<class_bool\>\`             :ref:\`has_java_method\<class_JavaObject_method_has_java_method\>\`(method: :ref:\`StringName\<class_StringName\>\`) \|const\|
  --------------------------------------- --------------------------------------------------------------------------------------------------------------------------------
:::

------------------------------------------------------------------------

::: {#method-descriptions .classref-descriptions-group .section}
## Method Descriptions

:ref:\`JavaClass\<class_JavaClass\>\` **get_java_class**() \|const\|
:ref:\`🔗\<class_JavaObject_method_get_java_class\>\`

Returns the :ref:\`JavaClass\<class_JavaClass\>\` that this object is an
instance of.

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **has_java_method**(method:
:ref:\`StringName\<class_StringName\>\`) \|const\|
:ref:\`🔗\<class_JavaObject_method_has_java_method\>\`

Returns `true`{.docutils .literal} if the given `method`{.docutils
.literal} name exists in the object\'s Java methods.
:::
::::::
:::::::
