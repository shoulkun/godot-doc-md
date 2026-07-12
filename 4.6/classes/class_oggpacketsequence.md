::::::::: document
  ------------- ------
  github_url:   hide
  ------------- ------

:::::::: {#oggpacketsequence .section}
[]{#class-oggpacketsequence}

# OggPacketSequence

**Inherits:** :ref:\`Resource\<class_Resource\>\` **\<**
:ref:\`RefCounted\<class_RefCounted\>\` **\<**
:ref:\`Object\<class_Object\>\`

A sequence of Ogg packets.

::: {#description .classref-introduction-group .section}
## Description

A sequence of Ogg packets.
:::

::: {#properties .classref-reftable-group .section}
## Properties

  ---------------------------------------------------------------- ---------------------------------------------------------------------------------- ------------------------------------------
  :ref:\`PackedInt64Array\<class_PackedInt64Array\>\`              :ref:\`granule_positions\<class_OggPacketSequence_property_granule_positions\>\`   `PackedInt64Array()`{.docutils .literal}
  :ref:\`Array\<class_Array\>\`\[:ref:\`Array\<class_Array\>\`\]   :ref:\`packet_data\<class_OggPacketSequence_property_packet_data\>\`               `[]`{.docutils .literal}
  :ref:\`float\<class_float\>\`                                    :ref:\`sampling_rate\<class_OggPacketSequence_property_sampling_rate\>\`           `0.0`{.docutils .literal}
  ---------------------------------------------------------------- ---------------------------------------------------------------------------------- ------------------------------------------
:::

::: {#methods .classref-reftable-group .section}
## Methods

  ------------------------------- ------------------------------------------------------------------------------
  :ref:\`float\<class_float\>\`   :ref:\`get_length\<class_OggPacketSequence_method_get_length\>\`() \|const\|
  ------------------------------- ------------------------------------------------------------------------------
:::

------------------------------------------------------------------------

::: {#property-descriptions .classref-descriptions-group .section}
## Property Descriptions

:ref:\`PackedInt64Array\<class_PackedInt64Array\>\`
**granule_positions** = `PackedInt64Array()`{.docutils .literal}
:ref:\`🔗\<class_OggPacketSequence_property_granule_positions\>\`

- \|void\| **set_packet_granule_positions**(value:
  :ref:\`PackedInt64Array\<class_PackedInt64Array\>\`)
- :ref:\`PackedInt64Array\<class_PackedInt64Array\>\`
  **get_packet_granule_positions**()

Contains the granule positions for each page in this packet sequence.

**Note:** The returned array is *copied* and any changes to it will not
update the original property value. See
:ref:\`PackedInt64Array\<class_PackedInt64Array\>\` for more details.

------------------------------------------------------------------------

:ref:\`Array\<class_Array\>\`\[:ref:\`Array\<class_Array\>\`\]
**packet_data** = `[]`{.docutils .literal}
:ref:\`🔗\<class_OggPacketSequence_property_packet_data\>\`

- \|void\| **set_packet_data**(value:
  :ref:\`Array\<class_Array\>\`\[:ref:\`Array\<class_Array\>\`\])
- :ref:\`Array\<class_Array\>\`\[:ref:\`Array\<class_Array\>\`\]
  **get_packet_data**()

Contains the raw packets that make up this OggPacketSequence.

------------------------------------------------------------------------

:ref:\`float\<class_float\>\` **sampling_rate** = `0.0`{.docutils
.literal} :ref:\`🔗\<class_OggPacketSequence_property_sampling_rate\>\`

- \|void\| **set_sampling_rate**(value: :ref:\`float\<class_float\>\`)
- :ref:\`float\<class_float\>\` **get_sampling_rate**()

Holds sample rate information about this sequence. Must be set by
another class that actually understands the codec.
:::

------------------------------------------------------------------------

::: {#method-descriptions .classref-descriptions-group .section}
## Method Descriptions

:ref:\`float\<class_float\>\` **get_length**() \|const\|
:ref:\`🔗\<class_OggPacketSequence_method_get_length\>\`

The length of this stream, in seconds.
:::
::::::::
:::::::::
