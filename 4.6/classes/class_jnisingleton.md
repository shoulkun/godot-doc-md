:::::::: document
  ------------- ------
  github_url:   hide
  ------------- ------

::::::: {#jnisingleton .section}
[]{#class-jnisingleton}

# JNISingleton

**Inherits:** :ref:\`Object\<class_Object\>\`

Singleton that connects the engine with Android plugins to interface
with native Android code.

::: {#description .classref-introduction-group .section}
## Description

The JNISingleton is implemented only in the Android export. It\'s used
to call methods and connect signals from an Android plugin written in
Java or Kotlin. Methods and signals can be called and connected to the
JNISingleton as if it is a Node. See [Java Native Interface -
Wikipedia](https://en.wikipedia.org/wiki/Java_Native_Interface){.reference
.external} for more information.
:::

::: {#tutorials .classref-introduction-group .section}
## Tutorials

- [Creating Android
  plugins](../tutorials/platform/android/android_plugin.html#doc-android-plugin){.reference
  .external}
:::

::: {#methods .classref-reftable-group .section}
## Methods

  ----------------------------- ----------------------------------------------------------------------------------------------------------------------------------
  :ref:\`bool\<class_bool\>\`   :ref:\`has_java_method\<class_JNISingleton_method_has_java_method\>\`(method: :ref:\`StringName\<class_StringName\>\`) \|const\|
  ----------------------------- ----------------------------------------------------------------------------------------------------------------------------------
:::

------------------------------------------------------------------------

::: {#method-descriptions .classref-descriptions-group .section}
## Method Descriptions

:ref:\`bool\<class_bool\>\` **has_java_method**(method:
:ref:\`StringName\<class_StringName\>\`) \|const\|
:ref:\`🔗\<class_JNISingleton_method_has_java_method\>\`

Returns `true`{.docutils .literal} if the given `method`{.docutils
.literal} name exists in the JNISingleton\'s Java methods.
:::
:::::::
::::::::
