github_url
:   hide

# JavaObject {#class_JavaObject}

**Inherits:** [RefCounted](#class_RefCounted) **\<** [Object](#class_Object)

Represents an object from the Java Native Interface.

## Description

Represents an object from the Java Native Interface. It can be returned from Java methods called on [JavaClass](#class_JavaClass) or other **JavaObject**s. See [JavaClassWrapper](#class_JavaClassWrapper) for an example.

\*\*Note:\*\* This class only works on Android. On any other platform, this class does nothing.

\*\*Note:\*\* This class is not to be confused with [JavaScriptObject](#class_JavaScriptObject).

## Methods

------------------------------------------------------------------------

## Method Descriptions

::: {#class_JavaObject_method_get_java_class}
:::

[JavaClass](#class_JavaClass) **get_java_class**() const (This method has no side effects. It doesn\'t modify any of the instance\'s member variables.) [🔗](#class_JavaObject_method_get_java_class)

Returns the [JavaClass](#class_JavaClass) that this object is an instance of.

------------------------------------------------------------------------

::: {#class_JavaObject_method_has_java_method}
:::

[bool](#class_bool) **has_java_method**(method: [StringName](#class_StringName)) const (This method has no side effects. It doesn\'t modify any of the instance\'s member variables.) [🔗](#class_JavaObject_method_has_java_method)

Returns `true` if the given `method` name exists in the object\'s Java methods.
