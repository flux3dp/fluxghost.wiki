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

##### 常用回覆訊息格式

###### 一般工作完成訊息

> * `{"status": "ok"}` 成功
> * `error XXX` 錯誤，其中 XXX 參考 [錯誤代碼表](https://github.com/flux3dp/fluxmonitor/wiki/ERROR-CODE)

###### 二進位檔案訊息

> 當機器傳回二進位資料時會先接收到 `{"status": "binary", "metatype": "[metatype]", "size": [filesize]}`
> 然後接收到符合 size 長度的二進位 binary 訊息

##### CommandTask

###### `ls`

* 列舉檔案

> Send: `ls [路徑]`
> 
> Recv:
> ```js
> {"status": "ok", "files": ["file1.gcode", "file2.gcode"], "directories": ["dir1", "dir2"]}
> ```

###### `select`

* 選擇機器上的檔案執行列印

> Send: `select FILE_NAME`
>
> Recv: 一般工作完成訊息

###### `fileinfo`

* 取得檔案資訊

> Send: `fileinfo FILE_NAME`
>
> Recv: 如果檔案訊息包含影像時會先傳送 二進位檔案訊息
> 然後傳送 {"status": "ok", ... } 後面包含檔案的 metadata 訊息


###### `upload`

* 上傳檔案執行列印

> Send: `upload [mimetype] [filesize] [target] [convert]`  
[mimetype] 為檔案類型, [filesize] 為檔案大小 (位元組), [target] 為上傳檔案路徑  
> [target] 可省略，或為 # 字號時表示只上傳檔案到列印暫存空間 (使用 start 開始列印)  
> [convert] 可省略，設為1 則會將上傳的內容視為gcode，轉換為fcode  
> 範例: `upload text/gcode 123 SD/mygcode.gcode`  
> 範例: `upload text/gcode 123 SD/mygcode.gcode # 1`
> 
> Recv:
> * `{"status": "continue"}` 可開始上傳檔案
> * `error XXX` 錯誤，其中 XXX 參考 [錯誤代碼表](https://github.com/flux3dp/fluxmonitor/wiki/ERROR-CODE)
>
> 在上傳過程中如收到 `error XXX` 表示系統發生錯誤上傳被終止，其中 XXX 參考 [錯誤代碼表](https://github.com/flux3dp/fluxmonitor/wiki/ERROR-CODE)。
> 
> * 上傳完成後收到 一般工作完成訊息

###### `cpfile`

* 複製檔案

> Send: `cpfile [source] [target]`
> [target] 省略或為 # 字號時表示只上傳檔案到列印暫存空間 (使用 start 開始列印)
> 範例: `upload text/gcode 123 SD/mygcode.gcode`
> 
> Recv: 一般工作完成訊息

###### `mkdir`

* 建立資料夾

> Send: `mkdir [dirname]` [dirname] 為資料夾名稱
> 範例: `mkdir SD/dir1`
> 
> Recv: 正常完成工作規格

###### `rmdir`

* 移除資料夾

> Send: `rmdir [dirname]` [dirname] 為資料夾名稱
> 範例: `rmdir SD/dir1`
> 
> Recv: 正常完成工作規格


###### `start`

* 開始列印

> Send: `start`
> Recv: 正常完成工作規格

##### PlayTask

###### `pause`
###### `resume`
###### `abort`
###### `quit`

##### Maintain

###### `home`

#### Javascript Example

```js
ws = new WebSocket("ws://localhost:8080/ws/control/FFFFFFFFFFFFFFFFFFFFFFFFF");
ws.onmessage = function(v) { console.log(v.data);}
ws.onclose = function(v) { console.log("CONNECTION CLOSED, code=" + v.code +
    "; reason=" + v.reason); }

// After recive connected...
ws.send("ls")
```