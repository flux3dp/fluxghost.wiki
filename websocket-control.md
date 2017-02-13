##  Websocket API: control

* Location `ws://localhost:8080/ws/control/[uuid]`

連線到指定序號的印表機，請將 `[serial]` 替換為印表機序號
建立 WebSocket 連線後連線狀態會進入 Stage 1 狀態

### 連線階段

#### Stage 1: Exchange RSA Key and connecting

After websocket connected, send your `RSA private key (PEM format)` to server.

Then server side will response connecting status period.

Connecting status message contains:

* status: "connecting"|"connected"|"error"
* stage: "discover"|"connecting"

When status is
* `connecting`: Server side is tring connecting.
* `connected`: Connected, go to stage 2.
* `error`: Connecting error, please check `error` attribute for details. Websocket will disconnect ditrctly.
[錯誤代碼表](https://github.com/flux3dp/fluxmonitor/wiki/ERROR-CODE)

#### Stage 2: Manage Device

At stage 2, all command is send via text and response will always be a JSON string. Please ignore and log all invailed JSON string.

Here is some example of protocol

##### Command and response

Each command will get a response status="ok" or status="error".

所有的指令以 status=ok 或 status=error 為結束，如果 status 為其他內容請參考指令處理訊息

* RECV `{"status": "ok", ... }` 成功、 `...` 內容為執行結果附帶內容
* RECV `{"status": "error", "error": "MASTER_ERROR", "symbol": ["MASTER_ERROR", "SLAVE_ERROR"], "pyerr": "<DEBUG INFORMATION>"}`

* Example

> SEND `file ls /SD/folder1`
> RECV `{status: "ok", path: "/SD/folder1", files: [], directories: []}`

> SEND `file ls /SD/you_can_not_see_me`
> RECV `{status: "error", error: "NOT_EXIST", "symbol": ["NOT_EXIST"]}`

錯誤內容請參考 [錯誤代碼表](https://github.com/flux3dp/fluxmonitor/wiki/ERROR-CODE)

#### 指令處理訊息

##### 準備傳送二進位內容

* RECV `{"status": "binary", "metatype": "[metatype]", "size": [filesize]}`
> 然後接收到符合 size 長度的二進位 binary 訊息

##### 可以傳送二進位內容

* RECV `{"status": "continue"}` 當狀態為 continue 時開始傳送二進位資料

上傳中 Server 端定時傳送進度訊息 status=uploading

* `{"status": "uploading", "sent": [size], "amount": [amount]}`

注意： amount 欄位是為了對應上傳 g-code 時會自動由 server 端轉檔後上傳至裝置。由於轉檔後檔案大小會發生變化，amount 欄位專指處理後實際上傳至裝置的大小，此欄位為非必要欄位。

##### 處理過程提示

* RECV `{"status": "operating", "stage": ["master_catalog", "sub_catalog"], ... }`

當機器在進行操作 (更新韌體、進退料... etc.) 用來提示前端目前機器操作狀態。 stage 為一個陣列的字串元素由各指令自行定義。 `...` 為當狀態有額外描述資訊的動態資訊 (如噴頭溫度) 由各指令自行定義。

##### 除錯訊息

* RECV `{"status": "debug", ... }`

### 工作環境

所有連線連入後會進入一般工作狀態 (CommandTask)，當欲使用 Maintain/Scan 等功能時將切換到其他工作環境，請參閱各指令詳細說明。

***

### CommandTask

#### 檔案操作 `file`

##### 列舉檔案 `file ls`

1. Command `ls [路徑]`
2. Returns
  * `path`: list path
  * `files`: A list of filename strings
  * `directories`: A list of folders

##### 建立資料夾 `file mkdir`

1. Command `file mkdir [路徑]`
2. Return params
  * `cmd`: Always be "mkdir"
  * `path`: The path query for

##### 刪除資料夾 `file rmdir`

1. Command `file rmdir [路徑]`
2. Return params
 * `cmd`: Always be "rmdir"
 * `path`: The path query for

##### 刪除檔案 `file rmfile`

1. Command `file rmfile [路徑]`
2. Return params
 * `cmd`: Always be "rmdir"
 * `path`: The path query for

##### 刪除檔案 `file rmfile`

1. Command `file rmfile [路徑]`
2. Return params
 * `cmd`: Always be "rmfile"
 * `path`: The path query for

##### 下載檔案 `file download`

1. Command `file download [路徑]`
2. Receiving binary
  * A binary message contains file


##### 取得檔案內容 `file fileinfo`

1. Command `file fileinfo [路徑]`
2. Receiving binary
  * A binary message of image previews. 注意: 影像數量可能為 0 ~ n 張。
3. Return params
  * params will contain all file metainformation

##### 取得檔案MD5 `file md5`

1. Command `file md5 [路徑]`
2. Return params
  * `cmd` Always be "md5"
  * `md5` Hash data in hex
  * `file` The path query for

##### 上傳檔案 `upload`

1. Command `upload [mimetype] [filesize] [target]`
    * `[mimetype]` 檔案類型，如果 [target] 有值時副檔名必須一致，如果上傳gcode會轉成fcode
    * `[filesize]` 檔案大小 (位元組)
    * `[target]` 上傳路徑，'#' 表示放在暫存空間
2. Uploading binary
    * File contents which size match with `[filesize]`

#### 機器工作相關操作

##### 選擇機器上的檔案執行列印

1. Command `play select [FILE_NAME]`

##### 開始工作 `play start`

1. Command `play start`

##### 取得正在執行工作資訊 `play info`

說明：先送 json 格式 metadata, 再送影像，當影像都送完後傳回 ok

1. Command `play info`
2. Operating
  * `stage` ["PLAYINFO"]
  * `metadata` 正在列印的 f-code 的所有 metadata 資料

<div style="color: red;">注意此處舊規格為</div>

* `{"status": "playinfo", ..medadata..}`

3. Receiving binary
  * A binary message of image previews. 注意: 影像數量可能為 0 ~ n 張。

##### 取得工作狀態 `play report`

1. Command `play report`
2. Return Parameter
  * `cmd`: Always be `play report`
  * `status`: status of the device, mainly `ok`
  * `st_id`: Device status id (int, please use this as device main status)
  * `st_label`: Device status label (string, not for actual status dicision making)
  * `error`: array of strings, main error, sub error, error code respectively
  * `module`: Toolhead module
  * `tt`: A list of heater target temperature
  * `rt`: A list of heater real temperature
  * `prog`: Task progress from 0.0 to 1.0

##### Example

```
{
    "status": "ok",
    "cmd": "play report",
    "device_status": {
        "error": [
            "HEAD_ERROR",
            "HEAD_OFFLINE"
        ],
        "st_id": 48,
        "pos": {
            "X": NaN,
            "Y": NaN,
            "Z": NaN
        },
        "prog": 0.0,
        "traveled": 0.0,
        "module": "N/A",
        "st_label": "WAITING_HEAD"
    }
}
```

##### 等待機器至工作狀態 `wait_status`

說明：`[status]` 可以是數字 st_id 或是下列字串: "idle", "running", "paused", "completed", "aborted"

1. Command `wait_status [status]`

##### 暫停工作

1. Command `play pause`

##### 繼續工作

1. Command `play resume`

##### 取消工作

1. Command `play abort`

##### 結束工作

1. Command `play quit`

#### 機器佔用操作

##### 機器維護

進入 MaintainTask 請參閱 MaintainTask 指令清單

1. Command `task maintain`
2. Return params
  * `task`: Always be `maintain`

##### 3D掃描

進入 ScanTask 請參閱 ScanTask 指令清單

1. Command `task scan`
2. Return params
  * `task`: Always be `scan`

#### 機器設定 `config`

設定項目與值

* correction: "A" "H" "N"
* head_error_level: (數字)
* filament_detect: "Y" "N"

##### 設定 `config set [key] [value]`

1. Command `config set [key] [value]`
2. Return params
  * `cmd`: Always be "set"
  * `key`: [key]

##### 取得 `config get [key]`

1. Command `config get [key]`
2. Return params
  * `cmd`: Always be "get"
  * `key`: [key]
  * `value`: Value of setting

##### 刪除

1. Command `config del [key]`
2. Return params
  * `cmd`: Always be "del"
  * `key`: [key]

#### 其他

##### 踢掉佔用機器連線 `kick`

1. Command `kick`
2. Return params
  * `cmd`: Always be "kick"

##### 更新機器 `update_fw`

1. Command `update_fw binary/flux-firmware [filesize]`
2. Uploading binary
  * File contents which size match with `[filesize]`

注意：指令完成並收到 ok 之後機器會進入重新啟動程序，連線將會被中斷。

***

### MaintainTask

##### 回家

1. Command `home`
2. Operating
  * stage ["HOME"]

##### 噴頭基本資料

1. Command `maintain headinfo`
2. Return params
  * `cmd`: Always be "headinfo"
  * Other fields from toolhead

##### 噴頭狀態

1. Command `maintain headstatus`
2. Return params
  * `cmd`: Always be "headinfo"
  * Other fields from toolhead
    * module: 噴頭模組
    * tt: 擠出機目標溫度
    * rt: 擠出機實際溫度

##### 高度校正

1. Command `maintain zprobe`
2. Operating
  * `stage` ["ZPROBE"]
3. Return params
  * `data`: Zprobe error

##### 水平校正

1. Command `maintain calibrating`
2. Operating
  * `stage` ["CALIBRATING"]
  * `pos` 0 or 1 (0=Point 1, 1=Point 2)
3. Return params
  * `data` points of zprobe value
  * `error` = (max value) - (min value)

##### 進料

1. Command `maintain load_filament [index] [temperature]`
  * `[index]` Head index, should always be 0 right now
2. Operating
  * `stage` ["HEATING"]
  * `temperature` Temperature of heater right now
3. Operating
  * `stage` ["FILAMENT", "LOADING"] or ["FILAMENT", "WAITING"] If filament detect is enabled and filament is not detected, waitting will get, otherwise always get loading

##### 退料

1. Command `maintain unload_filament [index] [temperature]`
  * `[index]` Head index, should always be 0 right now
2. Operating
  * `stage` ["HEATING"]
  * `temperature` Temperature of heater right now
3. Operating
  * `stage` ["FILAMENT", "UNLOADING"] Note: This stage maybe ignored

##### 更新噴頭韌體

1. Command `maintain update_hbfw binary/fireware [filesize]`
2. Uploading binary
  * File contents which size match with `[filesize]`
3. Operating
  * `stage` ["UPDATE_THFW", "INIT"]
4. Operating
  * `stage` ["UPDATE_THFW", "RTG"]
5. Operating
  * `stage` ["UPDATE_THFW", "WRITE"]
  * `written`: Number of bytes writeen

<div style="color: red;">注意此處舊規格為</div>

> Recv: {"status": "update_hbfw", "stage": "INIT"}
>
> Recv: {"status": "update_hbfw", "stage": "INIT"}
>
> Recv: {"status": "update_hbfw", "stage": "RTG"}
>
> Recv: {"status": "update_hbfw", "stage": "WRITE", written: 1}
>
> Recv: {"status": "update_hbfw", "stage": "WRITE", written: 123}
>
> Recv: {"status": "ok"}

***

### ScanTask

##### `backward`
##### `forward`
##### `oneshot`
##### `scanimages`

##### `task quit`

離開 Scan Task

> Send: `task quit`
> Recv: {"status": "ok", "task": ""}

# Changling filament during print pause



### Start Operation

`play toolhead operation`

```
{
    "status": "ok",
    "cmd": "play toolhead operation"
}
```



### End Operation

`play toolhead standby`

```
{
    "status": "ok",
    "cmd": "play toolhead standby"
}
```



### Load Filament

`play load_filament 0`

```
{
    "status": "ok",
    "cmd": "play load_filament 0"
}
```



`play press_button` when load filament is done

```
{
    "status": "ok",
    "cmd": "play press_button"
}
```





### Unload FIlament

`play unload_filament 0` 

```
{
    "status": "ok",
    "cmd": "play unload_filament 0"
}
```




