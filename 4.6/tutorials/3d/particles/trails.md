:::::::::::::::: {#d-particle-trails .document}
[]{#doc-3d-particles-trails}

# 3D Particle trails {#d-particle-trails .title}

::: {.admonition .note}
Note

Particle trails are only supported in the Forward+ and Mobile renderers,
not Compatibility.
:::

::: figure
![Particle trails](../tutorials/img/particle_trails.webp)
:::

::: {.figure .align-right}
![Particle trail params](../tutorials/img/particle_trail_params.webp)

Setting up particle trails
:::

Godot provides several types of trails you can add to a particle system.
Before you can work with trails, you need to set up a couple of
parameters first. Create a new particle system and assign a process
material :ref:\`as described before
\<doc_creating_3d_particle_system\>\`. In the `Trails`{.docutils
.literal} group of the particle system, check the box next to
`Enabled`{.docutils .literal} and increase the emission duration by
setting `Lifetime`{.docutils .literal} to something like `0.8`{.docutils
.literal}. On the process material, set `Direction`{.docutils .literal}
to `(X=0,Y=1.0,Z=0)`{.docutils .literal} and
`Initial Velocity`{.docutils .literal} to `10.0`{.docutils .literal} for
both `Min`{.docutils .literal} and `Max`{.docutils .literal}.

The only thing that\'s still missing is a mesh for the draw pass. The
type of mesh that you set here controls what kind of particle trail you
will end up with.

::::::: {#ribbon-trails .section}
# Ribbon trails

::: {.figure .align-right}
![Particle ribbon](../tutorials/img/particle_ribbon_mesh.webp)

Important ribbon mesh parameters
:::

The simplest type of particle trail is the ribbon trail. Navigate to the
`Draw Passes`{.docutils .literal} section and select
`New RibbonTrailMesh`{.docutils .literal} from the options for
`Pass 1`{.docutils .literal}. A :ref:\`RibbonTrailMesh
\<class_RibbonTrailMesh\>\` is a simple quad that is divided into
sections and then stretched and repeated along those sections.

Assign a new :ref:\`Standard Material \<doc_standard_material_3d\>\` to
the `Material`{.docutils .literal} property and enable
`Use Particle Trails`{.docutils .literal} in the `Transform`{.docutils
.literal} property group. The particles should now be emitting in
trails.

You have two options for the ribbon mesh `Shape`{.docutils .literal}
parameter. `Cross`{.docutils .literal} creates two perpendicular quads,
making the particle trail a little more three-dimensional. This really
only makes sense if you don\'t draw the trails in
`Particle Billboard`{.docutils .literal} mode and helps when looking at
the particles from different angles. The `Flat`{.docutils .literal}
option limits the mesh to a single quad and works best with billboard
particles.

The `Size`{.docutils .literal} parameter controls the trail\'s width.
Use it to make trails wider or more narrow.

`Sections`{.docutils .literal}, `Section Length`{.docutils .literal} and
`Section Segments`{.docutils .literal} all work together to control how
smooth the particle trail looks. When a particle trail does not travel
in a straight line, the more sections it has the smoother it looks as it
bends and swirls. `Section Length`{.docutils .literal} controls the
length of each section. Multiply this value by the number of sections to
know the trail\'s total length.

::: figure
![Particle ribbon sections](../tutorials/img/particle_ribbon_sections.webp)

3 sections, 1m section length (left) vs. 12 sections, 0.25m section
length (right). Notice how the total length of the trails stays the
same.
:::

The `Section Segments`{.docutils .literal} parameter further subdivides
each section into segments. It has no effect on the smoothness of the
trail\'s sections, though. Instead, it controls the smoothness of the
particle trail\'s overall shape. The `Curve`{.docutils .literal}
property defines this shape. Click the box next to `Curve`{.docutils
.literal} and assign or create a new curve. The trail will be shaped
just like the curve with the curve\'s value at `0.0`{.docutils .literal}
at the trail\'s head and the curve\'s value at `1.0`{.docutils .literal}
at the trail\'s tail.

::: figure
![Particle ribbon curves](../tutorials/img/particle_ribbon_curve.webp)

Particle trails shaped by different curves. The trails move from left to
right.
:::

Depending on the complexity of the curve, the particle trail\'s shape
will not look very smooth when the number of sections is low. This is
where the `Section Segments`{.docutils .literal} property comes in.
Increasing the amount of section segments adds more vertices to the
trail\'s sides so that it can follow the curve more closely.

::: figure
![Particle ribbon segments](../tutorials/img/particle_ribbon_segments.webp)

Particle trail shape smoothness: 1 segment per section (top), 12
segments per section (bottom)
:::
:::::::

::::::: {#tube-trails .section}
# Tube trails

Tube trails share a lot of their properties with ribbon trails. The big
difference between them is that tube trails emit cylindrical meshes
instead of quads.

::: figure
![Particle tube trails](../tutorials/img/particle_tube.webp)

Tube trails emit cylindrical particles
:::

To create a tube trail, navigate to the `Draw Passes`{.docutils
.literal} section and select `New TubeTrailMesh`{.docutils .literal}
from the options for `Pass 1`{.docutils .literal}. A
:ref:\`TubeTrailMesh \<class_TubeTrailMesh\>\` is a cylinder that is
divided into sections and then stretched and repeated along those
sections. Assign a new :ref:\`Standard Material
\<doc_standard_material_3d\>\` to the `Material`{.docutils .literal}
property and enable `Use Particle Trails`{.docutils .literal} in the
`Transform`{.docutils .literal} property group. The particles should now
be emitting in long, cylindrical trails.

::: {.figure .align-right}
![Particle tube](../tutorials/img/particle_tube_mesh.webp)

Important tube mesh parameters
:::

The `Radius`{.docutils .literal} and `Radial Steps`{.docutils .literal}
properties are to tube trails what `Size`{.docutils .literal} is to
ribbon trails. `Radius`{.docutils .literal} defines the radius of the
tube and increases or decreases its overall size.
`Radial Steps`{.docutils .literal} controls the number of sides around
the tube\'s circumference. A higher value increases the resolution of
the tube\'s cap.

`Sections`{.docutils .literal} and `Section Length`{.docutils .literal}
work the same for tube trails and ribbon trails. They control how smooth
the tube trail looks when it is bending and twisting instead of moving
in a straight line. Increasing the number of sections will make it look
smoother. Change the `Section Length`{.docutils .literal} property to
change the length of each section and with it the total length of the
trail. `Section Rings`{.docutils .literal} is the tube equivalent of the
`Section Segments`{.docutils .literal} property for ribbons. It
subdivides the sections and adds more geometry to the tube to better fit
the custom shape defined in the `Curve`{.docutils .literal} property.

You can shape tube trails with curves, just as you can with ribbon
trails. Click the box next to the `Curve`{.docutils .literal} property
and assign or create a new curve. The trail will be shaped like the
curve with the curve\'s value at `0.0`{.docutils .literal} at the
trail\'s head and the curve\'s value at `1.0`{.docutils .literal} at the
trail\'s tail.

::: figure
![Particle tubes](../tutorials/img/particle_tube_curve.webp)

Particle tube trails with a custom curve shape: 4 radial steps, 3
sections, 1 section ring (left), 12 radial steps, 9 sections, 3 section
rings (right)
:::

An important property you might want to set is
`Transform Align`{.docutils .literal} in the particle system\'s
`Drawing`{.docutils .literal} group. If you leave it as is, the tubes
will not preserve volume; they flatten out as they move because their
Y-axis keeps pointing up even as they change direction. This can cause a
lot of rendering artifacts. Set the property to
`Y to Velocity`{.docutils .literal} instead and each particle trail
keeps its Y-axis aligned along the direction of its movement.

::: figure
![Particle tubes aligned](../tutorials/img/particle_tube_align.webp)

Particle tube trails without alignment (left) and with Y-axis aligned to
velocity (right)
:::
:::::::
::::::::::::::::
