::::::: document
  ------------- ------
  github_url:   hide
  ------------- ------

:::::: {#crypto .section}
[]{#class-crypto}

# Crypto

**Inherits:** :ref:\`RefCounted\<class_RefCounted\>\` **\<**
:ref:\`Object\<class_Object\>\`

Provides access to advanced cryptographic functionalities.

::: {#description .classref-introduction-group .section}
## Description

The Crypto class provides access to advanced cryptographic
functionalities.

Currently, this includes asymmetric key encryption/decryption,
signing/verification, and generating cryptographically secure random
bytes, RSA keys, HMAC digests, and self-signed
:ref:\`X509Certificate\<class_X509Certificate\>\`s.
:::

::: {#methods .classref-reftable-group .section}
## Methods

  --------------------------------------------------- ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------
  :ref:\`bool\<class_bool\>\`                         :ref:\`constant_time_compare\<class_Crypto_method_constant_time_compare\>\`(trusted: :ref:\`PackedByteArray\<class_PackedByteArray\>\`, received: :ref:\`PackedByteArray\<class_PackedByteArray\>\`)
  :ref:\`PackedByteArray\<class_PackedByteArray\>\`   :ref:\`decrypt\<class_Crypto_method_decrypt\>\`(key: :ref:\`CryptoKey\<class_CryptoKey\>\`, ciphertext: :ref:\`PackedByteArray\<class_PackedByteArray\>\`)
  :ref:\`PackedByteArray\<class_PackedByteArray\>\`   :ref:\`encrypt\<class_Crypto_method_encrypt\>\`(key: :ref:\`CryptoKey\<class_CryptoKey\>\`, plaintext: :ref:\`PackedByteArray\<class_PackedByteArray\>\`)
  :ref:\`PackedByteArray\<class_PackedByteArray\>\`   :ref:\`generate_random_bytes\<class_Crypto_method_generate_random_bytes\>\`(size: :ref:\`int\<class_int\>\`)
  :ref:\`CryptoKey\<class_CryptoKey\>\`               :ref:\`generate_rsa\<class_Crypto_method_generate_rsa\>\`(size: :ref:\`int\<class_int\>\`)
  :ref:\`X509Certificate\<class_X509Certificate\>\`   :ref:\`generate_self_signed_certificate\<class_Crypto_method_generate_self_signed_certificate\>\`(key: :ref:\`CryptoKey\<class_CryptoKey\>\`, issuer_name: :ref:\`String\<class_String\>\` = \"CN=myserver,O=myorganisation,C=IT\", not_before: :ref:\`String\<class_String\>\` = \"20140101000000\", not_after: :ref:\`String\<class_String\>\` = \"20340101000000\")
  :ref:\`PackedByteArray\<class_PackedByteArray\>\`   :ref:\`hmac_digest\<class_Crypto_method_hmac_digest\>\`(hash_type: :ref:\`HashType\<enum_HashingContext_HashType\>\`, key: :ref:\`PackedByteArray\<class_PackedByteArray\>\`, msg: :ref:\`PackedByteArray\<class_PackedByteArray\>\`)
  :ref:\`PackedByteArray\<class_PackedByteArray\>\`   :ref:\`sign\<class_Crypto_method_sign\>\`(hash_type: :ref:\`HashType\<enum_HashingContext_HashType\>\`, hash: :ref:\`PackedByteArray\<class_PackedByteArray\>\`, key: :ref:\`CryptoKey\<class_CryptoKey\>\`)
  :ref:\`bool\<class_bool\>\`                         :ref:\`verify\<class_Crypto_method_verify\>\`(hash_type: :ref:\`HashType\<enum_HashingContext_HashType\>\`, hash: :ref:\`PackedByteArray\<class_PackedByteArray\>\`, signature: :ref:\`PackedByteArray\<class_PackedByteArray\>\`, key: :ref:\`CryptoKey\<class_CryptoKey\>\`)
  --------------------------------------------------- ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------
:::

------------------------------------------------------------------------

::: {#method-descriptions .classref-descriptions-group .section}
## Method Descriptions

:ref:\`bool\<class_bool\>\` **constant_time_compare**(trusted:
:ref:\`PackedByteArray\<class_PackedByteArray\>\`, received:
:ref:\`PackedByteArray\<class_PackedByteArray\>\`)
:ref:\`🔗\<class_Crypto_method_constant_time_compare\>\`

Compares two :ref:\`PackedByteArray\<class_PackedByteArray\>\`s for
equality without leaking timing information in order to prevent timing
attacks.

See [this blog
post](https://paragonie.com/blog/2015/11/preventing-timing-attacks-on-string-comparison-with-double-hmac-strategy){.reference
.external} for more information.

------------------------------------------------------------------------

:ref:\`PackedByteArray\<class_PackedByteArray\>\` **decrypt**(key:
:ref:\`CryptoKey\<class_CryptoKey\>\`, ciphertext:
:ref:\`PackedByteArray\<class_PackedByteArray\>\`)
:ref:\`🔗\<class_Crypto_method_decrypt\>\`

Decrypt the given `ciphertext`{.docutils .literal} with the provided
private `key`{.docutils .literal}.

**Note:** The maximum size of accepted ciphertext is limited by the key
size.

------------------------------------------------------------------------

:ref:\`PackedByteArray\<class_PackedByteArray\>\` **encrypt**(key:
:ref:\`CryptoKey\<class_CryptoKey\>\`, plaintext:
:ref:\`PackedByteArray\<class_PackedByteArray\>\`)
:ref:\`🔗\<class_Crypto_method_encrypt\>\`

Encrypt the given `plaintext`{.docutils .literal} with the provided
public `key`{.docutils .literal}.

**Note:** The maximum size of accepted plaintext is limited by the key
size.

------------------------------------------------------------------------

:ref:\`PackedByteArray\<class_PackedByteArray\>\`
**generate_random_bytes**(size: :ref:\`int\<class_int\>\`)
:ref:\`🔗\<class_Crypto_method_generate_random_bytes\>\`

Generates a :ref:\`PackedByteArray\<class_PackedByteArray\>\` of
cryptographically secure random bytes with given `size`{.docutils
.literal}.

------------------------------------------------------------------------

:ref:\`CryptoKey\<class_CryptoKey\>\` **generate_rsa**(size:
:ref:\`int\<class_int\>\`)
:ref:\`🔗\<class_Crypto_method_generate_rsa\>\`

Generates an RSA :ref:\`CryptoKey\<class_CryptoKey\>\` that can be used
for creating self-signed certificates and passed to
:ref:\`StreamPeerTLS.accept_stream()\<class_StreamPeerTLS_method_accept_stream\>\`.

------------------------------------------------------------------------

:ref:\`X509Certificate\<class_X509Certificate\>\`
**generate_self_signed_certificate**(key:
:ref:\`CryptoKey\<class_CryptoKey\>\`, issuer_name:
:ref:\`String\<class_String\>\` = \"CN=myserver,O=myorganisation,C=IT\",
not_before: :ref:\`String\<class_String\>\` = \"20140101000000\",
not_after: :ref:\`String\<class_String\>\` = \"20340101000000\")
:ref:\`🔗\<class_Crypto_method_generate_self_signed_certificate\>\`

Generates a self-signed
:ref:\`X509Certificate\<class_X509Certificate\>\` from the given
:ref:\`CryptoKey\<class_CryptoKey\>\` and `issuer_name`{.docutils
.literal}. The certificate validity will be defined by
`not_before`{.docutils .literal} and `not_after`{.docutils .literal}
(first valid date and last valid date). The `issuer_name`{.docutils
.literal} must contain at least \"CN=\" (common name, i.e. the domain
name), \"O=\" (organization, i.e. your company name), \"C=\" (country,
i.e. 2 lettered ISO-3166 code of the country the organization is based
in).

A small example to generate an RSA key and an X509 self-signed
certificate.

------------------------------------------------------------------------

:ref:\`PackedByteArray\<class_PackedByteArray\>\`
**hmac_digest**(hash_type:
:ref:\`HashType\<enum_HashingContext_HashType\>\`, key:
:ref:\`PackedByteArray\<class_PackedByteArray\>\`, msg:
:ref:\`PackedByteArray\<class_PackedByteArray\>\`)
:ref:\`🔗\<class_Crypto_method_hmac_digest\>\`

Generates an [HMAC](https://en.wikipedia.org/wiki/HMAC){.reference
.external} digest of `msg`{.docutils .literal} using `key`{.docutils
.literal}. The `hash_type`{.docutils .literal} parameter is the hashing
algorithm that is used for the inner and outer hashes.

Currently, only
:ref:\`HashingContext.HASH_SHA256\<class_HashingContext_constant_HASH_SHA256\>\`
and
:ref:\`HashingContext.HASH_SHA1\<class_HashingContext_constant_HASH_SHA1\>\`
are supported.

------------------------------------------------------------------------

:ref:\`PackedByteArray\<class_PackedByteArray\>\` **sign**(hash_type:
:ref:\`HashType\<enum_HashingContext_HashType\>\`, hash:
:ref:\`PackedByteArray\<class_PackedByteArray\>\`, key:
:ref:\`CryptoKey\<class_CryptoKey\>\`)
:ref:\`🔗\<class_Crypto_method_sign\>\`

Sign a given `hash`{.docutils .literal} of type `hash_type`{.docutils
.literal} with the provided private `key`{.docutils .literal}.

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **verify**(hash_type:
:ref:\`HashType\<enum_HashingContext_HashType\>\`, hash:
:ref:\`PackedByteArray\<class_PackedByteArray\>\`, signature:
:ref:\`PackedByteArray\<class_PackedByteArray\>\`, key:
:ref:\`CryptoKey\<class_CryptoKey\>\`)
:ref:\`🔗\<class_Crypto_method_verify\>\`

Verify that a given `signature`{.docutils .literal} for `hash`{.docutils
.literal} of type `hash_type`{.docutils .literal} against the provided
public `key`{.docutils .literal}.
:::
::::::
:::::::
