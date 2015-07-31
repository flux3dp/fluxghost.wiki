###  Websocket API: config

* Location `ws://localhost:8080/ws/config`

讀取或寫入設定

#### 讀取設定

> Send: `r your/key`
>
> Recv: 
> * `{"status": "opened"}` 檔案已經成功開啟，接下來會用 binary 傳送資料，當資料傳送完後將會自動斷開連線，每次 send binary 長度請 <= 4096 bytes
> * `error XXX` 檔案開啟失敗，XXX 參考 [錯誤代碼表](https://github.com/flux3dp/fluxmonitor/wiki/ERROR-CODE)

##### 範例

```js
ws = new WebSocket("ws://localhost:8080/ws/config");
ws.onmessage = function(v) {
    console.log(v.data);
}
ws.onopen = function() {
    ws.send("r /etc/passwd") // Pretty cool huh?
}
```

#### 寫入設定

> Send: `w your/key data_length`
>
> * data_length: data_length 寫入binary 長度
> Recv: 
> * `{"status": "opened"}` 檔案已經成功開啟，請使用 binary 傳送資料
> * 傳送結束之後server回傳`{"status": "ok"}`
> * `error XXX` 檔案開啟失敗，XXX 為錯誤訊息，server 將直接中止連線

```js
ws = new WebSocket("ws://localhost:8080/ws/config");
ws.onopen = function() {
    ws.send("w websocket-config-example")
    buf = new ArrayBuffer(1000)
    ws.send(buf)
    ws.send(buf)
    ws.send(buf)
    ws.close()
}
```