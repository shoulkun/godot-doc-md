:::::::::: document
  ------------- ------
  github_url:   hide
  ------------- ------

::::::::: {#randomnumbergenerator .section}
[]{#class-randomnumbergenerator}

# RandomNumberGenerator

**Inherits:** :ref:\`RefCounted\<class_RefCounted\>\` **\<**
:ref:\`Object\<class_Object\>\`

Provides methods for generating pseudo-random numbers.

::: {#description .classref-introduction-group .section}
## Description

RandomNumberGenerator is a class for generating pseudo-random numbers.
It currently uses [PCG32](https://www.pcg-random.org/){.reference
.external}.

**Note:** The underlying algorithm is an implementation detail and
should not be depended upon.

To generate a random float number (within a given range) based on a
time-dependent seed:

``` literal-block

var rng = RandomNumberGenerator.new()
func _ready():
    var my_random_number = rng.randf_range(-10.0, 10.0)
```
:::

::: {#tutorials .classref-introduction-group .section}
## Tutorials

- :doc:\`Random number generation
  \<../tutorials/math/random_number_generation\>\`
:::

::: {#properties .classref-reftable-group .section}
## Properties

  --------------------------- -------------------------------------------------------------- -------------------------
  :ref:\`int\<class_int\>\`   :ref:\`seed\<class_RandomNumberGenerator_property_seed\>\`     `0`{.docutils .literal}
  :ref:\`int\<class_int\>\`   :ref:\`state\<class_RandomNumberGenerator_property_state\>\`   `0`{.docutils .literal}
  --------------------------- -------------------------------------------------------------- -------------------------
:::

::: {#methods .classref-reftable-group .section}
## Methods

  ------------------------------- ---------------------------------------------------------------------------------------------------------------------------------------------------------
  :ref:\`int\<class_int\>\`       :ref:\`rand_weighted\<class_RandomNumberGenerator_method_rand_weighted\>\`(weights: :ref:\`PackedFloat32Array\<class_PackedFloat32Array\>\`)
  :ref:\`float\<class_float\>\`   :ref:\`randf\<class_RandomNumberGenerator_method_randf\>\`()
  :ref:\`float\<class_float\>\`   :ref:\`randf_range\<class_RandomNumberGenerator_method_randf_range\>\`(from: :ref:\`float\<class_float\>\`, to: :ref:\`float\<class_float\>\`)
  :ref:\`float\<class_float\>\`   :ref:\`randfn\<class_RandomNumberGenerator_method_randfn\>\`(mean: :ref:\`float\<class_float\>\` = 0.0, deviation: :ref:\`float\<class_float\>\` = 1.0)
  :ref:\`int\<class_int\>\`       :ref:\`randi\<class_RandomNumberGenerator_method_randi\>\`()
  :ref:\`int\<class_int\>\`       :ref:\`randi_range\<class_RandomNumberGenerator_method_randi_range\>\`(from: :ref:\`int\<class_int\>\`, to: :ref:\`int\<class_int\>\`)
  \|void\|                        :ref:\`randomize\<class_RandomNumberGenerator_method_randomize\>\`()
  ------------------------------- ---------------------------------------------------------------------------------------------------------------------------------------------------------
:::

------------------------------------------------------------------------

::: {#property-descriptions .classref-descriptions-group .section}
## Property Descriptions

:ref:\`int\<class_int\>\` **seed** = `0`{.docutils .literal}
:ref:\`🔗\<class_RandomNumberGenerator_property_seed\>\`

- \|void\| **set_seed**(value: :ref:\`int\<class_int\>\`)
- :ref:\`int\<class_int\>\` **get_seed**()

Initializes the random number generator state based on the given seed
value. A given seed will give a reproducible sequence of pseudo-random
numbers.

**Note:** The RNG does not have an avalanche effect, and can output
similar random streams given similar seeds. Consider using a hash
function to improve your seed quality if they\'re sourced externally.

**Note:** Setting this property produces a side effect of changing the
internal :ref:\`state\<class_RandomNumberGenerator_property_state\>\`,
so make sure to initialize the seed *before* modifying the
:ref:\`state\<class_RandomNumberGenerator_property_state\>\`:

**Note:** The default value of this property is pseudo-random, and
changes when calling
:ref:\`randomize()\<class_RandomNumberGenerator_method_randomize\>\`.
The `0`{.docutils .literal} value documented here is a placeholder, and
not the actual default seed.

``` literal-block

var rng = RandomNumberGenerator.new()
rng.seed = hash("Godot")
rng.state = 100 # Restore to some previously saved state.
```

------------------------------------------------------------------------

:ref:\`int\<class_int\>\` **state** = `0`{.docutils .literal}
:ref:\`🔗\<class_RandomNumberGenerator_property_state\>\`

- \|void\| **set_state**(value: :ref:\`int\<class_int\>\`)
- :ref:\`int\<class_int\>\` **get_state**()

The current state of the random number generator. Save and restore this
property to restore the generator to a previous state:

``` literal-block

var rng = RandomNumberGenerator.new()
print(rng.randf())
var saved_state = rng.state # Store current state.
print(rng.randf()) # Advance internal state.
rng.state = saved_state # Restore the state.
print(rng.randf()) # Prints the same value as previously.
```

**Note:** Do not set state to arbitrary values, since the random number
generator requires the state to have certain qualities to behave
properly. It should only be set to values that came from the state
property itself. To initialize the random number generator with
arbitrary input, use
:ref:\`seed\<class_RandomNumberGenerator_property_seed\>\` instead.

**Note:** The default value of this property is pseudo-random, and
changes when calling
:ref:\`randomize()\<class_RandomNumberGenerator_method_randomize\>\`.
The `0`{.docutils .literal} value documented here is a placeholder, and
not the actual default state.
:::

------------------------------------------------------------------------

::: {#method-descriptions .classref-descriptions-group .section}
## Method Descriptions

:ref:\`int\<class_int\>\` **rand_weighted**(weights:
:ref:\`PackedFloat32Array\<class_PackedFloat32Array\>\`)
:ref:\`🔗\<class_RandomNumberGenerator_method_rand_weighted\>\`

Returns a random index with non-uniform weights. Prints an error and
returns [`-1`{.docutils .literal}](.pre) if the array is empty.

------------------------------------------------------------------------

:ref:\`float\<class_float\>\` **randf**()
:ref:\`🔗\<class_RandomNumberGenerator_method_randf\>\`

Returns a pseudo-random float between `0.0`{.docutils .literal} and
`1.0`{.docutils .literal} (inclusive).

------------------------------------------------------------------------

:ref:\`float\<class_float\>\` **randf_range**(from:
:ref:\`float\<class_float\>\`, to: :ref:\`float\<class_float\>\`)
:ref:\`🔗\<class_RandomNumberGenerator_method_randf_range\>\`

Returns a pseudo-random float between `from`{.docutils .literal} and
`to`{.docutils .literal} (inclusive).

------------------------------------------------------------------------

:ref:\`float\<class_float\>\` **randfn**(mean:
:ref:\`float\<class_float\>\` = 0.0, deviation:
:ref:\`float\<class_float\>\` = 1.0)
:ref:\`🔗\<class_RandomNumberGenerator_method_randfn\>\`

Returns a
[normally-distributed](https://en.wikipedia.org/wiki/Normal_distribution){.reference
.external}, pseudo-random floating-point number from the specified
`mean`{.docutils .literal} and a standard `deviation`{.docutils
.literal}. This is also known as a Gaussian distribution.

**Note:** This method uses the [Box-Muller
transform](https://en.wikipedia.org/wiki/Box%E2%80%93Muller_transform){.reference
.external} algorithm.

------------------------------------------------------------------------

:ref:\`int\<class_int\>\` **randi**()
:ref:\`🔗\<class_RandomNumberGenerator_method_randi\>\`

Returns a pseudo-random 32-bit unsigned integer between `0`{.docutils
.literal} and `4294967295`{.docutils .literal} (inclusive).

------------------------------------------------------------------------

:ref:\`int\<class_int\>\` **randi_range**(from:
:ref:\`int\<class_int\>\`, to: :ref:\`int\<class_int\>\`)
:ref:\`🔗\<class_RandomNumberGenerator_method_randi_range\>\`

Returns a pseudo-random 32-bit signed integer between `from`{.docutils
.literal} and `to`{.docutils .literal} (inclusive).

------------------------------------------------------------------------

\|void\| **randomize**()
:ref:\`🔗\<class_RandomNumberGenerator_method_randomize\>\`

Sets up a time-based seed for this **RandomNumberGenerator** instance.
Unlike the :ref:\`@GlobalScope\<class_@GlobalScope\>\` random number
generation functions, different **RandomNumberGenerator** instances can
use different seeds.
:::
:::::::::
::::::::::
