::::::: document
  ------------- ------
  github_url:   hide
  ------------- ------

:::::: {#placeholdermesh .section}
[]{#class-placeholdermesh}

# PlaceholderMesh

**Inherits:** :ref:\`Mesh\<class_Mesh\>\` **\<**
:ref:\`Resource\<class_Resource\>\` **\<**
:ref:\`RefCounted\<class_RefCounted\>\` **\<**
:ref:\`Object\<class_Object\>\`

Placeholder class for a mesh.

::: {#description .classref-introduction-group .section}
## Description

This class is used when loading a project that uses a
:ref:\`Mesh\<class_Mesh\>\` subclass in 2 conditions:

- When running the project exported in dedicated server mode, only the
  texture\'s dimensions are kept (as they may be relied upon for
  gameplay purposes or positioning of other elements). This allows
  reducing the exported PCK\'s size significantly.
- When this subclass is missing due to using a different engine version
  or build (e.g. modules disabled).
:::

::: {#properties .classref-reftable-group .section}
## Properties

  ----------------------------- ------------------------------------------------------ ----------------------------------------------
  :ref:\`AABB\<class_AABB\>\`   :ref:\`aabb\<class_PlaceholderMesh_property_aabb\>\`   `AABB(0, 0, 0, 0, 0, 0)`{.docutils .literal}
  ----------------------------- ------------------------------------------------------ ----------------------------------------------
:::

------------------------------------------------------------------------

::: {#property-descriptions .classref-descriptions-group .section}
## Property Descriptions

:ref:\`AABB\<class_AABB\>\` **aabb** =
`AABB(0, 0, 0, 0, 0, 0)`{.docutils .literal}
:ref:\`🔗\<class_PlaceholderMesh_property_aabb\>\`

- \|void\| **set_aabb**(value: :ref:\`AABB\<class_AABB\>\`)
- :ref:\`AABB\<class_AABB\>\` **get_aabb**()

The smallest :ref:\`AABB\<class_AABB\>\` enclosing this mesh in local
space.
:::
::::::
:::::::
