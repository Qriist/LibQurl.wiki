# LibQurl

A full [libcurl](https://curl.se/) wrap for AHKv2.

Much work has been done to abstract away the need for a full understanding of curl's rather arcane architecture, while still allowing complete access to those inner workings when required.

## Quick Example

```ahk
curl := LibQurl()
curl.SetOpt("URL", "https://httpbin.org/get")
curl.Sync()
body := curl.GetLastBody()
```

That's the minimum viable transfer. See [Getting Started](https://github.com/Qriist/LibQurl/wiki/Getting-Started) for installation, SSL backend selection, and full setup.

## Highlights

- Full direct binding of libcurl. All known functions accessible.
- The vast majority of functionality wrapped with sensible defaults.
- Numerous simultaneous handles. Multi (Async) interface supported. All options remembered per-handle.
- Compressed transfers on by default.
- Download directly into RAM without touching disk.
- A unique "magic" hybrid mode: starts in memory, flushes to disk at a size threshold.
- Effortless POSTing from String, Integer, Object, Array, Map, Buffer, or FileObject.
- Effortless MIME form building with the same smart source handling.
- Manual WebSocket traffic and protocol-level raw data.
- Full [Aris](https://github.com/Descolada/Aris) support. **Recommended install method.**

## What's in This Wiki

- **Foundations** — installation, terminology, error model
- **Operations** — step-by-step guides grounded in working test cases
- **API Reference** — per-handle method reference with signatures and return values
