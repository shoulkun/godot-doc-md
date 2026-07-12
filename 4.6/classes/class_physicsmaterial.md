::::::: document
  ------------- ------
  github_url:   hide
  ------------- ------

:::::: {#physicsmaterial .section}
[]{#class-physicsmaterial}

# PhysicsMaterial

**Inherits:** :ref:\`Resource\<class_Resource\>\` **\<**
:ref:\`RefCounted\<class_RefCounted\>\` **\<**
:ref:\`Object\<class_Object\>\`

Holds physics-related properties of a surface, namely its roughness and
bounciness.

::: {#description .classref-introduction-group .section}
## Description

Holds physics-related properties of a surface, namely its roughness and
bounciness. This class is used to apply these properties to a physics
body.
:::

::: {#properties .classref-reftable-group .section}
## Properties

  ------------------------------- ---------------------------------------------------------------- -----------------------------
  :ref:\`bool\<class_bool\>\`     :ref:\`absorbent\<class_PhysicsMaterial_property_absorbent\>\`   `false`{.docutils .literal}
  :ref:\`float\<class_float\>\`   :ref:\`bounce\<class_PhysicsMaterial_property_bounce\>\`         `0.0`{.docutils .literal}
  :ref:\`float\<class_float\>\`   :ref:\`friction\<class_PhysicsMaterial_property_friction\>\`     `1.0`{.docutils .literal}
  :ref:\`bool\<class_bool\>\`     :ref:\`rough\<class_PhysicsMaterial_property_rough\>\`           `false`{.docutils .literal}
  ------------------------------- ---------------------------------------------------------------- -----------------------------
:::

------------------------------------------------------------------------

::: {#property-descriptions .classref-descriptions-group .section}
## Property Descriptions

:ref:\`bool\<class_bool\>\` **absorbent** = `false`{.docutils .literal}
:ref:\`🔗\<class_PhysicsMaterial_property_absorbent\>\`

- \|void\| **set_absorbent**(value: :ref:\`bool\<class_bool\>\`)
- :ref:\`bool\<class_bool\>\` **is_absorbent**()

If `true`{.docutils .literal}, subtracts the bounciness from the
colliding object\'s bounciness instead of adding it.

------------------------------------------------------------------------

:ref:\`float\<class_float\>\` **bounce** = `0.0`{.docutils .literal}
:ref:\`🔗\<class_PhysicsMaterial_property_bounce\>\`

- \|void\| **set_bounce**(value: :ref:\`float\<class_float\>\`)
- :ref:\`float\<class_float\>\` **get_bounce**()

The body\'s bounciness. Values range from `0`{.docutils .literal} (no
bounce) to `1`{.docutils .literal} (full bounciness).

**Note:** Even with
:ref:\`bounce\<class_PhysicsMaterial_property_bounce\>\` set to
`1.0`{.docutils .literal}, some energy will be lost over time due to
linear and angular damping. To have a physics body that preserves all
its energy over time, set
:ref:\`bounce\<class_PhysicsMaterial_property_bounce\>\` to
`1.0`{.docutils .literal}, the body\'s linear damp mode to **Replace**
(if applicable), its linear damp to `0.0`{.docutils .literal}, its
angular damp mode to **Replace** (if applicable), and its angular damp
to `0.0`{.docutils .literal}.

------------------------------------------------------------------------

:ref:\`float\<class_float\>\` **friction** = `1.0`{.docutils .literal}
:ref:\`🔗\<class_PhysicsMaterial_property_friction\>\`

- \|void\| **set_friction**(value: :ref:\`float\<class_float\>\`)
- :ref:\`float\<class_float\>\` **get_friction**()

The body\'s friction. Values range from `0`{.docutils .literal}
(frictionless) to `1`{.docutils .literal} (maximum friction).

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **rough** = `false`{.docutils .literal}
:ref:\`🔗\<class_PhysicsMaterial_property_rough\>\`

- \|void\| **set_rough**(value: :ref:\`bool\<class_bool\>\`)
- :ref:\`bool\<class_bool\>\` **is_rough**()

If `true`{.docutils .literal}, the physics engine will use the friction
of the object marked as \"rough\" when two objects collide. If
`false`{.docutils .literal}, the physics engine will use the lowest
friction of all colliding objects instead. If `true`{.docutils .literal}
for both colliding objects, the physics engine will use the highest
friction.
:::
::::::
:::::::
