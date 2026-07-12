::::::: document
  ------------- ------
  github_url:   hide
  ------------- ------

:::::: {#spheremesh .section}
[]{#class-spheremesh}

# SphereMesh

**Inherits:** :ref:\`PrimitiveMesh\<class_PrimitiveMesh\>\` **\<**
:ref:\`Mesh\<class_Mesh\>\` **\<** :ref:\`Resource\<class_Resource\>\`
**\<** :ref:\`RefCounted\<class_RefCounted\>\` **\<**
:ref:\`Object\<class_Object\>\`

Class representing a spherical
:ref:\`PrimitiveMesh\<class_PrimitiveMesh\>\`.

::: {#description .classref-introduction-group .section}
## Description

Class representing a spherical
:ref:\`PrimitiveMesh\<class_PrimitiveMesh\>\`.
:::

::: {#properties .classref-reftable-group .section}
## Properties

  ------------------------------- ----------------------------------------------------------------------- -----------------------------
  :ref:\`float\<class_float\>\`   :ref:\`height\<class_SphereMesh_property_height\>\`                     `1.0`{.docutils .literal}
  :ref:\`bool\<class_bool\>\`     :ref:\`is_hemisphere\<class_SphereMesh_property_is_hemisphere\>\`       `false`{.docutils .literal}
  :ref:\`int\<class_int\>\`       :ref:\`radial_segments\<class_SphereMesh_property_radial_segments\>\`   `64`{.docutils .literal}
  :ref:\`float\<class_float\>\`   :ref:\`radius\<class_SphereMesh_property_radius\>\`                     `0.5`{.docutils .literal}
  :ref:\`int\<class_int\>\`       :ref:\`rings\<class_SphereMesh_property_rings\>\`                       `32`{.docutils .literal}
  ------------------------------- ----------------------------------------------------------------------- -----------------------------
:::

------------------------------------------------------------------------

::: {#property-descriptions .classref-descriptions-group .section}
## Property Descriptions

:ref:\`float\<class_float\>\` **height** = `1.0`{.docutils .literal}
:ref:\`🔗\<class_SphereMesh_property_height\>\`

- \|void\| **set_height**(value: :ref:\`float\<class_float\>\`)
- :ref:\`float\<class_float\>\` **get_height**()

Full height of the sphere.

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **is_hemisphere** = `false`{.docutils
.literal} :ref:\`🔗\<class_SphereMesh_property_is_hemisphere\>\`

- \|void\| **set_is_hemisphere**(value: :ref:\`bool\<class_bool\>\`)
- :ref:\`bool\<class_bool\>\` **get_is_hemisphere**()

If `true`{.docutils .literal}, a hemisphere is created rather than a
full sphere.

**Note:** To get a regular hemisphere, the height and radius of the
sphere must be equal.

------------------------------------------------------------------------

:ref:\`int\<class_int\>\` **radial_segments** = `64`{.docutils .literal}
:ref:\`🔗\<class_SphereMesh_property_radial_segments\>\`

- \|void\| **set_radial_segments**(value: :ref:\`int\<class_int\>\`)
- :ref:\`int\<class_int\>\` **get_radial_segments**()

Number of radial segments on the sphere.

------------------------------------------------------------------------

:ref:\`float\<class_float\>\` **radius** = `0.5`{.docutils .literal}
:ref:\`🔗\<class_SphereMesh_property_radius\>\`

- \|void\| **set_radius**(value: :ref:\`float\<class_float\>\`)
- :ref:\`float\<class_float\>\` **get_radius**()

Radius of sphere.

------------------------------------------------------------------------

:ref:\`int\<class_int\>\` **rings** = `32`{.docutils .literal}
:ref:\`🔗\<class_SphereMesh_property_rings\>\`

- \|void\| **set_rings**(value: :ref:\`int\<class_int\>\`)
- :ref:\`int\<class_int\>\` **get_rings**()

Number of segments along the height of the sphere.
:::
::::::
:::::::
