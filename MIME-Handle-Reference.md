The mime_handle manages multipart form encoding, allowing complex uploads where each field carries its own name, content, and type. This reference lists the core methods which operate on a `mime_handle` or `mime_part`, their primary function, and links to the official libcurl documentation.

## Lifecycle

| Method | Description | libcurl Reference |
|--------|-------------|-------------------|
| `MimeInit(easy_handle?)` | Creates a MIME handle associated with an easy handle. | [curl_mime_init](https://curl.se/libcurl/c/curl_mime_init.html) |
| `MimeCleanup(mime_handle?)` | Releases the MIME handle and all associated parts. | [curl_mime_free](https://curl.se/libcurl/c/curl_mime_free.html) |

## Part Management

| Method | Description | libcurl Reference |
|--------|-------------|-------------------|
| `MimeAddPart(mime_handle?)` | Initializes a new MIME part. | [curl_mime_addpart](https://curl.se/libcurl/c/curl_mime_addpart.html) |
| `AttachMimePart(partName, partContent, mime_handle?)` | Creates a part, assigns its name, auto-detects type, and attaches content. | [curl_mime_addpart](https://curl.se/libcurl/c/curl_mime_addpart.html) |
| `AttachMimeAsPart(partName, mime_to_embed, mime_handle?)` | Embeds an entire MIME handle as a nested part. | [curl_mime_subparts](https://curl.se/libcurl/c/curl_mime_subparts.html) |

## Part Configuration

| Method | Description | libcurl Reference |
|--------|-------------|-------------------|
| `MimePartName(mime_part, partName)` | Assigns the field name to a MIME part. | [curl_mime_name](https://curl.se/libcurl/c/curl_mime_name.html) |
| `MimePartData(mime_part, partContent)` | Attaches String, Object, Map, Buffer, or File content. | [curl_mime_data](https://curl.se/libcurl/c/curl_mime_data.html) |
| `MimePartType(mime_part, partContent?, override?)` | Sets or auto-detects the MIME type. | [curl_mime_type](https://curl.se/libcurl/c/curl_mime_type.html) |
| `MimePartEncoder(mime_part, encoding := "")` | Configures an encoder for the part. | [curl_mime_encoder](https://curl.se/libcurl/c/curl_mime_encoder.html) |
| `MimeTreatPartAsFile(mime_part, filename := "")` | Instructs the server to treat the part as a file. | [curl_mime_filename](https://curl.se/libcurl/c/curl_mime_filename.html) |
| `SetMimePartHeaders(mime_part, headersObject)` | Sets custom HTTP headers for a specific part. | [curl_mime_headers](https://curl.se/libcurl/c/curl_mime_headers.html) |

## Utility

| Method | Description | libcurl Reference |
|--------|-------------|-------------------|
| `GetMimeType(sourceData)` | Returns the detected MIME type for a given source. | — |

## Where to Go Next

- [Easy Handle Reference](https://github.com/Qriist/LibQurl/wiki/Easy%20Handle%20Reference) — single transfer lifecycle
- [URL Handle Reference](https://github.com/Qriist/LibQurl/wiki/URL%20Handle%20Reference) — structured URL component access
- [Utility Methods Reference](https://github.com/Qriist/LibQurl/wiki/Utility-Methods%20Reference) — standalone helper functions
