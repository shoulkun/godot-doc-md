:::::::: document
  ------------- ------
  github_url:   hide
  ------------- ------

::::::: {#javaclasswrapper .section}
[]{#class-javaclasswrapper}

# JavaClassWrapper

**Inherits:** :ref:\`Object\<class_Object\>\`

Provides access to the Java Native Interface.

::: {#description .classref-introduction-group .section}
## Description

The JavaClassWrapper singleton provides a way for the Godot application
to send and receive data through the [Java Native
Interface](https://developer.android.com/training/articles/perf-jni){.reference
.external} (JNI).

**Note:** This singleton is only available in Android builds.

``` literal-block

var LocalDateTime = JavaClassWrapper.wrap("java.time.LocalDateTime")
var DateTimeFormatter = JavaClassWrapper.wrap("java.time.format.DateTimeFormatter")

var datetime = LocalDateTime.now()
var formatter = DateTimeFormatter.ofPattern("dd-MM-yyyy HH:mm:ss")

print(datetime.format(formatter))
```

**Warning:** When calling Java methods, be sure to check
:ref:\`get_exception()\<class_JavaClassWrapper_method_get_exception\>\`
to check if the method threw an exception.
:::

::: {#tutorials .classref-introduction-group .section}
## Tutorials

- :doc:\`Integrating with Android APIs
  \<../tutorials/platform/android/javaclasswrapper_and_androidruntimeplugin\>\`
:::

::: {#methods .classref-reftable-group .section}
## Methods

  ----------------------------------------- --------------------------------------------------------------------------------------------
  :ref:\`JavaObject\<class_JavaObject\>\`   :ref:\`get_exception\<class_JavaClassWrapper_method_get_exception\>\`()
  :ref:\`JavaClass\<class_JavaClass\>\`     :ref:\`wrap\<class_JavaClassWrapper_method_wrap\>\`(name: :ref:\`String\<class_String\>\`)
  ----------------------------------------- --------------------------------------------------------------------------------------------
:::

------------------------------------------------------------------------

::: {#method-descriptions .classref-descriptions-group .section}
## Method Descriptions

:ref:\`JavaObject\<class_JavaObject\>\` **get_exception**()
:ref:\`🔗\<class_JavaClassWrapper_method_get_exception\>\`

Returns the Java exception from the last call into a Java class. If
there was no exception, it will return `null`{.docutils .literal}.

**Note:** This method only works on Android. On every other platform,
this method will always return `null`{.docutils .literal}.

------------------------------------------------------------------------

:ref:\`JavaClass\<class_JavaClass\>\` **wrap**(name:
:ref:\`String\<class_String\>\`)
:ref:\`🔗\<class_JavaClassWrapper_method_wrap\>\`

Wraps a class defined in Java, and returns it as a
:ref:\`JavaClass\<class_JavaClass\>\` :ref:\`Object\<class_Object\>\`
type that Godot can interact with.

When wrapping inner (nested) classes, use `$`{.docutils .literal}
instead of `.`{.docutils .literal} to separate them. For example,
[`JavaClassWrapper.wrap("android.view.WindowManager$LayoutParams")`{.docutils
.literal}](.pre) wraps the **WindowManager.LayoutParams** class.

**Note:** To invoke a constructor, call a method with the same name as
the class. For example:

``` literal-block

var Intent = JavaClassWrapper.wrap("android.content.Intent")
var intent = Intent.Intent()
```

**Note:** This method only works on Android. On every other platform,
this method does nothing and returns an empty
:ref:\`JavaClass\<class_JavaClass\>\`.
:::
:::::::
::::::::
