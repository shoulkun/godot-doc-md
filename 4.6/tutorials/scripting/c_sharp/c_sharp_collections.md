::::::::::: {#c-collections .document}
[]{#doc-c-sharp-collections}

# C# collections {#c-collections .title}

The .NET base class library contains multiple collection types that can
be used to store and manipulate data. Godot also provide some collection
types that are tightly integrated with the rest of the engine.

:::: {#choose-a-collection .section}
# Choose a collection

The main difference between the [.NET
collections](https://learn.microsoft.com/en-us/dotnet/standard/collections/){.reference
.external} and the Godot collections is that the .NET collections are
implemented in C# while the Godot collections are implemented in C++ and
the Godot C# API is a wrapper over it, this is an important distinction
since it means every operation on a Godot collection requires marshaling
which can be expensive especially inside a loop.

Due to the performance implications, using Godot collections is only
recommended when absolutely necessary (such as interacting with the
Godot API). Godot only understands its own collection types, so it\'s
required to use them when talking to the engine.

If you have a collection of elements that don\'t need to be passed to a
Godot API, using a .NET collection would be more performant.

::: {.admonition .tip}
Tip

It\'s also possible to convert between .NET collections and Godot
collections. The Godot collections contain constructors from generic
.NET collection interfaces that copy their elements, and the Godot
collections can be used with the
[LINQ](https://learn.microsoft.com/en-us/dotnet/standard/linq){.reference
.external} `ToList`{.docutils .literal}, `ToArray`{.docutils .literal}
and `ToDictionary`{.docutils .literal} methods. But keep in mind this
conversion requires marshaling every element in the collection and
copies it to a new collection so it can be expensive.
:::

Despite this, the Godot collections are optimized to try and avoid
unnecessary marshaling, so methods like `Sort`{.docutils .literal} or
`Reverse`{.docutils .literal} are implemented with a single interop call
and don\'t need to marshal every element. Keep an eye out for generic
APIs that take collection interfaces like
[LINQ](https://learn.microsoft.com/en-us/dotnet/standard/linq){.reference
.external} because every method requires iterating the collection and,
therefore, marshaling every element. Prefer using the instance methods
of the Godot collections when possible.

To choose which collection type to use for each situation, consider the
following questions:

- Does your collection need to interact with the Godot engine? (e.g.:
  the type of an exported property, calling a Godot method).

  > - If yes, since Godot only supports
  >   :ref:\`c_sharp_variant_compatible_types\`, use a Godot collection.
  > - If not, consider [choosing an appropriate .NET
  >   collection](https://learn.microsoft.com/en-us/dotnet/standard/collections/selecting-a-collection-class){.reference
  >   .external}.

- Do you need a Godot collection that represents a list or sequential
  set of data?

  > - Godot :ref:\`arrays \<doc_c_sharp_collections_array\>\` are
  >   similar to the C# collection `List<T>`{.docutils .literal}.
  > - Godot :ref:\`packed arrays
  >   \<doc_c_sharp_collections_packedarray\>\` are more
  >   memory-efficient arrays, in C# use one of the supported
  >   `System.Array`{.docutils .literal} types.

- Do you need a Godot collection that maps a set of keys to a set of
  values?

  > - Godot :ref:\`dictionaries \<doc_c_sharp_collections_dictionary\>\`
  >   store pairs of keys and values and allow easy access to the values
  >   by their associated key.
::::

:::::::: {#godot-collections .section}
# Godot collections

::: {#packedarray .section}
[]{#doc-c-sharp-collections-packedarray}

## PackedArray

Godot packed arrays are implemented as an array of a specific type,
allowing it to be more tightly packed as each element has the size of
the specific type, not `Variant`{.docutils .literal}.

In C#, packed arrays are replaced by `System.Array`{.docutils .literal}:

  -------------------------------------------------------------------------------------
  GDScript                         C#
  -------------------------------- ----------------------------------------------------
  `PackedByteArray`{.docutils      `byte[]`{.docutils .literal}
  .literal}                        

  `PackedInt32Array`{.docutils     `int[]`{.docutils .literal}
  .literal}                        

  `PackedInt64Array`{.docutils     `long[]`{.docutils .literal}
  .literal}                        

  `PackedFloat32Array`{.docutils   `float[]`{.docutils .literal}
  .literal}                        

  `PackedFloat64Array`{.docutils   `double[]`{.docutils .literal}
  .literal}                        

  `PackedStringArray`{.docutils    `string[]`{.docutils .literal}
  .literal}                        

  `PackedVector2Array`{.docutils   `Vector2[]`{.docutils .literal}
  .literal}                        

  `PackedVector3Array`{.docutils   `Vector3[]`{.docutils .literal}
  .literal}                        

  `PackedVector4Array`{.docutils   `Vector4[]`{.docutils .literal}
  .literal}                        

  `PackedColorArray`{.docutils     `Color[]`{.docutils .literal}
  .literal}                        
  -------------------------------------------------------------------------------------

Other C# arrays are not supported by the Godot C# API since a packed
array equivalent does not exist. See the list of
:ref:\`c_sharp_variant_compatible_types\`.
:::

:::: {#array .section}
[]{#doc-c-sharp-collections-array}

## Array

Godot arrays are implemented as an array of `Variant`{.docutils
.literal} and can contain several elements of any type. In C#, the
equivalent type is `Godot.Collections.Array`{.docutils .literal}.

The generic `Godot.Collections.Array<T>`{.docutils .literal} type allows
restricting the element type to a :ref:\`Variant-compatible type
\<c_sharp_variant_compatible_types\>\`.

An untyped `Godot.Collections.Array`{.docutils .literal} can be
converted to a typed array using the
[`Godot.Collections.Array<T>(Godot.Collections.Array)`{.docutils
.literal}](.pre) constructor.

::: {.admonition .note}
Note

Despite the name, Godot arrays are more similar to the C# collection
`List<T>`{.docutils .literal} than `System.Array`{.docutils .literal}.
Their size is not fixed and can grow or shrink as elements are
added/removed from the collection.
:::

List of Godot\'s Array methods and their equivalent in C#:

  ---------------------------------------------------------------------------------------------------------------------------------------------------------------
  GDScript               C#
  ---------------------- ----------------------------------------------------------------------------------------------------------------------------------------
  all                    [System.Linq.Enumerable.All](https://learn.microsoft.com/en-us/dotnet/api/system.linq.enumerable.all){.reference .external}

  any                    [System.Linq.Enumerable.Any](https://learn.microsoft.com/en-us/dotnet/api/system.linq.enumerable.any){.reference .external}

  append                 Add

  append_array           AddRange

  assign                 Clear and AddRange

  back                   [`Array[^1]`{.docutils .literal}]{.pre} or
                         [System.Linq.Enumerable.Last](https://learn.microsoft.com/en-us/dotnet/api/system.linq.enumerable.last){.reference .external} or
                         [System.Linq.Enumerable.LastOrDefault](https://learn.microsoft.com/en-us/dotnet/api/system.linq.enumerable.lastordefault){.reference
                         .external}

  bsearch                BinarySearch

  bsearch_custom         N/A

  clear                  Clear

  count                  [System.Linq.Enumerable.Count](https://learn.microsoft.com/en-us/dotnet/api/system.linq.enumerable.count){.reference .external}

  duplicate              Duplicate

  erase                  Remove

  fill                   Fill

  filter                 Use [System.Linq.Enumerable.Where](https://learn.microsoft.com/en-us/dotnet/api/system.linq.enumerable.where){.reference .external}

  find                   IndexOf

  front                  `Array[0]`{.docutils .literal} or
                         [System.Linq.Enumerable.First](https://learn.microsoft.com/en-us/dotnet/api/system.linq.enumerable.first){.reference .external} or
                         [System.Linq.Enumerable.FirstOrDefault](https://learn.microsoft.com/en-us/dotnet/api/system.linq.enumerable.firstordefault){.reference
                         .external}

  get_typed_builtin      N/A

  get_typed_class_name   N/A

  get_typed_script       N/A

  has                    Contains

  hash                   GD.Hash

  insert                 Insert

  is_empty               Use `Count == 0`{.docutils .literal}

  is_read_only           IsReadOnly

  is_same_typed          N/A

  is_typed               N/A

  make_read_only         MakeReadOnly

  map                    [System.Linq.Enumerable.Select](https://learn.microsoft.com/en-us/dotnet/api/system.linq.enumerable.select){.reference .external}

  max                    Max

  min                    Min

  pick_random            PickRandom (Consider using [System.Random](https://learn.microsoft.com/en-us/dotnet/api/system.random){.reference .external})

  pop_at                 `Array[i]`{.docutils .literal} with `RemoveAt(i)`{.docutils .literal}

  pop_back               [`Array[^1]`{.docutils .literal}]{.pre} with `RemoveAt(Count - 1)`{.docutils .literal}

  pop_front              `Array[0]`{.docutils .literal} with `RemoveAt(0)`{.docutils .literal}

  push_back              `Insert(Count, item)`{.docutils .literal}

  push_front             `Insert(0, item)`{.docutils .literal}

  reduce                 [System.Linq.Enumerable.Aggregate](https://learn.microsoft.com/en-us/dotnet/api/system.linq.enumerable.aggregate){.reference .external}

  remove_at              RemoveAt

  resize                 Resize

  reverse                Reverse

  rfind                  LastIndexOf

  shuffle                Shuffle

  size                   Count

  slice                  Slice

  sort                   Sort

  sort_custom            [System.Linq.Enumerable.OrderBy](https://learn.microsoft.com/en-us/dotnet/api/system.linq.enumerable.orderby){.reference .external}

  operator !=            !RecursiveEqual

  operator +             operator +

  operator \<            N/A

  operator \<=           N/A

  operator ==            RecursiveEqual

  operator \>            N/A

  operator \>=           N/A

  operator \[\]          Array\[int\] indexer
  ---------------------------------------------------------------------------------------------------------------------------------------------------------------
::::

:::: {#dictionary .section}
[]{#doc-c-sharp-collections-dictionary}

## Dictionary

Godot dictionaries are implemented as a dictionary with
`Variant`{.docutils .literal} keys and values. In C#, the equivalent
type is `Godot.Collections.Dictionary`{.docutils .literal}.

The generic `Godot.Collections.Dictionary<TKey, TValue>`{.docutils
.literal} type allows restricting the key and value types to a
:ref:\`Variant-compatible type \<c_sharp_variant_compatible_types\>\`.

An untyped `Godot.Collections.Dictionary`{.docutils .literal} can be
converted to a typed dictionary using the
`Godot.Collections.Dictionary<TKey, `{.docutils
.literal}[`TValue>(Godot.Collections.Dictionary)`{.docutils
.literal}](.pre) constructor.

::: {.admonition .tip}
Tip

If you need a dictionary where the key is typed but not the value, use
`Variant`{.docutils .literal} as the `TValue`{.docutils .literal}
generic parameter of the typed dictionary.

``` {.code .csharp .last .literal-block}

// The keys must be string, but the values can be any Variant-compatible type.
var dictionary = new Godot.Collections.Dictionary<string, Variant>();
```
:::

List of Godot\'s Dictionary methods and their equivalent in C#:

  -----------------------------------------------------------------------
  GDScript            C#
  ------------------- ---------------------------------------------------
  clear               Clear

  duplicate           Duplicate

  erase               Remove

  find_key            N/A

  get                 Dictionary\[Variant\] indexer or TryGetValue

  has                 ContainsKey

  has_all             N/A

  hash                GD.Hash

  is_empty            Use `Count == 0`{.docutils .literal}

  is_read_only        IsReadOnly

  keys                Keys

  make_read_only      MakeReadOnly

  merge               Merge

  size                Count

  values              Values

  operator !=         !RecursiveEqual

  operator ==         RecursiveEqual

  operator \[\]       Dictionary\[Variant\] indexer, Add or TryGetValue
  -----------------------------------------------------------------------
::::
::::::::
:::::::::::
