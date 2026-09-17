This page is for presenting actual working LibQurl code from around different projects I've used it in. 

These aren't intended to be stand alone tutorial examples. Rather, they demonstrate a spectrum of complex problems solved in various ways using the LibQurl interfaces.


## Early exit based on a Github repo's current version
<details>
  <summary>Code</summary>

```ahk
;determine the latest SQLite3MultipleCiphers source code
;this is done before creating the first cmd window to prevent flashes if there's nothing to do
useragent := "LibQurl/1.2.0 (probably)"
curl.SetOpt("USERAGENT", useragent)  ;github freaks out if you lack useragent
url := "https://api.github.com/repos/utelle/SQLite3MultipleCiphers/releases/latest"
curl.SetOpt("URL", url)
curl.Sync()
mcObj := JSON.Load(curl.GetLastBody())

currentMcVersion := mcObj["tag_name"]
currentMcName := mcObj["name"]
buildIni := A_ScriptDir "\build.ini"
savedMcVersion := IniRead(buildIni, "build", "savedMcVersion", 0)
savedSqlarVersion := IniRead(buildIni, "build", "savedSqlarVersion", 0)


If (currentMcVersion = savedMcVersion)
    && (currentMcVersion = savedSqlarVersion)
    ExitApp
```
</details>

## Navigating an OAuth2 flow
<details>
  <summary>Code</summary>

```ahk
;navigating Blizzard's OAuth2 nonsense
client := IniRead(A_ScriptDir "\auth\auth.ini","auth","Hearthstone_Client")
secret := IniRead(A_ScriptDir "\auth\auth.ini","auth","Hearthstone_Secret")
url := "https://oauth.battle.net/token"
curl.SetOpt("URL",url)
curl.SetOpt("USERNAME",client)
curl.SetOpt("PASSWORD",secret)
curl.SetHeaders(Map("Content-Type","application/x-www-form-urlencoded"))
curl.SetPost("grant_type=client_credentials")
curl.Sync()
auth := JSON.load(curl.GetLastBody())
```
</details>

## Deconflicting the system's access to a downloaded file
<details>
  <summary>Code</summary>

```ahk
If !FileExist(path) {
    ;acquire the zst
    console.log("Downloading " record["filename"] "  [" download_index "/" procArr.Length "]")
    url := domain "/" record["variant"] "/" record["filename"]
    curl.SetOpt("URL", url)
    curl.SetOpt("MAX_RECV_SPEED_LARGE", 8000000)
    curl.WriteToFile(path)

    curl.Sync()
    curl.GetLastBody("File").Close()    ;certutil complains
}
```
</details>

## Publishing a video on Facebook
<details>
  <summary>Code</summary>

```ahk
Api_Facebook_PublishVideoPost(page_id, page_access_token, video_init_obj, valMassObj) {
    this.log.add("Facebook: requesting video publish.")
    easy_handle := this.curl.EasyInit()
    url := intentUrl := "https://graph.facebook.com/v26.0/" page_id "/video_reels"
    this.curl.SetOpt("URL", url, easy_handle)

    ; Peep(video_init_obj)

    mime_handle := this.curl.MimeInit(easy_handle)
    this.curl.AttachMimePart("video_id", video_init_obj["video_id"], mime_handle)
    this.curl.AttachMimePart("upload_phase", "finish", mime_handle)
    this.curl.AttachMimePart("video_state", "PUBLISHED", mime_handle)
    this.curl.AttachMimePart("description", valMassObj["validMass"], mime_handle)
    this.curl.AttachMimePart("access_token", page_access_token, mime_handle)
    this.curl.Sync(easy_handle)

    httpCode := this.curl.GetLastStatus(easy_handle)
    responseHeaders := this.curl.GetLastHeaders(, easy_handle)
    responsePayload := this.curl.GetLastBody(, easy_handle)
    redirectUrl := this.curl.GetInfo("EFFECTIVE_URL", easy_handle)

    this.curl.MimeCleanup(mime_handle)
    this.curl.EasyCleanup(easy_handle)

    if httpCode != 200 {
        reason := "Facebook: failed to publish video."
        this.log.add(reason)
        valPostObj := this.valPost("fail", reason
            , intentUrl, intentHeaders ??= Null(), intentPayload ??= Null()
            , redirectUrl, httpCode, responseHeaders, responsePayload
            , retVal := Null())
        Peep(valPostObj)
        return valPostObj
    }

    ; jsonObj := Json.Load(responsePayload)
    retVal := video_init_obj["video_id"]

    valPostObj := this.valPost("pass", "OK"
        , intentUrl, intentHeaders ??= Null(), intentPayload ??= Null()
        , redirectUrl, httpCode, responseHeaders, responsePayload
        , retVal)
    ; Peep(valPostObj)
    return valPostObj
}
```
</details>