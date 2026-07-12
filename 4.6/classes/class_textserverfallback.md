::::: document
  ------------- ------
  github_url:   hide
  ------------- ------

:::: {#textserverfallback .section}
[]{#class-textserverfallback}

# TextServerFallback

**Inherits:** :ref:\`TextServerExtension\<class_TextServerExtension\>\`
**\<** :ref:\`TextServer\<class_TextServer\>\` **\<**
:ref:\`RefCounted\<class_RefCounted\>\` **\<**
:ref:\`Object\<class_Object\>\`

A fallback implementation of Godot\'s text server, without support for
BiDi and complex text layout.

::: {#description .classref-introduction-group .section}
## Description

A fallback implementation of Godot\'s text server. This fallback is
faster than :ref:\`TextServerAdvanced\<class_TextServerAdvanced\>\` for
processing a lot of text, but it does not support BiDi and complex text
layout.

**Note:** This text server is not part of official Godot binaries. If
you want to use it, compile the engine with the option
`module_text_server_fb_enabled=yes`{.docutils .literal}. When building
with **TextServerFallback**, consider also disabling
:ref:\`TextServerAdvanced\<class_TextServerAdvanced\>\` with
`module_text_server_adv_enabled=no`{.docutils .literal} to reduce binary
size.
:::
::::
:::::
