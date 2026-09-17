The `share_handle` allows multiple `easy_handle`s to share state (cookies, DNS cache, SSL sessions) through a common pool. This reference lists the core methods which operate on a `share_handle`, their primary function, and links to the official libcurl documentation.

### Official libcurl Reference
- [libcurl Share Interface](https://curl.se/libcurl/c/libcurl-share.html)

## Lifecycle

| Method | Description | libcurl Reference |
|--------|-------------|-------------------|
| `ShareInit()` | Creates a new share handle. | [curl_share_init](https://curl.se/libcurl/c/curl_share_init.html) |
| `ShareCleanup(share_handle?)` | Releases the share handle. Easy handles remain usable but lose shared state. | [curl_share_cleanup](https://curl.se/libcurl/c/curl_share_cleanup.html) |

## Association

| Method | Description | libcurl Reference |
|--------|-------------|-------------------|
| `AddEasyToShare(easy_handle?, share_handle?)` | Links an easy handle to the share pool. | [curl_easy_setopt](https://curl.se/libcurl/c/curl_easy_setopt.html) |
| `RemoveEasyFromShare(easy_handle?, share_handle?)` | Disassociates an easy handle from the share pool. | [curl_easy_setopt](https://curl.se/libcurl/c/curl_easy_setopt.html) |

## Configuration

| Method | Description | libcurl Reference |
|--------|-------------|-------------------|
| `ShareSetOpt(option, parameter, share_handle?)` | Configures what data type is shared (e.g., `COOKIE`, `SSL_SESSION`). | [curl_share_setopt](https://curl.se/libcurl/c/curl_share_setopt.html) |
| `ShareGetOpt(option, share_handle?)` | Retrieves the current value of a share option. | — |

## Diagnostics

| Method | Description | libcurl Reference |
|--------|-------------|-------------------|
| `GetShareErrorString(incomingValue)` | Resolves a share-specific error code to its string description. | [curl_share_strerror](https://curl.se/libcurl/c/curl_share_strerror.html) |

## Where to Go Next

- [Easy Handle Reference](https://github.com/Qriist/LibQurl/wiki/Easy%20Handle%20Reference) — single transfer lifecycle
- [Multi Handle Reference](https://github.com/Qriist/LibQurl/wiki/Multi%20Handle%20Reference) — concurrent transfer pool management
- [Utility Methods Reference](https://github.com/Qriist/LibQurl/wiki/Utility-Methods%20Reference) — standalone helper functions
