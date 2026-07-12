::::::: {#c-language-features .document}
[]{#doc-c-sharp-features}

# C# language features {#c-language-features .title}

This page provides an overview of the commonly used features of both C#
and Godot and how they are used together.

::: {#type-conversion-and-casting .section}
[]{#doc-c-sharp-features-type-conversion-and-casting}

# Type conversion and casting

C# is a statically typed language. Therefore, you can\'t do the
following:

``` {.code .csharp .literal-block}

var mySprite = GetNode("MySprite");
mySprite.SetFrame(0);
```

The method `GetNode()`{.docutils .literal} returns a `Node`{.docutils
.literal} instance. You must explicitly convert it to the desired
derived type, `Sprite2D`{.docutils .literal} in this case.

For this, you have various options in C#.

**Casting and Type Checking**

Throws `InvalidCastException`{.docutils .literal} if the returned node
cannot be cast to Sprite2D. You would use it instead of the
`as`{.docutils .literal} operator if you are pretty sure it won\'t fail.

``` {.code .csharp .literal-block}

Sprite2D mySprite = (Sprite2D)GetNode("MySprite");
mySprite.SetFrame(0);
```

**Using the AS operator**

The `as`{.docutils .literal} operator returns `null`{.docutils .literal}
if the node cannot be cast to Sprite2D, and for that reason, it cannot
be used with value types.

``` {.code .csharp .literal-block}

Sprite2D mySprite = GetNode("MySprite") as Sprite2D;
// Only call SetFrame() if mySprite is not null
mySprite?.SetFrame(0);
```

**Using the generic methods**

Generic methods are also provided to make this type conversion
transparent.

[`GetNode<T>()`{.docutils .literal}](.pre) casts the node before
returning it. It will throw an `InvalidCastException`{.docutils
.literal} if the node cannot be cast to the desired type.

``` {.code .csharp .literal-block}

Sprite2D mySprite = GetNode<Sprite2D>("MySprite");
mySprite.SetFrame(0);
```

[`GetNodeOrNull<T>()`{.docutils .literal}](.pre) uses the `as`{.docutils
.literal} operator and will return `null`{.docutils .literal} if the
node cannot be cast to the desired type.

``` {.code .csharp .literal-block}

Sprite2D mySprite = GetNodeOrNull<Sprite2D>("MySprite");
// Only call SetFrame() if mySprite is not null
mySprite?.SetFrame(0);
```

**Type checking using the IS operator**

To check if the node can be cast to Sprite2D, you can use the
`is`{.docutils .literal} operator. The `is`{.docutils .literal} operator
returns false if the node cannot be cast to Sprite2D, otherwise it
returns true. Note that when the `is`{.docutils .literal} operator is
used against `null`{.docutils .literal} the result is always going to be
`false`{.docutils .literal}.

``` {.code .csharp .literal-block}

if (GetNode("MySprite") is Sprite2D)
{
    // Yup, it's a Sprite2D!
}

if (null is Sprite2D)
{
    // This block can never happen.
}
```

You can also declare a new variable to conditionally store the result of
the cast if the `is`{.docutils .literal} operator returns
`true`{.docutils .literal}.

``` {.code .csharp .literal-block}

if (GetNode("MySprite") is Sprite2D mySprite)
{
    // The mySprite variable only exists inside this block, and it's never null.
    mySprite.SetFrame(0);
}
```

For more advanced type checking, you can look into [Pattern
Matching](https://docs.microsoft.com/en-us/dotnet/csharp/pattern-matching){.reference
.external}.
:::

::::: {#preprocessor-defines .section}
# Preprocessor defines

Godot has a set of defines that allow you to change your C# code
depending on the environment you are compiling to.

::: {#examples .section}
## Examples

For example, you can change code based on the platform:

``` {.code .csharp .literal-block}

    public override void _Ready()
    {
#if (GODOT_MOBILE || GODOT_WEB)
        // Use simple objects when running on less powerful systems.
        SpawnSimpleObjects();
#else
        SpawnComplexObjects();
#endif
    }
```

Or you can detect which engine your code is in, useful for making
cross-engine libraries:

``` {.code .csharp .literal-block}

    public void MyPlatformPrinter()
    {
#if GODOT
        GD.Print("This is Godot.");
#elif UNITY_5_3_OR_NEWER
        print("This is Unity.");
#else
        throw new NotSupportedException("Only Godot and Unity are supported.");
#endif
    }
```

Or you can write scripts that target multiple Godot versions and take
advantage of features that are only available on some of those versions:

``` {.code .csharp .literal-block}

    public void UseCoolFeature()
    {
#if GODOT4_3_OR_GREATER || GODOT4_2_2_OR_GREATER
        // Use CoolFeature, that was added to Godot in 4.3 and cherry-picked into 4.2.2, here.
#else
        // Use a workaround for the absence of CoolFeature here.
#endif
    }
```
:::

::: {#full-list-of-defines .section}
## Full list of defines

- `GODOT`{.docutils .literal} is always defined for Godot projects.

- `TOOLS`{.docutils .literal} is defined when building with the Debug
  configuration (editor and editor player).

- `GODOT_REAL_T_IS_DOUBLE`{.docutils .literal} is defined when the
  `GodotFloat64`{.docutils .literal} property is set to `true`{.docutils
  .literal}.

- One of `GODOT_LINUXBSD`{.docutils .literal}, `GODOT_WINDOWS`{.docutils
  .literal}, `GODOT_OSX`{.docutils .literal}, `GODOT_ANDROID`{.docutils
  .literal}, `GODOT_IOS`{.docutils .literal}, `GODOT_WEB`{.docutils
  .literal} depending on the OS. These names may change in the future.
  These are created from the `get_name()`{.docutils .literal} method of
  the :ref:\`OS \<class_OS\>\` singleton, but not every possible OS the
  method returns is an OS that Godot with .NET runs on.

- `GODOTX`{.docutils .literal}, `GODOTX_Y`{.docutils .literal},
  `GODOTX_Y_Z`{.docutils .literal}, `GODOTx_OR_GREATER`{.docutils
  .literal}, `GODOTX_y_OR_GREATER`{.docutils .literal}, and
  `GODOTX_Y_z_OR_GREATER`{.docutils .literal}, where `X`{.docutils
  .literal}, `Y`{.docutils .literal}, and `Z`{.docutils .literal} are
  replaced by the current major, minor and patch version of Godot.
  `x`{.docutils .literal}, `y`{.docutils .literal}, and `z`{.docutils
  .literal} are replaced by all values from 0 to the current version
  number for that component.

  ::: {.admonition .note}
  Note

  These defines were first added in Godot 4.0.4 and 4.1. Version defines
  for prior versions do not exist, regardless of the current Godot
  version.
  :::

  For example: Godot 4.0.5 defines `GODOT4`{.docutils .literal},
  `GODOT4_OR_GREATER`{.docutils .literal}, `GODOT4_0`{.docutils
  .literal}, `GODOT4_0_OR_GREATER`{.docutils .literal},
  `GODOT4_0_5`{.docutils .literal}, `GODOT4_0_4_OR_GREATER`{.docutils
  .literal}, and `GODOT4_0_5_OR_GREATER`{.docutils .literal}. Godot
  4.3.2 defines `GODOT4`{.docutils .literal},
  `GODOT4_OR_GREATER`{.docutils .literal}, `GODOT4_3`{.docutils
  .literal}, `GODOT4_0_OR_GREATER`{.docutils .literal},
  `GODOT4_1_OR_GREATER`{.docutils .literal},
  `GODOT4_2_OR_GREATER`{.docutils .literal},
  `GODOT4_3_OR_GREATER`{.docutils .literal}, `GODOT4_3_2`{.docutils
  .literal}, `GODOT4_3_0_OR_GREATER`{.docutils .literal},
  `GODOT4_3_1_OR_GREATER`{.docutils .literal}, and
  `GODOT4_3_2_OR_GREATER`{.docutils .literal}.

When **exporting**, the following may also be defined depending on the
export features:

- One of `GODOT_PC`{.docutils .literal}, `GODOT_MOBILE`{.docutils
  .literal}, or `GODOT_WEB`{.docutils .literal} depending on the
  platform type.
- One of `GODOT_WINDOWS`{.docutils .literal}, `GODOT_LINUXBSD`{.docutils
  .literal}, `GODOT_MACOS`{.docutils .literal},
  `GODOT_ANDROID`{.docutils .literal}, `GODOT_IOS`{.docutils .literal},
  or `GODOT_WEB`{.docutils .literal} depending on the platform.

To see an example project, see the OS testing demo:
[https://github.com/godotengine/godot-demo-projects/tree/master/misc/os_test](https://github.com/godotengine/godot-demo-projects/tree/master/misc/os_test){.reference
.external}
:::
:::::
:::::::
