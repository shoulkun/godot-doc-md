:::::::: document
  ------------- ------
  github_url:   hide
  ------------- ------

::::::: {#x509certificate .section}
[]{#class-x509certificate}

# X509Certificate

**Inherits:** :ref:\`Resource\<class_Resource\>\` **\<**
:ref:\`RefCounted\<class_RefCounted\>\` **\<**
:ref:\`Object\<class_Object\>\`

An X509 certificate (e.g. for TLS).

::: {#description .classref-introduction-group .section}
## Description

The X509Certificate class represents an X509 certificate. Certificates
can be loaded and saved like any other
:ref:\`Resource\<class_Resource\>\`.

They can be used as the server certificate in
:ref:\`StreamPeerTLS.accept_stream()\<class_StreamPeerTLS_method_accept_stream\>\`
(along with the proper :ref:\`CryptoKey\<class_CryptoKey\>\`), and to
specify the only certificate that should be accepted when connecting to
a TLS server via
:ref:\`StreamPeerTLS.connect_to_stream()\<class_StreamPeerTLS_method_connect_to_stream\>\`.
:::

::: {#tutorials .classref-introduction-group .section}
## Tutorials

- :doc:\`SSL certificates \<../tutorials/networking/ssl_certificates\>\`
:::

::: {#methods .classref-reftable-group .section}
## Methods

  -------------------------------------------- ---------------------------------------------------------------------------------------------------------------------
  :ref:\`Error\<enum_@GlobalScope_Error\>\`   :ref:\`load\<class_X509Certificate_method_load\>\`(path: :ref:\`String\<class_String\>\`)
  :ref:\`Error\<enum_@GlobalScope_Error\>\`   :ref:\`load_from_string\<class_X509Certificate_method_load_from_string\>\`(string: :ref:\`String\<class_String\>\`)
  :ref:\`Error\<enum_@GlobalScope_Error\>\`   :ref:\`save\<class_X509Certificate_method_save\>\`(path: :ref:\`String\<class_String\>\`)
  :ref:\`String\<class_String\>\`              :ref:\`save_to_string\<class_X509Certificate_method_save_to_string\>\`()
  -------------------------------------------- ---------------------------------------------------------------------------------------------------------------------
:::

------------------------------------------------------------------------

::: {#method-descriptions .classref-descriptions-group .section}
## Method Descriptions

:ref:\`Error\<enum_@GlobalScope_Error\>\` **load**(path:
:ref:\`String\<class_String\>\`)
:ref:\`🔗\<class_X509Certificate_method_load\>\`

Loads a certificate from `path`{.docutils .literal} (\"\*.crt\" file).

------------------------------------------------------------------------

:ref:\`Error\<enum_@GlobalScope_Error\>\` **load_from_string**(string:
:ref:\`String\<class_String\>\`)
:ref:\`🔗\<class_X509Certificate_method_load_from_string\>\`

Loads a certificate from the given `string`{.docutils .literal}.

------------------------------------------------------------------------

:ref:\`Error\<enum_@GlobalScope_Error\>\` **save**(path:
:ref:\`String\<class_String\>\`)
:ref:\`🔗\<class_X509Certificate_method_save\>\`

Saves a certificate to the given `path`{.docutils .literal} (should be a
\"\*.crt\" file).

------------------------------------------------------------------------

:ref:\`String\<class_String\>\` **save_to_string**()
:ref:\`🔗\<class_X509Certificate_method_save_to_string\>\`

Returns a string representation of the certificate, or an empty string
if the certificate is invalid.
:::
:::::::
::::::::
