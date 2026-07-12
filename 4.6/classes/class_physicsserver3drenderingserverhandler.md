:::::: document
  ------------- ------
  github_url:   hide
  ------------- ------

::::: {#physicsserver3drenderingserverhandler .section}
[]{#class-physicsserver3drenderingserverhandler}

# PhysicsServer3DRenderingServerHandler

**Inherits:** :ref:\`Object\<class_Object\>\`

A class used to provide
:ref:\`PhysicsServer3DExtension._soft_body_update_rendering_server()\<class_PhysicsServer3DExtension_private_method__soft_body_update_rendering_server\>\`
with a rendering handler for soft bodies.

::: {#methods .classref-reftable-group .section}
## Methods

  ---------- -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------
  \|void\|   :ref:\`_set_aabb\<class_PhysicsServer3DRenderingServerHandler_private_method__set_aabb\>\`(aabb: :ref:\`AABB\<class_AABB\>\`) \|virtual\| \|required\|
  \|void\|   :ref:\`_set_normal\<class_PhysicsServer3DRenderingServerHandler_private_method__set_normal\>\`(vertex_id: :ref:\`int\<class_int\>\`, normal: :ref:\`Vector3\<class_Vector3\>\`) \|virtual\| \|required\|
  \|void\|   :ref:\`_set_vertex\<class_PhysicsServer3DRenderingServerHandler_private_method__set_vertex\>\`(vertex_id: :ref:\`int\<class_int\>\`, vertex: :ref:\`Vector3\<class_Vector3\>\`) \|virtual\| \|required\|
  \|void\|   :ref:\`set_aabb\<class_PhysicsServer3DRenderingServerHandler_method_set_aabb\>\`(aabb: :ref:\`AABB\<class_AABB\>\`)
  \|void\|   :ref:\`set_normal\<class_PhysicsServer3DRenderingServerHandler_method_set_normal\>\`(vertex_id: :ref:\`int\<class_int\>\`, normal: :ref:\`Vector3\<class_Vector3\>\`)
  \|void\|   :ref:\`set_vertex\<class_PhysicsServer3DRenderingServerHandler_method_set_vertex\>\`(vertex_id: :ref:\`int\<class_int\>\`, vertex: :ref:\`Vector3\<class_Vector3\>\`)
  ---------- -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------
:::

------------------------------------------------------------------------

::: {#method-descriptions .classref-descriptions-group .section}
## Method Descriptions

\|void\| **_set_aabb**(aabb: :ref:\`AABB\<class_AABB\>\`) \|virtual\|
\|required\|
:ref:\`🔗\<class_PhysicsServer3DRenderingServerHandler_private_method__set_aabb\>\`

Called by the :ref:\`PhysicsServer3D\<class_PhysicsServer3D\>\` to set
the bounding box for the :ref:\`SoftBody3D\<class_SoftBody3D\>\`.

------------------------------------------------------------------------

\|void\| **_set_normal**(vertex_id: :ref:\`int\<class_int\>\`, normal:
:ref:\`Vector3\<class_Vector3\>\`) \|virtual\| \|required\|
:ref:\`🔗\<class_PhysicsServer3DRenderingServerHandler_private_method__set_normal\>\`

Called by the :ref:\`PhysicsServer3D\<class_PhysicsServer3D\>\` to set
the normal for the :ref:\`SoftBody3D\<class_SoftBody3D\>\` vertex at the
index specified by `vertex_id`{.docutils .literal}.

**Note:** The `normal`{.docutils .literal} parameter used to be of type
`const void*`{.docutils .literal} prior to Godot 4.2.

------------------------------------------------------------------------

\|void\| **_set_vertex**(vertex_id: :ref:\`int\<class_int\>\`, vertex:
:ref:\`Vector3\<class_Vector3\>\`) \|virtual\| \|required\|
:ref:\`🔗\<class_PhysicsServer3DRenderingServerHandler_private_method__set_vertex\>\`

Called by the :ref:\`PhysicsServer3D\<class_PhysicsServer3D\>\` to set
the position for the :ref:\`SoftBody3D\<class_SoftBody3D\>\` vertex at
the index specified by `vertex_id`{.docutils .literal}.

**Note:** The `vertex`{.docutils .literal} parameter used to be of type
`const void*`{.docutils .literal} prior to Godot 4.2.

------------------------------------------------------------------------

\|void\| **set_aabb**(aabb: :ref:\`AABB\<class_AABB\>\`)
:ref:\`🔗\<class_PhysicsServer3DRenderingServerHandler_method_set_aabb\>\`

Sets the bounding box for the :ref:\`SoftBody3D\<class_SoftBody3D\>\`.

------------------------------------------------------------------------

\|void\| **set_normal**(vertex_id: :ref:\`int\<class_int\>\`, normal:
:ref:\`Vector3\<class_Vector3\>\`)
:ref:\`🔗\<class_PhysicsServer3DRenderingServerHandler_method_set_normal\>\`

Sets the normal for the :ref:\`SoftBody3D\<class_SoftBody3D\>\` vertex
at the index specified by `vertex_id`{.docutils .literal}.

------------------------------------------------------------------------

\|void\| **set_vertex**(vertex_id: :ref:\`int\<class_int\>\`, vertex:
:ref:\`Vector3\<class_Vector3\>\`)
:ref:\`🔗\<class_PhysicsServer3DRenderingServerHandler_method_set_vertex\>\`

Sets the position for the :ref:\`SoftBody3D\<class_SoftBody3D\>\` vertex
at the index specified by `vertex_id`{.docutils .literal}.
:::
:::::
::::::
