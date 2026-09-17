> Note: LibQurl exposes the full libcurl option set, including FTP, SFTP, SMTP, POP3, IMAP, and custom protocols. While the examples in this wiki focus on HTTP/HTTPS for sake of simple familiarity, you're able to use LibQurl in virtually any network-related AHKv2 project.

## Prerequisites

- AutoHotkey v2.1-alpha.9 or later
- [Aris](https://github.com/Descolada/Aris) or a manual DLL setup

## Installation

### Aris (Recommended)

Aris handles the library and its DLL dependencies in one step, provided you open a cmd window from your project's root directory:

```cmd
Aris i Qriist/LibQurl
```

That's it. DLLs are resolved automatically. No manual path configuration needed.

### Manual

If you're not using Aris, place the provided libcurl binaries (or your own copy of `libcurl.dll`) somewhere on your system, then pass the path to LibQurl():

```ahk
#Include <LibQurl>
curl := LibQurl("C:\path\to\libcurl.dll")
```

## SSL Backend Selection

`LibQurl()` accepts an optional preferred SSL backend as its second parameter. The default is **WolfSSL**.

If the requested backend is not available in your libcurl build, LibQurl walks a fallback chain:

> WolfSSL → LibreSSL (OpenSSL) → Schannel → mbedTLS → GnuTLS → curl's compiled default

The actual selection is verified by parsing the active SSL string from `curl_version_info`. You can inspect both at any time:

```ahk
curl := LibQurl(, "OpenSSL")
MsgBox curl.availableSSLproviders   ; what's compiled into this libcurl build
MsgBox curl.selectedSSLprovider     ; what actually got selected
```

If libcurl was built without SSL support, `selectedSSLprovider` will contain a diagnostic message instead of a backend name.

## Your First Transfer

The four-line happy path is on the [Home](https://github.com/Qriist/LibQurl/wiki/Home) page. This is all you need for a basic GET:

```ahk
curl := LibQurl()
curl.SetOpt("URL", "https://httpbin.org/get")
curl.Sync()
body := curl.GetLastBody()
```

No explicit handle creation, no callback setup, no write-target configuration. The default easy handle is established by `LibQurl()`. The default download mode is Magic (in-memory up to 50 MB, then disk). Compressed transfers are enabled.

## Where to Go Next

- [Download Modes](https://github.com/Qriist/LibQurl/wiki/Download-Modes) — Memory, File, and Magic in detail
- [Setting and Listing Options](https://github.com/Qriist/LibQurl/wiki/Setting-and-Listing-Options) — the full option API
- [POST and Upload](https://github.com/Qriist/LibQurl/wiki/POST-and-Upload) — sending data
- [Terminology and Conventions](https://github.com/Qriist/LibQurl/wiki/Terminology-and-Conventions) — naming, handle model, and other conventions
