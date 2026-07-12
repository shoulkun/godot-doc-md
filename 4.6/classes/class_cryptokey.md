:::::::: document
  ------------- ------
  github_url:   hide
  ------------- ------

::::::: {#cryptokey .section}
[]{#class-cryptokey}

# CryptoKey

**Inherits:** :ref:\`Resource\<class_Resource\>\` **\<**
:ref:\`RefCounted\<class_RefCounted\>\` **\<**
:ref:\`Object\<class_Object\>\`

A cryptographic key (RSA or elliptic-curve).

::: {#description .classref-introduction-group .section}
## Description

The CryptoKey class represents a cryptographic key. Keys can be loaded
and saved like any other :ref:\`Resource\<class_Resource\>\`.

They can be used to generate a self-signed
:ref:\`X509Certificate\<class_X509Certificate\>\` via
:ref:\`Crypto.generate_self_signed_certificate()\<class_Crypto_method_generate_self_signed_certificate\>\`
and as private key in
:ref:\`StreamPeerTLS.accept_stream()\<class_StreamPeerTLS_method_accept_stream\>\`
along with the appropriate certificate.
:::

::: {#tutorials .classref-introduction-group .section}
## Tutorials

- :doc:\`SSL certificates \<../tutorials/networking/ssl_certificates\>\`
:::

::: {#methods .classref-reftable-group .section}
## Methods

  -------------------------------------------- ---------------------------------------------------------------------------------------------------------------------------------------------------------------------
  :ref:\`bool\<class_bool\>\`                  :ref:\`is_public_only\<class_CryptoKey_method_is_public_only\>\`() \|const\|
  :ref:\`Error\<enum_@GlobalScope_Error\>\`   :ref:\`load\<class_CryptoKey_method_load\>\`(path: :ref:\`String\<class_String\>\`, public_only: :ref:\`bool\<class_bool\>\` = false)
  :ref:\`Error\<enum_@GlobalScope_Error\>\`   :ref:\`load_from_string\<class_CryptoKey_method_load_from_string\>\`(string_key: :ref:\`String\<class_String\>\`, public_only: :ref:\`bool\<class_bool\>\` = false)
  :ref:\`Error\<enum_@GlobalScope_Error\>\`   :ref:\`save\<class_CryptoKey_method_save\>\`(path: :ref:\`String\<class_String\>\`, public_only: :ref:\`bool\<class_bool\>\` = false)
  :ref:\`String\<class_String\>\`              :ref:\`save_to_string\<class_CryptoKey_method_save_to_string\>\`(public_only: :ref:\`bool\<class_bool\>\` = false)
  -------------------------------------------- ---------------------------------------------------------------------------------------------------------------------------------------------------------------------
:::

------------------------------------------------------------------------

::: {#method-descriptions .classref-descriptions-group .section}
## Method Descriptions

:ref:\`bool\<class_bool\>\` **is_public_only**() \|const\|
:ref:\`🔗\<class_CryptoKey_method_is_public_only\>\`

Returns `true`{.docutils .literal} if this CryptoKey only has the public
part, and not the private one.

------------------------------------------------------------------------

:ref:\`Error\<enum_@GlobalScope_Error\>\` **load**(path:
:ref:\`String\<class_String\>\`, public_only:
:ref:\`bool\<class_bool\>\` = false)
:ref:\`🔗\<class_CryptoKey_method_load\>\`

Loads a key from `path`{.docutils .literal}. If `public_only`{.docutils
.literal} is `true`{.docutils .literal}, only the public key will be
loaded.

**Note:** `path`{.docutils .literal} should be a \"\*.pub\" file if
`public_only`{.docutils .literal} is `true`{.docutils .literal}, a
\"\*.key\" file otherwise.

------------------------------------------------------------------------

:ref:\`Error\<enum_@GlobalScope_Error\>\`
**load_from_string**(string_key: :ref:\`String\<class_String\>\`,
public_only: :ref:\`bool\<class_bool\>\` = false)
:ref:\`🔗\<class_CryptoKey_method_load_from_string\>\`

Loads a key from the given `string_key`{.docutils .literal}. If
`public_only`{.docutils .literal} is `true`{.docutils .literal}, only
the public key will be loaded.

------------------------------------------------------------------------

:ref:\`Error\<enum_@GlobalScope_Error\>\` **save**(path:
:ref:\`String\<class_String\>\`, public_only:
:ref:\`bool\<class_bool\>\` = false)
:ref:\`🔗\<class_CryptoKey_method_save\>\`

Saves a key to the given `path`{.docutils .literal}. If
`public_only`{.docutils .literal} is `true`{.docutils .literal}, only
the public key will be saved.

**Note:** `path`{.docutils .literal} should be a \"\*.pub\" file if
`public_only`{.docutils .literal} is `true`{.docutils .literal}, a
\"\*.key\" file otherwise.

------------------------------------------------------------------------

:ref:\`String\<class_String\>\` **save_to_string**(public_only:
:ref:\`bool\<class_bool\>\` = false)
:ref:\`🔗\<class_CryptoKey_method_save_to_string\>\`

Returns a string containing the key in PEM format. If
`public_only`{.docutils .literal} is `true`{.docutils .literal}, only
the public key will be included.
:::
:::::::
::::::::
