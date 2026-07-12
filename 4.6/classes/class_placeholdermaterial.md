::::: document
  ------------- ------
  github_url:   hide
  ------------- ------

:::: {#placeholdermaterial .section}
[]{#class-placeholdermaterial}

# PlaceholderMaterial

**Inherits:** :ref:\`Material\<class_Material\>\` **\<**
:ref:\`Resource\<class_Resource\>\` **\<**
:ref:\`RefCounted\<class_RefCounted\>\` **\<**
:ref:\`Object\<class_Object\>\`

Placeholder class for a material.

::: {#description .classref-introduction-group .section}
## Description

This class is used when loading a project that uses a
:ref:\`Material\<class_Material\>\` subclass in 2 conditions:

- When running the project exported in dedicated server mode, only the
  texture\'s dimensions are kept (as they may be relied upon for
  gameplay purposes or positioning of other elements). This allows
  reducing the exported PCK\'s size significantly.
- When this subclass is missing due to using a different engine version
  or build (e.g. modules disabled).
:::
::::
:::::
