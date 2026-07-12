:::::::: document
  ------------- ------
  github_url:   hide
  ------------- ------

::::::: {#tubetrailmesh .section}
[]{#class-tubetrailmesh}

# TubeTrailMesh

**Inherits:** :ref:\`PrimitiveMesh\<class_PrimitiveMesh\>\` **\<**
:ref:\`Mesh\<class_Mesh\>\` **\<** :ref:\`Resource\<class_Resource\>\`
**\<** :ref:\`RefCounted\<class_RefCounted\>\` **\<**
:ref:\`Object\<class_Object\>\`

Represents a straight tube-shaped
:ref:\`PrimitiveMesh\<class_PrimitiveMesh\>\` with variable width.

::: {#description .classref-introduction-group .section}
## Description

**TubeTrailMesh** represents a straight tube-shaped mesh with variable
width. The tube is composed of a number of cylindrical sections, each
with the same
:ref:\`section_length\<class_TubeTrailMesh_property_section_length\>\`
and number of
:ref:\`section_rings\<class_TubeTrailMesh_property_section_rings\>\`. A
:ref:\`curve\<class_TubeTrailMesh_property_curve\>\` is sampled along
the total length of the tube, meaning that the curve determines the
radius of the tube along its length.

This primitive mesh is usually used for particle trails.
:::

::: {#tutorials .classref-introduction-group .section}
## Tutorials

- :doc:\`3D Particle trails \<../tutorials/3d/particles/trails\>\`
- :doc:\`Particle systems (3D) \<../tutorials/3d/particles/index\>\`
:::

::: {#properties .classref-reftable-group .section}
## Properties

  ------------------------------- ------------------------------------------------------------------------ ----------------------------
  :ref:\`bool\<class_bool\>\`     :ref:\`cap_bottom\<class_TubeTrailMesh_property_cap_bottom\>\`           `true`{.docutils .literal}
  :ref:\`bool\<class_bool\>\`     :ref:\`cap_top\<class_TubeTrailMesh_property_cap_top\>\`                 `true`{.docutils .literal}
  :ref:\`Curve\<class_Curve\>\`   :ref:\`curve\<class_TubeTrailMesh_property_curve\>\`                      
  :ref:\`int\<class_int\>\`       :ref:\`radial_steps\<class_TubeTrailMesh_property_radial_steps\>\`       `8`{.docutils .literal}
  :ref:\`float\<class_float\>\`   :ref:\`radius\<class_TubeTrailMesh_property_radius\>\`                   `0.5`{.docutils .literal}
  :ref:\`float\<class_float\>\`   :ref:\`section_length\<class_TubeTrailMesh_property_section_length\>\`   `0.2`{.docutils .literal}
  :ref:\`int\<class_int\>\`       :ref:\`section_rings\<class_TubeTrailMesh_property_section_rings\>\`     `3`{.docutils .literal}
  :ref:\`int\<class_int\>\`       :ref:\`sections\<class_TubeTrailMesh_property_sections\>\`               `5`{.docutils .literal}
  ------------------------------- ------------------------------------------------------------------------ ----------------------------
:::

------------------------------------------------------------------------

::: {#property-descriptions .classref-descriptions-group .section}
## Property Descriptions

:ref:\`bool\<class_bool\>\` **cap_bottom** = `true`{.docutils .literal}
:ref:\`🔗\<class_TubeTrailMesh_property_cap_bottom\>\`

- \|void\| **set_cap_bottom**(value: :ref:\`bool\<class_bool\>\`)
- :ref:\`bool\<class_bool\>\` **is_cap_bottom**()

If `true`{.docutils .literal}, generates a cap at the bottom of the
tube. This can be set to `false`{.docutils .literal} to speed up
generation and rendering when the cap is never seen by the camera.

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **cap_top** = `true`{.docutils .literal}
:ref:\`🔗\<class_TubeTrailMesh_property_cap_top\>\`

- \|void\| **set_cap_top**(value: :ref:\`bool\<class_bool\>\`)
- :ref:\`bool\<class_bool\>\` **is_cap_top**()

If `true`{.docutils .literal}, generates a cap at the top of the tube.
This can be set to `false`{.docutils .literal} to speed up generation
and rendering when the cap is never seen by the camera.

------------------------------------------------------------------------

:ref:\`Curve\<class_Curve\>\` **curve**
:ref:\`🔗\<class_TubeTrailMesh_property_curve\>\`

- \|void\| **set_curve**(value: :ref:\`Curve\<class_Curve\>\`)
- :ref:\`Curve\<class_Curve\>\` **get_curve**()

Determines the radius of the tube along its length. The radius of a
particular section ring is obtained by multiplying the baseline
:ref:\`radius\<class_TubeTrailMesh_property_radius\>\` by the value of
this curve at the given distance. For values smaller than `0`{.docutils
.literal}, the faces will be inverted. Should be a unit
:ref:\`Curve\<class_Curve\>\`.

------------------------------------------------------------------------

:ref:\`int\<class_int\>\` **radial_steps** = `8`{.docutils .literal}
:ref:\`🔗\<class_TubeTrailMesh_property_radial_steps\>\`

- \|void\| **set_radial_steps**(value: :ref:\`int\<class_int\>\`)
- :ref:\`int\<class_int\>\` **get_radial_steps**()

The number of sides on the tube. For example, a value of `5`{.docutils
.literal} means the tube will be pentagonal. Higher values result in a
more detailed tube at the cost of performance.

------------------------------------------------------------------------

:ref:\`float\<class_float\>\` **radius** = `0.5`{.docutils .literal}
:ref:\`🔗\<class_TubeTrailMesh_property_radius\>\`

- \|void\| **set_radius**(value: :ref:\`float\<class_float\>\`)
- :ref:\`float\<class_float\>\` **get_radius**()

The baseline radius of the tube. The radius of a particular section ring
is obtained by multiplying this radius by the value of the
:ref:\`curve\<class_TubeTrailMesh_property_curve\>\` at the given
distance.

------------------------------------------------------------------------

:ref:\`float\<class_float\>\` **section_length** = `0.2`{.docutils
.literal} :ref:\`🔗\<class_TubeTrailMesh_property_section_length\>\`

- \|void\| **set_section_length**(value: :ref:\`float\<class_float\>\`)
- :ref:\`float\<class_float\>\` **get_section_length**()

The length of a section of the tube.

------------------------------------------------------------------------

:ref:\`int\<class_int\>\` **section_rings** = `3`{.docutils .literal}
:ref:\`🔗\<class_TubeTrailMesh_property_section_rings\>\`

- \|void\| **set_section_rings**(value: :ref:\`int\<class_int\>\`)
- :ref:\`int\<class_int\>\` **get_section_rings**()

The number of rings in a section. The
:ref:\`curve\<class_TubeTrailMesh_property_curve\>\` is sampled on each
ring to determine its radius. Higher values result in a more detailed
tube at the cost of performance.

------------------------------------------------------------------------

:ref:\`int\<class_int\>\` **sections** = `5`{.docutils .literal}
:ref:\`🔗\<class_TubeTrailMesh_property_sections\>\`

- \|void\| **set_sections**(value: :ref:\`int\<class_int\>\`)
- :ref:\`int\<class_int\>\` **get_sections**()

The total number of sections on the tube.
:::
:::::::
::::::::
