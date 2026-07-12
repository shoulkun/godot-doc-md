:::::::: document
  ------------- ------
  github_url:   hide
  ------------- ------

::::::: {#hashingcontext .section}
[]{#class-hashingcontext}

# HashingContext

**Inherits:** :ref:\`RefCounted\<class_RefCounted\>\` **\<**
:ref:\`Object\<class_Object\>\`

Provides functionality for computing cryptographic hashes chunk by
chunk.

::: {#description .classref-introduction-group .section}
## Description

The HashingContext class provides an interface for computing
cryptographic hashes over multiple iterations. Useful for computing
hashes of big files (so you don\'t have to load them all in memory),
network streams, and data streams in general (so you don\'t have to hold
buffers).

The :ref:\`HashType\<enum_HashingContext_HashType\>\` enum shows the
supported hashing algorithms.
:::

::: {#methods .classref-reftable-group .section}
## Methods

  --------------------------------------------------- -----------------------------------------------------------------------------------------------------------------
  :ref:\`PackedByteArray\<class_PackedByteArray\>\`   :ref:\`finish\<class_HashingContext_method_finish\>\`()
  :ref:\`Error\<enum_@GlobalScope_Error\>\`          :ref:\`start\<class_HashingContext_method_start\>\`(type: :ref:\`HashType\<enum_HashingContext_HashType\>\`)
  :ref:\`Error\<enum_@GlobalScope_Error\>\`          :ref:\`update\<class_HashingContext_method_update\>\`(chunk: :ref:\`PackedByteArray\<class_PackedByteArray\>\`)
  --------------------------------------------------- -----------------------------------------------------------------------------------------------------------------
:::

------------------------------------------------------------------------

::: {#enumerations .classref-descriptions-group .section}
## Enumerations

enum **HashType**: :ref:\`🔗\<enum_HashingContext_HashType\>\`

:ref:\`HashType\<enum_HashingContext_HashType\>\` **HASH_MD5** =
`0`{.docutils .literal}

Hashing algorithm: MD5.

:ref:\`HashType\<enum_HashingContext_HashType\>\` **HASH_SHA1** =
`1`{.docutils .literal}

Hashing algorithm: SHA-1.

:ref:\`HashType\<enum_HashingContext_HashType\>\` **HASH_SHA256** =
`2`{.docutils .literal}

Hashing algorithm: SHA-256.
:::

------------------------------------------------------------------------

::: {#method-descriptions .classref-descriptions-group .section}
## Method Descriptions

:ref:\`PackedByteArray\<class_PackedByteArray\>\` **finish**()
:ref:\`🔗\<class_HashingContext_method_finish\>\`

Closes the current context, and return the computed hash.

------------------------------------------------------------------------

:ref:\`Error\<enum_@GlobalScope_Error\>\` **start**(type:
:ref:\`HashType\<enum_HashingContext_HashType\>\`)
:ref:\`🔗\<class_HashingContext_method_start\>\`

Starts a new hash computation of the given `type`{.docutils .literal}
(e.g. :ref:\`HASH_SHA256\<class_HashingContext_constant_HASH_SHA256\>\`
to start computation of an SHA-256).

------------------------------------------------------------------------

:ref:\`Error\<enum_@GlobalScope_Error\>\` **update**(chunk:
:ref:\`PackedByteArray\<class_PackedByteArray\>\`)
:ref:\`🔗\<class_HashingContext_method_update\>\`

Updates the computation with the given `chunk`{.docutils .literal} of
data.
:::
:::::::
::::::::
