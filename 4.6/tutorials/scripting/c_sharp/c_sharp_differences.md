::::::::::::::::::::::::::::::::::: {#c-api-differences-to-gdscript .document}
[]{#doc-c-sharp-differences}

# C# API differences to GDScript {#c-api-differences-to-gdscript .title}

This is an (incomplete) list of API differences between C# and GDScript.

::: {#general-differences .section}
# General differences

As explained in :ref:\`doc_c_sharp_general_differences\`,
`PascalCase`{.docutils .literal} is used to access Godot APIs in C#
instead of the `snake_case`{.docutils .literal} used by GDScript and
C++. Where possible, fields and getters/setters have been converted to
properties. In general, the C# Godot API strives to be as idiomatic as
is reasonably possible. See the :ref:\`doc_c_sharp_styleguide\`, which
we encourage you to also use for your own C# code.

In GDScript, the setters/getters of a property can be called directly,
although this is not encouraged. In C#, only the property is defined.
For example, to translate the GDScript code
[`x.set_name("Friend")`{.docutils .literal}](.pre) to C#, write
`x.Name = "Friend";`{.docutils .literal}.

A C# IDE will provide intellisense, which is extremely useful when
figuring out renamed C# APIs. The built-in Godot script editor has no
support for C# intellisense, and it also doesn\'t provide many other C#
development tools that are considered essential. See
:ref:\`doc_c_sharp_setup_external_editor\`.
:::

::::::::: {#global-scope .section}
# Global scope

Global functions and some constants had to be moved to classes, since C#
does not allow declaring them in namespaces. Most global constants were
moved to their own enums.

::: {#constants .section}
## Constants

In C#, only primitive types can be constant. For example, the
`TAU`{.docutils .literal} constant is replaced by the
`Mathf.Tau`{.docutils .literal} constant, but the
`Vector2.RIGHT`{.docutils .literal} constant is replaced by the
`Vector2.Right`{.docutils .literal} read-only property. This behaves
similarly to a constant, but can\'t be used in some contexts like
`switch`{.docutils .literal} statements.

Global enum constants were moved to their own enums. For example,
`ERR_*`{.docutils .literal} constants were moved to the
`Error`{.docutils .literal} enum.

Special cases:

  ------------------------------------------------------------------------
  GDScript             C#
  -------------------- ---------------------------------------------------
  `TYPE_*`{.docutils   `Variant.Type`{.docutils .literal} enum
  .literal}            

  `OP_*`{.docutils     `Variant.Operator`{.docutils .literal} enum
  .literal}            
  ------------------------------------------------------------------------
:::

::: {#math-functions .section}
## Math functions

Math global functions, like `abs`{.docutils .literal}, `acos`{.docutils
.literal}, `asin`{.docutils .literal}, `atan`{.docutils .literal} and
`atan2`{.docutils .literal}, are located under `Mathf`{.docutils
.literal} as `Abs`{.docutils .literal}, `Acos`{.docutils .literal},
`Asin`{.docutils .literal}, `Atan`{.docutils .literal} and
`Atan2`{.docutils .literal}. The `PI`{.docutils .literal} constant can
be found as `Mathf.Pi`{.docutils .literal}.

C# also provides static
[System.Math](https://learn.microsoft.com/en-us/dotnet/api/system.math){.reference
.external} and
[System.MathF](https://learn.microsoft.com/en-us/dotnet/api/system.mathf){.reference
.external} classes that may contain other useful mathematical
operations.
:::

::: {#random-functions .section}
## Random functions

Random global functions, like `rand_range`{.docutils .literal} and
`rand_seed`{.docutils .literal}, are located under `GD`{.docutils
.literal}. Example: `GD.RandRange`{.docutils .literal} and
`GD.RandSeed`{.docutils .literal}.

Consider using
[System.Random](https://learn.microsoft.com/en-us/dotnet/api/system.random){.reference
.external} or, if you need cryptographically strong randomness,
[System.Security.Cryptography.RandomNumberGenerator](https://learn.microsoft.com/en-us/dotnet/api/system.security.cryptography.randomnumbergenerator){.reference
.external}.
:::

::: {#other-functions .section}
## Other functions

Many other global functions like `print`{.docutils .literal} and
`var_to_str`{.docutils .literal} are located under `GD`{.docutils
.literal}. Example: `GD.Print`{.docutils .literal} and
`GD.VarToStr`{.docutils .literal}.

Exceptions:

  --------------------------------------------------------------------------------------
  GDScript                               C#
  -------------------------------------- -----------------------------------------------
  `weakref(obj)`{.docutils .literal}     `GodotObject.WeakRef(obj)`{.docutils .literal}

  `instance_from_id(id)`{.docutils       `GodotObject.InstanceFromId(id)`{.docutils
  .literal}                              .literal}

  `is_instance_id_valid(id)`{.docutils   `GodotObject.IsInstanceIdValid(id)`{.docutils
  .literal}                              .literal}

  `is_instance_valid(obj)`{.docutils     `GodotObject.IsInstanceValid(obj)`{.docutils
  .literal}                              .literal}
  --------------------------------------------------------------------------------------
:::

::: {#tips .section}
## Tips

Sometimes it can be useful to use the `using static`{.docutils .literal}
directive. This directive allows to access the members and nested types
of a class without specifying the class name.

Example:

``` {.code .csharp .literal-block}

using static Godot.GD;

public class Test
{
    static Test()
    {
        Print("Hello"); // Instead of GD.Print("Hello");
    }
}
```
:::

::: {#full-list-of-equivalences .section}
## Full list of equivalences

List of Godot\'s global scope functions and their equivalent in C#:

  -----------------------------------------------------------------------------------------------------------------------------------------------------
  GDScript                          C#
  --------------------------------- -------------------------------------------------------------------------------------------------------------------
  abs                               Mathf.Abs

  absf                              Mathf.Abs

  absi                              Mathf.Abs

  acos                              Mathf.Acos

  acosh                             Mathf.Acosh

  angle_difference                  Mathf.AngleDifference

  asin                              Mathf.Asin

  asinh                             Mathf.Asinh

  atan                              Mathf.Atan

  atan2                             Mathf.Atan2

  atanh                             Mathf.Atanh

  bezier_derivative                 Mathf.BezierDerivative

  bezier_interpolate                Mathf.BezierInterpolate

  bytes_to_var                      GD.BytesToVar

  bytes_to_var_with_objects         GD.BytesToVarWithObjects

  ceil                              Mathf.Ceil

  ceilf                             Mathf.Ceil

  ceili                             Mathf.CeilToInt

  clamp                             Mathf.Clamp

  clampf                            Mathf.Clamp

  clampi                            Mathf.Clamp

  cos                               Mathf.Cos

  cosh                              Mathf.Cosh

  cubic_interpolate                 Mathf.CubicInterpolate

  cubic_interpolate_angle           Mathf.CubicInterpolateAngle

  cubic_interpolate_angle_in_time   Mathf.CubicInterpolateInTime

  cubic_interpolate_in_time         Mathf.CubicInterpolateAngleInTime

  db_to_linear                      Mathf.DbToLinear

  deg_to_rad                        Mathf.DegToRad

  ease                              Mathf.Ease

  error_string                      Error.ToString

  exp                               Mathf.Exp

  floor                             Mathf.Floor

  floorf                            Mathf.Floor

  floori                            Mathf.FloorToInt

  fmod                              operator %

  fposmod                           Mathf.PosMod

  hash                              GD.Hash

  instance_from_id                  GodotObject.InstanceFromId

  inverse_lerp                      Mathf.InverseLerp

  is_equal_approx                   Mathf.IsEqualApprox

  is_finite                         Mathf.IsFinite or [float.IsFinite](https://learn.microsoft.com/en-us/dotnet/api/system.single.isfinite){.reference
                                    .external} or [double.IsFinite](https://learn.microsoft.com/en-us/dotnet/api/system.double.isfinite){.reference
                                    .external}

  is_inf                            Mathf.IsInf or [float.IsInfinity](https://learn.microsoft.com/en-us/dotnet/api/system.single.isinfinity){.reference
                                    .external} or [double.IsInfinity](https://learn.microsoft.com/en-us/dotnet/api/system.double.isinfinity){.reference
                                    .external}

  is_instance_id_valid              GodotObject.IsInstanceIdValid

  is_instance_valid                 GodotObject.IsInstanceValid

  is_nan                            Mathf.IsNaN or [float.IsNaN](https://learn.microsoft.com/en-us/dotnet/api/system.single.isnan){.reference
                                    .external} or [double.IsNaN](https://learn.microsoft.com/en-us/dotnet/api/system.double.isnan){.reference
                                    .external}

  is_same                           operator == or
                                    [object.ReferenceEquals](https://learn.microsoft.com/en-us/dotnet/api/system.object.referenceequals){.reference
                                    .external}

  is_zero_approx                    Mathf.IsZeroApprox

  lerp                              Mathf.Lerp

  lerp_angle                        Mathf.LerpAngle

  lerpf                             Mathf.Lerp

  linear_to_db                      Mathf.LinearToDb

  log                               Mathf.Log

  max                               Mathf.Max

  maxf                              Mathf.Max

  maxi                              Mathf.Max

  min                               Mathf.Min

  minf                              Mathf.Min

  mini                              Mathf.Min

  move_toward                       Mathf.MoveToward

  nearest_po2                       Mathf.NearestPo2

  pingpong                          Mathf.PingPong

  posmod                            Mathf.PosMod

  pow                               Mathf.Pow

  print                             GD.Print

  print_rich                        GD.PrintRich

  print_verbose                     Use OS.IsStdoutVerbose and GD.Print

  printerr                          GD.PrintErr

  printraw                          GD.PrintRaw

  prints                            GD.PrintS

  printt                            GD.PrintT

  push_error                        GD.PushError

  push_warning                      GD.PushWarning

  rad_to_deg                        Mathf.RadToDeg

  rand_from_seed                    GD.RandFromSeed

  randf                             GD.Randf

  randf_range                       GD.RandRange

  randfn                            GD.Randfn

  randi                             GD.Randi

  randi_range                       GD.RandRange

  randomize                         GD.Randomize

  remap                             Mathf.Remap

  rid_allocate_id                   N/A

  rid_from_int64                    N/A

  rotate_toward                     Mathf.RotateToward

  round                             Mathf.Round

  roundf                            Mathf.Round

  roundi                            Mathf.RoundToInt

  seed                              GD.Seed

  sign                              Mathf.Sign

  signf                             Mathf.Sign

  signi                             Mathf.Sign

  sin                               Mathf.Sin

  sinh                              Mathf.Sinh

  smoothstep                        Mathf.SmoothStep

  snapped                           Mathf.Snapped

  snappedf                          Mathf.Snapped

  snappedi                          Mathf.Snapped

  sqrt                              Mathf.Sqrt

  step_decimals                     Mathf.StepDecimals

  str                               Use [\$ string
                                    interpolation](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/tokens/interpolated){.reference
                                    .external}

  str_to_var                        GD.StrToVar

  tan                               Mathf.Tan

  tanh                              Mathf.Tanh

  type_convert                      Variant.As\<T\> or GD.Convert

  type_string                       Variant.Type.ToString

  typeof                            Variant.VariantType

  var_to_bytes                      GD.VarToBytes

  var_to_bytes_with_objects         GD.VarToBytesWithObjects

  var_to_str                        GD.VarToStr

  weakref                           GodotObject.WeakRef

  wrap                              Mathf.Wrap

  wrapf                             Mathf.Wrap

  wrapi                             Mathf.Wrap
  -----------------------------------------------------------------------------------------------------------------------------------------------------

List of GDScript utility functions and their equivalent in C#:

  -----------------------------------------------------------------------------------------------------------------------------------------------------
  GDScript            C#
  ------------------- ---------------------------------------------------------------------------------------------------------------------------------
  assert              [System.Diagnostics.Debug.Assert](https://learn.microsoft.com/en-us/dotnet/api/system.diagnostics.debug.assert){.reference
                      .external}

  char                Use explicit conversion: `(char)65`{.docutils .literal}

  convert             GD.Convert

  dict_to_inst        N/A

  get_stack           [System.Environment.StackTrace](https://learn.microsoft.com/en-us/dotnet/api/system.environment.stacktrace){.reference .external}

  inst_to_dict        N/A

  len                 N/A

  load                GD.Load

  preload             N/A

  print_debug         N/A

  print_stack         GD.Print([System.Environment.StackTrace](https://learn.microsoft.com/en-us/dotnet/api/system.environment.stacktrace){.reference
                      .external})

  range               GD.Range or [System.Linq.Enumerable.Range](https://learn.microsoft.com/en-us/dotnet/api/system.linq.enumerable.range){.reference
                      .external}

  type_exists         ClassDB.ClassExists(type)
  -----------------------------------------------------------------------------------------------------------------------------------------------------

`preload`{.docutils .literal}, as it works in GDScript, is not available
in C#. Use `GD.Load`{.docutils .literal} or
`ResourceLoader.Load`{.docutils .literal} instead.
:::
:::::::::

::: {#export-annotation .section}
# `@export`{.docutils .literal} annotation

Use the `[Export]`{.docutils .literal} attribute instead of the GDScript
`@export`{.docutils .literal} annotation. This attribute can also be
provided with optional
:ref:\`PropertyHint\<enum_@GlobalScope_PropertyHint\>\` and
`hintString`{.docutils .literal} parameters. Default values can be set
by assigning a value.

Example:

``` {.code .csharp .literal-block}

using Godot;

public partial class MyNode : Node
{
    [Export]
    private NodePath _nodePath;

    [Export]
    private string _name = "default";

    [Export(PropertyHint.Range, "0,100000,1000,or_greater")]
    private int _income;

    [Export(PropertyHint.File, "*.png,*.jpg")]
    private string _icon;
}
```

See also: :ref:\`doc_c_sharp_exports\`.
:::

::: {#signal-keyword .section}
# `signal`{.docutils .literal} keyword

Use the `[Signal]`{.docutils .literal} attribute to declare a signal
instead of the GDScript `signal`{.docutils .literal} keyword. This
attribute should be used on a delegate, whose name signature will be
used to define the signal. The delegate must have the
`EventHandler`{.docutils .literal} suffix, an event will be generated in
the class with the same name but without the suffix, use that event\'s
name with `EmitSignal`{.docutils .literal}.

``` {.code .csharp .literal-block}

[Signal]
delegate void MySignalEventHandler(string willSendAString);
```

See also: :ref:\`doc_c_sharp_signals\`.
:::

::: {#onready-annotation .section}
# \@onready annotation

GDScript has the ability to defer the initialization of a member
variable until the ready function is called with \@onready (cf.
:ref:\`doc_gdscript_onready_annotation\`). For example:

``` {.code .gdscript .literal-block}

@onready var my_label = get_node("MyLabel")
```

However C# does not have this ability. To achieve the same effect you
need to do this.

``` {.code .csharp .literal-block}

private Label _myLabel;

public override void _Ready()
{
    _myLabel = GetNode<Label>("MyLabel");
}
```
:::

::: {#singletons .section}
# Singletons

Singletons are available as static classes rather than using the
singleton pattern. This is to make code less verbose than it would be
with an `Instance`{.docutils .literal} property.

Example:

``` {.code .csharp .literal-block}

Input.IsActionPressed("ui_down")
```

However, in some very rare cases this is not enough. For example, you
may want to access a member from the base class `GodotObject`{.docutils
.literal}, like `Connect`{.docutils .literal}. For such use cases we
provide a static property named `Singleton`{.docutils .literal} that
returns the singleton instance. The type of this instance is
`GodotObject`{.docutils .literal}.

Example:

``` {.code .csharp .literal-block}

Input.Singleton.JoyConnectionChanged += Input_JoyConnectionChanged;
```

If you are developing main screen plugins, it is essential to note that
`EditorInterface`{.docutils .literal} is not a static class in C#,
unlike in GDScript. Therefore, you must use the singleton pattern to
obtain an instance of the `EditorInterface`{.docutils .literal}:

  -----------------------------------------------------------------------------------
  GDScript                      C#
  ----------------------------- -----------------------------------------------------
  `EditorInterface`{.docutils   `EditorInterface.Singleton`{.docutils .literal}
  .literal}                     

  -----------------------------------------------------------------------------------
:::

:::: {#string .section}
# String

Use `System.String`{.docutils .literal} (`string`{.docutils .literal}).
Most of Godot\'s String methods have an equivalent in
`System.String`{.docutils .literal} or are provided by the
`StringExtensions`{.docutils .literal} class as extension methods.

Note that C# strings use UTF-16 encoding, while Godot Strings use UTF-32
encoding.

Example:

``` {.code .csharp .literal-block}

string text = "Get up!";
string[] bigrams = text.Bigrams(); // ["Ge", "et", "t ", " u", "up", "p!"]
```

Strings are immutable in .NET, so all methods that manipulate a string
don\'t modify the original string and return a newly created string with
the modifications applied. To avoid creating multiple string allocations
consider using a
[StringBuilder](https://learn.microsoft.com/en-us/dotnet/api/system.text.stringbuilder){.reference
.external}.

List of Godot\'s String methods and their equivalent in C#:

  ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------
  GDScript              C#
  --------------------- --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------
  begins_with           [string.StartsWith](https://learn.microsoft.com/en-us/dotnet/api/system.string.startswith){.reference .external}

  bigrams               StringExtensions.Bigrams

  bin_to_int            StringExtensions.BinToInt

  c_escape              StringExtensions.CEscape

  c_unescape            StringExtensions.CUnescape

  capitalize            StringExtensions.Capitalize

  casecmp_to            StringExtensions.CasecmpTo or StringExtensions.CompareTo (Consider using [string.Equals](https://learn.microsoft.com/en-us/dotnet/api/system.string.equals){.reference .external} or
                        [string.Compare](https://learn.microsoft.com/en-us/dotnet/api/system.string.compare){.reference .external})

  chr                   N/A

  contains              [string.Contains](https://learn.microsoft.com/en-us/dotnet/api/system.string.contains){.reference .external}

  count                 StringExtensions.Count (Consider using [RegEx](https://learn.microsoft.com/en-us/dotnet/standard/base-types/regular-expressions){.reference .external})

  countn                StringExtensions.CountN (Consider using [RegEx](https://learn.microsoft.com/en-us/dotnet/standard/base-types/regular-expressions){.reference .external})

  dedent                StringExtensions.Dedent

  ends_with             [string.EndsWith](https://learn.microsoft.com/en-us/dotnet/api/system.string.endswith){.reference .external}

  erase                 [string.Remove](https://learn.microsoft.com/en-us/dotnet/api/system.string.remove){.reference .external} (Consider using
                        [StringBuilder](https://learn.microsoft.com/en-us/dotnet/api/system.text.stringbuilder){.reference .external} to manipulate strings)

  find                  StringExtensions.Find (Consider using [string.IndexOf](https://learn.microsoft.com/en-us/dotnet/api/system.string.indexof){.reference .external} or
                        [string.IndexOfAny](https://learn.microsoft.com/en-us/dotnet/api/system.string.indexofany){.reference .external})

  findn                 StringExtensions.FindN (Consider using [string.IndexOf](https://learn.microsoft.com/en-us/dotnet/api/system.string.indexof){.reference .external} or
                        [string.IndexOfAny](https://learn.microsoft.com/en-us/dotnet/api/system.string.indexofany){.reference .external})

  format                Use [\$ string interpolation](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/tokens/interpolated){.reference .external}

  get_base_dir          StringExtensions.GetBaseDir

  get_basename          StringExtensions.GetBaseName

  get_extension         StringExtensions.GetExtension

  get_file              StringExtensions.GetFile

  get_slice             N/A

  get_slice_count       N/A

  get_slicec            N/A

  hash                  StringExtensions.Hash (Consider using [object.GetHashCode](https://learn.microsoft.com/en-us/dotnet/api/system.object.gethashcode){.reference .external} unless you need to guarantee
                        the same behavior as in GDScript)

  hex_decode            StringExtensions.HexDecode (Consider using [System.Convert.FromHexString](https://learn.microsoft.com/en-us/dotnet/api/system.convert.fromhexstring){.reference .external})

  hex_to_int            StringExtensions.HexToInt (Consider using [int.Parse](https://learn.microsoft.com/en-us/dotnet/api/system.int32.parse){.reference .external} or
                        [long.Parse](https://learn.microsoft.com/en-us/dotnet/api/system.int64.parse){.reference .external} with
                        [System.Globalization.NumberStyles.HexNumber](https://learn.microsoft.com/en-us/dotnet/api/system.globalization.numberstyles#system-globalization-numberstyles-hexnumber){.reference
                        .external})

  humanize_size         N/A

  indent                StringExtensions.Indent

  insert                [string.Insert](https://learn.microsoft.com/en-us/dotnet/api/system.string.insert){.reference .external} (Consider using
                        [StringBuilder](https://learn.microsoft.com/en-us/dotnet/api/system.text.stringbuilder){.reference .external} to manipulate strings)

  is_absolute_path      StringExtensions.IsAbsolutePath

  is_empty              [string.IsNullOrEmpty](https://learn.microsoft.com/en-us/dotnet/api/system.string.isnullorempty){.reference .external} or
                        [string.IsNullOrWhiteSpace](https://learn.microsoft.com/en-us/dotnet/api/system.string.isnullorwhitespace){.reference .external}

  is_relative_path      StringExtensions.IsRelativePath

  is_subsequence_of     StringExtensions.IsSubsequenceOf

  is_subsequence_ofn    StringExtensions.IsSubsequenceOfN

  is_valid_filename     StringExtensions.IsValidFileName

  is_valid_float        StringExtensions.IsValidFloat (Consider using [float.TryParse](https://learn.microsoft.com/en-us/dotnet/api/system.single.tryparse){.reference .external} or
                        [double.TryParse](https://learn.microsoft.com/en-us/dotnet/api/system.double.tryparse){.reference .external})

  is_valid_hex_number   StringExtensions.IsValidHexNumber

  is_valid_html_color   StringExtensions.IsValidHtmlColor

  is_valid_identifier   StringExtensions.IsValidIdentifier

  is_valid_int          StringExtensions.IsValidInt (Consider using [int.TryParse](https://learn.microsoft.com/en-us/dotnet/api/system.int32.tryparse){.reference .external} or
                        [long.TryParse](https://learn.microsoft.com/en-us/dotnet/api/system.int64.tryparse){.reference .external})

  is_valid_ip_address   StringExtensions.IsValidIPAddress

  join                  [string.Join](https://learn.microsoft.com/en-us/dotnet/api/system.string.join){.reference .external}

  json_escape           StringExtensions.JSONEscape

  left                  StringExtensions.Left (Consider using [string.Substring](https://learn.microsoft.com/en-us/dotnet/api/system.string.substring){.reference .external} or
                        [string.AsSpan](https://learn.microsoft.com/en-us/dotnet/api/system.memoryextensions.asspan){.reference .external})

  length                [string.Length](https://learn.microsoft.com/en-us/dotnet/api/system.string.length){.reference .external}

  lpad                  [string.PadLeft](https://learn.microsoft.com/en-us/dotnet/api/system.string.padleft){.reference .external}

  lstrip                [string.TrimStart](https://learn.microsoft.com/en-us/dotnet/api/system.string.trimstart){.reference .external}

  match                 StringExtensions.Match (Consider using [RegEx](https://learn.microsoft.com/en-us/dotnet/standard/base-types/regular-expressions){.reference .external})

  matchn                StringExtensions.MatchN (Consider using [RegEx](https://learn.microsoft.com/en-us/dotnet/standard/base-types/regular-expressions){.reference .external})

  md5_buffer            StringExtensions.Md5Buffer (Consider using
                        [System.Security.Cryptography.MD5.HashData](https://learn.microsoft.com/en-us/dotnet/api/system.security.cryptography.md5.hashdata){.reference .external})

  md5_text              StringExtensions.Md5Text (Consider using
                        [System.Security.Cryptography.MD5.HashData](https://learn.microsoft.com/en-us/dotnet/api/system.security.cryptography.md5.hashdata){.reference .external} with
                        StringExtensions.HexEncode)

  naturalnocasecmp_to   N/A (Consider using [string.Equals](https://learn.microsoft.com/en-us/dotnet/api/system.string.equals){.reference .external} or
                        [string.Compare](https://learn.microsoft.com/en-us/dotnet/api/system.string.compare){.reference .external})

  nocasecmp_to          StringExtensions.NocasecmpTo or StringExtensions.CompareTo (Consider using [string.Equals](https://learn.microsoft.com/en-us/dotnet/api/system.string.equals){.reference .external} or
                        [string.Compare](https://learn.microsoft.com/en-us/dotnet/api/system.string.compare){.reference .external})

  num                   [float.ToString](https://learn.microsoft.com/en-us/dotnet/api/system.single.tostring){.reference .external} or
                        [double.ToString](https://learn.microsoft.com/en-us/dotnet/api/system.double.tostring){.reference .external}

  num_int64             [int.ToString](https://learn.microsoft.com/en-us/dotnet/api/system.int32.tostring){.reference .external} or
                        [long.ToString](https://learn.microsoft.com/en-us/dotnet/api/system.int64.tostring){.reference .external}

  num_scientific        [float.ToString](https://learn.microsoft.com/en-us/dotnet/api/system.single.tostring){.reference .external} or
                        [double.ToString](https://learn.microsoft.com/en-us/dotnet/api/system.double.tostring){.reference .external}

  num_uint64            [uint.ToString](https://learn.microsoft.com/en-us/dotnet/api/system.uint32.tostring){.reference .external} or
                        [ulong.ToString](https://learn.microsoft.com/en-us/dotnet/api/system.uint64.tostring){.reference .external}

  pad_decimals          StringExtensions.PadDecimals

  pad_zeros             StringExtensions.PadZeros

  path_join             StringExtensions.PathJoin

  repeat                Use [string constructor](https://learn.microsoft.com/en-us/dotnet/api/system.string.-ctor){.reference .external} or a
                        [StringBuilder](https://learn.microsoft.com/en-us/dotnet/api/system.text.stringbuilder){.reference .external}

  replace               [string.Replace](https://learn.microsoft.com/en-us/dotnet/api/system.string.replace){.reference .external} or
                        [RegEx](https://learn.microsoft.com/en-us/dotnet/standard/base-types/regular-expressions){.reference .external}

  replacen              StringExtensions.ReplaceN (Consider using [string.Replace](https://learn.microsoft.com/en-us/dotnet/api/system.string.replace){.reference .external} or
                        [RegEx](https://learn.microsoft.com/en-us/dotnet/standard/base-types/regular-expressions){.reference .external})

  reverse               N/A

  rfind                 StringExtensions.RFind (Consider using [string.LastIndexOf](https://learn.microsoft.com/en-us/dotnet/api/system.string.lastindexof){.reference .external} or
                        [string.LastIndexOfAny](https://learn.microsoft.com/en-us/dotnet/api/system.string.lastindexofany){.reference .external})

  rfindn                StringExtensions.RFindN (Consider using [string.LastIndexOf](https://learn.microsoft.com/en-us/dotnet/api/system.string.lastindexof){.reference .external} or
                        [string.LastIndexOfAny](https://learn.microsoft.com/en-us/dotnet/api/system.string.lastindexofany){.reference .external})

  right                 StringExtensions.Right (Consider using [string.Substring](https://learn.microsoft.com/en-us/dotnet/api/system.string.substring){.reference .external} or
                        [string.AsSpan](https://learn.microsoft.com/en-us/dotnet/api/system.memoryextensions.asspan){.reference .external})

  rpad                  [string.PadRight](https://learn.microsoft.com/en-us/dotnet/api/system.string.padright){.reference .external}

  rsplit                N/A

  rstrip                [string.TrimEnd](https://learn.microsoft.com/en-us/dotnet/api/system.string.trimend){.reference .external}

  sha1_buffer           StringExtensions.Sha1Buffer (Consider using
                        [System.Security.Cryptography.SHA1.HashData](https://learn.microsoft.com/en-us/dotnet/api/system.security.cryptography.sha1.hashdata){.reference .external})

  sha1_text             StringExtensions.Sha1Text (Consider using
                        [System.Security.Cryptography.SHA1.HashData](https://learn.microsoft.com/en-us/dotnet/api/system.security.cryptography.sha1.hashdata){.reference .external} with
                        StringExtensions.HexEncode)

  sha256_buffer         StringExtensions.Sha256Buffer (Consider using
                        [System.Security.Cryptography.SHA256.HashData](https://learn.microsoft.com/en-us/dotnet/api/system.security.cryptography.sha256.hashdata){.reference .external})

  sha256_text           StringExtensions.Sha256Text (Consider using
                        [System.Security.Cryptography.SHA256.HashData](https://learn.microsoft.com/en-us/dotnet/api/system.security.cryptography.sha256.hashdata){.reference .external} with
                        StringExtensions.HexEncode)

  similarity            StringExtensions.Similarity

  simplify_path         StringExtensions.SimplifyPath

  split                 StringExtensions.Split (Consider using [string.Split](https://learn.microsoft.com/en-us/dotnet/api/system.string.split){.reference .external})

  split_floats          StringExtensions.SplitFloat

  strip_edges           StringExtensions.StripEdges (Consider using [string.Trim](https://learn.microsoft.com/en-us/dotnet/api/system.string.trim){.reference .external},
                        [string.TrimStart](https://learn.microsoft.com/en-us/dotnet/api/system.string.trimstart){.reference .external} or
                        [string.TrimEnd](https://learn.microsoft.com/en-us/dotnet/api/system.string.trimend){.reference .external})

  strip_escapes         StringExtensions.StripEscapes

  substr                StringExtensions.Substr (Consider using [string.Substring](https://learn.microsoft.com/en-us/dotnet/api/system.string.substring){.reference .external} or
                        [string.AsSpan](https://learn.microsoft.com/en-us/dotnet/api/system.memoryextensions.asspan){.reference .external})

  to_ascii_buffer       StringExtensions.ToAsciiBuffer (Consider using [System.Text.Encoding.ASCII.GetBytes](https://learn.microsoft.com/en-us/dotnet/api/system.text.asciiencoding.getbytes){.reference
                        .external})

  to_camel_case         StringExtensions.ToCamelCase

  to_float              StringExtensions.ToFloat (Consider using [float.TryParse](https://learn.microsoft.com/en-us/dotnet/api/system.single.tryparse){.reference .external} or
                        [double.TryParse](https://learn.microsoft.com/en-us/dotnet/api/system.double.tryparse){.reference .external})

  to_int                StringExtensions.ToInt (Consider using [int.TryParse](https://learn.microsoft.com/en-us/dotnet/api/system.int32.tryparse){.reference .external} or
                        [long.TryParse](https://learn.microsoft.com/en-us/dotnet/api/system.int64.tryparse){.reference .external})

  to_lower              [string.ToLower](https://learn.microsoft.com/en-us/dotnet/api/system.string.tolower){.reference .external}

  to_pascal_case        StringExtensions.ToPascalCase

  to_snake_case         StringExtensions.ToSnakeCase

  to_upper              [string.ToUpper](https://learn.microsoft.com/en-us/dotnet/api/system.string.toupper){.reference .external}

  to_utf16_buffer       StringExtensions.ToUtf16Buffer (Consider using [System.Text.Encoding.UTF16.GetBytes](https://learn.microsoft.com/en-us/dotnet/api/system.text.unicodeencoding.getbytes){.reference
                        .external})

  to_utf32_buffer       StringExtensions.ToUtf32Buffer (Consider using [System.Text.Encoding.UTF32.GetBytes](https://learn.microsoft.com/en-us/dotnet/api/system.text.utf32encoding.getbytes){.reference
                        .external})

  to_utf8_buffer        StringExtensions.ToUtf8Buffer (Consider using [System.Text.Encoding.UTF8.GetBytes](https://learn.microsoft.com/en-us/dotnet/api/system.text.utf8encoding.getbytes){.reference
                        .external})

  to_wchar_buffer       StringExtensions.ToUtf16Buffer in Windows and StringExtensions.ToUtf32Buffer in other platforms

  trim_prefix           StringExtensions.TrimPrefix

  trim_suffix           StringExtensions.TrimSuffix

  unicode_at            [string\[int\]](https://learn.microsoft.com/en-us/dotnet/api/system.string.chars){.reference .external} indexer

  uri_decode            StringExtensions.URIDecode (Consider using [System.Uri.UnescapeDataString](https://learn.microsoft.com/en-us/dotnet/api/system.uri.unescapedatastring){.reference .external})

  uri_encode            StringExtensions.URIEncode (Consider using [System.Uri.EscapeDataString](https://learn.microsoft.com/en-us/dotnet/api/system.uri.escapedatastring){.reference .external})

  validate_node_name    StringExtensions.ValidateNodeName

  xml_escape            StringExtensions.XMLEscape

  xml_unescape          StringExtensions.XMLUnescape
  ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------

List of Godot\'s PackedByteArray methods that create a String and their
C# equivalent:

  ---------------------------------------------------------------------------------------------------------------------------------------------------------------
  GDScript                C#
  ----------------------- ---------------------------------------------------------------------------------------------------------------------------------------
  get_string_from_ascii   StringExtensions.GetStringFromAscii (Consider using
                          [System.Text.Encoding.ASCII.GetString](https://learn.microsoft.com/en-us/dotnet/api/system.text.asciiencoding.getstring){.reference
                          .external})

  get_string_from_utf16   StringExtensions.GetStringFromUtf16 (Consider using
                          [System.Text.Encoding.UTF16.GetString](https://learn.microsoft.com/en-us/dotnet/api/system.text.unicodeencoding.getstring){.reference
                          .external})

  get_string_from_utf32   StringExtensions.GetStringFromUtf32 (Consider using
                          [System.Text.Encoding.UTF32.GetString](https://learn.microsoft.com/en-us/dotnet/api/system.text.utf32encoding.getstring){.reference
                          .external})

  get_string_from_utf8    StringExtensions.GetStringFromUtf8 (Consider using
                          [System.Text.Encoding.UTF8.GetString](https://learn.microsoft.com/en-us/dotnet/api/system.text.utf8encoding.getstring){.reference
                          .external})

  hex_encode              StringExtensions.HexEncode (Consider using
                          [System.Convert.ToHexString](https://learn.microsoft.com/en-us/dotnet/api/system.convert.tohexstring){.reference .external})
  ---------------------------------------------------------------------------------------------------------------------------------------------------------------

::: {.admonition .note}
Note

.NET provides path utility methods under the
[System.IO.Path](https://learn.microsoft.com/en-us/dotnet/api/system.io.path){.reference
.external} class. They can only be used with native OS paths, not Godot
paths (paths that start with [`res://`{.docutils .literal}](.pre) or
[`user://`{.docutils .literal}](.pre)). See :ref:\`doc_data_paths\`.
:::
::::

::: {#nodepath .section}
# NodePath

The following method was converted to a property with a different name:

  ------------------------------------------------------------------------------
  GDScript                 C#
  ------------------------ -----------------------------------------------------
  `is_empty()`{.docutils   `IsEmpty`{.docutils .literal}
  .literal}                

  ------------------------------------------------------------------------------
:::

::: {#signal .section}
# Signal

The following methods were converted to properties with their respective
names changed:

  --------------------------------------------------------------------------------
  GDScript                   C#
  -------------------------- -----------------------------------------------------
  `get_name()`{.docutils     `Name`{.docutils .literal}
  .literal}                  

  `get_object()`{.docutils   `Owner`{.docutils .literal}
  .literal}                  
  --------------------------------------------------------------------------------

The `Signal`{.docutils .literal} type implements the awaitable pattern
which means it can be used with the `await`{.docutils .literal} keyword.
See :ref:\`doc_c_sharp_differences_await\`.

Instead of using the `Signal`{.docutils .literal} type, the recommended
way to use Godot signals in C# is to use the generated C# events. See
:ref:\`doc_c_sharp_signals\`.
:::

::: {#callable .section}
# Callable

The following methods were converted to properties with their respective
names changed:

  --------------------------------------------------------------------------------
  GDScript                   C#
  -------------------------- -----------------------------------------------------
  `get_object()`{.docutils   `Target`{.docutils .literal}
  .literal}                  

  `get_method()`{.docutils   `Method`{.docutils .literal}
  .literal}                  
  --------------------------------------------------------------------------------

Currently C# supports `Callable`{.docutils .literal} if one of the
following holds:

- `Callable`{.docutils .literal} was created using the C#
  `Callable`{.docutils .literal} type.
- `Callable`{.docutils .literal} is a basic version of the engine\'s
  `Callable`{.docutils .literal}. Custom `Callable`{.docutils .literal}s
  are unsupported. A `Callable`{.docutils .literal} is custom when any
  of the following holds:
  - `Callable`{.docutils .literal} has bound information
    (`Callable`{.docutils .literal}s created with `bind`{.docutils
    .literal}/`unbind`{.docutils .literal} are unsupported).
  - `Callable`{.docutils .literal} was created from other languages
    through the GDExtension API.

Some methods such as `bind`{.docutils .literal} and `unbind`{.docutils
.literal} are not implemented, use lambdas instead:

``` {.code .csharp .literal-block}

string name = "John Doe";
Callable callable = Callable.From(() => SayHello(name));

void SayHello(string name)
{
    GD.Print($"Hello {name}");
}
```

The lambda captures the `name`{.docutils .literal} variable so it can be
bound to the `SayHello`{.docutils .literal} method.
:::

::: {#rid .section}
# RID

This type is named `Rid`{.docutils .literal} in C# to follow the .NET
naming convention.

The following methods were converted to properties with their respective
names changed:

  ------------------------------------------------------------------------------
  GDScript                 C#
  ------------------------ -----------------------------------------------------
  `get_id()`{.docutils     `Id`{.docutils .literal}
  .literal}                

  `is_valid()`{.docutils   `IsValid`{.docutils .literal}
  .literal}                
  ------------------------------------------------------------------------------
:::

::: {#basis .section}
# Basis

Structs cannot have parameterless constructors in C#. Therefore,
`new Basis()`{.docutils .literal} initializes all primitive members to
their default value. Use `Basis.Identity`{.docutils .literal} for the
equivalent of `Basis()`{.docutils .literal} in GDScript and C++.

The following method was converted to a property with a different name:

  -------------------------------------------------------------------------------
  GDScript                  C#
  ------------------------- -----------------------------------------------------
  `get_scale()`{.docutils   `Scale`{.docutils .literal}
  .literal}                 

  -------------------------------------------------------------------------------
:::

::: {#transform2d .section}
# Transform2D

Structs cannot have parameterless constructors in C#. Therefore,
`new Transform2D()`{.docutils .literal} initializes all primitive
members to their default value. Please use
`Transform2D.Identity`{.docutils .literal} for the equivalent of
`Transform2D()`{.docutils .literal} in GDScript and C++.

The following methods were converted to properties with their respective
names changed:

  ----------------------------------------------------------------------------------
  GDScript                     C#
  ---------------------------- -----------------------------------------------------
  `get_rotation()`{.docutils   `Rotation`{.docutils .literal}
  .literal}                    

  `get_scale()`{.docutils      `Scale`{.docutils .literal}
  .literal}                    

  `get_skew()`{.docutils       `Skew`{.docutils .literal}
  .literal}                    
  ----------------------------------------------------------------------------------
:::

::: {#transform3d .section}
# Transform3D

Structs cannot have parameterless constructors in C#. Therefore,
`new Transform3D()`{.docutils .literal} initializes all primitive
members to their default value. Please use
`Transform3D.Identity`{.docutils .literal} for the equivalent of
`Transform3D()`{.docutils .literal} in GDScript and C++.

The following methods were converted to properties with their respective
names changed:

  ----------------------------------------------------------------------------------
  GDScript                     C#
  ---------------------------- -----------------------------------------------------
  `get_rotation()`{.docutils   `Rotation`{.docutils .literal}
  .literal}                    

  `get_scale()`{.docutils      `Scale`{.docutils .literal}
  .literal}                    
  ----------------------------------------------------------------------------------
:::

::: {#rect2 .section}
# Rect2

The following field was converted to a property with a *slightly*
different name:

  --------------------------------------------------------------------------
  GDScript          C#
  ----------------- --------------------------------------------------------
  `end`{.docutils   `End`{.docutils .literal}
  .literal}         

  --------------------------------------------------------------------------

The following method was converted to a property with a different name:

  ---------------------------------------------------------------------------------
  GDScript                 C#
  ------------------------ --------------------------------------------------------
  `get_area()`{.docutils   `Area`{.docutils .literal}
  .literal}                

  ---------------------------------------------------------------------------------
:::

::: {#rect2i .section}
# Rect2i

This type is named `Rect2I`{.docutils .literal} in C# to follow the .NET
naming convention.

The following field was converted to a property with a *slightly*
different name:

  --------------------------------------------------------------------------
  GDScript          C#
  ----------------- --------------------------------------------------------
  `end`{.docutils   `End`{.docutils .literal}
  .literal}         

  --------------------------------------------------------------------------

The following method was converted to a property with a different name:

  ---------------------------------------------------------------------------------
  GDScript                 C#
  ------------------------ --------------------------------------------------------
  `get_area()`{.docutils   `Area`{.docutils .literal}
  .literal}                

  ---------------------------------------------------------------------------------
:::

::: {#aabb .section}
# AABB

This type is named `Aabb`{.docutils .literal} in C# to follow the .NET
naming convention.

The following method was converted to a property with a different name:

  -----------------------------------------------------------------------------------
  GDScript                   C#
  -------------------------- --------------------------------------------------------
  `get_volume()`{.docutils   `Volume`{.docutils .literal}
  .literal}                  

  -----------------------------------------------------------------------------------
:::

::: {#quaternion .section}
# Quaternion

Structs cannot have parameterless constructors in C#. Therefore,
`new Quaternion()`{.docutils .literal} initializes all primitive members
to their default value. Please use `Quaternion.Identity`{.docutils
.literal} for the equivalent of `Quaternion()`{.docutils .literal} in
GDScript and C++.
:::

::: {#projection .section}
# Projection

Structs cannot have parameterless constructors in C#. Therefore,
`new Projection()`{.docutils .literal} initializes all primitive members
to their default value. Please use `Projection.Identity`{.docutils
.literal} for the equivalent of `Projection()`{.docutils .literal} in
GDScript and C++.
:::

::: {#color .section}
# Color

Structs cannot have parameterless constructors in C#. Therefore,
`new Color()`{.docutils .literal} initializes all primitive members to
their default value (which represents the transparent black color).
Please use `Colors.Black`{.docutils .literal} for the equivalent of
`Color()`{.docutils .literal} in GDScript and C++.

The global `Color8`{.docutils .literal} method to construct a Color from
bytes is available as a static method in the Color type.

The Color constants are available in the `Colors`{.docutils .literal}
static class as readonly properties.

The following method was converted to a property with a different name:

  -----------------------------------------------------------------------------------
  GDScript                      C#
  ----------------------------- -----------------------------------------------------
  `get_luminance()`{.docutils   `Luminance`{.docutils .literal}
  .literal}                     

  -----------------------------------------------------------------------------------

The following method was converted to a method with a different name:

  --------------------------------------------------------------------------------
  GDScript                   C#
  -------------------------- -----------------------------------------------------
  `html(String)`{.docutils   `FromHtml(ReadOnlySpan<char>)`{.docutils .literal}
  .literal}                  

  --------------------------------------------------------------------------------

The following methods are available as constructors:

  ------------------------------------------------------------------------------
  GDScript                 C#
  ------------------------ -----------------------------------------------------
  `hex(int)`{.docutils     `Color(uint)`{.docutils .literal}
  .literal}                

  `hex64(int)`{.docutils   `Color(ulong)`{.docutils .literal}
  .literal}                
  ------------------------------------------------------------------------------
:::

::: {#array .section}
# Array

The equivalent of packed arrays are `System.Array`{.docutils .literal}.

See also :ref:\`PackedArray in C#
\<doc_c_sharp_collections_packedarray\>\`.

Use `Godot.Collections.Array`{.docutils .literal} for an untyped
`Variant`{.docutils .literal} array.
`Godot.Collections.Array<T>`{.docutils .literal} is a type-safe wrapper
around `Godot.Collections.Array`{.docutils .literal}.

See also :ref:\`Array in C# \<doc_c_sharp_collections_array\>\`.
:::

::: {#dictionary .section}
# Dictionary

Use `Godot.Collections.Dictionary`{.docutils .literal} for an untyped
`Variant`{.docutils .literal} dictionary.
`Godot.Collections.Dictionary<TKey, TValue>`{.docutils .literal} is a
type-safe wrapper around `Godot.Collections.Dictionary`{.docutils
.literal}.

See also :ref:\`Dictionary in C#
\<doc_c_sharp_collections_dictionary\>\`.
:::

::: {#variant .section}
# Variant

`Godot.Variant`{.docutils .literal} is used to represent Godot\'s native
:ref:\`Variant \<class_Variant\>\` type. Any :ref:\`Variant-compatible
type \<c_sharp_variant_compatible_types\>\` can be converted from/to it.

See also: :ref:\`doc_c_sharp_variant\`.
:::

::: {#communicating-with-other-scripting-languages .section}
# Communicating with other scripting languages

This is explained extensively in :ref:\`doc_cross_language_scripting\`.
:::

::: {#await-keyword .section}
[]{#doc-c-sharp-differences-await}

# `await`{.docutils .literal} keyword

Something similar to GDScript\'s `await`{.docutils .literal} keyword can
be achieved with C#\'s [await
keyword](https://docs.microsoft.com/en-US/dotnet/csharp/language-reference/keywords/await){.reference
.external}.

The `await`{.docutils .literal} keyword in C# can be used with any
awaitable expression. It\'s commonly used with operands of the types
[Task](https://learn.microsoft.com/en-us/dotnet/api/system.threading.tasks.task){.reference
.external},
[Task\<TResult\>](https://learn.microsoft.com/en-us/dotnet/api/system.threading.tasks.task-1){.reference
.external},
[ValueTask](https://learn.microsoft.com/en-us/dotnet/api/system.threading.tasks.valuetask){.reference
.external}, or
[ValueTask\<TResult\>](https://learn.microsoft.com/en-us/dotnet/api/system.threading.tasks.valuetask-1){.reference
.external}.

An expression `t`{.docutils .literal} is awaitable if one of the
following holds:

- `t`{.docutils .literal} is of compile-time type `dynamic`{.docutils
  .literal}.
- `t`{.docutils .literal} has an accessible instance or extension method
  called `GetAwaiter`{.docutils .literal} with no parameters and no type
  parameters, and a return type `A`{.docutils .literal} for which all of
  the following hold:
  - `A`{.docutils .literal} implements the interface
    `System.Runtime.CompilerServices.INotifyCompletion`{.docutils
    .literal}.
  - `A`{.docutils .literal} has an accessible, readable instance
    property `IsCompleted`{.docutils .literal} of type `bool`{.docutils
    .literal}.
  - `A`{.docutils .literal} has an accessible instance method
    `GetResult`{.docutils .literal} with no parameters and no type
    parameters.

An equivalent of awaiting a signal in GDScript can be achieved with the
`await`{.docutils .literal} keyword and `GodotObject.ToSignal`{.docutils
.literal}.

Example:

``` {.code .csharp .literal-block}

public async Task SomeFunction()
{
    await ToSignal(timer, Timer.SignalName.Timeout);
    GD.Print("After timeout");
}
```
:::
:::::::::::::::::::::::::::::::::::
