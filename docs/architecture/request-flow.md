---
description: "How a request travels from the public listener to its response: the checks that can reject it, the redirect rules and the mapping of the path to object keys."
---

# Request flow and URL mapping

This page follows a request from the public listener to its response: the checks that can reject it, the redirect rules, and the order in which **statica** maps its path to object keys and falls back when an object is missing. Every step before resolution is local: a request that is rejected or redirected there never reaches the memory cache or the origin. The [HTTP responses reference](../reference/http-responses.md) lists every status and header that results.

## The request pipeline

Each request passes these steps in order. A step that rejects the request answers it with a generated response: a short plain-text body with `Cache-Control: no-store`.

```mermaid
flowchart TD
  accTitle: Request pipeline
  accDescr: A request first needs a free request slot, or gets 503. Its host must be well formed, or it gets 400, and listed in hosts when hosts is set, or it gets 421. Methods other than GET and HEAD, and OPTIONS when CORS is configured, get 405, and a GET or HEAD with a body gets 400. An invalid target gets 400 or 414, and a hidden path gets 404. A CORS preflight gets 204 or 403. A matching redirect rule gets its 3xx status without any origin read, or 400 or 414 when the request's values cannot be used in its destination. Every other request is resolved to an object through the memory cache, or gets 414 when an object key would exceed 1024 bytes; then conditions and ranges are evaluated and the object response is written.
  A["Request slot<br/>503 when all are in use"] --> B["Host<br/>400 if malformed, 421 if not in hosts"]
  B --> C["Method and body<br/>405 unless GET, HEAD, or OPTIONS with cors; 400 for a body"]
  C --> D["Target validation<br/>400 or 414, 404 for a hidden path"]
  D --> E["CORS preflight<br/>204 or 403"]
  E --> F["Redirect rules<br/>301, 302, 307 or 308, no origin read; 400 or 414 for unusable values"]
  F --> G["Resolution through the memory cache<br/>414 if a key exceeds 1024 bytes"]
  G --> H["Conditions and ranges"]
  H --> I["Object response"]
```

Before these steps, the client IP and the request ID of every request are determined, rejected requests included.

### Request capacity

