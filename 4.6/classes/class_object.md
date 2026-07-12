::::::::::: document
  ------------- ------
  github_url:   hide
  ------------- ------

:::::::::: {#object .section}
[]{#class-object}

# Object

**Inherited By:** :ref:\`AudioServer\<class_AudioServer\>\`,
:ref:\`CameraServer\<class_CameraServer\>\`,
:ref:\`ClassDB\<class_ClassDB\>\`,
:ref:\`DisplayServer\<class_DisplayServer\>\`,
:ref:\`EditorFileSystemDirectory\<class_EditorFileSystemDirectory\>\`,
:ref:\`EditorInterface\<class_EditorInterface\>\`,
:ref:\`EditorPaths\<class_EditorPaths\>\`,
:ref:\`EditorSelection\<class_EditorSelection\>\`,
:ref:\`EditorUndoRedoManager\<class_EditorUndoRedoManager\>\`,
:ref:\`EditorVCSInterface\<class_EditorVCSInterface\>\`,
:ref:\`Engine\<class_Engine\>\`,
:ref:\`EngineDebugger\<class_EngineDebugger\>\`,
:ref:\`FramebufferCacheRD\<class_FramebufferCacheRD\>\`,
:ref:\`GDExtensionManager\<class_GDExtensionManager\>\`,
:ref:\`Geometry2D\<class_Geometry2D\>\`,
:ref:\`Geometry3D\<class_Geometry3D\>\`,
:ref:\`GodotInstance\<class_GodotInstance\>\`,
:ref:\`Input\<class_Input\>\`, :ref:\`InputMap\<class_InputMap\>\`,
:ref:\`IP\<class_IP\>\`,
:ref:\`JavaClassWrapper\<class_JavaClassWrapper\>\`,
:ref:\`JavaScriptBridge\<class_JavaScriptBridge\>\`,
:ref:\`JNISingleton\<class_JNISingleton\>\`,
:ref:\`JSONRPC\<class_JSONRPC\>\`, :ref:\`MainLoop\<class_MainLoop\>\`,
:ref:\`Marshalls\<class_Marshalls\>\`,
:ref:\`MovieWriter\<class_MovieWriter\>\`,
:ref:\`NativeMenu\<class_NativeMenu\>\`,
:ref:\`NavigationMeshGenerator\<class_NavigationMeshGenerator\>\`,
:ref:\`NavigationServer2D\<class_NavigationServer2D\>\`,
:ref:\`NavigationServer2DManager\<class_NavigationServer2DManager\>\`,
:ref:\`NavigationServer3D\<class_NavigationServer3D\>\`,
:ref:\`NavigationServer3DManager\<class_NavigationServer3DManager\>\`,
:ref:\`Node\<class_Node\>\`,
:ref:\`OpenXRExtensionWrapper\<class_OpenXRExtensionWrapper\>\`,
:ref:\`OpenXRInteractionProfileMetadata\<class_OpenXRInteractionProfileMetadata\>\`,
:ref:\`OS\<class_OS\>\`, :ref:\`Performance\<class_Performance\>\`,
:ref:\`PhysicsDirectBodyState2D\<class_PhysicsDirectBodyState2D\>\`,
:ref:\`PhysicsDirectBodyState3D\<class_PhysicsDirectBodyState3D\>\`,
:ref:\`PhysicsDirectSpaceState2D\<class_PhysicsDirectSpaceState2D\>\`,
:ref:\`PhysicsDirectSpaceState3D\<class_PhysicsDirectSpaceState3D\>\`,
:ref:\`PhysicsServer2D\<class_PhysicsServer2D\>\`,
:ref:\`PhysicsServer2DManager\<class_PhysicsServer2DManager\>\`,
:ref:\`PhysicsServer3D\<class_PhysicsServer3D\>\`,
:ref:\`PhysicsServer3DManager\<class_PhysicsServer3DManager\>\`,
:ref:\`PhysicsServer3DRenderingServerHandler\<class_PhysicsServer3DRenderingServerHandler\>\`,
:ref:\`ProjectSettings\<class_ProjectSettings\>\`,
:ref:\`RefCounted\<class_RefCounted\>\`,
:ref:\`RenderData\<class_RenderData\>\`,
:ref:\`RenderingDevice\<class_RenderingDevice\>\`,
:ref:\`RenderingServer\<class_RenderingServer\>\`,
:ref:\`RenderSceneData\<class_RenderSceneData\>\`,
:ref:\`ResourceLoader\<class_ResourceLoader\>\`,
:ref:\`ResourceSaver\<class_ResourceSaver\>\`,
:ref:\`ResourceUID\<class_ResourceUID\>\`,
:ref:\`ScriptLanguage\<class_ScriptLanguage\>\`,
:ref:\`ShaderIncludeDB\<class_ShaderIncludeDB\>\`,
:ref:\`TextServerManager\<class_TextServerManager\>\`,
:ref:\`ThemeDB\<class_ThemeDB\>\`, :ref:\`TileData\<class_TileData\>\`,
:ref:\`Time\<class_Time\>\`,
:ref:\`TranslationServer\<class_TranslationServer\>\`,
:ref:\`TreeItem\<class_TreeItem\>\`,
:ref:\`UndoRedo\<class_UndoRedo\>\`,
:ref:\`UniformSetCacheRD\<class_UniformSetCacheRD\>\`,
:ref:\`WorkerThreadPool\<class_WorkerThreadPool\>\`,
:ref:\`XRServer\<class_XRServer\>\`, :ref:\`XRVRS\<class_XRVRS\>\`

Base class for all other classes in the engine.

::: {#description .classref-introduction-group .section}
## Description

An advanced :ref:\`Variant\<class_Variant\>\` type. All classes in the
engine inherit from Object. Each class may define new properties,
methods or signals, which are available to all inheriting classes. For
example, a :ref:\`Sprite2D\<class_Sprite2D\>\` instance is able to call
:ref:\`Node.add_child()\<class_Node_method_add_child\>\` because it
inherits from :ref:\`Node\<class_Node\>\`.

You can create new instances, using `Object.new()`{.docutils .literal}
in GDScript, or `new GodotObject`{.docutils .literal} in C#.

To delete an Object instance, call
:ref:\`free()\<class_Object_method_free\>\`. This is necessary for most
classes inheriting Object, because they do not manage memory on their
own, and will otherwise cause memory leaks when no longer in use. There
are a few classes that perform memory management. For example,
:ref:\`RefCounted\<class_RefCounted\>\` (and by extension
:ref:\`Resource\<class_Resource\>\`) deletes itself when no longer
referenced, and :ref:\`Node\<class_Node\>\` deletes its children when
freed.

Objects can have a :ref:\`Script\<class_Script\>\` attached to them.
Once the :ref:\`Script\<class_Script\>\` is instantiated, it effectively
acts as an extension to the base class, allowing it to define and
inherit new properties, methods and signals.

Inside a :ref:\`Script\<class_Script\>\`,
:ref:\`_get_property_list()\<class_Object_private_method__get_property_list\>\`
may be overridden to customize properties in several ways. This allows
them to be available to the editor, display as lists of options,
sub-divide into groups, save on disk, etc. Scripting languages offer
easier ways to customize properties, such as with the
:ref:\`@GDScript.@export\<class_@GDScript_annotation_@export\>\`
annotation.

Godot is very dynamic. An object\'s script, and therefore its
properties, methods and signals, can be changed at run-time. Because of
this, there can be occasions where, for example, a property required by
a method may not exist. To prevent run-time errors, see methods such as
:ref:\`set()\<class_Object_method_set\>\`,
:ref:\`get()\<class_Object_method_get\>\`,
:ref:\`call()\<class_Object_method_call\>\`,
:ref:\`has_method()\<class_Object_method_has_method\>\`,
:ref:\`has_signal()\<class_Object_method_has_signal\>\`, etc. Note that
these methods are **much** slower than direct references.

In GDScript, you can also check if a given property, method, or signal
name exists in an object with the `in`{.docutils .literal} operator:

``` literal-block

var node = Node.new()
print("name" in node)         # Prints true
print("get_parent" in node)   # Prints true
print("tree_entered" in node) # Prints true
print("unknown" in node)      # Prints false
```

Notifications are :ref:\`int\<class_int\>\` constants commonly sent and
received by objects. For example, on every rendered frame, the
:ref:\`SceneTree\<class_SceneTree\>\` notifies nodes inside the tree
with a
:ref:\`Node.NOTIFICATION_PROCESS\<class_Node_constant_NOTIFICATION_PROCESS\>\`.
The nodes receive it and may call
:ref:\`Node._process()\<class_Node_private_method__process\>\` to
update. To make use of notifications, see
:ref:\`notification()\<class_Object_method_notification\>\` and
:ref:\`_notification()\<class_Object_private_method__notification\>\`.

Lastly, every object can also contain metadata (data about data).
:ref:\`set_meta()\<class_Object_method_set_meta\>\` can be useful to
store information that the object itself does not depend on. To keep
your code clean, making excessive use of metadata is discouraged.

**Note:** Unlike references to a
:ref:\`RefCounted\<class_RefCounted\>\`, references to an object stored
in a variable can become invalid without being set to `null`{.docutils
.literal}. To check if an object has been deleted, do *not* compare it
against `null`{.docutils .literal}. Instead, use
:ref:\`@GlobalScope.is_instance_valid()\<class_@GlobalScope_method_is_instance_valid\>\`.
It\'s also recommended to inherit from
:ref:\`RefCounted\<class_RefCounted\>\` for classes storing data instead
of **Object**.

**Note:** The `script`{.docutils .literal} is not exposed like most
properties. To set or get an object\'s :ref:\`Script\<class_Script\>\`
in code, use :ref:\`set_script()\<class_Object_method_set_script\>\` and
:ref:\`get_script()\<class_Object_method_get_script\>\`, respectively.

**Note:** In a boolean context, an **Object** will evaluate to
`false`{.docutils .literal} if it is equal to `null`{.docutils .literal}
or it has been freed. Otherwise, an **Object** will always evaluate to
`true`{.docutils .literal}. See also
:ref:\`@GlobalScope.is_instance_valid()\<class_@GlobalScope_method_is_instance_valid\>\`.
:::

::: {#tutorials .classref-introduction-group .section}
## Tutorials

- :doc:\`Object class introduction
  \<../engine_details/architecture/object_class\>\`
- :doc:\`When and how to avoid using nodes for everything
  \<../tutorials/best_practices/node_alternatives\>\`
- :doc:\`Object notifications
  \<../tutorials/best_practices/godot_notifications\>\`
:::

::: {#methods .classref-reftable-group .section}
## Methods

  -------------------------------------------------------------------------- --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------
  :ref:\`Variant\<class_Variant\>\`                                          :ref:\`_get\<class_Object_private_method__get\>\`(property: :ref:\`StringName\<class_StringName\>\`) \|virtual\|
  :ref:\`Array\<class_Array\>\`\[:ref:\`Dictionary\<class_Dictionary\>\`\]   :ref:\`_get_property_list\<class_Object_private_method__get_property_list\>\`() \|virtual\|
  \|void\|                                                                   :ref:\`_init\<class_Object_private_method__init\>\`() \|virtual\|
  :ref:\`Variant\<class_Variant\>\`                                          :ref:\`_iter_get\<class_Object_private_method__iter_get\>\`(iter: :ref:\`Variant\<class_Variant\>\`) \|virtual\|
  :ref:\`bool\<class_bool\>\`                                                :ref:\`_iter_init\<class_Object_private_method__iter_init\>\`(iter: :ref:\`Array\<class_Array\>\`) \|virtual\|
  :ref:\`bool\<class_bool\>\`                                                :ref:\`_iter_next\<class_Object_private_method__iter_next\>\`(iter: :ref:\`Array\<class_Array\>\`) \|virtual\|
  \|void\|                                                                   :ref:\`_notification\<class_Object_private_method__notification\>\`(what: :ref:\`int\<class_int\>\`) \|virtual\|
  :ref:\`bool\<class_bool\>\`                                                :ref:\`_property_can_revert\<class_Object_private_method__property_can_revert\>\`(property: :ref:\`StringName\<class_StringName\>\`) \|virtual\|
  :ref:\`Variant\<class_Variant\>\`                                          :ref:\`_property_get_revert\<class_Object_private_method__property_get_revert\>\`(property: :ref:\`StringName\<class_StringName\>\`) \|virtual\|
  :ref:\`bool\<class_bool\>\`                                                :ref:\`_set\<class_Object_private_method__set\>\`(property: :ref:\`StringName\<class_StringName\>\`, value: :ref:\`Variant\<class_Variant\>\`) \|virtual\|
  :ref:\`String\<class_String\>\`                                            :ref:\`_to_string\<class_Object_private_method__to_string\>\`() \|virtual\|
  \|void\|                                                                   :ref:\`_validate_property\<class_Object_private_method__validate_property\>\`(property: :ref:\`Dictionary\<class_Dictionary\>\`) \|virtual\|
  \|void\|                                                                   :ref:\`add_user_signal\<class_Object_method_add_user_signal\>\`(signal: :ref:\`String\<class_String\>\`, arguments: :ref:\`Array\<class_Array\>\` = \[\])
  :ref:\`Variant\<class_Variant\>\`                                          :ref:\`call\<class_Object_method_call\>\`(method: :ref:\`StringName\<class_StringName\>\`, \...) \|vararg\|
  :ref:\`Variant\<class_Variant\>\`                                          :ref:\`call_deferred\<class_Object_method_call_deferred\>\`(method: :ref:\`StringName\<class_StringName\>\`, \...) \|vararg\|
  :ref:\`Variant\<class_Variant\>\`                                          :ref:\`callv\<class_Object_method_callv\>\`(method: :ref:\`StringName\<class_StringName\>\`, arg_array: :ref:\`Array\<class_Array\>\`)
  :ref:\`bool\<class_bool\>\`                                                :ref:\`can_translate_messages\<class_Object_method_can_translate_messages\>\`() \|const\|
  \|void\|                                                                   :ref:\`cancel_free\<class_Object_method_cancel_free\>\`()
  :ref:\`Error\<enum_@GlobalScope_Error\>\`                                 :ref:\`connect\<class_Object_method_connect\>\`(signal: :ref:\`StringName\<class_StringName\>\`, callable: :ref:\`Callable\<class_Callable\>\`, flags: :ref:\`int\<class_int\>\` = 0)
  \|void\|                                                                   :ref:\`disconnect\<class_Object_method_disconnect\>\`(signal: :ref:\`StringName\<class_StringName\>\`, callable: :ref:\`Callable\<class_Callable\>\`)
  :ref:\`Error\<enum_@GlobalScope_Error\>\`                                 :ref:\`emit_signal\<class_Object_method_emit_signal\>\`(signal: :ref:\`StringName\<class_StringName\>\`, \...) \|vararg\|
  \|void\|                                                                   :ref:\`free\<class_Object_method_free\>\`()
  :ref:\`Variant\<class_Variant\>\`                                          :ref:\`get\<class_Object_method_get\>\`(property: :ref:\`StringName\<class_StringName\>\`) \|const\|
  :ref:\`String\<class_String\>\`                                            :ref:\`get_class\<class_Object_method_get_class\>\`() \|const\|
  :ref:\`Array\<class_Array\>\`\[:ref:\`Dictionary\<class_Dictionary\>\`\]   :ref:\`get_incoming_connections\<class_Object_method_get_incoming_connections\>\`() \|const\|
  :ref:\`Variant\<class_Variant\>\`                                          :ref:\`get_indexed\<class_Object_method_get_indexed\>\`(property_path: :ref:\`NodePath\<class_NodePath\>\`) \|const\|
  :ref:\`int\<class_int\>\`                                                  :ref:\`get_instance_id\<class_Object_method_get_instance_id\>\`() \|const\|
  :ref:\`Variant\<class_Variant\>\`                                          :ref:\`get_meta\<class_Object_method_get_meta\>\`(name: :ref:\`StringName\<class_StringName\>\`, default: :ref:\`Variant\<class_Variant\>\` = null) \|const\|
  :ref:\`Array\<class_Array\>\`\[:ref:\`StringName\<class_StringName\>\`\]   :ref:\`get_meta_list\<class_Object_method_get_meta_list\>\`() \|const\|
  :ref:\`int\<class_int\>\`                                                  :ref:\`get_method_argument_count\<class_Object_method_get_method_argument_count\>\`(method: :ref:\`StringName\<class_StringName\>\`) \|const\|
  :ref:\`Array\<class_Array\>\`\[:ref:\`Dictionary\<class_Dictionary\>\`\]   :ref:\`get_method_list\<class_Object_method_get_method_list\>\`() \|const\|
  :ref:\`Array\<class_Array\>\`\[:ref:\`Dictionary\<class_Dictionary\>\`\]   :ref:\`get_property_list\<class_Object_method_get_property_list\>\`() \|const\|
  :ref:\`Variant\<class_Variant\>\`                                          :ref:\`get_script\<class_Object_method_get_script\>\`() \|const\|
  :ref:\`Array\<class_Array\>\`\[:ref:\`Dictionary\<class_Dictionary\>\`\]   :ref:\`get_signal_connection_list\<class_Object_method_get_signal_connection_list\>\`(signal: :ref:\`StringName\<class_StringName\>\`) \|const\|
  :ref:\`Array\<class_Array\>\`\[:ref:\`Dictionary\<class_Dictionary\>\`\]   :ref:\`get_signal_list\<class_Object_method_get_signal_list\>\`() \|const\|
  :ref:\`StringName\<class_StringName\>\`                                    :ref:\`get_translation_domain\<class_Object_method_get_translation_domain\>\`() \|const\|
  :ref:\`bool\<class_bool\>\`                                                :ref:\`has_connections\<class_Object_method_has_connections\>\`(signal: :ref:\`StringName\<class_StringName\>\`) \|const\|
  :ref:\`bool\<class_bool\>\`                                                :ref:\`has_meta\<class_Object_method_has_meta\>\`(name: :ref:\`StringName\<class_StringName\>\`) \|const\|
  :ref:\`bool\<class_bool\>\`                                                :ref:\`has_method\<class_Object_method_has_method\>\`(method: :ref:\`StringName\<class_StringName\>\`) \|const\|
  :ref:\`bool\<class_bool\>\`                                                :ref:\`has_signal\<class_Object_method_has_signal\>\`(signal: :ref:\`StringName\<class_StringName\>\`) \|const\|
  :ref:\`bool\<class_bool\>\`                                                :ref:\`has_user_signal\<class_Object_method_has_user_signal\>\`(signal: :ref:\`StringName\<class_StringName\>\`) \|const\|
  :ref:\`bool\<class_bool\>\`                                                :ref:\`is_blocking_signals\<class_Object_method_is_blocking_signals\>\`() \|const\|
  :ref:\`bool\<class_bool\>\`                                                :ref:\`is_class\<class_Object_method_is_class\>\`(class: :ref:\`String\<class_String\>\`) \|const\|
  :ref:\`bool\<class_bool\>\`                                                :ref:\`is_connected\<class_Object_method_is_connected\>\`(signal: :ref:\`StringName\<class_StringName\>\`, callable: :ref:\`Callable\<class_Callable\>\`) \|const\|
  :ref:\`bool\<class_bool\>\`                                                :ref:\`is_queued_for_deletion\<class_Object_method_is_queued_for_deletion\>\`() \|const\|
  \|void\|                                                                   :ref:\`notification\<class_Object_method_notification\>\`(what: :ref:\`int\<class_int\>\`, reversed: :ref:\`bool\<class_bool\>\` = false)
  \|void\|                                                                   :ref:\`notify_property_list_changed\<class_Object_method_notify_property_list_changed\>\`()
  :ref:\`bool\<class_bool\>\`                                                :ref:\`property_can_revert\<class_Object_method_property_can_revert\>\`(property: :ref:\`StringName\<class_StringName\>\`) \|const\|
  :ref:\`Variant\<class_Variant\>\`                                          :ref:\`property_get_revert\<class_Object_method_property_get_revert\>\`(property: :ref:\`StringName\<class_StringName\>\`) \|const\|
  \|void\|                                                                   :ref:\`remove_meta\<class_Object_method_remove_meta\>\`(name: :ref:\`StringName\<class_StringName\>\`)
  \|void\|                                                                   :ref:\`remove_user_signal\<class_Object_method_remove_user_signal\>\`(signal: :ref:\`StringName\<class_StringName\>\`)
  \|void\|                                                                   :ref:\`set\<class_Object_method_set\>\`(property: :ref:\`StringName\<class_StringName\>\`, value: :ref:\`Variant\<class_Variant\>\`)
  \|void\|                                                                   :ref:\`set_block_signals\<class_Object_method_set_block_signals\>\`(enable: :ref:\`bool\<class_bool\>\`)
  \|void\|                                                                   :ref:\`set_deferred\<class_Object_method_set_deferred\>\`(property: :ref:\`StringName\<class_StringName\>\`, value: :ref:\`Variant\<class_Variant\>\`)
  \|void\|                                                                   :ref:\`set_indexed\<class_Object_method_set_indexed\>\`(property_path: :ref:\`NodePath\<class_NodePath\>\`, value: :ref:\`Variant\<class_Variant\>\`)
  \|void\|                                                                   :ref:\`set_message_translation\<class_Object_method_set_message_translation\>\`(enable: :ref:\`bool\<class_bool\>\`)
  \|void\|                                                                   :ref:\`set_meta\<class_Object_method_set_meta\>\`(name: :ref:\`StringName\<class_StringName\>\`, value: :ref:\`Variant\<class_Variant\>\`)
  \|void\|                                                                   :ref:\`set_script\<class_Object_method_set_script\>\`(script: :ref:\`Variant\<class_Variant\>\`)
  \|void\|                                                                   :ref:\`set_translation_domain\<class_Object_method_set_translation_domain\>\`(domain: :ref:\`StringName\<class_StringName\>\`)
  :ref:\`String\<class_String\>\`                                            :ref:\`to_string\<class_Object_method_to_string\>\`()
  :ref:\`String\<class_String\>\`                                            :ref:\`tr\<class_Object_method_tr\>\`(message: :ref:\`StringName\<class_StringName\>\`, context: :ref:\`StringName\<class_StringName\>\` = &\"\") \|const\|
  :ref:\`String\<class_String\>\`                                            :ref:\`tr_n\<class_Object_method_tr_n\>\`(message: :ref:\`StringName\<class_StringName\>\`, plural_message: :ref:\`StringName\<class_StringName\>\`, n: :ref:\`int\<class_int\>\`, context: :ref:\`StringName\<class_StringName\>\` = &\"\") \|const\|
  -------------------------------------------------------------------------- --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------
:::

------------------------------------------------------------------------

::: {#signals .classref-descriptions-group .section}
## Signals

**property_list_changed**()
:ref:\`🔗\<class_Object_signal_property_list_changed\>\`

Emitted when
:ref:\`notify_property_list_changed()\<class_Object_method_notify_property_list_changed\>\`
is called.

------------------------------------------------------------------------

**script_changed**() :ref:\`🔗\<class_Object_signal_script_changed\>\`

Emitted when the object\'s script is changed.

**Note:** When this signal is emitted, the new script is not initialized
yet. If you need to access the new script, defer connections to this
signal with
:ref:\`CONNECT_DEFERRED\<class_Object_constant_CONNECT_DEFERRED\>\`.
:::

------------------------------------------------------------------------

::: {#enumerations .classref-descriptions-group .section}
## Enumerations

enum **ConnectFlags**: :ref:\`🔗\<enum_Object_ConnectFlags\>\`

:ref:\`ConnectFlags\<enum_Object_ConnectFlags\>\` **CONNECT_DEFERRED** =
`1`{.docutils .literal}

Deferred connections trigger their :ref:\`Callable\<class_Callable\>\`s
on idle time (at the end of the frame), rather than instantly.

:ref:\`ConnectFlags\<enum_Object_ConnectFlags\>\` **CONNECT_PERSIST** =
`2`{.docutils .literal}

Persisting connections are stored when the object is serialized (such as
when using
:ref:\`PackedScene.pack()\<class_PackedScene_method_pack\>\`). In the
editor, connections created through the Signals dock are always
persisting.

**Note:** Connections to lambda functions (that is, when the function
code is embedded in the
:ref:\`connect()\<class_Object_method_connect\>\` call) cannot be made
persistent.

:ref:\`ConnectFlags\<enum_Object_ConnectFlags\>\` **CONNECT_ONE_SHOT** =
`4`{.docutils .literal}

One-shot connections disconnect themselves after emission.

:ref:\`ConnectFlags\<enum_Object_ConnectFlags\>\`
**CONNECT_REFERENCE_COUNTED** = `8`{.docutils .literal}

Reference-counted connections can be assigned to the same
:ref:\`Callable\<class_Callable\>\` multiple times. Each disconnection
decreases the internal counter. The signal fully disconnects only when
the counter reaches 0.

:ref:\`ConnectFlags\<enum_Object_ConnectFlags\>\`
**CONNECT_APPEND_SOURCE_OBJECT** = `16`{.docutils .literal}

On signal emission, the source object is automatically appended after
the original arguments of the signal, regardless of the connected
:ref:\`Callable\<class_Callable\>\`\'s unbinds which affect only the
original arguments of the signal (see
:ref:\`Callable.unbind()\<class_Callable_method_unbind\>\`,
:ref:\`Callable.get_unbound_arguments_count()\<class_Callable_method_get_unbound_arguments_count\>\`).

``` literal-block

extends Object

signal test_signal

func test():
    print(self) # Prints e.g. <Object#35332818393>
    test_signal.connect(prints.unbind(1), CONNECT_APPEND_SOURCE_OBJECT)
    test_signal.emit("emit_arg_1", "emit_arg_2") # Prints emit_arg_1 <Object#35332818393>
```
:::

------------------------------------------------------------------------

::: {#constants .classref-descriptions-group .section}
## Constants

**NOTIFICATION_POSTINITIALIZE** = `0`{.docutils .literal}
:ref:\`🔗\<class_Object_constant_NOTIFICATION_POSTINITIALIZE\>\`

Notification received when the object is initialized, before its script
is attached. Used internally.

**NOTIFICATION_PREDELETE** = `1`{.docutils .literal}
:ref:\`🔗\<class_Object_constant_NOTIFICATION_PREDELETE\>\`

Notification received when the object is about to be deleted. Can be
used like destructors in object-oriented programming languages.

This notification is sent in reversed order.

**NOTIFICATION_EXTENSION_RELOADED** = `2`{.docutils .literal}
:ref:\`🔗\<class_Object_constant_NOTIFICATION_EXTENSION_RELOADED\>\`

Notification received when the object finishes hot reloading. This
notification is only sent for extensions classes and derived.
:::

------------------------------------------------------------------------

::: {#method-descriptions .classref-descriptions-group .section}
## Method Descriptions

:ref:\`Variant\<class_Variant\>\` **_get**(property:
:ref:\`StringName\<class_StringName\>\`) \|virtual\|
:ref:\`🔗\<class_Object_private_method__get\>\`

Override this method to customize the behavior of
:ref:\`get()\<class_Object_method_get\>\`. Should return the given
`property`{.docutils .literal}\'s value, or `null`{.docutils .literal}
if the `property`{.docutils .literal} should be handled normally.

Combined with :ref:\`_set()\<class_Object_private_method__set\>\` and
:ref:\`_get_property_list()\<class_Object_private_method__get_property_list\>\`,
this method allows defining custom properties, which is particularly
useful for editor plugins.

**Note:** This method is not called when getting built-in properties of
an object, including properties defined with
:ref:\`@GDScript.@export\<class_@GDScript_annotation_@export\>\`.

**Note:** Unlike other virtual methods, this method is called
automatically for every script that overrides it. This means that the
base implementation should not be called via `super`{.docutils .literal}
in GDScript or its equivalents in other languages. The bottom-most
sub-class will be called first, with subsequent calls ascending the
class hierarchy. The call chain will stop on the first class that
returns a non-`null`{.docutils .literal} value.

------------------------------------------------------------------------

:ref:\`Array\<class_Array\>\`\[:ref:\`Dictionary\<class_Dictionary\>\`\]
**_get_property_list**() \|virtual\|
:ref:\`🔗\<class_Object_private_method__get_property_list\>\`

Override this method to provide a custom list of additional properties
to handle by the engine.

Should return a property list, as an :ref:\`Array\<class_Array\>\` of
dictionaries. The result is added to the array of
:ref:\`get_property_list()\<class_Object_method_get_property_list\>\`,
and should be formatted in the same way. Each
:ref:\`Dictionary\<class_Dictionary\>\` must at least contain the
`name`{.docutils .literal} and `type`{.docutils .literal} entries.

You can use
:ref:\`_property_can_revert()\<class_Object_private_method__property_can_revert\>\`
and
:ref:\`_property_get_revert()\<class_Object_private_method__property_get_revert\>\`
to customize the default values of the properties added by this method.

The example below displays a list of numbers shown as words going from
`ZERO`{.docutils .literal} to `FIVE`{.docutils .literal}, with
`number_count`{.docutils .literal} controlling the size of the list:

**Note:** This method is intended for advanced purposes. For most common
use cases, the scripting languages offer easier ways to handle
properties. See
:ref:\`@GDScript.@export\<class_@GDScript_annotation_@export\>\`,
:ref:\`@GDScript.@export_enum\<class_@GDScript_annotation_@export_enum\>\`,
:ref:\`@GDScript.@export_group\<class_@GDScript_annotation_@export_group\>\`,
etc. If you want to customize exported properties, use
:ref:\`_validate_property()\<class_Object_private_method__validate_property\>\`.

**Note:** If the object\'s script is not
:ref:\`@GDScript.@tool\<class_@GDScript_annotation_@tool\>\`, this
method will not be called in the editor.

**Note:** Unlike other virtual methods, this method is called
automatically for every script that overrides it. This means that the
base implementation should not be called via `super`{.docutils .literal}
in GDScript or its equivalents in other languages. The bottom-most
sub-class will be called first, with subsequent calls ascending the
class hierarchy.

------------------------------------------------------------------------

\|void\| **_init**() \|virtual\|
:ref:\`🔗\<class_Object_private_method__init\>\`

Called when the object\'s script is instantiated, oftentimes after the
object is initialized in memory (through `Object.new()`{.docutils
.literal} in GDScript, or `new GodotObject`{.docutils .literal} in C#).
It can be also defined to take in parameters. This method is similar to
a constructor in most programming languages.

**Note:** If :ref:\`_init()\<class_Object_private_method__init\>\` is
defined with *required* parameters, the Object with script may only be
created directly. If any other means (such as
:ref:\`PackedScene.instantiate()\<class_PackedScene_method_instantiate\>\`
or :ref:\`Node.duplicate()\<class_Node_method_duplicate\>\`) are used,
the script\'s initialization will fail.

------------------------------------------------------------------------

:ref:\`Variant\<class_Variant\>\` **_iter_get**(iter:
:ref:\`Variant\<class_Variant\>\`) \|virtual\|
:ref:\`🔗\<class_Object_private_method__iter_get\>\`

Returns the current iterable value. `iter`{.docutils .literal} stores
the iteration state, but unlike
:ref:\`_iter_init()\<class_Object_private_method__iter_init\>\` and
:ref:\`_iter_next()\<class_Object_private_method__iter_next\>\` the
state is supposed to be read-only, so there is no
:ref:\`Array\<class_Array\>\` wrapper.

**Tip:** In GDScript, you can use a subtype of
:ref:\`Variant\<class_Variant\>\` as the return type for
:ref:\`_iter_get()\<class_Object_private_method__iter_get\>\`. The
specified type will be used to set the type of the iterator variable in
`for`{.docutils .literal} loops, enhancing type safety.

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **_iter_init**(iter:
:ref:\`Array\<class_Array\>\`) \|virtual\|
:ref:\`🔗\<class_Object_private_method__iter_init\>\`

Initializes the iterator. `iter`{.docutils .literal} stores the
iteration state. Since GDScript does not support passing arguments by
reference, a single-element array is used as a wrapper. Returns
`true`{.docutils .literal} so long as the iterator has not reached the
end.

``` literal-block

class MyRange:
    var _from
    var _to

    func _init(from, to):
        assert(from <= to)
        _from = from
        _to = to

    func _iter_init(iter):
        iter[0] = _from
        return iter[0] < _to

    func _iter_next(iter):
        iter[0] += 1
        return iter[0] < _to

    func _iter_get(iter):
        return iter

func _ready():
    var my_range = MyRange.new(2, 5)
    for x in my_range:
        print(x) # Prints 2, 3, 4.
```

**Note:** Alternatively, you can ignore `iter`{.docutils .literal} and
use the object\'s state instead, see [online
docs](../tutorials/scripting/gdscript/gdscript_advanced.html#custom-iterators){.reference
.external} for an example. Note that in this case you will not be able
to reuse the same iterator instance in nested loops. Also, make sure you
reset the iterator state in this method if you want to reuse the same
instance multiple times.

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **_iter_next**(iter:
:ref:\`Array\<class_Array\>\`) \|virtual\|
:ref:\`🔗\<class_Object_private_method__iter_next\>\`

Moves the iterator to the next iteration. `iter`{.docutils .literal}
stores the iteration state. Since GDScript does not support passing
arguments by reference, a single-element array is used as a wrapper.
Returns `true`{.docutils .literal} so long as the iterator has not
reached the end.

------------------------------------------------------------------------

\|void\| **_notification**(what: :ref:\`int\<class_int\>\`) \|virtual\|
:ref:\`🔗\<class_Object_private_method__notification\>\`

Called when the object receives a notification, which can be identified
in `what`{.docutils .literal} by comparing it with a constant. See also
:ref:\`notification()\<class_Object_method_notification\>\`.

**Note:** The base **Object** defines a few notifications
(:ref:\`NOTIFICATION_POSTINITIALIZE\<class_Object_constant_NOTIFICATION_POSTINITIALIZE\>\`
and
:ref:\`NOTIFICATION_PREDELETE\<class_Object_constant_NOTIFICATION_PREDELETE\>\`).
Inheriting classes such as :ref:\`Node\<class_Node\>\` define a lot more
notifications, which are also received by this method.

**Note:** Unlike other virtual methods, this method is called
automatically for every script that overrides it. This means that the
base implementation should not be called via `super`{.docutils .literal}
in GDScript or its equivalents in other languages. Call order depends on
the `reversed`{.docutils .literal} argument of
:ref:\`notification()\<class_Object_method_notification\>\` and varies
between different notifications. Most notifications are sent in the
forward order (i.e. Object class first, most derived class last).

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **_property_can_revert**(property:
:ref:\`StringName\<class_StringName\>\`) \|virtual\|
:ref:\`🔗\<class_Object_private_method__property_can_revert\>\`

Override this method to customize the given `property`{.docutils
.literal}\'s revert behavior. Should return `true`{.docutils .literal}
if the `property`{.docutils .literal} has a custom default value and is
revertible in the Inspector dock. Use
:ref:\`_property_get_revert()\<class_Object_private_method__property_get_revert\>\`
to specify the `property`{.docutils .literal}\'s default value.

**Note:** This method must return consistently, regardless of the
current value of the `property`{.docutils .literal}.

**Note:** Unlike other virtual methods, this method is called
automatically for every script that overrides it. This means that the
base implementation should not be called via `super`{.docutils .literal}
in GDScript or its equivalents in other languages. The bottom-most
sub-class will be called first, with subsequent calls ascending the
class hierarchy. The call chain will stop on the first class that
returns `true`{.docutils .literal}.

------------------------------------------------------------------------

:ref:\`Variant\<class_Variant\>\` **_property_get_revert**(property:
:ref:\`StringName\<class_StringName\>\`) \|virtual\|
:ref:\`🔗\<class_Object_private_method__property_get_revert\>\`

Override this method to customize the given `property`{.docutils
.literal}\'s revert behavior. Should return the default value for the
`property`{.docutils .literal}. If the default value differs from the
`property`{.docutils .literal}\'s current value, a revert icon is
displayed in the Inspector dock.

**Note:**
:ref:\`_property_can_revert()\<class_Object_private_method__property_can_revert\>\`
must also be overridden for this method to be called.

**Note:** Unlike other virtual methods, this method is called
automatically for every script that overrides it. This means that the
base implementation should not be called via `super`{.docutils .literal}
in GDScript or its equivalents in other languages. The bottom-most
sub-class will be called first, with subsequent calls ascending the
class hierarchy. The call chain will stop on the first class that
returns a non-`null`{.docutils .literal} value.

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **_set**(property:
:ref:\`StringName\<class_StringName\>\`, value:
:ref:\`Variant\<class_Variant\>\`) \|virtual\|
:ref:\`🔗\<class_Object_private_method__set\>\`

Override this method to customize the behavior of
:ref:\`set()\<class_Object_method_set\>\`. Should set the
`property`{.docutils .literal} to `value`{.docutils .literal} and return
`true`{.docutils .literal}, or `false`{.docutils .literal} if the
`property`{.docutils .literal} should be handled normally. The *exact*
way to set the `property`{.docutils .literal} is up to this method\'s
implementation.

Combined with :ref:\`_get()\<class_Object_private_method__get\>\` and
:ref:\`_get_property_list()\<class_Object_private_method__get_property_list\>\`,
this method allows defining custom properties, which is particularly
useful for editor plugins.

**Note:** This method is not called when setting built-in properties of
an object, including properties defined with
:ref:\`@GDScript.@export\<class_@GDScript_annotation_@export\>\`.

**Note:** Unlike other virtual methods, this method is called
automatically for every script that overrides it. This means that the
base implementation should not be called via `super`{.docutils .literal}
in GDScript or its equivalents in other languages. The bottom-most
sub-class will be called first, with subsequent calls ascending the
class hierarchy. The call chain will stop on the first class that
returns `true`{.docutils .literal}.

------------------------------------------------------------------------

:ref:\`String\<class_String\>\` **_to_string**() \|virtual\|
:ref:\`🔗\<class_Object_private_method__to_string\>\`

Override this method to customize the return value of
:ref:\`to_string()\<class_Object_method_to_string\>\`, and therefore the
object\'s representation as a :ref:\`String\<class_String\>\`.

``` literal-block

func _to_string():
    return "Welcome to Godot 4!"

func _init():
    print(self)       # Prints "Welcome to Godot 4!"
    var a = str(self) # a is "Welcome to Godot 4!"
```

------------------------------------------------------------------------

\|void\| **_validate_property**(property:
:ref:\`Dictionary\<class_Dictionary\>\`) \|virtual\|
:ref:\`🔗\<class_Object_private_method__validate_property\>\`

Override this method to customize existing properties. Every property
info goes through this method, except properties added with
:ref:\`_get_property_list()\<class_Object_private_method__get_property_list\>\`.
The dictionary contents is the same as in
:ref:\`_get_property_list()\<class_Object_private_method__get_property_list\>\`.

------------------------------------------------------------------------

\|void\| **add_user_signal**(signal: :ref:\`String\<class_String\>\`,
arguments: :ref:\`Array\<class_Array\>\` = \[\])
:ref:\`🔗\<class_Object_method_add_user_signal\>\`

Adds a user-defined signal named `signal`{.docutils .literal}. Optional
arguments for the signal can be added as an
:ref:\`Array\<class_Array\>\` of dictionaries, each defining a
`name`{.docutils .literal} :ref:\`String\<class_String\>\` and a
`type`{.docutils .literal} :ref:\`int\<class_int\>\` (see
:ref:\`Variant.Type\<enum_@GlobalScope_Variant.Type\>\`). See also
:ref:\`has_user_signal()\<class_Object_method_has_user_signal\>\` and
:ref:\`remove_user_signal()\<class_Object_method_remove_user_signal\>\`.

------------------------------------------------------------------------

:ref:\`Variant\<class_Variant\>\` **call**(method:
:ref:\`StringName\<class_StringName\>\`, \...) \|vararg\|
:ref:\`🔗\<class_Object_method_call\>\`

Calls the `method`{.docutils .literal} on the object and returns the
result. This method supports a variable number of arguments, so
parameters can be passed as a comma separated list.

**Note:** In C#, `method`{.docutils .literal} must be in snake_case when
referring to built-in Godot methods. Prefer using the names exposed in
the `MethodName`{.docutils .literal} class to avoid allocating a new
:ref:\`StringName\<class_StringName\>\` on each call.

------------------------------------------------------------------------

:ref:\`Variant\<class_Variant\>\` **call_deferred**(method:
:ref:\`StringName\<class_StringName\>\`, \...) \|vararg\|
:ref:\`🔗\<class_Object_method_call_deferred\>\`

Calls the `method`{.docutils .literal} on the object during idle time.
Always returns `null`{.docutils .literal}, **not** the method\'s result.

Idle time happens mainly at the end of process and physics frames. In
it, deferred calls will be run until there are none left, which means
you can defer calls from other deferred calls and they\'ll still be run
in the current idle time cycle. This means you should not call a method
deferred from itself (or from a method called by it), as this causes
infinite recursion the same way as if you had called the method
directly.

This method supports a variable number of arguments, so parameters can
be passed as a comma separated list.

For methods that are deferred from the same thread, the order of
execution at idle time is identical to the order in which
`call_deferred`{.docutils .literal} was called.

See also
:ref:\`Callable.call_deferred()\<class_Callable_method_call_deferred\>\`.

**Note:** In C#, `method`{.docutils .literal} must be in snake_case when
referring to built-in Godot methods. Prefer using the names exposed in
the `MethodName`{.docutils .literal} class to avoid allocating a new
:ref:\`StringName\<class_StringName\>\` on each call.

**Note:** If you\'re looking to delay the function call by a frame,
refer to the
:ref:\`SceneTree.process_frame\<class_SceneTree_signal_process_frame\>\`
and
:ref:\`SceneTree.physics_frame\<class_SceneTree_signal_physics_frame\>\`
signals.

``` literal-block

var node = Node3D.new()
# Make a Callable and bind the arguments to the node's rotate() call.
var callable = node.rotate.bind(Vector3(1.0, 0.0, 0.0), 1.571)
# Connect the callable to the process_frame signal, so it gets called in the next process frame.
# CONNECT_ONE_SHOT makes sure it only gets called once instead of every frame.
get_tree().process_frame.connect(callable, CONNECT_ONE_SHOT)
```

------------------------------------------------------------------------

:ref:\`Variant\<class_Variant\>\` **callv**(method:
:ref:\`StringName\<class_StringName\>\`, arg_array:
:ref:\`Array\<class_Array\>\`) :ref:\`🔗\<class_Object_method_callv\>\`

Calls the `method`{.docutils .literal} on the object and returns the
result. Unlike :ref:\`call()\<class_Object_method_call\>\`, this method
expects all parameters to be contained inside `arg_array`{.docutils
.literal}.

**Note:** In C#, `method`{.docutils .literal} must be in snake_case when
referring to built-in Godot methods. Prefer using the names exposed in
the `MethodName`{.docutils .literal} class to avoid allocating a new
:ref:\`StringName\<class_StringName\>\` on each call.

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **can_translate_messages**() \|const\|
:ref:\`🔗\<class_Object_method_can_translate_messages\>\`

Returns `true`{.docutils .literal} if the object is allowed to translate
messages with :ref:\`tr()\<class_Object_method_tr\>\` and
:ref:\`tr_n()\<class_Object_method_tr_n\>\`. See also
:ref:\`set_message_translation()\<class_Object_method_set_message_translation\>\`.

------------------------------------------------------------------------

\|void\| **cancel_free**()
:ref:\`🔗\<class_Object_method_cancel_free\>\`

If this method is called during
:ref:\`NOTIFICATION_PREDELETE\<class_Object_constant_NOTIFICATION_PREDELETE\>\`,
this object will reject being freed and will remain allocated. This is
mostly an internal function used for error handling to avoid the user
from freeing objects when they are not intended to.

------------------------------------------------------------------------

:ref:\`Error\<enum_@GlobalScope_Error\>\` **connect**(signal:
:ref:\`StringName\<class_StringName\>\`, callable:
:ref:\`Callable\<class_Callable\>\`, flags: :ref:\`int\<class_int\>\` =
0) :ref:\`🔗\<class_Object_method_connect\>\`

Connects a `signal`{.docutils .literal} by name to a
`callable`{.docutils .literal}. Optional `flags`{.docutils .literal} can
be also added to configure the connection\'s behavior (see
:ref:\`ConnectFlags\<enum_Object_ConnectFlags\>\` constants).

A signal can only be connected once to the same
:ref:\`Callable\<class_Callable\>\`. If the signal is already connected,
this method returns
:ref:\`@GlobalScope.ERR_INVALID_PARAMETER\<class_@GlobalScope_constant_ERR_INVALID_PARAMETER\>\`
and generates an error, unless the signal is connected with
:ref:\`CONNECT_REFERENCE_COUNTED\<class_Object_constant_CONNECT_REFERENCE_COUNTED\>\`.
To prevent this, use
:ref:\`is_connected()\<class_Object_method_is_connected\>\` first to
check for existing connections.

**Note:** If the `callable`{.docutils .literal}\'s object is freed, the
connection will be lost.

**Note:** In GDScript, it is generally recommended to connect signals
with :ref:\`Signal.connect()\<class_Signal_method_connect\>\` instead.

**Note:** This method, and all other signal-related methods, are
thread-safe.

------------------------------------------------------------------------

\|void\| **disconnect**(signal: :ref:\`StringName\<class_StringName\>\`,
callable: :ref:\`Callable\<class_Callable\>\`)
:ref:\`🔗\<class_Object_method_disconnect\>\`

Disconnects a `signal`{.docutils .literal} by name from a given
`callable`{.docutils .literal}. If the connection does not exist,
generates an error. Use
:ref:\`is_connected()\<class_Object_method_is_connected\>\` to make sure
that the connection exists.

------------------------------------------------------------------------

:ref:\`Error\<enum_@GlobalScope_Error\>\` **emit_signal**(signal:
:ref:\`StringName\<class_StringName\>\`, \...) \|vararg\|
:ref:\`🔗\<class_Object_method_emit_signal\>\`

Emits the given `signal`{.docutils .literal} by name. The signal must
exist, so it should be a built-in signal of this class or one of its
inherited classes, or a user-defined signal (see
:ref:\`add_user_signal()\<class_Object_method_add_user_signal\>\`). This
method supports a variable number of arguments, so parameters can be
passed as a comma separated list.

Returns
:ref:\`@GlobalScope.ERR_UNAVAILABLE\<class_@GlobalScope_constant_ERR_UNAVAILABLE\>\`
if `signal`{.docutils .literal} does not exist or the parameters are
invalid.

**Note:** In C#, `signal`{.docutils .literal} must be in snake_case when
referring to built-in Godot signals. Prefer using the names exposed in
the `SignalName`{.docutils .literal} class to avoid allocating a new
:ref:\`StringName\<class_StringName\>\` on each call.

------------------------------------------------------------------------

\|void\| **free**() :ref:\`🔗\<class_Object_method_free\>\`

Deletes the object from memory. Pre-existing references to the object
become invalid, and any attempt to access them will result in a runtime
error. Checking the references with
:ref:\`@GlobalScope.is_instance_valid()\<class_@GlobalScope_method_is_instance_valid\>\`
will return `false`{.docutils .literal}. This is equivalent to the
`memdelete`{.docutils .literal} function in GDExtension C++.

------------------------------------------------------------------------

:ref:\`Variant\<class_Variant\>\` **get**(property:
:ref:\`StringName\<class_StringName\>\`) \|const\|
:ref:\`🔗\<class_Object_method_get\>\`

Returns the :ref:\`Variant\<class_Variant\>\` value of the given
`property`{.docutils .literal}. If the `property`{.docutils .literal}
does not exist, this method returns `null`{.docutils .literal}.

**Note:** In C#, `property`{.docutils .literal} must be in snake_case
when referring to built-in Godot properties. Prefer using the names
exposed in the `PropertyName`{.docutils .literal} class to avoid
allocating a new :ref:\`StringName\<class_StringName\>\` on each call.

------------------------------------------------------------------------

:ref:\`String\<class_String\>\` **get_class**() \|const\|
:ref:\`🔗\<class_Object_method_get_class\>\`

Returns the object\'s built-in class name, as a
:ref:\`String\<class_String\>\`. See also
:ref:\`is_class()\<class_Object_method_is_class\>\`.

**Note:** This method ignores `class_name`{.docutils .literal}
declarations. If this object\'s script has defined a
`class_name`{.docutils .literal}, the base, built-in class name is
returned instead.

------------------------------------------------------------------------

:ref:\`Array\<class_Array\>\`\[:ref:\`Dictionary\<class_Dictionary\>\`\]
**get_incoming_connections**() \|const\|
:ref:\`🔗\<class_Object_method_get_incoming_connections\>\`

Returns an :ref:\`Array\<class_Array\>\` of signal connections received
by this object. Each connection is represented as a
:ref:\`Dictionary\<class_Dictionary\>\` that contains three entries:

- `signal`{.docutils .literal} is a reference to the
  :ref:\`Signal\<class_Signal\>\`;
- `callable`{.docutils .literal} is a reference to the
  :ref:\`Callable\<class_Callable\>\`;
- `flags`{.docutils .literal} is a combination of
  :ref:\`ConnectFlags\<enum_Object_ConnectFlags\>\`.

------------------------------------------------------------------------

:ref:\`Variant\<class_Variant\>\` **get_indexed**(property_path:
:ref:\`NodePath\<class_NodePath\>\`) \|const\|
:ref:\`🔗\<class_Object_method_get_indexed\>\`

Gets the object\'s property indexed by the given
`property_path`{.docutils .literal}. The path should be a
:ref:\`NodePath\<class_NodePath\>\` relative to the current object and
can use the colon character (`:`{.docutils .literal}) to access nested
properties.

**Examples:** `"position:x"`{.docutils .literal} or
`"material:next_pass:blend_mode"`{.docutils .literal}.

**Note:** In C#, `property_path`{.docutils .literal} must be in
snake_case when referring to built-in Godot properties. Prefer using the
names exposed in the `PropertyName`{.docutils .literal} class to avoid
allocating a new :ref:\`StringName\<class_StringName\>\` on each call.

**Note:** This method does not support actual paths to nodes in the
:ref:\`SceneTree\<class_SceneTree\>\`, only sub-property paths. In the
context of nodes, use
:ref:\`Node.get_node_and_resource()\<class_Node_method_get_node_and_resource\>\`
instead.

------------------------------------------------------------------------

:ref:\`int\<class_int\>\` **get_instance_id**() \|const\|
:ref:\`🔗\<class_Object_method_get_instance_id\>\`

Returns the object\'s unique instance ID. This ID can be saved in
:ref:\`EncodedObjectAsID\<class_EncodedObjectAsID\>\`, and can be used
to retrieve this object instance with
:ref:\`@GlobalScope.instance_from_id()\<class_@GlobalScope_method_instance_from_id\>\`.

**Note:** This ID is only useful during the current session. It won\'t
correspond to a similar object if the ID is sent over a network, or
loaded from a file at a later time.

------------------------------------------------------------------------

:ref:\`Variant\<class_Variant\>\` **get_meta**(name:
:ref:\`StringName\<class_StringName\>\`, default:
:ref:\`Variant\<class_Variant\>\` = null) \|const\|
:ref:\`🔗\<class_Object_method_get_meta\>\`

Returns the object\'s metadata value for the given entry
`name`{.docutils .literal}. If the entry does not exist, returns
`default`{.docutils .literal}. If `default`{.docutils .literal} is
`null`{.docutils .literal}, an error is also generated.

**Note:** A metadata\'s name must be a valid identifier as per
:ref:\`StringName.is_valid_identifier()\<class_StringName_method_is_valid_identifier\>\`
method.

**Note:** Metadata that has a name starting with an underscore
(`_`{.docutils .literal}) is considered editor-only. Editor-only
metadata is not displayed in the Inspector and should not be edited,
although it can still be found by this method.

------------------------------------------------------------------------

:ref:\`Array\<class_Array\>\`\[:ref:\`StringName\<class_StringName\>\`\]
**get_meta_list**() \|const\|
:ref:\`🔗\<class_Object_method_get_meta_list\>\`

Returns the object\'s metadata entry names as an
:ref:\`Array\<class_Array\>\` of
:ref:\`StringName\<class_StringName\>\`s.

------------------------------------------------------------------------

:ref:\`int\<class_int\>\` **get_method_argument_count**(method:
:ref:\`StringName\<class_StringName\>\`) \|const\|
:ref:\`🔗\<class_Object_method_get_method_argument_count\>\`

Returns the number of arguments of the given `method`{.docutils
.literal} by name.

**Note:** In C#, `method`{.docutils .literal} must be in snake_case when
referring to built-in Godot methods. Prefer using the names exposed in
the `MethodName`{.docutils .literal} class to avoid allocating a new
:ref:\`StringName\<class_StringName\>\` on each call.

------------------------------------------------------------------------

:ref:\`Array\<class_Array\>\`\[:ref:\`Dictionary\<class_Dictionary\>\`\]
**get_method_list**() \|const\|
:ref:\`🔗\<class_Object_method_get_method_list\>\`

Returns this object\'s methods and their signatures as an
:ref:\`Array\<class_Array\>\` of dictionaries. Each
:ref:\`Dictionary\<class_Dictionary\>\` contains the following entries:

- `name`{.docutils .literal} is the name of the method, as a
  :ref:\`String\<class_String\>\`;
- `args`{.docutils .literal} is an :ref:\`Array\<class_Array\>\` of
  dictionaries representing the arguments;
- `default_args`{.docutils .literal} is the default arguments as an
  :ref:\`Array\<class_Array\>\` of variants;
- `flags`{.docutils .literal} is a combination of
  :ref:\`MethodFlags\<enum_@GlobalScope_MethodFlags\>\`;
- `id`{.docutils .literal} is the method\'s internal identifier
  :ref:\`int\<class_int\>\`;
- `return`{.docutils .literal} is the returned value, as a
  :ref:\`Dictionary\<class_Dictionary\>\`;

**Note:** The dictionaries of `args`{.docutils .literal} and
`return`{.docutils .literal} are formatted identically to the results of
:ref:\`get_property_list()\<class_Object_method_get_property_list\>\`,
although not all entries are used.

------------------------------------------------------------------------

:ref:\`Array\<class_Array\>\`\[:ref:\`Dictionary\<class_Dictionary\>\`\]
**get_property_list**() \|const\|
:ref:\`🔗\<class_Object_method_get_property_list\>\`

Returns the object\'s property list as an :ref:\`Array\<class_Array\>\`
of dictionaries. Each :ref:\`Dictionary\<class_Dictionary\>\` contains
the following entries:

- `name`{.docutils .literal} is the property\'s name, as a
  :ref:\`String\<class_String\>\`;
- `class_name`{.docutils .literal} is an empty
  :ref:\`StringName\<class_StringName\>\`, unless the property is
  :ref:\`@GlobalScope.TYPE_OBJECT\<class_@GlobalScope_constant_TYPE_OBJECT\>\`
  and it inherits from a class;
- `type`{.docutils .literal} is the property\'s type, as an
  :ref:\`int\<class_int\>\` (see
  :ref:\`Variant.Type\<enum_@GlobalScope_Variant.Type\>\`);
- `hint`{.docutils .literal} is *how* the property is meant to be edited
  (see :ref:\`PropertyHint\<enum_@GlobalScope_PropertyHint\>\`);
- `hint_string`{.docutils .literal} depends on the hint (see
  :ref:\`PropertyHint\<enum_@GlobalScope_PropertyHint\>\`);
- `usage`{.docutils .literal} is a combination of
  :ref:\`PropertyUsageFlags\<enum_@GlobalScope_PropertyUsageFlags\>\`.

**Note:** In GDScript, all class members are treated as properties. In
C# and GDExtension, it may be necessary to explicitly mark class members
as Godot properties using decorators or attributes.

------------------------------------------------------------------------

:ref:\`Variant\<class_Variant\>\` **get_script**() \|const\|
:ref:\`🔗\<class_Object_method_get_script\>\`

Returns the object\'s :ref:\`Script\<class_Script\>\` instance, or
`null`{.docutils .literal} if no script is attached.

------------------------------------------------------------------------

:ref:\`Array\<class_Array\>\`\[:ref:\`Dictionary\<class_Dictionary\>\`\]
**get_signal_connection_list**(signal:
:ref:\`StringName\<class_StringName\>\`) \|const\|
:ref:\`🔗\<class_Object_method_get_signal_connection_list\>\`

Returns an :ref:\`Array\<class_Array\>\` of connections for the given
`signal`{.docutils .literal} name. Each connection is represented as a
:ref:\`Dictionary\<class_Dictionary\>\` that contains three entries:

- `signal`{.docutils .literal} is a reference to the
  :ref:\`Signal\<class_Signal\>\`;
- `callable`{.docutils .literal} is a reference to the connected
  :ref:\`Callable\<class_Callable\>\`;
- `flags`{.docutils .literal} is a combination of
  :ref:\`ConnectFlags\<enum_Object_ConnectFlags\>\`.

------------------------------------------------------------------------

:ref:\`Array\<class_Array\>\`\[:ref:\`Dictionary\<class_Dictionary\>\`\]
**get_signal_list**() \|const\|
:ref:\`🔗\<class_Object_method_get_signal_list\>\`

Returns the list of existing signals as an :ref:\`Array\<class_Array\>\`
of dictionaries.

**Note:** Due to the implementation, each
:ref:\`Dictionary\<class_Dictionary\>\` is formatted very similarly to
the returned values of
:ref:\`get_method_list()\<class_Object_method_get_method_list\>\`.

------------------------------------------------------------------------

:ref:\`StringName\<class_StringName\>\` **get_translation_domain**()
\|const\| :ref:\`🔗\<class_Object_method_get_translation_domain\>\`

Returns the name of the translation domain used by
:ref:\`tr()\<class_Object_method_tr\>\` and
:ref:\`tr_n()\<class_Object_method_tr_n\>\`. See also
:ref:\`TranslationServer\<class_TranslationServer\>\`.

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **has_connections**(signal:
:ref:\`StringName\<class_StringName\>\`) \|const\|
:ref:\`🔗\<class_Object_method_has_connections\>\`

Returns `true`{.docutils .literal} if any connection exists on the given
`signal`{.docutils .literal} name.

**Note:** In C#, `signal`{.docutils .literal} must be in snake_case when
referring to built-in Godot methods. Prefer using the names exposed in
the `SignalName`{.docutils .literal} class to avoid allocating a new
:ref:\`StringName\<class_StringName\>\` on each call.

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **has_meta**(name:
:ref:\`StringName\<class_StringName\>\`) \|const\|
:ref:\`🔗\<class_Object_method_has_meta\>\`

Returns `true`{.docutils .literal} if a metadata entry is found with the
given `name`{.docutils .literal}. See also
:ref:\`get_meta()\<class_Object_method_get_meta\>\`,
:ref:\`set_meta()\<class_Object_method_set_meta\>\` and
:ref:\`remove_meta()\<class_Object_method_remove_meta\>\`.

**Note:** A metadata\'s name must be a valid identifier as per
:ref:\`StringName.is_valid_identifier()\<class_StringName_method_is_valid_identifier\>\`
method.

**Note:** Metadata that has a name starting with an underscore
(`_`{.docutils .literal}) is considered editor-only. Editor-only
metadata is not displayed in the Inspector and should not be edited,
although it can still be found by this method.

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **has_method**(method:
:ref:\`StringName\<class_StringName\>\`) \|const\|
:ref:\`🔗\<class_Object_method_has_method\>\`

Returns `true`{.docutils .literal} if the given `method`{.docutils
.literal} name exists in the object.

**Note:** In C#, `method`{.docutils .literal} must be in snake_case when
referring to built-in Godot methods. Prefer using the names exposed in
the `MethodName`{.docutils .literal} class to avoid allocating a new
:ref:\`StringName\<class_StringName\>\` on each call.

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **has_signal**(signal:
:ref:\`StringName\<class_StringName\>\`) \|const\|
:ref:\`🔗\<class_Object_method_has_signal\>\`

Returns `true`{.docutils .literal} if the given `signal`{.docutils
.literal} name exists in the object.

**Note:** In C#, `signal`{.docutils .literal} must be in snake_case when
referring to built-in Godot signals. Prefer using the names exposed in
the `SignalName`{.docutils .literal} class to avoid allocating a new
:ref:\`StringName\<class_StringName\>\` on each call.

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **has_user_signal**(signal:
:ref:\`StringName\<class_StringName\>\`) \|const\|
:ref:\`🔗\<class_Object_method_has_user_signal\>\`

Returns `true`{.docutils .literal} if the given user-defined
`signal`{.docutils .literal} name exists. Only signals added with
:ref:\`add_user_signal()\<class_Object_method_add_user_signal\>\` are
included. See also
:ref:\`remove_user_signal()\<class_Object_method_remove_user_signal\>\`.

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **is_blocking_signals**() \|const\|
:ref:\`🔗\<class_Object_method_is_blocking_signals\>\`

Returns `true`{.docutils .literal} if the object is blocking its signals
from being emitted. See
:ref:\`set_block_signals()\<class_Object_method_set_block_signals\>\`.

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **is_class**(class:
:ref:\`String\<class_String\>\`) \|const\|
:ref:\`🔗\<class_Object_method_is_class\>\`

Returns `true`{.docutils .literal} if the object inherits from the given
`class`{.docutils .literal}. See also
:ref:\`get_class()\<class_Object_method_get_class\>\`.

**Note:** This method ignores `class_name`{.docutils .literal}
declarations in the object\'s script.

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **is_connected**(signal:
:ref:\`StringName\<class_StringName\>\`, callable:
:ref:\`Callable\<class_Callable\>\`) \|const\|
:ref:\`🔗\<class_Object_method_is_connected\>\`

Returns `true`{.docutils .literal} if a connection exists between the
given `signal`{.docutils .literal} name and `callable`{.docutils
.literal}.

**Note:** In C#, `signal`{.docutils .literal} must be in snake_case when
referring to built-in Godot signals. Prefer using the names exposed in
the `SignalName`{.docutils .literal} class to avoid allocating a new
:ref:\`StringName\<class_StringName\>\` on each call.

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **is_queued_for_deletion**() \|const\|
:ref:\`🔗\<class_Object_method_is_queued_for_deletion\>\`

Returns `true`{.docutils .literal} if the
:ref:\`Node.queue_free()\<class_Node_method_queue_free\>\` method was
called for the object.

------------------------------------------------------------------------

\|void\| **notification**(what: :ref:\`int\<class_int\>\`, reversed:
:ref:\`bool\<class_bool\>\` = false)
:ref:\`🔗\<class_Object_method_notification\>\`

Sends the given `what`{.docutils .literal} notification to all classes
inherited by the object, triggering calls to
:ref:\`_notification()\<class_Object_private_method__notification\>\`,
starting from the highest ancestor (the **Object** class) and going down
to the object\'s script.

If `reversed`{.docutils .literal} is `true`{.docutils .literal}, the
call order is reversed.

------------------------------------------------------------------------

\|void\| **notify_property_list_changed**()
:ref:\`🔗\<class_Object_method_notify_property_list_changed\>\`

Emits the
:ref:\`property_list_changed\<class_Object_signal_property_list_changed\>\`
signal. This is mainly used to refresh the editor, so that the Inspector
and editor plugins are properly updated.

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **property_can_revert**(property:
:ref:\`StringName\<class_StringName\>\`) \|const\|
:ref:\`🔗\<class_Object_method_property_can_revert\>\`

Returns `true`{.docutils .literal} if the given `property`{.docutils
.literal} has a custom default value. Use
:ref:\`property_get_revert()\<class_Object_method_property_get_revert\>\`
to get the `property`{.docutils .literal}\'s default value.

**Note:** This method is used by the Inspector dock to display a revert
icon. The object must implement
:ref:\`_property_can_revert()\<class_Object_private_method__property_can_revert\>\`
to customize the default value. If
:ref:\`_property_can_revert()\<class_Object_private_method__property_can_revert\>\`
is not implemented, this method returns `false`{.docutils .literal}.

------------------------------------------------------------------------

:ref:\`Variant\<class_Variant\>\` **property_get_revert**(property:
:ref:\`StringName\<class_StringName\>\`) \|const\|
:ref:\`🔗\<class_Object_method_property_get_revert\>\`

Returns the custom default value of the given `property`{.docutils
.literal}. Use
:ref:\`property_can_revert()\<class_Object_method_property_can_revert\>\`
to check if the `property`{.docutils .literal} has a custom default
value.

**Note:** This method is used by the Inspector dock to display a revert
icon. The object must implement
:ref:\`_property_get_revert()\<class_Object_private_method__property_get_revert\>\`
to customize the default value. If
:ref:\`_property_get_revert()\<class_Object_private_method__property_get_revert\>\`
is not implemented, this method returns `null`{.docutils .literal}.

------------------------------------------------------------------------

\|void\| **remove_meta**(name: :ref:\`StringName\<class_StringName\>\`)
:ref:\`🔗\<class_Object_method_remove_meta\>\`

Removes the given entry `name`{.docutils .literal} from the object\'s
metadata. See also :ref:\`has_meta()\<class_Object_method_has_meta\>\`,
:ref:\`get_meta()\<class_Object_method_get_meta\>\` and
:ref:\`set_meta()\<class_Object_method_set_meta\>\`.

**Note:** A metadata\'s name must be a valid identifier as per
:ref:\`StringName.is_valid_identifier()\<class_StringName_method_is_valid_identifier\>\`
method.

**Note:** Metadata that has a name starting with an underscore
(`_`{.docutils .literal}) is considered editor-only. Editor-only
metadata is not displayed in the Inspector and should not be edited,
although it can still be found by this method.

------------------------------------------------------------------------

\|void\| **remove_user_signal**(signal:
:ref:\`StringName\<class_StringName\>\`)
:ref:\`🔗\<class_Object_method_remove_user_signal\>\`

Removes the given user signal `signal`{.docutils .literal} from the
object. See also
:ref:\`add_user_signal()\<class_Object_method_add_user_signal\>\` and
:ref:\`has_user_signal()\<class_Object_method_has_user_signal\>\`.

------------------------------------------------------------------------

\|void\| **set**(property: :ref:\`StringName\<class_StringName\>\`,
value: :ref:\`Variant\<class_Variant\>\`)
:ref:\`🔗\<class_Object_method_set\>\`

Assigns `value`{.docutils .literal} to the given `property`{.docutils
.literal}. If the property does not exist or the given `value`{.docutils
.literal}\'s type doesn\'t match, nothing happens.

**Note:** In C#, `property`{.docutils .literal} must be in snake_case
when referring to built-in Godot properties. Prefer using the names
exposed in the `PropertyName`{.docutils .literal} class to avoid
allocating a new :ref:\`StringName\<class_StringName\>\` on each call.

------------------------------------------------------------------------

\|void\| **set_block_signals**(enable: :ref:\`bool\<class_bool\>\`)
:ref:\`🔗\<class_Object_method_set_block_signals\>\`

If set to `true`{.docutils .literal}, the object becomes unable to emit
signals. As such,
:ref:\`emit_signal()\<class_Object_method_emit_signal\>\` and signal
connections will not work, until it is set to `false`{.docutils
.literal}.

------------------------------------------------------------------------

\|void\| **set_deferred**(property:
:ref:\`StringName\<class_StringName\>\`, value:
:ref:\`Variant\<class_Variant\>\`)
:ref:\`🔗\<class_Object_method_set_deferred\>\`

Assigns `value`{.docutils .literal} to the given `property`{.docutils
.literal}, at the end of the current frame. This is equivalent to
calling :ref:\`set()\<class_Object_method_set\>\` through
:ref:\`call_deferred()\<class_Object_method_call_deferred\>\`.

**Note:** In C#, `property`{.docutils .literal} must be in snake_case
when referring to built-in Godot properties. Prefer using the names
exposed in the `PropertyName`{.docutils .literal} class to avoid
allocating a new :ref:\`StringName\<class_StringName\>\` on each call.

------------------------------------------------------------------------

\|void\| **set_indexed**(property_path:
:ref:\`NodePath\<class_NodePath\>\`, value:
:ref:\`Variant\<class_Variant\>\`)
:ref:\`🔗\<class_Object_method_set_indexed\>\`

Assigns a new `value`{.docutils .literal} to the property identified by
the `property_path`{.docutils .literal}. The path should be a
:ref:\`NodePath\<class_NodePath\>\` relative to this object, and can use
the colon character (`:`{.docutils .literal}) to access nested
properties.

**Note:** In C#, `property_path`{.docutils .literal} must be in
snake_case when referring to built-in Godot properties. Prefer using the
names exposed in the `PropertyName`{.docutils .literal} class to avoid
allocating a new :ref:\`StringName\<class_StringName\>\` on each call.

------------------------------------------------------------------------

\|void\| **set_message_translation**(enable:
:ref:\`bool\<class_bool\>\`)
:ref:\`🔗\<class_Object_method_set_message_translation\>\`

If set to `true`{.docutils .literal}, allows the object to translate
messages with :ref:\`tr()\<class_Object_method_tr\>\` and
:ref:\`tr_n()\<class_Object_method_tr_n\>\`. Enabled by default. See
also
:ref:\`can_translate_messages()\<class_Object_method_can_translate_messages\>\`.

------------------------------------------------------------------------

\|void\| **set_meta**(name: :ref:\`StringName\<class_StringName\>\`,
value: :ref:\`Variant\<class_Variant\>\`)
:ref:\`🔗\<class_Object_method_set_meta\>\`

Adds or changes the entry `name`{.docutils .literal} inside the
object\'s metadata. The metadata `value`{.docutils .literal} can be any
:ref:\`Variant\<class_Variant\>\`, although some types cannot be
serialized correctly.

If `value`{.docutils .literal} is `null`{.docutils .literal}, the entry
is removed. This is the equivalent of using
:ref:\`remove_meta()\<class_Object_method_remove_meta\>\`. See also
:ref:\`has_meta()\<class_Object_method_has_meta\>\` and
:ref:\`get_meta()\<class_Object_method_get_meta\>\`.

**Note:** A metadata\'s name must be a valid identifier as per
:ref:\`StringName.is_valid_identifier()\<class_StringName_method_is_valid_identifier\>\`
method.

**Note:** Metadata that has a name starting with an underscore
(`_`{.docutils .literal}) is considered editor-only. Editor-only
metadata is not displayed in the Inspector and should not be edited,
although it can still be found by this method.

------------------------------------------------------------------------

\|void\| **set_script**(script: :ref:\`Variant\<class_Variant\>\`)
:ref:\`🔗\<class_Object_method_set_script\>\`

Attaches `script`{.docutils .literal} to the object, and instantiates
it. As a result, the script\'s
:ref:\`_init()\<class_Object_private_method__init\>\` is called. A
:ref:\`Script\<class_Script\>\` is used to extend the object\'s
functionality.

If a script already exists, its instance is detached, and its property
values and state are lost. Built-in property values are still kept.

------------------------------------------------------------------------

\|void\| **set_translation_domain**(domain:
:ref:\`StringName\<class_StringName\>\`)
:ref:\`🔗\<class_Object_method_set_translation_domain\>\`

Sets the name of the translation domain used by
:ref:\`tr()\<class_Object_method_tr\>\` and
:ref:\`tr_n()\<class_Object_method_tr_n\>\`. See also
:ref:\`TranslationServer\<class_TranslationServer\>\`.

------------------------------------------------------------------------

:ref:\`String\<class_String\>\` **to_string**()
:ref:\`🔗\<class_Object_method_to_string\>\`

Returns a :ref:\`String\<class_String\>\` representing the object.
Defaults to `"<ClassName#RID>"`{.docutils .literal}. Override
:ref:\`_to_string()\<class_Object_private_method__to_string\>\` to
customize the string representation of the object.

------------------------------------------------------------------------

:ref:\`String\<class_String\>\` **tr**(message:
:ref:\`StringName\<class_StringName\>\`, context:
:ref:\`StringName\<class_StringName\>\` = &\"\") \|const\|
:ref:\`🔗\<class_Object_method_tr\>\`

Translates a `message`{.docutils .literal}, using the translation
catalogs configured in the Project Settings. Further `context`{.docutils
.literal} can be specified to help with the translation. Note that most
:ref:\`Control\<class_Control\>\` nodes automatically translate their
strings, so this method is mostly useful for formatted strings or custom
drawn text.

If
:ref:\`can_translate_messages()\<class_Object_method_can_translate_messages\>\`
is `false`{.docutils .literal}, or no translation is available, this
method returns the `message`{.docutils .literal} without changes. See
:ref:\`set_message_translation()\<class_Object_method_set_message_translation\>\`.

For detailed examples, see :doc:\`Internationalizing games
\<../tutorials/i18n/internationalizing_games\>\`.

**Note:** This method can\'t be used without an **Object** instance, as
it requires the
:ref:\`can_translate_messages()\<class_Object_method_can_translate_messages\>\`
method. To translate strings in a static context, use
:ref:\`TranslationServer.translate()\<class_TranslationServer_method_translate\>\`.

------------------------------------------------------------------------

:ref:\`String\<class_String\>\` **tr_n**(message:
:ref:\`StringName\<class_StringName\>\`, plural_message:
:ref:\`StringName\<class_StringName\>\`, n: :ref:\`int\<class_int\>\`,
context: :ref:\`StringName\<class_StringName\>\` = &\"\") \|const\|
:ref:\`🔗\<class_Object_method_tr_n\>\`

Translates a `message`{.docutils .literal} or `plural_message`{.docutils
.literal}, using the translation catalogs configured in the Project
Settings. Further `context`{.docutils .literal} can be specified to help
with the translation.

If
:ref:\`can_translate_messages()\<class_Object_method_can_translate_messages\>\`
is `false`{.docutils .literal}, or no translation is available, this
method returns `message`{.docutils .literal} or
`plural_message`{.docutils .literal}, without changes. See
:ref:\`set_message_translation()\<class_Object_method_set_message_translation\>\`.

The `n`{.docutils .literal} is the number, or amount, of the message\'s
subject. It is used by the translation system to fetch the correct
plural form for the current language.

For detailed examples, see :doc:\`Localization using gettext
\<../tutorials/i18n/localization_using_gettext\>\`.

**Note:** Negative and :ref:\`float\<class_float\>\` numbers may not
properly apply to some countable subjects. It\'s recommended to handle
these cases with :ref:\`tr()\<class_Object_method_tr\>\`.

**Note:** This method can\'t be used without an **Object** instance, as
it requires the
:ref:\`can_translate_messages()\<class_Object_method_can_translate_messages\>\`
method. To translate strings in a static context, use
:ref:\`TranslationServer.translate_plural()\<class_TranslationServer_method_translate_plural\>\`.
:::
::::::::::
:::::::::::
