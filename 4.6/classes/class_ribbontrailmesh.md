::::::::: document
  ------------- ------
  github_url:   hide
  ------------- ------

:::::::: {#ribbontrailmesh .section}
[]{#class-ribbontrailmesh}

# RibbonTrailMesh

**Inherits:** :ref:\`PrimitiveMesh\<class_PrimitiveMesh\>\` **\<**
:ref:\`Mesh\<class_Mesh\>\` **\<** :ref:\`Resource\<class_Resource\>\`
**\<** :ref:\`RefCounted\<class_RefCounted\>\` **\<**
:ref:\`Object\<class_Object\>\`

Represents a straight ribbon-shaped
:ref:\`PrimitiveMesh\<class_PrimitiveMesh\>\` with variable width.

::: {#description .classref-introduction-group .section}
## Description

**RibbonTrailMesh** represents a straight ribbon-shaped mesh with
variable width. The ribbon is composed of a number of flat or
cross-shaped sections, each with the same
:ref:\`section_length\<class_RibbonTrailMesh_property_section_length\>\`
and number of
:ref:\`section_segments\<class_RibbonTrailMesh_property_section_segments\>\`.
A :ref:\`curve\<class_RibbonTrailMesh_property_curve\>\` is sampled
along the total length of the ribbon, meaning that the curve determines
the size of the ribbon along its length.

This primitive mesh is usually used for particle trails.
:::

::: {#tutorials .classref-introduction-group .section}
## Tutorials

- :doc:\`3D Particle trails \<../tutorials/3d/particles/trails\>\`
- :doc:\`Particle systems (3D) \<../tutorials/3d/particles/index\>\`
:::

::: {#properties .classref-reftable-group .section}
## Properties

  ---------------------------------------------- ------------------------------------------------------------------------------ ---------------------------
  :ref:\`Curve\<class_Curve\>\`                  :ref:\`curve\<class_RibbonTrailMesh_property_curve\>\`                          
  :ref:\`float\<class_float\>\`                  :ref:\`section_length\<class_RibbonTrailMesh_property_section_length\>\`       `0.2`{.docutils .literal}
  :ref:\`int\<class_int\>\`                      :ref:\`section_segments\<class_RibbonTrailMesh_property_section_segments\>\`   `3`{.docutils .literal}
  :ref:\`int\<class_int\>\`                      :ref:\`sections\<class_RibbonTrailMesh_property_sections\>\`                   `5`{.docutils .literal}
  :ref:\`Shape\<enum_RibbonTrailMesh_Shape\>\`   :ref:\`shape\<class_RibbonTrailMesh_property_shape\>\`                         `1`{.docutils .literal}
  :ref:\`float\<class_float\>\`                  :ref:\`size\<class_RibbonTrailMesh_property_size\>\`                           `1.0`{.docutils .literal}
  ---------------------------------------------- ------------------------------------------------------------------------------ ---------------------------
:::

------------------------------------------------------------------------

::: {#enumerations .classref-descriptions-group .section}
## Enumerations

enum **Shape**: :ref:\`🔗\<enum_RibbonTrailMesh_Shape\>\`

:ref:\`Shape\<enum_RibbonTrailMesh_Shape\>\` **SHAPE_FLAT** =
`0`{.docutils .literal}

Gives the mesh a single flat face.

:ref:\`Shape\<enum_RibbonTrailMesh_Shape\>\` **SHAPE_CROSS** =
`1`{.docutils .literal}

Gives the mesh two perpendicular flat faces, making a cross shape.
:::

------------------------------------------------------------------------

::: {#property-descriptions .classref-descriptions-group .section}
## Property Descriptions

:ref:\`Curve\<class_Curve\>\` **curve**
:ref:\`🔗\<class_RibbonTrailMesh_property_curve\>\`

- \|void\| **set_curve**(value: :ref:\`Curve\<class_Curve\>\`)
- :ref:\`Curve\<class_Curve\>\` **get_curve**()

Determines the size of the ribbon along its length. The size of a
particular section segment is obtained by multiplying the baseline
:ref:\`size\<class_RibbonTrailMesh_property_size\>\` by the value of
this curve at the given distance. For values smaller than `0`{.docutils
.literal}, the faces will be inverted. Should be a unit
:ref:\`Curve\<class_Curve\>\`.

------------------------------------------------------------------------

:ref:\`float\<class_float\>\` **section_length** = `0.2`{.docutils
.literal} :ref:\`🔗\<class_RibbonTrailMesh_property_section_length\>\`

- \|void\| **set_section_length**(value: :ref:\`float\<class_float\>\`)
- :ref:\`float\<class_float\>\` **get_section_length**()

The length of a section of the ribbon.

------------------------------------------------------------------------

:ref:\`int\<class_int\>\` **section_segments** = `3`{.docutils .literal}
:ref:\`🔗\<class_RibbonTrailMesh_property_section_segments\>\`

- \|void\| **set_section_segments**(value: :ref:\`int\<class_int\>\`)
- :ref:\`int\<class_int\>\` **get_section_segments**()

The number of segments in a section. The
:ref:\`curve\<class_RibbonTrailMesh_property_curve\>\` is sampled on
each segment to determine its size. Higher values result in a more
detailed ribbon at the cost of performance.

------------------------------------------------------------------------

:ref:\`int\<class_int\>\` **sections** = `5`{.docutils .literal}
:ref:\`🔗\<class_RibbonTrailMesh_property_sections\>\`

- \|void\| **set_sections**(value: :ref:\`int\<class_int\>\`)
- :ref:\`int\<class_int\>\` **get_sections**()

The total number of sections on the ribbon.

------------------------------------------------------------------------

:ref:\`Shape\<enum_RibbonTrailMesh_Shape\>\` **shape** = `1`{.docutils
.literal} :ref:\`🔗\<class_RibbonTrailMesh_property_shape\>\`

- \|void\| **set_shape**(value:
  :ref:\`Shape\<enum_RibbonTrailMesh_Shape\>\`)
- :ref:\`Shape\<enum_RibbonTrailMesh_Shape\>\` **get_shape**()

Determines the shape of the ribbon.

------------------------------------------------------------------------

:ref:\`float\<class_float\>\` **size** = `1.0`{.docutils .literal}
:ref:\`🔗\<class_RibbonTrailMesh_property_size\>\`

- \|void\| **set_size**(value: :ref:\`float\<class_float\>\`)
- :ref:\`float\<class_float\>\` **get_size**()

The baseline size of the ribbon. The size of a particular section
segment is obtained by multiplying this size by the value of the
:ref:\`curve\<class_RibbonTrailMesh_property_curve\>\` at the given
distance.
:::
::::::::
:::::::::
