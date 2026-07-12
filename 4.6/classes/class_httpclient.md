::::::::::: document
  ------------- ------
  github_url:   hide
  ------------- ------

:::::::::: {#httpclient .section}
[]{#class-httpclient}

# HTTPClient

**Inherits:** :ref:\`RefCounted\<class_RefCounted\>\` **\<**
:ref:\`Object\<class_Object\>\`

Low-level hyper-text transfer protocol client.

::: {#description .classref-introduction-group .section}
## Description

Hyper-text transfer protocol client (sometimes called \"User Agent\").
Used to make HTTP requests to download web content, upload files and
other data or to communicate with various services, among other use
cases.

See the :ref:\`HTTPRequest\<class_HTTPRequest\>\` node for a
higher-level alternative.

**Note:** This client only needs to connect to a host once (see
:ref:\`connect_to_host()\<class_HTTPClient_method_connect_to_host\>\`)
to send multiple requests. Because of this, methods that take URLs
usually take just the part after the host instead of the full URL, as
the client is already connected to a host. See
:ref:\`request()\<class_HTTPClient_method_request\>\` for a full example
and to get started.

An **HTTPClient** should be reused between multiple requests or to
connect to different hosts instead of creating one client per request.
Supports Transport Layer Security (TLS), including server certificate
verification. HTTP status codes in the 2xx range indicate success, 3xx
redirection (i.e. \"try again, but over here\"), 4xx something was wrong
with the request, and 5xx something went wrong on the server\'s side.

For more information on HTTP, see [MDN\'s documentation on
HTTP](https://developer.mozilla.org/en-US/docs/Web/HTTP){.reference
.external} (or read [RFC
2616](https://tools.ietf.org/html/rfc2616){.reference .external} to get
it straight from the source).

**Note:** When exporting to Android, make sure to enable the
`INTERNET`{.docutils .literal} permission in the Android export preset
before exporting the project or using one-click deploy. Otherwise,
network communication of any kind will be blocked by Android.

**Note:** It\'s recommended to use transport encryption (TLS) and to
avoid sending sensitive information (such as login credentials) in HTTP
GET URL parameters. Consider using HTTP POST requests or HTTP headers
for such information instead.

**Note:** When performing HTTP requests from a project exported to Web,
keep in mind the remote server may not allow requests from foreign
origins due to
[CORS](https://developer.mozilla.org/en-US/docs/Web/HTTP/CORS){.reference
.external}. If you host the server in question, you should modify its
backend to allow requests from foreign origins by adding the
[`Access-Control-Allow-Origin:`{.docutils .literal}](.pre)` *`{.docutils
.literal} HTTP header.

**Note:** TLS support is currently limited to TLSv1.2 and TLSv1.3.
Attempting to connect to a server that only supports older (insecure)
TLS versions will return an error.

**Warning:** TLS certificate revocation and certificate pinning are
currently not supported. Revoked certificates are accepted as long as
they are otherwise valid. If this is a concern, you may want to use
automatically managed certificates with a short validity period.
:::

::: {#tutorials .classref-introduction-group .section}
## Tutorials

- :doc:\`HTTP client class
  \<../tutorials/networking/http_client_class\>\`
- :doc:\`TLS certificates \<../tutorials/networking/ssl_certificates\>\`
:::

::: {#properties .classref-reftable-group .section}
## Properties

  ----------------------------------------- ----------------------------------------------------------------------------------- -----------------------------
  :ref:\`bool\<class_bool\>\`               :ref:\`blocking_mode_enabled\<class_HTTPClient_property_blocking_mode_enabled\>\`   `false`{.docutils .literal}
  :ref:\`StreamPeer\<class_StreamPeer\>\`   :ref:\`connection\<class_HTTPClient_property_connection\>\`                          
  :ref:\`int\<class_int\>\`                 :ref:\`read_chunk_size\<class_HTTPClient_property_read_chunk_size\>\`               `65536`{.docutils .literal}
  ----------------------------------------- ----------------------------------------------------------------------------------- -----------------------------
:::

::: {#methods .classref-reftable-group .section}
## Methods

  ------------------------------------------------------- -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------
  \|void\|                                                :ref:\`close\<class_HTTPClient_method_close\>\`()
  :ref:\`Error\<enum_@GlobalScope_Error\>\`              :ref:\`connect_to_host\<class_HTTPClient_method_connect_to_host\>\`(host: :ref:\`String\<class_String\>\`, port: :ref:\`int\<class_int\>\` = -1, tls_options: :ref:\`TLSOptions\<class_TLSOptions\>\` = null)
  :ref:\`int\<class_int\>\`                               :ref:\`get_response_body_length\<class_HTTPClient_method_get_response_body_length\>\`() \|const\|
  :ref:\`int\<class_int\>\`                               :ref:\`get_response_code\<class_HTTPClient_method_get_response_code\>\`() \|const\|
  :ref:\`PackedStringArray\<class_PackedStringArray\>\`   :ref:\`get_response_headers\<class_HTTPClient_method_get_response_headers\>\`()
  :ref:\`Dictionary\<class_Dictionary\>\`                 :ref:\`get_response_headers_as_dictionary\<class_HTTPClient_method_get_response_headers_as_dictionary\>\`()
  :ref:\`Status\<enum_HTTPClient_Status\>\`               :ref:\`get_status\<class_HTTPClient_method_get_status\>\`() \|const\|
  :ref:\`bool\<class_bool\>\`                             :ref:\`has_response\<class_HTTPClient_method_has_response\>\`() \|const\|
  :ref:\`bool\<class_bool\>\`                             :ref:\`is_response_chunked\<class_HTTPClient_method_is_response_chunked\>\`() \|const\|
  :ref:\`Error\<enum_@GlobalScope_Error\>\`              :ref:\`poll\<class_HTTPClient_method_poll\>\`()
  :ref:\`String\<class_String\>\`                         :ref:\`query_string_from_dict\<class_HTTPClient_method_query_string_from_dict\>\`(fields: :ref:\`Dictionary\<class_Dictionary\>\`)
  :ref:\`PackedByteArray\<class_PackedByteArray\>\`       :ref:\`read_response_body_chunk\<class_HTTPClient_method_read_response_body_chunk\>\`()
  :ref:\`Error\<enum_@GlobalScope_Error\>\`              :ref:\`request\<class_HTTPClient_method_request\>\`(method: :ref:\`Method\<enum_HTTPClient_Method\>\`, url: :ref:\`String\<class_String\>\`, headers: :ref:\`PackedStringArray\<class_PackedStringArray\>\`, body: :ref:\`String\<class_String\>\` = \"\")
  :ref:\`Error\<enum_@GlobalScope_Error\>\`              :ref:\`request_raw\<class_HTTPClient_method_request_raw\>\`(method: :ref:\`Method\<enum_HTTPClient_Method\>\`, url: :ref:\`String\<class_String\>\`, headers: :ref:\`PackedStringArray\<class_PackedStringArray\>\`, body: :ref:\`PackedByteArray\<class_PackedByteArray\>\`)
  \|void\|                                                :ref:\`set_http_proxy\<class_HTTPClient_method_set_http_proxy\>\`(host: :ref:\`String\<class_String\>\`, port: :ref:\`int\<class_int\>\`)
  \|void\|                                                :ref:\`set_https_proxy\<class_HTTPClient_method_set_https_proxy\>\`(host: :ref:\`String\<class_String\>\`, port: :ref:\`int\<class_int\>\`)
  ------------------------------------------------------- -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------
:::

------------------------------------------------------------------------

::: {#enumerations .classref-descriptions-group .section}
## Enumerations

enum **Method**: :ref:\`🔗\<enum_HTTPClient_Method\>\`

:ref:\`Method\<enum_HTTPClient_Method\>\` **METHOD_GET** = `0`{.docutils
.literal}

HTTP GET method. The GET method requests a representation of the
specified resource. Requests using GET should only retrieve data.

:ref:\`Method\<enum_HTTPClient_Method\>\` **METHOD_HEAD** =
`1`{.docutils .literal}

HTTP HEAD method. The HEAD method asks for a response identical to that
of a GET request, but without the response body. This is useful to
request metadata like HTTP headers or to check if a resource exists.

:ref:\`Method\<enum_HTTPClient_Method\>\` **METHOD_POST** =
`2`{.docutils .literal}

HTTP POST method. The POST method is used to submit an entity to the
specified resource, often causing a change in state or side effects on
the server. This is often used for forms and submitting data or
uploading files.

:ref:\`Method\<enum_HTTPClient_Method\>\` **METHOD_PUT** = `3`{.docutils
.literal}

HTTP PUT method. The PUT method asks to replace all current
representations of the target resource with the request payload. (You
can think of POST as \"create or update\" and PUT as \"update\",
although many services tend to not make a clear distinction or change
their meaning).

:ref:\`Method\<enum_HTTPClient_Method\>\` **METHOD_DELETE** =
`4`{.docutils .literal}

HTTP DELETE method. The DELETE method requests to delete the specified
resource.

:ref:\`Method\<enum_HTTPClient_Method\>\` **METHOD_OPTIONS** =
`5`{.docutils .literal}

HTTP OPTIONS method. The OPTIONS method asks for a description of the
communication options for the target resource. Rarely used.

:ref:\`Method\<enum_HTTPClient_Method\>\` **METHOD_TRACE** =
`6`{.docutils .literal}

HTTP TRACE method. The TRACE method performs a message loop-back test
along the path to the target resource. Returns the entire HTTP request
received in the response body. Rarely used.

:ref:\`Method\<enum_HTTPClient_Method\>\` **METHOD_CONNECT** =
`7`{.docutils .literal}

HTTP CONNECT method. The CONNECT method establishes a tunnel to the
server identified by the target resource. Rarely used.

:ref:\`Method\<enum_HTTPClient_Method\>\` **METHOD_PATCH** =
`8`{.docutils .literal}

HTTP PATCH method. The PATCH method is used to apply partial
modifications to a resource.

:ref:\`Method\<enum_HTTPClient_Method\>\` **METHOD_MAX** = `9`{.docutils
.literal}

Represents the size of the :ref:\`Method\<enum_HTTPClient_Method\>\`
enum.

------------------------------------------------------------------------

enum **Status**: :ref:\`🔗\<enum_HTTPClient_Status\>\`

:ref:\`Status\<enum_HTTPClient_Status\>\` **STATUS_DISCONNECTED** =
`0`{.docutils .literal}

Status: Disconnected from the server.

:ref:\`Status\<enum_HTTPClient_Status\>\` **STATUS_RESOLVING** =
`1`{.docutils .literal}

Status: Currently resolving the hostname for the given URL into an IP.

:ref:\`Status\<enum_HTTPClient_Status\>\` **STATUS_CANT_RESOLVE** =
`2`{.docutils .literal}

Status: DNS failure: Can\'t resolve the hostname for the given URL.

:ref:\`Status\<enum_HTTPClient_Status\>\` **STATUS_CONNECTING** =
`3`{.docutils .literal}

Status: Currently connecting to server.

:ref:\`Status\<enum_HTTPClient_Status\>\` **STATUS_CANT_CONNECT** =
`4`{.docutils .literal}

Status: Can\'t connect to the server.

:ref:\`Status\<enum_HTTPClient_Status\>\` **STATUS_CONNECTED** =
`5`{.docutils .literal}

Status: Connection established.

:ref:\`Status\<enum_HTTPClient_Status\>\` **STATUS_REQUESTING** =
`6`{.docutils .literal}

Status: Currently sending request.

:ref:\`Status\<enum_HTTPClient_Status\>\` **STATUS_BODY** =
`7`{.docutils .literal}

Status: HTTP body received.

:ref:\`Status\<enum_HTTPClient_Status\>\` **STATUS_CONNECTION_ERROR** =
`8`{.docutils .literal}

Status: Error in HTTP connection.

:ref:\`Status\<enum_HTTPClient_Status\>\` **STATUS_TLS_HANDSHAKE_ERROR**
= `9`{.docutils .literal}

Status: Error in TLS handshake.

------------------------------------------------------------------------

enum **ResponseCode**: :ref:\`🔗\<enum_HTTPClient_ResponseCode\>\`

:ref:\`ResponseCode\<enum_HTTPClient_ResponseCode\>\`
**RESPONSE_CONTINUE** = `100`{.docutils .literal}

HTTP status code `100 Continue`{.docutils .literal}. Interim response
that indicates everything so far is OK and that the client should
continue with the request (or ignore this status if already finished).

:ref:\`ResponseCode\<enum_HTTPClient_ResponseCode\>\`
**RESPONSE_SWITCHING_PROTOCOLS** = `101`{.docutils .literal}

HTTP status code `101 Switching Protocol`{.docutils .literal}. Sent in
response to an `Upgrade`{.docutils .literal} request header by the
client. Indicates the protocol the server is switching to.

:ref:\`ResponseCode\<enum_HTTPClient_ResponseCode\>\`
**RESPONSE_PROCESSING** = `102`{.docutils .literal}

HTTP status code `102 Processing`{.docutils .literal} (WebDAV).
Indicates that the server has received and is processing the request,
but no response is available yet.

:ref:\`ResponseCode\<enum_HTTPClient_ResponseCode\>\` **RESPONSE_OK** =
`200`{.docutils .literal}

HTTP status code `200 OK`{.docutils .literal}. The request has
succeeded. Default response for successful requests. Meaning varies
depending on the request:

- :ref:\`METHOD_GET\<class_HTTPClient_constant_METHOD_GET\>\`: The
  resource has been fetched and is transmitted in the message body.
- :ref:\`METHOD_HEAD\<class_HTTPClient_constant_METHOD_HEAD\>\`: The
  entity headers are in the message body.
- :ref:\`METHOD_POST\<class_HTTPClient_constant_METHOD_POST\>\`: The
  resource describing the result of the action is transmitted in the
  message body.
- :ref:\`METHOD_TRACE\<class_HTTPClient_constant_METHOD_TRACE\>\`: The
  message body contains the request message as received by the server.

:ref:\`ResponseCode\<enum_HTTPClient_ResponseCode\>\`
**RESPONSE_CREATED** = `201`{.docutils .literal}

HTTP status code `201 Created`{.docutils .literal}. The request has
succeeded and a new resource has been created as a result of it. This is
typically the response sent after a PUT request.

:ref:\`ResponseCode\<enum_HTTPClient_ResponseCode\>\`
**RESPONSE_ACCEPTED** = `202`{.docutils .literal}

HTTP status code `202 Accepted`{.docutils .literal}. The request has
been received but not yet acted upon. It is non-committal, meaning that
there is no way in HTTP to later send an asynchronous response
indicating the outcome of processing the request. It is intended for
cases where another process or server handles the request, or for batch
processing.

:ref:\`ResponseCode\<enum_HTTPClient_ResponseCode\>\`
**RESPONSE_NON_AUTHORITATIVE_INFORMATION** = `203`{.docutils .literal}

HTTP status code `203 `{.docutils
.literal}[`Non-Authoritative`{.docutils
.literal}](.pre)` Information`{.docutils .literal}. This response code
means returned meta-information set is not exact set as available from
the origin server, but collected from a local or a third party copy.
Except this condition, 200 OK response should be preferred instead of
this response.

:ref:\`ResponseCode\<enum_HTTPClient_ResponseCode\>\`
**RESPONSE_NO_CONTENT** = `204`{.docutils .literal}

HTTP status code `204 No Content`{.docutils .literal}. There is no
content to send for this request, but the headers may be useful. The
user-agent may update its cached headers for this resource with the new
ones.

:ref:\`ResponseCode\<enum_HTTPClient_ResponseCode\>\`
**RESPONSE_RESET_CONTENT** = `205`{.docutils .literal}

HTTP status code `205 Reset Content`{.docutils .literal}. The server has
fulfilled the request and desires that the client resets the \"document
view\" that caused the request to be sent to its original state as
received from the origin server.

:ref:\`ResponseCode\<enum_HTTPClient_ResponseCode\>\`
**RESPONSE_PARTIAL_CONTENT** = `206`{.docutils .literal}

HTTP status code `206 Partial Content`{.docutils .literal}. This
response code is used because of a range header sent by the client to
separate download into multiple streams.

:ref:\`ResponseCode\<enum_HTTPClient_ResponseCode\>\`
**RESPONSE_MULTI_STATUS** = `207`{.docutils .literal}

HTTP status code `207 `{.docutils .literal}[`Multi-Status`{.docutils
.literal}](.pre) (WebDAV). A Multi-Status response conveys information
about multiple resources in situations where multiple status codes might
be appropriate.

:ref:\`ResponseCode\<enum_HTTPClient_ResponseCode\>\`
**RESPONSE_ALREADY_REPORTED** = `208`{.docutils .literal}

HTTP status code `208 Already Reported`{.docutils .literal} (WebDAV).
Used inside a DAV: propstat response element to avoid enumerating the
internal members of multiple bindings to the same collection repeatedly.

:ref:\`ResponseCode\<enum_HTTPClient_ResponseCode\>\`
**RESPONSE_IM_USED** = `226`{.docutils .literal}

HTTP status code `226 IM Used`{.docutils .literal} (WebDAV). The server
has fulfilled a GET request for the resource, and the response is a
representation of the result of one or more instance-manipulations
applied to the current instance.

:ref:\`ResponseCode\<enum_HTTPClient_ResponseCode\>\`
**RESPONSE_MULTIPLE_CHOICES** = `300`{.docutils .literal}

HTTP status code `300 Multiple Choice`{.docutils .literal}. The request
has more than one possible responses and there is no standardized way to
choose one of the responses. User-agent or user should choose one of
them.

:ref:\`ResponseCode\<enum_HTTPClient_ResponseCode\>\`
**RESPONSE_MOVED_PERMANENTLY** = `301`{.docutils .literal}

HTTP status code `301 Moved Permanently`{.docutils .literal}.
Redirection. This response code means the URI of requested resource has
been changed. The new URI is usually included in the response.

:ref:\`ResponseCode\<enum_HTTPClient_ResponseCode\>\` **RESPONSE_FOUND**
= `302`{.docutils .literal}

HTTP status code `302 Found`{.docutils .literal}. Temporary redirection.
This response code means the URI of requested resource has been changed
temporarily. New changes in the URI might be made in the future.
Therefore, this same URI should be used by the client in future
requests.

:ref:\`ResponseCode\<enum_HTTPClient_ResponseCode\>\`
**RESPONSE_SEE_OTHER** = `303`{.docutils .literal}

HTTP status code `303 See Other`{.docutils .literal}. The server is
redirecting the user agent to a different resource, as indicated by a
URI in the Location header field, which is intended to provide an
indirect response to the original request.

:ref:\`ResponseCode\<enum_HTTPClient_ResponseCode\>\`
**RESPONSE_NOT_MODIFIED** = `304`{.docutils .literal}

HTTP status code `304 Not Modified`{.docutils .literal}. A conditional
GET or HEAD request has been received and would have resulted in a 200
OK response if it were not for the fact that the condition evaluated to
`false`{.docutils .literal}.

:ref:\`ResponseCode\<enum_HTTPClient_ResponseCode\>\`
**RESPONSE_USE_PROXY** = `305`{.docutils .literal}

**Deprecated:** Many clients ignore this response code for security
reasons. It is also deprecated by the HTTP standard.

HTTP status code `305 Use Proxy`{.docutils .literal}.

:ref:\`ResponseCode\<enum_HTTPClient_ResponseCode\>\`
**RESPONSE_SWITCH_PROXY** = `306`{.docutils .literal}

**Deprecated:** Many clients ignore this response code for security
reasons. It is also deprecated by the HTTP standard.

HTTP status code `306 Switch Proxy`{.docutils .literal}.

:ref:\`ResponseCode\<enum_HTTPClient_ResponseCode\>\`
**RESPONSE_TEMPORARY_REDIRECT** = `307`{.docutils .literal}

HTTP status code `307 Temporary Redirect`{.docutils .literal}. The
target resource resides temporarily under a different URI and the user
agent MUST NOT change the request method if it performs an automatic
redirection to that URI.

:ref:\`ResponseCode\<enum_HTTPClient_ResponseCode\>\`
**RESPONSE_PERMANENT_REDIRECT** = `308`{.docutils .literal}

HTTP status code `308 Permanent Redirect`{.docutils .literal}. The
target resource has been assigned a new permanent URI and any future
references to this resource ought to use one of the enclosed URIs.

:ref:\`ResponseCode\<enum_HTTPClient_ResponseCode\>\`
**RESPONSE_BAD_REQUEST** = `400`{.docutils .literal}

HTTP status code `400 Bad Request`{.docutils .literal}. The request was
invalid. The server cannot or will not process the request due to
something that is perceived to be a client error (e.g., malformed
request syntax, invalid request message framing, invalid request
contents, or deceptive request routing).

:ref:\`ResponseCode\<enum_HTTPClient_ResponseCode\>\`
**RESPONSE_UNAUTHORIZED** = `401`{.docutils .literal}

HTTP status code `401 Unauthorized`{.docutils .literal}. Credentials
required. The request has not been applied because it lacks valid
authentication credentials for the target resource.

:ref:\`ResponseCode\<enum_HTTPClient_ResponseCode\>\`
**RESPONSE_PAYMENT_REQUIRED** = `402`{.docutils .literal}

HTTP status code `402 Payment Required`{.docutils .literal}. This
response code is reserved for future use. Initial aim for creating this
code was using it for digital payment systems, however this is not
currently used.

:ref:\`ResponseCode\<enum_HTTPClient_ResponseCode\>\`
**RESPONSE_FORBIDDEN** = `403`{.docutils .literal}

HTTP status code `403 Forbidden`{.docutils .literal}. The client does
not have access rights to the content, i.e. they are unauthorized, so
server is rejecting to give proper response. Unlike `401`{.docutils
.literal}, the client\'s identity is known to the server.

:ref:\`ResponseCode\<enum_HTTPClient_ResponseCode\>\`
**RESPONSE_NOT_FOUND** = `404`{.docutils .literal}

HTTP status code `404 Not Found`{.docutils .literal}. The server can not
find requested resource. Either the URL is not recognized or the
endpoint is valid but the resource itself does not exist. May also be
sent instead of 403 to hide existence of a resource if the client is not
authorized.

:ref:\`ResponseCode\<enum_HTTPClient_ResponseCode\>\`
**RESPONSE_METHOD_NOT_ALLOWED** = `405`{.docutils .literal}

HTTP status code `405 Method Not Allowed`{.docutils .literal}. The
request\'s HTTP method is known by the server but has been disabled and
cannot be used. For example, an API may forbid DELETE-ing a resource.
The two mandatory methods, GET and HEAD, must never be disabled and
should not return this error code.

:ref:\`ResponseCode\<enum_HTTPClient_ResponseCode\>\`
**RESPONSE_NOT_ACCEPTABLE** = `406`{.docutils .literal}

HTTP status code `406 Not Acceptable`{.docutils .literal}. The target
resource does not have a current representation that would be acceptable
to the user agent, according to the proactive negotiation header fields
received in the request. Used when negotiation content.

:ref:\`ResponseCode\<enum_HTTPClient_ResponseCode\>\`
**RESPONSE_PROXY_AUTHENTICATION_REQUIRED** = `407`{.docutils .literal}

HTTP status code `407 Proxy Authentication Required`{.docutils
.literal}. Similar to 401 Unauthorized, but it indicates that the client
needs to authenticate itself in order to use a proxy.

:ref:\`ResponseCode\<enum_HTTPClient_ResponseCode\>\`
**RESPONSE_REQUEST_TIMEOUT** = `408`{.docutils .literal}

HTTP status code `408 Request Timeout`{.docutils .literal}. The server
did not receive a complete request message within the time that it was
prepared to wait.

:ref:\`ResponseCode\<enum_HTTPClient_ResponseCode\>\`
**RESPONSE_CONFLICT** = `409`{.docutils .literal}

HTTP status code `409 Conflict`{.docutils .literal}. The request could
not be completed due to a conflict with the current state of the target
resource. This code is used in situations where the user might be able
to resolve the conflict and resubmit the request.

:ref:\`ResponseCode\<enum_HTTPClient_ResponseCode\>\` **RESPONSE_GONE**
= `410`{.docutils .literal}

HTTP status code `410 Gone`{.docutils .literal}. The target resource is
no longer available at the origin server and this condition is likely
permanent.

:ref:\`ResponseCode\<enum_HTTPClient_ResponseCode\>\`
**RESPONSE_LENGTH_REQUIRED** = `411`{.docutils .literal}

HTTP status code `411 Length Required`{.docutils .literal}. The server
refuses to accept the request without a defined Content-Length header.

:ref:\`ResponseCode\<enum_HTTPClient_ResponseCode\>\`
**RESPONSE_PRECONDITION_FAILED** = `412`{.docutils .literal}

HTTP status code `412 Precondition Failed`{.docutils .literal}. One or
more conditions given in the request header fields evaluated to
`false`{.docutils .literal} when tested on the server.

:ref:\`ResponseCode\<enum_HTTPClient_ResponseCode\>\`
**RESPONSE_REQUEST_ENTITY_TOO_LARGE** = `413`{.docutils .literal}

HTTP status code `413 Entity Too Large`{.docutils .literal}. The server
is refusing to process a request because the request payload is larger
than the server is willing or able to process.

:ref:\`ResponseCode\<enum_HTTPClient_ResponseCode\>\`
**RESPONSE_REQUEST_URI_TOO_LONG** = `414`{.docutils .literal}

HTTP status code `414 `{.docutils .literal}[`Request-URI`{.docutils
.literal}](.pre)` Too Long`{.docutils .literal}. The server is refusing
to service the request because the request-target is longer than the
server is willing to interpret.

:ref:\`ResponseCode\<enum_HTTPClient_ResponseCode\>\`
**RESPONSE_UNSUPPORTED_MEDIA_TYPE** = `415`{.docutils .literal}

HTTP status code `415 Unsupported Media Type`{.docutils .literal}. The
origin server is refusing to service the request because the payload is
in a format not supported by this method on the target resource.

:ref:\`ResponseCode\<enum_HTTPClient_ResponseCode\>\`
**RESPONSE_REQUESTED_RANGE_NOT_SATISFIABLE** = `416`{.docutils .literal}

HTTP status code `416 Requested Range Not Satisfiable`{.docutils
.literal}. None of the ranges in the request\'s Range header field
overlap the current extent of the selected resource or the set of ranges
requested has been rejected due to invalid ranges or an excessive
request of small or overlapping ranges.

:ref:\`ResponseCode\<enum_HTTPClient_ResponseCode\>\`
**RESPONSE_EXPECTATION_FAILED** = `417`{.docutils .literal}

HTTP status code `417 Expectation Failed`{.docutils .literal}. The
expectation given in the request\'s Expect header field could not be met
by at least one of the inbound servers.

:ref:\`ResponseCode\<enum_HTTPClient_ResponseCode\>\`
**RESPONSE_IM_A_TEAPOT** = `418`{.docutils .literal}

HTTP status code `418 I'm A Teapot`{.docutils .literal}. Any attempt to
brew coffee with a teapot should result in the error code \"418 I\'m a
teapot\". The resulting entity body MAY be short and stout.

:ref:\`ResponseCode\<enum_HTTPClient_ResponseCode\>\`
**RESPONSE_MISDIRECTED_REQUEST** = `421`{.docutils .literal}

HTTP status code `421 Misdirected Request`{.docutils .literal}. The
request was directed at a server that is not able to produce a response.
This can be sent by a server that is not configured to produce responses
for the combination of scheme and authority that are included in the
request URI.

:ref:\`ResponseCode\<enum_HTTPClient_ResponseCode\>\`
**RESPONSE_UNPROCESSABLE_ENTITY** = `422`{.docutils .literal}

HTTP status code `422 Unprocessable Entity`{.docutils .literal}
(WebDAV). The server understands the content type of the request entity
(hence a 415 Unsupported Media Type status code is inappropriate), and
the syntax of the request entity is correct (thus a 400 Bad Request
status code is inappropriate) but was unable to process the contained
instructions.

:ref:\`ResponseCode\<enum_HTTPClient_ResponseCode\>\`
**RESPONSE_LOCKED** = `423`{.docutils .literal}

HTTP status code `423 Locked`{.docutils .literal} (WebDAV). The source
or destination resource of a method is locked.

:ref:\`ResponseCode\<enum_HTTPClient_ResponseCode\>\`
**RESPONSE_FAILED_DEPENDENCY** = `424`{.docutils .literal}

HTTP status code `424 Failed Dependency`{.docutils .literal} (WebDAV).
The method could not be performed on the resource because the requested
action depended on another action and that action failed.

:ref:\`ResponseCode\<enum_HTTPClient_ResponseCode\>\`
**RESPONSE_UPGRADE_REQUIRED** = `426`{.docutils .literal}

HTTP status code `426 Upgrade Required`{.docutils .literal}. The server
refuses to perform the request using the current protocol but might be
willing to do so after the client upgrades to a different protocol.

:ref:\`ResponseCode\<enum_HTTPClient_ResponseCode\>\`
**RESPONSE_PRECONDITION_REQUIRED** = `428`{.docutils .literal}

HTTP status code `428 Precondition Required`{.docutils .literal}. The
origin server requires the request to be conditional.

:ref:\`ResponseCode\<enum_HTTPClient_ResponseCode\>\`
**RESPONSE_TOO_MANY_REQUESTS** = `429`{.docutils .literal}

HTTP status code `429 Too Many Requests`{.docutils .literal}. The user
has sent too many requests in a given amount of time (see \"rate
limiting\"). Back off and increase time between requests or try again
later.

:ref:\`ResponseCode\<enum_HTTPClient_ResponseCode\>\`
**RESPONSE_REQUEST_HEADER_FIELDS_TOO_LARGE** = `431`{.docutils .literal}

HTTP status code `431 Request Header Fields Too Large`{.docutils
.literal}. The server is unwilling to process the request because its
header fields are too large. The request MAY be resubmitted after
reducing the size of the request header fields.

:ref:\`ResponseCode\<enum_HTTPClient_ResponseCode\>\`
**RESPONSE_UNAVAILABLE_FOR_LEGAL_REASONS** = `451`{.docutils .literal}

HTTP status code `451 Response Unavailable For Legal Reasons`{.docutils
.literal}. The server is denying access to the resource as a consequence
of a legal demand.

:ref:\`ResponseCode\<enum_HTTPClient_ResponseCode\>\`
**RESPONSE_INTERNAL_SERVER_ERROR** = `500`{.docutils .literal}

HTTP status code `500 Internal Server Error`{.docutils .literal}. The
server encountered an unexpected condition that prevented it from
fulfilling the request.

:ref:\`ResponseCode\<enum_HTTPClient_ResponseCode\>\`
**RESPONSE_NOT_IMPLEMENTED** = `501`{.docutils .literal}

HTTP status code `501 Not Implemented`{.docutils .literal}. The server
does not support the functionality required to fulfill the request.

:ref:\`ResponseCode\<enum_HTTPClient_ResponseCode\>\`
**RESPONSE_BAD_GATEWAY** = `502`{.docutils .literal}

HTTP status code `502 Bad Gateway`{.docutils .literal}. The server,
while acting as a gateway or proxy, received an invalid response from an
inbound server it accessed while attempting to fulfill the request.
Usually returned by load balancers or proxies.

:ref:\`ResponseCode\<enum_HTTPClient_ResponseCode\>\`
**RESPONSE_SERVICE_UNAVAILABLE** = `503`{.docutils .literal}

HTTP status code `503 Service Unavailable`{.docutils .literal}. The
server is currently unable to handle the request due to a temporary
overload or scheduled maintenance, which will likely be alleviated after
some delay. Try again later.

:ref:\`ResponseCode\<enum_HTTPClient_ResponseCode\>\`
**RESPONSE_GATEWAY_TIMEOUT** = `504`{.docutils .literal}

HTTP status code `504 Gateway Timeout`{.docutils .literal}. The server,
while acting as a gateway or proxy, did not receive a timely response
from an upstream server it needed to access in order to complete the
request. Usually returned by load balancers or proxies.

:ref:\`ResponseCode\<enum_HTTPClient_ResponseCode\>\`
**RESPONSE_HTTP_VERSION_NOT_SUPPORTED** = `505`{.docutils .literal}

HTTP status code `505 HTTP Version Not Supported`{.docutils .literal}.
The server does not support, or refuses to support, the major version of
HTTP that was used in the request message.

:ref:\`ResponseCode\<enum_HTTPClient_ResponseCode\>\`
**RESPONSE_VARIANT_ALSO_NEGOTIATES** = `506`{.docutils .literal}

HTTP status code `506 Variant Also Negotiates`{.docutils .literal}. The
server has an internal configuration error: the chosen variant resource
is configured to engage in transparent content negotiation itself, and
is therefore not a proper end point in the negotiation process.

:ref:\`ResponseCode\<enum_HTTPClient_ResponseCode\>\`
**RESPONSE_INSUFFICIENT_STORAGE** = `507`{.docutils .literal}

HTTP status code `507 Insufficient Storage`{.docutils .literal}. The
method could not be performed on the resource because the server is
unable to store the representation needed to successfully complete the
request.

:ref:\`ResponseCode\<enum_HTTPClient_ResponseCode\>\`
**RESPONSE_LOOP_DETECTED** = `508`{.docutils .literal}

HTTP status code `508 Loop Detected`{.docutils .literal}. The server
terminated an operation because it encountered an infinite loop while
processing a request with \"Depth: infinity\". This status indicates
that the entire operation failed.

:ref:\`ResponseCode\<enum_HTTPClient_ResponseCode\>\`
**RESPONSE_NOT_EXTENDED** = `510`{.docutils .literal}

HTTP status code `510 Not Extended`{.docutils .literal}. The policy for
accessing the resource has not been met in the request. The server
should send back all the information necessary for the client to issue
an extended request.

:ref:\`ResponseCode\<enum_HTTPClient_ResponseCode\>\`
**RESPONSE_NETWORK_AUTH_REQUIRED** = `511`{.docutils .literal}

HTTP status code `511 Network Authentication Required`{.docutils
.literal}. The client needs to authenticate to gain network access.
:::

------------------------------------------------------------------------

::: {#property-descriptions .classref-descriptions-group .section}
## Property Descriptions

:ref:\`bool\<class_bool\>\` **blocking_mode_enabled** =
`false`{.docutils .literal}
:ref:\`🔗\<class_HTTPClient_property_blocking_mode_enabled\>\`

- \|void\| **set_blocking_mode**(value: :ref:\`bool\<class_bool\>\`)
- :ref:\`bool\<class_bool\>\` **is_blocking_mode_enabled**()

If `true`{.docutils .literal}, execution will block until all data is
read from the response.

------------------------------------------------------------------------

:ref:\`StreamPeer\<class_StreamPeer\>\` **connection**
:ref:\`🔗\<class_HTTPClient_property_connection\>\`

- \|void\| **set_connection**(value:
  :ref:\`StreamPeer\<class_StreamPeer\>\`)
- :ref:\`StreamPeer\<class_StreamPeer\>\` **get_connection**()

The connection to use for this client.

------------------------------------------------------------------------

:ref:\`int\<class_int\>\` **read_chunk_size** = `65536`{.docutils
.literal} :ref:\`🔗\<class_HTTPClient_property_read_chunk_size\>\`

- \|void\| **set_read_chunk_size**(value: :ref:\`int\<class_int\>\`)
- :ref:\`int\<class_int\>\` **get_read_chunk_size**()

The size of the buffer used and maximum bytes to read per iteration. See
:ref:\`read_response_body_chunk()\<class_HTTPClient_method_read_response_body_chunk\>\`.
:::

------------------------------------------------------------------------

::: {#method-descriptions .classref-descriptions-group .section}
## Method Descriptions

\|void\| **close**() :ref:\`🔗\<class_HTTPClient_method_close\>\`

Closes the current connection, allowing reuse of this **HTTPClient**.

------------------------------------------------------------------------

:ref:\`Error\<enum_@GlobalScope_Error\>\` **connect_to_host**(host:
:ref:\`String\<class_String\>\`, port: :ref:\`int\<class_int\>\` = -1,
tls_options: :ref:\`TLSOptions\<class_TLSOptions\>\` = null)
:ref:\`🔗\<class_HTTPClient_method_connect_to_host\>\`

Connects to a host. This needs to be done before any requests are sent.

If no `port`{.docutils .literal} is specified (or [`-1`{.docutils
.literal}](.pre) is used), it is automatically set to 80 for HTTP and
443 for HTTPS. You can pass the optional `tls_options`{.docutils
.literal} parameter to customize the trusted certification authorities,
or the common name verification when using HTTPS. See
:ref:\`TLSOptions.client()\<class_TLSOptions_method_client\>\` and
:ref:\`TLSOptions.client_unsafe()\<class_TLSOptions_method_client_unsafe\>\`.

------------------------------------------------------------------------

:ref:\`int\<class_int\>\` **get_response_body_length**() \|const\|
:ref:\`🔗\<class_HTTPClient_method_get_response_body_length\>\`

Returns the response\'s body length.

**Note:** Some Web servers may not send a body length. In this case, the
value returned will be [`-1`{.docutils .literal}](.pre). If using
chunked transfer encoding, the body length will also be [`-1`{.docutils
.literal}](.pre).

**Note:** This function always returns [`-1`{.docutils .literal}](.pre)
on the Web platform due to browsers limitations.

------------------------------------------------------------------------

:ref:\`int\<class_int\>\` **get_response_code**() \|const\|
:ref:\`🔗\<class_HTTPClient_method_get_response_code\>\`

Returns the response\'s HTTP status code.

------------------------------------------------------------------------

:ref:\`PackedStringArray\<class_PackedStringArray\>\`
**get_response_headers**()
:ref:\`🔗\<class_HTTPClient_method_get_response_headers\>\`

Returns the response headers.

------------------------------------------------------------------------

:ref:\`Dictionary\<class_Dictionary\>\`
**get_response_headers_as_dictionary**()
:ref:\`🔗\<class_HTTPClient_method_get_response_headers_as_dictionary\>\`

Returns all response headers as a
:ref:\`Dictionary\<class_Dictionary\>\`. Each entry is composed by the
header name, and a :ref:\`String\<class_String\>\` containing the values
separated by `"; "`{.docutils .literal}. The casing is kept the same as
the headers were received.

``` literal-block

{
    "content-length": 12,
    "Content-Type": "application/json; charset=UTF-8",
}
```

------------------------------------------------------------------------

:ref:\`Status\<enum_HTTPClient_Status\>\` **get_status**() \|const\|
:ref:\`🔗\<class_HTTPClient_method_get_status\>\`

Returns a :ref:\`Status\<enum_HTTPClient_Status\>\` constant. Need to
call :ref:\`poll()\<class_HTTPClient_method_poll\>\` in order to get
status updates.

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **has_response**() \|const\|
:ref:\`🔗\<class_HTTPClient_method_has_response\>\`

If `true`{.docutils .literal}, this **HTTPClient** has a response
available.

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **is_response_chunked**() \|const\|
:ref:\`🔗\<class_HTTPClient_method_is_response_chunked\>\`

If `true`{.docutils .literal}, this **HTTPClient** has a response that
is chunked.

------------------------------------------------------------------------

:ref:\`Error\<enum_@GlobalScope_Error\>\` **poll**()
:ref:\`🔗\<class_HTTPClient_method_poll\>\`

This needs to be called in order to have any request processed. Check
results with
:ref:\`get_status()\<class_HTTPClient_method_get_status\>\`.

------------------------------------------------------------------------

:ref:\`String\<class_String\>\` **query_string_from_dict**(fields:
:ref:\`Dictionary\<class_Dictionary\>\`)
:ref:\`🔗\<class_HTTPClient_method_query_string_from_dict\>\`

Generates a GET/POST application/x-www-form-urlencoded style query
string from a provided dictionary, e.g.:

Furthermore, if a key has a `null`{.docutils .literal} value, only the
key itself is added, without equal sign and value. If the value is an
array, for each value in it a pair with the same key is added.

------------------------------------------------------------------------

:ref:\`PackedByteArray\<class_PackedByteArray\>\`
**read_response_body_chunk**()
:ref:\`🔗\<class_HTTPClient_method_read_response_body_chunk\>\`

Reads one chunk from the response.

------------------------------------------------------------------------

:ref:\`Error\<enum_@GlobalScope_Error\>\` **request**(method:
:ref:\`Method\<enum_HTTPClient_Method\>\`, url:
:ref:\`String\<class_String\>\`, headers:
:ref:\`PackedStringArray\<class_PackedStringArray\>\`, body:
:ref:\`String\<class_String\>\` = \"\")
:ref:\`🔗\<class_HTTPClient_method_request\>\`

Sends an HTTP request to the connected host with the given
`method`{.docutils .literal}.

The URL parameter is usually just the part after the host, so for
[`https://example.com/index.php`{.docutils .literal}](.pre), it is
`/index.php`{.docutils .literal}. When sending requests to an HTTP proxy
server, it should be an absolute URL. For
:ref:\`METHOD_OPTIONS\<class_HTTPClient_constant_METHOD_OPTIONS\>\`
requests, `*`{.docutils .literal} is also allowed. For
:ref:\`METHOD_CONNECT\<class_HTTPClient_constant_METHOD_CONNECT\>\`
requests, it should be the authority component (`host:port`{.docutils
.literal}).

`headers`{.docutils .literal} are HTTP request headers.

To create a POST request with query strings to push to the server, do:

**Note:** The `body`{.docutils .literal} parameter is ignored if
`method`{.docutils .literal} is
:ref:\`METHOD_GET\<class_HTTPClient_constant_METHOD_GET\>\`. This is
because GET methods can\'t contain request data. As a workaround, you
can pass request data as a query string in the URL. See
:ref:\`String.uri_encode()\<class_String_method_uri_encode\>\` for an
example.

------------------------------------------------------------------------

:ref:\`Error\<enum_@GlobalScope_Error\>\` **request_raw**(method:
:ref:\`Method\<enum_HTTPClient_Method\>\`, url:
:ref:\`String\<class_String\>\`, headers:
:ref:\`PackedStringArray\<class_PackedStringArray\>\`, body:
:ref:\`PackedByteArray\<class_PackedByteArray\>\`)
:ref:\`🔗\<class_HTTPClient_method_request_raw\>\`

Sends a raw HTTP request to the connected host with the given
`method`{.docutils .literal}.

The URL parameter is usually just the part after the host, so for
[`https://example.com/index.php`{.docutils .literal}](.pre), it is
`/index.php`{.docutils .literal}. When sending requests to an HTTP proxy
server, it should be an absolute URL. For
:ref:\`METHOD_OPTIONS\<class_HTTPClient_constant_METHOD_OPTIONS\>\`
requests, `*`{.docutils .literal} is also allowed. For
:ref:\`METHOD_CONNECT\<class_HTTPClient_constant_METHOD_CONNECT\>\`
requests, it should be the authority component (`host:port`{.docutils
.literal}).

`headers`{.docutils .literal} are HTTP request headers.

Sends the body data raw, as a byte array and does not encode it in any
way.

------------------------------------------------------------------------

\|void\| **set_http_proxy**(host: :ref:\`String\<class_String\>\`, port:
:ref:\`int\<class_int\>\`)
:ref:\`🔗\<class_HTTPClient_method_set_http_proxy\>\`

Sets the proxy server for HTTP requests.

The proxy server is unset if `host`{.docutils .literal} is empty or
`port`{.docutils .literal} is -1.

------------------------------------------------------------------------

\|void\| **set_https_proxy**(host: :ref:\`String\<class_String\>\`,
port: :ref:\`int\<class_int\>\`)
:ref:\`🔗\<class_HTTPClient_method_set_https_proxy\>\`

Sets the proxy server for HTTPS requests.

The proxy server is unset if `host`{.docutils .literal} is empty or
`port`{.docutils .literal} is -1.
:::
::::::::::
:::::::::::
