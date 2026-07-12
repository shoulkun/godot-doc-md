:::::::::::: document
  ------------- ------
  github_url:   hide
  ------------- ------

::::::::::: {#httprequest .section}
[]{#class-httprequest}

# HTTPRequest

**Inherits:** :ref:\`Node\<class_Node\>\` **\<**
:ref:\`Object\<class_Object\>\`

A node with the ability to send HTTP(S) requests.

::: {#description .classref-introduction-group .section}
## Description

A node with the ability to send HTTP requests. Uses
:ref:\`HTTPClient\<class_HTTPClient\>\` internally.

Can be used to make HTTP requests, i.e. download or upload files or web
content via HTTP.

**Warning:** See the notes and warnings on
:ref:\`HTTPClient\<class_HTTPClient\>\` for limitations, especially
regarding TLS security.

**Note:** When exporting to Android, make sure to enable the
`INTERNET`{.docutils .literal} permission in the Android export preset
before exporting the project or using one-click deploy. Otherwise,
network communication of any kind will be blocked by Android.

**Example:** Contact a REST API and print one of its returned fields:

**Example:** Load an image using **HTTPRequest** and display it:

**Note:** **HTTPRequest** nodes will automatically handle decompression
of response bodies. An [`Accept-Encoding`{.docutils .literal}](.pre)
header will be automatically added to each of your requests, unless one
is already specified. Any response with a [`Content-Encoding:`{.docutils
.literal}](.pre)` gzip`{.docutils .literal} header will automatically be
decompressed and delivered to you as uncompressed bytes.
:::

::: {#tutorials .classref-introduction-group .section}
## Tutorials

- :doc:\`Making HTTP requests
  \<../tutorials/networking/http_request_class\>\`
- :doc:\`TLS certificates \<../tutorials/networking/ssl_certificates\>\`
:::

::: {#properties .classref-reftable-group .section}
## Properties

  --------------------------------- -------------------------------------------------------------------------------- ----------------------------------
  :ref:\`bool\<class_bool\>\`       :ref:\`accept_gzip\<class_HTTPRequest_property_accept_gzip\>\`                   `true`{.docutils .literal}
  :ref:\`int\<class_int\>\`         :ref:\`body_size_limit\<class_HTTPRequest_property_body_size_limit\>\`           [`-1`{.docutils .literal}](.pre)
  :ref:\`int\<class_int\>\`         :ref:\`download_chunk_size\<class_HTTPRequest_property_download_chunk_size\>\`   `65536`{.docutils .literal}
  :ref:\`String\<class_String\>\`   :ref:\`download_file\<class_HTTPRequest_property_download_file\>\`               `""`{.docutils .literal}
  :ref:\`int\<class_int\>\`         :ref:\`max_redirects\<class_HTTPRequest_property_max_redirects\>\`               `8`{.docutils .literal}
  :ref:\`float\<class_float\>\`     :ref:\`timeout\<class_HTTPRequest_property_timeout\>\`                           `0.0`{.docutils .literal}
  :ref:\`bool\<class_bool\>\`       :ref:\`use_threads\<class_HTTPRequest_property_use_threads\>\`                   `false`{.docutils .literal}
  --------------------------------- -------------------------------------------------------------------------------- ----------------------------------
:::

::: {#methods .classref-reftable-group .section}
## Methods

  -------------------------------------------- -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------
  \|void\|                                     :ref:\`cancel_request\<class_HTTPRequest_method_cancel_request\>\`()
  :ref:\`int\<class_int\>\`                    :ref:\`get_body_size\<class_HTTPRequest_method_get_body_size\>\`() \|const\|
  :ref:\`int\<class_int\>\`                    :ref:\`get_downloaded_bytes\<class_HTTPRequest_method_get_downloaded_bytes\>\`() \|const\|
  :ref:\`Status\<enum_HTTPClient_Status\>\`    :ref:\`get_http_client_status\<class_HTTPRequest_method_get_http_client_status\>\`() \|const\|
  :ref:\`Error\<enum_@GlobalScope_Error\>\`   :ref:\`request\<class_HTTPRequest_method_request\>\`(url: :ref:\`String\<class_String\>\`, custom_headers: :ref:\`PackedStringArray\<class_PackedStringArray\>\` = PackedStringArray(), method: :ref:\`Method\<enum_HTTPClient_Method\>\` = 0, request_data: :ref:\`String\<class_String\>\` = \"\")
  :ref:\`Error\<enum_@GlobalScope_Error\>\`   :ref:\`request_raw\<class_HTTPRequest_method_request_raw\>\`(url: :ref:\`String\<class_String\>\`, custom_headers: :ref:\`PackedStringArray\<class_PackedStringArray\>\` = PackedStringArray(), method: :ref:\`Method\<enum_HTTPClient_Method\>\` = 0, request_data_raw: :ref:\`PackedByteArray\<class_PackedByteArray\>\` = PackedByteArray())
  \|void\|                                     :ref:\`set_http_proxy\<class_HTTPRequest_method_set_http_proxy\>\`(host: :ref:\`String\<class_String\>\`, port: :ref:\`int\<class_int\>\`)
  \|void\|                                     :ref:\`set_https_proxy\<class_HTTPRequest_method_set_https_proxy\>\`(host: :ref:\`String\<class_String\>\`, port: :ref:\`int\<class_int\>\`)
  \|void\|                                     :ref:\`set_tls_options\<class_HTTPRequest_method_set_tls_options\>\`(client_options: :ref:\`TLSOptions\<class_TLSOptions\>\`)
  -------------------------------------------- -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------
:::

------------------------------------------------------------------------

::: {#signals .classref-descriptions-group .section}
## Signals

**request_completed**(result: :ref:\`int\<class_int\>\`, response_code:
:ref:\`int\<class_int\>\`, headers:
:ref:\`PackedStringArray\<class_PackedStringArray\>\`, body:
:ref:\`PackedByteArray\<class_PackedByteArray\>\`)
:ref:\`🔗\<class_HTTPRequest_signal_request_completed\>\`

Emitted when a request is completed.
:::

------------------------------------------------------------------------

::: {#enumerations .classref-descriptions-group .section}
## Enumerations

enum **Result**: :ref:\`🔗\<enum_HTTPRequest_Result\>\`

:ref:\`Result\<enum_HTTPRequest_Result\>\` **RESULT_SUCCESS** =
`0`{.docutils .literal}

Request successful.

:ref:\`Result\<enum_HTTPRequest_Result\>\`
**RESULT_CHUNKED_BODY_SIZE_MISMATCH** = `1`{.docutils .literal}

Request failed due to a mismatch between the expected and actual chunked
body size during transfer. Possible causes include network errors,
server misconfiguration, or issues with chunked encoding.

:ref:\`Result\<enum_HTTPRequest_Result\>\` **RESULT_CANT_CONNECT** =
`2`{.docutils .literal}

Request failed while connecting.

:ref:\`Result\<enum_HTTPRequest_Result\>\` **RESULT_CANT_RESOLVE** =
`3`{.docutils .literal}

Request failed while resolving.

:ref:\`Result\<enum_HTTPRequest_Result\>\` **RESULT_CONNECTION_ERROR** =
`4`{.docutils .literal}

Request failed due to connection (read/write) error.

:ref:\`Result\<enum_HTTPRequest_Result\>\`
**RESULT_TLS_HANDSHAKE_ERROR** = `5`{.docutils .literal}

Request failed on TLS handshake.

:ref:\`Result\<enum_HTTPRequest_Result\>\` **RESULT_NO_RESPONSE** =
`6`{.docutils .literal}

Request does not have a response (yet).

:ref:\`Result\<enum_HTTPRequest_Result\>\`
**RESULT_BODY_SIZE_LIMIT_EXCEEDED** = `7`{.docutils .literal}

Request exceeded its maximum size limit, see
:ref:\`body_size_limit\<class_HTTPRequest_property_body_size_limit\>\`.

:ref:\`Result\<enum_HTTPRequest_Result\>\`
**RESULT_BODY_DECOMPRESS_FAILED** = `8`{.docutils .literal}

Request failed due to an error while decompressing the response body.
Possible causes include unsupported or incorrect compression format,
corrupted data, or incomplete transfer.

:ref:\`Result\<enum_HTTPRequest_Result\>\` **RESULT_REQUEST_FAILED** =
`9`{.docutils .literal}

Request failed (currently unused).

:ref:\`Result\<enum_HTTPRequest_Result\>\`
**RESULT_DOWNLOAD_FILE_CANT_OPEN** = `10`{.docutils .literal}

HTTPRequest couldn\'t open the download file.

:ref:\`Result\<enum_HTTPRequest_Result\>\`
**RESULT_DOWNLOAD_FILE_WRITE_ERROR** = `11`{.docutils .literal}

HTTPRequest couldn\'t write to the download file.

:ref:\`Result\<enum_HTTPRequest_Result\>\`
**RESULT_REDIRECT_LIMIT_REACHED** = `12`{.docutils .literal}

Request reached its maximum redirect limit, see
:ref:\`max_redirects\<class_HTTPRequest_property_max_redirects\>\`.

:ref:\`Result\<enum_HTTPRequest_Result\>\` **RESULT_TIMEOUT** =
`13`{.docutils .literal}

Request failed due to a timeout. If you expect requests to take a long
time, try increasing the value of
:ref:\`timeout\<class_HTTPRequest_property_timeout\>\` or setting it to
`0.0`{.docutils .literal} to remove the timeout completely.
:::

------------------------------------------------------------------------

::: {#property-descriptions .classref-descriptions-group .section}
## Property Descriptions

:ref:\`bool\<class_bool\>\` **accept_gzip** = `true`{.docutils .literal}
:ref:\`🔗\<class_HTTPRequest_property_accept_gzip\>\`

- \|void\| **set_accept_gzip**(value: :ref:\`bool\<class_bool\>\`)
- :ref:\`bool\<class_bool\>\` **is_accepting_gzip**()

If `true`{.docutils .literal}, this header will be added to each
request: [`Accept-Encoding:`{.docutils
.literal}](.pre)` gzip, deflate`{.docutils .literal} telling servers
that it\'s okay to compress response bodies.

Any Response body declaring a [`Content-Encoding`{.docutils
.literal}](.pre) of either `gzip`{.docutils .literal} or
`deflate`{.docutils .literal} will then be automatically decompressed,
and the uncompressed bytes will be delivered via
:ref:\`request_completed\<class_HTTPRequest_signal_request_completed\>\`.

If the user has specified their own [`Accept-Encoding`{.docutils
.literal}](.pre) header, then no header will be added regardless of
:ref:\`accept_gzip\<class_HTTPRequest_property_accept_gzip\>\`.

If `false`{.docutils .literal} no header will be added, and no
decompression will be performed on response bodies. The raw bytes of the
response body will be returned via
:ref:\`request_completed\<class_HTTPRequest_signal_request_completed\>\`.

------------------------------------------------------------------------

:ref:\`int\<class_int\>\` **body_size_limit** = [`-1`{.docutils
.literal}](.pre)
:ref:\`🔗\<class_HTTPRequest_property_body_size_limit\>\`

- \|void\| **set_body_size_limit**(value: :ref:\`int\<class_int\>\`)
- :ref:\`int\<class_int\>\` **get_body_size_limit**()

Maximum allowed size for response bodies. If the response body is
compressed, this will be used as the maximum allowed size for the
decompressed body.

------------------------------------------------------------------------

:ref:\`int\<class_int\>\` **download_chunk_size** = `65536`{.docutils
.literal} :ref:\`🔗\<class_HTTPRequest_property_download_chunk_size\>\`

- \|void\| **set_download_chunk_size**(value: :ref:\`int\<class_int\>\`)
- :ref:\`int\<class_int\>\` **get_download_chunk_size**()

The size of the buffer used and maximum bytes to read per iteration. See
:ref:\`HTTPClient.read_chunk_size\<class_HTTPClient_property_read_chunk_size\>\`.

Set this to a lower value (e.g. 4096 for 4 KiB) when downloading small
files to decrease memory usage at the cost of download speeds.

------------------------------------------------------------------------

:ref:\`String\<class_String\>\` **download_file** = `""`{.docutils
.literal} :ref:\`🔗\<class_HTTPRequest_property_download_file\>\`

- \|void\| **set_download_file**(value: :ref:\`String\<class_String\>\`)
- :ref:\`String\<class_String\>\` **get_download_file**()

The file to download into. Will output any received file into it.

------------------------------------------------------------------------

:ref:\`int\<class_int\>\` **max_redirects** = `8`{.docutils .literal}
:ref:\`🔗\<class_HTTPRequest_property_max_redirects\>\`

- \|void\| **set_max_redirects**(value: :ref:\`int\<class_int\>\`)
- :ref:\`int\<class_int\>\` **get_max_redirects**()

Maximum number of allowed redirects.

------------------------------------------------------------------------

:ref:\`float\<class_float\>\` **timeout** = `0.0`{.docutils .literal}
:ref:\`🔗\<class_HTTPRequest_property_timeout\>\`

- \|void\| **set_timeout**(value: :ref:\`float\<class_float\>\`)
- :ref:\`float\<class_float\>\` **get_timeout**()

The duration to wait before a request times out, in seconds (independent
of :ref:\`Engine.time_scale\<class_Engine_property_time_scale\>\`). If
:ref:\`timeout\<class_HTTPRequest_property_timeout\>\` is set to
`0.0`{.docutils .literal}, the request will never time out.

For simple requests, such as communication with a REST API, it is
recommended to set
:ref:\`timeout\<class_HTTPRequest_property_timeout\>\` to a value
suitable for the server response time (commonly between `1.0`{.docutils
.literal} and `10.0`{.docutils .literal}). This will help prevent
unwanted timeouts caused by variation in response times while still
allowing the application to detect when a request has timed out. For
larger requests such as file downloads, it is recommended to set
:ref:\`timeout\<class_HTTPRequest_property_timeout\>\` to
`0.0`{.docutils .literal}, disabling the timeout functionality. This
will help prevent large transfers from failing due to exceeding the
timeout value.

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **use_threads** = `false`{.docutils
.literal} :ref:\`🔗\<class_HTTPRequest_property_use_threads\>\`

- \|void\| **set_use_threads**(value: :ref:\`bool\<class_bool\>\`)
- :ref:\`bool\<class_bool\>\` **is_using_threads**()

If `true`{.docutils .literal}, multithreading is used to improve
performance.
:::

------------------------------------------------------------------------

::: {#method-descriptions .classref-descriptions-group .section}
## Method Descriptions

\|void\| **cancel_request**()
:ref:\`🔗\<class_HTTPRequest_method_cancel_request\>\`

Cancels the current request.

------------------------------------------------------------------------

:ref:\`int\<class_int\>\` **get_body_size**() \|const\|
:ref:\`🔗\<class_HTTPRequest_method_get_body_size\>\`

Returns the response body length.

**Note:** Some Web servers may not send a body length. In this case, the
value returned will be [`-1`{.docutils .literal}](.pre). If using
chunked transfer encoding, the body length will also be [`-1`{.docutils
.literal}](.pre).

------------------------------------------------------------------------

:ref:\`int\<class_int\>\` **get_downloaded_bytes**() \|const\|
:ref:\`🔗\<class_HTTPRequest_method_get_downloaded_bytes\>\`

Returns the number of bytes this HTTPRequest downloaded.

------------------------------------------------------------------------

:ref:\`Status\<enum_HTTPClient_Status\>\` **get_http_client_status**()
\|const\| :ref:\`🔗\<class_HTTPRequest_method_get_http_client_status\>\`

Returns the current status of the underlying
:ref:\`HTTPClient\<class_HTTPClient\>\`.

------------------------------------------------------------------------

:ref:\`Error\<enum_@GlobalScope_Error\>\` **request**(url:
:ref:\`String\<class_String\>\`, custom_headers:
:ref:\`PackedStringArray\<class_PackedStringArray\>\` =
PackedStringArray(), method: :ref:\`Method\<enum_HTTPClient_Method\>\` =
0, request_data: :ref:\`String\<class_String\>\` = \"\")
:ref:\`🔗\<class_HTTPRequest_method_request\>\`

Creates request on the underlying
:ref:\`HTTPClient\<class_HTTPClient\>\`. If there is no configuration
errors, it tries to connect using
:ref:\`HTTPClient.connect_to_host()\<class_HTTPClient_method_connect_to_host\>\`
and passes parameters onto
:ref:\`HTTPClient.request()\<class_HTTPClient_method_request\>\`.

Returns :ref:\`@GlobalScope.OK\<class_@GlobalScope_constant_OK\>\` if
request is successfully created. (Does not imply that the server has
responded),
:ref:\`@GlobalScope.ERR_UNCONFIGURED\<class_@GlobalScope_constant_ERR_UNCONFIGURED\>\`
if not in the tree,
:ref:\`@GlobalScope.ERR_BUSY\<class_@GlobalScope_constant_ERR_BUSY\>\`
if still processing previous request,
:ref:\`@GlobalScope.ERR_INVALID_PARAMETER\<class_@GlobalScope_constant_ERR_INVALID_PARAMETER\>\`
if given string is not a valid URL format, or
:ref:\`@GlobalScope.ERR_CANT_CONNECT\<class_@GlobalScope_constant_ERR_CANT_CONNECT\>\`
if not using thread and the :ref:\`HTTPClient\<class_HTTPClient\>\`
cannot connect to host.

**Note:** When `method`{.docutils .literal} is
:ref:\`HTTPClient.METHOD_GET\<class_HTTPClient_constant_METHOD_GET\>\`,
the payload sent via `request_data`{.docutils .literal} might be ignored
by the server or even cause the server to reject the request (check [RFC
7231 section
4.3.1](https://datatracker.ietf.org/doc/html/rfc7231#section-4.3.1){.reference
.external} for more details). As a workaround, you can send data as a
query string in the URL (see
:ref:\`String.uri_encode()\<class_String_method_uri_encode\>\` for an
example).

**Note:** It\'s recommended to use transport encryption (TLS) and to
avoid sending sensitive information (such as login credentials) in HTTP
GET URL parameters. Consider using HTTP POST requests or HTTP headers
for such information instead.

------------------------------------------------------------------------

:ref:\`Error\<enum_@GlobalScope_Error\>\` **request_raw**(url:
:ref:\`String\<class_String\>\`, custom_headers:
:ref:\`PackedStringArray\<class_PackedStringArray\>\` =
PackedStringArray(), method: :ref:\`Method\<enum_HTTPClient_Method\>\` =
0, request_data_raw: :ref:\`PackedByteArray\<class_PackedByteArray\>\` =
PackedByteArray()) :ref:\`🔗\<class_HTTPRequest_method_request_raw\>\`

Creates request on the underlying
:ref:\`HTTPClient\<class_HTTPClient\>\` using a raw array of bytes for
the request body. If there is no configuration errors, it tries to
connect using
:ref:\`HTTPClient.connect_to_host()\<class_HTTPClient_method_connect_to_host\>\`
and passes parameters onto
:ref:\`HTTPClient.request()\<class_HTTPClient_method_request\>\`.

Returns :ref:\`@GlobalScope.OK\<class_@GlobalScope_constant_OK\>\` if
request is successfully created. (Does not imply that the server has
responded),
:ref:\`@GlobalScope.ERR_UNCONFIGURED\<class_@GlobalScope_constant_ERR_UNCONFIGURED\>\`
if not in the tree,
:ref:\`@GlobalScope.ERR_BUSY\<class_@GlobalScope_constant_ERR_BUSY\>\`
if still processing previous request,
:ref:\`@GlobalScope.ERR_INVALID_PARAMETER\<class_@GlobalScope_constant_ERR_INVALID_PARAMETER\>\`
if given string is not a valid URL format, or
:ref:\`@GlobalScope.ERR_CANT_CONNECT\<class_@GlobalScope_constant_ERR_CANT_CONNECT\>\`
if not using thread and the :ref:\`HTTPClient\<class_HTTPClient\>\`
cannot connect to host.

------------------------------------------------------------------------

\|void\| **set_http_proxy**(host: :ref:\`String\<class_String\>\`, port:
:ref:\`int\<class_int\>\`)
:ref:\`🔗\<class_HTTPRequest_method_set_http_proxy\>\`

Sets the proxy server for HTTP requests.

The proxy server is unset if `host`{.docutils .literal} is empty or
`port`{.docutils .literal} is -1.

------------------------------------------------------------------------

\|void\| **set_https_proxy**(host: :ref:\`String\<class_String\>\`,
port: :ref:\`int\<class_int\>\`)
:ref:\`🔗\<class_HTTPRequest_method_set_https_proxy\>\`

Sets the proxy server for HTTPS requests.

The proxy server is unset if `host`{.docutils .literal} is empty or
`port`{.docutils .literal} is -1.

------------------------------------------------------------------------

\|void\| **set_tls_options**(client_options:
:ref:\`TLSOptions\<class_TLSOptions\>\`)
:ref:\`🔗\<class_HTTPRequest_method_set_tls_options\>\`

Sets the :ref:\`TLSOptions\<class_TLSOptions\>\` to be used when
connecting to an HTTPS server. See
:ref:\`TLSOptions.client()\<class_TLSOptions_method_client\>\`.
:::
:::::::::::
::::::::::::
