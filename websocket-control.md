##  Websocket API: control

* Location `ws://localhost:8080/ws/control/[uuid]`

連線到指定序號的印表機，請將 `[serial]` 替換為印表機序號
建立 WebSocket 連線後連線狀態會進入 Stage 1 狀態

### 連現階段

#### Stage 1

在連線建立後，用戶端送出一個完整的 websocket text message 內容為使用者的 RSA Private Key，送出後

fluxghost 會開始嘗試與印表機建立連線，此時會收到下列訊息

> `'{"status": "connecting", "stage": "discover"}'`

* status 為 `connecting`: 表示正在嘗試與印表機連線，此訊息會以 0.3~3 秒 頻率發送
* status 為 `connected`: 已連線到印表機，進入 Stage 2 通訊規格
* status 為 `error`: 連線發生錯誤，參考 error 欄位 [錯誤代碼表](https://github.com/flux3dp/fluxmonitor/wiki/ERROR-CODE)，此訊息傳送後連線將直接被切斷。

#### Stage 2

在 Stage 2 為命令介面，所有 front 端送出之請求皆有相對應之回應內容

### 制式訊息回覆格式

#### 指令完成訊息

所有的指令以 status=ok 或 status=error 為結束，如果 status 為其他內容請參考指令處理訊息

> * `{"status": "ok", ... }` 成功、 `...` 內容為執行結果附帶內容
> * `{"status": "error", "error": "MASTER_ERROR", "symbol": ["MASTER_ERROR", "SLAVE_ERROR"], "pyerr": "<DEBUG INFORMATION>"}`

> 錯誤內容請參考 [錯誤代碼表](https://github.com/flux3dp/fluxmonitor/wiki/ERROR-CODE)

#### 指令處理訊息

##### 準備傳送二進位內容

* status=binary

> RECV `{"status": "binary", "metatype": "[metatype]", "size": [filesize]}`
> 然後接收到符合 size 長度的二進位 binary 訊息

##### 可以傳送二進位內容

* status=continue

> RECV `{"status": "continue"}` 當狀態為 continue 時開始傳送二進位資料
> 上傳中 Server 端定時傳送進度訊息 status=uploading
> * `{"status": "uploading", "sent": [size], "amount": [amount]}`
> 注意： amount 欄位是為了對應上傳 g-code 時會自動由 server 端轉檔後上傳至裝置。由於轉檔後檔案大小會發生變化，amount 欄位專指處理後實際上傳至裝置的大小，此欄位為非必要欄位。

##### 除錯訊息

* status=debug

### 工作環境

所有連線連入後會進入一般工作狀態 (CommandTask)，當欲使用 Maintain/Scan 等功能時將切換到其他工作環境，請參閱各指令詳細說明。

***

### CommandTask

#### 檔案操作 `file`

##### 列舉檔案 `file ls`

> Send: `ls [路徑]`
> 
> Recv:
> ```js
> {"status": "ok", "path": "[路徑]", "files": ["file1.gcode", "file2.gcode"], "directories": ["dir1", "dir2"]}
> ```

##### 建立資料夾 `file mkdir`

> Send: `file mkdir [路徑]`
> 
> Recv:
> ```js
> {"status": "ok", "cmd": "mkdir", "path": "[路徑]"}
> ```

##### 刪除資料夾 `file rmdir`

> Send: `file rmdir [路徑]`
> 
> Recv:
> ```js
> {"status": "ok", "cmd": "rmdir", "path": "[路徑]"}
> ```

##### 刪除檔案 `file rmfile`

> Send: `file rmfile [路徑]`
> 
> Recv:
> ```js
> {"status": "ok", "cmd": "rmfile", "path": "[路徑]"}
> ```

##### 刪除檔案 `file rmfile`

> Send: `file rmfile [路徑]`
> 
> Recv:
> ```js
> {"status": "ok", "cmd": "rmfile", "path": "[路徑]"}
> ```

##### 下載檔案 `file download`

> Send: `file download [路徑]`
> 
> Recv:
> ```js
> {"status": "ok", "size": [file length]}
> [binary data]
> ```

##### 取得檔案內容 `file fileinfo`

說明：如果檔案資訊包含影像時會先傳回 "statue": "binary" 的訊息表示先接收二進位資料，再傳回 JSON 訊息包含 fcode 的所有 metadata

注意：影像數量可能為 0 ~ n，當沒有圖片時將直接收到 JSON 訊息，如果超過一張時將會反覆收到 "statue": "binary" 訊息與 binary data

> Send: `file fileinfo [路徑]`
> 
> Recv:
> ```js
> {"status": "binary", "mimetype": "image/png", "size": 100}
> [binary data]
> {"status": "binary", "mimetype": "image/png", "size": 101}
> [binary data]
> {"status": "ok", "file_metadata1": "value1", "file_metadata2": "value2", ...}
> ```

##### 取得檔案MD5 `file md5`

> Send: `file md5 [路徑]`
> 
> Recv:
> ```js
> {"status": "ok", "cmd": "md5", "md5": "...hash...", "file": "[路徑]"}
> ```

##### 上傳檔案 `upload`

* [mimetype] 為檔案類型，如果[target]有值時副檔名必須一致，如果上傳gcode會轉成fcode
* [filesize] 為檔案大小 (位元組)
* [target] 為上傳路徑，可省略或為 '#' (與省略同意)

> Send: `upload text/gcode 123 SD/mygcode.gcode`
> 
> Recv:
> * `{"status": "continue"}` 可開始上傳檔案
> * `error XXX` 錯誤，其中 XXX 參考 [錯誤代碼表](https://github.com/flux3dp/fluxmonitor/wiki/ERROR-CODE)
>
> 上傳過程中會持續收到上傳進度
> * `{"status": "uploading", "sent": [size]}`
>
> 在上傳過程中如收到 `error XXX` 表示系統發生錯誤上傳被終止，其中 XXX 參考 [錯誤代碼表](https://github.com/flux3dp/fluxmonitor/wiki/ERROR-CODE)。
> 
> {"status": "ok"}


#### 機器工作 `play`

##### 選擇機器上的檔案執行列印 `play select`

> Send: `play select [FILE_NAME]`
>
> Recv: {"status": "ok", "task": "[FILE_NAME"}

##### 開始工作 `play start`

當機器狀態為 IDLE 時機器狀態將轉為 INIT

> Send: `play start`
> Recv: {"status": "ok"}

##### 取得正在執行工作資訊 `play info`

說明：先送 json 格式 metadata, 再送影像，當影像都送完後傳回 ok

> Send: `play info`
> 
> Recv:
> ```js
> {"status": "playinfo", ..medadata..}
> {"status": "binary", "mimetype": "image/png", "size": 101}
> [binary data]
> {"status": "binary", "mimetype": "image/png", "size": 101}
> [binary data]
> ...
> {"status": "ok"}


##### 取得工作狀態 `play report`

> Send: `play report`
>
> Recv:
> 基本欄位：
> {"status": "ok", "cmd": "report", "st_id": 0, "st_label": "IDLE"}
> 擴增欄位：
> {"module": "EXTRUDER", "tt": [123.2], "rt": [21], "prog": 0.123}

* module: 噴頭模組
* tt: 擠出機目標溫度
* rt: 擠出機實際溫度
* prog: 進度 (form 0 to 1)

##### 暫停工作 `play pause`

當機器狀態為 STARTING/RUNNING 時機器狀態將轉為 PAUSED

> Send: `play start`
> Recv: {"status": "ok"}

##### 繼續工作 `play resume`

當機器狀態為 PAUSED 時機器狀態將轉為 RUNNING/STARTTING

> Send: `play resume`
> Recv: {"status": "ok"}

##### 取消工作 `play abort`

強制取消工作，當機器狀態不為 COMPLETED 時機器狀態將直接轉為 ABORTED (128)

> Send: `play abort`
> Recv: {"status": "ok"}

##### 結束工作 `play quit`

機器狀態將從 COMPLETED/ABORTED 轉變為 IDLE

> Send: `play quit`
> Recv: {"status": "ok"}

#### 其他工作 `task`

##### 機器維護 `task maintain`

進入 MaintainTask 請參閱 MaintainTask 指令清單

> Send: `task maintain`
> Recv: {"status": "ok", "task": "maintain"}

##### 3D掃描 `task scan`

進入 ScanTask 請參閱 ScanTask 指令清單

> Send: `task scan`
> Recv: {"status": "ok", "task": "scan"}

#### 機器設定 `config`

設定項目與值

* correction: "A" "H" "N"
* head_error_level: (數字)
* filament_detect: "Y" "N"

##### 設定 `config set [key] [value]`

> Recv: {"status": "ok", "cmd": "set", "key": "[key]"}

##### 取得 `config get [key]`

> Recv: {"status": "ok", "cmd": "set", "key": "[key]", "value": "[value]"}

##### 刪除 `config def [key]`

> Recv: {"status": "ok", "cmd": "set", "key": "[key]"}


#### 其他

##### 踢掉佔用機器連線 `kick`

> Send: `kick`
> Recv: {"status": "ok", "cmd": "kick"}

##### 更新機器 `update_fw`

> Send: `update_fw binary/flux-firmware 123`

說明 欄位定義與回應與上傳檔案相同


***

### MaintainTask

##### 回家 `home`

> Send: `maintain home`
> Recv: {"status": "ok"}

##### `headinfo`

> Send: `maintain headinfo`
> Recv:
> 基本訊息
> {"status": "ok", "cmd": "headinfo", ...}
> 擴充訊息
> * module: 噴頭模組
> * tt: 擠出機目標溫度
> * rt: 擠出機實際溫度

##### `zprobe`
##### `calibrating`
##### `load_filament`
##### `unload_filament`

##### `update_hbfw` 更新噴頭韌體 (需進 maintain mode)

> Send: `maintain update_hbfw binary/fireware 123`
>
> Recv: {"status": "continue"}
>
> Send: [binary]
>
> Recv: {"status": "uploading", "sent": 1}
>
> Send: [binary]
>
> Recv: {"status": "uploading", "sent": 123}
>
> Send: [binary]
>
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


##### `task quit`

離開 Maintain Task

> Send: `task quit`
> Recv: {"status": "ok", "task": ""}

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

