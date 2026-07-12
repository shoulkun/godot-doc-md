::::::: document
  ------------- ------
  github_url:   hide
  ------------- ------

:::::: {#encodedobjectasid .section}
[]{#class-encodedobjectasid}

# EncodedObjectAsID

**Inherits:** :ref:\`RefCounted\<class_RefCounted\>\` **\<**
:ref:\`Object\<class_Object\>\`

Holds a reference to an :ref:\`Object\<class_Object\>\`\'s instance ID.

::: {#description .classref-introduction-group .section}
## Description

Utility class which holds a reference to the internal identifier of an
:ref:\`Object\<class_Object\>\` instance, as given by
:ref:\`Object.get_instance_id()\<class_Object_method_get_instance_id\>\`.
This ID can then be used to retrieve the object instance with
:ref:\`@GlobalScope.instance_from_id()\<class_@GlobalScope_method_instance_from_id\>\`.

This class is used internally by the editor inspector and script
debugger, but can also be used in plugins to pass and display objects as
their IDs.
:::

::: {#properties .classref-reftable-group .section}
## Properties

  --------------------------- ------------------------------------------------------------------ -------------------------
  :ref:\`int\<class_int\>\`   :ref:\`object_id\<class_EncodedObjectAsID_property_object_id\>\`   `0`{.docutils .literal}
  --------------------------- ------------------------------------------------------------------ -------------------------
:::

------------------------------------------------------------------------

::: {#property-descriptions .classref-descriptions-group .section}
## Property Descriptions

:ref:\`int\<class_int\>\` **object_id** = `0`{.docutils .literal}
:ref:\`🔗\<class_EncodedObjectAsID_property_object_id\>\`

- \|void\| **set_object_id**(value: :ref:\`int\<class_int\>\`)
- :ref:\`int\<class_int\>\` **get_object_id**()

The :ref:\`Object\<class_Object\>\` identifier stored in this
**EncodedObjectAsID** instance. The object instance can be retrieved
with
:ref:\`@GlobalScope.instance_from_id()\<class_@GlobalScope_method_instance_from_id\>\`.
:::
::::::
:::::::
