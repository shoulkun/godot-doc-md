::::::: document
  ------------- ------
  github_url:   hide
  ------------- ------

:::::: {#tlsoptions .section}
[]{#class-tlsoptions}

# TLSOptions

**Inherits:** :ref:\`RefCounted\<class_RefCounted\>\` **\<**
:ref:\`Object\<class_Object\>\`

TLS configuration for clients and servers.

::: {#description .classref-introduction-group .section}
## Description

TLSOptions abstracts the configuration options for the
:ref:\`StreamPeerTLS\<class_StreamPeerTLS\>\` and
:ref:\`PacketPeerDTLS\<class_PacketPeerDTLS\>\` classes.

Objects of this class cannot be instantiated directly, and one of the
static methods :ref:\`client()\<class_TLSOptions_method_client\>\`,
:ref:\`client_unsafe()\<class_TLSOptions_method_client_unsafe\>\`, or
:ref:\`server()\<class_TLSOptions_method_server\>\` should be used
instead.
:::

::: {#methods .classref-reftable-group .section}
## Methods

  --------------------------------------------------- -----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------
  :ref:\`TLSOptions\<class_TLSOptions\>\`             :ref:\`client\<class_TLSOptions_method_client\>\`(trusted_chain: :ref:\`X509Certificate\<class_X509Certificate\>\` = null, common_name_override: :ref:\`String\<class_String\>\` = \"\") \|static\|
  :ref:\`TLSOptions\<class_TLSOptions\>\`             :ref:\`client_unsafe\<class_TLSOptions_method_client_unsafe\>\`(trusted_chain: :ref:\`X509Certificate\<class_X509Certificate\>\` = null) \|static\|
  :ref:\`String\<class_String\>\`                     :ref:\`get_common_name_override\<class_TLSOptions_method_get_common_name_override\>\`() \|const\|
  :ref:\`X509Certificate\<class_X509Certificate\>\`   :ref:\`get_own_certificate\<class_TLSOptions_method_get_own_certificate\>\`() \|const\|
  :ref:\`CryptoKey\<class_CryptoKey\>\`               :ref:\`get_private_key\<class_TLSOptions_method_get_private_key\>\`() \|const\|
  :ref:\`X509Certificate\<class_X509Certificate\>\`   :ref:\`get_trusted_ca_chain\<class_TLSOptions_method_get_trusted_ca_chain\>\`() \|const\|
  :ref:\`bool\<class_bool\>\`                         :ref:\`is_server\<class_TLSOptions_method_is_server\>\`() \|const\|
  :ref:\`bool\<class_bool\>\`                         :ref:\`is_unsafe_client\<class_TLSOptions_method_is_unsafe_client\>\`() \|const\|
  :ref:\`TLSOptions\<class_TLSOptions\>\`             :ref:\`server\<class_TLSOptions_method_server\>\`(key: :ref:\`CryptoKey\<class_CryptoKey\>\`, certificate: :ref:\`X509Certificate\<class_X509Certificate\>\`) \|static\|
  --------------------------------------------------- -----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------
:::

------------------------------------------------------------------------

::: {#method-descriptions .classref-descriptions-group .section}
## Method Descriptions

:ref:\`TLSOptions\<class_TLSOptions\>\` **client**(trusted_chain:
:ref:\`X509Certificate\<class_X509Certificate\>\` = null,
common_name_override: :ref:\`String\<class_String\>\` = \"\") \|static\|
:ref:\`🔗\<class_TLSOptions_method_client\>\`

Creates a TLS client configuration which validates certificates and
their common names (fully qualified domain names).

You can specify a custom `trusted_chain`{.docutils .literal} of
certification authorities (the default CA list will be used if
`null`{.docutils .literal}), and optionally provide a
`common_name_override`{.docutils .literal} if you expect the certificate
to have a common name other than the server FQDN.

**Note:** On the Web platform, TLS verification is always enforced
against the CA list of the web browser. This is considered a security
feature.

------------------------------------------------------------------------

:ref:\`TLSOptions\<class_TLSOptions\>\` **client_unsafe**(trusted_chain:
:ref:\`X509Certificate\<class_X509Certificate\>\` = null) \|static\|
:ref:\`🔗\<class_TLSOptions_method_client_unsafe\>\`

Creates an **unsafe** TLS client configuration where certificate
validation is optional. You can optionally provide a valid
`trusted_chain`{.docutils .literal}, but the common name of the
certificates will never be checked. Using this configuration for
purposes other than testing **is not recommended**.

**Note:** On the Web platform, TLS verification is always enforced
against the CA list of the web browser. This is considered a security
feature.

------------------------------------------------------------------------

:ref:\`String\<class_String\>\` **get_common_name_override**() \|const\|
:ref:\`🔗\<class_TLSOptions_method_get_common_name_override\>\`

Returns the common name (domain name) override specified when creating
with :ref:\`client()\<class_TLSOptions_method_client\>\`.

------------------------------------------------------------------------

:ref:\`X509Certificate\<class_X509Certificate\>\`
**get_own_certificate**() \|const\|
:ref:\`🔗\<class_TLSOptions_method_get_own_certificate\>\`

Returns the :ref:\`X509Certificate\<class_X509Certificate\>\` specified
when creating with :ref:\`server()\<class_TLSOptions_method_server\>\`.

------------------------------------------------------------------------

:ref:\`CryptoKey\<class_CryptoKey\>\` **get_private_key**() \|const\|
:ref:\`🔗\<class_TLSOptions_method_get_private_key\>\`

Returns the :ref:\`CryptoKey\<class_CryptoKey\>\` specified when
creating with :ref:\`server()\<class_TLSOptions_method_server\>\`.

------------------------------------------------------------------------

:ref:\`X509Certificate\<class_X509Certificate\>\`
**get_trusted_ca_chain**() \|const\|
:ref:\`🔗\<class_TLSOptions_method_get_trusted_ca_chain\>\`

Returns the CA :ref:\`X509Certificate\<class_X509Certificate\>\` chain
specified when creating with
:ref:\`client()\<class_TLSOptions_method_client\>\` or
:ref:\`client_unsafe()\<class_TLSOptions_method_client_unsafe\>\`.

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **is_server**() \|const\|
:ref:\`🔗\<class_TLSOptions_method_is_server\>\`

Returns `true`{.docutils .literal} if created with
:ref:\`server()\<class_TLSOptions_method_server\>\`, `false`{.docutils
.literal} otherwise.

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **is_unsafe_client**() \|const\|
:ref:\`🔗\<class_TLSOptions_method_is_unsafe_client\>\`

Returns `true`{.docutils .literal} if created with
:ref:\`client_unsafe()\<class_TLSOptions_method_client_unsafe\>\`,
`false`{.docutils .literal} otherwise.

------------------------------------------------------------------------

:ref:\`TLSOptions\<class_TLSOptions\>\` **server**(key:
:ref:\`CryptoKey\<class_CryptoKey\>\`, certificate:
:ref:\`X509Certificate\<class_X509Certificate\>\`) \|static\|
:ref:\`🔗\<class_TLSOptions_method_server\>\`

Creates a TLS server configuration using the provided `key`{.docutils
.literal} and `certificate`{.docutils .literal}.

**Note:** The `certificate`{.docutils .literal} should include the full
certificate chain up to the signing CA (certificates file can be
concatenated using a general purpose text editor).
:::
::::::
:::::::
