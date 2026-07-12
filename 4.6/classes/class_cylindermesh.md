::::::: document
  ------------- ------
  github_url:   hide
  ------------- ------

:::::: {#cylindermesh .section}
[]{#class-cylindermesh}

# CylinderMesh

**Inherits:** :ref:\`PrimitiveMesh\<class_PrimitiveMesh\>\` **\<**
:ref:\`Mesh\<class_Mesh\>\` **\<** :ref:\`Resource\<class_Resource\>\`
**\<** :ref:\`RefCounted\<class_RefCounted\>\` **\<**
:ref:\`Object\<class_Object\>\`

Class representing a cylindrical
:ref:\`PrimitiveMesh\<class_PrimitiveMesh\>\`.

::: {#description .classref-introduction-group .section}
## Description

Class representing a cylindrical
:ref:\`PrimitiveMesh\<class_PrimitiveMesh\>\`. This class can be used to
create cones by setting either the
:ref:\`top_radius\<class_CylinderMesh_property_top_radius\>\` or
:ref:\`bottom_radius\<class_CylinderMesh_property_bottom_radius\>\`
properties to `0.0`{.docutils .literal}.
:::

::: {#properties .classref-reftable-group .section}
## Properties

  ------------------------------- ------------------------------------------------------------------------- ----------------------------
  :ref:\`float\<class_float\>\`   :ref:\`bottom_radius\<class_CylinderMesh_property_bottom_radius\>\`       `0.5`{.docutils .literal}
  :ref:\`bool\<class_bool\>\`     :ref:\`cap_bottom\<class_CylinderMesh_property_cap_bottom\>\`             `true`{.docutils .literal}
  :ref:\`bool\<class_bool\>\`     :ref:\`cap_top\<class_CylinderMesh_property_cap_top\>\`                   `true`{.docutils .literal}
  :ref:\`float\<class_float\>\`   :ref:\`height\<class_CylinderMesh_property_height\>\`                     `2.0`{.docutils .literal}
  :ref:\`int\<class_int\>\`       :ref:\`radial_segments\<class_CylinderMesh_property_radial_segments\>\`   `64`{.docutils .literal}
  :ref:\`int\<class_int\>\`       :ref:\`rings\<class_CylinderMesh_property_rings\>\`                       `4`{.docutils .literal}
  :ref:\`float\<class_float\>\`   :ref:\`top_radius\<class_CylinderMesh_property_top_radius\>\`             `0.5`{.docutils .literal}
  ------------------------------- ------------------------------------------------------------------------- ----------------------------
:::

------------------------------------------------------------------------

::: {#property-descriptions .classref-descriptions-group .section}
## Property Descriptions

:ref:\`float\<class_float\>\` **bottom_radius** = `0.5`{.docutils
.literal} :ref:\`🔗\<class_CylinderMesh_property_bottom_radius\>\`

- \|void\| **set_bottom_radius**(value: :ref:\`float\<class_float\>\`)
- :ref:\`float\<class_float\>\` **get_bottom_radius**()

Bottom radius of the cylinder. If set to `0.0`{.docutils .literal}, the
bottom faces will not be generated, resulting in a conic shape. See also
:ref:\`cap_bottom\<class_CylinderMesh_property_cap_bottom\>\`.

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **cap_bottom** = `true`{.docutils .literal}
:ref:\`🔗\<class_CylinderMesh_property_cap_bottom\>\`

- \|void\| **set_cap_bottom**(value: :ref:\`bool\<class_bool\>\`)
- :ref:\`bool\<class_bool\>\` **is_cap_bottom**()

If `true`{.docutils .literal}, generates a cap at the bottom of the
cylinder. This can be set to `false`{.docutils .literal} to speed up
generation and rendering when the cap is never seen by the camera. See
also
:ref:\`bottom_radius\<class_CylinderMesh_property_bottom_radius\>\`.

**Note:** If
:ref:\`bottom_radius\<class_CylinderMesh_property_bottom_radius\>\` is
`0.0`{.docutils .literal}, cap generation is always skipped even if
:ref:\`cap_bottom\<class_CylinderMesh_property_cap_bottom\>\` is
`true`{.docutils .literal}.

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **cap_top** = `true`{.docutils .literal}
:ref:\`🔗\<class_CylinderMesh_property_cap_top\>\`

- \|void\| **set_cap_top**(value: :ref:\`bool\<class_bool\>\`)
- :ref:\`bool\<class_bool\>\` **is_cap_top**()

If `true`{.docutils .literal}, generates a cap at the top of the
cylinder. This can be set to `false`{.docutils .literal} to speed up
generation and rendering when the cap is never seen by the camera. See
also :ref:\`top_radius\<class_CylinderMesh_property_top_radius\>\`.

**Note:** If
:ref:\`top_radius\<class_CylinderMesh_property_top_radius\>\` is
`0.0`{.docutils .literal}, cap generation is always skipped even if
:ref:\`cap_top\<class_CylinderMesh_property_cap_top\>\` is
`true`{.docutils .literal}.

------------------------------------------------------------------------

:ref:\`float\<class_float\>\` **height** = `2.0`{.docutils .literal}
:ref:\`🔗\<class_CylinderMesh_property_height\>\`

- \|void\| **set_height**(value: :ref:\`float\<class_float\>\`)
- :ref:\`float\<class_float\>\` **get_height**()

Full height of the cylinder.

------------------------------------------------------------------------

:ref:\`int\<class_int\>\` **radial_segments** = `64`{.docutils .literal}
:ref:\`🔗\<class_CylinderMesh_property_radial_segments\>\`

- \|void\| **set_radial_segments**(value: :ref:\`int\<class_int\>\`)
- :ref:\`int\<class_int\>\` **get_radial_segments**()

Number of radial segments on the cylinder. Higher values result in a
more detailed cylinder/cone at the cost of performance.

------------------------------------------------------------------------

:ref:\`int\<class_int\>\` **rings** = `4`{.docutils .literal}
:ref:\`🔗\<class_CylinderMesh_property_rings\>\`

- \|void\| **set_rings**(value: :ref:\`int\<class_int\>\`)
- :ref:\`int\<class_int\>\` **get_rings**()

Number of edge rings along the height of the cylinder. Changing
:ref:\`rings\<class_CylinderMesh_property_rings\>\` does not have any
visual impact unless a shader or procedural mesh tool is used to alter
the vertex data. Higher values result in more subdivisions, which can be
used to create smoother-looking effects with shaders or procedural mesh
tools (at the cost of performance). When not altering the vertex data
using a shader or procedural mesh tool,
:ref:\`rings\<class_CylinderMesh_property_rings\>\` should be kept to
its default value.

------------------------------------------------------------------------

:ref:\`float\<class_float\>\` **top_radius** = `0.5`{.docutils .literal}
:ref:\`🔗\<class_CylinderMesh_property_top_radius\>\`

- \|void\| **set_top_radius**(value: :ref:\`float\<class_float\>\`)
- :ref:\`float\<class_float\>\` **get_top_radius**()

Top radius of the cylinder. If set to `0.0`{.docutils .literal}, the top
faces will not be generated, resulting in a conic shape. See also
:ref:\`cap_top\<class_CylinderMesh_property_cap_top\>\`.
:::
::::::
:::::::
