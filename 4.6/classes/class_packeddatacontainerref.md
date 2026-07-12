::::::: document
  ------------- ------
  github_url:   hide
  ------------- ------

:::::: {#packeddatacontainerref .section}
[]{#class-packeddatacontainerref}

# PackedDataContainerRef

**Deprecated:** Use
:ref:\`@GlobalScope.var_to_bytes()\<class_@GlobalScope_method_var_to_bytes\>\`
or :ref:\`FileAccess.store_var()\<class_FileAccess_method_store_var\>\`
instead. To enable data compression, use
:ref:\`PackedByteArray.compress()\<class_PackedByteArray_method_compress\>\`
or
:ref:\`FileAccess.open_compressed()\<class_FileAccess_method_open_compressed\>\`.

**Inherits:** :ref:\`RefCounted\<class_RefCounted\>\` **\<**
:ref:\`Object\<class_Object\>\`

An internal class used by
:ref:\`PackedDataContainer\<class_PackedDataContainer\>\` to pack nested
arrays and dictionaries.

::: {#description .classref-introduction-group .section}
## Description

When packing nested containers using
:ref:\`PackedDataContainer\<class_PackedDataContainer\>\`, they are
recursively packed into **PackedDataContainerRef** (only applies to
:ref:\`Array\<class_Array\>\` and
:ref:\`Dictionary\<class_Dictionary\>\`). Their data can be retrieved
the same way as from
:ref:\`PackedDataContainer\<class_PackedDataContainer\>\`.

``` literal-block

var packed = PackedDataContainer.new()
packed.pack([1, 2, 3, ["nested1", "nested2"], 4, 5, 6])

for element in packed:
    if element is PackedDataContainerRef:
        for subelement in element:
            print("::", subelement)
    else:
        print(element)
```

Prints:

``` {.code .text .literal-block}

1
2
3
::nested1
::nested2
4
5
6
```
:::

::: {#methods .classref-reftable-group .section}
## Methods

  --------------------------- -----------------------------------------------------------------------
  :ref:\`int\<class_int\>\`   :ref:\`size\<class_PackedDataContainerRef_method_size\>\`() \|const\|
  --------------------------- -----------------------------------------------------------------------
:::

------------------------------------------------------------------------

::: {#method-descriptions .classref-descriptions-group .section}
## Method Descriptions

:ref:\`int\<class_int\>\` **size**() \|const\|
:ref:\`🔗\<class_PackedDataContainerRef_method_size\>\`

Returns the size of the packed container (see
:ref:\`Array.size()\<class_Array_method_size\>\` and
:ref:\`Dictionary.size()\<class_Dictionary_method_size\>\`).
:::
::::::
:::::::
