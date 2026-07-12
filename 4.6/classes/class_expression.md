:::::::: document
  ------------- ------
  github_url:   hide
  ------------- ------

::::::: {#expression .section}
[]{#class-expression}

# Expression

**Inherits:** :ref:\`RefCounted\<class_RefCounted\>\` **\<**
:ref:\`Object\<class_Object\>\`

A class that stores an expression you can execute.

::: {#description .classref-introduction-group .section}
## Description

An expression can be made of any arithmetic operation, built-in math
function call, method call of a passed instance, or built-in type
construction call.

An example expression text using the built-in math functions could be
`sqrt(pow(3, 2) + pow(4, 2))`{.docutils .literal}.

In the following example we use a :ref:\`LineEdit\<class_LineEdit\>\`
node to write our expression and show the result.
:::

::: {#tutorials .classref-introduction-group .section}
## Tutorials

- :doc:\`Evaluating Expressions
  \<../tutorials/scripting/evaluating_expressions\>\`
:::

::: {#methods .classref-reftable-group .section}
## Methods

  -------------------------------------------- -----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------
  :ref:\`Variant\<class_Variant\>\`            :ref:\`execute\<class_Expression_method_execute\>\`(inputs: :ref:\`Array\<class_Array\>\` = \[\], base_instance: :ref:\`Object\<class_Object\>\` = null, show_error: :ref:\`bool\<class_bool\>\` = true, const_calls_only: :ref:\`bool\<class_bool\>\` = false)
  :ref:\`String\<class_String\>\`              :ref:\`get_error_text\<class_Expression_method_get_error_text\>\`() \|const\|
  :ref:\`bool\<class_bool\>\`                  :ref:\`has_execute_failed\<class_Expression_method_has_execute_failed\>\`() \|const\|
  :ref:\`Error\<enum_@GlobalScope_Error\>\`   :ref:\`parse\<class_Expression_method_parse\>\`(expression: :ref:\`String\<class_String\>\`, input_names: :ref:\`PackedStringArray\<class_PackedStringArray\>\` = PackedStringArray())
  -------------------------------------------- -----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------
:::

------------------------------------------------------------------------

::: {#method-descriptions .classref-descriptions-group .section}
## Method Descriptions

:ref:\`Variant\<class_Variant\>\` **execute**(inputs:
:ref:\`Array\<class_Array\>\` = \[\], base_instance:
:ref:\`Object\<class_Object\>\` = null, show_error:
:ref:\`bool\<class_bool\>\` = true, const_calls_only:
:ref:\`bool\<class_bool\>\` = false)
:ref:\`🔗\<class_Expression_method_execute\>\`

Executes the expression that was previously parsed by
:ref:\`parse()\<class_Expression_method_parse\>\` and returns the
result. Before you use the returned object, you should check if the
method failed by calling
:ref:\`has_execute_failed()\<class_Expression_method_has_execute_failed\>\`.

If you defined input variables in
:ref:\`parse()\<class_Expression_method_parse\>\`, you can specify their
values in the inputs array, in the same order.

------------------------------------------------------------------------

:ref:\`String\<class_String\>\` **get_error_text**() \|const\|
:ref:\`🔗\<class_Expression_method_get_error_text\>\`

Returns the error text if
:ref:\`parse()\<class_Expression_method_parse\>\` or
:ref:\`execute()\<class_Expression_method_execute\>\` has failed.

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **has_execute_failed**() \|const\|
:ref:\`🔗\<class_Expression_method_has_execute_failed\>\`

Returns `true`{.docutils .literal} if
:ref:\`execute()\<class_Expression_method_execute\>\` has failed.

------------------------------------------------------------------------

:ref:\`Error\<enum_@GlobalScope_Error\>\` **parse**(expression:
:ref:\`String\<class_String\>\`, input_names:
:ref:\`PackedStringArray\<class_PackedStringArray\>\` =
PackedStringArray()) :ref:\`🔗\<class_Expression_method_parse\>\`

Parses the expression and returns an
:ref:\`Error\<enum_@GlobalScope_Error\>\` code.

You can optionally specify names of variables that may appear in the
expression with `input_names`{.docutils .literal}, so that you can bind
them when it gets executed.
:::
:::::::
::::::::
