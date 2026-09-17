The WebSocket interface provides framed, protocol-level messaging over an established TCP/TLS connection. The `easy_handle` must be converted to WebSocket mode before any send or receive operations can occur.

### Official libcurl Reference
- [libcurl WebSocket API](https://curl.se/libcurl/c/libcurl-ws.html)

## Setup

| Method | Description | libcurl Reference |
|--------|-------------|-------------------|
| `WebSocketConvert(easy_handle?)` | Upgrades the handle to WebSocket mode, performing the handshake and configuring internal framing. | [curl_ws_send](https://curl.se/libcurl/c/curl_ws_send.html) |
| `SetWebSocketFrameSize(frame_size := 10 * 1024, easy_handle?)` | Configures the outgoing frame size limit (default 10 KB). | [curl_ws_send](https://curl.se/libcurl/c/curl_ws_send.html) |

## Transfer

| Method | Description | libcurl Reference |
|--------|-------------|-------------------|
| `WebSocketSend(content, flagArr := ["TEXT"], easy_handle?)` | Transmits a framed WebSocket message. Accepts String, Integer, Object, Array, Map, and Buffer. | [curl_ws_send](https://curl.se/libcurl/c/curl_ws_send.html) |
| `WebSocketReceive(easy_handle?)` | Reads incoming WebSocket frames. Internally handles the `CURL_WAITING_READY` state. | [curl_ws_recv](https://curl.se/libcurl/c/curl_ws_recv.html) |

## Where to Go Next

- [Easy Handle Reference](https://github.com/Qriist/LibQurl/wiki/Easy%20Handle%20Reference) — single transfer lifecycle
- [Raw Send and Receive](https://github.com/Qriist/LibQurl/wiki/Raw%20Send%20and%20Receive) — unframed protocol-level data exchange
- [Debug and Diagnostics](https://github.com/Qriist/LibQurl/wiki/Debug%20and%20Diagnostics) — tracing and logging network activity
