::::: document
  ------------- ------
  github_url:   hide
  ------------- ------

:::: {#visualshadernodeouterproduct .section}
[]{#class-visualshadernodeouterproduct}

# VisualShaderNodeOuterProduct

**Inherits:** :ref:\`VisualShaderNode\<class_VisualShaderNode\>\` **\<**
:ref:\`Resource\<class_Resource\>\` **\<**
:ref:\`RefCounted\<class_RefCounted\>\` **\<**
:ref:\`Object\<class_Object\>\`

Calculates an outer product of two vectors within the visual shader
graph.

::: {#description .classref-introduction-group .section}
## Description

`OuterProduct`{.docutils .literal} treats the first parameter
`c`{.docutils .literal} as a column vector (matrix with one column) and
the second parameter `r`{.docutils .literal} as a row vector (matrix
with one row) and does a linear algebraic matrix multiply
`c * r`{.docutils .literal}, yielding a matrix whose number of rows is
the number of components in `c`{.docutils .literal} and whose number of
columns is the number of components in `r`{.docutils .literal}.
:::
::::
:::::
