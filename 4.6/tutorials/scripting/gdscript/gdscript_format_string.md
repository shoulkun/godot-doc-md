::::::::::::::: {#gdscript-format-strings .document}
[]{#doc-gdscript-printf}

# GDScript format strings {#gdscript-format-strings .title}

Godot offers multiple ways to dynamically change the contents of
strings:

- Format strings: `var string = "I have %s cats." % "3"`{.docutils
  .literal}
- The `String.format()`{.docutils .literal} method:
  `var string = "I have {0} `{.docutils
  .literal}[`cats.".format([3])`{.docutils .literal}]{.pre}
- String concatenation:
  `var string = "I have " + str(3) + " cats."`{.docutils .literal}

This page explains how to use format strings, and briefly explains the
`format()`{.docutils .literal} method and string concatenation.

::: {#format-strings .section}
# Format strings

*Format strings* are a way to reuse text templates to succinctly create
different but similar strings.

Format strings are just like normal strings, except they contain certain
placeholder character sequences such as `%s`{.docutils .literal}. These
placeholders can then be replaced by parameters handed to the format
string.

Examine this concrete GDScript example:

``` literal-block

# Define a format string with placeholder '%s'
var format_string = "We're waiting for %s."

# Using the '%' operator, the placeholder is replaced with the desired value
var actual_string = format_string % "Godot"

print(actual_string)
# Output: "We're waiting for Godot."
```

Placeholders always start with a `%`{.docutils .literal}, but the next
character or characters, the *format specifier*, determines how the
given value is converted to a string.

The `%s`{.docutils .literal} seen in the example above is the simplest
placeholder and works for most use cases: it converts the value by the
same method by which an implicit String conversion or :ref:\`str()
\<class_@GlobalScope_method_str\>\` would convert it. Strings remain
unchanged, booleans turn into either `"True"`{.docutils .literal} or
`"False"`{.docutils .literal}, an `int`{.docutils .literal} or
`float`{.docutils .literal} becomes a decimal, and other types usually
return their data in a human-readable string.

There are other [format specifiers](#format-specifiers){.reference
.internal}.
:::

::: {#multiple-placeholders .section}
# Multiple placeholders

Format strings may contain multiple placeholders. In such a case, the
values are handed in the form of an array, one value per placeholder
(unless using a format specifier with `*`{.docutils .literal}, see
[dynamic padding](#dynamic-padding){.reference .internal}):

``` literal-block

var format_string = "%s was reluctant to learn %s, but now he enjoys it."
var actual_string = format_string % ["Estragon", "GDScript"]

print(actual_string)
# Output: "Estragon was reluctant to learn GDScript, but now he enjoys it."
```

Note the values are inserted in order. Remember all placeholders must be
replaced at once, so there must be an appropriate number of values.
:::

::::: {#format-specifiers .section}
# Format specifiers

There are format specifiers other than `s`{.docutils .literal} that can
be used in placeholders. They consist of one or more characters. Some of
them work by themselves like `s`{.docutils .literal}, some appear before
other characters, some only work with certain values or characters.

::: {#placeholder-types .section}
## Placeholder types

One and only one of these must always appear as the last character in a
format specifier. Apart from `s`{.docutils .literal}, these require
certain types of parameters.

  --------------- ----------------------------------------------------------------
  `s`{.docutils   **Simple** conversion to String by the same method as implicit
  .literal}       String conversion.

  `c`{.docutils   A single **Unicode character**. Accepts a Unicode code point
  .literal}       (integer) or a single-character string. Supports values beyond
                  255.

  `d`{.docutils   A **decimal integer**. Expects an integer or a real number (will
  .literal}       be floored).

  `o`{.docutils   An **octal integer**. Expects an integer or a real number (will
  .literal}       be floored).

  `x`{.docutils   A **hexadecimal integer** with **lower-case** letters. Expects
  .literal}       an integer or a real number (will be floored).

  `X`{.docutils   A **hexadecimal integer** with **upper-case** letters. Expects
  .literal}       an integer or a real number (will be floored).

  `f`{.docutils   A **decimal real** number. Expects an integer or a real number.
  .literal}       

  `v`{.docutils   A **vector**. Expects any float or int-based vector object (
  .literal}       `Vector2`{.docutils .literal}, `Vector3`{.docutils .literal},
                  `Vector4`{.docutils .literal}, `Vector2i`{.docutils .literal},
                  `Vector3i`{.docutils .literal} or `Vector4i`{.docutils
                  .literal}). Will display the vector coordinates in parentheses,
                  formatting each coordinate as if it was an `%f`{.docutils
                  .literal}, and using the same modifiers.
  --------------- ----------------------------------------------------------------
:::

::: {#placeholder-modifiers .section}
## Placeholder modifiers

These characters appear before the above. Some of them work only under
certain conditions.

  --------------- --------------------------------------------------------------
  `+`{.docutils   In number specifiers, **show + sign** if positive.
  .literal}       

  Integer         Set **padding**. Padded with spaces or with zeroes if integer
                  starts with `0`{.docutils .literal} in an integer or real
                  number placeholder. The leading `0`{.docutils .literal} is
                  ignored if `-`{.docutils .literal} is present. When used after
                  `.`{.docutils .literal}, see `.`{.docutils .literal}.

  `.`{.docutils   Before `f`{.docutils .literal} or `v`{.docutils .literal}, set
  .literal}       **precision** to 0 decimal places. Can be followed up with
                  numbers to change. Padded with zeroes.

  `-`{.docutils   **Pad to the right** rather than the left.
  .literal}       

  `*`{.docutils   **Dynamic padding**, expects additional integer parameter to
  .literal}       set padding or precision after `.`{.docutils .literal}, see
                  [dynamic padding](#dynamic-padding){.reference .internal}.
  --------------- --------------------------------------------------------------
:::
:::::

:::: {#padding .section}
# Padding

The `.`{.docutils .literal} (*dot*), `*`{.docutils .literal}
(*asterisk*), `-`{.docutils .literal} (*minus sign*) and digit
(`0`{.docutils .literal}-`9`{.docutils .literal}) characters are used
for padding. This allows printing several values aligned vertically as
if in a column, provided a fixed-width font is used.

To pad a string to a minimum length, add an integer to the specifier:

``` literal-block

print("%10d" % 12345)
# output: "     12345"
# 5 leading spaces for a total length of 10
```

If the integer starts with `0`{.docutils .literal}, integer values are
padded with zeroes instead of white space:

``` literal-block

print("%010d" % 12345)
# output: "0000012345"
```

Precision can be specified for real numbers by adding a `.`{.docutils
.literal} (*dot*) with an integer following it. With no integer after
`.`{.docutils .literal}, a precision of 0 is used, rounding to integer
values. The integer to use for padding must appear before the dot.

``` literal-block

# Pad to minimum length of 10, round to 3 decimal places
print("%10.3f" % 10000.5555)
# Output: " 10000.556"
# 1 leading space
```

The `-`{.docutils .literal} character will cause padding to the right
rather than the left, useful for right text alignment:

``` literal-block

print("%-10d" % 12345678)
# Output: "12345678  "
# 2 trailing spaces
```

::: {#dynamic-padding .section}
## Dynamic padding

By using the `*`{.docutils .literal} (*asterisk*) character, the padding
or precision can be set without modifying the format string. It is used
in place of an integer in the format specifier. The values for padding
and precision are then passed when formatting:

``` literal-block

var format_string = "%*.*f"
# Pad to length of 7, round to 3 decimal places:
print(format_string % [7, 3, 8.8888])
# Output: "  8.889"
# 2 leading spaces
```

It is still possible to pad with zeroes in integer placeholders by
adding `0`{.docutils .literal} before `*`{.docutils .literal}:

``` literal-block

print("%0*d" % [2, 3])
# Output: "03"
```
:::
::::

::: {#escape-sequence .section}
# Escape sequence

To insert a literal `%`{.docutils .literal} character into a format
string, it must be escaped to avoid reading it as a placeholder. This is
done by doubling the character:

``` literal-block

var health = 56
print("Remaining health: %d%%" % health)
# Output: "Remaining health: 56%"
```
:::

:::: {#string-format-method .section}
# String format method

There is also another way to format text in GDScript, namely the
:ref:\`String.format() \<class_String_method_format\>\` method. It
replaces all occurrences of a key in the string with the corresponding
value. The method can handle arrays or dictionaries for the key/value
pairs.

Arrays can be used as key, index, or mixed style (see below examples).
Order only matters when the index or mixed style of Array is used.

A quick example in GDScript:

``` literal-block

# Define a format string
var format_string = "We're waiting for {str}"

# Using the 'format' method, replace the 'str' placeholder
var actual_string = format_string.format({"str": "Godot"})

print(actual_string)
# Output: "We're waiting for Godot"
```

::: {#format-method-examples .section}
## Format method examples

The following are some examples of how to use the various invocations of
the `String.format()`{.docutils .literal} method.

  ------------ ----------- --------------------------------------------------------------- ------------
  **Type**     **Style**   **Example**                                                     **Result**

  Dictionary   key         `"Hi, {name} `{.docutils                                        Hi, Godette
                           .literal}[`v{version}!".format({"name":"Godette",`{.docutils    v3.0!
                           .literal}](.pre)` `{.docutils                                   
                           .literal}[`"version":"3.0"})`{.docutils .literal}](.pre)        

  Dictionary   index       `"Hi, {0} `{.docutils                                           Hi, Godette
                           .literal}[`v{1}!".format({"0":"Godette",`{.docutils             v3.0!
                           .literal}](.pre)` `{.docutils .literal}[`"1":"3.0"})`{.docutils 
                           .literal}](.pre)                                                

  Dictionary   mix         `"Hi, {0} `{.docutils                                           Hi, Godette
                           .literal}[`v{version}!".format({"0":"Godette",`{.docutils       v3.0!
                           .literal}](.pre)` `{.docutils                                   
                           .literal}[`"version":"3.0"})`{.docutils .literal}](.pre)        

  Array        key         `"Hi, {name} `{.docutils                                        Hi, Godette
                           .literal}[`v{version}!".format([["version","3.0"],`{.docutils   v3.0!
                           .literal}]{.pre}` `{.docutils                                   
                           .literal}[`["name","Godette"]])`{.docutils .literal}]{.pre}     

  Array        index       `"Hi, {0} `{.docutils                                           Hi, Godette
                           .literal}[`v{1}!".format(["Godette","3.0"])`{.docutils          v3.0!
                           .literal}]{.pre}                                                

  Array        mix         `"Hi, {name} `{.docutils                                        Hi, Godette
                           .literal}[`v{0}!".format(["3.0",`{.docutils                     v3.0!
                           .literal}](.pre)` `{.docutils                                   
                           .literal}[`["name","Godette"]])`{.docutils .literal}]{.pre}     

  Array        no index    `"Hi, {} `{.docutils                                            Hi, Godette
                           .literal}[`v{}!".format(["Godette",`{.docutils                  v3.0!
                           .literal}](.pre)` `{.docutils .literal}[`"3.0"],`{.docutils     
                           .literal}]{.pre}` `{.docutils .literal}[`"{}")`{.docutils       
                           .literal}](.pre)                                                
  ------------ ----------- --------------------------------------------------------------- ------------

Placeholders can also be customized when using `String.format`{.docutils
.literal}, here\'s some examples of that functionality.

  ------------- ------------------------------------------------ --------------
  **Type**      **Example**                                      **Result**

  Infix         `"Hi, {0} `{.docutils                            Hi, Godette
  (default)     .literal}[`v{1}".format(["Godette",`{.docutils   v3.0
                .literal}](.pre)` `{.docutils                    
                .literal}[`"3.0"],`{.docutils                    
                .literal}]{.pre}` `{.docutils                    
                .literal}[`"{_}")`{.docutils .literal}](.pre)    

  Postfix       `"Hi, 0% `{.docutils                             Hi, Godette
                .literal}[`v1%".format(["Godette",`{.docutils    v3.0
                .literal}](.pre)` `{.docutils                    
                .literal}[`"3.0"],`{.docutils                    
                .literal}]{.pre}` `{.docutils                    
                .literal}[`"_%")`{.docutils .literal}](.pre)     

  Prefix        `"Hi, %0 `{.docutils                             Hi, Godette
                .literal}[`v%1".format(["Godette",`{.docutils    v3.0
                .literal}](.pre)` `{.docutils                    
                .literal}[`"3.0"],`{.docutils                    
                .literal}]{.pre}` "%_")`{.docutils .literal}     
  ------------- ------------------------------------------------ --------------

Combining both the `String.format`{.docutils .literal} method and the
`%`{.docutils .literal} operator could be useful, as
`String.format`{.docutils .literal} does not have a way to manipulate
the representation of numbers.

  -------------------------------------------------------- --------------
  **Example**                                              **Result**

  `"Hi, {0} `{.docutils                                    Hi, Godette
  .literal}[`v{version}".format({0:"Godette",`{.docutils   v3.11
  .literal}](.pre)` `{.docutils                            
  .literal}[`"version":"%0.2f"`{.docutils                  
  .literal}](.pre)` % 3.114})`{.docutils .literal}         
  -------------------------------------------------------- --------------
:::
::::

:::: {#string-concatenation .section}
# String concatenation

You can also combine strings by *concatenating* them together, using the
`+`{.docutils .literal} operator.

``` literal-block

# Define a base string
var base_string = "We're waiting for "

# Concatenate the string
var actual_string = base_string + "Godot"

print(actual_string)
# Output: "We're waiting for Godot"
```

When using string concatenation, values that are not strings must be
converted using the `str()`{.docutils .literal} function. There is no
way to specify the string format of converted values.

``` literal-block

var name_string = "Godette"
var version = 3.0
var actual_string = "Hi, " + name_string + " v" + str(version) + "!"

print(actual_string)
# Output: "Hi, Godette v3!"
```

Because of these limitations, format strings or the `format()`{.docutils
.literal} method are often a better choice. In many cases, string
concatenation is also less readable.

::: {.admonition .note}
Note

In Godot\'s C++ code, GDScript format strings can be accessed using the
`vformat()`{.docutils .literal} helper function in the
:ref:\`Variant\<class_Variant\>\` header.
:::
::::
:::::::::::::::
