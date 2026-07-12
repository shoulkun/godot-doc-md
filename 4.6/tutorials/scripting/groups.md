::::::: {#groups .document}
[]{#doc-groups}

# Groups {#groups .title}

Groups in Godot work like tags in other software. You can add a node to
as many groups as you want. Then, in code, you can use the SceneTree to:

- Get a list of nodes in a group.
- Call a method on all nodes in a group.
- Send a notification to all nodes in a group.

This is a useful feature to organize large scenes and decouple code.

:::::: {#managing-groups .section}
# Managing groups

Groups are created by adding a node to a new group name, and likewise
they are removed by removing all nodes from a given group.

There are two ways to add/remove nodes to groups:

- During design, by using the Node dock in the editor, or the Global
  Groups in project settings.
- During execution, by calling :ref:\`Node.add_to_group()
  \<class_Node_method_add_to_group\>\` or
  :ref:\`Node.remove_from_group()
  \<class_Node_method_remove_from_group\>\`.

:::: {#using-the-node-dock .section}
## Using the Node dock

You can create new groups using the Groups tab in the Node dock.

![](../tutorials/img/groups_node_tab.webp)

Select a node in the Scene dock then click the add button with the +
symbol.

![](../tutorials/img/groups_add_new_group_button.webp)

You should now see the Create New Group modal appear. Write the group
name in the field.

You can optionally mark the option \"Global\", which will make the group
visible project-wide, and able to be reused in any project scene. This
will also allow you to give it a description.

When done, press Ok to create it.

![](../tutorials/img/groups_add_new_group_modal.webp)

You should see the new groups appear in the Groups tab under Scene
Groups if the Global option was unmarked, or under Global Groups if that
option was marked.

A selected Node from the Scene dock can be added into groups by marking
the checkbox on the left side of the groups in the Groups dock. The node
you had selected when creating a new group will be automatically
checked.

![](../tutorials/img/groups_node_tab_with_created_groups.webp)

All groups present in the project that were marked as Global, created
from any scene, will be visible under Global Groups.

Any other group derived from nodes in the current scene will appear
under Scene Groups.

::: {.admonition .warning}
Warning

The same underlying logic is used for both Global and Scene groups.
Groups with the same name are considered one and the same. This feature
is purely organizational.
:::

![](../tutorials/img/groups_node_tab_with_multiple_types_of_groups.webp)

You can manage Global Groups in the Global Groups dock, inside Project
Settings. There, you will be able to add new global groups, or change
existing groups\' names and descriptions.

![](../tutorials/img/groups_global_groups_settings.webp)
::::

::: {#using-code .section}
## Using code

You can also manage groups from scripts. The following code adds the
node to which you attach the script to the `guards`{.docutils .literal}
group as soon as it enters the scene tree.

Imagine you\'re creating an infiltration game. When an enemy spots the
player, you want all guards and robots to be on alert.

In the fictional example below, we use
`SceneTree.call_group()`{.docutils .literal} to alert all enemies that
the player was spotted.

The above code calls the function `enter_alert_mode`{.docutils .literal}
on every member of the group `guards`{.docutils .literal}.

To get the full list of nodes in the `guards`{.docutils .literal} group
as an array, you can call :ref:\`SceneTree.get_nodes_in_group()
\<class_SceneTree_method_get_nodes_in_group\>\`:

The :ref:\`SceneTree \<class_SceneTree\>\` class provides many more
useful methods to interact with scenes, their node hierarchy, and
groups. It allows you to switch scenes easily or reload them, quit the
game or pause and unpause it. It also provides useful signals.
:::
::::::
:::::::
