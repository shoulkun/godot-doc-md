::::::: document
  ------------- ------
  github_url:   hide
  ------------- ------

:::::: {#hmaccontext .section}
[]{#class-hmaccontext}

# HMACContext

**Inherits:** :ref:\`RefCounted\<class_RefCounted\>\` **\<**
:ref:\`Object\<class_Object\>\`

Used to create an HMAC for a message using a key.

::: {#description .classref-introduction-group .section}
## Description

The HMACContext class is useful for advanced HMAC use cases, such as
streaming the message as it supports creating the message over time
rather than providing it all at once.
:::

::: {#methods .classref-reftable-group .section}
## Methods

  --------------------------------------------------- ------------------------------------------------------------------------------------------------------------------------------------------------------------------------
  :ref:\`PackedByteArray\<class_PackedByteArray\>\`   :ref:\`finish\<class_HMACContext_method_finish\>\`()
  :ref:\`Error\<enum_@GlobalScope_Error\>\`          :ref:\`start\<class_HMACContext_method_start\>\`(hash_type: :ref:\`HashType\<enum_HashingContext_HashType\>\`, key: :ref:\`PackedByteArray\<class_PackedByteArray\>\`)
  :ref:\`Error\<enum_@GlobalScope_Error\>\`          :ref:\`update\<class_HMACContext_method_update\>\`(data: :ref:\`PackedByteArray\<class_PackedByteArray\>\`)
  --------------------------------------------------- ------------------------------------------------------------------------------------------------------------------------------------------------------------------------
:::

------------------------------------------------------------------------

::: {#method-descriptions .classref-descriptions-group .section}
## Method Descriptions

:ref:\`PackedByteArray\<class_PackedByteArray\>\` **finish**()
:ref:\`🔗\<class_HMACContext_method_finish\>\`

Returns the resulting HMAC. If the HMAC failed, an empty
:ref:\`PackedByteArray\<class_PackedByteArray\>\` is returned.

------------------------------------------------------------------------

:ref:\`Error\<enum_@GlobalScope_Error\>\` **start**(hash_type:
:ref:\`HashType\<enum_HashingContext_HashType\>\`, key:
:ref:\`PackedByteArray\<class_PackedByteArray\>\`)
:ref:\`🔗\<class_HMACContext_method_start\>\`

Initializes the HMACContext. This method cannot be called again on the
same HMACContext until
:ref:\`finish()\<class_HMACContext_method_finish\>\` has been called.

------------------------------------------------------------------------

:ref:\`Error\<enum_@GlobalScope_Error\>\` **update**(data:
:ref:\`PackedByteArray\<class_PackedByteArray\>\`)
:ref:\`🔗\<class_HMACContext_method_update\>\`

Updates the message to be HMACed. This can be called multiple times
before :ref:\`finish()\<class_HMACContext_method_finish\>\` is called to
append `data`{.docutils .literal} to the message, but cannot be called
until :ref:\`start()\<class_HMACContext_method_start\>\` has been
called.
:::
::::::
:::::::
