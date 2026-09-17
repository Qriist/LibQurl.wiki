The multi_handle manages a pool of easy_handles for concurrent, non-blocking transfers. This reference lists the core methods which operate on a multi_handle, their primary function, and links to the official libcurl documentation.

### Official libcurl Reference
- [libcurl Multi Interface](https://curl.se/libcurl/c/libcurl-multi.html)
- [libcurl Multi SetOpt Options](https://curl.se/libcurl/c/multi_setopt_options.html)

## Lifecycle

| Method | Description | libcurl Reference |
|--------|-------------|-------------------|
| `MultiInit()` | Creates a new multi handle pool. | [curl_multi_init](https://curl.se/libcurl/c/curl_multi_init.html) |
| `MultiCleanup(multi_handle?)` | Releases the multi handle and all associated easy handles. | [curl_multi_cleanup](https://curl.se/libcurl/c/curl_multi_cleanup.html) |

## Pool Management

| Method | Description | libcurl Reference |
|--------|-------------|-------------------|
| `AddEasyToMulti(easy_handle?, multi_handle?)` | Links a single easy handle to the multi pool. | [curl_multi_add_handle](https://curl.se/libcurl/c/curl_multi_add_handle.html) |
| `RemoveEasyFromMulti(easy_handle?, multi_handle?)` | Disassociates an easy handle from the multi pool. | [curl_multi_remove_handle](https://curl.se/libcurl/c/curl_multi_remove_handle.html) |
| `ReadyAsync(inEasyHandles?, multi_handle?)` | Adds one or more easy handles to the pool for async transfer. | [curl_multi_add_handle](https://curl.se/libcurl/c/curl_multi_add_handle.html) |
| `SwapMultiPools(easyHandleArr, oldMultiHandle, newMultiHandle)` | Transfers easy handles between two multi pools. | — |
| `MultiGetHandles(multi_handle?)` | Lists all easy handles currently in the pool. | [curl_multi_get_handles](https://curl.se/libcurl/c/curl_multi_get_handles.html) |

## Transfer

| Method | Description | libcurl Reference |
|--------|-------------|-------------------|
| `Async(multi_handle?)` | Performs one pass of the transfer cycle for all pooled handles. | [curl_multi_perform](https://curl.se/libcurl/c/curl_multi_perform.html) |

## Configuration

| Method | Description | libcurl Reference |
|--------|-------------|-------------------|
| `MultiSetOpt(option, parameter, multi_handle?)` | Sets a pool-level option (e.g., connection limits). | [curl_multi_setopt](https://curl.se/libcurl/c/curl_multi_setopt.html) |
| `MultiGetOpt(option, multi_handle?)` | Retrieves the current value of a pool-level option. | — |

## Retrieval & Diagnostics

| Method | Description | libcurl Reference |
|--------|-------------|-------------------|
| `MultiInfoRead(multi_handle?)` | Reads completed transfer details from the pool's message queue. | [curl_multi_info_read](https://curl.se/libcurl/c/curl_multi_info_read.html) |
| `GetMultiInfo(multi_handle?)` | Returns pool state metrics (running, pending, done, etc.). | [curl_multi_get_offt](https://curl.se/libcurl/c/curl_multi_get_offt.html) |
| `GetMultiErrorString(errornum)` | Resolves a multi-specific error code to its string description. | [curl_multi_strerror](https://curl.se/libcurl/c/curl_multi_strerror.html) |

## Where to Go Next

- [Easy Handle Reference](https://github.com/Qriist/LibQurl/wiki/Easy%20Handle%20Reference) — single transfer lifecycle
- [Share Handle Reference](https://github.com/Qriist/LibQurl/wiki/Share%20Handle%20Reference) — cross-handle state sharing
- [Utility Methods Reference](https://github.com/Qriist/LibQurl/wiki/Utility-Methods%20Reference) — standalone helper functions
