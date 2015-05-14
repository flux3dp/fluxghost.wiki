###  Websocket API: control

* Location `ws://localhost:8080/ws/control/[serial]`

連線到指定序號的印表機，請將 `[serial]` 替換為印表機序號
建立 WebSocket 連線後連線狀態會進入 Stage 1 狀態

#### Stage 1

在 Stage 1 為 fluxghost 正在嘗試與印表機建立連線此時會收到下列幾種文字訊息

* `connecting` 表示正在嘗試與印表機連線，此訊息會以 0.3~3 秒 頻率發送
* `connected` 已連線到印表機，進入 Stage 2 通訊規格
* `error XXX` 連線發生錯誤，其中 XXX 參考 [錯誤代碼表](https://github.com/flux3dp/fluxmonitor/wiki/ERROR-CODE)，此訊息傳送後連線將直接被切斷。

#### Stage 2

在 Stage 2 為命令介面，所有 front 端送出之請求皆有相對應之回應內容

##### 列舉機器上可用的檔案

> Send: `ls`
> 
> Recv:
> ```js
> // 傳回檔案清單 (json array)
> ["file1.gcode", "file2.gcode"]
> ```

##### 選擇機器上的檔案執行列印

> Send: `select FILE_NAME`
>
> Recv:
> * `ok` 成功
> * `error XXX` 錯誤，其中 XXX 參考 [錯誤代碼表](https://github.com/flux3dp/fluxmonitor/wiki/ERROR-CODE)

##### 上傳檔案執行列印

> Send: `upload [filesize]` [filesize] 為 gcode 內容檔案大小 (位元組) 例如 `upload 2048` 
> 
> Recv:
> * `continue` 可開始上傳檔案
> * `error XXX` 錯誤，其中 XXX 參考 [錯誤代碼表](https://github.com/flux3dp/fluxmonitor/wiki/ERROR-CODE)
>
> 在收到 `continue` 後請使用 binary 上傳檔案內容，上傳完成後收到 `ok`，每個訊息大小請 <= 4096 bytes
>
> 在上傳過程中如收到 `error XXX` 表示系統發生錯誤上傳被終止，其中 XXX 參考 [錯誤代碼表](https://github.com/flux3dp/fluxmonitor/wiki/ERROR-CODE)。

##### 開始列印

> Send: `start`
>
> Recv:
> * `go` 表示指令已被接受，進入 Stage 3 通訊規格
> * `error NO_GCODE` 表示沒有使用 `select` 或 `upload` 選擇檔案或上傳 gcode

#### Stage 3

在 Stage 3 fluxghost 會持續傳送將印表機狀態

> Send: 傳送 `pause`, `resume` 暫停或繼續列印，傳送 `abort` 會終止列印程序並且回到 Stage 2
>
> Recv:
> ```js
> // 定期更新機器狀態
> {
>    status: "running"
>    coordinate: [0.1, 0.2, 0.3], // [X, Y, Z]
>    extruder1_temp: 123.0 // 噴嘴1 溫度
>    fan1_speed: 123 // 風扇速度
> }
> ```
>
> 欄位說明:
> 
> 注意: 範例中列出之欄位在每次狀態更新時不一定會出現
> 
> * status: 機器狀態
> 
> > * `running` 列印中
> > * `pause` 暫停中
> > * `error_pause` 因為發生錯誤(使用者有能力修復的) 暫停列印
> > * `completed` 列印完成; 收到此訊息後連線階段會進入 Stage 2
> > * `aborted` 列印終止; 收到此訊息後連線階段會進入 Stage 2


#### Javascript Example

```js
ws = new WebSocket("ws://localhost:8080/ws/control/FFFFFFFFFFFFFFFFFFFFFFFFF");
ws.onmessage = function(v) { console.log(v.data);}
ws.onclose = function(v) { console.log("CONNECTION CLOSED, code=" + v.code +
    "; reason=" + v.reason); }

// After recive connected...
ws.send("ls")
```