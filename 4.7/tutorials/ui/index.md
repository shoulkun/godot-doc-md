allow_comments
:   False

# User interface (UI) {#doc_user_interface}

In this section of the tutorial, we explain the basics of creating a graphical user interface (GUI) in Godot.

## UI building blocks

Like everything else in Godot, the user interface is built using nodes, specifically [Control](#class_Control) nodes. There are many different types of controls which are useful for creating specific types of GUIs. For simplicity, we can separate them into two groups: content and layout.

Typical content controls include:

- [Buttons](#class_Button)
- [Labels](#class_Label)
- [LineEdits](#class_LineEdit) and [TextEdits](#class_TextEdit)

Typical layout controls include:

- [BoxContainers](#class_BoxContainer)
- [MarginContainers](#class_MarginContainer)
- [ScrollContainers](#class_ScrollContainer)
- [TabContainers](#class_TabContainer)
- [Popups](#class_Popup)

The following pages explain the basics of using such controls.


- [size_and_anchors](tutorials/ui/size_and_anchors.md)
- [gui_containers](tutorials/ui/gui_containers.md)
- [custom_gui_controls](tutorials/ui/custom_gui_controls.md)
- [gui_navigation](tutorials/ui/gui_navigation.md)
- [control_node_gallery](tutorials/ui/control_node_gallery.md)

## GUI skinning and themes

Godot features an in-depth skinning/theming system for control nodes. The pages in this section explain the benefits of that system and how to set it up in your projects.


- [gui_skinning](tutorials/ui/gui_skinning.md)
- [gui_using_theme_editor](tutorials/ui/gui_using_theme_editor.md)
- [gui_theme_type_variations](tutorials/ui/gui_theme_type_variations.md)
- [gui_using_fonts](tutorials/ui/gui_using_fonts.md)

## Control node tutorials

The following articles cover specific details of using particular control nodes.


- [bbcode_in_richtextlabel](tutorials/ui/bbcode_in_richtextlabel.md)

## Creating applications

Godot can also be used to create applications (rather than games).


- [creating_applications](tutorials/ui/creating_applications.md)
