::::::::::::::::::::::::::: {#using-the-objectdb-profiler .document}
[]{#doc-objectdb-profiler}

# Using the ObjectDB profiler {#using-the-objectdb-profiler .title}

Since Godot 4.6, there is a new **ObjectDB Profiler** tab in the
Debugger bottom panel. This profiler allows you to take snapshots of the
current state of the ObjectDB, which is the database that contains all
the :ref:\`class_object\`-derived classes currently allocated in memory.
This is useful for identifying memory leaks and understanding the memory
usage of your project.

Additionally, this tool is able to visualize differences between two
snapshots. This can be used to identify improvements or regressions in
memory usage after making changes to your project. Reducing memory usage
can lead to better performance, even in cases where memory is not a
bottleneck. By reducing memory usage, you can perform fewer allocations,
which can be a costly operation, especially if performed in large
amounts during gameplay.

::: {.admonition .warning}
Warning

The ObjectDB profiler does **not** track every bit of memory used by the
engine or by external libraries. Native engine classes that are not
exposed to the scripting API will not appear in snapshots.

Consider using external memory profiling tools if you need access to
this information.
:::

::::::::::::::::::::::::: {#usage .section}
# Usage

Open the ObjectDB Profiler tab in the :menu:\`Debugger\` bottom panel.
You will land on the summary page with no snapshots taken yet.

::: {.figure .align-center}
![ObjectDB profiler summary with no snapshots
taken](../tutorials/img/objectdb_profiler_summary_no_snapshots.webp)

ObjectDB profiler summary with no snapshots taken
:::

Run the project, then get to a point where you\'d like to take a
snapshot (for example, after loading a level). Click :button:\`Take
ObjectDB Snapshot\` to take a snapshot at the current point in time. If
the button appears grayed out, make sure the project is running first.

::: {.figure .align-center}
![ObjectDB profiler summary with one snapshot
taken](../tutorials/img/objectdb_profiler_summary_snapshot.webp)

ObjectDB profiler summary with one snapshot taken
:::

You can take multiple snapshots during a single run of the project.
Also, you can right-click a snapshot in the snapshot list to rename it,
show it in the file manager, or delete it.

::: {.admonition .tip}
Tip

It\'s a good idea to rename snapshots after taking them to give them
descriptive names (e.g., `before_optimization`{.docutils .literal},
`after_optimization`{.docutils .literal}). Regardless of the name, the
date at which the snapshot was taken remains saved in the snapshot file
itself.

Snapshot files have a `.odb_snapshot`{.docutils .literal} extension and
are located in [`user://objectdb_snapshots/`{.docutils .literal}](.pre)
(see :ref:\`Data paths
\<doc_data_paths_accessing_persistent_user_data\>\` details). These can
safely be copied across devices, as they\'re platform-independent.
:::

::::: {#viewing-differences-between-snapshots .section}
## Viewing differences between snapshots

After taking at least two snapshots, the :menu:\`Diff Against\` dropdown
becomes available. Here, you can select another snapshot to compare the
currently selected snapshot with.

::: {.figure .align-center}
![Diff Against dropdown in the bottom-left corner of the ObjectDB
profiler](../tutorials/img/objectdb_profiler_summary_diff_against.webp)

Diff Against dropdown in the bottom-left corner of the ObjectDB profiler
:::

The summary page will then show the differences between the two
snapshots:

::: {.figure .align-center}
![Two snapshots being compared in the Summary
tab](../tutorials/img/objectdb_profiler_summary_snapshot_diff.webp)

Two snapshots being compared in the Summary tab
:::

This also applies to every other tab in the ObjectDB profiler, which
will show the differences between the two snapshots in additional
columns.
:::::

::::::: {#classes .section}
## Classes

In the Classes tab, you can view how many instances of each class have
been created at the moment the snapshot was taken:

::: {.figure .align-center}
![One snapshots being viewed in the Classes
tab](../tutorials/img/objectdb_profiler_classes.webp)

One snapshots being viewed in the Classes tab
:::

When in diff mode, it will show the class instance count for the
currently selected snapshot (column A) and the snapshot that is being
diffed against (column B). It will also show the difference in instance
count in the column Delta.

::: {.figure .align-center}
![Two snapshots being compared in the Classes tab. Here, column A is
\`\`second_session\`\`, column B is
\`\`first_session\`\`](../tutorials/img/objectdb_profiler_classes_diff.webp)

Two snapshots being compared in the Classes tab. Here, column A is
`second_session`{.docutils .literal}, column B is
`first_session`{.docutils .literal}
:::

You can click on a class in the list on the right to view it in the
inspector.

::: {.figure .align-center}
![A selected class instance being viewed in the
inspector](../tutorials/img/objectdb_profiler_classes_inspector.webp)

A selected class instance being viewed in the inspector
:::

::: {.admonition .tip}
Tip

Previewing instances in the inspector is also available in other tabs
(Nodes, Objects, and RefCounted).
:::
:::::::

::::: {#objects .section}
## Objects

The Objects tab is similar, but differs in the way it presents data.
Here, every instance is listed in a linear fashion, instead of grouping
them by class. When selecting an object, you will see a list of other
objects it references on the right (:menu:\`Outbound References\`), as
well as a list of objects it\'s being referenced by (:menu:\`Inbound
References\`).

This allows you to view objects either in a \"top-down\" manner (viewing
what objects a given object references) or in a \"bottom-up\" manner
(viewing what objects reference a given object).

::: {.figure .align-center}
![The Objects tab being used to view objects in a \"top-down\"
manner](../tutorials/img/objectdb_profiler_objects_top_down.webp)

The Objects tab being used to view objects in a \"top-down\" manner
:::

In the above image, clicking the `default_font`{.docutils .literal}
object in the list will switch the view to the perspective of that
object. This object is being referenced by a lot of other objects as
well, which effectively switches to a \"bottom-up\" perspective.

::: {.figure .align-center}
![The Objects tab being used to view objects in a \"bottom-up\"
manner](../tutorials/img/objectdb_profiler_objects_bottom_up.webp)

The Objects tab being used to view objects in a \"bottom-up\" manner
:::
:::::

::::::: {#nodes .section}
## Nodes

Next, the Nodes tab shows the scene tree at the time the snapshot was
taken.

::: {.figure .align-center}
![The Nodes tab being used to view the scene
tree](../tutorials/img/objectdb_profiler_nodes.webp)

The Nodes tab being used to view the scene tree
:::

This tab is particularly interesting in diff view, since it supports
showing the difference between the two snapshots in a more visual
manner. When :button:\`Combined Diff\` is unchecked, you can see the
differences side by side.

::: {.figure .align-center}
![Separate diff view in the Nodes
tab](../tutorials/img/objectdb_profiler_nodes_diff_separate.webp)

Separate diff view in the Nodes tab
:::

When :button:\`Combined Diff\` is checked, you can see the differences
merged into a single tree, with added nodes highlighted in green and
removed nodes highlighted in red.

::: {.figure .align-center}
![Combined diff view in the Nodes
tab](../tutorials/img/objectdb_profiler_nodes_diff_combined.webp)

Combined diff view in the Nodes tab
:::

Additionally, you can view a list of orphan nodes (nodes that are not
attached to the scene tree root) at the end of the tree view. You can
view it more easily by collapsing the root node, since these are listed
outside the main scene tree.

::: {.figure .align-center}
![Orphan nodes at the end of the nodes tree in the ObjectDB
profiler](../tutorials/img/objectdb_profiler_nodes_orphan.webp)

Orphan nodes at the end of the nodes tree in the ObjectDB profiler
:::
:::::::

::::: {#refcounted .section}
## RefCounted

The last tab is the RefCounted tab. This tab is similar to the Objects
tab, but it shows the reference counts of
:ref:\`class_refcounted\`-derived classes directly in the table. The
table has four columns:

- **Native Refs:** The number of native engine references to the object.
- **ObjectDB Refs:** The number of ObjectDB references to the object.
- **Total Refs:** The sum of native references and ObjectDB references.
- **ObjectDB Cycles:** The number of circular references detected.

When in diff view, snapshot B is always listed *above* snapshot A if a
RefCounted instance exists in both snapshots.

The list on the right shows details on the selected instance, including
a list of references and whether these are duplicates.

::: {.figure .align-center}
![The RefCounted tab being used to view RefCounted
instances](../tutorials/img/objectdb_profiler_refcounted.webp)

The RefCounted tab being used to view RefCounted instances
:::

::: {.admonition .note}
Note

The RefCounted tab does **not** list objects that derive directly from
:ref:\`class_object\`, as these don\'t use reference counting.
:::
:::::
:::::::::::::::::::::::::
:::::::::::::::::::::::::::
