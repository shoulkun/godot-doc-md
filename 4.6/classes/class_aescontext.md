:::::::: document
  ------------- ------
  github_url:   hide
  ------------- ------

::::::: {#aescontext .section}
[]{#class-aescontext}

# AESContext

**Inherits:** :ref:\`RefCounted\<class_RefCounted\>\` **\<**
:ref:\`Object\<class_Object\>\`

Provides access to AES encryption/decryption of raw data.

::: {#description .classref-introduction-group .section}
## Description

This class holds the context information required for encryption and
decryption operations with AES (Advanced Encryption Standard). Both
AES-ECB and AES-CBC modes are supported.
:::

::: {#methods .classref-reftable-group .section}
## Methods

  --------------------------------------------------- ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------
  \|void\|                                            :ref:\`finish\<class_AESContext_method_finish\>\`()
  :ref:\`PackedByteArray\<class_PackedByteArray\>\`   :ref:\`get_iv_state\<class_AESContext_method_get_iv_state\>\`()
  :ref:\`Error\<enum_@GlobalScope_Error\>\`          :ref:\`start\<class_AESContext_method_start\>\`(mode: :ref:\`Mode\<enum_AESContext_Mode\>\`, key: :ref:\`PackedByteArray\<class_PackedByteArray\>\`, iv: :ref:\`PackedByteArray\<class_PackedByteArray\>\` = PackedByteArray())
  :ref:\`PackedByteArray\<class_PackedByteArray\>\`   :ref:\`update\<class_AESContext_method_update\>\`(src: :ref:\`PackedByteArray\<class_PackedByteArray\>\`)
  --------------------------------------------------- ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------
:::

------------------------------------------------------------------------

::: {#enumerations .classref-descriptions-group .section}
## Enumerations

enum **Mode**: :ref:\`🔗\<enum_AESContext_Mode\>\`

:ref:\`Mode\<enum_AESContext_Mode\>\` **MODE_ECB_ENCRYPT** =
`0`{.docutils .literal}

AES electronic codebook encryption mode.

:ref:\`Mode\<enum_AESContext_Mode\>\` **MODE_ECB_DECRYPT** =
`1`{.docutils .literal}

AES electronic codebook decryption mode.

:ref:\`Mode\<enum_AESContext_Mode\>\` **MODE_CBC_ENCRYPT** =
`2`{.docutils .literal}

AES cipher block chaining encryption mode.

:ref:\`Mode\<enum_AESContext_Mode\>\` **MODE_CBC_DECRYPT** =
`3`{.docutils .literal}

AES cipher block chaining decryption mode.

:ref:\`Mode\<enum_AESContext_Mode\>\` **MODE_MAX** = `4`{.docutils
.literal}

Maximum value for the mode enum.
:::

------------------------------------------------------------------------

::: {#method-descriptions .classref-descriptions-group .section}
## Method Descriptions

\|void\| **finish**() :ref:\`🔗\<class_AESContext_method_finish\>\`

Close this AES context so it can be started again. See
:ref:\`start()\<class_AESContext_method_start\>\`.

------------------------------------------------------------------------

:ref:\`PackedByteArray\<class_PackedByteArray\>\` **get_iv_state**()
:ref:\`🔗\<class_AESContext_method_get_iv_state\>\`

Get the current IV state for this context (IV gets updated when calling
:ref:\`update()\<class_AESContext_method_update\>\`). You normally
don\'t need this function.

**Note:** This function only makes sense when the context is started
with
:ref:\`MODE_CBC_ENCRYPT\<class_AESContext_constant_MODE_CBC_ENCRYPT\>\`
or
:ref:\`MODE_CBC_DECRYPT\<class_AESContext_constant_MODE_CBC_DECRYPT\>\`.

------------------------------------------------------------------------

:ref:\`Error\<enum_@GlobalScope_Error\>\` **start**(mode:
:ref:\`Mode\<enum_AESContext_Mode\>\`, key:
:ref:\`PackedByteArray\<class_PackedByteArray\>\`, iv:
:ref:\`PackedByteArray\<class_PackedByteArray\>\` = PackedByteArray())
:ref:\`🔗\<class_AESContext_method_start\>\`

Start the AES context in the given `mode`{.docutils .literal}. A
`key`{.docutils .literal} of either 16 or 32 bytes must always be
provided, while an `iv`{.docutils .literal} (initialization vector) of
exactly 16 bytes, is only needed when `mode`{.docutils .literal} is
either
:ref:\`MODE_CBC_ENCRYPT\<class_AESContext_constant_MODE_CBC_ENCRYPT\>\`
or
:ref:\`MODE_CBC_DECRYPT\<class_AESContext_constant_MODE_CBC_DECRYPT\>\`.

------------------------------------------------------------------------

:ref:\`PackedByteArray\<class_PackedByteArray\>\` **update**(src:
:ref:\`PackedByteArray\<class_PackedByteArray\>\`)
:ref:\`🔗\<class_AESContext_method_update\>\`

Run the desired operation for this AES context. Will return a
:ref:\`PackedByteArray\<class_PackedByteArray\>\` containing the result
of encrypting (or decrypting) the given `src`{.docutils .literal}. See
:ref:\`start()\<class_AESContext_method_start\>\` for mode of operation.

**Note:** The size of `src`{.docutils .literal} must be a multiple of
16. Apply some padding if needed.
:::
:::::::
::::::::
