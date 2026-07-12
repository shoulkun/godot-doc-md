::::: document
  ------------- ------
  github_url:   hide
  ------------- ------

:::: {#visualshadernodefaceforward .section}
[]{#class-visualshadernodefaceforward}

# VisualShaderNodeFaceForward

**Inherits:**
:ref:\`VisualShaderNodeVectorBase\<class_VisualShaderNodeVectorBase\>\`
**\<** :ref:\`VisualShaderNode\<class_VisualShaderNode\>\` **\<**
:ref:\`Resource\<class_Resource\>\` **\<**
:ref:\`RefCounted\<class_RefCounted\>\` **\<**
:ref:\`Object\<class_Object\>\`

Returns the vector that points in the same direction as a reference
vector within the visual shader graph.

::: {#description .classref-introduction-group .section}
## Description

Translates to `faceforward(N, I, Nref)`{.docutils .literal} in the
shader language. The function has three vector parameters: `N`{.docutils
.literal}, the vector to orient, `I`{.docutils .literal}, the incident
vector, and `Nref`{.docutils .literal}, the reference vector. If the dot
product of `I`{.docutils .literal} and `Nref`{.docutils .literal} is
smaller than zero the return value is `N`{.docutils .literal}.
Otherwise, [`-N`{.docutils .literal}](.pre) is returned.
:::
::::
:::::
