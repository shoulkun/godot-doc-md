::::::::::::: document
  ------------- ------
  github_url:   hide
  ------------- ------

:::::::::::: {#nodepath .section}
[]{#class-nodepath}

# NodePath

A pre-parsed scene tree path.

:::: {#description .classref-introduction-group .section}
## Description

The **NodePath** built-in :ref:\`Variant\<class_Variant\>\` type
represents a path to a node or property in a hierarchy of nodes. It is
designed to be efficiently passed into many built-in methods (such as
:ref:\`Node.get_node()\<class_Node_method_get_node\>\`,
:ref:\`Object.set_indexed()\<class_Object_method_set_indexed\>\`,
:ref:\`Tween.tween_property()\<class_Tween_method_tween_property\>\`,
etc.) without a hard dependence on the node or property they point to.

A node path is represented as a :ref:\`String\<class_String\>\` composed
of slash-separated (`/`{.docutils .literal}) node names and
colon-separated (`:`{.docutils .literal}) property names (also called
\"subnames\"). Similar to a filesystem path, [`".."`{.docutils
.literal}](.pre) and `"."`{.docutils .literal} are special node names.
They refer to the parent node and the current node, respectively.

The following examples are paths relative to the current node:

``` literal-block

^"A"     # Points to the direct child A.
^"A/B"   # Points to A's child B.
^"."     # Points to the current node.
^".."    # Points to the parent node.
^"../C"  # Points to the sibling node C.
^"../.." # Points to the grandparent node.
```

A leading slash means the path is absolute, and begins from the
:ref:\`SceneTree\<class_SceneTree\>\`:

``` literal-block

^"/root"            # Points to the SceneTree's root Window.
^"/root/Title"      # May point to the main scene's root node named "Title".
^"/root/Global"     # May point to an autoloaded node or scene named "Global".
```

Despite their name, node paths may also point to a property:

``` literal-block

^":position"           # Points to this object's position.
^":position:x"         # Points to this object's position in the x axis.
^"Camera3D:rotation:y" # Points to the child Camera3D and its y rotation.
^"/root:size:x"        # Points to the root Window and its width.
```

In some situations, it\'s possible to omit the leading `:`{.docutils
.literal} when pointing to an object\'s property. As an example, this is
the case with
:ref:\`Object.set_indexed()\<class_Object_method_set_indexed\>\` and
:ref:\`Tween.tween_property()\<class_Tween_method_tween_property\>\`, as
those methods call
:ref:\`get_as_property_path()\<class_NodePath_method_get_as_property_path\>\`
under the hood. However, it\'s generally recommended to keep the
`:`{.docutils .literal} prefix.

Node paths cannot check whether they are valid and may point to nodes or
properties that do not exist. Their meaning depends entirely on the
context in which they\'re used.

You usually do not have to worry about the **NodePath** type, as strings
are automatically converted to the type when necessary. There are still
times when defining node paths is useful. For example, exported
**NodePath** properties allow you to easily select any node within the
currently edited scene. They are also automatically updated when moving,
renaming or deleting nodes in the scene tree editor. See also
:ref:\`@GDScript.@export_node_path\<class_@GDScript_annotation_@export_node_path\>\`.

See also :ref:\`StringName\<class_StringName\>\`, which is a similar
type designed for optimized strings.

**Note:** In a boolean context, a **NodePath** will evaluate to
`false`{.docutils .literal} if it is empty ([`NodePath("")`{.docutils
.literal}](.pre)). Otherwise, a **NodePath** will always evaluate to
`true`{.docutils .literal}.

::: {.admonition .note}
Note

There are notable differences when using this API with C#. See
:ref:\`doc_c_sharp_differences\` for more information.
:::
::::

::: {#tutorials .classref-introduction-group .section}
## Tutorials

- [2D Role Playing Game (RPG)
  Demo](https://godotengine.org/asset-library/asset/2729){.reference
  .external}
:::

::: {#constructors .classref-reftable-group .section}
## Constructors

  ------------------------------------- -----------------------------------------------------------------------------------------------------
  :ref:\`NodePath\<class_NodePath\>\`   :ref:\`NodePath\<class_NodePath_constructor_NodePath\>\`()
  :ref:\`NodePath\<class_NodePath\>\`   :ref:\`NodePath\<class_NodePath_constructor_NodePath\>\`(from: :ref:\`NodePath\<class_NodePath\>\`)
  :ref:\`NodePath\<class_NodePath\>\`   :ref:\`NodePath\<class_NodePath_constructor_NodePath\>\`(from: :ref:\`String\<class_String\>\`)
  ------------------------------------- -----------------------------------------------------------------------------------------------------
:::

::: {#methods .classref-reftable-group .section}
## Methods

  ----------------------------------------- ----------------------------------------------------------------------------------------------------------------------------------------
  :ref:\`NodePath\<class_NodePath\>\`       :ref:\`get_as_property_path\<class_NodePath_method_get_as_property_path\>\`() \|const\|
  :ref:\`StringName\<class_StringName\>\`   :ref:\`get_concatenated_names\<class_NodePath_method_get_concatenated_names\>\`() \|const\|
  :ref:\`StringName\<class_StringName\>\`   :ref:\`get_concatenated_subnames\<class_NodePath_method_get_concatenated_subnames\>\`() \|const\|
  :ref:\`StringName\<class_StringName\>\`   :ref:\`get_name\<class_NodePath_method_get_name\>\`(idx: :ref:\`int\<class_int\>\`) \|const\|
  :ref:\`int\<class_int\>\`                 :ref:\`get_name_count\<class_NodePath_method_get_name_count\>\`() \|const\|
  :ref:\`StringName\<class_StringName\>\`   :ref:\`get_subname\<class_NodePath_method_get_subname\>\`(idx: :ref:\`int\<class_int\>\`) \|const\|
  :ref:\`int\<class_int\>\`                 :ref:\`get_subname_count\<class_NodePath_method_get_subname_count\>\`() \|const\|
  :ref:\`int\<class_int\>\`                 :ref:\`hash\<class_NodePath_method_hash\>\`() \|const\|
  :ref:\`bool\<class_bool\>\`               :ref:\`is_absolute\<class_NodePath_method_is_absolute\>\`() \|const\|
  :ref:\`bool\<class_bool\>\`               :ref:\`is_empty\<class_NodePath_method_is_empty\>\`() \|const\|
  :ref:\`NodePath\<class_NodePath\>\`       :ref:\`slice\<class_NodePath_method_slice\>\`(begin: :ref:\`int\<class_int\>\`, end: :ref:\`int\<class_int\>\` = 2147483647) \|const\|
  ----------------------------------------- ----------------------------------------------------------------------------------------------------------------------------------------
:::

::: {#operators .classref-reftable-group .section}
## Operators

  ----------------------------- ----------------------------------------------------------------------------------------------------------
  :ref:\`bool\<class_bool\>\`   :ref:\`operator !=\<class_NodePath_operator_neq_NodePath\>\`(right: :ref:\`NodePath\<class_NodePath\>\`)
  :ref:\`bool\<class_bool\>\`   :ref:\`operator ==\<class_NodePath_operator_eq_NodePath\>\`(right: :ref:\`NodePath\<class_NodePath\>\`)
  ----------------------------- ----------------------------------------------------------------------------------------------------------
:::

------------------------------------------------------------------------

::: {#constructor-descriptions .classref-descriptions-group .section}
## Constructor Descriptions

:ref:\`NodePath\<class_NodePath\>\` **NodePath**()
:ref:\`🔗\<class_NodePath_constructor_NodePath\>\`

Constructs an empty **NodePath**.

------------------------------------------------------------------------

:ref:\`NodePath\<class_NodePath\>\` **NodePath**(from:
:ref:\`NodePath\<class_NodePath\>\`)

Constructs a **NodePath** as a copy of the given **NodePath**.

------------------------------------------------------------------------

:ref:\`NodePath\<class_NodePath\>\` **NodePath**(from:
:ref:\`String\<class_String\>\`)

Constructs a **NodePath** from a :ref:\`String\<class_String\>\`. The
created path is absolute if prefixed with a slash (see
:ref:\`is_absolute()\<class_NodePath_method_is_absolute\>\`).

The \"subnames\" optionally included after the path to the target node
can point to properties, and can also be nested.

The following strings can be valid node paths:

``` literal-block

# Points to the Sprite2D node.
"Level/RigidBody2D/Sprite2D"

# Points to the Sprite2D node and its "texture" resource.
# get_node() would retrieve the Sprite2D, while get_node_and_resource()
# would retrieve both the Sprite2D node and the "texture" resource.
"Level/RigidBody2D/Sprite2D:texture"

# Points to the Sprite2D node and its "position" property.
"Level/RigidBody2D/Sprite2D:position"

# Points to the Sprite2D node and the "x" component of its "position" property.
"Level/RigidBody2D/Sprite2D:position:x"

# Points to the RigidBody2D node as an absolute path beginning from the SceneTree.
"/root/Level/RigidBody2D"
```

**Note:** In GDScript, it\'s also possible to convert a constant string
into a node path by prefixing it with `^`{.docutils .literal}.
`^"path/to/node"`{.docutils .literal} is equivalent to
[`NodePath("path/to/node")`{.docutils .literal}](.pre).
:::

------------------------------------------------------------------------

::: {#method-descriptions .classref-descriptions-group .section}
## Method Descriptions

:ref:\`NodePath\<class_NodePath\>\` **get_as_property_path**() \|const\|
:ref:\`🔗\<class_NodePath_method_get_as_property_path\>\`

Returns a copy of this node path with a colon character (`:`{.docutils
.literal}) prefixed, transforming it to a pure property path with no
node names (relative to the current node).

------------------------------------------------------------------------

:ref:\`StringName\<class_StringName\>\` **get_concatenated_names**()
\|const\| :ref:\`🔗\<class_NodePath_method_get_concatenated_names\>\`

Returns all node names concatenated with a slash character
(`/`{.docutils .literal}) as a single
:ref:\`StringName\<class_StringName\>\`.

------------------------------------------------------------------------

:ref:\`StringName\<class_StringName\>\` **get_concatenated_subnames**()
\|const\| :ref:\`🔗\<class_NodePath_method_get_concatenated_subnames\>\`

Returns all property subnames concatenated with a colon character
(`:`{.docutils .literal}) as a single
:ref:\`StringName\<class_StringName\>\`.

------------------------------------------------------------------------

:ref:\`StringName\<class_StringName\>\` **get_name**(idx:
:ref:\`int\<class_int\>\`) \|const\|
:ref:\`🔗\<class_NodePath_method_get_name\>\`

Returns the node name indicated by `idx`{.docutils .literal}, starting
from 0. If `idx`{.docutils .literal} is out of bounds, an error is
generated. See also
:ref:\`get_subname_count()\<class_NodePath_method_get_subname_count\>\`
and :ref:\`get_name_count()\<class_NodePath_method_get_name_count\>\`.

------------------------------------------------------------------------

:ref:\`int\<class_int\>\` **get_name_count**() \|const\|
:ref:\`🔗\<class_NodePath_method_get_name_count\>\`

Returns the number of node names in the path. Property subnames are not
included.

For example, [`"../RigidBody2D/Sprite2D:texture"`{.docutils
.literal}](.pre) contains 3 node names.

------------------------------------------------------------------------

:ref:\`StringName\<class_StringName\>\` **get_subname**(idx:
:ref:\`int\<class_int\>\`) \|const\|
:ref:\`🔗\<class_NodePath_method_get_subname\>\`

Returns the property name indicated by `idx`{.docutils .literal},
starting from 0. If `idx`{.docutils .literal} is out of bounds, an error
is generated. See also
:ref:\`get_subname_count()\<class_NodePath_method_get_subname_count\>\`.

------------------------------------------------------------------------

:ref:\`int\<class_int\>\` **get_subname_count**() \|const\|
:ref:\`🔗\<class_NodePath_method_get_subname_count\>\`

Returns the number of property names (\"subnames\") in the path. Each
subname in the node path is listed after a colon character
(`:`{.docutils .literal}).

For example,
`"Level/RigidBody2D/Sprite2D:texture:resource_name"`{.docutils .literal}
contains 2 subnames.

------------------------------------------------------------------------

:ref:\`int\<class_int\>\` **hash**() \|const\|
:ref:\`🔗\<class_NodePath_method_hash\>\`

Returns the 32-bit hash value representing the node path\'s contents.

**Note:** Node paths with equal hash values are *not* guaranteed to be
the same, as a result of hash collisions. Node paths with different hash
values are guaranteed to be different.

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **is_absolute**() \|const\|
:ref:\`🔗\<class_NodePath_method_is_absolute\>\`

Returns `true`{.docutils .literal} if the node path is absolute. Unlike
a relative path, an absolute path is represented by a leading slash
character (`/`{.docutils .literal}) and always begins from the
:ref:\`SceneTree\<class_SceneTree\>\`. It can be used to reliably access
nodes from the root node (e.g. `"/root/Global"`{.docutils .literal} if
an autoload named \"Global\" exists).

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **is_empty**() \|const\|
:ref:\`🔗\<class_NodePath_method_is_empty\>\`

Returns `true`{.docutils .literal} if the node path has been constructed
from an empty :ref:\`String\<class_String\>\` (`""`{.docutils
.literal}).

------------------------------------------------------------------------

:ref:\`NodePath\<class_NodePath\>\` **slice**(begin:
:ref:\`int\<class_int\>\`, end: :ref:\`int\<class_int\>\` = 2147483647)
\|const\| :ref:\`🔗\<class_NodePath_method_slice\>\`

Returns the slice of the **NodePath**, from `begin`{.docutils .literal}
(inclusive) to `end`{.docutils .literal} (exclusive), as a new
**NodePath**.

The absolute value of `begin`{.docutils .literal} and `end`{.docutils
.literal} will be clamped to the sum of
:ref:\`get_name_count()\<class_NodePath_method_get_name_count\>\` and
:ref:\`get_subname_count()\<class_NodePath_method_get_subname_count\>\`,
so the default value for `end`{.docutils .literal} makes it slice to the
end of the **NodePath** by default (i.e. `path.slice(1)`{.docutils
.literal} is a shorthand for
`path.slice(1, path.get_name_count() + `{.docutils
.literal}[`path.get_subname_count())`{.docutils .literal}](.pre)).

If either `begin`{.docutils .literal} or `end`{.docutils .literal} are
negative, they will be relative to the end of the **NodePath** (i.e.
`path.slice(0, `{.docutils .literal}[`-2)`{.docutils .literal}](.pre) is
a shorthand for
`path.slice(0, path.get_name_count() + path.get_subname_count() - 2)`{.docutils
.literal}).
:::

------------------------------------------------------------------------

::: {#operator-descriptions .classref-descriptions-group .section}
## Operator Descriptions

:ref:\`bool\<class_bool\>\` **operator !=**(right:
:ref:\`NodePath\<class_NodePath\>\`)
:ref:\`🔗\<class_NodePath_operator_neq_NodePath\>\`

Returns `true`{.docutils .literal} if two node paths are not equal.

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **operator ==**(right:
:ref:\`NodePath\<class_NodePath\>\`)
:ref:\`🔗\<class_NodePath_operator_eq_NodePath\>\`

Returns `true`{.docutils .literal} if two node paths are equal, that is,
they are composed of the same node names and subnames in the same order.
:::
::::::::::::
:::::::::::::
