:::::::::::::::::::::: document
  ------------- ------
  github_url:   hide
  ------------- ------

::::::::::::::::::::: {#audioeffectchorus .section}
[]{#class-audioeffectchorus}

# AudioEffectChorus

**Inherits:** :ref:\`AudioEffect\<class_AudioEffect\>\` **\<**
:ref:\`Resource\<class_Resource\>\` **\<**
:ref:\`RefCounted\<class_RefCounted\>\` **\<**
:ref:\`Object\<class_Object\>\`

Adds a chorus audio effect.

::: {#description .classref-introduction-group .section}
## Description

Adds a chorus audio effect. The effect applies a filter with voices to
duplicate the audio source and manipulate it through the filter.
:::

::: {#tutorials .classref-introduction-group .section}
## Tutorials

- :doc:\`Audio buses \<../tutorials/audio/audio_buses\>\`
:::

::: {#properties .classref-reftable-group .section}
## Properties

  ------------------------------- ---------------------------------------------------------------------------------- ------------------------------------
  :ref:\`float\<class_float\>\`   :ref:\`dry\<class_AudioEffectChorus_property_dry\>\`                               `1.0`{.docutils .literal}
  :ref:\`float\<class_float\>\`   :ref:\`voice/1/cutoff_hz\<class_AudioEffectChorus_property_voice/1/cutoff_hz\>\`   `8000.0`{.docutils .literal}
  :ref:\`float\<class_float\>\`   :ref:\`voice/1/delay_ms\<class_AudioEffectChorus_property_voice/1/delay_ms\>\`     `15.0`{.docutils .literal}
  :ref:\`float\<class_float\>\`   :ref:\`voice/1/depth_ms\<class_AudioEffectChorus_property_voice/1/depth_ms\>\`     `2.0`{.docutils .literal}
  :ref:\`float\<class_float\>\`   :ref:\`voice/1/level_db\<class_AudioEffectChorus_property_voice/1/level_db\>\`     `0.0`{.docutils .literal}
  :ref:\`float\<class_float\>\`   :ref:\`voice/1/pan\<class_AudioEffectChorus_property_voice/1/pan\>\`               [`-0.5`{.docutils .literal}](.pre)
  :ref:\`float\<class_float\>\`   :ref:\`voice/1/rate_hz\<class_AudioEffectChorus_property_voice/1/rate_hz\>\`       `0.8`{.docutils .literal}
  :ref:\`float\<class_float\>\`   :ref:\`voice/2/cutoff_hz\<class_AudioEffectChorus_property_voice/2/cutoff_hz\>\`   `8000.0`{.docutils .literal}
  :ref:\`float\<class_float\>\`   :ref:\`voice/2/delay_ms\<class_AudioEffectChorus_property_voice/2/delay_ms\>\`     `20.0`{.docutils .literal}
  :ref:\`float\<class_float\>\`   :ref:\`voice/2/depth_ms\<class_AudioEffectChorus_property_voice/2/depth_ms\>\`     `3.0`{.docutils .literal}
  :ref:\`float\<class_float\>\`   :ref:\`voice/2/level_db\<class_AudioEffectChorus_property_voice/2/level_db\>\`     `0.0`{.docutils .literal}
  :ref:\`float\<class_float\>\`   :ref:\`voice/2/pan\<class_AudioEffectChorus_property_voice/2/pan\>\`               `0.5`{.docutils .literal}
  :ref:\`float\<class_float\>\`   :ref:\`voice/2/rate_hz\<class_AudioEffectChorus_property_voice/2/rate_hz\>\`       `1.2`{.docutils .literal}
  :ref:\`float\<class_float\>\`   :ref:\`voice/3/cutoff_hz\<class_AudioEffectChorus_property_voice/3/cutoff_hz\>\`    
  :ref:\`float\<class_float\>\`   :ref:\`voice/3/delay_ms\<class_AudioEffectChorus_property_voice/3/delay_ms\>\`      
  :ref:\`float\<class_float\>\`   :ref:\`voice/3/depth_ms\<class_AudioEffectChorus_property_voice/3/depth_ms\>\`      
  :ref:\`float\<class_float\>\`   :ref:\`voice/3/level_db\<class_AudioEffectChorus_property_voice/3/level_db\>\`      
  :ref:\`float\<class_float\>\`   :ref:\`voice/3/pan\<class_AudioEffectChorus_property_voice/3/pan\>\`                
  :ref:\`float\<class_float\>\`   :ref:\`voice/3/rate_hz\<class_AudioEffectChorus_property_voice/3/rate_hz\>\`        
  :ref:\`float\<class_float\>\`   :ref:\`voice/4/cutoff_hz\<class_AudioEffectChorus_property_voice/4/cutoff_hz\>\`    
  :ref:\`float\<class_float\>\`   :ref:\`voice/4/delay_ms\<class_AudioEffectChorus_property_voice/4/delay_ms\>\`      
  :ref:\`float\<class_float\>\`   :ref:\`voice/4/depth_ms\<class_AudioEffectChorus_property_voice/4/depth_ms\>\`      
  :ref:\`float\<class_float\>\`   :ref:\`voice/4/level_db\<class_AudioEffectChorus_property_voice/4/level_db\>\`      
  :ref:\`float\<class_float\>\`   :ref:\`voice/4/pan\<class_AudioEffectChorus_property_voice/4/pan\>\`                
  :ref:\`float\<class_float\>\`   :ref:\`voice/4/rate_hz\<class_AudioEffectChorus_property_voice/4/rate_hz\>\`        
  :ref:\`int\<class_int\>\`       :ref:\`voice_count\<class_AudioEffectChorus_property_voice_count\>\`               `2`{.docutils .literal}
  :ref:\`float\<class_float\>\`   :ref:\`wet\<class_AudioEffectChorus_property_wet\>\`                               `0.5`{.docutils .literal}
  ------------------------------- ---------------------------------------------------------------------------------- ------------------------------------
:::

::: {#methods .classref-reftable-group .section}
## Methods

  ------------------------------- --------------------------------------------------------------------------------------------------------------------------------------------------------------------
  :ref:\`float\<class_float\>\`   :ref:\`get_voice_cutoff_hz\<class_AudioEffectChorus_method_get_voice_cutoff_hz\>\`(voice_idx: :ref:\`int\<class_int\>\`) \|const\|
  :ref:\`float\<class_float\>\`   :ref:\`get_voice_delay_ms\<class_AudioEffectChorus_method_get_voice_delay_ms\>\`(voice_idx: :ref:\`int\<class_int\>\`) \|const\|
  :ref:\`float\<class_float\>\`   :ref:\`get_voice_depth_ms\<class_AudioEffectChorus_method_get_voice_depth_ms\>\`(voice_idx: :ref:\`int\<class_int\>\`) \|const\|
  :ref:\`float\<class_float\>\`   :ref:\`get_voice_level_db\<class_AudioEffectChorus_method_get_voice_level_db\>\`(voice_idx: :ref:\`int\<class_int\>\`) \|const\|
  :ref:\`float\<class_float\>\`   :ref:\`get_voice_pan\<class_AudioEffectChorus_method_get_voice_pan\>\`(voice_idx: :ref:\`int\<class_int\>\`) \|const\|
  :ref:\`float\<class_float\>\`   :ref:\`get_voice_rate_hz\<class_AudioEffectChorus_method_get_voice_rate_hz\>\`(voice_idx: :ref:\`int\<class_int\>\`) \|const\|
  \|void\|                        :ref:\`set_voice_cutoff_hz\<class_AudioEffectChorus_method_set_voice_cutoff_hz\>\`(voice_idx: :ref:\`int\<class_int\>\`, cutoff_hz: :ref:\`float\<class_float\>\`)
  \|void\|                        :ref:\`set_voice_delay_ms\<class_AudioEffectChorus_method_set_voice_delay_ms\>\`(voice_idx: :ref:\`int\<class_int\>\`, delay_ms: :ref:\`float\<class_float\>\`)
  \|void\|                        :ref:\`set_voice_depth_ms\<class_AudioEffectChorus_method_set_voice_depth_ms\>\`(voice_idx: :ref:\`int\<class_int\>\`, depth_ms: :ref:\`float\<class_float\>\`)
  \|void\|                        :ref:\`set_voice_level_db\<class_AudioEffectChorus_method_set_voice_level_db\>\`(voice_idx: :ref:\`int\<class_int\>\`, level_db: :ref:\`float\<class_float\>\`)
  \|void\|                        :ref:\`set_voice_pan\<class_AudioEffectChorus_method_set_voice_pan\>\`(voice_idx: :ref:\`int\<class_int\>\`, pan: :ref:\`float\<class_float\>\`)
  \|void\|                        :ref:\`set_voice_rate_hz\<class_AudioEffectChorus_method_set_voice_rate_hz\>\`(voice_idx: :ref:\`int\<class_int\>\`, rate_hz: :ref:\`float\<class_float\>\`)
  ------------------------------- --------------------------------------------------------------------------------------------------------------------------------------------------------------------
:::

------------------------------------------------------------------------

::: {#property-descriptions .classref-descriptions-group .section}
## Property Descriptions

:ref:\`float\<class_float\>\` **dry** = `1.0`{.docutils .literal}
:ref:\`🔗\<class_AudioEffectChorus_property_dry\>\`

- \|void\| **set_dry**(value: :ref:\`float\<class_float\>\`)
- :ref:\`float\<class_float\>\` **get_dry**()

The effect\'s raw signal.

------------------------------------------------------------------------

:ref:\`float\<class_float\>\` **voice/1/cutoff_hz** = `8000.0`{.docutils
.literal}
:ref:\`🔗\<class_AudioEffectChorus_property_voice/1/cutoff_hz\>\`

- \|void\| **set_voice_cutoff_hz**(voice_idx: :ref:\`int\<class_int\>\`,
  cutoff_hz: :ref:\`float\<class_float\>\`)
- :ref:\`float\<class_float\>\` **get_voice_cutoff_hz**(voice_idx:
  :ref:\`int\<class_int\>\`) \|const\|

The voice\'s cutoff frequency.

------------------------------------------------------------------------

:ref:\`float\<class_float\>\` **voice/1/delay_ms** = `15.0`{.docutils
.literal}
:ref:\`🔗\<class_AudioEffectChorus_property_voice/1/delay_ms\>\`

- \|void\| **set_voice_delay_ms**(voice_idx: :ref:\`int\<class_int\>\`,
  delay_ms: :ref:\`float\<class_float\>\`)
- :ref:\`float\<class_float\>\` **get_voice_delay_ms**(voice_idx:
  :ref:\`int\<class_int\>\`) \|const\|

The voice\'s signal delay.

------------------------------------------------------------------------

:ref:\`float\<class_float\>\` **voice/1/depth_ms** = `2.0`{.docutils
.literal}
:ref:\`🔗\<class_AudioEffectChorus_property_voice/1/depth_ms\>\`

- \|void\| **set_voice_depth_ms**(voice_idx: :ref:\`int\<class_int\>\`,
  depth_ms: :ref:\`float\<class_float\>\`)
- :ref:\`float\<class_float\>\` **get_voice_depth_ms**(voice_idx:
  :ref:\`int\<class_int\>\`) \|const\|

The voice filter\'s depth.

------------------------------------------------------------------------

:ref:\`float\<class_float\>\` **voice/1/level_db** = `0.0`{.docutils
.literal}
:ref:\`🔗\<class_AudioEffectChorus_property_voice/1/level_db\>\`

- \|void\| **set_voice_level_db**(voice_idx: :ref:\`int\<class_int\>\`,
  level_db: :ref:\`float\<class_float\>\`)
- :ref:\`float\<class_float\>\` **get_voice_level_db**(voice_idx:
  :ref:\`int\<class_int\>\`) \|const\|

The voice\'s volume.

------------------------------------------------------------------------

:ref:\`float\<class_float\>\` **voice/1/pan** = [`-0.5`{.docutils
.literal}](.pre)
:ref:\`🔗\<class_AudioEffectChorus_property_voice/1/pan\>\`

- \|void\| **set_voice_pan**(voice_idx: :ref:\`int\<class_int\>\`, pan:
  :ref:\`float\<class_float\>\`)
- :ref:\`float\<class_float\>\` **get_voice_pan**(voice_idx:
  :ref:\`int\<class_int\>\`) \|const\|

The voice\'s pan level.

------------------------------------------------------------------------

:ref:\`float\<class_float\>\` **voice/1/rate_hz** = `0.8`{.docutils
.literal}
:ref:\`🔗\<class_AudioEffectChorus_property_voice/1/rate_hz\>\`

- \|void\| **set_voice_rate_hz**(voice_idx: :ref:\`int\<class_int\>\`,
  rate_hz: :ref:\`float\<class_float\>\`)
- :ref:\`float\<class_float\>\` **get_voice_rate_hz**(voice_idx:
  :ref:\`int\<class_int\>\`) \|const\|

The voice\'s filter rate.

------------------------------------------------------------------------

:ref:\`float\<class_float\>\` **voice/2/cutoff_hz** = `8000.0`{.docutils
.literal}
:ref:\`🔗\<class_AudioEffectChorus_property_voice/2/cutoff_hz\>\`

- \|void\| **set_voice_cutoff_hz**(voice_idx: :ref:\`int\<class_int\>\`,
  cutoff_hz: :ref:\`float\<class_float\>\`)
- :ref:\`float\<class_float\>\` **get_voice_cutoff_hz**(voice_idx:
  :ref:\`int\<class_int\>\`) \|const\|

The voice\'s cutoff frequency.

------------------------------------------------------------------------

:ref:\`float\<class_float\>\` **voice/2/delay_ms** = `20.0`{.docutils
.literal}
:ref:\`🔗\<class_AudioEffectChorus_property_voice/2/delay_ms\>\`

- \|void\| **set_voice_delay_ms**(voice_idx: :ref:\`int\<class_int\>\`,
  delay_ms: :ref:\`float\<class_float\>\`)
- :ref:\`float\<class_float\>\` **get_voice_delay_ms**(voice_idx:
  :ref:\`int\<class_int\>\`) \|const\|

The voice\'s signal delay.

------------------------------------------------------------------------

:ref:\`float\<class_float\>\` **voice/2/depth_ms** = `3.0`{.docutils
.literal}
:ref:\`🔗\<class_AudioEffectChorus_property_voice/2/depth_ms\>\`

- \|void\| **set_voice_depth_ms**(voice_idx: :ref:\`int\<class_int\>\`,
  depth_ms: :ref:\`float\<class_float\>\`)
- :ref:\`float\<class_float\>\` **get_voice_depth_ms**(voice_idx:
  :ref:\`int\<class_int\>\`) \|const\|

The voice filter\'s depth.

------------------------------------------------------------------------

:ref:\`float\<class_float\>\` **voice/2/level_db** = `0.0`{.docutils
.literal}
:ref:\`🔗\<class_AudioEffectChorus_property_voice/2/level_db\>\`

- \|void\| **set_voice_level_db**(voice_idx: :ref:\`int\<class_int\>\`,
  level_db: :ref:\`float\<class_float\>\`)
- :ref:\`float\<class_float\>\` **get_voice_level_db**(voice_idx:
  :ref:\`int\<class_int\>\`) \|const\|

The voice\'s volume.

------------------------------------------------------------------------

:ref:\`float\<class_float\>\` **voice/2/pan** = `0.5`{.docutils
.literal} :ref:\`🔗\<class_AudioEffectChorus_property_voice/2/pan\>\`

- \|void\| **set_voice_pan**(voice_idx: :ref:\`int\<class_int\>\`, pan:
  :ref:\`float\<class_float\>\`)
- :ref:\`float\<class_float\>\` **get_voice_pan**(voice_idx:
  :ref:\`int\<class_int\>\`) \|const\|

The voice\'s pan level.

------------------------------------------------------------------------

:ref:\`float\<class_float\>\` **voice/2/rate_hz** = `1.2`{.docutils
.literal}
:ref:\`🔗\<class_AudioEffectChorus_property_voice/2/rate_hz\>\`

- \|void\| **set_voice_rate_hz**(voice_idx: :ref:\`int\<class_int\>\`,
  rate_hz: :ref:\`float\<class_float\>\`)
- :ref:\`float\<class_float\>\` **get_voice_rate_hz**(voice_idx:
  :ref:\`int\<class_int\>\`) \|const\|

The voice\'s filter rate.

------------------------------------------------------------------------

:ref:\`float\<class_float\>\` **voice/3/cutoff_hz**
:ref:\`🔗\<class_AudioEffectChorus_property_voice/3/cutoff_hz\>\`

- \|void\| **set_voice_cutoff_hz**(voice_idx: :ref:\`int\<class_int\>\`,
  cutoff_hz: :ref:\`float\<class_float\>\`)
- :ref:\`float\<class_float\>\` **get_voice_cutoff_hz**(voice_idx:
  :ref:\`int\<class_int\>\`) \|const\|

The voice\'s cutoff frequency.

------------------------------------------------------------------------

:ref:\`float\<class_float\>\` **voice/3/delay_ms**
:ref:\`🔗\<class_AudioEffectChorus_property_voice/3/delay_ms\>\`

- \|void\| **set_voice_delay_ms**(voice_idx: :ref:\`int\<class_int\>\`,
  delay_ms: :ref:\`float\<class_float\>\`)
- :ref:\`float\<class_float\>\` **get_voice_delay_ms**(voice_idx:
  :ref:\`int\<class_int\>\`) \|const\|

The voice\'s signal delay.

------------------------------------------------------------------------

:ref:\`float\<class_float\>\` **voice/3/depth_ms**
:ref:\`🔗\<class_AudioEffectChorus_property_voice/3/depth_ms\>\`

- \|void\| **set_voice_depth_ms**(voice_idx: :ref:\`int\<class_int\>\`,
  depth_ms: :ref:\`float\<class_float\>\`)
- :ref:\`float\<class_float\>\` **get_voice_depth_ms**(voice_idx:
  :ref:\`int\<class_int\>\`) \|const\|

The voice filter\'s depth.

------------------------------------------------------------------------

:ref:\`float\<class_float\>\` **voice/3/level_db**
:ref:\`🔗\<class_AudioEffectChorus_property_voice/3/level_db\>\`

- \|void\| **set_voice_level_db**(voice_idx: :ref:\`int\<class_int\>\`,
  level_db: :ref:\`float\<class_float\>\`)
- :ref:\`float\<class_float\>\` **get_voice_level_db**(voice_idx:
  :ref:\`int\<class_int\>\`) \|const\|

The voice\'s volume.

------------------------------------------------------------------------

:ref:\`float\<class_float\>\` **voice/3/pan**
:ref:\`🔗\<class_AudioEffectChorus_property_voice/3/pan\>\`

- \|void\| **set_voice_pan**(voice_idx: :ref:\`int\<class_int\>\`, pan:
  :ref:\`float\<class_float\>\`)
- :ref:\`float\<class_float\>\` **get_voice_pan**(voice_idx:
  :ref:\`int\<class_int\>\`) \|const\|

The voice\'s pan level.

------------------------------------------------------------------------

:ref:\`float\<class_float\>\` **voice/3/rate_hz**
:ref:\`🔗\<class_AudioEffectChorus_property_voice/3/rate_hz\>\`

- \|void\| **set_voice_rate_hz**(voice_idx: :ref:\`int\<class_int\>\`,
  rate_hz: :ref:\`float\<class_float\>\`)
- :ref:\`float\<class_float\>\` **get_voice_rate_hz**(voice_idx:
  :ref:\`int\<class_int\>\`) \|const\|

The voice\'s filter rate.

------------------------------------------------------------------------

:ref:\`float\<class_float\>\` **voice/4/cutoff_hz**
:ref:\`🔗\<class_AudioEffectChorus_property_voice/4/cutoff_hz\>\`

- \|void\| **set_voice_cutoff_hz**(voice_idx: :ref:\`int\<class_int\>\`,
  cutoff_hz: :ref:\`float\<class_float\>\`)
- :ref:\`float\<class_float\>\` **get_voice_cutoff_hz**(voice_idx:
  :ref:\`int\<class_int\>\`) \|const\|

The voice\'s cutoff frequency.

------------------------------------------------------------------------

:ref:\`float\<class_float\>\` **voice/4/delay_ms**
:ref:\`🔗\<class_AudioEffectChorus_property_voice/4/delay_ms\>\`

- \|void\| **set_voice_delay_ms**(voice_idx: :ref:\`int\<class_int\>\`,
  delay_ms: :ref:\`float\<class_float\>\`)
- :ref:\`float\<class_float\>\` **get_voice_delay_ms**(voice_idx:
  :ref:\`int\<class_int\>\`) \|const\|

The voice\'s signal delay.

------------------------------------------------------------------------

:ref:\`float\<class_float\>\` **voice/4/depth_ms**
:ref:\`🔗\<class_AudioEffectChorus_property_voice/4/depth_ms\>\`

- \|void\| **set_voice_depth_ms**(voice_idx: :ref:\`int\<class_int\>\`,
  depth_ms: :ref:\`float\<class_float\>\`)
- :ref:\`float\<class_float\>\` **get_voice_depth_ms**(voice_idx:
  :ref:\`int\<class_int\>\`) \|const\|

The voice filter\'s depth.

------------------------------------------------------------------------

:ref:\`float\<class_float\>\` **voice/4/level_db**
:ref:\`🔗\<class_AudioEffectChorus_property_voice/4/level_db\>\`

- \|void\| **set_voice_level_db**(voice_idx: :ref:\`int\<class_int\>\`,
  level_db: :ref:\`float\<class_float\>\`)
- :ref:\`float\<class_float\>\` **get_voice_level_db**(voice_idx:
  :ref:\`int\<class_int\>\`) \|const\|

The voice\'s volume.

------------------------------------------------------------------------

:ref:\`float\<class_float\>\` **voice/4/pan**
:ref:\`🔗\<class_AudioEffectChorus_property_voice/4/pan\>\`

- \|void\| **set_voice_pan**(voice_idx: :ref:\`int\<class_int\>\`, pan:
  :ref:\`float\<class_float\>\`)
- :ref:\`float\<class_float\>\` **get_voice_pan**(voice_idx:
  :ref:\`int\<class_int\>\`) \|const\|

The voice\'s pan level.

------------------------------------------------------------------------

:ref:\`float\<class_float\>\` **voice/4/rate_hz**
:ref:\`🔗\<class_AudioEffectChorus_property_voice/4/rate_hz\>\`

- \|void\| **set_voice_rate_hz**(voice_idx: :ref:\`int\<class_int\>\`,
  rate_hz: :ref:\`float\<class_float\>\`)
- :ref:\`float\<class_float\>\` **get_voice_rate_hz**(voice_idx:
  :ref:\`int\<class_int\>\`) \|const\|

The voice\'s filter rate.

------------------------------------------------------------------------

:ref:\`int\<class_int\>\` **voice_count** = `2`{.docutils .literal}
:ref:\`🔗\<class_AudioEffectChorus_property_voice_count\>\`

- \|void\| **set_voice_count**(value: :ref:\`int\<class_int\>\`)
- :ref:\`int\<class_int\>\` **get_voice_count**()

The number of voices in the effect.

------------------------------------------------------------------------

:ref:\`float\<class_float\>\` **wet** = `0.5`{.docutils .literal}
:ref:\`🔗\<class_AudioEffectChorus_property_wet\>\`

- \|void\| **set_wet**(value: :ref:\`float\<class_float\>\`)
- :ref:\`float\<class_float\>\` **get_wet**()

The effect\'s processed signal.
:::

------------------------------------------------------------------------

::::::::::::::: {#method-descriptions .classref-descriptions-group .section}
## Method Descriptions

:ref:\`float\<class_float\>\` **get_voice_cutoff_hz**(voice_idx:
:ref:\`int\<class_int\>\`) \|const\|
:ref:\`🔗\<class_AudioEffectChorus_method_get_voice_cutoff_hz\>\`

::: {.contribute .docutils .container}
There is currently no description for this method. Please help us by
[contributing
one](https://contributing.godotengine.org/en/latest/documentation/class_reference.html){.reference
.external}!
:::

------------------------------------------------------------------------

:ref:\`float\<class_float\>\` **get_voice_delay_ms**(voice_idx:
:ref:\`int\<class_int\>\`) \|const\|
:ref:\`🔗\<class_AudioEffectChorus_method_get_voice_delay_ms\>\`

::: {.contribute .docutils .container}
There is currently no description for this method. Please help us by
[contributing
one](https://contributing.godotengine.org/en/latest/documentation/class_reference.html){.reference
.external}!
:::

------------------------------------------------------------------------

:ref:\`float\<class_float\>\` **get_voice_depth_ms**(voice_idx:
:ref:\`int\<class_int\>\`) \|const\|
:ref:\`🔗\<class_AudioEffectChorus_method_get_voice_depth_ms\>\`

::: {.contribute .docutils .container}
There is currently no description for this method. Please help us by
[contributing
one](https://contributing.godotengine.org/en/latest/documentation/class_reference.html){.reference
.external}!
:::

------------------------------------------------------------------------

:ref:\`float\<class_float\>\` **get_voice_level_db**(voice_idx:
:ref:\`int\<class_int\>\`) \|const\|
:ref:\`🔗\<class_AudioEffectChorus_method_get_voice_level_db\>\`

::: {.contribute .docutils .container}
There is currently no description for this method. Please help us by
[contributing
one](https://contributing.godotengine.org/en/latest/documentation/class_reference.html){.reference
.external}!
:::

------------------------------------------------------------------------

:ref:\`float\<class_float\>\` **get_voice_pan**(voice_idx:
:ref:\`int\<class_int\>\`) \|const\|
:ref:\`🔗\<class_AudioEffectChorus_method_get_voice_pan\>\`

::: {.contribute .docutils .container}
There is currently no description for this method. Please help us by
[contributing
one](https://contributing.godotengine.org/en/latest/documentation/class_reference.html){.reference
.external}!
:::

------------------------------------------------------------------------

:ref:\`float\<class_float\>\` **get_voice_rate_hz**(voice_idx:
:ref:\`int\<class_int\>\`) \|const\|
:ref:\`🔗\<class_AudioEffectChorus_method_get_voice_rate_hz\>\`

::: {.contribute .docutils .container}
There is currently no description for this method. Please help us by
[contributing
one](https://contributing.godotengine.org/en/latest/documentation/class_reference.html){.reference
.external}!
:::

------------------------------------------------------------------------

\|void\| **set_voice_cutoff_hz**(voice_idx: :ref:\`int\<class_int\>\`,
cutoff_hz: :ref:\`float\<class_float\>\`)
:ref:\`🔗\<class_AudioEffectChorus_method_set_voice_cutoff_hz\>\`

::: {.contribute .docutils .container}
There is currently no description for this method. Please help us by
[contributing
one](https://contributing.godotengine.org/en/latest/documentation/class_reference.html){.reference
.external}!
:::

------------------------------------------------------------------------

\|void\| **set_voice_delay_ms**(voice_idx: :ref:\`int\<class_int\>\`,
delay_ms: :ref:\`float\<class_float\>\`)
:ref:\`🔗\<class_AudioEffectChorus_method_set_voice_delay_ms\>\`

::: {.contribute .docutils .container}
There is currently no description for this method. Please help us by
[contributing
one](https://contributing.godotengine.org/en/latest/documentation/class_reference.html){.reference
.external}!
:::

------------------------------------------------------------------------

\|void\| **set_voice_depth_ms**(voice_idx: :ref:\`int\<class_int\>\`,
depth_ms: :ref:\`float\<class_float\>\`)
:ref:\`🔗\<class_AudioEffectChorus_method_set_voice_depth_ms\>\`

::: {.contribute .docutils .container}
There is currently no description for this method. Please help us by
[contributing
one](https://contributing.godotengine.org/en/latest/documentation/class_reference.html){.reference
.external}!
:::

------------------------------------------------------------------------

\|void\| **set_voice_level_db**(voice_idx: :ref:\`int\<class_int\>\`,
level_db: :ref:\`float\<class_float\>\`)
:ref:\`🔗\<class_AudioEffectChorus_method_set_voice_level_db\>\`

::: {.contribute .docutils .container}
There is currently no description for this method. Please help us by
[contributing
one](https://contributing.godotengine.org/en/latest/documentation/class_reference.html){.reference
.external}!
:::

------------------------------------------------------------------------

\|void\| **set_voice_pan**(voice_idx: :ref:\`int\<class_int\>\`, pan:
:ref:\`float\<class_float\>\`)
:ref:\`🔗\<class_AudioEffectChorus_method_set_voice_pan\>\`

::: {.contribute .docutils .container}
There is currently no description for this method. Please help us by
[contributing
one](https://contributing.godotengine.org/en/latest/documentation/class_reference.html){.reference
.external}!
:::

------------------------------------------------------------------------

\|void\| **set_voice_rate_hz**(voice_idx: :ref:\`int\<class_int\>\`,
rate_hz: :ref:\`float\<class_float\>\`)
:ref:\`🔗\<class_AudioEffectChorus_method_set_voice_rate_hz\>\`

::: {.contribute .docutils .container}
There is currently no description for this method. Please help us by
[contributing
one](https://contributing.godotengine.org/en/latest/documentation/class_reference.html){.reference
.external}!
:::
:::::::::::::::
:::::::::::::::::::::
::::::::::::::::::::::
