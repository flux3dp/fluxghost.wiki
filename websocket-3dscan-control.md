###  Websocket API: 3dscan-control

* Location `ws://localhost:8080/ws/3d-scan-control/[serial]`

連線到指定序號的印表機，請將 `[serial]` 替換為印表機序號
建立 WebSocket 連線後連線狀態會進入 Stage 1 狀態

#### Stage 1 (與印表機連線階段)

在 Stage 1 為 fluxghost 正在嘗試與印表機建立連線此時會收到下列幾種文字訊息

* `connecting` 表示正在嘗試與印表機連線，此訊息會以 0.3~3 秒 頻率發送
* `connected` 已連線到印表機，進入 Stage 2 通訊規格
* `error XXX` 連線發生錯誤，其中 XXX 參考 [錯誤代碼表](https://github.com/flux3dp/fluxmonitor/wiki/ERROR-CODE)，此訊息傳送後連線將直接被切斷。

#### Stage 2 (掃描準備階段)

此階段可以接收下列指令

* Send: `image` 取得一張影像

> Recv: Text `ok [length]`
> Then Recv: [binary]
> Then Recv: `finished`

* Send: `start` 開始 Scan 步驟，進入 Stage 3

* Send: `quit` 結束掃描程式 (機器相機才會正確關閉)

> Recv: Text `bye`

#### Stage 3 (掃描階段)

> Recv: Text `{"status": “chunck", "left": [left points], “ right”: [right points]}`
> Then Recv: [binary]
>
> 第一段回傳文字表示 chunk (點雲片段), 左邊點雲數量, 右邊點雲數量
>
> 第二段 binary 表示點資料，每個點使用 24 個 bytes 表示，因此 binary 長度為 `24 * (左邊點雲數量 + 右邊點雲數量)`
>
> 點資料解析，float 編碼為 little endian
> * bytes 0-3: X 座標 (float)
> * bytes 4-7: Y 座標 (float)
> * bytes 8-11: Z 座標 (float)
> * byte 12~15: 點的顏色(R) (float, 0.0~1.0)
> * byte 16~19: 點的顏色(G) (float, 0.0~1.0)
> * byte 20~23: 點的顏色(B) (float, 0.0~1.0)

繼續 Step 3 階段直到收到 `finished`，接收到 `finished` 後會回到 Stage 2


#### Javascript Example

```js
ws = new WebSocket("ws://localhost:8080/ws/3d-scan-control/FFFFFFFFFFFFFFFFFFFFFFFFF");
ws.onmessage = function(v) { console.log(v.data);}
ws.onclose = function(v) { console.log("CONNECTION CLOSED, code=" + v.code +
    "; reason=" + v.reason); }

// After recive connected...
ws.send("image")
ws.send("image")
ws.send("start")

```