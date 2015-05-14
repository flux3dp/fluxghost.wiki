###  Websocket API: file

注意: 此規格會再新增功能

* Location `ws://localhost:8080/ws/file`

讀取或寫入本機上的檔案

#### 讀取檔案
> Send: `r your/file/path`
>
> Recv: 
> * `opened` 檔案已經成功開啟，接下來會用 binary 傳送資料，當資料傳送完後將會自動斷開連線，每次 send binary 長度請 <= 4096 bytes
> * `error XXX` 檔案開啟失敗，XXX 參考 [錯誤代碼表](https://github.com/flux3dp/fluxmonitor/wiki/ERROR-CODE)

##### 範例

```js
ws = new WebSocket("ws://localhost:8080/ws/file");
ws.onmessage = function(v) {
    console.log(v.data);
}
ws.onopen = function() {
    ws.send("r /etc/passwd") // Pretty cool huh?
}
```

#### 寫入檔案
> Send: `w your/file/path`
>
> Recv: 
> * `opened` 檔案已經成功開啟，請使用 binary 傳送資料，當資料傳送完後請 `斷開連線`
> * `error XXX` 檔案開啟失敗，XXX 為錯誤訊息，server 將直接中止連線

```js
ws = new WebSocket("ws://localhost:8080/ws/file");
ws.onopen = function() {
    ws.send("w websocket-file-example")
    buf = new ArrayBuffer(1000)
    ws.send(buf)
    ws.send(buf)
    ws.send(buf)
    ws.close()
}
```