The first step takes one of [`server.max_concurrent_requests`](../reference/configuration.md#server-max-concurrent-requests) request slots, before any other check. When every slot is in use, the request gets 503 Service Unavailable at once: there is no queue of waiting requests. The rejection is logged at `warn` with `error_class=request_capacity` and counted in `statica_http_rejected_requests_total{reason="request_capacity"}`. A request holds its slot until its response ends, streaming included.

Open connections are bounded separately by [`server.max_connections`](../reference/configuration.md#server-max-connections), TLS handshakes and idle keep-alive connections included. At the cap, statica stops accepting: new connections wait in the operating system's listen backlog, whose size and overflow behavior the operating system controls, and are accepted as other connections close.

### Host admission

The `Host` must be an ASCII hostname, an IPv4 address or a bracketed IPv6 address, with an optional valid port. The port is removed, hostnames are lowercased and one trailing dot is removed. A malformed `Host` gets 400 Bad Request.

When [`hosts`](../reference/configuration.md#hosts) is set, the normalized hostname must be one of its entries, or the request gets 421 Misdirected Request. Entries in `hosts` may be internationalized names: statica converts them to their ASCII form at startup, but it never converts a visitor's `Host`, so a client must send the ASCII form, as browsers do. Without `hosts`, every valid hostname is accepted.

In an absolute-form request target such as `https://www.example.com/guide/`, the target's authority is the host that statica checks: a conflicting `Host` header cannot override it. The hostname never selects the bucket, the prefix or the endpoint.

### Methods and CORS preflight

The methods served are `GET` and `HEAD`. `OPTIONS` is accepted only when [`cors`](../reference/configuration.md#cors) is configured, as a CORS preflight. Any other method gets 405 Method Not Allowed with `Allow: GET, HEAD`, or `Allow: GET, HEAD, OPTIONS` when `cors` is configured. A `GET` or `HEAD` that carries a request body gets 400 Bad Request, and statica does not read the body.

A preflight is answered after target validation and never reaches the redirect rules or the origin. It gets 204 No Content with `Access-Control-Allow-Origin` and `Access-Control-Allow-Methods: GET, HEAD` when all of these hold:

- its single `Origin` is listed in [`cors.allowed_origins`](../reference/configuration.md#cors-allowed-origins);
- `Access-Control-Request-Method` is `GET` or `HEAD`;
- every header in `Access-Control-Request-Headers` is one of `Range`, `If-Match`, `If-None-Match`, `If-Modified-Since`, `If-Unmodified-Since` and `If-Range`.

Otherwise it gets 403 Forbidden. For `GET` and `HEAD`, CORS only adds `Vary: Origin` and, for an allowed origin, `Access-Control-Allow-Origin`; a request from another origin is still served, without a grant ([Allow cross-origin reads](../guide/headers-and-cors.md#allow-cross-origin-reads)).

### Target validation

Percent-escapes in the path are decoded exactly once, segment by segment, with URL path rules: `%20` becomes a space and `+` stays a literal plus. It does not normalize Unicode, resolve `.` and `..`, or merge slashes. It rejects such paths instead of cleaning them.

These targets get 400 Bad Request:

- a malformed percent-escape, invalid UTF-8 or a control character, in the path or in the query;
- an encoded slash (`%2F`), an encoded backslash (`%5C`) or a literal backslash;
- a `.` or `..` segment, encoded or not;
- an empty segment, as in `//`: only a final trailing slash is allowed;
- a `%HH` sequence left after decoding, such as `%252e`, which decodes to `%2e`;
- a fragment (`#`), user information, or an absolute-form target whose scheme is not `http` or `https`.

A request target longer than 8 KiB (8192 bytes), query included, gets 414 URI Too Long. Request headers larger than [`server.max_header_bytes`](../reference/configuration.md#server-max-header-bytes) are refused earlier, by the HTTP server itself, with 431 Request Header Fields Too Large.

**Hidden segments.** A decoded path segment that starts with a dot is hidden, and the request gets 404 Not Found from statica without any origin read. The only exception is a first segment that is exactly `.well-known`: `/.well-known/security.txt` is served, while `/.well-known/.secret` and `/docs/.well-known/` are hidden. Decoding comes first, so `/%2Egit/config` is hidden too. This 404 always has the built-in body: the `not_found` object is not used ([Keep hidden files out of reach](../guide/publishing.md#keep-hidden-files-out-of-reach)).

**Mapping to an object key.** The object key is the publication prefix followed by the decoded path without its leading slash. A path that ends with a slash gets the [`index`](../reference/configuration.md#index) filename appended. With [`s3.prefix`](../reference/configuration.md#s3-prefix) set to `docs`:

| Request path | Object key or response |
| --- | --- |
| `/` | `docs/index.html` |
| `/guide/` | `docs/guide/index.html` |
| `/logo.svg` | `docs/logo.svg` |
| `/a%20b.txt` | `docs/a b.txt` |
| `/a+b.txt` | `docs/a+b.txt` |
| `/caf%C3%A9.html` | `docs/café.html` |
| `/../secret`, `/%2e%2e/secret`, `/%252e%252e/secret` | 400, no origin read |
| `/a%2Fb`, `/a%5Cb`, `//example.com/file` | 400, no origin read |
| `/.git/config`, `/%2Egit/config` | 404, no origin read |

An object key, publication prefix included, is at most 1024 bytes. A request whose key would be longer gets 414 URI Too Long, unless a redirect rule answered it first: this check runs after the redirect rules.

### Redirect rules

The [`redirects`](../reference/configuration.md#redirects) rules are evaluated in order against the validated path and query, and the first rule that matches answers the request with its status (301 Moved Permanently, 302 Found, 307 Temporary Redirect or 308 Permanent Redirect) and a `Location` header, with `Cache-Control: no-store`. A redirect reads nothing from the memory cache or the origin. When a request's values cannot be placed safely in a rule's destination, the request gets 400 Bad Request, or 414 URI Too Long when the result would be too long. [Configure redirects](../guide/redirects.md) shows how to write the rules.

Target validation runs first, so a hidden or invalid path gets its 404 or 400 even when a redirect rule would match it.

### After resolution

Once resolution has selected an object that declares no [website redirect](#website-redirects) and is no [redirect page](#redirect-pages), the conditional request headers and a `Range` header are evaluated against it, then the object response is written: 200 OK, 206 Partial Content, 304 Not Modified, 412 Precondition Failed or 416 Range Not Satisfiable. A `HEAD` request follows the same resolution and gets the headers a `GET` would get, without a body; `Range` is ignored on `HEAD`. [Ranges and conditional requests](./ranges-and-conditionals.md) describes these rules.

## From path to object

Resolution tries a fixed sequence of candidates. Each candidate is read through the memory cache, and only a confirmed absence lets resolution move to the next one.

```mermaid
flowchart TD
  accTitle: Resolving a path to an object
  accDescr: A path ending with a slash reads its index object directly. Any other path reads its exact key first. Only when that key is confirmed missing does it read the path with the implicit extension appended, unless implicit_extension is off or the path already ends with that extension, and then the path's index object; if the index object exists, the response is a 308 redirect to the path with a trailing slash, query kept. A found object is served with 200. When every candidate is missing, an eligible single-page-app route gets the shell with 200 and no-store, otherwise the not_found object is served with 404, or the built-in 404 body when it is missing or not set. Any read outcome other than a confirmed absence stops the chain with an error response.
  T{"Path ends<br/>with a slash?"} -->|yes| I["Read path + index"]
  T -->|no| X["Read the exact key"]
  X -->|found| O["200 with the object"]
  I -->|found| O
  X -->|missing| E["Read path + .html or .htm<br/>unless off or already there"]
  E -->|found| O
  E -->|"missing or skipped"| J["Read path + / + index"]
  J -->|found| R["308 to path + /<br/>query kept"]
  I -->|missing| S["SPA shell, if the route is eligible"]
  J -->|missing| S
  S -->|found| SH["200 with the shell, no-store"]
  S -->|"missing or not eligible"| N["Read the not_found object, if set"]
  N -->|found| C["404 with that object"]
  N -->|"missing or not set"| B["404 with the built-in body"]
```

### Candidates

1. **A path that ends with a slash** reads `<path><index>` directly, for example `docs/guide/index.html` for `/guide/`. No prefix is ever listed to find out whether it exists. The exact key without the slash is not tried.
2. **Any other path** reads its exact key.
3. **The implicit extension.** When the exact key is confirmed missing, resolution reads `<path>.html`, or `<path>.htm`, as [`implicit_extension`](../reference/configuration.md#implicit-extension) selects: `/guide` reads `docs/guide.html`. If that object exists, it is served with 200, without a redirect. This candidate is skipped when the path already ends with the extension, ignoring case, as `/guide.html` does, and for every path with `implicit_extension: off`.
4. **The index object behind a redirect.** When that object is confirmed missing too, resolution reads `<path>/<index>`. If that object exists, the response is 308 Permanent Redirect to the same path with a trailing slash, with the query kept exactly as sent: `/guide?lang=en` gets `Location: /guide/?lang=en`. The `Location` is a relative reference (path and query), and the index object's body is not sent.
5. **The single-page-app shell.** When [`spa`](../reference/configuration.md#spa) is configured and the route is eligible, a request that accepts `text/html` gets the shell object with 200 and `Cache-Control: no-store`. [SPA fallback](./spa-fallback.md) describes the eligibility rules.
6. **The custom 404 page.** When [`not_found`](../reference/configuration.md#not-found) is set, that object is read once. If it exists, the response is 404 Not Found with its body and `Content-Type`, `Cache-Control: no-store`, and no `ETag` or `Last-Modified`. Conditional and range headers do not apply to it.
7. **The built-in 404.** Otherwise the response is 404 Not Found with a plain-text body and `Cache-Control: no-store`.

The access log records which candidate answered in its [`resolution`](../reference/logs.md#resolution) field: `ordinary` for the exact key, `implicit_extension` for the object of the implicit extension, `index` for an index object or the 308, `spa` for the shell, and `not_found` for both 404 responses.

The `index`, `not_found` and `spa.fallback` settings name objects relative to the publication prefix. They are object keys, not request paths, so the hidden-segment rule does not apply to them. [Publish a site to S3](../guide/publishing.md) shows how to lay out the bucket for this order.

### Website redirects

With [`website_redirects`](../reference/configuration.md#website-redirects), an object that declares a destination in its `x-amz-website-redirect-location` metadata answers with a redirect instead of its content, as S3 website hosting does. This applies to the object at the exact key, to the object of the implicit extension and to an index object, not to the SPA shell or the `not_found` object:

- The response has `website_redirects.status`, a `Location` built from the destination and `Cache-Control: no-store`. The index object of a path without a trailing slash answers the same way, without the 308 that adds the slash.
- The redirect comes before the conditional and `Range` headers, so a request that carries them gets the redirect too. It is decided on the object's metadata: a `HEAD` reads no body.
- With precompressed variants, the canonical object's metadata decides, whichever variant the request accepts.
- With `website_redirects.external: false`, an `https://` destination must name the request's `Host`. This check, and the same check for [redirect pages](#redirect-pages), are the only uses of the `Host` besides admission and telemetry.
- A destination that statica does not accept is ignored: the request is answered as without `website_redirects`, and the access log records `redirect=website_redirect_location` without `location`.

### Redirect pages

Static site generators publish a moved page as a small HTML page that sends browsers to its new URL with a meta refresh or a script. With [`client_redirects`](../reference/configuration.md#client-redirects), statica answers with a redirect for such a page. This applies to index objects and to the object of the implicit extension, not to the object at an exact key, the SPA shell or the `not_found` object:

- After resolution has selected an index object, the index object behind the 308 that adds the slash, or the object of the implicit extension, and no website redirect answered, statica reads the page when it is HTML, has no `Content-Encoding` and is at most [`client_redirects.max_object_bytes`](../reference/configuration.md#client-redirects-max-object-bytes). A `GET` uses the body that resolution reads, also behind the 308. A `HEAD`, a range request and a request that selects a precompressed variant read the canonical object once more, through the memory cache.
- When the page declares one destination that statica accepts, as [`client_redirects.detect`](../reference/configuration.md#client-redirects-detect) describes, the response has `client_redirects.status`, a `Location` and `Cache-Control: no-store`, before the conditional and `Range` headers. The index object of a path without a trailing slash answers without the 308.
- Any other page is served as stored, and a `GET` for it, with or without a range, uses the bytes already read. The access log records `redirect=meta_refresh` or `redirect=script` when a destination was found, and `location` only when it was sent.
- The page read follows the rules of the object reads: a failure is an error response, never the page served without its check, and a page that changed or disappeared since its selection restarts resolution once, then answers 503 Service Unavailable.

### Only a confirmed absence continues

A candidate read has three possible results: the object exists, the object is confirmed missing, or something else happened. Only an S3 404 with the error code `NoSuchKey`, or a negative entry in the memory cache that recorded one, confirms an absence. Any other result stops resolution at once and becomes the response:

| Origin result | Response |
| --- | --- |
| 403 Forbidden | 404 Not Found with the built-in body, or 502 Bad Gateway, as [`errors.access_denied`](../reference/configuration.md#errors-access-denied) selects |
| Timeout | 504 Gateway Timeout |
| Throttling that persists after the configured attempts | 503 Service Unavailable |
| Any other failure: a 5xx, a network error, a bucket or endpoint error such as `NoSuchBucket`, a 404 without `NoSuchKey`, an invalid response | 502 Bad Gateway |

Every 403 answer counts as a denial, whatever its error code: credential errors that the provider answers with 403, such as `InvalidAccessKeyId`, `SignatureDoesNotMatch` or `AccessDenied`, follow the first row. A credential error answered with another status falls in the last row.

Error responses are generated responses with `Cache-Control: no-store`. An object that exists, but in no content coding that the request accepts, also stops resolution, with 406 Not Acceptable (see [Precompressed variants](./precompressed-variants.md)). [Access denied](./access-denied.md) describes the handling of 403 answers, and [Timeouts and long downloads](./timeouts.md) the deadlines behind 504.

A fallback after a failure would hide the failure: a denied or unreachable object would turn into a single-page-app shell with 200, or into a custom 404 page, and nothing in the response would show that the origin had failed. For the same reason, a failure while reading a fallback object, such as the `not_found` object, is an error response and not a missing page. When [`cache.stale_if_error`](../reference/configuration.md#cache-stale-if-error) allows it, the memory cache can answer a failed read with an expired copy; the read then counts as found. [Memory cache](./memory-cache.md#stale-if-error) describes when.

A `HEAD` request cannot confirm an absence by itself: the same key is then read with `GetObject` before the object counts as missing, so a `HEAD` answered that way reads the key twice ([HEAD requests](./memory-cache.md#head-requests)).

::: warning
Every candidate key must fit in 1024 bytes when it is built. When the exact key is confirmed missing but the key of the implicit extension or `<path>/<index>` would be longer than 1024 bytes, the request gets 414 URI Too Long instead of 404 Not Found. With [`compression.mode`](../reference/configuration.md#compression-mode) set to `precompressed`, a variant key longer than 1024 bytes has the same effect.
:::

### Bounds on candidates and reads

A request reads at most five candidates: the exact key, the object of the implicit extension, the index object, the single-page-app shell and the `not_found` object. With `compression.mode: precompressed`, each candidate can add its `.br` and `.gz` variants, for at most 15 distinct object keys per request. Each key is read at most once per request: a key already confirmed missing, or a candidate that repeats an earlier one, such as `not_found: index.html` for a request to `/`, counts as missing without another read. Each of these reads can make up to [`s3.max_attempts`](../reference/configuration.md#s3-max-attempts) attempts at the origin.

### The query never selects an object

The query string is validated, matched and expanded by redirect rules, and kept on the 308 to the trailing-slash path. It is never part of an object key or of a memory cache entry, and it is never sent to S3, so parameters such as `versionId` or `response-content-type` have no effect. No visitor header reaches S3 either: a request to the origin names the bucket and the object key, plus a condition or a byte range that statica computes itself.

## Related pages

- [Troubleshooting](../guide/troubleshooting.md): from an error status to its cause.
