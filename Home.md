# LibQurl

The guiding principle of LibQurl is to abstract away nearly of the lifetime management minutiae that the average AHKv2 user would find frustrating about [libcurl](https://curl.se/). 

However, abstracted does not mean absent. There are an immense number of ways to productively use libcurl for network transactions. The supplied defaults are therefore intended to be sane without becoming restrictive. This is permeated throughout all areas of the class, including down to which parameters are optional in which method signatures.

## Quick Example

This is the minimum viable transfer:

```ahk
curl := LibQurl()
curl.SetOpt("URL", "https://httpbin.org/get")
curl.Sync()
body := curl.GetLastBody()
```

See [Getting Started](https://github.com/Qriist/LibQurl/wiki/Getting-Started) for installation, SSL backend selection, and full setup.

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
