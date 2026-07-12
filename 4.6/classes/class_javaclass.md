::::::: document
  ------------- ------
  github_url:   hide
  ------------- ------

:::::: {#javaclass .section}
[]{#class-javaclass}

# JavaClass

**Inherits:** :ref:\`RefCounted\<class_RefCounted\>\` **\<**
:ref:\`Object\<class_Object\>\`

Represents a class from the Java Native Interface.

::: {#description .classref-introduction-group .section}
## Description

Represents a class from the Java Native Interface. It is returned from
:ref:\`JavaClassWrapper.wrap()\<class_JavaClassWrapper_method_wrap\>\`.

**Note:** This class only works on Android. On any other platform, this
class does nothing.

**Note:** This class is not to be confused with
:ref:\`JavaScriptObject\<class_JavaScriptObject\>\`.
:::

::: {#methods .classref-reftable-group .section}
## Methods

  -------------------------------------------------------------------------- -------------------------------------------------------------------------------------------------------------------------------
  :ref:\`String\<class_String\>\`                                            :ref:\`get_java_class_name\<class_JavaClass_method_get_java_class_name\>\`() \|const\|
  :ref:\`Array\<class_Array\>\`\[:ref:\`Dictionary\<class_Dictionary\>\`\]   :ref:\`get_java_method_list\<class_JavaClass_method_get_java_method_list\>\`() \|const\|
  :ref:\`JavaClass\<class_JavaClass\>\`                                      :ref:\`get_java_parent_class\<class_JavaClass_method_get_java_parent_class\>\`() \|const\|
  :ref:\`bool\<class_bool\>\`                                                :ref:\`has_java_method\<class_JavaClass_method_has_java_method\>\`(method: :ref:\`StringName\<class_StringName\>\`) \|const\|
  -------------------------------------------------------------------------- -------------------------------------------------------------------------------------------------------------------------------
:::

------------------------------------------------------------------------

::: {#method-descriptions .classref-descriptions-group .section}
## Method Descriptions

:ref:\`String\<class_String\>\` **get_java_class_name**() \|const\|
:ref:\`🔗\<class_JavaClass_method_get_java_class_name\>\`

Returns the Java class name.

------------------------------------------------------------------------

:ref:\`Array\<class_Array\>\`\[:ref:\`Dictionary\<class_Dictionary\>\`\]
**get_java_method_list**() \|const\|
:ref:\`🔗\<class_JavaClass_method_get_java_method_list\>\`

Returns the object\'s Java methods and their signatures as an
:ref:\`Array\<class_Array\>\` of dictionaries, in the same format as
:ref:\`Object.get_method_list()\<class_Object_method_get_method_list\>\`.

------------------------------------------------------------------------

:ref:\`JavaClass\<class_JavaClass\>\` **get_java_parent_class**()
\|const\| :ref:\`🔗\<class_JavaClass_method_get_java_parent_class\>\`

Returns a **JavaClass** representing the Java parent class of this
class.

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **has_java_method**(method:
:ref:\`StringName\<class_StringName\>\`) \|const\|
:ref:\`🔗\<class_JavaClass_method_has_java_method\>\`

Returns `true`{.docutils .literal} if the given `method`{.docutils
.literal} name exists in the object\'s Java methods.
:::
::::::
:::::::
