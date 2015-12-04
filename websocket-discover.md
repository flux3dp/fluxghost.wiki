###  Websocket API: discover

* Location `ws://localhost:8080/ws/discover`

discover 連接上後後端會在區域網路中搜尋印表機裝置

* Send: 傳送純文字 `aggressive` 後會暫時提高搜尋頻率約 30 秒

* Recv:
```js
// 搜尋到印表機後預設傳回內容 格式1 (找到印表機):
{
    alive: [true/false],                 // 機器是否有回應
    serial: "RLFPAPI7E8KXG64KG5NOWWY3T", // 序號
    uuid: "RLFPAPI7E8KXG64KG5NOSEE090WWY3T....", // 32 碼 hex 字串
    source: "lan"                        // 來源: "lan", "cloud"
    name: "FLUX 3D Printer 1",           // 印表機名稱
    model: "flux3dp:1",                  // 硬體型號 (此內容格式未定)
    password: false,                     // 設備是否有設定密碼

    st_ts: 123,                          // 最後狀態更新時間戳記
    head_module: "ABC",                  // 噴頭種類 (規格未定)
    st_prog: 0.2,                        // 列印進度 0.0 ~ 1.0
    st_id: 16,                           // 機器狀態代碼 (數字未定)
}
```
