The `url_handle` provides structured access to individual components of a URL without manual string building or encoding. This reference lists the core methods which operate on a `url_handle`, their primary function, and links to the official libcurl documentation.

### Official libcurl Reference
- [libcurl URL API](https://curl.se/libcurl/c/libcurl-url.html)

## Lifecycle

| Method | Description | libcurl Reference |
|--------|-------------|-------------------|
| `UrlInit()` | Creates a new URL handle. | [curl_url](https://curl.se/libcurl/c/curl_url.html) |
| `UrlCleanup(url_handle?)` | Releases the URL handle. | [curl_url_cleanup](https://curl.se/libcurl/c/curl_url_cleanup.html) |
| `DupeUrl(url_handle?)` | Creates a copy of an existing URL handle. | [curl_url_dup](https://curl.se/libcurl/c/curl_url_dup.html) |

## Part Manipulation

| Method | Description | libcurl Reference |
|--------|-------------|-------------------|
| `UrlSet(part, content, flags := [], url_handle?)` | Writes a value to a named URL part. | [curl_url_set](https://curl.se/libcurl/c/curl_url_set.html) |
| `UrlGet(part, flags := [], url_handle?)` | Reads a named URL part back as a string. | [curl_url_get](https://curl.se/libcurl/c/curl_url_get.html) |

## Configuration

| Method | Description | libcurl Reference |
|--------|-------------|-------------------|
| `UrlPartReturnsNull(behavior := true, url_handle?)` | Controls whether unset parts return `Null()` or an empty string. | — |

## Diagnostics

| Method | Description | libcurl Reference |
|--------|-------------|-------------------|
| `GetUrlErrorString(incomingValue)` | Resolves a URL-specific error code to its string description. | [curl_url_strerror](https://curl.se/libcurl/c/curl_url_strerror.html) |

## Where to Go Next

- [Easy Handle Reference](https://github.com/Qriist/LibQurl/wiki/Easy%20Handle%20Reference) — single transfer lifecycle
- [MIME Handle Reference](https://github.com/Qriist/LibQurl/wiki/MIME%20Handle%20Reference) — multipart form encoding
- [Utility Methods Reference](https://github.com/Qriist/LibQurl/wiki/Utility-Methods%20Reference) — standalone helper functions
