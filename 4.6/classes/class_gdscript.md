:::::::: document
  ------------- ------
  github_url:   hide
  ------------- ------

::::::: {#gdscript .section}
[]{#class-gdscript}

# GDScript

**Inherits:** :ref:\`Script\<class_Script\>\` **\<**
:ref:\`Resource\<class_Resource\>\` **\<**
:ref:\`RefCounted\<class_RefCounted\>\` **\<**
:ref:\`Object\<class_Object\>\`

A script implemented in the GDScript programming language.

::: {#description .classref-introduction-group .section}
## Description

A script implemented in the GDScript programming language, saved with
the `.gd`{.docutils .literal} extension. The script extends the
functionality of all objects that instantiate it.

Calling :ref:\`new()\<class_GDScript_method_new\>\` creates a new
instance of the script.
:ref:\`Object.set_script()\<class_Object_method_set_script\>\` extends
an existing object, if that object\'s class matches one of the script\'s
base classes.

If you are looking for GDScript\'s built-in functions, see
:ref:\`@GDScript\<class_@GDScript\>\` instead.
:::

::: {#tutorials .classref-introduction-group .section}
## Tutorials

- :doc:\`GDScript documentation index
  \<../tutorials/scripting/gdscript/index\>\`
:::

::: {#methods .classref-reftable-group .section}
## Methods

  ----------------------------------- ------------------------------------------------------------
  :ref:\`Variant\<class_Variant\>\`   :ref:\`new\<class_GDScript_method_new\>\`(\...) \|vararg\|
  ----------------------------------- ------------------------------------------------------------
:::

------------------------------------------------------------------------

::: {#method-descriptions .classref-descriptions-group .section}
## Method Descriptions

:ref:\`Variant\<class_Variant\>\` **new**(\...) \|vararg\|
:ref:\`🔗\<class_GDScript_method_new\>\`

Returns a new instance of the script.

``` literal-block

var MyClass = load("myclass.gd")
var instance = MyClass.new()
print(instance.get_script() == MyClass) # Prints true
```
:::
:::::::
::::::::
