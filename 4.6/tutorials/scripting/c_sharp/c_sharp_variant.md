::::::::: {#c-variant .document}
[]{#doc-c-sharp-variant}

# C# Variant {#c-variant .title}

For a detailed explanation of Variant in general, see the :ref:\`Variant
\<class_Variant\>\` documentation page.

`Godot.Variant`{.docutils .literal} is used to represent Godot\'s native
:ref:\`Variant \<class_Variant\>\` type. Any :ref:\`Variant-compatible
type \<c_sharp_variant_compatible_types\>\` can be converted from/to it.
We recommend avoiding `Godot.Variant`{.docutils .literal} unless it is
necessary to interact with untyped engine APIs. Take advantage of C#\'s
type safety when possible.

Converting from a Variant-compatible C# type to
`Godot.Variant`{.docutils .literal} can be done using implicit
conversions. There are also `CreateFrom`{.docutils .literal} method
overloads and the generic `Variant.From<T>`{.docutils .literal} methods.
Only the syntax is different: the behavior is the same.

``` {.code .csharp .literal-block}

int x = 42;
Variant numberVariant = x;
Variant helloVariant = "Hello, World!";

Variant numberVariant2 = Variant.CreateFrom(x);
Variant numberVariant3 = Variant.From(x);
```

Implicit conversions to `Godot.Variant`{.docutils .literal} make passing
variants as method arguments very convenient. For example, the third
argument of :ref:\`tween_property\<class_Tween_method_tween_property\>\`
specifying the final color of the tween is a `Godot.Variant`{.docutils
.literal}.

``` {.code .csharp .literal-block}

Tween tween = CreateTween();
tween.TweenProperty(GetNode("Sprite"), "modulate", Colors.Red, 1.0f);
```

Converting from `Godot.Variant`{.docutils .literal} to a C# type can be
done using explicit conversions. There are also
`Variant.As{TYPE}`{.docutils .literal} methods and the generic
`Variant.As<T>`{.docutils .literal} method. All of these behave the
same.

``` {.code .csharp .literal-block}

int number = (int)numberVariant;
string hello = (string)helloVariant;

int number2 = numberVariant.As<int>();
int number3 = numberVariant.AsInt32();
```

::: {.admonition .note}
Note

The `Variant.As{TYPE}`{.docutils .literal} methods are typically named
after C# types (`Int32`{.docutils .literal}), not C# keywords
(`int`{.docutils .literal}).
:::

If the Variant type doesn\'t match the conversion target type, the
consequences vary depending on the source and target values.

- The conversion may examine the value and return a similar but
  potentially unexpected value of the target type. For example, the
  string `"42a"`{.docutils .literal} may be converted to the integer
  `42`{.docutils .literal}.
- The default value of the target type may be returned.
- An empty array may be returned.
- An exception may be thrown.

Converting to the correct type avoids complicated behavior and should be
preferred.

The `Variant.Obj`{.docutils .literal} property returns a C#
`object`{.docutils .literal} with the correct value for any variant.
This may be useful when the type of Variant is completely unknown.
However, when possible, prefer more specific conversions.
`Variant.Obj`{.docutils .literal} evaluates a `switch`{.docutils
.literal} on `Variant.VariantType`{.docutils .literal} and it may not be
necessary. Also, if the result is a value type, it is boxed.

For example, if the potential for [`Variant.As<MyNode>()`{.docutils
.literal}](.pre) to throw an invalid cast exception isn\'t acceptable,
consider using a [`Variant.As<GodotObject>()`{.docutils
.literal}](.pre)` is MyNode n`{.docutils .literal} type pattern instead.

::: {.admonition .note}
Note

Since the Variant type in C# is a struct, it can\'t be null. To create a
\"null\" Variant, use the `default`{.docutils .literal} keyword or the
`Godot.Variant`{.docutils .literal} parameterless constructor.
:::

::::: {#variant-compatible-types .section}
[]{#c-sharp-variant-compatible-types}

# Variant-compatible types

A Variant-compatible type can be converted to and from a
`Godot.Variant`{.docutils .literal}. These C# types are
Variant-compatible:

- All the [built-in value
  types](https://docs.microsoft.com/en-us/dotnet/csharp/language-reference/keywords/built-in-types-table){.reference
  .external}, except `decimal`{.docutils .literal}, `nint`{.docutils
  .literal} and `nuint`{.docutils .literal}.
- `string`{.docutils .literal}.
- Classes derived from :ref:\`GodotObject \<class_Object\>\`.
- Collections types defined in the `Godot.Collections`{.docutils
  .literal} namespace.

Full list of Variant types and their equivalent C# type:

  ------------------------------------------------------------------------------------
  Variant.Type                     C# Type
  -------------------------------- ---------------------------------------------------
  `Nil`{.docutils .literal}        `null`{.docutils .literal} (Not a type)

  `Bool`{.docutils .literal}       `bool`{.docutils .literal}

  `Int`{.docutils .literal}        `long`{.docutils .literal} (Godot stores 64-bit
                                   integers in Variant)

  `Float`{.docutils .literal}      `double`{.docutils .literal} (Godot stores 64-bit
                                   floats in Variant)

  `String`{.docutils .literal}     `string`{.docutils .literal}

  `Vector2`{.docutils .literal}    `Godot.Vector2`{.docutils .literal}

  `Vector2I`{.docutils .literal}   `Godot.Vector2I`{.docutils .literal}

  `Rect2`{.docutils .literal}      `Godot.Rect2`{.docutils .literal}

  `Rect2I`{.docutils .literal}     `Godot.Rect2I`{.docutils .literal}

  `Vector3`{.docutils .literal}    `Godot.Vector3`{.docutils .literal}

  `Vector3I`{.docutils .literal}   `Godot.Vector3I`{.docutils .literal}

  `Transform2D`{.docutils          `Godot.Transform2D`{.docutils .literal}
  .literal}                        

  `Vector4`{.docutils .literal}    `Godot.Vector4`{.docutils .literal}

  `Vector4I`{.docutils .literal}   `Godot.Vector4I`{.docutils .literal}

  `Plane`{.docutils .literal}      `Godot.Plane`{.docutils .literal}

  `Quaternion`{.docutils .literal} `Godot.Quaternion`{.docutils .literal}

  `Aabb`{.docutils .literal}       `Godot.Aabb`{.docutils .literal}

  `Basis`{.docutils .literal}      `Godot.Basis`{.docutils .literal}

  `Transform3D`{.docutils          `Godot.Transform3D`{.docutils .literal}
  .literal}                        

  `Projection`{.docutils .literal} `Godot.Projection`{.docutils .literal}

  `Color`{.docutils .literal}      `Godot.Color`{.docutils .literal}

  `StringName`{.docutils .literal} `Godot.StringName`{.docutils .literal}

  `NodePath`{.docutils .literal}   `Godot.NodePath`{.docutils .literal}

  `Rid`{.docutils .literal}        `Godot.Rid`{.docutils .literal}

  `Object`{.docutils .literal}     `Godot.GodotObject`{.docutils .literal} or any
                                   derived type.

  `Callable`{.docutils .literal}   `Godot.Callable`{.docutils .literal}

  `Signal`{.docutils .literal}     `Godot.Signal`{.docutils .literal}

  `Dictionary`{.docutils .literal} `Godot.Collections.Dictionary`{.docutils .literal}

  `Array`{.docutils .literal}      `Godot.Collections.Array`{.docutils .literal}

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

  `PackedVector2Array`{.docutils   `Godot.Vector2[]`{.docutils .literal}
  .literal}                        

  `PackedVector3Array`{.docutils   `Godot.Vector3[]`{.docutils .literal}
  .literal}                        

  `PackedVector4Array`{.docutils   `Godot.Vector4[]`{.docutils .literal}
  .literal}                        

  `PackedColorArray`{.docutils     `Godot.Color[]`{.docutils .literal}
  .literal}                        
  ------------------------------------------------------------------------------------

::: {.admonition .warning}
Warning

Godot uses 64-bit integers and floats in Variant. Smaller integer and
float types such as `int`{.docutils .literal}, `short`{.docutils
.literal} and `float`{.docutils .literal} are supported since they can
fit in the bigger type. Be aware that when a conversion is performed,
using the wrong type will result in potential precision loss.
:::

::: {.admonition .warning}
Warning

Enums are supported by `Godot.Variant`{.docutils .literal} since their
underlying type is an integer type which are all compatible. However,
implicit conversions don\'t exist, enums must be manually converted to
their underlying integer type before they can converted to/from
`Godot.Variant`{.docutils .literal} or use the generic
`Variant.As<T>`{.docutils .literal} and `Variant.From<T>`{.docutils
.literal} methods to convert them.

``` {.code .csharp .last .literal-block}

enum MyEnum { A, B, C }

Variant variant1 = (int)MyEnum.A;
MyEnum enum1 = (MyEnum)(int)variant1;

Variant variant2 = Variant.From(MyEnum.A);
MyEnum enum2 = variant2.As<MyEnum>();
```
:::
:::::

::: {#using-variant-in-a-generic-context .section}
# Using Variant in a generic context

When using generics, you may be interested in restricting the generic
`T`{.docutils .literal} type to be only one of the Variant-compatible
types. This can be achieved using the `[MustBeVariant]`{.docutils
.literal} attribute.

``` {.code .csharp .literal-block}

public void MethodThatOnlySupportsVariants<[MustBeVariant] T>(T onlyVariant)
{
    // Do something with the Variant-compatible value.
}
```

Combined with the generic `Variant.From<T>`{.docutils .literal} allows
you to obtain an instance of `Godot.Variant`{.docutils .literal} from an
instance of a generic `T`{.docutils .literal} type. Then it can be used
in any API that only supports the `Godot.Variant`{.docutils .literal}
struct.

``` {.code .csharp .literal-block}

public void Method1<[MustBeVariant] T>(T variantCompatible)
{
    Variant variant = Variant.From(variantCompatible);
    Method2(variant);
}

public void Method2(Variant variant)
{
    // Do something with variant.
}
```

In order to invoke a method with a generic parameter annotated with the
`[MustBeVariant]`{.docutils .literal} attribute, the value must be a
Variant-compatible type or a generic `T`{.docutils .literal} type
annotated with the `[MustBeVariant]`{.docutils .literal} attribute as
well.

``` {.code .csharp .literal-block}

public class ObjectDerivedClass : GodotObject { }

public class NonObjectDerivedClass { }

public void Main<[MustBeVariant] T1, T2>(T1 someGeneric1, T2 someGeneric2)
{
    MyMethod(42); // Works because `int` is a Variant-compatible type.
    MyMethod(new ObjectDerivedClass()); // Works because any type that derives from `GodotObject` is a Variant-compatible type.
    MyMethod(new NonObjectDerivedClass()); // Does NOT work because the type is not Variant-compatible.
    MyMethod(someGeneric1); // Works because `T1` is annotated with the `[MustBeVariant]` attribute.
    MyMethod(someGeneric2); // Does NOT work because `T2` is NOT annotated with the `[MustBeVariant]` attribute.
}

public void MyMethod<[MustBeVariant] T>(T variant)
{
    // Do something with variant.
}
```
:::
:::::::::
