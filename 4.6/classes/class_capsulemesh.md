::::::: document
  ------------- ------
  github_url:   hide
  ------------- ------

:::::: {#capsulemesh .section}
[]{#class-capsulemesh}

# CapsuleMesh

**Inherits:** :ref:\`PrimitiveMesh\<class_PrimitiveMesh\>\` **\<**
:ref:\`Mesh\<class_Mesh\>\` **\<** :ref:\`Resource\<class_Resource\>\`
**\<** :ref:\`RefCounted\<class_RefCounted\>\` **\<**
:ref:\`Object\<class_Object\>\`

Class representing a capsule-shaped
:ref:\`PrimitiveMesh\<class_PrimitiveMesh\>\`.

::: {#description .classref-introduction-group .section}
## Description

Class representing a capsule-shaped
:ref:\`PrimitiveMesh\<class_PrimitiveMesh\>\`.
:::

::: {#properties .classref-reftable-group .section}
## Properties

  ------------------------------- ------------------------------------------------------------------------ ---------------------------
  :ref:\`float\<class_float\>\`   :ref:\`height\<class_CapsuleMesh_property_height\>\`                     `2.0`{.docutils .literal}
  :ref:\`int\<class_int\>\`       :ref:\`radial_segments\<class_CapsuleMesh_property_radial_segments\>\`   `64`{.docutils .literal}
  :ref:\`float\<class_float\>\`   :ref:\`radius\<class_CapsuleMesh_property_radius\>\`                     `0.5`{.docutils .literal}
  :ref:\`int\<class_int\>\`       :ref:\`rings\<class_CapsuleMesh_property_rings\>\`                       `8`{.docutils .literal}
  ------------------------------- ------------------------------------------------------------------------ ---------------------------
:::

------------------------------------------------------------------------

::: {#property-descriptions .classref-descriptions-group .section}
## Property Descriptions

:ref:\`float\<class_float\>\` **height** = `2.0`{.docutils .literal}
:ref:\`🔗\<class_CapsuleMesh_property_height\>\`

- \|void\| **set_height**(value: :ref:\`float\<class_float\>\`)
- :ref:\`float\<class_float\>\` **get_height**()

Total height of the capsule mesh (including the hemispherical ends).

**Note:** The :ref:\`height\<class_CapsuleMesh_property_height\>\` of a
capsule must be at least twice its
:ref:\`radius\<class_CapsuleMesh_property_radius\>\`. Otherwise, the
capsule becomes a circle. If the
:ref:\`height\<class_CapsuleMesh_property_height\>\` is less than twice
the :ref:\`radius\<class_CapsuleMesh_property_radius\>\`, the properties
adjust to a valid value.

------------------------------------------------------------------------

:ref:\`int\<class_int\>\` **radial_segments** = `64`{.docutils .literal}
:ref:\`🔗\<class_CapsuleMesh_property_radial_segments\>\`

- \|void\| **set_radial_segments**(value: :ref:\`int\<class_int\>\`)
- :ref:\`int\<class_int\>\` **get_radial_segments**()

Number of radial segments on the capsule mesh.

------------------------------------------------------------------------

:ref:\`float\<class_float\>\` **radius** = `0.5`{.docutils .literal}
:ref:\`🔗\<class_CapsuleMesh_property_radius\>\`

- \|void\| **set_radius**(value: :ref:\`float\<class_float\>\`)
- :ref:\`float\<class_float\>\` **get_radius**()

Radius of the capsule mesh.

**Note:** The :ref:\`radius\<class_CapsuleMesh_property_radius\>\` of a
capsule cannot be greater than half of its
:ref:\`height\<class_CapsuleMesh_property_height\>\`. Otherwise, the
capsule becomes a circle. If the
:ref:\`radius\<class_CapsuleMesh_property_radius\>\` is greater than
half of the :ref:\`height\<class_CapsuleMesh_property_height\>\`, the
properties adjust to a valid value.

------------------------------------------------------------------------

:ref:\`int\<class_int\>\` **rings** = `8`{.docutils .literal}
:ref:\`🔗\<class_CapsuleMesh_property_rings\>\`

- \|void\| **set_rings**(value: :ref:\`int\<class_int\>\`)
- :ref:\`int\<class_int\>\` **get_rings**()

Number of rings along the height of the capsule.
:::
::::::
:::::::
